<p align="center">
  <img src="assets/mollom.webp" alt="MolloM" width="260">
</p>

<h1 align="center">MolloM</h1>
<p align="center"><strong>分子计算工作台 · Molecular computing workbench</strong></p>
<p align="center">
  <a href="#download">下载 / Download</a> ·
  <a href="https://liaochenyan.com/zh/apps/MolloM/">中文官网</a> ·
  <a href="https://liaochenyan.com/en/apps/MolloM/">English site</a> ·
  <a href="#quick-start">快速开始 / Quick start</a> ·
  <a href="#manuals">手册 / Guides</a>
</p>

MolloM 是一个分子计算工作台。用同一个项目准备结构、管理本机或 SSH 任务、筛选候选并分析 GROMACS 轨迹。任务参数、日志和结果来源随项目保留。

MolloM brings structure preparation, local and SSH jobs, candidate screening and GROMACS trajectory analysis into one workbench. Keep the parameters, logs and provenance with the project.

<a id="download"></a>

## 下载 / Download

**[MolloM 0.312.0 · Mac Apple Silicon](https://github.com/ChenyanLiao/MolloM/releases/tag/v0.312.0)** · [0.311.0 平台预览 / Platform previews](https://github.com/ChenyanLiao/MolloM/releases/tag/v0.311.0)

| 平台 / Platform | 下载 / Download | 验收状态 / Status |
| --- | --- | --- |
| **macOS · Apple Silicon** | [0.312.0 DMG](https://github.com/ChenyanLiao/MolloM/releases/download/v0.312.0/MolloM_0.312.0_macOS_arm64.dmg) | 正式版，已签名并公证 / Stable, signed and notarized |
| **macOS · Intel** | [0.311.0 DMG](https://github.com/ChenyanLiao/MolloM/releases/download/v0.311.0/MolloM_0.311.0_macOS_x64_Preview.dmg) | 已公证的预览，Intel 真机待验 / Notarized preview, physical Intel Mac testing pending |
| **Windows · x64** | [0.311.0 EXE](https://github.com/ChenyanLiao/MolloM/releases/download/v0.311.0/MolloM_0.311.0_Windows_x64_Preview_Setup.exe) | 未签名预览，真机待验 / Unsigned preview, physical PC testing pending |
| **Linux · x64** | [0.311.0 AppImage](https://github.com/ChenyanLiao/MolloM/releases/download/v0.311.0/MolloM_0.311.0_Linux_x64_Preview.AppImage) · [0.311.0 DEB](https://github.com/ChenyanLiao/MolloM/releases/download/v0.311.0/MolloM_0.311.0_Linux_x64_Preview.deb) | 预览，桌面待验 / Preview, Linux desktop testing pending |

Apple Silicon 正式版需要 macOS 14 或更新版本。Intel 预览已用 Rosetta 验证启动。Linux 两种预览包均已核对包内版本与 x64 架构。

Apple silicon requires macOS 14 or later. The Intel preview launched under Rosetta. The version and x64 architecture were verified in both Linux packages.

Apple Silicon 0.312.0 会区分 GNINA 选项检查超时和缺少选项。可直接重试所选构象，并按原编号续做远端配对导出。膜体系向导保留计算目标，支持复核建议的原子组。账号服务支持时，账号页可只读查看 Free/Pro 权益，接口不可用时显示未知。

On Apple silicon, 0.312.0 distinguishes GNINA help timeouts from missing options. Retry a failed pose read or resume a paired remote export by its original ID. The membrane workflow retains the compute target and lets you review suggested atom groups. Account settings show your Free/Pro entitlement when supported by your account service. An unavailable endpoint leaves the status unknown.

<a id="quick-start"></a>

## 快速开始 / Quick start

1. **选择安装包 / Choose a package.** Mac 请核对 Apple Silicon 或 Intel。Linux 可给 AppImage 加执行权限后运行，或在兼容的 Debian 系桌面安装 DEB。 / On Mac, check the chip type. On Linux, make the AppImage executable or install the DEB on a compatible Debian-based desktop.
2. **连接计算环境 / Set up the compute target.** 在「计算环境与软件中心」选择本机或 SSH，检查所需计算程序和可用资源。 / In Compute Environment & Software Center, choose local or SSH and check your tools and resources.
3. **从小项目开始 / Start small.** 先用一个受体和少量配体验证设置、日志和结果；已有轨迹可直接进入分析。 / Verify settings, logs and results with a small docking project, or open an existing trajectory for analysis.

**Apple Silicon 0.309.0 → 0.310.0** · 在「设置 → 关于」检查更新，下载并验签后手动替换应用，再重新打开。 / Check for updates in **Settings → About**, then replace and reopen the app after verification. The isolated update test restored the project, task, saved draft and logs.

## 工作流 / Workflows

| 模块 / Area | 功能 / What you can do |
| --- | --- |
| **计算与监控 / Compute and monitoring** | 核对 CPU、GPU 和软件环境，查看 Slurm 或 PBS 任务及日志。 / Check CPU, GPU and software availability, then follow Slurm or PBS jobs and logs. |
| **对接与筛选 / Docking and screening** | 检查三维搜索盒，运行 Vina 或 GNINA，筛选候选并建立下一轮。 / Review the 3D box, use Vina or GNINA and carry selected candidates into another round. |
| **GROMACS 与分析 / GROMACS and analysis** | 导入已有体系或接回旧任务，查看 RMSD、回转半径及轨迹。 / Import a system or reconnect a run and inspect RMSD, radius of gyration and trajectories. |
| **AI Agent 与 MCP / AI Agent and MCP** | 预览将要发送的任务上下文，按授权读取结果，执行变更前确认。 / Review task context before sending it, read authorized results and confirm actions that make changes. |

<p align="center"><img src="assets/workbench.webp" alt="MolloM desktop docking parameters with demo settings" width="840"></p>

<sub>示例配置及模拟任务。 / Demo settings and simulated task data.</sub>

本地功能可在无云账号的情况下使用。移动端仍在开发，局域网配对和部分监控已验证，外网及系统推送待验。计算工具和部分功能取决于目标环境。

Local features can be used without a cloud account. Mobile pairing and selected monitoring have been tested on a local network. Public internet access and system push notifications await validation. Available tools and functions depend on the compute environment.

<a id="manuals"></a>

## 多语言手册 / Manuals

[简体中文](https://liaochenyan.com/zh/apps/MolloM/guide/) · [繁體中文](https://liaochenyan.com/zh-Hant/apps/MolloM/guide/) · [English](https://liaochenyan.com/en/apps/MolloM/guide/) · [Deutsch](https://liaochenyan.com/de/apps/MolloM/guide/) · [Français](https://liaochenyan.com/fr/apps/MolloM/guide/) · [Español](https://liaochenyan.com/es/apps/MolloM/guide/) · [Italiano](https://liaochenyan.com/it/apps/MolloM/guide/) · [日本語](https://liaochenyan.com/ja/apps/MolloM/guide/) · [Português](https://liaochenyan.com/pt/apps/MolloM/guide/) · [Русский](https://liaochenyan.com/ru/apps/MolloM/guide/) · [ไทย](https://liaochenyan.com/th/apps/MolloM/guide/)

[AI Agent / MCP 指南](https://liaochenyan.com/guides/mollom/agent-guide.md) · [问题反馈 / Report an issue](https://github.com/ChenyanLiao/MolloM/issues)
