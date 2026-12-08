
# Dynabook Hackintosh

**The first documented macOS Tahoe boot on a Dynabook X40-J.**

A milestone in taking macOS beyond Apple hardware.

<p align="center">
  <img src="screenshots/macos-desktop.png" width="100%" alt="macOS Tahoe running on Dynabook X40-J">
</p>

<p align="center">
  <strong>Dynabook X40-J</strong> · <strong>macOS Tahoe</strong> · <strong>OpenCore</strong>
</p>

---

## The Achievement

Successfully booting macOS Tahoe on the Dynabook X40-J.

To my knowledge, this is the first publicly documented successful macOS Tahoe boot on this Dynabook model.

## Hardware

| Component | Specification |
|---|---|
| Laptop | Dynabook X40-J |
| Processor | Intel Core i7-1185G7 |
| Graphics | Intel Iris Xe |
| Display | 1920 × 1080 |
| Bootloader | OpenCore |
| Operating system | macOS Tahoe |

## Screenshots

<p align="center">
  <img src="screenshots/macos-system.png" width="85%" alt="Dynabook macOS system information">
</p>

## Project Structure

```text
Dynabook-Hackintosh/
├── EFI/                 # Local EFI; publication pending review
├── docs/
│   └── INSTALLATION.md
├── screenshots/
│   ├── macos-desktop.png
│   └── macos-system.png
├── .gitignore
└── README.md
```

## Installation

See [Installation Guide](docs/INSTALLATION.md).

## Project Status

- [x] macOS installation
- [x] Successful boot on Dynabook X40-J
- [x] EFI backup
- [x] Initial project documentation
- [ ] EFI validation and publication
- [ ] Hardware compatibility testing
- [ ] Power management optimisation

## Disclaimer

Experimental, hardware-specific project. Compatibility is not guaranteed. Always back up your data before installation.

---

<p align="center">
  <strong>More Dynabook experiments are coming.</strong>
  <br>
  Built and tested on real hardware.
</p>









