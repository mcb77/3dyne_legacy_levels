# 3dyne Legacy Levels

Compiled level worlds (`world/*.d`) for the [3dyne Legacy Engine](https://github.com/mcb77/3dyne_legacy_engine).

## Included Levels

- **`world/title1.d`** — Classic title-screen background world loaded on engine startup (`gc_map = title1`).
- **`world/demo_arena.d`** — Two-tier industrial arena showcasing pickups/powerups, solid sliding doors with keycards, and all four placed enemy classes (`trooper`, `berserker`, `heavy`, `imp`). Source: `3dyne_legacy_tools/pywired/examples/demo_arena.py`.
- **`world/e1m1_foundry.d`** — *E1M1: The Iron Foundry*, a 6-room single-player campaign level with Red → Blue → Yellow keycard progression, switch-operated shortcut bulkhead, lava & toxic slime vats, Quad Damage sanctum, and 18 placed enemies. Source: `3dyne_legacy_tools/pywired/examples/e1m1_foundry.py`.

## Usage with `dd`

The engine automatically mounts `arch00.dir`..`arch99.dir` (and `.meh` archives) inside your game directory (`dd1/`), with higher numbers overriding lower ones.

Symlink or clone this repository as `dd1/arch02.dir` (or `dd1/arch01.dir` if `3dyne_legacy_artwork` is mounted as `arch00.dir` / `arch01.dir`):

```bash
ln -s /path/to/3dyne_legacy_levels /path/to/run/dd1/arch02.dir
```

Then launch `./dd` and choose **New Game → E1M1: The Iron Foundry** (or **Demo Arena**), or run in the console:

```text
let gc_map e1m1_foundry
startsingle
```
