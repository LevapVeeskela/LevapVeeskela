<div align="right"><sub><a href="README.md">English</a> &nbsp;·&nbsp; <a href="README.ru.md">Русский</a> &nbsp;·&nbsp; <b>中文</b></sub></div>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/LevapVeeskela/LevapVeeskela/main/assets/hero-dark-zh.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/LevapVeeskela/LevapVeeskela/main/assets/hero-light-zh.svg">
    <img src="https://raw.githubusercontent.com/LevapVeeskela/LevapVeeskela/main/assets/hero-light-zh.svg" alt="Paul · 高级软件工程师 / AI 自动化工程师 · 明斯克 · LV24" width="100%">
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/LevapVeeskela/LevapVeeskela/main/assets/tagline-dark-zh.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/LevapVeeskela/LevapVeeskela/main/assets/tagline-light-zh.svg">
    <img src="https://raw.githubusercontent.com/LevapVeeskela/LevapVeeskela/main/assets/tagline-light-zh.svg" alt="软件架构 · 应用开发 · AI 与 MCP" width="640">
  </picture>
</p>

<div align="center">

[产品](#user-content-线上产品) &nbsp;·&nbsp; [工程实践](#user-content-工程实践) &nbsp;·&nbsp; [LV24 生态](#user-content-lv24-生态与-ai-智能体) &nbsp;·&nbsp; [开源项目](#user-content-开源项目) &nbsp;·&nbsp; [职业经历](#user-content-职业路径) &nbsp;·&nbsp; [联系](#user-content-联系)

</div>

我是 **Paul**，一名在明斯克工作的高级软件工程师 / AI 自动化工程师。自 **2017 年**以来，我一直在产品团队工作，专注于**软件架构设计**和 **AI 工程**。

在 [LV24](https://lv24.by/about)，从绘制第一张架构图、设计数据模型，到把应用发布到 App Store 和 RuStore，我都亲自参与。我编写后端服务、开发界面、部署应用，也负责上线后的运维。

## 我最近在做什么

- 在我们的内部 AI 实验室 **LV24 Forge**，我研究如何改进模型架构，让企业能更好地在自己的设备上运行模型。
- 为**自主 AI 智能体**开发工具，让它们记住团队的决策，并在授权范围内工作。
- 持续开发城市服务平台 **LV24 City**，完善白俄罗斯本地活动和服务的交互式地图。
- 开发**跨平台应用**和开发者工具，包括桌面实用程序和 VS Code 扩展。

## 线上产品

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/LevapVeeskela/LevapVeeskela/main/assets/agents-dark-zh.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/LevapVeeskela/LevapVeeskela/main/assets/agents-light-zh.svg">
    <img src="https://raw.githubusercontent.com/LevapVeeskela/LevapVeeskela/main/assets/agents-light-zh.svg" alt="我的项目涵盖城市服务、移动应用、Harvest、LV24 Desktop Commander、VS Code 与 MCP、LV24 Brain 以及非公开实验室 LV24 Forge。" width="640">
  </picture>
</p>

- **[LV24 City](https://lv24.by/)** 将白俄罗斯各地的音乐会、电影场次、周边场所和本地新闻汇集在一张地图上。我用 Flutter 开发了 **LV24 Mobile** 移动客户端，支持 [iOS](https://apps.apple.com/by/app/lv24/id6834985323) 和 [Android](https://www.rustore.ru/catalog/app/by.lv24.lv24)。[下载 Android APK](https://lv24.by/downloads/lv24-android.apk)
- **[LV24 CV](https://lv24.by/cv)** 让你在浏览器里制作简历、导出文件或分享链接。
- **[Harvest（收获）](https://harvest.lv24.by/)** 是一款支持 1 至 4 人合作的生存类 Roguelite 游戏。可在浏览器、[iOS](https://apps.apple.com/us/app/harvest-%D0%B6%D0%B0%D1%82%D0%B2%D0%B0/id6834985210) 和 [Android](https://harvest.lv24.by/download/harvest-android.apk) 上游玩，桌面版尚未发布。
- **[LV24 Desktop Commander](https://mcp.lv24.by/)** 通过 MCP 让 ChatGPT、Claude 等 AI 助手访问你在电脑上选定的文件夹。你可以指定权限，在保存前查看修改内容。
- **[LV24 Brain](https://brain.lv24.by/)** 将团队决策、失败的尝试和交接记录以 Markdown 文件保存在团队自己的 Git 仓库中，开发者和编程智能体都能接着上次的进度继续工作。

## 工程实践

- **架构与 API。** 我划分微服务边界，用架构图说明服务间如何交换数据。在 LV24，我参与了后端从 NestJS 向 Go 的迁移。
- **地图与路线。** 我用 PostGIS 存储地理数据，用 MapLibre 在地图上显示附近的地点和连接这些地点的路线。
- **跨平台开发。** 我用 React 和 TypeScript 开发网页，用 Flutter 构建 iOS 和 Android 应用。开发 Windows、macOS 和 Linux 桌面应用时，我会选用 Rust 搭配 Tauri，或使用 Electron。
- **游戏模拟。** Harvest 的客户端和服务器共用一套确定性模拟逻辑。服务器重放玩家的操作，核验该局游戏的结果。
- **部署与运维。** 我搭建 CI/CD 流水线，用 Docker 部署服务。上线后，我会监控服务状态，并通过日志排查故障。
- **开发者工具。** 我开发命令行工具（CLI）、SDK 和模型上下文协议（MCP）服务器。将业务规则与界面分离后，同一操作在终端和桌面应用中就能得到一致的结果。

## LV24 生态与 AI 智能体

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/LevapVeeskela/LevapVeeskela/main/assets/ecosystem-dark-zh.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/LevapVeeskela/LevapVeeskela/main/assets/ecosystem-light-zh.svg">
    <img src="https://raw.githubusercontent.com/LevapVeeskela/LevapVeeskela/main/assets/ecosystem-light-zh.svg" alt="LV24 Brain 记录决策，LV24 Diagram 绘制架构图，LV24 Desktop Commander 管理项目访问权限，lv24-opencode-consilium 汇总多个模型的评审意见，LV24 Vigil 检查代码安全，LV24 Forge 研究本地模型架构。" width="640">
  </picture>
</p>

修改 API 之前，我可以直接在 VS Code 中请助手从 **LV24 Brain** 查出团队当初做出某个决策的原因。并行使用 Claude Code、Codex 和 OpenCode 时，我会让每个智能体负责不同的文件。合并之前，我会运行测试并审查代码。

在 LV24 平台上，AI 助手、Telegram 机器人和翻译服务通过同一个网关调用语言模型。我们还为企业现有的应用集成 AI，并针对具体任务微调模型，例如按照企业自定的规则对客户请求进行分类。

## 开源项目

**开发工具**

- [LV24 Brain](https://github.com/LevapVeeskela/lv24-brain) — 让团队和智能体共享项目记忆，提供用 Go 编写的命令行工具和 MCP 服务器。[PyPI](https://pypi.org/project/lv24-brain/)
- [lv24-opencode-consilium](https://github.com/LevapVeeskela/lv24-opencode-consilium) — 多个模型独立评审同一份提案，主审模型再将各方意见整理成一份计划。
- [LV24 ChatGPT Extension](https://github.com/LevapVeeskela/lv24-chatgpt-extension) — 非官方扩展预览版，让你在 VS Code 聊天窗口里使用 ChatGPT 和 Codex。
- [lv24-diagram](https://github.com/LevapVeeskela/lv24-diagram) — 使用 Mermaid 和 draw.io 绘制架构图，也能根据 PostgreSQL 数据库结构生成实体关系图。
- [lv24-kernel](https://github.com/LevapVeeskela/lv24-kernel) · [lv24-instagram-official](https://github.com/LevapVeeskela/lv24-instagram-official) — 提供类型定义的开发包，用于对接 Instagram 官方 API。
- [Vigil](https://github.com/LevapVeeskela/lv24-vigil) — 在本地检查代码安全，可选择让 AI 协助分析结果。[PyPI](https://pypi.org/project/lv24-vigil/) · [GitHub Action](https://github.com/marketplace/actions/vigil-security-scan)

**桌面应用与实用工具**

- [Brain Desktop](https://github.com/LevapVeeskela/lv24-brain-desktop) — 用 Rust 和 Tauri 开发的桌面应用，可搜索项目笔记、设置提醒并监控后台智能体。
- [LV24 SEO](https://github.com/LevapVeeskela/lv24-seo-optimizer) — 汇总网站在 Google、Bing 和 Yandex 的搜索表现，并提供[桌面应用](https://github.com/LevapVeeskela/lv24-seo-optimizer-desktop)来进行技术审计。[文档](https://seo.lv24.by/) · [PyPI](https://pypi.org/project/lv24-seo/)
- [What is this?](https://github.com/LevapVeeskela/lv24-what-is-this) — 在 Windows 文件资源管理器里选中文件，就能向本地或云端模型提问。
- [LV24 Vending](https://github.com/LevapVeeskela/lv24-vending-machine) — 用 Go 编写的命令行工具，在本地将交易信号与之后的市场走势进行对比，不执行交易。
- [cv](https://github.com/LevapVeeskela/cv) — 完全在浏览器中运行的简历制作工具。
- [WiFi Explorer](https://github.com/LevapVeeskela/lv24-Wifi-Explorer) — 比较周边网络的信号强度和信道占用情况。

[所有仓库](https://github.com/LevapVeeskela?tab=repositories) · [Homebrew](https://github.com/LevapVeeskela/homebrew-tap) · [Scoop](https://github.com/LevapVeeskela/scoop-bucket)

<details>
<summary>下载发行版</summary>

[LV24 Brain](https://github.com/LevapVeeskela/lv24-brain/releases) · [lv24-opencode-consilium](https://github.com/LevapVeeskela/lv24-opencode-consilium/releases) · [lv24-diagram](https://github.com/LevapVeeskela/lv24-diagram/releases) · [Vigil](https://github.com/LevapVeeskela/lv24-vigil/releases) · [LV24 SEO](https://github.com/LevapVeeskela/lv24-seo-optimizer/releases)

</details>

## 技术栈

| 领域 | 技术 |
| --- | --- |
| **编程语言** | `TypeScript` `Go` `Python` `C#` `Rust` `Dart` |
| **网页与移动端** | `React` `Angular` `Vue` `Flutter` `MapLibre` |
| **桌面应用与扩展** | `Rust` `Tauri` `Electron` `VS Code API` |
| **后端** | `Go` `NestJS` `ASP.NET Core` `Fastify` `FastAPI` |
| **数据存储** | `PostgreSQL` `PostGIS` `Redis` `SQLite` `ClickHouse` |
| **基础设施** | `Docker` `nginx` `Sentry` `GitLab CI/CD` |
| **AI 与智能体** | `MCP` `OpenAI-compatible APIs` `GGUF` `Claude Code` `Codex` `OpenCode` |

## 职业路径

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/LevapVeeskela/LevapVeeskela/main/assets/timeline-dark-zh.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/LevapVeeskela/LevapVeeskela/main/assets/timeline-light-zh.svg">
    <img src="https://raw.githubusercontent.com/LevapVeeskela/LevapVeeskela/main/assets/timeline-light-zh.svg" alt="从 2017 年的全栈工程师到 2022 年起担任高级软件工程师" width="520">
  </picture>
</p>

<details>
<summary>查看文字版职业经历</summary>

- **2017–2021 年 · 全栈工程师。** 用 C# 和 .NET 开发后端服务，用 Angular、Vue 和 React 构建前端界面。
- **2021 年 · 开发负责人。** 带领一个小团队将单体应用拆分为微服务。
- **2021–2022 年 · 前端团队负责人。** 团队并行开发了三款产品，全部顺利上线。
- **2022 年至今 · 高级软件工程师。** 在明斯克的产品团队负责系统设计、代码评审和技术面试。

</details>

## 联系

欢迎通过 [LinkedIn](https://www.linkedin.com/in/veeskela/) 或邮件 [paulalexeev10@gmail.com](mailto:paulalexeev10@gmail.com) 与我洽谈工作机会或项目合作。

- **LV24 与 Harvest** · [Telegram](https://t.me/LV24by)
- **个人主页** · [Instagram](https://www.instagram.com/levap_veeskela/)
- **开源项目** · 请到对应仓库的 Issues 页面提交问题或建议，例如 [LV24 Brain](https://github.com/LevapVeeskela/lv24-brain/issues)。
