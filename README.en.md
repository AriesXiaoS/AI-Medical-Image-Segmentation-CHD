# Medical Image AI Automatic Segmentation Software - SJTU Lab426
# Congenital Heart Disease (CHD) Segmentation

[简体中文](README.md) | English

 ![HeartDisplay](images/HeartDisplay.png) 


### System Requirements

| System  | Software Operation | AI Inference |
| ------- | ------- |  ------- |
| Win10 / Win11 | 8GB RAM or more | NVIDIA GPU recommended |
| Mac | Not supported | Not supported |
| Linux | Not supported | Not supported |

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

<small>Note: CPU computation time is also affected by memory performance and is for reference only</small>

## Software Download

### Latest Version v0.0.10
#### Windows Version
Supported systems: Windows 10 / 11 (64-bit)
| Version Type   | Download Link                                                                 | Extraction Code  | MD5 Checksum                          |
|------------|--------------------------------------------------------------------------|---------|-------------------------------------|
| Installer     | [SJTU Cloud Disk](https://pan.sjtu.edu.cn/web/share/f9cee9eac00504fb24a5c161e57021e9) ｜ [Baidu Cloud Disk](https://pan.baidu.com/s/13Afz7Ao6V3-DvpCWCo7PjQ) | **sjtu** | `078868be6dd58967e050dbbb3f6e6846` |
| Portable Version   | [SJTU Cloud Disk](https://pan.sjtu.edu.cn/web/share/3b5148c21cfaff3e017410373091265b)  | **sjtu** | `510a8a1a56fe95adc37f333e40f04d87` |


#### ✅ Verification Instructions
1. **Windows System** (no additional tools required):  
   - Open "Command Prompt" or "PowerShell";  
   - Enter the command: `certutil -hashfile "your_file_name" MD5` (replace with the actual file name, add the full path if the file is not in the current directory);  
   - Example: `certutil -hashfile C:\Downloads\software-setup.exe MD5`.

2. **macOS System**:  
   - Open "Terminal";  
   - Enter the command: `md5 /file_path/file_name`;  
   - Example: `md5 ~/Downloads/software-installer.dmg`.


## Software Usage
- For NVIDIA graphics cards, you need to install the latest graphics card driver from the [NVIDIA official website](https://www.nvidia.cn/geforce/drivers/) first.

- Please double-click the .exe file to install.
- It is recommended to install on an SSD for better performance.
- The first startup and inference may take longer, please be patient.
- The installation provides a 14-day trial period by default. For academic use, you can contact us for free activation and extended authorization.


### Demonstration Videos
|   Demo   |   Video Link   | 
| ---- | ---- |
| Basic Usage | [bilibili](https://www.bilibili.com/video/BV1wFu2zGEYs)  | 
| CHD Segmentation + TAPVC Prognosis | [bilibili](https://www.bilibili.com/video/BV1wFu2zGEYs?p=2)    | 


## Contact Us
- Email: cqsunxiao@sjtu.edu.cn