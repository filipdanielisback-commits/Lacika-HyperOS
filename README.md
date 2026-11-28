# Lacika-HyperOS

**An experimental porting research project for the Motorola Moto G60 (XT2135-2, codename reported as `hanoip`).**

The goal is to investigate whether a genuine Xiaomi HyperOS 2 system can be adapted to this Motorola device. This repository is currently at the **research and project-scaffolding stage**. It is not a ROM, does not contain a bootable image, and makes no claim that HyperOS or any hardware feature currently works.

> [!WARNING]
> **Do not flash anything from this repository.** No tested installation package is provided. Bootloader unlocking and flashing can erase data or permanently damage a device. Keep a recoverable stock firmware package and a tested recovery path before any device experiments.

## Target device

| Item | Target |
|---|---|
| Device | Motorola Moto G60 |
| Model | XT2135-2 |
| Device codename | `hanoip` (must be confirmed against the exact handset) |
| RAM | 6 GB variant |
| Reported stock build | `S2RIS32.32-20-9-9-2-3` |
| Host requirements | Windows or macOS requested; Linux/WSL2 may be useful for Android builds |
| Device-side tools | ADB and Fastboot |

The exact model, region, partition layout, bootloader state, firmware fingerprint and kernel version must be verified before device-specific changes are made.

## Project goals

- Research the feasibility of adapting a genuine HyperOS 2 userspace to the Moto G60.
- Identify a compatible Android base, kernel, device configuration and proprietary hardware interfaces.
- Document hardware compatibility based on reproducible tests.
- Keep Bluetooth intentionally disabled in the eventual port, if technically feasible.
- Publish original project code and documentation while respecting all upstream and proprietary licenses.

## Hardware validation

No component is currently certified as working in a HyperOS port. See [docs/COMPATIBILITY.md](docs/COMPATIBILITY.md) for the test matrix and evidence requirements.

## Repository layout

- `device/hanoip/` — device configuration research and eventual device tree.
- `kernel/hanoip/` — kernel source references, configuration and patches.
- `vendor/hanoip/` — documentation for required proprietary components; do not commit unauthorized firmware or blobs.
- `manifests/` — source manifest research.
- `scripts/` — safe host-side development utilities.
- `docs/` — research, build notes and compatibility records.

These directories are scaffolding, not proof that the corresponding porting components exist or are complete.

## Development status

**Status: Pre-alpha / research only.** There is no bootable build, installer, OTA package or supported flashing procedure.

## Safety and contribution

Read [docs/BUILDING.md](docs/BUILDING.md) before attempting a build and [CONTRIBUTING.md](CONTRIBUTING.md) before submitting changes. Never publish private signing keys, proprietary firmware dumps or credentials.

## Licensing

The repository currently includes Apache License 2.0. It applies only to original project material that the project authors are entitled to license under it. Third-party source, kernel code, device trees, firmware and proprietary components remain under their respective licenses. See [LICENSE](LICENSE).

Lacika-HyperOS is an independent community research project and is not affiliated with or endorsed by Motorola or Xiaomi.
