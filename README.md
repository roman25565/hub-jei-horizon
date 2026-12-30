# Progress: JEI (`hub_jei`)

A fork of [JEI for Horizon](https://github.com/redere1234/jei-horizon) (`jei_horizon` 0.5.0) by Dinorap4009 and
Hark, itself a port of [Just Enough Items](https://github.com/mezz/JustEnoughItems) by mezz. All credit for the mod
goes to them; if you want the full mod with its server half, install
[Jei](https://playhorizon.dev/mods/jei_horizon).

## Changes from `jei_horizon` 0.5.0

- `side = "client"`: each player installs it or not, and servers need nothing. Cheat mode therefore only works
  through `/give`, for operators.
- Recipes of the machines of [Create](https://playhorizon.dev/mods/create_rs) (15 `create:*` recipe types), with
  chances, fluids, heat and assembly steps, read from the installed mod at run time.
- A button with an eye beside the search field hides JEI and shows it again (also Ctrl+O).
- Texts for these in English and Ukrainian.
- The id and asset namespace are `hub_jei` (the registry id `jei_horizon` belongs to the original).

Don't install it together with `jei_horizon`.

## Keys

R: recipes, U: uses, A: bookmark, Ctrl+O: hide or show. Right click a machine: all its recipes.

## Multiplayer

An item and recipe viewer is a utility some servers may not allow: check a server's rules first. The mod sends
nothing to other addresses.

## Layout

- `mod/`: the package as released. `cargo horizon-mod build` in `mod/` packs `target/horizon-mod/hub_jei.hmod`,
  byte for byte the file in the release; `cargo horizon-mod build --wasm` also recompiles `mod.wasm` from `src/`
  (Rust 1.99.1, Horizon SDK ee172b7).
- `build-logs/`: the log of the release build.

## Install

Through the Horizon Launcher's Mods tab (search "Progress: JEI"), or from the release page: put
`hub_jei-<version>.hmod` in the instance's `horizon-mods` folder and add `mod.hub_jei:true` to `horizon-mods.txt`.

MIT, keeping mezz's and Dinorap4009 / Hark's copyright (`LICENSE`).
