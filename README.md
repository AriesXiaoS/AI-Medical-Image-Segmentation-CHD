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
| Mac | 暂不支持 | 暂不支持 |
| Linux | 暂不支持 | 暂不支持 |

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

<small>注：CPU计算时间还会受到内存性能影响，仅供参考</small>

## 软件使用
- 对于NVIDIA显卡，需要先去[NVIDIA官网](https://www.nvidia.cn/geforce/drivers/)安装最新的显卡驱动。
- 请双击.exe文件进行安装。
- 建议优先安装在SSD上，以获得更好的性能。
- 首次启动和推理可能需要较长时间，请耐心等待。
- 安装后默认提供14天的试用期，若为学术用途，可联系我们免费激活延长授权。

## 软件下载
### 最新版本 v0.0.11
#### Windows 版本
支持系统：Windows 10 / 11（64位）
| 版本类型 | 下载链接 | 提取码 | MD5 校验值 |
| --- | --- | --- | --- |
| 安装包 (推荐)  | [交大云盘](https://pan.sjtu.edu.cn/web/share/ece7eac43173432fc2351c8291f7a550) ｜ [百度网盘](https://pan.baidu.com/s/1qdGjCKzXokPzjp2g9Ds62A) | **sjtu** | `dbc9c7afdcf1e6c77f7fac24b31d2583` |
| 免安装版| [交大云盘](https://pan.sjtu.edu.cn/web/share/0a50356cdb3e4c8e35bb4c12dbe4caa1) | **sjtu** | `fa4e75ff3f8ddfc7038c325a2e0de2dd` |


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


## 软件激活
- 学术用途：请联系我们获取免费激活码。
### 激活说明
- 在软件有效期内，进入 【设置】-【通用】-【授权申请】
- 在软件过期页面，点击 【Apply for License】
### 激活方式：  
1. 用户本地生成请求码，然后发送给我们
2. 我们生成激活码并发送给用户
3. 用户需要在7天内填入激活码进行激活  

<img src="images/auth.png" alt="图片描述" width="300" height="150">

## 联系我们
- 邮箱: cqsunxiao@sjtu.edu.cn

