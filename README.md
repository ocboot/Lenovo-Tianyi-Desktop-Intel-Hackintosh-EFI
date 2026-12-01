# Lenovo Tianyi Desktop Intel — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-Intel-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-3-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **Lenovo Tianyi Desktop Intel** (Desktop, Intel).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **Lenovo Tianyi 510Pro-141MB** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-Tianyi-Desktop-Intel-Hackintosh-EFI/releases/download/latest/Lenovo-Tianyi-510Pro-141MB-EFI.7z) · [Details](https://ocboot.com/lenovo-tianyi-510pro-141mb-efi/) |
| **Lenovo Tianyi 510Pro-15ICK** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-Tianyi-Desktop-Intel-Hackintosh-EFI/releases/download/latest/Lenovo-Tianyi-510Pro-15ICK-EFI.7z) · [Details](https://ocboot.com/lenovo-tianyi-510pro-15ick-efi/) |
| **Lenovo TianYi 510S 07ICB** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-Tianyi-Desktop-Intel-Hackintosh-EFI/releases/download/latest/Lenovo-TianYi-510S-07ICB-EFI.7z) · [Details](https://ocboot.com/lenovo-tianyi-510s-07icb-efi/) |

## Model Notes & BIOS Settings

### Lenovo Tianyi 510Pro-141MB

EFI for Lenovo Tianyi 510Pro-141MB Desktop (i5-10400) running macOS Sonoma.

### Lenovo Tianyi 510Pro-15ICK

Standard Lenovo commercial desktop with 9th Gen iGPU-only setup and HDMI output.

Replacing the wireless card with a Broadcom BCM94360 is recommended. Only HDMI monitor connections are supported.

### Lenovo TianYi 510S 07ICB

For Lenovo TianYi 510S (8th/9th Gen CPUs), tested on macOS Sonoma 14 and Sequoia 15. Uses direct HDMI output; VGA is not supported.

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/Lenovo-Tianyi-Desktop-Intel-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
