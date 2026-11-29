<p align="center">
  <img src="assets/mollom.webp" alt="MolloM blue ribbon mark" width="560">
</p>

<h1 align="center">MolloM</h1>
<p align="center"><strong>分子计算工作台 · Molecular computing workbench</strong></p>
<p align="center">
  <a href="#download">下载 / Download</a> ·
  <a href="https://liaochenyan.com/zh/apps/MolloM/">官网 / 中文</a> ·
  <a href="https://liaochenyan.com/en/apps/MolloM/">Product site / English</a> ·
  <a href="#manuals">多语言手册 / Manuals</a>
</p>

MolloM 把结构准备、分子对接、多轮筛选和 GROMACS 分析放进同一个桌面项目。可以在本机或授权的 SSH 服务器上使用已有计算工具，并保留参数、任务日志和候选来源。

Prepare structures, run docking, screen candidates in rounds and analyse GROMACS trajectories in one desktop project. Use supported engines locally or over SSH and keep parameters, logs and candidate provenance with the project.

<a id="download"></a>

## 下载 / Download

| 平台 / Platform | 安装包 / Installer | 发布状态 / Release status |
| --- | --- | --- |
| **macOS 14+ · Apple Silicon** | **[0.309.0 DMG](https://github.com/ChenyanLiao/MolloM/releases/download/v0.309.0/MolloM_0.309.0_macOS_arm64.dmg)** | 正式版，Developer ID 签名及 Apple 公证。 / Stable, signed and notarized. |
| **Windows 10 / 11 · x64** | **[0.308.0 EXE](https://github.com/ChenyanLiao/MolloM/releases/download/v0.308.0-preview-74b07473b/MolloM_0.308.0_Windows_x64_Preview_Setup.exe)** | 未签名开发者预览，真机待验。 / Unsigned developer preview, physical PC testing pending. |

[Mac 0.309.0 版本说明 / Mac release notes](https://github.com/ChenyanLiao/MolloM/releases/tag/v0.309.0) · [Windows 预览说明 / Windows preview notes](https://github.com/ChenyanLiao/MolloM/releases/tag/v0.308.0-preview-74b07473b)

Mac **0.309.0** 修复 Kimi Code 模型验证误报。从 0.308.1 的「设置 → 关于」发起更新，应用下载并验签后手动替换再重开。公开安装包已在 Mac 隔离工作区验证恢复原项目、任务、已保存草稿和日志。

Mac **0.309.0** fixes a false negative when verifying Kimi Code. Start from **Settings → About** in 0.308.1, then replace the app manually after download and verification. An isolated upgrade with the public packages recovered the project, task, saved draft and logs.

## 工作流 / Workflows

| 工作流 | What you can do |
| --- | --- |
| **本机、SSH 与任务监控** | Check available tools and CPU/GPU resources. Follow local, Slurm or PBS tasks, logs and results. |
| **批量对接与多轮筛选** | Prepare inputs, inspect the 3D box, use Vina or GNINA, carry selected candidates into another round, retry failed items and resume supported exports. |
| **GROMACS 与轨迹分析** | Import a system or reconnect an existing run, review settings and checkpoints, then inspect RMSD, radius of gyration and supported trajectory exports. |
| **AI 助手与 MCP** | Configure a model and review context before sending it. MCP clients can read authorized task data. Actions that make changes require confirmation. |

<details>
<summary>界面截图 / Workbench screenshot</summary>

<img src="assets/workbench.webp" alt="MolloM desktop docking parameter page using demo settings" width="840">

示例配置及模拟任务。 / Demo settings and simulated task data.

</details>

本地功能可在无云账号的情况下使用。移动端仍在开发，局域网配对和部分监控已验证，外网及系统推送待验。计算工具和部分功能取决于目标环境。

Local features can be used without a cloud account. Mobile pairing and selected monitoring have been tested on a local network. Public internet access and system push notifications await validation. Available tools and functions depend on the compute environment.

<a id="manuals"></a>

## 多语言手册 / Manuals

[简体中文](https://liaochenyan.com/zh/apps/MolloM/guide/) · [繁體中文](https://liaochenyan.com/zh-Hant/apps/MolloM/guide/) · [English](https://liaochenyan.com/en/apps/MolloM/guide/) · [Deutsch](https://liaochenyan.com/de/apps/MolloM/guide/) · [Français](https://liaochenyan.com/fr/apps/MolloM/guide/) · [Español](https://liaochenyan.com/es/apps/MolloM/guide/) · [Italiano](https://liaochenyan.com/it/apps/MolloM/guide/) · [日本語](https://liaochenyan.com/ja/apps/MolloM/guide/) · [Português](https://liaochenyan.com/pt/apps/MolloM/guide/) · [Русский](https://liaochenyan.com/ru/apps/MolloM/guide/) · [ไทย](https://liaochenyan.com/th/apps/MolloM/guide/)

[AI Agent / MCP 指南](https://liaochenyan.com/guides/mollom/agent-guide.md) · [问题反馈 / Report an issue](https://github.com/ChenyanLiao/MolloM/issues)
