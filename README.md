# 医学图像AI自动分割软件 - SJTU Lab426
# 小儿先心病（CHD）分割

简体中文 | [English](README.en.md)

![HeartDisplay](images/HeartDisplay.png) 

### 演示视频
|   演示   |   视频链接   | 
| ---- | ---- |
| 基础使用 | [bilibili](https://www.bilibili.com/video/BV1wFu2zGEYs)  | 
| 先心病分割+TAPVC预后 | [bilibili](https://www.bilibili.com/video/BV1wFu2zGEYs?p=2)    | 

### 系统配置要求
| 系统  | 软件运行 | AI推理 |
| ------- | ------- |  ------- |
| Win10 / Win11 | 内存8GB以上(建议16GB) | 建议独立NVIDIA显卡 |
| macOS (Apple Silicon) | 最低支持 macOS 14.0 | 支持 |

### NVIDIA显卡要求
实测最低 GTX 1060 6G 勉强可以运行,  
建议最低 RTX 5060 8G 起步  
**建议至少8GB显存**

### 显卡算力参考
| 显卡  | FP32 | 百分比 | 参考价格(￥) |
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

### 计算时间参考
| 设备  | 计算时间 | 倍数 | 备注 |
| ---- | ---- | ---- | ---- |
| RTX 5090 | 1.8s | 1x | 顶级显卡|
| RTX 5060 | 30s | 16.7x | 入门显卡 |
| CPU: 9800X3D | 62s | 34.4x | 中高端CPU |
| CPU: 5600X | 142s | 78.9x | 低端CPU（一般单位平均水平） |
| MacBook Air M2 (8+10) | 149s | 82.8x | 苹果M芯片 |
| Mac mini M4 (10+10) | 70s | 38.9x | 苹果M芯片 |

<small>注：CPU计算时间还会受到内存性能影响，仅供参考</small>

## 软件使用
- 对于NVIDIA显卡，需要先去[NVIDIA官网](https://www.nvidia.cn/geforce/drivers/)安装最新的显卡驱动。
- 请双击.exe文件进行安装。
- 建议优先安装在SSD上，以获得更好的性能。
- 首次启动和推理可能需要较长时间，请耐心等待。

## 软件下载
### 最新版本 v0.3.0
#### Windows 版本
支持系统：Windows 10 / 11（64位）
| 版本类型 | 下载链接 | 提取码 | MD5 校验值 |
| --- | --- | --- | --- |
| 标准安装版 (win64-cuda) | [交大云盘](https://pan.sjtu.edu.cn/web/share/4c9eeea865f8c4c16fd513bff57eb581) ｜ [百度网盘](https://pan.baidu.com/s/1L1AY9VYsoy0hABp1atKniQ?pwd=sjtu) | **sjtu** | `bf110c7a06ae7d2add1f0a1c4b6765a7` |
| 免安装版 (win64-cuda-Portable) | [交大云盘](https://pan.sjtu.edu.cn/web/share/503b2e53eb59dd133533f364948f16f4) | **sjtu** | `8afd6df58149a0bbf0e9e8dd87362490` |

#### macOS 版本
支持系统：最低 macOS 14.0（Apple Silicon）
| 版本类型 | 下载链接 | 提取码 | MD5 校验值 |
| --- | --- | --- | --- |
| 安装包 (macos-arm64.dmg) | [交大云盘](https://pan.sjtu.edu.cn/web/share/22692510f6ad1ba01e7452753d287def) ｜ [百度网盘](https://pan.baidu.com/s/1rzAZDytgL3iAqcfM3mkLrg?pwd=sjtu) | **sjtu** | `44756eb044727744f4bef0c855b44e58` |

> 说明：当前 macOS DMG 为 ad-hoc 签名，首次运行需在「系统设置 -> 隐私与安全性」中手动放行。

[历史发布](release_history.md)

#### ✅ 校验说明 
当软件安装失败时，请先校验下载的文件完整性
1. **Windows 系统**（无需安装额外工具）：  
   - 打开「命令提示符」或「PowerShell」；  
   - 输入命令：`certutil -hashfile "你的文件名" MD5`（注意替换为实际文件名，若文件不在当前目录需加完整路径）；  
   - 示例：`certutil -hashfile C:\Downloads\software-setup.exe MD5`。
2. **macOS 系统**：  
   - 打开「终端」；  
   - 输入命令：`md5 /文件路径/文件名`；  
   - 示例：`md5 ~/Downloads/software-installer.dmg`。


## 许可证文件授权
- **学术用途可免费申请授权。**

### 授权说明
1. 打开软件后进入「设置 - 通用 - 授权申请」导出 `.aimsreq` 许可证申请文件；未授权页面可点击 `Apply for License`。
2. 将 `.aimsreq` 文件发送至 cqsunxiao@sjtu.edu.cn，并说明学术用途。
3. 收到 `.aimslic` 签名许可证后，请回到软件中导入文件完成机器绑定与授权。

## 联系我们
- 邮箱: cqsunxiao@sjtu.edu.cn
