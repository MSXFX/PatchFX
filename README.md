# PatchFX 1.3

Aplica parches **IPS, IPS32, EBP, BPS, UPS, PPF (1, 2 y 3), APS (N64 y GBA), RUP y xdelta**, y crea parches **IPS** y **BPS**.
El formato se reconoce por la cabecera, no por la extensión. Se pueden juntar varios ficheros (por ejemplo, las caras de una cinta) y ordenarlos antes de parchear.

Empezó como versión para Mac de Lunar IPS 1.02 (FuSoYa).

## Descargas

| Sistema | Fichero |
|---|---|
| macOS 11 o posterior (Intel) | [`macOS/PatchFX-macOS.zip`](macOS/PatchFX-macOS.zip) |
| macOS 10.13 High Sierra a 10.15 | [`macOS/PatchFX-macOS-HighSierra.zip`](macOS/PatchFX-macOS-HighSierra.zip) |
| macOS, Terminal | [`macOS/patchfx-Terminal-macOS.zip`](macOS/patchfx-Terminal-macOS.zip) |
| Windows, con ventana | [`Windows/PatchFX.exe`](Windows/PatchFX.exe) |
| Windows, línea de órdenes | [`Windows/patchfx-cli.exe`](Windows/patchfx-cli.exe) |
| Linux, con GTK integrado (64 bits) | [`Linux/PatchFX-1.3-x86_64-con-GTK.AppImage`](Linux/PatchFX-1.3-x86_64-con-GTK.AppImage) |
| Linux, sin GTK (usa el del sistema) | [`Linux/PatchFX-1.3-x86_64-sin-GTK.tar.gz`](Linux/PatchFX-1.3-x86_64-sin-GTK.tar.gz) |
| Linux, Terminal (cualquier Linux de 64 bits) | [`Linux/patchfx-cli-1.3-linux-x86_64.tar.gz`](Linux/patchfx-cli-1.3-linux-x86_64.tar.gz) |

### macOS
La app solo lleva firma local. La primera vez, ábrela con clic derecho › **Abrir**; o quita la cuarentena:
```
xattr -dr com.apple.quarantine PatchFX.app
```

### Linux
Hay dos versiones con ventana:
- **Con GTK integrado** (`.AppImage`, unos 32 MB): un solo fichero, no necesita nada más.
  ```
  chmod +x PatchFX-1.3-x86_64-con-GTK.AppImage
  ./PatchFX-1.3-x86_64-con-GTK.AppImage
  ```
  Si se queja de FUSE, instala `libfuse2` (en Ubuntu 24.04, `libfuse2t64`) o ábrelo con `--appimage-extract-and-run`.
- **Sin GTK** (`.tar.gz`, unos 400 KB): usa el GTK 3 del sistema, que traen casi todos los escritorios.
  ```
  tar xzf PatchFX-1.3-x86_64-sin-GTK.tar.gz
  cd PatchFX-1.3-x86_64-sin-GTK
  ./patchfx            # o: sh instalar.sh  (lo instala en ~/.local con su entrada en el menú)
  ```

Las dos se compilaron en Ubuntu 24.04: necesitan un Linux de esa época o posterior (la sin GTK, glibc 2.34 o posterior: Ubuntu 22.04, Debian 12, Fedora 35, Mint 21…). La de Terminal (`tar xzf patchfx-cli-1.3-linux-x86_64.tar.gz`, y luego `./patchfx-cli`) funciona en cualquier Linux de 64 bits.

### Uso en Terminal (macOS, Windows y Linux)
```
patchfx info   PARCHE
patchfx check  PARCHE FICHERO...
patchfx apply  PARCHE FICHERO... [-o SALIDA] [--force] [--snes] [--log]
patchfx create ips|bps ORIGINAL... --to MODIFICADO... -o SALIDA
```
Varios ficheros se juntan en el orden dado. Un IPS sobre un solo fichero sin `-o` parchea el propio fichero.
