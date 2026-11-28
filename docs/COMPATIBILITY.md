# Hardware compatibility matrix

**Target:** Motorola Moto G60, intended model XT2135-2. Device codename and exact hardware revision must be confirmed on the handset before testing.

No HyperOS port is currently available for testing. All entries begin as **Unknown / not tested**. Update a row only with reproducible evidence, including build fingerprint, test procedure, logs (with personal identifiers removed), and tester/device variant.

| Subsystem | Required validation | Status |
|---|---|---|
| Boot / kernel | Kernel boots reliably; correct DTB/DTBO and modules | Unknown / not tested |
| Display / brightness | Panel, refresh, backlight and brightness controls | Unknown / not tested |
| Touchscreen | Single touch, multitouch, gestures and suspend/resume | Unknown / not tested |
| CPU | Online cores, frequency scaling, thermal limits | Unknown / not tested |
| GPU | Adreno 618 userspace/kernel driver and rendering | Unknown / not tested |
| Wi-Fi | Scan, connect, throughput, reconnect and suspend | Unknown / not tested |
| Bluetooth | Intentionally disabled by project requirement | Planned; not implemented |
| Audio | Speaker, earpiece, microphones, routing and volume | Unknown / not tested |
| Cellular | SIM detection, calls, SMS, LTE/VoLTE where supported, mobile data | Unknown / not tested |
| GPS | Cold/warm fix and location accuracy | Unknown / not tested |
| Camera | Front/rear cameras, video, flash and camera APIs | Unknown / not tested |
| Battery / power | Capacity reporting, fuel gauge, idle drain and thermal behavior | Unknown / not tested |
| Charging | USB detection, charging current, temperature and safety | Unknown / not tested |
| Buttons | Power and volume keys; key behavior across sleep | Unknown / not tested |
| Fingerprint | Sensor enrollment, unlock and authentication | Unknown / not tested |
| Sensors | Accelerometer, proximity, light, gyroscope and compass as present | Unknown / not tested |
| USB | Data, MTP, ADB and recovery connectivity | Unknown / not tested |
| SELinux | Enforcing mode and policy correctness | Unknown / not tested |

## Evidence format

For each test, record:

1. Exact phone model / hardware revision (never publish serial or IMEI).
2. Stock firmware build and Android version.
3. ROM build identifier and kernel version/commit.
4. Test steps, expected result and observed result.
5. Relevant logs with personal identifiers removed.
6. Date and whether the result was independently reproduced.
