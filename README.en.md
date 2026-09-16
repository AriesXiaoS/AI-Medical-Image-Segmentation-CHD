<div align="center">

# Medical Image AI Automatic Segmentation Software

## Congenital Heart Disease (CHD) Segmentation Release Page

**SJTU EIEE Lab426**

[简体中文](README.md) | English

</div>

---

> **Important notice**  
> The underlying software has been refactored and upgraded. Previous software versions are no longer maintained or recommended for use. Existing users need to download and install the latest version again, then submit a new software license request.  
> The current software no longer provides a 14-day free trial on first installation. Academic users can contact us for free license activation/authorization.

## Product Overview

AI Medical Image Segmentation CHD is a desktop workflow for pediatric CHD image analysis, covering automatic localization, AI segmentation, 3D reconstruction, label editing, and disease-specific analysis.

| Current version | Platforms | Maintainer | License flow |
| --- | --- | --- | --- |
| `v0.3.1` | Windows 10 / 11, macOS Apple Silicon | SJTU EIEE Lab426 | License request file + signed license |

![AI Medical Image Segmentation CHD main interface](images/HeartDisplay.png)

## Capabilities

| Capability | Description |
| --- | --- |
| AI segmentation | Heart localization plus CHD, TAPVC, ToF, CoA, and related disease-specific workflows. |
| 3D reconstruction | Multi-label 3D mesh display with rotation animation, screenshots, and video recording for reporting. |
| Label editing | Brush editing, single-label cleanup, connected-component selection, and geodesic-distance auto fill. |
| TAPVC analysis | TAPVC-PPVO risk stratification, area/perimeter calculation, and data export. |
| ToF / Ao modules | Support for pulmonary valve intervention assessment and aortic coarctation analysis. |
| Aortic patch design | Includes an aortic patch design module for complex 3D structural processing. |

## Demo Videos

| Demo | Video Link |
| --- | --- |
| Basic usage | [bilibili](https://www.bilibili.com/video/BV1wFu2zGEYs) |
| CHD segmentation + TAPVC prognosis | [bilibili](https://www.bilibili.com/video/BV1wFu2zGEYs?p=2) |

## Download The Latest Version

> Please check your hardware before downloading. AI inference depends on VRAM, memory, OS version, and drivers.  
> The extraction code for all packages is **sjtu**.

### Windows Version

Supported systems: Windows 10 / 11 (64-bit)

| Version Type | Download Link | Extraction Code | MD5 Checksum |
| --- | --- | --- | --- |
| Standard Installer (`win64-cuda`) | [SJTU Drive](https://pan.sjtu.edu.cn/web/share/d6a40761e0d308ee24bdc46d743d3abc) ｜ [Baidu Netdisk](https://pan.baidu.com/s/1spcwcEoaqnbgIzpxZD_6Rw?pwd=sjtu) ｜ [Google Drive](https://drive.google.com/file/d/12mcWD5ZLQj3hfBv8Q-lyY0yNAtjhBfa9/view?usp=sharing) | **sjtu** | `63da0b9a6c3e7f547bfce90a7dcb8cd1` |
| Portable Package (`win64-cuda-Portable`) | [SJTU Drive](https://pan.sjtu.edu.cn/web/share/a4d7a2f441b5b2db4ff7cf7504c1281b) | **sjtu** | `6697e866a2e5dfb898e2ed83dba861cb` |

### macOS Version

Supported systems: macOS 14.0 or newer (Apple Silicon)

| Version Type | Download Link | Extraction Code | MD5 Checksum |
| --- | --- | --- | --- |
| DMG Installer (`macos-arm64.dmg`) | [SJTU Drive](https://pan.sjtu.edu.cn/web/share/8eec5f6624d26aeaf7af6f65d8f39fdb) ｜ [Baidu Netdisk](https://pan.baidu.com/s/1BedEDXrEhkE2tg9umJTBiQ?pwd=sjtu) ｜ [Google Drive](https://drive.google.com/file/d/1KJDtqjrPEOfODxxmVq9zjeMCb3Lbe8h2/view?usp=sharing) | **sjtu** | `7050886a5b3c163b7e5560450b17d02e` |

> Note: The current macOS DMG uses ad-hoc signing. On first launch, allow it in System Settings -> Privacy & Security.

### Verify File Integrity

If installation fails or the app behaves unexpectedly on first launch, verify the downloaded file first.

| System | Command |
| --- | --- |
| Windows | `certutil -hashfile "your_file_name" MD5` |
| macOS | `md5 /file_path/file_name` |

## Install And Start

1. Windows users with NVIDIA GPUs should install the latest [NVIDIA driver](https://www.nvidia.cn/geforce/drivers/) first.
2. Run the installer. Installing on an SSD is recommended for better loading performance.
3. Open the app, select medical image data, and enter the segmentation workflow.
4. Run heart localization first, then choose CHD / TAPVC / ToF / CoA or related models for segmentation and analysis.

> First launch and first inference may take longer while models initialize. Please wait until model loading is complete.

## System Requirements And Inference Time

### System Requirements

| System | Runtime | AI Inference |
| --- | --- | --- |
| Windows 10 / 11 | 8GB RAM or more, 16GB recommended | Dedicated NVIDIA GPU recommended |
| macOS Apple Silicon | macOS 14.0 or newer | Apple Silicon supported |

### NVIDIA GPU Guidance

- Install the latest NVIDIA driver before running the Windows CUDA build.
- Insufficient VRAM can noticeably affect model loading and inference experience.
- At least 8GB VRAM is recommended. GTX 1060 6G can barely run; RTX 5060 8G or better is recommended.
- CPU inference is available, but usually takes longer and is sensitive to memory performance.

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
| GTX 1060 | 4.3 | 5.3% | |

### Inference Time Reference

| Device | Time | Multiplier | Note |
| --- | --- | --- | --- |
| RTX 5090 | 1.8s | 1x | Top-tier GPU |
| RTX 5060 | 30s | 16.7x | Entry-level GPU |
| CPU: 9800X3D | 62s | 34.4x | Mid-to-high-end CPU |
| CPU: 5600X | 142s | 78.9x | Low-end CPU, typical for many workstations |
| M2 (8+10) | 149s | 82.8x | Apple Silicon |
| M4 (10+10) | 70s | 38.9x | Apple Silicon |
| M5 Pro (18+20) | 30s | 16.7x | Apple Silicon |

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
