## 立子 · Lizi

**个人开发者 · Android 系统层 · 内核移植 · AI Agent 工具链**

> 正在把 **iOS 16.5（Darwin / XNU 22.5.0）** 移植到 **联发科天玑 8100（MT6895）** 平台，同时折腾 Android 高解析音频链路与多智能体 CLI 编排工具。

[![酷安：六百斤的立子](https://img.shields.io/badge/%E9%85%B7%E5%AE%89-%E5%85%AD%E7%99%BE%E6%96%A4%E7%9A%84%E7%AB%8B%E5%AD%90-2C7BE5?style=flat-square&logo=android&logoColor=white)](https://www.coolapk.com/u/34747056)
[![Redmi Note 11T Pro](https://img.shields.io/badge/Redmi_Note_11T_Pro-xaga%20%C2%B7%20MT6895-orange?style=flat-square&logo=xiaomi&logoColor=white)](https://www.mi.com/)
[![OnePlus 13](https://img.shields.io/badge/OnePlus_13-PJZ110%20%C2%B7%20ColorOS%2017-black?style=flat-square&logo=oneplus&logoColor=white)](https://www.oneplus.com/cn/13)
[![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=flat-square&logo=ubuntu&logoColor=white)](https://ubuntu.com/)
[![Windows](https://img.shields.io/badge/Windows-444C56?style=flat-square&logo=windows&logoColor=white)](https://www.microsoft.com/en-us/windows)

### AI Agent 与自动化工具链

| 项目 | 核心架构与特性 |
| :--- | :--- |
| **[dsh-ensp](https://github.com/lizi600jin/dsh-ensp)**<br>`eNSP` · `MCP` · `DSH Plugin`<br>[![stars](https://img.shields.io/github/stars/lizi600jin/dsh-ensp?style=flat-square&color=6e7681)](https://github.com/lizi600jin/dsh-ensp) | **华为 eNSP 实验自动化（npm `dsh-ensp`）**<br>生成 eNSP 可直接打开的 `.topo` 拓扑，自动启动设备并逐条下发配置、核对提示符返回，出错即中断回报行号与原始输出；提供 CLI、MCP Server 与 DSH 插件三种调用方式，内置 23 个场景预设。 |
| **[hive-mode](https://github.com/lizi600jin/hive-mode)**<br>`Doubao CLI` · `/swarm` · `Mission Control`<br>[![stars](https://img.shields.io/github/stars/lizi600jin/hive-mode?style=flat-square&color=6e7681)](https://github.com/lizi600jin/hive-mode) [![release](https://img.shields.io/github/v/release/lizi600jin/hive-mode?style=flat-square&color=f59e0b)](https://github.com/lizi600jin/hive-mode/releases) | **豆包 CLI & 桌面版零依赖多智能体蜂巢编排插件（v2.0）**<br>纯 Python 标准库实现，支持 Git Worktree 并行开发、`git merge-tree` 跨分支冲突预检、积分熔断护栏、单 Worker 暂停/恢复与可配置跨模块终审；内置深浅双主题 Mission Control 看板，支持 5 大模型官方 Logo 与简中社区 Q 版 AI 娘一键切肤及自定义外号。 |

### 内核移植与 Android 音频系统层

| 项目 | 核心架构与实现进展 |
| :--- | :--- |
| **[hakios-xaga](https://github.com/lizi600jin/hakios-xaga)**<br>`XNU 22.5.0` · `iOS 16.5` · `MT6895`<br>[![stars](https://img.shields.io/github/stars/lizi600jin/hakios-xaga?style=flat-square&color=6e7681)](https://github.com/lizi600jin/hakios-xaga) | **天玑 8100 平台 iOS 16.5 移植（实验性）**<br>打通 `LK → mtkloader → XNU` 引导链路，支持 UFS 挂载读取 APFS 文件系统，已点亮 `1080×2460 @ 60fps` 桌面用户态；触控、USB 与 GPU 驱动推进中。 |
| **[hifi-src-bypass](https://github.com/lizi600jin/hifi-src-bypass)**<br>`AudioFlinger` · `USB HAL` · `WebUI`<br>[![stars](https://img.shields.io/github/stars/lizi600jin/hifi-src-bypass?style=flat-square&color=6e7681)](https://github.com/lizi600jin/hifi-src-bypass) | **全机型 Android 音频重采样旁路直通**<br>逐层解除音频策略 XML、USB HAL 采样率表、厂商 HiFi 通道与音量曲线四处系统上限，打通 `96kHz → 384kHz`、`16 / 24 / 32-bit` 无损输出链路，附带 WebUI 与 `hifi doctor` 校验。 |
| **[OnePlus13-Dolby-Atmos](https://github.com/lizi600jin/OnePlus13-Dolby-Atmos)**<br>`OnePlus 13` · `Dolby Atmos` · `ColorOS 17`<br>[![stars](https://img.shields.io/github/stars/lizi600jin/OnePlus13-Dolby-Atmos?style=flat-square&color=6e7681)](https://github.com/lizi600jin/OnePlus13-Dolby-Atmos) | **一加 13 杜比全景声与双扬精校音频模块**<br>面向 PJZ110 / ColorOS 17（KernelSU / SukiSU），结合扬声器频响精校与杜比全景声链路调优。 |
| **[xaga-dolby-audio](https://github.com/lizi600jin/xaga-dolby-audio)**<br>`xaga` · `Dolby` · `Dual-Route EQ`<br>[![stars](https://img.shields.io/github/stars/lizi600jin/xaga-dolby-audio?style=flat-square&color=6e7681)](https://github.com/lizi600jin/xaga-dolby-audio) | **Redmi Note 11T Pro / Pro+（xaga）杜比全场景音效模块**<br>外放双扬独立精校、耳机纯净声场与独立 EQ，外放与耳机双路杜比独立记忆，刷入即用。 |

### 技术栈与工具链

![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black) ![Shell](https://img.shields.io/badge/Shell-4EAA25?style=flat-square&logo=gnu-bash&logoColor=black) ![Java](https://img.shields.io/badge/Java-B07219?style=flat-square&logo=openjdk&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)

| 领域 | 涉及技术与组件 |
| :--- | :--- |
| **引导与内核移植** | `LK / XNU` · `APFS` · `设备树 (Device Tree)` · `adb / fastboot` |
| **Android 音频链路** | `AudioFlinger` · `ALSA / tinyalsa` · `USB Audio HAL` · `Dolby Atmos` |
| **Root 生态与系统层** | `Magisk / KernelSU / SukiSU / APatch` · `systemless mount` · `SELinux` |
| **AI Agent 与开发工具** | `Doubao CLI / Hive Mode` · `DeepSeek Harness` · `MCP` · `Node.js` · `Git Worktree` |

### 开源数据

<p align="center">
  <img height="165" src="https://github-readme-stats-eight-theta.vercel.app/api?username=lizi600jin&show_icons=true&count_private=true&include_all_commits=true&theme=github_dark&hide_border=true&bg_color=0d1117&title_color=e6edf3&icon_color=58a6ff&text_color=8b949e&hide=issues,prs,contribs" alt="GitHub 统计" />
  &nbsp;
  <img height="165" src="https://github-readme-stats-eight-theta.vercel.app/api/top-langs/?username=lizi600jin&layout=normal&langs_count=6&theme=github_dark&hide_border=true&bg_color=0d1117&title_color=e6edf3&icon_color=58a6ff&text_color=8b949e" alt="主要语言" />
</p>
