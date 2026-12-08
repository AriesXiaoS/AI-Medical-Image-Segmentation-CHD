<div align="center">

# Medical Image AI Automatic Segmentation Software

## Congenital Heart Disease (CHD) Segmentation Release Page

**SJTU EIEE Lab426**

[简体中文](README.md) | English

</div>

---

> **Important notice**  
> Devices with a current CHD module license can install this update directly. Users with an older per-model license file need to request a new license.
>
> The current software no longer provides a 14-day free trial on first installation. Academic users can contact us for free license activation/authorization.

## Product Overview

AI Medical Image Segmentation CHD is a desktop workflow for pediatric CHD image analysis, covering automatic localization, AI segmentation, 3D reconstruction, label editing, and disease-specific analysis.

| Current version | Platforms | Maintainer | License flow |
| --- | --- | --- | --- |
| `v0.5.6` | Windows 10 / 11 (64-bit), macOS 15.0 or newer (Apple Silicon) | SJTU EIEE Lab426 | License request file + signed CHD module license |

![AI Medical Image Segmentation CHD main interface](images/HeartDisplay.png)

## Capabilities

| Capability | Description |
| --- | --- |
| AI segmentation | Automatic heart localization and segmentation of seven cardiac and great-vessel structures for CHD. |
| 3D reconstruction | Multi-label 3D mesh display with rotation animation, screenshots, and video recording for reporting. |
| Label editing | Brush editing, single-label cleanup, connected-component selection, and geodesic-distance auto fill. |
| TAPVC analysis | TAPVC-PPVO risk stratification, area/perimeter calculation, and data export. |
| ToF / Ao modules | Support for pulmonary valve intervention assessment and aortic coarctation analysis. |
| Aortic patch design | Normal aorta prediction and manual sculpting, deformable vessel matching, automatic cut extension, vessel unfolding, and 2D patch template export. |

## Demo Videos

| Demo | Video Link |
| --- | --- |
| Basic usage | [bilibili](https://www.bilibili.com/video/BV1wFu2zGEYs) |
| CHD segmentation + TAPVC prognosis | [bilibili](https://www.bilibili.com/video/BV1wFu2zGEYs?p=2) |

## Download The Latest Version

[View the v0.5.6 release notes (Chinese)](release_history.md)

> Please check your hardware before downloading. AI inference depends on VRAM, memory, OS version, and drivers.  
> The extraction code for all packages is **sjtu**.

### Windows Version

Supported systems: Windows 10 / 11 (64-bit)

| Version Type | Download Link | Extraction Code | MD5 Checksum |
| --- | --- | --- | --- |
| Standard Installer (`win64-cuda.zip`) | [Baidu Netdisk](https://pan.baidu.com/s/1uq5-M17Qs9fwG6Gwi4E77g?pwd=sjtu) | **sjtu** | `b9bba35a7f3aa8c56b8c219ae3fc43b8` |

### macOS Version

Supports macOS 15.0 or newer (Apple Silicon).

| Version Type | Download Link | Extraction Code | MD5 Checksum |
| --- | --- | --- | --- |
| DMG Installer (`macos-arm64.dmg`) | [Baidu Netdisk](https://pan.baidu.com/s/1rAZnsCl0v4F--8TOi5G54g?pwd=sjtu) | **sjtu** | `a2b0d87e357620540f2d94173c9d5386` |

> Note: The current macOS DMG uses ad-hoc signing. On first launch, allow it in System Settings -> Privacy & Security.

### Verify File Integrity

If installation fails or the app behaves unexpectedly on first launch, verify the downloaded file first.

| System | Command |
| --- | --- |
| Windows | `certutil -hashfile "your_file_name" MD5` |
| macOS | `md5 /file_path/file_name` |

## Install And Start

1. Windows users with NVIDIA GPUs should install the latest [NVIDIA driver](https://www.nvidia.cn/geforce/drivers/) first.
2. On Windows, extract the ZIP and run the included `.exe` installer. On macOS, open the DMG and drag the app to Applications. Installing on an SSD can improve loading times.
3. Open the app, select medical image data, and enter the segmentation workflow.
4. Run heart localization, then run the seven-class CHD segmentation. After segmentation and 3D reconstruction, open the relevant disease-specific analysis module as needed.

> First launch and first inference may take longer while models initialize. Please wait until model loading is complete.

## System Requirements And Inference Time

### System Requirements

| System | Runtime | AI Inference |
| --- | --- | --- |
| Windows 10 / 11 | 8GB RAM or more, 16GB recommended | NVIDIA GeForce RTX 20 Series or newer GPU required |
| macOS Apple Silicon | macOS 15.0 or newer | Apple Silicon supported |

### NVIDIA GPU Guidance

- Install the latest NVIDIA driver before running the Windows CUDA build.
- Insufficient VRAM can noticeably affect model loading and inference experience.
- At least 8GB of VRAM is recommended, with an RTX 5060 8GB or better.

### Graphics Card Performance Reference

| Graphics Card | FP32 | Percentage | Reference Price (CNY) |
| --- | --- | --- | --- |
| RTX 5090 | 104.75 | 126.8% | 20000 |
| RTX 4090 | 82.58 | 100% | |
| RTX 5080 | 56.28 | 68.2% | 11000 |
| RTX 4080 | 48.74 | 59.0% | |
| RTX 5070 | 30.97 | 37.5% | 5000 |
| RTX 5060 | 23.22 | 28.1% | 2500 |
| RTX 4060 | 15.11 | 18.3% | |
| RTX 3060 | 14.22 | 17.2% | |
| RTX 2060 | 7.18 | 8.7% | |

### Inference Time Reference

| Device | Time | Multiplier | Note |
| --- | --- | --- | --- |
| RTX 5090 | 1.8s | 1x | Top-tier GPU |
| RTX 5060 | 30s | 16.7x | Entry-level GPU |
| CPU: 9800X3D | 62s | 34.4x | Mid-to-high-end CPU |
| CPU: 5600X | 142s | 78.9x | Low-end CPU, typical for many workstations |
| M2 (8+10) | 149s | 82.8x | Apple Silicon |
| M4 (10+10) | 70s | 38.9x | Apple Silicon |
| M5 Pro (18+20) | 12s | 6.7x | Apple Silicon |

<small>Note: CPU inference time is also affected by memory performance and is for reference only.</small>

## License File Authorization

> **Free license available for academic use.**

1. After opening the app, go to Settings - General - License Request to export a `.aimsreq` license request file. On the unlicensed page, click `Apply for License`.
2. Send the `.aimsreq` file to `cqsunxiao@sjtu.edu.cn` and describe your academic use case.
3. After receiving the `.aimslic` signed license, import it in the app to complete machine binding and authorization.

## Full Release History

The full release history is maintained locally in this repository, including release notes, platform packages, extraction codes, and MD5 checksums. Download entries before `v0.3.0` are marked as deprecated.

[View full release history](release_history.md)

## Contact Us

- Email: cqsunxiao@sjtu.edu.cn
- This software is intended for research and academic assistance only. It does not replace clinical diagnosis or treatment decisions.
