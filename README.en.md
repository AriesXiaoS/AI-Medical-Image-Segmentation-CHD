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
- The installation provides a 14-day trial period by default. For academic use, you can contact us for free activation and extended authorization.

## Software Download
### Latest Version v0.2.1
#### Windows Version
Supported systems: Windows 10 / 11 (64-bit)
| Version Type | Download Link | Extraction Code | MD5 Checksum |
| --- | --- | --- | --- |
| Standard Package (win64-cuda) | [SJTU Cloud Disk](https://pan.sjtu.edu.cn/web/share/a764db2a090ab21732ec1f2052f51fa5) ｜ [Baidu Cloud Disk](https://pan.baidu.com/s/1s24IPDPu9ihSValoPBZzQA) | **sjtu** | `0376932abd75c18974ad35eeab295efa` |
| Portable Version (win64-cuda_Portable) | [SJTU Cloud Disk](https://pan.sjtu.edu.cn/web/share/66b1642dc1d8cb92c9d996e0f6380315) | **sjtu** | `f477d1b5bcd38c4cc844529174c1062c` |

#### macOS Version
Supported systems: minimum macOS 14.0 (Apple Silicon)
| Version Type | Download Link | Extraction Code | MD5 Checksum |
| --- | --- | --- | --- |
| Installer (arm64.dmg) | [SJTU Cloud Disk](https://pan.sjtu.edu.cn/web/share/7a24dffc62b4a649e7acc96807e0db2d) ｜ [Baidu Cloud Disk](https://pan.baidu.com/s/1S6wFEntl80O1Hoz0XbZGew) | **sjtu** | `4db0cf5d6734dfbbef40ee62e519c4c6` |

> Note: The current macOS dmg uses ad-hoc signing (no certificate signature). First launch will be blocked by the system, and you need to manually allow it in "System Settings -> Privacy & Security -> Security".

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

## Software Activation
- Academic Use: Please contact us to get a free activation code.

### Activation Instructions
- Within the software's valid period, go to 【Settings】-【General】-【License Request】
- On the expiration page, click 【Apply for License】
### Activation Methods:  
1. User locally generates a request code, then sends it to us
2. We generate an activation key and send it to the user
3. The user needs to enter the activation code within 7 days to activate

<img src="images/auth.png" alt="图片描述" width="300" height="150">

## Contact Us
- Email: cqsunxiao@sjtu.edu.cn
