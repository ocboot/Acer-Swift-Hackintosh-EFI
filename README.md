# Acer Swift — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-Intel-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-2-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **Acer Swift** (Laptop, Intel).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **Acer Swift SF314-52 SF514-52T** | - | - | macOS | [Download 7z](https://github.com/ocboot/Acer-Swift-Hackintosh-EFI/releases/download/latest/Acer-Swift-SF314-52-SF514-52T-EFI.7z) · [Details](https://ocboot.com/acer-swift-sf314-52-sf514-52t-efi/) |
| **Acer Swift SF514-54GT** | - | - | macOS | [Download 7z](https://github.com/ocboot/Acer-Swift-Hackintosh-EFI/releases/download/latest/Acer-Swift-SF514-54GT-EFI.7z) · [Details](https://ocboot.com/acer-swift-sf514-54gt-efi/) |

## Model Notes & BIOS Settings

### Acer Swift SF314-52 SF514-52T

Never seen such a terrible BIOS — adding an OpenCore boot entry makes it impossible to enter BIOS, though you can still press F12 to pick the Hackintosh boot entry. Speechless!

To disable Secure Boot in BIOS, you must first set a password and clear Secure Boot keys before you can disable Secure Boot under BOOT. Hackintoshing this laptop isn't hard, the BIOS is what drives you crazy — think carefully before installing! First time seeing a BIOS like this!

Maximum supported macOS is Ventura. Notes: this is a 7th Gen CPU; the microphone does not work, external display output is untested, and everything else is fairly complete.

Possibly compatible:

Swift 3 SF314-52G

Swift 5 SF514-52T

Swift 3 SF315-51 / SF315-51G

### Acer Swift SF514-54GT

Especially important — you must enable BIOS Advanced mode (mandatory! Otherwise storage mode cannot be changed!):

How to unlock the Advanced menu:

1. Press the power button, then press F2 to enter BIOS.

2. Hold the Fn key, press Tab followed by the letter keys asdfgho in sequence, release Fn, then press F10 to save BIOS settings and reboot (do NOT hold the power button to shut down and power back on during the F10 reboot).

3. Press the power button and press F2 to enter BIOS again, and the Advanced menu will appear. (After another BIOS reboot, the Advanced menu hides again, so repeat the steps above to reveal it whenever needed.)

Once the Advanced menu is unlocked, change storage mode to AHCI under Main, and disable Secure Boot under the Boot menu.

This EFI only supports the i5-1035G1 variant; other CPU variants of this model are untested. External display output does not work on SONOMA (you can try Monterey instead). Bluetooth may fail to connect to certain devices.

Compatible:

Swift 5 SF514-54T

Swift 5 SF514-54G

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/Acer-Swift-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
