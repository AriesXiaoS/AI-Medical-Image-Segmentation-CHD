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
| `v0.5.15` | Windows 10 / 11 (64-bit), macOS 15.0 or newer (Apple Silicon) | SJTU EIEE Lab426 | License request file + signed CHD module license |

![AI Medical Image Segmentation CHD main interface](images/HeartDisplay.png)

## Capabilities

| Capability | Description |
| --- | --- |
| AI segmentation | Automatic heart localization. CHD segmentation identifies the four heart chambers, myocardium, aorta, and pulmonary artery. TAPVC segmentation also labels the pulmonary veins as an eighth structure. |
| 3D reconstruction | Consistent label colors across 2D slices and 3D meshes, adjustable mesh opacity, rotation animations, screenshots, and video recording. |
| Label editing | Brush editing, single-label cleanup, connected-component selection, and geodesic-distance auto fill. |
| TAPVC analysis | Risk stratification and prediction for postoperative pulmonary venous obstruction (PPVO) in supracardiac TAPVC, plus area and perimeter measurements and data export. |
| ToF / Ao modules | Support for pulmonary valve intervention assessment and aortic coarctation analysis. |
| Aortic patch design | Normal aorta prediction and manual sculpting, deformable vessel matching, automatic cut extension, vessel unfolding, and 2D patch template export. |

## CHD Demo Videos

| Demo | Video Link |
| --- | --- |
| Basic operations | [bilibili](https://www.bilibili.com/video/BV1wFu2zGEYs/?p=1) |
| TAPVC-PPVO risk prediction | [bilibili](https://www.bilibili.com/video/BV1wFu2zGEYs/?p=2) |
| Aortic patch design | [bilibili](https://www.bilibili.com/video/BV1wFu2zGEYs/?p=3) |
| Preprocedural measurements for ToF-TPVR | [bilibili](https://www.bilibili.com/video/BV1wFu2zGEYs/?p=4) |

## Download The Latest Version

[View the v0.5.15 release notes (Chinese)](release_history.md)

> Please check your hardware before downloading. AI inference depends on VRAM, memory, OS version, and drivers.  
> The Baidu Netdisk extraction code is **sjtu**.

### Windows Version

Supported systems: Windows 10 / 11 (64-bit)

| Version Type | Download Link | Baidu Netdisk Code | MD5 Checksum |
| --- | --- | --- | --- |
| Standard Installer (`win64-cuda.zip`) | [Baidu Netdisk](https://pan.baidu.com/s/1yLu13Ru3Q8xTPBPbDVDNmg?pwd=sjtu) · [Google Drive](https://drive.google.com/file/d/1aFxwVO0-lDBHJBQTCfoKqr0mzNjk03Es/view?usp=sharing) | **sjtu** | `dd00011c146e4688856de917ff706c9e` |

### macOS Version

Supports macOS 15.0 or newer (Apple Silicon).

| Version Type | Download Link | Baidu Netdisk Code | MD5 Checksum |
| --- | --- | --- | --- |
| DMG Installer (`macos-arm64.dmg`) | [Baidu Netdisk](https://pan.baidu.com/s/18VipFB07kNEWMDnLPaFz-A?pwd=sjtu) · [Google Drive](https://drive.google.com/file/d/1DoXVbYiz19Lne9Zro0H66wLDHEXhorFm/view?usp=sharing) | **sjtu** | `6f7a558563b0badf5e8f16283893475a` |

### Verify File Integrity

If installation fails or the app behaves unexpectedly on first launch, verify the downloaded file first.

| System | Command |
| --- | --- |
| Windows | `certutil -hashfile "your_file_name" MD5` |
| macOS | `md5 /file_path/file_name` |

## Install And Start

1. Windows users with NVIDIA GPUs should install the latest [NVIDIA driver](https://www.nvidia.cn/geforce/drivers/) first.
2. On Windows, extract the ZIP and run the `.exe` installer in the folder named after the archive. On macOS, open the DMG and drag the app to Applications. Installing on an SSD can improve loading times.
3. Open the app, select medical image data, and enter the segmentation workflow.
4. Run heart localization, then choose a segmentation model. Select “CHD segmentation (7 structures)” for the heart and great vessels or “TAPVC segmentation (8 structures)” to include the pulmonary veins.
5. After 3D reconstruction, open the relevant disease-specific analysis module as needed.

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
| RTX 5090 | 5.5s | 1x | Top-tier GPU |
| CPU: 9800X3D | 62s | 11.3x | Mid-to-high-end CPU |
| CPU: 5600X | 142s | 25.8x | Low-end CPU, typical for many workstations |
| M5 Pro (18+20) | 15s | 2.7x | Apple Silicon |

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
