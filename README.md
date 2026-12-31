<div align="center">

# 医学图像 AI 自动分割软件

## 小儿先心病（CHD）分割发布页

**SJTU EIEE Lab426**

简体中文 | [English](README.en.md)

</div>

---

> **重要提示**  
> 持有新版 CHD 模块许可证的设备可直接安装更新。旧版按模型签发的文件许可证需重新申请。
>
> 当前软件已经不支持首次安装 14 天免费试用；学术用途可以免费联系我们申请激活授权。

## 产品概览

AI Medical Image Segmentation CHD 是面向小儿先心病影像分析的桌面工作流，覆盖自动定位、AI 分割、三维重建、标签修改与专病辅助分析。

| 当前版本 | 支持平台 | 维护单位 | 授权方式 |
| --- | --- | --- | --- |
| `v0.5.15` | Windows 10 / 11（64 位）、macOS 15.0 或更高版本（Apple Silicon） | SJTU EIEE Lab426 | 许可证申请文件 + CHD 模块签名许可证 |

![AI Medical Image Segmentation CHD 主界面](images/HeartDisplay.png)

## 功能能力

| 能力 | 说明 |
| --- | --- |
| AI 自动分割 | 自动定位心脏。CHD 七类分割可识别四个心腔、心肌、主动脉和肺动脉。TAPVC 八类分割还可单独标出肺静脉。 |
| 三维重建展示 | 二维切片与三维网格采用一致的标签配色，支持切换网格透明度、旋转动画、截图和视频录制。 |
| 标签修改 | 支持画笔修改、单标签整理、连通域选择和基于测地距离的自动填充。 |
| TAPVC 辅助分析 | 支持心上型 TAPVC 术后肺静脉梗阻（PPVO）风险分层与风险预测，以及面积和周长测量、数据导出。 |
| ToF / Ao 模块 | 支持介入肺动脉瓣膜评估辅助、主动脉缩窄分析展示。 |
| 主动脉补片设计 | 支持正常主动脉预测与手动雕刻、血管形变吻合、自动续切、血管展开和二维补片纸样导出。 |

## CHD 项目演示视频

| 分集 | 视频链接 |
| --- | --- |
| 基础操作 | [bilibili](https://www.bilibili.com/video/BV1wFu2zGEYs/?p=1) |
| TAPVC-PPVO 风险预测 | [bilibili](https://www.bilibili.com/video/BV1wFu2zGEYs/?p=2) |
| 主动脉补片设计 | [bilibili](https://www.bilibili.com/video/BV1wFu2zGEYs/?p=3) |
| ToF-TPVR 术前测量 | [bilibili](https://www.bilibili.com/video/BV1wFu2zGEYs/?p=4) |

## 下载最新版

[查看 v0.5.15 更新说明](release_history.md)

> 下载前请先确认电脑配置。AI 推理对显存、内存、系统版本和驱动环境有要求。  
> 百度网盘提取码为 **sjtu**。

### Windows 版本

支持系统：Windows 10 / 11（64 位）

| 版本类型 | 下载链接 | 百度网盘提取码 | MD5 校验值 |
| --- | --- | --- | --- |
| 标准安装版 (`win64-cuda.zip`) | [百度网盘](https://pan.baidu.com/s/1yLu13Ru3Q8xTPBPbDVDNmg?pwd=sjtu) · [Google Drive](https://drive.google.com/file/d/1aFxwVO0-lDBHJBQTCfoKqr0mzNjk03Es/view?usp=sharing) | **sjtu** | `dd00011c146e4688856de917ff706c9e` |

### macOS 版本

支持 macOS 15.0 或更高版本（Apple Silicon）。

| 版本类型 | 下载链接 | 百度网盘提取码 | MD5 校验值 |
| --- | --- | --- | --- |
| 安装包 (`macos-arm64.dmg`) | [百度网盘](https://pan.baidu.com/s/18VipFB07kNEWMDnLPaFz-A?pwd=sjtu) · [Google Drive](https://drive.google.com/file/d/1DoXVbYiz19Lne9Zro0H66wLDHEXhorFm/view?usp=sharing) | **sjtu** | `6f7a558563b0badf5e8f16283893475a` |

### 校验文件完整性

安装失败或首次运行异常时，请先校验下载文件完整性。

| 系统 | 命令 |
| --- | --- |
| Windows | `certutil -hashfile "你的文件名" MD5` |
| macOS | `md5 /文件路径/文件名` |

## 安装与首次使用

1. Windows + NVIDIA 显卡用户请先安装最新 [NVIDIA 驱动](https://www.nvidia.cn/geforce/drivers/)。
2. Windows 用户解压 ZIP 后，在与压缩包同名的文件夹中运行 `.exe` 安装程序。macOS 用户打开 DMG 并将应用拖入「应用程序」。建议安装在 SSD 以获得更好的加载性能。
3. 打开软件后选择医学图像数据，进入图像分割工作流。
4. 先运行心脏定位，再选择「CHD 七类分割」或「TAPVC 八类分割」。如需同时分割肺静脉，请选择后者。
5. 完成三维重建后，可按需进入专病分析模块。

> 首次启动和首次推理可能需要更长时间，请耐心等待模型加载完成。

## 系统配置与推理时间参考

### 系统要求

| 系统 | 软件运行 | AI 推理 |
| --- | --- | --- |
| Windows 10 / 11 | 内存 8GB 以上，建议 16GB | 需要 NVIDIA GeForce RTX 20 系列或更新系列显卡 |
| macOS Apple Silicon | 最低支持 macOS 15.0 | 支持 Apple Silicon |

### NVIDIA 显卡建议

- 安装最新 NVIDIA 驱动后再运行 Windows CUDA 版本。
- 显存不足会显著影响模型加载与推理体验。
- 建议至少 8GB 显存，推荐 RTX 5060 8GB 或更高配置。

### 显卡算力参考

| 显卡 | FP32 | 百分比 | 参考价格（￥） |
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

### 计算时间参考

| 设备 | 计算时间 | 倍数 | 备注 |
| --- | --- | --- | --- |
| RTX 5090 | 5.5s | 1x | 顶级显卡 |
| CPU: 9800X3D | 62s | 11.3x | 中高端 CPU |
| CPU: 5600X | 142s | 25.8x | 低端 CPU（一般单位平均水平） |
| M5 Pro（18+20） | 15s | 2.7x | 苹果 M 芯片 |

<small>注：CPU 计算时间还会受到内存性能影响，仅供参考。</small>

## 许可证文件授权

> **学术用途可免费申请授权。**

1. 打开软件后进入「设置 - 通用 - 授权申请」导出 `.aimsreq` 许可证申请文件；未授权页面可点击 `Apply for License`。
2. 将 `.aimsreq` 文件发送至 `cqsunxiao@sjtu.edu.cn`，并说明学术用途。
3. 收到 `.aimslic` 签名许可证后，请回到软件中导入文件完成机器绑定与授权。

## 完整版本历史

历史发布内容已迁入本仓库文档，可查看每版更新、平台包、提取码和 MD5 校验值。`v0.3.0` 之前的旧版本下载入口已标记为已废弃。

[查看完整版本历史](release_history.md)

## 联系我们

- 邮箱：cqsunxiao@sjtu.edu.cn
- 本软件用于科研与学术辅助分析，不替代临床诊断或治疗决策。
