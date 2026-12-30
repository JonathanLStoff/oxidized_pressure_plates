# Oxidized Pressure Plates

Rust port of **Oxidized Pressure Plates** for the Horizon engine.

## Screenshots

![01_pressure_plates_showcase](screenshots/01_pressure_plates_showcase.png)

## Installing

Install `oxidized_pressure_plates` from the **Horizon Launcher** Mods browser or download the latest `.hmod` release from [`JonathanLStoff/rekkit` releases](https://github.com/JonathanLStoff/rekkit/releases/tag/oxidized_pressure_plates) and place it in `horizon-native-mods/`.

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
