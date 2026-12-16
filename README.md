# BIONICLE: Quest for the Toa GBA Preservation (2001)

Working preservation and playability restoration for **BIONICLE: Quest for the Toa** (2001, Game Boy Advance, Saffire / LEGO Software), tested on the ROG Ally X with mGBA 0.10.5.

- Portfolio guide: https://www.anthonylzq.dev/preservation/bionicle-quest-for-the-toa/
- Archive.org item: https://archive.org/details/bionicle-qftt-gba-preservation-pack

## Contents

- `preservation-guides/bionicle-quest-for-the-toa.md` - the working configuration: No-Intro-verified EU/USA sources with SHA-256, mGBA portable setup, Steam shortcut, language, controller bindings and the problem/fix table.
- `configs/bionicle-qftt/` - the live mGBA config and the Steam grid art, with per-file destinations in its README.
- `CHECKSUMS.txt` - SHA-256 of the Archive.org item files; verify with `shasum -a 256 -c CHECKSUMS.txt`.

## Verified sources

- Primary (EU, has Español): `LEGO Bionicle (Europe) (En,Fr,De,Es,It,Nl,Sv,Da).gba`, SHA-256 `3c4d7283027f09c8867b40991c482dcb2f138f8f819e01f48304eac8e120ea3c`, CRC-32 `121ab9c3` = No-Intro ALBP.
- Secondary (USA): `LEGO Bionicle (USA) (En,Fr).gba`, SHA-256 `881bb19808f7b9bdb81603d3801586d8f8a5b3d5f4d5a13c0b2dd713ec6ee205`, CRC-32 `3e5ec871` = No-Intro ALBE.

The game runs in the community mGBA emulator; the ROMs are only distributed in the Archive.org item.
