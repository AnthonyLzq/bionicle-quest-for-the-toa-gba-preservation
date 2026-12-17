# BIONICLE: Quest for the Toa (GBA, 2001) - configs and Steam grid art

| File | Destination on the ROG Ally X | Notes |
| --- | --- | --- |
| `mgba-config.ini` | `C:\Users\<username>\Emulators\mGBA-0.10.5-win64\config.ini` | mGBA portable reads its config next to `mGBA.exe` (the distribution ships `portable.ini`). Carries the Ally X pad bindings (`keyA=0 keyB=1 keyL=4 keyR=5 keySelect=6 keyStart=7` in `[gba.input.SDLB]` and the device profile) because mGBA 0.10.5 has no gamepad-button defaults; 960x640 windowed; no Steam Input layout needed. |
| `steam-input/grid/2323981500*.png` | `Steam\userdata\<account id>\config\grid\` | Library art built from the owner's covers: `2323981500.png` (460x215), `2323981500p.png` (600x900), `2323981500_hero.png` (1920x620), `2323981500_logo.png` (1525x357). |

`steam-input/covers/` holds the owner's cover art masters (cover-1 1920x620, cover-2 600x900, logo 1525x357, with SHA-256 in its README); the grid art is built from them.

The launch scale comes from the Steam shortcut's LaunchOptions (`--scale 4 "<EU ROM>"`), not from this file.
See `preservation-guides/bionicle-quest-for-the-toa.md` for the install and the problem/fix table.
