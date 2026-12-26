# Jason's House tools on Linux (PengVIn / Ubuntu)

`Own-JasonsHouse.py` is the Linux port of `Own-JasonsHouse.ps1`: it gives Jason his Key Lento
house back in a GTA VI story save, so the game's own safehouse (map icon, bed, wardrobe, shower)
works again. Same two changes as the Windows tool and nothing else — the house as an owned
property in the inventory, and the estate entry switched on — written as a NEW version of the
slot next to the old one, after backing up all saves.

## Run it

```sh
cd JasonsHouse-Tools
python3 Own-JasonsHouse.py                 # lists your saves, pick one by number
python3 Own-JasonsHouse.py --slot SARC0015 # or name the slot directly
python3 Own-JasonsHouse.py --yes           # non-interactive: newest save without the house
```

It finds things by itself:

- **Saves**: `~/.local/share/PengVIn/saves` (the folder with `7952987A/saves` inside). Any other
  data folder on the system with that layout is offered too. Override with `--data <folder>`.
- **Game**: the `game = "..."` path from `~/.config/PengVIn/config.toml`, joined with
  `game_scarlett_master.exe`. Override with `--game <exe or folder>`.
- **Packer**: `jh-savepack` next to this file, or on `PATH`; if neither exists it is built from
  `source/` with `cc`/`gcc`/`clang` automatically. Build it yourself with
  `cc -O2 -o jh-savepack source/jh_savepack.c source/jh_call_x64.S` (see `source/BUILD.txt`).
  Paths typed at a prompt are remembered in `jh-paths.json` next to this tool.

The script refuses to run while the game is running. It backs up **all** saves to
`~/Documents/JasonsHouse-backups/saves-<timestamp>` first, then writes the edited save as
`v<N+1>` next to the old version and reads it back (decrypt → edit → encrypt → decrypt → compare)
before anything is written. If a save already has the house, it says so and changes nothing.

**Undo:** delete the `v<N+1>` folder it names (the old version is still there), or put back the
backup.

## What is what

- `Own-JasonsHouse.py` — this tool (Python 3.10+, standard library only).
- `jh-savepack` — the Linux save packer (no keys: it maps your own `game_scarlett_master.exe`
  and calls the game's save cipher; see `source/BUILD.txt`). `check`/`unpack`/`pack` subcommands,
  one JSON line on stdout, same as the Windows `jh-savepack.exe`.
- `source/jh_savepack.c` — one portable source for both the Windows (freestanding) and Linux
  (libc) builds. `source/jh_call_x64.S` — the Linux-only MS-x64 calling-convention glue.
- `Own-JasonsHouse.ps1`, `Own-JasonsHouse.bat`, `jh-savepack.exe` — the original Windows tool,
  unchanged.

The Luau side of the mod (the house itself in the world) is the `pengvin/jasons-house` package —
see its README and the main README's Linux section.