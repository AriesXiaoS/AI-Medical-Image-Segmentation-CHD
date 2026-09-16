<div align="center">

# 医学图像 AI 自动分割软件

## 小儿先心病（CHD）分割发布页

**SJTU EIEE Lab426**

简体中文 | [English](README.en.md)

</div>

---

> **重要提示**  
> 当前我们的软件底层经过了重构升级，之前的软件版本不再继续使用，老用户需要重新下载安装并重新申请软件许可。  
> 当前软件已经不支持首次安装 14 天免费试用；学术用途可以免费联系我们申请激活授权。

## 产品概览

AI Medical Image Segmentation CHD 是面向小儿先心病影像分析的桌面工作流，覆盖自动定位、AI 分割、三维重建、标签修改与专病辅助分析。

| 当前版本 | 支持平台 | 维护单位 | 授权方式 |
| --- | --- | --- | --- |
| `v0.3.1` | Windows 10 / 11, macOS Apple Silicon | SJTU EIEE Lab426 | 许可证申请文件 + 签名许可证 |

![AI Medical Image Segmentation CHD 主界面](images/HeartDisplay.png)

## 功能能力

| 能力 | 说明 |
| --- | --- |
| AI 自动分割 | 心脏定位、综合 CHD 分割、TAPVC、ToF、CoA 等专病模型流程。 |
| 三维重建展示 | 多标签三维网格展示、旋转动画、截图和视频录制辅助汇报。 |
| 标签修改 | 支持画笔修改、单标签整理、连通域选择和基于测地距离的自动填充。 |
| TAPVC 辅助分析 | 支持 TAPVC-PPVO 风险分层、面积周长计算和数据导出。 |
| ToF / Ao 模块 | 支持介入肺动脉瓣膜评估辅助、主动脉缩窄分析展示。 |
| 主动脉补片设计 | 包含主动脉补片设计模块，辅助复杂结构的三维处理。 |

## 演示视频

| 演示 | 视频链接 |
| --- | --- |
| 基础使用 | [bilibili](https://www.bilibili.com/video/BV1wFu2zGEYs) |
| 先心病分割 + TAPVC 预后 | [bilibili](https://www.bilibili.com/video/BV1wFu2zGEYs?p=2) |

## 下载最新版

> 下载前请先确认电脑配置。AI 推理对显存、内存、系统版本和驱动环境有要求。  
> 所有下载包提取码均为 **sjtu**。

### Windows 版本

支持系统：Windows 10 / 11（64 位）

| 版本类型 | 下载链接 | 提取码 | MD5 校验值 |
| --- | --- | --- | --- |
| 标准安装版 (`win64-cuda`) | [交大云盘](https://pan.sjtu.edu.cn/web/share/d6a40761e0d308ee24bdc46d743d3abc) ｜ [百度网盘](https://pan.baidu.com/s/1spcwcEoaqnbgIzpxZD_6Rw?pwd=sjtu) ｜ [谷歌云盘](https://drive.google.com/file/d/12mcWD5ZLQj3hfBv8Q-lyY0yNAtjhBfa9/view?usp=sharing) | **sjtu** | `63da0b9a6c3e7f547bfce90a7dcb8cd1` |
| 免安装版 (`win64-cuda-Portable`) | [交大云盘](https://pan.sjtu.edu.cn/web/share/a4d7a2f441b5b2db4ff7cf7504c1281b) | **sjtu** | `6697e866a2e5dfb898e2ed83dba861cb` |

### macOS 版本

支持系统：最低 macOS 14.0（Apple Silicon）

| 版本类型 | 下载链接 | 提取码 | MD5 校验值 |
| --- | --- | --- | --- |
| 安装包 (`macos-arm64.dmg`) | [交大云盘](https://pan.sjtu.edu.cn/web/share/8eec5f6624d26aeaf7af6f65d8f39fdb) ｜ [百度网盘](https://pan.baidu.com/s/1BedEDXrEhkE2tg9umJTBiQ?pwd=sjtu) ｜ [谷歌云盘](https://drive.google.com/file/d/1KJDtqjrPEOfODxxmVq9zjeMCb3Lbe8h2/view?usp=sharing) | **sjtu** | `7050886a5b3c163b7e5560450b17d02e` |

> 说明：当前 macOS DMG 为 ad-hoc 签名，首次运行需在「系统设置 -> 隐私与安全性」中手动放行。

### 校验文件完整性

安装失败或首次运行异常时，请先校验下载文件完整性。

| 系统 | 命令 |
| --- | --- |
| Windows | `certutil -hashfile "你的文件名" MD5` |
| macOS | `md5 /文件路径/文件名` |

## 安装与首次使用

1. Windows + NVIDIA 显卡用户请先安装最新 [NVIDIA 驱动](https://www.nvidia.cn/geforce/drivers/)。
2. 双击安装包完成安装，建议安装在 SSD 以获得更好的加载性能。
3. 打开软件后选择医学图像数据，进入图像分割工作流。
4. 先运行心脏定位，再选择 CHD / TAPVC / ToF / CoA 等模型进行分割或分析。

> 首次启动和首次推理可能需要更长时间，请耐心等待模型加载完成。

## 系统配置与推理时间参考

### 系统要求

| 系统 | 软件运行 | AI 推理 |
| --- | --- | --- |
| Windows 10 / 11 | 内存 8GB 以上，建议 16GB | 建议独立 NVIDIA 显卡 |
| macOS Apple Silicon | 最低支持 macOS 14.0 | 支持 Apple Silicon |

### NVIDIA 显卡建议

- 安装最新 NVIDIA 驱动后再运行 Windows CUDA 版本。
- 显存不足会显著影响模型加载与推理体验。
- 建议至少 8GB 显存；GTX 1060 6G 可勉强运行，推荐 RTX 5060 8G 起步。
- CPU 也可运行，但计算时间通常更长且受内存性能影响。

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
| GTX 1060 | 4.3 | 5.3% | |

### 计算时间参考

| 设备 | 计算时间 | 倍数 | 备注 |
| --- | --- | --- | --- |
| RTX 5090 | 1.8s | 1x | 顶级显卡 |
| RTX 5060 | 30s | 16.7x | 入门显卡 |
| CPU: 9800X3D | 62s | 34.4x | 中高端 CPU |
| CPU: 5600X | 142s | 78.9x | 低端 CPU（一般单位平均水平） |
| M2（8+10） | 149s | 82.8x | 苹果 M 芯片 |
| M4（10+10） | 70s | 38.9x | 苹果 M 芯片 |
| M5 Pro（18+20） | 30s | 16.7x | 苹果 M 芯片 |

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
