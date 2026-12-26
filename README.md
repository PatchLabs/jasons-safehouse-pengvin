# Jason's House Safehouse — Linux / PengVIn port

> **⚠ Major Chapter 1 spoilers.** This mod restores Jason's Key Lento house to how it was
> before the Chapter 1 fire — inside and out — and makes it a working safehouse again (map
> icon, bed, wardrobe, shower). If you have not finished Chapter 1, stop here.

The original **Jason's House – A Post-Chapter 1 Safehouse** is by
**[extralifemike](https://github.com/extralifemike/jasons-house-safehouse)**; his Windows
release and the Luau script are unchanged here. This repo is the **Linux / PengVIn (Ubuntu)**
port: it adds a small VISE bridge package and a Python port of the safehouse tool. Windows
users — the original repo carries the Windows install.

## Requirements
- GTA VI build **1.0.2.1** running under PengVIn
- [VISE](https://github.com/letilav0/VISE) installed and enabled — the mod is a Luau script
  that VISE stages and runs in the title
- Optional: the disc-golf mod, for a basket and disc in the yard

## Install
Copy the package into PengVIn's mods folder:

```sh
mkdir -p ~/.local/share/PengVIn/mods/jasons-house
cp pengvin/jasons-house/{mod.toml,libjasons_house.so,README.md} ~/.local/share/PengVIn/mods/jasons-house/
cp -r pengvin/jasons-house/scripts ~/.local/share/PengVIn/mods/jasons-house/
```

Then make sure VISE and `jasons-house` are enabled in
`~/.local/share/PengVIn/mods/.pengvin/state.toml`, and start the game. VISE logs
`staged Luau scripts from .../jasons-house/scripts`, followed by the script's own
`Jason house: ...` line.

The bridge `.so` is only a native registration that tells VISE where the script folder is —
there is no native gameplay code. The script uses `game_ui.luau` from VISE's `scripts/lib`
(VISE ships it) for the map icon / bed / wardrobe; without it the house restore still works
and the script says so.

## Give the save the house (safehouse tool)
The script restores the house in the world. To make the game treat it as a real safehouse,
run the tool — it marks the house as Jason's in your save (property `0x85e736e9` plus estate
entry `0x4fdf20e8`, copied from how Chapter 1 saves store it), so the game's own safehouse
features switch on:

```sh
cd JasonsHouse-Tools && python3 Own-JasonsHouse.py
```

It finds your PengVIn saves and game path, backs up **all** saves to
`~/Documents/JasonsHouse-backups`, then decrypts → edits → re-encrypts with the game's own
cipher (via `jh_call_x64.S`, the x64 calling-convention glue that lets the Linux build call
it — no keys are shipped) and reads the result back to verify before writing. If anything
fails to check out, it writes nothing. Options and details: `JasonsHouse-Tools/README-LINUX.md`.

**Undo:** delete the new version folder the tool names, or restore the backup.

## Settings
At the top of `scripts/jasons_house_safehouse.luau`:
- `ENABLED` — master switch
- `OWN_PROMPTS` / `OWN_MAP_ICON` — fallback prompts for a save where the house is *not*
  owned; leave `false` when using the tool, or you get two of everything
- `YARD_DISC_GOLF` — basket and disc in the yard

## Known limits
- The mission's roof-repair ladder is still on the side of the house.
- Post-Chapter-1 missions may expect the burnt or rebuilt house — set `ENABLED = false` if a
  mission or cutscene looks wrong there.
- Bed and shower are Jason-only; Lucia can visit and use the wardrobe. The couch can't be sat on.
- Built for 1.0.2.1; other builds may use different names, layers, or save layouts.

## Credits
- **Original mod and concept: [extralifemike](https://github.com/extralifemike/jasons-house-safehouse)**
  — the Windows release; his files and Luau script here are unchanged.
- Linux / PengVIn port: **PatchLabs**.
- [VISE](https://github.com/letilav0/VISE) by letilav0.
- `jh-savepack` — a C port of the save packer (`engine/xbox_crypt.py`) from
  [GTA6SaveEditor, Xbox (VODKA) edition](https://github.com/quzopl/astraxo-gta6-save-editor),
  based on Astra XO by JazzBuzz and Save Garage by NotHGM; GPL-3.0, source in
  `JasonsHouse-Tools/source`. Not affiliated with those projects.