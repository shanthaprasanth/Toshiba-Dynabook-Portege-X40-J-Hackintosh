# Installation Guide

## Requirements

- Dynabook X40-J
- USB drive (16 GB or larger)
- macOS installer obtained through official Apple channels
- OpenCore EFI from this repository

## Preparation

1. Download the macOS installer from Apple.
2. Prepare a bootable USB installer.
3. Copy the reviewed EFI folder to the USB's EFI partition.
4. Generate your own SMBIOS identifiers.
5. Review the OpenCore configuration for your hardware.

## Installation

1. Connect the USB drive.
2. Open the Dynabook boot menu.
3. Select the USB's UEFI boot option.
4. Select the macOS installer in OpenCore.
5. Follow the macOS installation process.

## Important

- This EFI is experimental and hardware-specific.
- The published configuration is a sanitized template, not ready to boot.
- Never reuse another person's SMBIOS identifiers.
- Back up your data before installing.
- Hardware compatibility is not guaranteed.

More installation details and compatibility results will be added as testing continues.
