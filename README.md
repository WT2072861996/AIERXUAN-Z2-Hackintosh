# 🖥️ AIERXUAN Z-2 · OpenCore Hackintosh

**Intel Core i7-8750H · UHD Graphics 630 · Coffee Lake-H · macOS Sonoma 14 · OpenCore 1.0.x**

<div align="center">

![CPU](https://img.shields.io/badge/CPU-i7_8750H_Coffee_Lake-0071C5?style=flat-square)
![GPU](https://img.shields.io/badge/GPU-UHD_630-0071C5?style=flat-square)
![RAM](https://img.shields.io/badge/RAM-16_GB_DDR4-8B5CF6?style=flat-square)
![OpenCore](https://img.shields.io/badge/OpenCore-1.0.x-9cf?style=flat-square)
![Chipset](https://img.shields.io/badge/Chipset-HM370-00A3E0?style=flat-square)
![macOS](https://img.shields.io/badge/macOS-Sonoma_14-0071BC?style=flat-square)
![Status](https://img.shields.io/badge/Status-Working-brightgreen?style=flat-square)

**[🖥️ 硬件配置](#-硬件配置) · [⚙️ BIOS 设置](#%EF%B8%8F-bios-设置) · [✅ 驱动状态](#-驱动状态) · [📦 EFI 配置](#-efi-配置) · [🚀 快速开始](#-快速开始)**

</div>

---

## 🖥️ 硬件配置

| 组件 | 型号 | 规格 | 驱动情况 |
|:-----|:-----|:-----|:--------:|
| **型号** | AIERXUAN AIERXUAN Z-2 | 蓝天/Clevo 模具笔记本 | ✅ |
| **主板** | AIERXUAN Z-2 | HM370 (Coffee Lake-H) | ✅ |
| **CPU** | Intel Core i7-8750H | 6C/12T @ 2.20-4.10 GHz | ✅ 睿频正常 |
| **核显** | Intel UHD Graphics 630 | 8086-3E9B | ✅ 硬件加速 |
| **独显** | NVIDIA GeForce GTX 1050 Ti | 10DE-1C8C | ❌ SSDT 屏蔽 |
| **内存** | DDR4 SO-DIMM | 16 GB | ✅ |
| **存储** | Colorful SL500 | 720 GB SATA SSD | ✅ (AHCI 模式) |
| **声卡** | Realtek ALC269 | HDA: 10EC-0269 | ✅ |
| **有线网卡** | Realtek RTL8168 | 10EC-8168 | ✅ |
| **Wi-Fi** | Intel Wireless-AC 9462 | 8086-A370 | ⚠️ 需 AirportItlwm |
| **蓝牙** | Intel 无线 Bluetooth | 8087-0AAA | ⚠️ 需 IntelBluetoothFirmware |
| **触控板** | Synaptics SMBus TouchPad | SYN1223 | ⚠️ 需 VoodooSMBus |
| **键盘** | PS/2 标准键盘 | MSFT0001 | ✅ |
| **SD 读卡器** | Realtek PCIE CardReader | 10EC-5287 | ⚠️ 需 Sinetek-rtsx |
| **显示屏** | 15.6" IPS | 1920×1080 | ✅ |

---

## ✅ 驱动状态

| 功能 | 状态 | 功能 | 状态 |
|:-----|:---:|:-----|:---:|
| **UHD 630 核显** | ✅ | **GPU 硬件加速** | ✅ |
| **Realtek ALC269 声卡** | ✅ | **Realtek RTL8168 有线网卡** | ✅ |
| **USB 2.0/3.0** | ✅ | **SATA SSD** | ✅ (TRIM) |
| **CPU 睿频** | ✅ | **XCPM 电源管理** | ✅ |
| **PS/2 键盘** | ✅ | **HDMI 视频输出** | ✅ |
| **睡眠/唤醒** | ✅ | **NVRAM** | ✅ |
| **Wi-Fi (Intel 9462)** | ⚠️ | **蓝牙 (Intel)** | ⚠️ |
| **触控板 (Synaptics)** | ⚠️ | **SD 读卡器** | ⚠️ |
| **GTX 1050 Ti 独显** | ❌ | | |

---

## ⚙️ BIOS 设置

| 设置 | 值 | 说明 |
|:-----|:---:|:-----|
| **SATA Mode** | AHCI | 必须从 RAID 改为 AHCI |
| **Secure Boot** | Disabled | macOS 不支持 |
| **Fast Boot** | Disabled | 避免启动问题 |
| **VT-x** | Enabled | 虚拟机支持 |
| **VT-d** | Disabled | 或添加 `dart=0` |
| **UEFI Boot** | Enabled | |
| **DVMT Pre-Alloc** | 64MB+ | 核显必需 |

---

## 📦 EFI 配置

### Kexts 清单

```
EFI/OC/Kexts/
├── Lilu.kext                   ✅ 内核补丁框架
├── VirtualSMC.kext             ✅ SMC 模拟
├── WhateverGreen.kext          ✅ GPU 补丁
├── AppleALC.kext               ✅ 声卡驱动
├── RealtekRTL8111.kext         ✅ 有线网卡驱动
├── USBPorts.kext               ✅ USB 定制映射
├── VoodooPS2Controller.kext    ✅ PS/2 键盘
├── VoodooSMBus.kext            ✅ Synaptics 触控板
├── SMCBatteryManager.kext      ✅ 电池传感器
├── SMCProcessor.kext           ✅ CPU 传感器
├── SMCSuperIO.kext             ✅ 风扇/温度
├── SMCLightSensor.kext         ✅ 环境光传感器
├── BrightnessKeys.kext         ✅ 亮度按键
├── ECEnabler.kext              ✅ 嵌入式控制器
├── Sinetek-rtsx.kext           ✅ SD 读卡器
└── RestrictEvents.kext         ✅ 事件限制
```

### SSDT 热补丁

```
EFI/OC/ACPI/
├── SSDT-PLUG.aml       ✅ CPU 电源管理 (XCPM)
├── SSDT-EC.aml         ✅ EC 仿冒 (Coffee Lake 必需)
├── SSDT-PNLF.aml       ✅ 背光控制
├── SSDT-USBX.aml       ✅ USB 电源属性
├── SSDT-SBUS.aml       ✅ SMBus 支持
├── SSDT-MCHC.aml       ✅ MCHC 仿冒
├── SSDT-HPET.aml       ✅ HPET IRQ 修复
├── SSDT-RTC0.aml       ✅ RTC 兼容性
├── SSDT-DMAC.aml       ✅ DMA 控制器修复
├── SSDT-UNC.aml        ✅ 不可靠设备修复
└── SSDT-PS2.aml        ✅ PS/2 键盘
```

### Drivers

| Driver | 说明 |
|:-------|:----:|
| HfsPlus.efi | HFS+ 文件系统支持 |
| OpenRuntime.efi | OpenCore 运行时环境 |
| OpenCanopy.efi | 图形引导界面 |
| ResetNvramEntry.efi | NVRAM 重置入口 |

---

## 🚀 快速开始

### 1️⃣ BIOS 配置

1. 开机按 F2 进入 BIOS
2. **SATA Mode 必须从 RAID 改为 AHCI**（否则无法识别硬盘）
3. 按上述表格配置其他选项
4. 按 F10 保存退出

### 2️⃣ EFI 部署

```bash
# 挂载 USB 的 EFI 分区
diskutil list
sudo diskutil mount diskXs1

# 复制 EFI 文件夹
cp -R EFI /Volumes/EFI/
```

### 3️⃣ 生成三码（重要！）

使用 GenSMBIOS 或 OCAT 生成自己的 SMBIOS 序列号，不要直接使用本仓库的三码。

### 4️⃣ 安装 macOS Sonoma 14

1. 制作 macOS Sonoma 安装 U 盘
2. 替换 U 盘 EFI 分区中的 EFI 文件夹
3. 从 USB 启动 → 选择「Install macOS」
4. 按提示完成安装（约 2-3 次重启）
5. 安装完成后将 EFI 复制到硬盘 EFI 分区

---

## 🔧 注意事项

- **AIERXUAN Z-2** 是蓝天/Clevo 模具笔记本，HM370 芯片组 + Coffee Lake-H CPU
- **NVIDIA GTX 1050 Ti** 在 macOS 下不支持，已通过 SSDT 屏蔽省电
- Intel AC 9462 Wi-Fi 使用 **AirportItlwm**（需对应 macOS 版本的构建）
- Realtek ALC269 声卡 layout-id 已配置，如无声可尝试其他 layout-id
- SATA 模式必须设为 **AHCI**，RAID 模式无法识别
- ⚠️ **自行生成三码后再使用，不要直接使用本仓库的序列号**

---

## 📄 许可证

MIT License — 仅供学习和研究

> ⚠️ 在非 Apple 硬件上安装 macOS 可能违反 EULA

---

<p align="center">
  <b>为 Hackintosh 社区贡献 ❤️</b><br/>
  <sub>AIERXUAN Z-2 · OpenCore 1.0.x · macOS Sonoma 14</sub>
</p>
