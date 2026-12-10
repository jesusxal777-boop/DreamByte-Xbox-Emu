# DreamByte Xbox Emu

Pipeline de GitHub Actions que compila IPAs **sin firmar** de emuladores de Xbox para iOS/iPadOS, basados en proyectos existentes:

| Motor | Consola | Base | Modo | Archivos que aporta el usuario |
|---|---|---|---|---|
| Xenia | Xbox 360 | XeniOS | JIT obligatorio | ISO, XEX o STFS |
| Xemu | Xbox original | DukeX | Con JIT | MCPX ROM, flash ROM, HDD (+ HDD con Dashboard, opcional) |
| Xemu | Xbox original | DukeX con TCI | Sin JIT (experimental) | igual que arriba |

## Limitaciones

- Xbox 360 sin JIT no es viable: Xenia necesita compilar codigo PowerPC a ARM64 en tiempo de ejecucion.
- Xbox original sin JIT usa el interprete TCG (TCI) de QEMU; sera lento y puede no compilar a la primera.
- En iOS 26 y posteriores, el modo JIT requiere habilitarlo externamente (por ejemplo StikDebug).
- Los workflows son un primer intento: los flags de compilacion upstream pueden requerir ajustes tras leer los logs.

## Uso

Actions > "Build IPAs (sin firmar)" > Run workflow. Las IPAs salen como artefactos; firmalas con tu herramienta de sideload.

## Licencias

xemu/DukeX: GPL-2.0. XeniOS/Xenia: BSD-3-Clause. No se incluyen BIOS, juegos ni claves.
