# Initial upstream research — hanoip

**Status:** Research leads identified; no source has been integrated and no ROM has been built.

**Target:** Motorola Moto G60, intended model XT2135-2, reported codename `hanoip`, stock build `S2RIS32.32-20-9-9-2-3`.

## 1. Device identity and platform

Public device-tree and recovery references identify `hanoip` as the shared platform for the Motorola Moto G40 Fusion and Moto G60. The published specifications identify the Snapdragon 732G platform and Adreno 618 GPU.

References:
- https://github.com/motorola-sm6150-devs/device_motorola_hanoip
- https://github.com/TeamWin/android_device_motorola_hanoip
- https://github.com/moto-hanoip (archived organization; historical reference only)

**Verification still required:** confirm the exact handset model, region, device properties, partition layout, firmware fingerprint and kernel release on the physical XT2135-2. Shared codenames do not prove that every G40/G60 variant or partition layout is interchangeable.

## 2. Motorola kernel source

Motorola published a kernel source release associated with the exact reported firmware build:

- Release tag: `MMI-S2RIS32.32-20-9-9-2-3`
- Repository: https://github.com/MotorolaMobilityLLC/kernel-msm
- Release: https://github.com/MotorolaMobilityLLC/kernel-msm/releases/tag/MMI-S2RIS32.32-20-9-9-2-3
- Motorola source-publication issue: https://github.com/MotorolaMobilityLLC/kernel-msm/issues/574

This is a strong candidate source reference for kernel research. Before integration, inspect the release contents and confirm its defconfig, toolchain, kernel version, device-tree files, modules and correspondence to the exact XT2135-2 firmware. Do not substitute a kernel from another Snapdragon device merely because the chipset name matches.

## 3. Existing Android device tree

A public device tree exists at:

- https://github.com/motorola-sm6150-devs/device_motorola_hanoip
- Observed branch: `lineage-20`

This is an upstream reference for understanding board configuration, product makefiles, partition definitions, init configuration and SELinux policy. It is not automatically a ready-made HyperOS device tree. Review commit history, licensing, dependencies and compatibility before adapting any files.

The repository includes a `proprietary-files.txt` inventory. Treat that as a list of dependencies, not permission to redistribute proprietary blobs. Keep any required user-provided blobs local unless their redistribution terms explicitly allow publication.

## 4. HyperOS 2 donor research

No donor firmware is selected yet.

HyperOS 2 does not identify one universal Android base. Donor selection must be based on the exact donor device and firmware build, including Android base version, SoC family, partition scheme, vendor interface level, kernel assumptions and proprietary dependencies.

Official HyperOS 2 product information:
- https://www.mi.com/global/hyperos

Do not download, extract or publish a donor package as a project dependency until its exact model, region, Android base, integrity and licensing constraints have been reviewed.

## 5. Next research tasks

1. Inspect the Motorola kernel release and record the exact kernel version, source revision, defconfig and relevant hanoip device-tree files.
2. Compare the public hanoip device tree with the exact XT2135-2 stock firmware layout.
3. Build a private dependency inventory from lawful sources; do not commit proprietary firmware or blobs.
4. Shortlist HyperOS 2 donor devices only after checking Android base and hardware/vendor compatibility.
5. Keep the compatibility matrix marked Unknown / not tested until each subsystem has reproducible test evidence.

## Safety and project status

This document records research leads only. It does not certify compatibility, provide a build recipe or authorize flashing. The repository remains pre-alpha research scaffolding; **do not flash anything from this repository**.
