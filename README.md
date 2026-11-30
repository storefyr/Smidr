# Smidr — Ønske: få 3D-spil til at virke på Jolla Phone 2026

Mål: køre **Mindustry** og **VoxeLibre** på Jolla Phone 2026 (Sailfish OS 5.x,
aarch64, kun Qt 5.6, ren Wayland) — uden Android App Support (Alien Dalvik).

## Status og den nye vej

To tidligere spor hang fast i hver deres blindgyde:

- **Alien Dalvik** (Mindustry-APK): enheden har ikke Android App Support installeret — lukket.
- **GPU-baseret GL via libhybris/Mali**: både Málmfeida (JAR + eglshim/glshim)
  og Kubbi (Luanti GLES2) ender i SIGSEGV i Mali-driveren, når en rigtig
  vinduesflade/GL-kontekst oprettes (`eglCreateWindowSurface`, world join).

Beviset for den modsatte vej findes allerede i økosystemet: `storefyr/Fastgrundr`
dokumenterer, at GPU/EGL-drivere på denne enhed er kendt ustabile, og at den
stabile sti er **software-rendering præsenteret via wl_shm — uden GPU**.

**Den nye vej (denne gren og de to PR-grene):** 3D-spillene får en
software-3D-kontekst fra **Mesa llvmpipe** i et privat bundt, så Mali/libhybris
aldrig læsses. Detaljer i [docs/softgl-vej.md](docs/softgl-vej.md).

## Depot-kort

| Depot | Rolle |
|---|---|
| `storefyr/M-lmfeida` (PR #1, gren `vibe/bootstrap-sailfish-4499d6`) | Mindustry: JAR + JRE + ny pakke `malmfeida-softgl`; launcher vælger llvmpipe som standard (`MALMFEIDA_SOFTGL=0` = fallback) |
| `storefyr/Kubbi` (PR #1, gren `vibe/voxelibre-sailfish-02fdb3`) | VoxeLibre: Luanti 5.12 + ny pakke `kubbi-softgl`; `launch.sh` vælger llvmpipe som standard (`KUBBI_SOFTGL=0` = fallback) |
| `storefyr/Fastgrundr` | Beviset: software + wl_shm er den stabile sti på denne enhed |
| `storefyr/Smidr` (dette depot) | Ønsket og strategien for den nye vej |

## Validering på enheden (én kommando pr. spil)

```sh
# VoxeLibre (installerer luanti + harbour-voxelibre + kubbi-softgl og kører røgtjek):
curl -fsSL https://raw.githubusercontent.com/storefyr/Kubbi/vibe/voxelibre-sailfish-02fdb3/scripts/on-device-check.sh -o /tmp/kubbi-check.sh && sh /tmp/kubbi-check.sh

# Málmfeida (installerer harbour-malmfeida + malmfeida-softgl):
curl -fsSL https://raw.githubusercontent.com/storefyr/M-lmfeida/vibe/bootstrap-sailfish-4499d6/scripts/install.sh -o /tmp/malmfeida-install.sh && sh /tmp/malmfeida-install.sh
# start fra app-rækken; log: ~/.local/share/malmfeida/launch.log
# (første linje skal sige "software-GL (llvmpipe) active")
```

Se [docs/softgl-vej.md](docs/softgl-vej.md) for root cause, miljø-kontrakt,
risici og næste skridt.
