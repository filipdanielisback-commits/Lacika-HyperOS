# Target hardware research

The intended target is the 6 GB Motorola Moto G60 variant, model XT2135-2, with the user-reported stock build `S2RIS32.32-20-9-9-2-3`.

Treat all device identity and hardware assumptions as provisional until confirmed against the exact handset and authoritative source code. Collect non-sensitive properties such as:

- `ro.product.device`, `ro.product.vendor.device`, `ro.build.fingerprint`
- Android release and security patch level
- `uname -a` kernel release
- SoC and board identifiers
- Boot image header/version and partition map

Do not publish IMEI, serial number, phone number, account identifiers, MAC addresses or unredacted diagnostic dumps.
