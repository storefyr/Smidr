# Den nye vej: 3D-spil på Jolla Phone 2026 uden GPU (software-GL + wl_shm)

Dette dokument beskriver, hvorfor de to tidligere forsøg sad fast, og hvilken
ny vej programmelbyggesyntetisatoren har lagt ind i `storefyr/M-lmfeida` og
`storefyr/Kubbi`.

## 1. Root cause: to forskellige blindgyder, samme mur

**Blindgyde A — Alien Dalvik (Mindustry-APK).** Jolla Phone 2026 har ikke
Android App Support installeret, så `apkd-install`/`apkd-launcher` findes ikke.
Sporet er lukket (se `storefyr/M-lmfeida` issue #2).

**Blindgyde B — GPU-GL via libhybris/Mali.** Begge native spor ender samme sted:

- `storefyr/M-lmfeida` (JAR + JRE + eglshim/glshim): SIGSEGV i
  `libEGL.so.1+0x33b4 eglCreateWindowSurface` → libhybris
  `WaylandNativeWindow` → Mali (hs_err pid 12044, se `docs/porting-notes.md`).
  Shimlaget kan ikke fikse det, for crashet sker inde i Mali's vendor-blob.
- `storefyr/Kubbi` (Luanti 5.12 GLES2): GL-konteksten dør ved world join
  (exit 139 / SIGSEGV), reproduceret med `kubbi-gles2-probe`, `kubbi-gltrace.so`,
  `mali-ctx-watch.sh` og gdb (se PR #1).

**Beviset for den modsatte vej** findes i `storefyr/Fastgrundr`: "GPU-drivere
(EGL/OpenGL) på enheden er kendt ustabile, så alt kører på en obligatorisk
software-sti (`SDL_Surface` + `SDL_UpdateWindowSurface`, dvs. wl_shm på
Wayland)". Fastgrundr's røgtTest kører stabilt på samme enhed.

Konklusion: på denne enhed skal **Mali/libhybris slet ikke læsses**. For 3D-spil
betyder det en software-3D-rasterizer: **Mesa llvmpipe**.

## 2. Strategien

For hvert spil pakkes SFOS's egne `mesa-llvmpipe-*`-biblioteker i et **privat
bundt** (ikke systemvidt!):

- `kubbi-softgl` → `/usr/share/kubbi-softgl/lib` (Kubbi/VoxeLibre)
- `malmfeida-softgl` → `/usr/share/harbour-malmfeida/softgl/lib` (Málmfeida)

Bundterne indeholder libEGL, libGL, libGLESv2, libGLESv1_CM, libglapi,
swrast (libgallium-*.so i Mesa 24+, ellers swrast_dri.so) samt ikke-base afhængigheder (libLLVM, libdrm, ...).
De bygges i CI inde i Sailfish SDK-målet, hvor `mesa-llvmpipe-libEGL` må
overskrive hybris' libEGL.so.1 i det engangs- byggemål.

**Sikkerhedsregel:** `mesa-llvmpipe-*` må ALDRIG installeres systemvidt på
telefonen — pakkerne installerer samme filer som `libhybris-libEGL` /
`libhybris-libGLESv2` og kan vælte Lipstick. Kun det private bundt må bruges,
via `LD_LIBRARY_PATH`.

## 3. Miljø-kontrakt (samme for begge spil)

Launcheren sætter, når bundtet findes:

```sh
LD_LIBRARY_PATH=<bundt>/lib:...
LIBGL_ALWAYS_SOFTWARE=1
GALLIUM_DRIVER=llvmpipe
MESA_LOADER_DRIVER_OVERRIDE=swrast
LIBGL_DRIVERS_PATH=<bundt>/lib/dri
EGL_PLATFORM=wayland
SDL_VIDEODRIVER=wayland
# kun Málmfeida (SDL3/JVM-sti):
SDL_EGL_LIBRARY=<bundt>/lib/libEGL.so.1
SDL_OPENGL_LIBRARY=<bundt>/lib/libGL.so.1   # desktop-GL via llvmpipe
```

Mesa's Wayland-EGL præsenterer software-renderede frames via **wl_shm** — præcis
Fastgrundr-princippet, et lag oppe (3D i stedet for 2D). Mali/libhybris læsses
aldrig, så SIGSEGV-kæden er brudt.

Fallback hvis bundtet mangler (eller ved A/B-test): `KUBBI_SOFTGL=0` /
`MALMFEIDA_SOFTGL=0` vælger den gamle GPU-sti.

## 4. Implementering pr. spil

### VoxeLibre — `storefyr/Kubbi`, PR #1 (gren `vibe/voxelibre-sailfish-02fdb3`)

- Ny `rpm/kubbi-softgl.spec` (aarch64, bygges i SDK-målet, valideres i CI:
  AArch64-ELF + swrast_dri.so med).
- `packaging/launch.sh` auto-detektérer `/usr/share/kubbi-softgl/lib` (ellers
  `/opt/kubbi-mesa` fra `scripts/softgl-setup.sh`) og sætter miljøet ovenfor.
  Luanti kører uændret videre med `video_driver = ogles2` — nu mod Mesa GLES2.
- `scripts/install.sh` / `on-device-check.sh` henter også den tredje RPM.
- CI: nyt `softgl`-job i `build-rpm.yml` + asset i `release.yml`.

### Mindustry — `storefyr/M-lmfeida`, PR #1 (gren `vibe/bootstrap-sailfish-4499d6`)

- Ny `rpm/softgl.spec` → pakke `malmfeida-softgl` (samme indhold, inkl. libGL).
- Launcher (`rpm/harbour-malmfeida.c`) sætter miljøet ovenfor og peger
  `SDL_EGL_LIBRARY`/`SDL_OPENGL_LIBRARY` på bundtet; eglshim/glshim + LD_PRELOAD
  bruges kun på fallback-stien.
- Fordi llvmpipe giver fuld desktop-GL, springes GLSL-patch'et
  (`#version 150` → `300 es`) over (`%define softgl 1` i spec'en) — mindre
  patch-magi, færre steder at fejle.
- `scripts/install.sh` henter begge RPM'er; CI bygger begge specs eksplicit.

## 5. Validering på enheden

1. Kør install/røgtjek (se README.md i dette depot).
2. VoxeLibre: `on-device-check.sh` skal gå PASS (verden joines, ingen SIGSEGV).
   Ved FAIL kører den automatisk gltrace/gdb — sammenlign `KUBBI_SOFTGL=0`.
3. Málmfeida: `launch.log` skal starte med "software-GL (llvmpipe) active";
   spillet skal nå menuen. Sammenlign `MALMFEIDA_SOFTGL=0`.

## 6. Risici og næste skridt

- **Ydelse:** llvmpipe er CPU-begrænset. Start konservativt (lille opløsning,
  `undersampling`, lav viewing range, shaders/postprocessing off — Kubbis
  `minetest.conf` gør allerede dette). Mindustry er let; overvej `-Xmx2g`.
- **Hvis swrast mangler i SFOS-målrepoet:** CI fejler tydeligt i softgl-jobbet
  (spec'en tjekker `ldd libEGL.so.1 | grep glapi` og `find -name swrast_dri.so`).
  Næste skridt så: bundle Mesa llvmpipe bygget fra source, eller SwiftShader.
- **Hvis Mesa Wayland-EGL stadig fejler:** prøv `EGL_PLATFORM=surfaceless` +
  SDL offscreen-present, eller fald tilbage til 2D wl_shm-presentering af et
  readback-buffer (Fastgrundr-stil) som sidste udvej.
- **A/B på enheden** (`*_SOFTGL=0`) afgør, om Mali-stien overhovedet kan
  sammenlignes — forventeligt ikke.
