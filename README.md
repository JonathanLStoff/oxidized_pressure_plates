# Oxidized Pressure Plates

Based on [ObsidiPlates](https://www.curseforge.com/minecraft/mc-mods/obsidiplates) by Myrathi.

Adds player-only obsidian pressure plates and mob-only mossy cobblestone pressure plates, each available in standard, silent, shrouded, and shrouded-silent variants.

## Features
- **Obsidian Pressure Plates:** Trigger only for players.
- **Mossy Pressure Plates:** Trigger only for non-bat mobs.
- **Silent Variants:** Operate without click sounds.
- **Shrouded Variants:** Generate translucent disguise sprites directly from the player's active resource packs (ships zero Minecraft textures).

## Files & Multiplayer
- Server + client mod (`side = "both"`); plate trigger logic runs where the host installs the mod.
- No network access, no subprocesses, no file writes, and no `unsafe` code.

## Screenshots

![Player plate](screenshots/01_player_plate.jpg)
![Mob plate](screenshots/02_mob_plate.jpg)
![Two doors](screenshots/03_two_doors.jpg)
![All plates](screenshots/04_all_plates.jpg)
![Plate close up](screenshots/05_plate_close_up.jpg)

## Installing

Install `oxidized_pressure_plates` from the **Horizon Launcher** Mods browser or download the latest `.hmod` release from [Releases](https://github.com/JonathanLStoff/oxidized_pressure_plates/releases/latest) and place it in `horizon-native-mods/`.

## Building from Source

This repository is mounted as a submodule at `mods/oxidized_pressure_plates` inside [`JonathanLStoff/rekkit`](https://github.com/JonathanLStoff/rekkit) (which provides the shared `rekkit_core`, `rekkit_hooks`, and `horizon` workspace crates):

```bash
git clone --recurse-submodules https://github.com/JonathanLStoff/rekkit.git
cd rekkit
make hooks-cargo MOD=oxidized_pressure_plates ARGS="test"
python scripts/package_hooks.py oxidized_pressure_plates
```

## Contributors

- **Taylor Gratzer** ([@Nickardson](https://github.com/Nickardson))
- **Jonathan Stoff** ([@JonathanLStoff](https://github.com/JonathanLStoff))

Built as part of [`JonathanLStoff/rekkit`](https://github.com/JonathanLStoff/rekkit). See [CONTRIBUTORS.md](CONTRIBUTORS.md) for full credits.

## License

Distributed under `MIT`. See [LICENSE](LICENSE).
