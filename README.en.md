# Medical Image AI Automatic Segmentation Software - SJTU Lab426
# Congenital Heart Disease (CHD) Segmentation

[简体中文](README.md) | English

 ![HeartDisplay](images/HeartDisplay.png) 

### Demonstration Videos
|   Demo   |   Video Link   | 
| ---- | ---- |
| Basic Usage | [bilibili](https://www.bilibili.com/video/BV1wFu2zGEYs)  | 
| CHD Segmentation + TAPVC Prognosis | [bilibili](https://www.bilibili.com/video/BV1wFu2zGEYs?p=2)    | 

### System Requirements
| System  | Software Operation | AI Inference |
| ------- | ------- |  ------- |
| Win10 / Win11 | 8GB RAM or more (suggest 16GB) | NVIDIA GPU recommended |
| macOS (Apple Silicon) | Minimum macOS 14.0 | Supported |

### NVIDIA Graphics Card Requirements
Minimum tested: GTX 1060 6G (barely functional),  
Recommended minimum: RTX 5060 8G  
**Minimum 8GB VRAM recommended**

### Graphics Card Performance Reference
| Graphics Card  | FP32 | Percentage | Reference Price (¥) |
| ---- | ---- | ---- | ---- |
| RTX 5090 | 104.75 | 126.8% | 20000 |
| RTX 4090 | 82.58 | 100% |  
| RTX 5080 | 56.28 | 68.2% | 11000 |
| RTX 4080 | 48.74 | 59.0% |
| RTX 5070 | 30.97 | 37.5% | 5000 |
| RTX 5060 | 23.22 | 28.1% | 2500 |
| RTX 4060 | 15.11 | 18.3% |
| RTX 3060 | 14.22 | 17.2% |
| RTX 2060 | 7.18 | 8.7% |
| GTX 1060 | 4.3 | 5.3% |

### Computation Time Reference
| Device  | Computation Time | Multiplier | Notes |
| ---- | ---- | ---- | ---- |
| RTX 5090 | 1.8s | 1x | Top-tier graphics card|
| RTX 5060 | 30s | 16.7x | Entry-level graphics card |
| CPU: 9800X3D | 62s | 34.4x | Mid-to-high-end CPU |
| CPU: 5600X | 142s | 78.9x | Low-end CPU (average level in general units) |
| MacBook Air M2 (8+10) | 149s | 82.8x | 苹果M芯片 |
| Mac mini M4 (10+10) | 70s | 38.9x | 苹果M芯片 |

<small>Note: CPU computation time is also affected by memory performance and is for reference only</small>

## Software Usage
- For NVIDIA graphics cards, you need to install the latest graphics card driver from the [NVIDIA official website](https://www.nvidia.cn/geforce/drivers/) first.
- Please double-click the .exe file to install.
- It is recommended to install on an SSD for better performance.
- The first startup and inference may take longer, please be patient.

## Software Download
### Latest Version v0.3.0
#### Windows Version
Supported systems: Windows 10 / 11 (64-bit)
| Version Type | Download Link | Extraction Code | MD5 Checksum |
| --- | --- | --- | --- |
| Standard Installer (win64-cuda) | [SJTU Cloud Disk](https://pan.sjtu.edu.cn/web/share/4c9eeea865f8c4c16fd513bff57eb581) ｜ [Baidu Netdisk](https://pan.baidu.com/s/1L1AY9VYsoy0hABp1atKniQ?pwd=sjtu) | **sjtu** | `bf110c7a06ae7d2add1f0a1c4b6765a7` |
| Portable Package (win64-cuda-Portable) | [SJTU Cloud Disk](https://pan.sjtu.edu.cn/web/share/503b2e53eb59dd133533f364948f16f4) | **sjtu** | `8afd6df58149a0bbf0e9e8dd87362490` |

#### macOS Version
Supported systems: minimum macOS 14.0 (Apple Silicon)
| Version Type | Download Link | Extraction Code | MD5 Checksum |
| --- | --- | --- | --- |
| DMG Installer (macos-arm64.dmg) | [SJTU Cloud Disk](https://pan.sjtu.edu.cn/web/share/22692510f6ad1ba01e7452753d287def) ｜ [Baidu Netdisk](https://pan.baidu.com/s/1rzAZDytgL3iAqcfM3mkLrg?pwd=sjtu) | **sjtu** | `44756eb044727744f4bef0c855b44e58` |

> Note: The current macOS DMG uses ad-hoc signing. On first launch, allow it in System Settings -> Privacy & Security.

[Release History](release_history.md)

#### ✅ Verification Instructions
When software installation fails, please verify the integrity of the downloaded file first.
1. **Windows System** (no additional tools required):  
   - Open "Command Prompt" or "PowerShell";  
   - Enter the command: `certutil -hashfile "your_file_name" MD5` (replace with the actual file name, add the full path if the file is not in the current directory);  
   - Example: `certutil -hashfile C:\Downloads\software-setup.exe MD5`.

2. **macOS System**:  
   - Open "Terminal";  
   - Enter the command: `md5 /file_path/file_name`;  
   - Example: `md5 ~/Downloads/software-installer.dmg`.

## License File Authorization
- **Free license available for academic use.**

### Authorization Instructions
1. After opening the app, go to Settings - General - License Request to export a `.aimsreq` license request file. On the unlicensed page, click `Apply for License`.
2. Send the `.aimsreq` file to cqsunxiao@sjtu.edu.cn and describe your academic use case.
3. After receiving the `.aimslic` signed license, import it in the app to complete machine binding and authorization.

## Contact Us
- Email: cqsunxiao@sjtu.edu.cn
