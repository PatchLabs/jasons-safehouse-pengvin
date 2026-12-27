# Jason's House Safehouse — PengVIn package (Linux)

This is the PengVIn (Ubuntu/Linux) side of **Jason's House - A Post-Chapter 1 Safehouse**.
The mod's gameplay script is `scripts/jasons_house_safehouse.luau` (the same Luau the Windows
release ships); this package only adds the small native bridge that tells
[VISE](https://github.com/letilav0/VISE) where the script folder is, so VISE stages the script
and runs it in the title. There is no native plugin code.

## Install (prebuilt)

Copy this folder's `mod.toml`, `libjasons_house.so` and `scripts/` into PengVIn's mods folder:

```sh
mkdir -p ~/.local/share/PengVIn/mods/jasons-house
cp mod.toml libjasons_house.so ~/.local/share/PengVIn/mods/jasons-house/
cp -r scripts ~/.local/share/PengVIn/mods/jasons-house/
```

Make sure `vise` is installed and enabled (`~/.local/share/PengVIn/mods/.pengvin/state.toml`
contains `vise = true`), and that `jasons-house = true` is set there. The package ships its
`mod.toml` with `enabled = false` — the mod browser (or you, in `state.toml`) enables a mod
after install. Start the game: VISE logs `staged Luau scripts from .../jasons-house/scripts`,
and the script's own `Jason house: v1.2 loaded ...` line follows.

The script needs `game_ui.luau` in VISE's `scripts/lib` folder for the map icon / bed / wardrobe
features (VISE ships it); without it the house restore still works and the script says so.

## Build from source

The repo vendors the two dependencies the package needs — `sdk/pengvin-mod` and `vise-bridge`,
the same crates the PengVIn `mod-browser/source` tree carries — at its root, so a clean clone
builds with the pinned toolchain (1.100.1, see `rust-toolchain.toml`):

```sh
cargo build --profile quick --manifest-path pengvin/jasons-house/Cargo.toml
# produces target/quick/libjasons_house.so (the workspace shares one target/ at the repo root)
```

Then copy `mod.toml`, the `.so` and `scripts/` into `~/.local/share/PengVIn/mods/jasons-house/`
as above.

## The save tool

Giving an existing story save the house (so the game's own safehouse features work) is done by
`JasonsHouse-Tools/Own-JasonsHouse.py` — see `JasonsHouse-Tools/README-LINUX.md` (or the main
README's Linux section). The Luau script and the save tool are independent: the script restores
the house in the world; the tool writes ownership into the save.