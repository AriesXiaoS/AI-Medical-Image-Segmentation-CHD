## v0.5.15

### 主要更新

- **主动脉补片设计**。更新正常主动脉生成模型，为后续补片设计提供参考血管形态。
- **macOS 安装**。安装包已使用 Apple Developer ID 签名并通过 Apple 公证。首次启动无需在「系统设置 → 隐私与安全性」中手动放行。

### 下载

| 平台 | 安装包 | 下载链接 | 百度网盘提取码 | MD5 校验值 |
| --- | --- | --- | --- | --- |
| Windows 10 / 11（64 位，CUDA） | `AI-Medical-Image-Segmentation-CHD-v0.5.15-win64-cuda.zip` | [百度网盘](https://pan.baidu.com/s/1yLu13Ru3Q8xTPBPbDVDNmg?pwd=sjtu) · [Google Drive](https://drive.google.com/file/d/1aFxwVO0-lDBHJBQTCfoKqr0mzNjk03Es/view?usp=sharing) | **sjtu** | `dd00011c146e4688856de917ff706c9e` |
| macOS 15.0 或更高版本（Apple Silicon） | `AI-Medical-Image-Segmentation-CHD-Setup-v0.5.15-macos-arm64.dmg` | [百度网盘](https://pan.baidu.com/s/18VipFB07kNEWMDnLPaFz-A?pwd=sjtu) · [Google Drive](https://drive.google.com/file/d/1DoXVbYiz19Lne9Zro0H66wLDHEXhorFm/view?usp=sharing) | **sjtu** | `6f7a558563b0badf5e8f16283893475a` |

## v0.5.12

### 从 v0.5.6 升级的主要变化

- **新增 TAPVC 八类分割**，可一次分割出四个心腔、心肌、主动脉、肺动脉和肺静脉。同时更新了 **CHD 七类分割模型**。
- **提亮并统一标签配色**，修复部分标签在二维切片与三维网格中颜色不一致的问题。切换 CHD 和 TAPVC 分割结果时，同一结构的默认颜色保持一致。

### 下载

| 平台 | 安装包 | 下载链接 | 提取码 | MD5 校验值 |
| --- | --- | --- | --- | --- |
| Windows 10 / 11（64 位，CUDA） | `AI-Medical-Image-Segmentation-CHD-v0.5.12-win64-cuda.zip` | [百度网盘](https://pan.baidu.com/s/17ufkPmtT2sz7_WUCfftMDw?pwd=sjtu) | **sjtu** | `a400cdef4947bea19f07caf5ed03e286` |
| macOS 15.0 或更高版本（Apple Silicon） | `AI-Medical-Image-Segmentation-CHD-Setup-v0.5.12-macos-arm64.dmg` | [百度网盘](https://pan.baidu.com/s/1_ckwxb6xGxcHZaQes6ZL1Q?pwd=sjtu) | **sjtu** | `44e09d10718ac8296a35435619e811d6` |

Windows 用户解压 ZIP 后，在与压缩包同名的文件夹中运行 `.exe` 安装程序。

macOS 安装包采用 ad-hoc 签名，首次运行时需在「系统设置 → 隐私与安全性」中手动放行。从旧版升级后，系统可能会再次请求隐私权限。

## v0.5.6

### 从 v0.3.1 升级的主要变化

- **CHD 定位与分割**。更新心脏定位及七类分割模型，分别提供推理窗设置。优化斜向影像的定位框处理，保留贴边区域的末层体素。
- **主动脉补片设计**。统一补片工作台，使用单头补片模型预测正常主动脉，完善形变吻合、自动续切、局部重网格和血管展开。展开时可调整分叉保护强度，并在网格上标出残余折叠或自交，便于复核后生成二维补片纸样。
- **正常血管手动雕刻**。面板实时显示笔刷方向，默认凸起。按住 `Alt`（Windows）或 `Command`（macOS）后落笔可切换到凹陷。拖动期间保持落笔时的方向，收笔后按当前按键状态更新下一笔。
- **DICOM 导入与查看**。支持从文件或目录识别多个序列、选择待导入序列和读取多帧影像。已加载影像的元数据可按标签、字段名或值搜索。
- **专病分析与帮助**。TOF-TPVR 支持保存和恢复项目数据。TAPVC 面板提供 Sun 三变量 PPVO 概率预测。应用内中英文手册按模块提供操作步骤和复核要点。
- **系统与授权**。macOS 最低要求为 15.0，适用于 Apple Silicon。持有新版 CHD 模块许可证的设备可直接安装更新，旧版按模型签发的文件许可证需重新申请。

### 下载

| 平台 | 安装包 | 下载链接 | 提取码 | MD5 校验值 |
| --- | --- | --- | --- | --- |
| Windows 10 / 11（64 位，CUDA） | `AI-Medical-Image-Segmentation-CHD-v0.5.6-win64-cuda.zip` | [百度网盘](https://pan.baidu.com/s/1uq5-M17Qs9fwG6Gwi4E77g?pwd=sjtu) | **sjtu** | `b9bba35a7f3aa8c56b8c219ae3fc43b8` |
| macOS 15.0 或更高版本（Apple Silicon） | `AI-Medical-Image-Segmentation-CHD-Setup-v0.5.6-macos-arm64.dmg` | [百度网盘](https://pan.baidu.com/s/1rAZnsCl0v4F--8TOi5G54g?pwd=sjtu) | **sjtu** | `a2b0d87e357620540f2d94173c9d5386` |

macOS 安装包采用 ad-hoc 签名，首次运行时可在「系统设置 → 隐私与安全性」中手动放行。

## v0.3.1

修复主动脉补片设计问题，完善补片项目导入导出与展开诊断，并兼容旧版字符串授权。

- 问题修复
    - 修复 Linear01 常值输入归一化问题。
    - 优化补片网格形变修正流程。
    - 补片切除后可保留后续计算结果。
    - 完善 AoPatch 展开诊断与稳健性。
- 功能完善
    - 完善 AoPatch 项目导入导出与工作流。
    - 新增 CoA Mask2Patch 推理任务。
- 体验优化
    - 设置面板高度自适应。
    - 优化模块按钮并修正 macOS 标题栏背景。
    - 调整应用初始化与日志目录。
- 兼容性
    - 新增旧版字符串授权支持。

#### Windows 版本
支持系统：Windows 10 / 11（64位）
| 版本类型 | 下载链接 | 提取码 | MD5 校验值 |
| --- | --- | --- | --- |
| 标准安装版 (win64-cuda) | [交大云盘](https://pan.sjtu.edu.cn/web/share/d6a40761e0d308ee24bdc46d743d3abc) ｜ [百度网盘](https://pan.baidu.com/s/1spcwcEoaqnbgIzpxZD_6Rw?pwd=sjtu) ｜ [谷歌云盘](https://drive.google.com/file/d/12mcWD5ZLQj3hfBv8Q-lyY0yNAtjhBfa9/view?usp=sharing) | **sjtu** | `63da0b9a6c3e7f547bfce90a7dcb8cd1` |
| 免安装版 (win64-cuda-Portable) | [交大云盘](https://pan.sjtu.edu.cn/web/share/a4d7a2f441b5b2db4ff7cf7504c1281b) | **sjtu** | `6697e866a2e5dfb898e2ed83dba861cb` |

#### macOS 版本
支持系统：最低 macOS 14.0（Apple Silicon）
| 版本类型 | 下载链接 | 提取码 | MD5 校验值 |
| --- | --- | --- | --- |
| 安装包 (macos-arm64.dmg) | [交大云盘](https://pan.sjtu.edu.cn/web/share/8eec5f6624d26aeaf7af6f65d8f39fdb) ｜ [百度网盘](https://pan.baidu.com/s/1BedEDXrEhkE2tg9umJTBiQ?pwd=sjtu) ｜ [谷歌云盘](https://drive.google.com/file/d/1KJDtqjrPEOfODxxmVq9zjeMCb3Lbe8h2/view?usp=sharing) | **sjtu** | `7050886a5b3c163b7e5560450b17d02e` |

> 说明：当前 macOS DMG 为 ad-hoc 签名，首次运行需在「系统设置 -> 隐私与安全性」中手动放行。

## v0.3.0

新增主动脉补片设计 V2，重构离线授权与模型加密授权。

- 新功能
    - 新增主动脉补片设计 V2，支持血管切除、导管定位、分支标记、血管拼接和 STL 导入。
    - 新增自动血管拼接、基于半径的切除预览、三点立方体交互，以及开放曲面与拼接补片计算优化。
    - 新增补片二维 PDF 导出、二维边界扩展、比例尺导出和平滑边界显示。
    - 新增体积测量模块。
    - 标签修改模块支持全部标签连通域提取。
    - 优化 TOF-TPVR 平面列表计算、页面展示和结果处理。
- 授权与模型安全
    - 重构离线授权流程，支持许可证申请文件、签名许可证、分支公钥、机器绑定和按功能模块授权。
    - 授权器新增功能选择、按申请默认选择授权模块、授权记录、私钥管理和模型密钥管理。
    - 发布模型切换为加密 .encmodel 格式。
    - 新增 nnUNetv2 加密模型构建工具、发布模型清单和按授权功能筛选模型的打包流程。
- 体验改进
    - 优化双阶段启动页和授权启动流程。
    - 统一启动页宽度、标题换行、工作台样式和交互细节。
    - 修复按钮悬停闪烁，补齐输入框样式。
    - 新增系统日志入口并完善运行日志记录。
    - 整理帮助文档路由，并同步 macOS 标题栏样式。
- 问题修复
    - 修复 VTK 触控板交互问题。
    - 修复标签修改页面关闭崩溃。
    - 修复主动脉补片设计中的切除块重置、组件分离、边界导出、中心线判定、导管离群点判定和切口方向传播问题。
    - 中心线候选收集流程改为更稳定、确定的并行实现。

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

## v0.2.1

- 平台支持
    - 完全支持 macOS 版本
    - macOS 版本最低支持 macOS 14.0（Apple Silicon）
    - 当前 macOS dmg 为 ad-hoc 签名（无证书签名），首次运行会被系统拦截，需在「系统设置 -> 隐私与安全性 -> 安全性」中手动放行

#### Windows 版本
支持系统：Windows 10 / 11（64位）
| 版本类型 | 下载链接 | 提取码 | MD5 校验值 |
| --- | --- | --- | --- |
| 标准版 (win64-cuda)  | 已废弃 | **sjtu** | `0376932abd75c18974ad35eeab295efa` |
| 免安装版 (win64-cuda_Portable) | 已废弃 | **sjtu** | `f477d1b5bcd38c4cc844529174c1062c` |

#### macOS 版本
支持系统：最低 macOS 14.0（Apple Silicon）
| 版本类型 | 下载链接 | 提取码 | MD5 校验值 |
| --- | --- | --- | --- |
| 安装包 (arm64.dmg) | 已废弃 | **sjtu** | `4db0cf5d6734dfbbef40ee62e519c4c6` |


## v0.2.0

- 新增功能
    - 加入主动脉补片设计模块
- 体验优化
    - 优化一些动画效果
- 平台支持
    - 全面支持mac版本

#### Windows 版本
支持系统：Windows 10 / 11（64位）
| 版本类型 | 下载链接 | 提取码 | MD5 校验值 |
| --- | --- | --- | --- |
| 安装包 (推荐)  | 已废弃 | **sjtu** | `7f6dceb9b7b6899cceaaebfb452682c9` |
| 免安装版| 已废弃 | **sjtu** | `2df362414f2d56315add51cea33c45a6` |


## v0.1.4

- 模块更新
    - 新增TAPVC-PPVO风险分层模型

#### Windows 版本
支持系统：Windows 10 / 11（64位）
| 版本类型 | 下载链接 | 提取码 | MD5 校验值 |
| --- | --- | --- | --- |
| 安装包 (推荐)  | 已废弃 | **sjtu** | `1eb5dd2aa35560945440861c9ccbb144` |
| 免安装版| 已废弃 | **sjtu** | `6cc7becc95981d80326014d42b8b8d9c` |


## v0.1.3

- 模块更新
    - 优化心脏定位模型

#### Windows 版本
支持系统：Windows 10 / 11（64位）
| 版本类型 | 下载链接 | 提取码 | MD5 校验值 |
| --- | --- | --- | --- |
| 安装包 (推荐)  | 已废弃 | **sjtu** | `5cb5418cd2b2ae19b1d7498bd52abf90` |
| 免安装版| 已废弃 | **sjtu** | `a983e609606ffc0323f91688cc0e4410` |


## v0.1.2

- 模块更新
    - 血管半径分析计算模块

#### Windows 版本
支持系统：Windows 10 / 11（64位）
| 版本类型 | 下载链接 | 提取码 | MD5 校验值 |
| --- | --- | --- | --- |
| 安装包 (推荐)  | 已废弃 | **sjtu** | `63bfe2dc5f2e80aa20d7547439dede4a` |
| 免安装版| 已废弃 | **sjtu** | `5a4da6d0a3d05ac5b8723b030a94e3a6` |


## v0.1.1

- 模块更新
    - TAPVC模块：新增面积周长计算，新增数据导出功能
    - 主三维视窗：新增截图功能

#### Windows 版本
支持系统：Windows 10 / 11（64位）
| 版本类型 | 下载链接 | 提取码 | MD5 校验值 |
| --- | --- | --- | --- |
| 安装包 (推荐)  | 已废弃 | **sjtu** | `dd300ae960b2b77ca81287364acceb89` |
| 免安装版| 已废弃 | **sjtu** | `516fd97e5f31a5881257191cf24df082` |



## v0.1.0

- 新增功能
    - 标签修改模块: 自动填充(基于测地距离)
    - 标签修改模块: 各高级模块的使用帮助

#### Windows 版本
支持系统：Windows 10 / 11（64位）
| 版本类型 | 下载链接 | 提取码 | MD5 校验值 |
| --- | --- | --- | --- |
| 安装包 (推荐)  | 已废弃 | **sjtu** | `6fea681461ae528c57a597f9f337eec5` |
| 免安装版| 已废弃 | **sjtu** | `14df0a0c0d64e953adf991d1a32ccb4c` |


## v0.0.11
- 新增功能
    - 标签修改模块: 点击选取标签连通域修改
- Bug修复
    - 修复了Direction不符合右手定则的图像无法进行正确地定位与分割的问题
- 模型升级
    - 升级了心脏定位模型
- 字体修改
    - 统一替换字体为 HarmonyOS Sans

#### Windows 版本
支持系统：Windows 10 / 11（64位）
| 版本类型 | 下载链接 | 提取码 | MD5 校验值 |
| --- | --- | --- | --- |
| 安装包 (推荐)  | 已废弃 | **sjtu** | `dbc9c7afdcf1e6c77f7fac24b31d2583` |
| 免安装版| 已废弃 | **sjtu** | `fa4e75ff3f8ddfc7038c325a2e0de2dd` |


## v0.0.10
初始版本，已完成基础功能
- 分割模块：
    - 心脏定位
    - 综合CHD分割
    - TAPVC分割
    - ToF分割
- TAPVC模块
    - 术后静脉梗阻风险预测模型
- ToF模块
    - 介入肺动脉瓣膜评估辅助
- Ao模块
    - 主动脉缩窄分析展示
- 标签三维重建模块
- 标签修改模块
    - 画笔修改
    - 单标签整理修改
- 三维展示页面：旋转动画与旋转视频录制

#### Windows 版本
支持系统：Windows 10 / 11（64位）
| 版本类型 | 下载链接 | 提取码 | MD5 校验值 |
| --- | --- | --- | --- |
| 安装包     | 已废弃 | **sjtu** | `078868be6dd58967e050dbbb3f6e6846` |
| 免安装版   | 已废弃 | **sjtu** | `510a8a1a56fe95adc37f333e40f04d87` |
