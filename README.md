# Hackintosh EFI for Gigabyte H110M-S2H + Intel Core i5-6400 + AMD RX 470

[![macOS](https://img.shields.io/badge/macOS-Big%20Sur%2011.x-blue)](https://www.apple.com/macos/big-sur/)
[![OpenCore](https://img.shields.io/badge/OpenCore-0.9.x-green)](https://github.com/acidanthera/OpenCorePkg)
[![License](https://img.shields.io/badge/License-MIT-purple.svg)](LICENSE)

> **English version below | Phiên bản tiếng Anh bên dưới**

---

## 🇻🇳 Tiếng Việt

### 🖥️ Cấu hình hệ thống

| Thành phần | Thông số kỹ thuật |
|------------|-------------------|
| **CPU** | Intel Core i5-6400 (Skylake) - 4 nhân/4 luồng @ 2.7-3.3GHz |
| **Bo mạch chủ** | Gigabyte GA-H110M-S2H (Intel H110 Chipset) |
| **RAM** | 16GB DDR4 (8GB Kingmax + 8GB Team Group) |
| **GPU** | AMD Radeon RX 470 4GB (Polaris 10) |
| **Âm thanh** | Realtek ALC887 |
| **Mạng** | Realtek PCIe Gigabit Ethernet |
| **BIOS** | AMI UEFI (04/11/2018) |

### ✅ Những gì hoạt động

- ✅ **macOS Big Sur 11.x** - Hoàn toàn ổn định
- ✅ **GPU Acceleration** - AMD RX 470 hỗ trợ đầy đủ Metal/OpenCL
- ✅ **Audio** - ALC887 hoạt động với AppleALC
- ✅ **Ethernet** - Realtek Gigabit LAN
- ✅ **USB Ports** - Tất cả cổng USB 2.0/3.0
- ✅ **Bluetooth** - Với kext Intel Bluetooth
- ✅ **WiFi** - Với kext AirportBrcmFixup (card WiFi tương thích)
- ✅ **HDMI/DisplayPort Audio** - Âm thanh qua GPU
- ✅ **Power Management** - Intel SpeedStep
- ✅ **CPU Temperature** - VirtualSMC sensors

### ❌ Những gì chưa hoạt động

- ❌ **Sleep/Wake** - Hibernate không hoạt động đúng

### 📋 Kext được sử dụng

| Kext | Mục đích |
|------|----------|
| **Lilu.kext** | Kernel patching platform |
| **WhateverGreen.kext** | Graphics patching |
| **AppleALC.kext** | Audio support (layout-id: 1) |
| **VirtualSMC.kext** | SMC emulation |
| **SMCProcessor.kext** | CPU temperature monitoring |
| **SMCSuperIO.kext** | IO monitoring |
| **IntelMausi.kext** | Intel Ethernet |
| **RealtekRTL8111.kext** | Realtek Ethernet |
| **USBToolBox.kext** | USB port mapping |
| **IntelBluetoothFirmware.kext** | Intel Bluetooth |
| **IntelBTPatcher.kext** | Bluetooth patches |
| **AirportBrcmFixup.kext** | Broadcom WiFi support |
| **BrcmPatchRAM3.kext** | Broadcom Bluetooth |

### 🔧 ACPI Patches

- **SSDT-EC.aml** - Embedded Controller fix
- **SSDT-HPET.aml** - HPET patches for audio
- **SSDT-PLUG.aml** - CPU power management
- **SSDT-USBX.aml** - USB power delivery

### 📖 Hướng dẫn cài đặt

1. **Chuẩn bị**:
   - Tải macOS Big Sur từ App Store
   - USB 16GB trở lên
   - Backup dữ liệu quan trọng

2. **Tạo USB Boot**:
   - Format USB thành Mac OS Extended (Journaled)
   - Sử dụng Terminal để tạo installer
   - Copy thư mục EFI vào USB

3. **Cài đặt BIOS**:
   - Disable Secure Boot
   - Enable UEFI Mode
   - Disable CSM
   - Set SATA Mode = AHCI
   - Disable VT-d (nếu có)

4. **Cài đặt macOS**:
   - Boot từ USB
   - Chọn "Install macOS Big Sur"
   - Tiến hành cài đặt như bình thường

### ⚡ Tối ưu hóa

- **NVRAM**: Reset NVRAM nếu gặp vấn đề boot
- **SIP**: System Integrity Protection đã được disable
- **USB Mapping**: Đã map chính xác tất cả cổng USB
- **Audio Layout**: Layout-id được set thành 1 cho ALC887

### 🔍 Khắc phục sự cố

**Không boot được:**

- Kiểm tra BIOS settings
- Reset NVRAM
- Kiểm tra USB tạo đúng cách

**Không có âm thanh:**

- Kiểm tra layout-id trong config.plist
- Restart coreaudiod service

**GPU không hoạt động:**

- Kiểm tra WhateverGreen.kext
- Verify SMBIOS settings

### 📝 Credits

- [Acidanthera](https://github.com/acidanthera) - OpenCore & Kexts
- [Dortania OpenCore Guide](https://dortania.github.io/OpenCore-Install-Guide/)
- [r/hackintosh](https://www.reddit.com/r/hackintosh/) - Community support

---

## 🇺🇸 English

### 🖥️ System Configuration

| Component | Specifications |
|-----------|----------------|
| **CPU** | Intel Core i5-6400 (Skylake) - 4 cores/4 threads @ 2.7-3.3GHz |
| **Motherboard** | Gigabyte GA-H110M-S2H (Intel H110 Chipset) |
| **RAM** | 16GB DDR4 (8GB Kingmax + 8GB Team Group) |
| **GPU** | AMD Radeon RX 470 4GB (Polaris 10) |
| **Audio** | Realtek ALC887 |
| **Network** | Realtek PCIe Gigabit Ethernet |
| **BIOS** | AMI UEFI (04/11/2018) |

### ✅ What's Working

- ✅ **macOS Big Sur 11.x** - Fully stable
- ✅ **GPU Acceleration** - AMD RX 470 full Metal/OpenCL support
- ✅ **Audio** - ALC887 working with AppleALC
- ✅ **Ethernet** - Realtek Gigabit LAN
- ✅ **USB Ports** - All USB 2.0/3.0 ports
- ✅ **Bluetooth** - With Intel Bluetooth kext
- ✅ **WiFi** - With AirportBrcmFixup (compatible cards)
- ✅ **HDMI/DisplayPort Audio** - GPU audio output
- ✅ **Power Management** - Intel SpeedStep
- ✅ **CPU Temperature** - VirtualSMC sensors

### ❌ What's Not Working

- ❌ **Sleep/Wake** - Hibernate not working properly

### 📋 Kexts Used

| Kext | Purpose |
|------|---------|
| **Lilu.kext** | Kernel patching platform |
| **WhateverGreen.kext** | Graphics patching |
| **AppleALC.kext** | Audio support (layout-id: 1) |
| **VirtualSMC.kext** | SMC emulation |
| **SMCProcessor.kext** | CPU temperature monitoring |
| **SMCSuperIO.kext** | IO monitoring |
| **IntelMausi.kext** | Intel Ethernet |
| **RealtekRTL8111.kext** | Realtek Ethernet |
| **USBToolBox.kext** | USB port mapping |
| **IntelBluetoothFirmware.kext** | Intel Bluetooth |
| **IntelBTPatcher.kext** | Bluetooth patches |
| **AirportBrcmFixup.kext** | Broadcom WiFi support |
| **BrcmPatchRAM3.kext** | Broadcom Bluetooth |

### 🔧 ACPI Patches

- **SSDT-EC.aml** - Embedded Controller fix
- **SSDT-HPET.aml** - HPET patches for audio
- **SSDT-PLUG.aml** - CPU power management
- **SSDT-USBX.aml** - USB power delivery

### 📖 Installation Guide

1. **Preparation**:
   - Download macOS Big Sur from App Store
   - 16GB+ USB drive
   - Backup important data

2. **Create USB Installer**:
   - Format USB to Mac OS Extended (Journaled)
   - Use Terminal to create installer
   - Copy EFI folder to USB

3. **BIOS Settings**:
   - Disable Secure Boot
   - Enable UEFI Mode
   - Disable CSM
   - Set SATA Mode = AHCI
   - Disable VT-d (if available)

4. **Install macOS**:
   - Boot from USB
   - Select "Install macOS Big Sur"
   - Follow normal installation process

### ⚡ Optimizations

- **NVRAM**: Reset NVRAM if boot issues occur
- **SIP**: System Integrity Protection disabled
- **USB Mapping**: All USB ports properly mapped
- **Audio Layout**: Layout-id set to 1 for ALC887

### 🔍 Troubleshooting

**Won't boot:**

- Check BIOS settings
- Reset NVRAM
- Verify USB creation

**No audio:**

- Check layout-id in config.plist
- Restart coreaudiod service

**GPU not working:**

- Verify WhateverGreen.kext
- Check SMBIOS settings

### 🏆 Acknowledgments

- [Acidanthera](https://github.com/acidanthera) - OpenCore & Kexts
- [Dortania OpenCore Guide](https://dortania.github.io/OpenCore-Install-Guide/)
- [r/hackintosh](https://www.reddit.com/r/hackintosh/) - Community support

---

## ⚠️ Disclaimer

This EFI configuration is provided for educational purposes only. Use at your own risk. Always backup your data before attempting any modifications.

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
