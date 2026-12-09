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

### macOS
La app solo lleva firma local. La primera vez, ábrela con clic derecho › **Abrir**; o quita la cuarentena:
```
xattr -dr com.apple.quarantine PatchFX.app
```

### Uso en Terminal (macOS y Windows)
```
patchfx info   PARCHE
patchfx check  PARCHE FICHERO...
patchfx apply  PARCHE FICHERO... [-o SALIDA] [--force] [--snes] [--log]
patchfx create ips|bps ORIGINAL... --to MODIFICADO... -o SALIDA
```
Varios ficheros se juntan en el orden dado. Un IPS sobre un solo fichero sin `-o` parchea el propio fichero.
