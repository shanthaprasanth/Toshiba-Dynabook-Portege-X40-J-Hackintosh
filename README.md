
# Dynabook Hackintosh

**The first documented macOS Tahoe boot on a Dynabook X40-J — to my knowledge.**

A milestone in taking macOS beyond Apple hardware.

\<p align="center">   \<img src="screenshots/macos-desktop.png" width="100%" alt="macOS Tahoe running on Dynabook X40-J"> \</p>

\<p align="center">   \*\*Dynabook X40-J\*\* · \*\*macOS Tahoe\*\* · \*\*OpenCore\*\* \</p>

---

## The Achievement

Successfully booting macOS Tahoe on the Dynabook X40-J.

To my knowledge, this is the first publicly documented successful macOS Tahoe boot on this Dynabook model. This project records the process, the working configuration, hardware discoveries, and future improvements.

## Hardware

| Component        | Specification        |
| ---------------- | -------------------- |
| Laptop           | Dynabook X40-J       |
| Processor        | Intel Core i7-1185G7 |
| Graphics         | Intel Iris Xe        |
| Display          | 1920 × 1080          |
| Bootloader       | OpenCore             |
| Operating system | macOS Tahoe          |

## Project Status

- [x] macOS installation
- [x] Successful boot on Dynabook X40-J
- [x] EFI backup
- [x] Public configuration sanitisation
- [ ] Complete hardware compatibility testing
- [ ] Power management optimisation
- [ ] Documentation and installation testing

## Repository Structure

```text
Dynabook-Hackintosh/
├── EFI/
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

**Important:** The published EFI configuration is a sanitised reference, not a ready-to-boot EFI. Generate your own SMBIOS values and review the configuration before using it.

## Disclaimer

This is an experimental, hardware-specific project. Compatibility is not guaranteed. Always back up your data before attempting installation.

---

\<p align="center">
&#x20; \*\*More Dynabook experiments are coming.\*\*
&#x20; \<br>
&#x20; Built and tested on real hardware.
\</p>
