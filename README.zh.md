<div align="right"><sub><a href="README.md">English</a> &nbsp;·&nbsp; <a href="README.ru.md">Русский</a> &nbsp;·&nbsp; <b>中文</b></sub></div>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/LevapVeeskela/LevapVeeskela/main/assets/hero-dark-zh.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/LevapVeeskela/LevapVeeskela/main/assets/hero-light-zh.svg">
    <img src="https://raw.githubusercontent.com/LevapVeeskela/LevapVeeskela/main/assets/hero-light-zh.svg" alt="Paul — 明斯克的高级软件工程师。为人和 AI 智能体打造本地优先的软件。" width="100%">
  </picture>
</p>

<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/LevapVeeskela/LevapVeeskela/main/assets/tagline-dark-zh.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/LevapVeeskela/LevapVeeskela/main/assets/tagline-light-zh.svg">
  <img src="https://raw.githubusercontent.com/LevapVeeskela/LevapVeeskela/main/assets/tagline-light-zh.svg" alt="面向 AI 智能体的本地优先工具 · 通过 MCP 实现编排、记忆与评审 · 每天运行多智能体工作流 · 正在打造 LV24 与 Harvest" width="640">
</picture>
</p>

<div align="center">

[AI 与智⁠能⁠体](#user-content-ai-与智能体) &nbsp;·&nbsp; [架⁠构](#user-content-架构与扩展) &nbsp;·&nbsp; [开⁠源⁠项⁠目](#user-content-开源项目) &nbsp;·&nbsp; [LV24 与 Harvest](#user-content-线上产品) &nbsp;·&nbsp; [职⁠业⁠路⁠径](#user-content-职业路径) &nbsp;·&nbsp; [联⁠系](#user-content-联系)

</div>

我是 **Paul**，常驻明斯克的高级软件工程师，在产品公司工作了 9 年。工作中，前端是 React 和 TypeScript，后端是 Go 和 .NET 服务；做自己的产品时，则选用最适合问题的工具。我仍然亲自设计数据模型、发布版本、评审 pull request，并参与值班。

我把大部分个人时间投入到 **AI 工程**上：为编程智能体开发并维护编排系统，以及它们所用的记忆与 MCP 工具，还有线上运行的 LLM 功能。这些工具都是本地优先的：运行在你自己的机器上，状态保存在普通文件、git 仓库或本地数据库里。我也在做 **LV24**（以地图为核心的白俄罗斯城市平台）和 **Harvest**（跨平台怪潮生存 Roguelite）。

## AI 与智能体

我每天都和智能体一起工作，也为它们搭建配套系统：谁负责什么、记住什么、能用哪些工具、结果如何验证。

<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/LevapVeeskela/LevapVeeskela/main/assets/agents-dark-zh.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/LevapVeeskela/LevapVeeskela/main/assets/agents-light-zh.svg">
  <img src="https://raw.githubusercontent.com/LevapVeeskela/LevapVeeskela/main/assets/agents-light-zh.svg" alt="工具如何协作：AI 智能体调用 MCP 服务器和 CLI，数据留在你自己的机器上" width="600">
</picture>
</p>

| 方向 | 我开发和维护的内容 | 位置 |
| --- | --- | --- |
| **编排** | 编排智能体把任务拆成相互独立的工作包，在 Claude Code、Codex 和 OpenCode 中并行运行子智能体，各自负责不同文件；集成之前，由评审智能体逐一检查结果。 | 日常实践 |
| **多模型评审** | 四位专家在不同模型上并行作答，再由主席模型汇总成一份计划。支持工具调用的免费模型会被自动发现、排序和探测。 | [lv24-opencode-consilium](https://github.com/LevapVeeskela/lv24-opencode-consilium) |
| **记忆与交接** | 项目状态、决策、失败的尝试和交接记录：每个智能体在会话开始时读取、结束时写回，在任何机器上都一样。为 Claude Code、Codex 和 OpenCode 提供会话钩子。 | [lv24-brain](https://github.com/LevapVeeskela/lv24-brain) |
| **进程监管** | 桌面监管程序负责启动后台智能体、监控其状态、崩溃后自动重启，并展示计划任务和运行记录。 | [lv24-brain-desktop](https://github.com/LevapVeeskela/lv24-brain-desktop) |
| **通过 MCP 提供工具** | CLI 和 MCP 服务器背后是同一个领域核心：安全审计、SEO 数据、架构图、Wi-Fi 诊断。 | [lv24-vigil](https://github.com/LevapVeeskela/lv24-vigil)、[lv24-seo-optimizer](https://github.com/LevapVeeskela/lv24-seo-optimizer)、[lv24-diagram](https://github.com/LevapVeeskela/lv24-diagram) |
| **安全边界** | 先做确定性检查，再交给模型：Vigil 只发送最少的上下文，而且只发给你选择的模型。 | [lv24-vigil](https://github.com/LevapVeeskela/lv24-vigil) |
| **VS Code 扩展** | 为一款闭源的本地 LLM 编辑器开发：支持 Agent Mode 和模型工具的聊天模型提供方、Hugging Face 的 GGUF 模型浏览器，以及一个运行时项目的语言支持。 | 闭源项目 |
| **线上 LLM** | LV24 的所有 LLM 调用（助手、Telegram 机器人、内容翻译）都经过同一个兼容 OpenAI 的密钥代理。 | [lv24.by](https://lv24.by) |

## 架构与扩展

| 方向 | 我做过的事 |
| --- | --- |
| **从单体到微服务** | 2021 年带领小团队把单体应用重写为微服务。 |
| **服务平台** | LV24 由 20 多个 NestJS 和 Go 服务组成，前面是 nginx 网关，后端使用 PostgreSQL、实时服务和用于日志的 ClickHouse。 |
| **共享核心** | 同一个领域模型支撑多个入口：CLI、MCP 服务器、桌面应用和 Flutter 客户端。 |
| **确定性模拟** | Harvest 的同一套确定性模拟运行在网页、移动端、Steam 桌面版和服务器上，并配有回放校验器。 |
| **容量控制** <img src="https://img.shields.io/badge/in%20development-F59E0B?style=flat-square" alt="in development" height="18" align="absmiddle"> | 兼容 OpenAI 的 AI 网关，带公平排队的准入控制和 PostgreSQL 用量账本；以及一个在容器中为每位用户运行智能体工作区的编排器。 |
| **团队与流程** | 自 2017 年起负责新项目架构、代码评审、任务规划和技术面试。 |

## 开源项目

| 项目 | 用途 | 技术 | 版本 |
| --- | --- | --- | --- |
| **[lv24-brain](https://github.com/LevapVeeskela/lv24-brain)**<br><sub>[文档](https://brain.lv24.by) · [PyPI](https://pypi.org/project/lv24-brain/)</sub> | 面向 AI 编程智能体与开发者的项目记忆：下一次会话从上次停下的地方继续。数据是你自己 git 仓库里的 Markdown。 | `Go` `MCP` `CLI` | [![lv24-brain release](https://img.shields.io/github/v/release/LevapVeeskela/lv24-brain?style=flat-square&label=&color=0369A1)](https://github.com/LevapVeeskela/lv24-brain/releases) |
| **[lv24-vigil](https://github.com/LevapVeeskela/lv24-vigil)**<br><sub>[PyPI](https://pypi.org/project/lv24-vigil/) · [Action](https://github.com/marketplace/actions/vigil-security-scan)</sub> | 本地优先的安全审计工具：先运行确定性规则，需要时再用你自己的模型分析结果。 | `Go` `MCP` | [![lv24-vigil release](https://img.shields.io/github/v/release/LevapVeeskela/lv24-vigil?style=flat-square&label=&color=0369A1)](https://github.com/LevapVeeskela/lv24-vigil/releases) |
| **[lv24-opencode-consilium](https://github.com/LevapVeeskela/lv24-opencode-consilium)** | OpenCode 的 AI 专家委员会：多个模型并行评审，再由主席模型汇总成一份计划。 | `TypeScript` `MCP` | [![lv24-opencode-consilium release](https://img.shields.io/github/v/release/LevapVeeskela/lv24-opencode-consilium?style=flat-square&label=&color=0369A1)](https://github.com/LevapVeeskela/lv24-opencode-consilium/releases) |
| **[lv24-seo-optimizer](https://github.com/LevapVeeskela/lv24-seo-optimizer)**<br><sub>[文档](https://seo.lv24.by) · [PyPI](https://pypi.org/project/lv24-seo/)</sub> | 以免费数据源为主的 SEO 控制中心：Search Console、Yandex、Bing、CrUX 和 PSI，并定时发送邮件报告。 | `Python` `MCP` | [![lv24-seo-optimizer release](https://img.shields.io/github/v/release/LevapVeeskela/lv24-seo-optimizer?style=flat-square&label=&color=0369A1)](https://github.com/LevapVeeskela/lv24-seo-optimizer/releases) |
| **[lv24-Wifi-Explorer](https://github.com/LevapVeeskela/lv24-Wifi-Explorer)** | 面向用户与 AI 智能体的 Wi-Fi 扫描工具：桌面应用、Flutter 客户端、CLI 和 MCP 服务器。 | `TypeScript` `Flutter` | [![lv24-Wifi-Explorer release](https://img.shields.io/github/v/release/LevapVeeskela/lv24-Wifi-Explorer?style=flat-square&label=&color=0369A1)](https://github.com/LevapVeeskela/lv24-Wifi-Explorer/releases) |
| **[lv24-diagram](https://github.com/LevapVeeskela/lv24-diagram)** | 通过 MCP 实现架构即代码：Mermaid、基于实时 PostgreSQL 结构的 ER 图、仓库扫描和 draw.io 桥接。 | `TypeScript` `MCP` | [![lv24-diagram release](https://img.shields.io/github/v/release/LevapVeeskela/lv24-diagram?style=flat-square&label=&color=0369A1)](https://github.com/LevapVeeskela/lv24-diagram/releases) |

**其他公开项目**

| 仓库 | 简介 |
| --- | --- |
| [lv24-brain-desktop](https://github.com/LevapVeeskela/lv24-brain-desktop) | LV24 Brain 桌面外壳：托盘、智能体监管、签名更新 |
| [cv](https://github.com/LevapVeeskela/cv) | 完全在浏览器中运行的简历生成器 |
| [lv24-vending-machine](https://github.com/LevapVeeskela/lv24-vending-machine) | 支持可插拔智能体的确定性交易内核 |
| [homebrew-tap](https://github.com/LevapVeeskela/homebrew-tap) · [scoop-bucket](https://github.com/LevapVeeskela/scoop-bucket) | LV24 应用的 Homebrew 和 Scoop 安装源 |

**闭源开发**：另有 13 个项目正在积极开发中，包括身份认证服务（IdP）、Rust 运行时、基于本地 LLM 的代码编辑器等。部分项目日后可能开源。

## 线上产品

| 产品 | 简介 | 平台 | 状态 |
| --- | --- | --- | --- |
| **[LV24](https://lv24.by)** | 以地图为核心的白俄罗斯城市平台：新闻、活动、电影、地点、汇率和各类服务，都在一张地图上。 | 网页、Flutter、API | <img src="https://img.shields.io/badge/live-22C55E?style=flat-square" alt="live" height="18" align="absmiddle"> |
| **[Harvest](https://harvest.lv24.by)** | 跨平台怪潮生存 Roguelite：所有平台共用同一套确定性模拟。 | 网页、移动端、Steam 桌面版 | <img src="https://img.shields.io/badge/live-22C55E?style=flat-square" alt="live" height="18" align="absmiddle"> |

## 职业路径

<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/LevapVeeskela/LevapVeeskela/main/assets/timeline-dark-zh.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/LevapVeeskela/LevapVeeskela/main/assets/timeline-light-zh.svg">
  <img src="https://raw.githubusercontent.com/LevapVeeskela/LevapVeeskela/main/assets/timeline-light-zh.svg" alt="职业路径：2017–2021 全栈开发工程师，2021 开发负责人，2021–2022 前端团队负责人，2022 年至今高级软件工程师" width="520">
</picture>
</p>

<details>
<summary>文字版</summary>

| 时间 | 经历 |
| --- | --- |
| 2017⁠–⁠2021 | **全栈开发工程师**。后端使用 C#/.NET，前端使用 Angular、Vue 和 React。 |
| 2021 | **开发负责人**，带领小团队把单体应用重写为微服务。 |
| 2021⁠–⁠2022 | **前端团队负责人**。同时推进三个产品，全部上线。 |
| 2022 至今 | **高级软件工程师**，就职于明斯克的产品团队：架构设计、代码评审、技术面试。 |

</details>

2017 年以来一直在产品公司工作。

## 技术栈

| 方向 | 技术 |
| --- | --- |
| **语言** | `TypeScript` `Go` `Python` `C#` `Rust` `Dart` |
| **前端与应用** | `React` `Angular` `Vue` `Flutter` `Tauri` `VS Code API` |
| **后端** | `NestJS` `ASP.NET Core` `Go services` `Fastify` |
| **数据与基础设施** | `PostgreSQL` `SQLite` `ClickHouse` `Docker` `nginx` |
| **AI** | `MCP` `OpenAI-compatible APIs` `Claude Code` `Codex` `OpenCode` `GGUF` |

## 数据

<div align="center">
<a href="https://github.com/LevapVeeskela?tab=repositories"><picture><source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=LevapVeeskela&amp;layout=compact&amp;langs_count=8&amp;bg_color=00000000&amp;hide_border=true&amp;disable_animations=true&amp;title_color=38BDF8&amp;text_color=94A3B8&amp;locale=cn"><source media="(prefers-color-scheme: light)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=LevapVeeskela&amp;layout=compact&amp;langs_count=8&amp;bg_color=00000000&amp;hide_border=true&amp;disable_animations=true&amp;title_color=0369A1&amp;text_color=475569&amp;locale=cn"><img src="https://github-readme-stats.vercel.app/api/top-langs/?username=LevapVeeskela&amp;layout=compact&amp;langs_count=8&amp;bg_color=00000000&amp;hide_border=true&amp;disable_animations=true&amp;title_color=0369A1&amp;text_color=475569&amp;locale=cn" alt="GitHub 公开仓库中使用最多的语言" width="320"></picture></a>
<a href="https://github.com/LevapVeeskela"><picture><source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com/?user=LevapVeeskela&amp;background=00000000&amp;hide_border=true&amp;disable_animations=true&amp;stroke=38BDF8&amp;ring=8B5CF6&amp;fire=F59E0B&amp;currStreakNum=F8FAFC&amp;currStreakLabel=38BDF8&amp;sideNums=F8FAFC&amp;sideLabels=94A3B8&amp;dates=94A3B8&amp;locale=zh_Hans"><source media="(prefers-color-scheme: light)" srcset="https://streak-stats.demolab.com/?user=LevapVeeskela&amp;background=00000000&amp;hide_border=true&amp;disable_animations=true&amp;stroke=0284C7&amp;ring=7C3AED&amp;fire=D97706&amp;currStreakNum=0B1220&amp;currStreakLabel=0369A1&amp;sideNums=0B1220&amp;sideLabels=475569&amp;dates=475569&amp;locale=zh_Hans"><img src="https://streak-stats.demolab.com/?user=LevapVeeskela&amp;background=00000000&amp;hide_border=true&amp;disable_animations=true&amp;stroke=0284C7&amp;ring=7C3AED&amp;fire=D97706&amp;currStreakNum=0B1220&amp;currStreakLabel=0369A1&amp;sideNums=0B1220&amp;sideLabels=475569&amp;dates=475569&amp;locale=zh_Hans" alt="GitHub 贡献：总数、当前连续天数和最长连续天数" width="480"></picture></a>
</div>
<div align="center"><sub>语言占比仅统计公开仓库。</sub></div>

## 联系

| 用途 | 联系方式 |
| --- | --- |
| **招聘合作** | [LinkedIn](https://www.linkedin.com/in/veeskela/) · [paulalexeev10@gmail.com](mailto:paulalexeev10@gmail.com) |
| **智能体工具** | 在你使用的仓库中提交 issue，例如 [lv24-brain](https://github.com/LevapVeeskela/lv24-brain/issues) |
| **LV24 与 Harvest** | [lv24.by](https://lv24.by) · [harvest.lv24.by](https://harvest.lv24.by) · [Telegram](https://t.me/LV24by) |
| **其他** | [Instagram](https://www.instagram.com/levap_veeskela/) |

欢迎有意思的项目合作——通过 [Telegram](https://t.me/LV24by) 或[邮件](mailto:paulalexeev10@gmail.com)联系。
