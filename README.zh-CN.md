<p align="center">
  <img src="assets/banner.svg" alt="TrueHRV — 多域生理信号工作台" width="100%" />
</p>

<h1 align="center">TrueHRV</h1>

<p align="center">
  面向 Windows 的本地化多域生理信号工作台：心电 / 呼吸 / 睡眠 / 饮水。
</p>

<p align="center">
  <a href="https://github.com/BuTrue/TrueHRV-Releases/releases"><img alt="release" src="https://img.shields.io/github/v/release/BuTrue/TrueHRV-Releases?include_prereleases&label=release&color=22D3EE"></a>
  <a href="https://github.com/BuTrue/TrueHRV-Releases/releases"><img alt="downloads" src="https://img.shields.io/github/downloads/BuTrue/TrueHRV-Releases/total?color=34D399"></a>
  <img alt="platform" src="https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-0078D4?logo=windows11&logoColor=white">
  <img alt="built with" src="https://img.shields.io/badge/built%20with-Tauri%202%20%C2%B7%20Rust%20%C2%B7%20React-24C8DB">
  <img alt="status" src="https://img.shields.io/badge/status-beta-FBBF24">
  <img alt="license" src="https://img.shields.io/badge/license-All%20rights%20reserved-lightgrey">
</p>

<p align="center">
  <a href="README.md">English</a> · <b>简体中文</b>
</p>

