# Build and development notes

This document is a planning guide, not a working build recipe. The repository does not yet contain a complete device tree, kernel tree, vendor configuration, source manifest or buildable ROM target.

## Host environment

- A 64-bit Linux build environment is generally the most practical for Android platform builds. Windows users can investigate WSL2; macOS may require a Linux VM or another supported build environment depending on the selected Android/HyperOS source tree.
- ADB and Fastboot are required for device communication. Install current platform-tools from the official Android developer site.
- Use a reliable USB cable and keep the phone charged.
- Android platform builds can require substantial RAM and disk space; 16 GB RAM is a practical minimum target and 32 GB or more is preferable. Reserve hundreds of gigabytes for source and build output.

## Before any device operation

1. Confirm the exact model is XT2135-2 and verify the device codename from trusted device-side properties and upstream sources.
2. Record the full build fingerprint, Android version, kernel release and partition layout.
3. Confirm bootloader unlock eligibility and understand that unlocking normally wipes user data.
4. Obtain the correct stock firmware for the exact regional variant and verify its integrity.
5. Establish a tested recovery path before changing boot, vendor_boot, dtbo, vbmeta, super or other partitions.

## Planned build stages

1. Establish a known-good, reproducible baseline for the device.
2. Audit compatible Android base versions and HyperOS 2 requirements.
3. Identify device tree, kernel source/configuration, vendor interfaces and proprietary dependencies.
4. Create a minimal build configuration and compile without flashing.
5. Validate boot and logs using a safe test process.
6. Add and test hardware subsystems individually; update the compatibility matrix only with evidence.

**Do not run unverified flashing commands or use an image intended for another device.** No installable artifact is provided by this repository at this stage.
