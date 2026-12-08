# Recovery USB Guide

## Requirements

- Dynabook X40-J
- USB drive (16 GB or larger, formatted as FAT32)
- Python 3 and OpenCore`s `macrecovery.py` utility
- OpenCore EFI from this repository

## Download Apple Recovery Files

Apple`s Recovery files (`BaseSystem.dmg` and `BaseSystem.chunklist`) are not included in this repository. Download them directly from Apple using OpenCore`s `macrecovery` utility:

```bash
cd OpenCorePkg/Utilities/macrecovery
python3 macrecovery.py -b Mac-5F9802EFE386AA28 -m 00000000000000000 -os latest download
```

## Prepare the Recovery USB

1. Format the USB drive as **FAT32** (GPT).
2. Copy the `EFI/` folder from this repository to the root of the USB drive.
3. Generate your own `MacBookPro16,2` SMBIOS identifiers (`SystemSerialNumber`, `MLB`, `SystemUUID`, and `ROM`) in `EFI/OC/config.plist`.
4. Copy the downloaded `com.apple.recovery.boot/` folder to the root of the USB drive:

```text
USB_ROOT/
├── EFI/
│   ├── BOOT/
│   └── OC/
└── com.apple.recovery.boot/
    ├── BaseSystem.chunklist
    └── BaseSystem.dmg
```

## Boot Recovery

1. Connect the USB drive to the Dynabook X40-J.
2. Open the Dynabook boot menu.
3. Select the USB`s UEFI boot option.
4. Select the macOS Recovery entry in OpenCore.

## Important

- Do not upload `BaseSystem.dmg` or `BaseSystem.chunklist` to GitHub.
- The published EFI is a sanitized template and will not boot until valid SMBIOS values are generated.
- Recovery USB boot on the Dynabook X40-J should be verified on your specific firmware configuration before installation.