> [!IMPORTANT]
> **公开构建尚未发布。** 本仓库是 TrueHRV 的官方二进制发布通道。首个安装包就绪后会出现在
> [Releases](https://github.com/BuTrue/TrueHRV-Releases/releases)。
> 只关注发布：Watch → Releases only 即可收到通知。

---

## 为什么是 TrueHRV

实验室的生理数据常常分散在多种格式和多个分析软件里。TrueHRV 把一次实验最常见的四个分析域
放进同一个窗口：从原始记录到标注、指标，再到可直接计算的 Excel 工作簿，不需要反复换软件或
重复导出。

- **一个工作台，四个域**——心电/HRV、呼吸、睡眠、饮水。
- **本地优先**——记录、标注和结果只留在本机；无遥测、无账号、不上传。
- **真实实验格式**——ADICHT（`.adicht`）、EDF/BDF、TXT/MKT、DB3 评分文件。
- **可复现的输出**——逐 epoch 指标、转移矩阵、bout 统计，Excel 中保持数值格式。

## 功能概览

| 分析域 | 主要能力 |
|---|---|
| **心电 / HRV** | R 峰检测与可编辑标注、RR/HRV 指标（时域、频域、Poincaré）、按设置阈值的 pNN、富指标表、心搏与 RR 导出 |
| **呼吸** | 呼吸与 sniff 事件检测、行为标注（长按连续标注）、频谱窗选择、按标签的 bout/间隔统计 |
| **睡眠** | EDF/DB3 导入、阈值或 ONNX 分期、人工评分与标签编辑、hypnogram、转移矩阵、bout 时长、昼夜与时间分箱工作簿 |
| **饮水** | 双瓶舔水检测、逐瓶计数/时长/体积、爆发与餐微结构、ILI 分布、带置信区间的偏好指数、多通道批量分析 |

| 格式 | |
|---|---|
| 记录 | `.adicht`（ADICHT）、`.edf` / `.bdf`、`.txt` / `.mkt` |
| 评分 / 标注 | DB3、同名行为 `.xlsx`、配套标注文件 |
| 项目 | `.sl` 项目文件（标签、每标签视图、模型、阈值、未保存标注） |
| 导出 | Excel 多 sheet 工作簿、CSV、JSON、矢量波形复制 |

## 下载与安装

> 公开构建**尚未发布**。以下为发布后的安装方式。

1. 打开 [Releases](https://github.com/BuTrue/TrueHRV-Releases/releases)。
2. 下载最新的 `TrueHRV_<version>_x64-setup.exe`（安装版）或
   `TrueHRV_<version>_portable.zip`（免安装版）。
3. 使用同页的 `SHA256SUMS.txt` 校验下载。
4. 运行安装包。Windows SmartScreen 可能提示新发布者；以 SHA-256 校验为准。

**系统要求：** Windows 10 / 11（x64），最低 8 GB 内存（24 小时多通道记录建议 16 GB），
无需独立显卡。

## 快速开始

1. **打开记录**——`文件 → 打开记录…`（Ctrl+O）。软件会根据文件类型与元数据建议分析域；
   随时切换分析域，波形视图不丢失。
2. **选择通道**——多通道文件可指定分析通道与泳道顺序。
3. **运行分析**——每个分析域只有一个分析入口；模型与阈值保存在设置中心与项目文件中。
4. **查看与标注**——四个域都支持可编辑标注，结果区随标注更新。
5. **导出**——从结果卡导出 Excel、CSV、JSON，或把选区波形复制为矢量图。
6. **保存项目**——`文件 → 保存项目…`（Ctrl+Shift+S）写出 `.sl` 文件，包含标签、视图、
   模型、阈值与未保存标注；重新打开即恢复会话，源文件缺失会以离线项目打开并明确提示。

## 界面布局

<p align="center">
  <img src="assets/workbench-schematic.svg" alt="TrueHRV 工作台布局示意" width="100%" />
</p>

<sub>窗口布局示意（非截图）：文件标签、分析域侧栏、多通道波形与分期条、结果区、状态栏。</sub>

## 路线图

| 状态 | 项目 |
|---|---|
| ✅ | 四域分析、标注、项目文件、设置中心 |
| ✅ | 每域视图记忆、通道顺序与泳道配色、设置搜索 |
| 🔄 | 推理分数缓存与阈值增量重着色（不二次推理） |
| 🔄 | 扩展兼容矩阵（EDF/BDF 全变体、DB3 变体、ADI 记录） |
| 🔄 | 国际化（中英文切换） |
| 📋 | 启动 splash 与进度优化、签名安装包、自动更新 |

路线图是计划而非承诺。已发布内容以 [Releases](https://github.com/BuTrue/TrueHRV-Releases/releases) 为准。

## 常见问题

<details>
<summary><b>TrueHRV 会上传我的数据吗？</b></summary>

不会。所有处理在本机完成；没有遥测、没有统计上报，也没有携带记录内容的网络请求。软件可完全离线使用。
</details>

<details>
<summary><b>为什么仓库里没有源代码？</b></summary>

本仓库只作为公开二进制通道，源代码在私有仓库维护。欢迎在这里提交缺陷与需求，但不接受源代码 PR。
</details>

<details>
<summary><b>支持哪些 Windows 版本？</b></summary>

Windows 10 / 11 x64。构建尚未发布。
</details>

<details>
<summary><b>可以用于临床诊断吗？</b></summary>

不可以。TrueHRV 是科研与分析工具，不是医疗器械，不得用于临床诊断或治疗决策。
</details>

## 社区与支持

- **缺陷报告**——使用 [缺陷模板](https://github.com/BuTrue/TrueHRV-Releases/issues/new?template=bug_report.yml)，
  附版本、Windows 版本、分析域、文件类型与复现步骤。请勿上传敏感受试者数据；使用合成或最小复现文件。
- **功能需求**——使用 [需求模板](https://github.com/BuTrue/TrueHRV-Releases/issues/new?template=feature_request.yml)。
- **使用问题与工作流**——到 [Discussions](https://github.com/BuTrue/TrueHRV-Releases/discussions) 发帖。
- **安全**——请私下报告，见 [SECURITY.md](SECURITY.md)。

## 仓库范围

本仓库**只包含文档、模板与发布的二进制**。不存放产品源代码、研究数据或测试记录；发布资产挂在
tagged release 上，不进入提交历史。

## 许可

Copyright © 2026 TrueHRV Project. 保留所有权利。编译后的二进制仅供个人与学术研究使用；
再分发、修改或商业使用需书面许可。详见 [LICENSE.md](LICENSE.md)。
