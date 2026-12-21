<div align="right"><sub><b>English</b> &nbsp;·&nbsp; <a href="README.ru.md">Русский</a> &nbsp;·&nbsp; <a href="README.zh.md">中文</a></sub></div>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/LevapVeeskela/LevapVeeskela/main/assets/hero-dark-en.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/LevapVeeskela/LevapVeeskela/main/assets/hero-light-en.svg">
    <img src="https://raw.githubusercontent.com/LevapVeeskela/LevapVeeskela/main/assets/hero-light-en.svg" alt="Paul · Senior Software Engineer / AI Automation Specialist · Minsk · LV24" width="100%">
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/LevapVeeskela/LevapVeeskela/main/assets/tagline-dark-en.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/LevapVeeskela/LevapVeeskela/main/assets/tagline-light-en.svg">
    <img src="https://raw.githubusercontent.com/LevapVeeskela/LevapVeeskela/main/assets/tagline-light-en.svg" alt="Software architecture · Apps · AI and MCP" width="640">
  </picture>
</p>

<div align="center">

[Products](#user-content-live-products) &nbsp;·&nbsp; [Engineering](#user-content-engineering-in-practice) &nbsp;·&nbsp; [LV24 ecosystem](#user-content-lv24-ecosystem-and-ai-agents) &nbsp;·&nbsp; [Open source](#user-content-open-source) &nbsp;·&nbsp; [Career](#user-content-career) &nbsp;·&nbsp; [Contact](#user-content-contact)

</div>

I'm **Paul**, a senior software engineer / AI automation specialist based in Minsk. I've worked on product teams since **2017**, with a focus on **software architecture** and **AI engineering**.

At [LV24](https://lv24.by/about), I take products from the first architecture diagrams and data models through to release on the App Store and RuStore. I build the services and interfaces, deploy the software and keep it running after launch.

## What I'm working on

- At **LV24 Forge**, our private AI lab, I study how to improve the architecture of models that companies run on their own hardware.
- I build tools that let autonomous **AI agents** remember team decisions and work within the permissions they're given.
- I develop **LV24 City**, a platform for local events and services with an interactive map of Belarus.
- I build **cross-platform apps** and developer tools, from desktop utilities to VS Code extensions.

## Live products

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/LevapVeeskela/LevapVeeskela/main/assets/agents-dark-en.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/LevapVeeskela/LevapVeeskela/main/assets/agents-light-en.svg">
    <img src="https://raw.githubusercontent.com/LevapVeeskela/LevapVeeskela/main/assets/agents-light-en.svg" alt="My work spans city and mobile apps, Harvest, LV24 Desktop Commander, VS Code and MCP, LV24 Brain and the private LV24 Forge lab." width="640">
  </picture>
</p>

- **[LV24 City](https://lv24.by/)** puts concerts, movie times, places and local news on one map of Belarus. I built **LV24 Mobile** in Flutter for [iOS](https://apps.apple.com/by/app/lv24/id6834985323) and [Android](https://www.rustore.ru/catalog/app/by.lv24.lv24). [Android APK](https://lv24.by/downloads/lv24-android.apk)
- **[LV24 CV](https://lv24.by/cv)** lets you build a résumé in your browser, export a copy or share a link.
- **[Harvest](https://harvest.lv24.by/)** is a survival roguelite for one to four players. You can play on the web, [iOS](https://apps.apple.com/us/app/harvest-%D0%B6%D0%B0%D1%82%D0%B2%D0%B0/id6834985210) and [Android](https://harvest.lv24.by/download/harvest-android.apk). The desktop edition is still unreleased.
- **[LV24 Desktop Commander](https://mcp.lv24.by/)** uses MCP to connect ChatGPT, Claude and other AI assistants to folders you choose on your computer. You set permissions and can review proposed changes before saving them.
- **[LV24 Brain](https://brain.lv24.by/)** keeps a team's decisions, failed experiments and handoff notes in Markdown in its own Git repository. People and coding agents can pick up where the last session ended.

## Engineering in practice

- **Architecture and APIs.** I define service boundaries and diagram how microservices exchange data. At LV24, I worked on migrating the backend from NestJS to Go.
- **Maps and routes.** I store geographic data in PostGIS and use MapLibre to show nearby places and routes between them.
- **Cross-platform development.** I use React and TypeScript for the web and Flutter for iOS and Android. For Windows, macOS and Linux, I build desktop apps with Rust and Tauri or with Electron.
- **Game simulation.** Harvest uses the same deterministic simulation on the client and server. The server replays player inputs to verify the recorded outcome of a run.
- **Operations.** I set up CI/CD pipelines and deploy services with Docker. After a release, I monitor service health and trace failures through logs.
- **Developer tools.** I build CLIs, SDKs and Model Context Protocol (MCP) servers. I keep shared rules separate from the UI so the same operation produces consistent results in a terminal and a desktop app.

## LV24 ecosystem and AI agents

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/LevapVeeskela/LevapVeeskela/main/assets/ecosystem-dark-en.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/LevapVeeskela/LevapVeeskela/main/assets/ecosystem-light-en.svg">
    <img src="https://raw.githubusercontent.com/LevapVeeskela/LevapVeeskela/main/assets/ecosystem-light-en.svg" alt="LV24 Brain records decisions, LV24 Diagram draws architecture diagrams, LV24 Desktop Commander manages project access, lv24-opencode-consilium gathers reviews from multiple models, LV24 Vigil checks code for security issues, and LV24 Forge studies local model architectures." width="640">
  </picture>
</p>

Before changing an API, I can ask an assistant in VS Code to look up the reasoning behind an earlier decision in **LV24 Brain**. When I use Claude Code, Codex and OpenCode in parallel, I assign each agent its own set of files. I run tests and review the changes before merging.

At LV24, our assistant, Telegram bot and translation service share a gateway for language model requests. We also integrate AI into existing business applications and fine-tune models for tasks such as classifying support requests according to a team's own rules.

## Open source

**Developer tools**

- [LV24 Brain](https://github.com/LevapVeeskela/lv24-brain) — project memory for people and agents, with a Go CLI and an MCP server. [PyPI](https://pypi.org/project/lv24-brain/)
- [lv24-opencode-consilium](https://github.com/LevapVeeskela/lv24-opencode-consilium) — several models review a proposal independently, then a lead model combines their feedback into one plan.
- [LV24 ChatGPT Extension](https://github.com/LevapVeeskela/lv24-chatgpt-extension) — an unofficial preview that brings ChatGPT and Codex into VS Code Chat.
- [lv24-diagram](https://github.com/LevapVeeskela/lv24-diagram) — architecture diagrams in Mermaid and draw.io, including entity relationships from a PostgreSQL schema.
- [lv24-kernel](https://github.com/LevapVeeskela/lv24-kernel) · [lv24-instagram-official](https://github.com/LevapVeeskela/lv24-instagram-official) — typed packages for integrating the official Instagram API.
- [Vigil](https://github.com/LevapVeeskela/lv24-vigil) — local security checks with optional AI triage. [PyPI](https://pypi.org/project/lv24-vigil/) · [GitHub Action](https://github.com/marketplace/actions/vigil-security-scan)

**Desktop apps and utilities**

- [Brain Desktop](https://github.com/LevapVeeskela/lv24-brain-desktop) — a Rust and Tauri app for searching project notes, scheduling reminders and monitoring the background agent.
- [LV24 SEO](https://github.com/LevapVeeskela/lv24-seo-optimizer) — search performance reports across Google, Bing and Yandex, with a [desktop app](https://github.com/LevapVeeskela/lv24-seo-optimizer-desktop) for technical audits. [Docs](https://seo.lv24.by/) · [PyPI](https://pypi.org/project/lv24-seo/)
- [What is this?](https://github.com/LevapVeeskela/lv24-what-is-this) — ask local or cloud models about files selected in Windows Explorer.
- [LV24 Vending](https://github.com/LevapVeeskela/lv24-vending-machine) — a Go CLI that evaluates trading signals locally against subsequent market movements. It never places orders.
- [cv](https://github.com/LevapVeeskela/cv) — a résumé builder that runs entirely in the browser.
- [WiFi Explorer](https://github.com/LevapVeeskela/lv24-Wifi-Explorer) — compare network signal strength and channel usage.

[All repositories](https://github.com/LevapVeeskela?tab=repositories) · [Homebrew](https://github.com/LevapVeeskela/homebrew-tap) · [Scoop](https://github.com/LevapVeeskela/scoop-bucket)

<details>
<summary>Release downloads</summary>

[LV24 Brain](https://github.com/LevapVeeskela/lv24-brain/releases) · [lv24-opencode-consilium](https://github.com/LevapVeeskela/lv24-opencode-consilium/releases) · [lv24-diagram](https://github.com/LevapVeeskela/lv24-diagram/releases) · [Vigil](https://github.com/LevapVeeskela/lv24-vigil/releases) · [LV24 SEO](https://github.com/LevapVeeskela/lv24-seo-optimizer/releases)

</details>

## Stack

| Area | Technologies |
| --- | --- |
| **Languages** | `TypeScript` `Go` `Python` `C#` `Rust` `Dart` |
| **Web and mobile** | `React` `Angular` `Vue` `Flutter` `MapLibre` |
| **Desktop and extensions** | `Rust` `Tauri` `Electron` `VS Code API` |
| **Backend** | `Go` `NestJS` `ASP.NET Core` `Fastify` `FastAPI` |
| **Storage** | `PostgreSQL` `PostGIS` `Redis` `SQLite` `ClickHouse` |
| **Infrastructure** | `Docker` `nginx` `Sentry` `GitLab CI/CD` |
| **AI and agents** | `MCP` `OpenAI-compatible APIs` `GGUF` `Claude Code` `Codex` `OpenCode` |

## Career

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/LevapVeeskela/LevapVeeskela/main/assets/timeline-dark-en.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/LevapVeeskela/LevapVeeskela/main/assets/timeline-light-en.svg">
    <img src="https://raw.githubusercontent.com/LevapVeeskela/LevapVeeskela/main/assets/timeline-light-en.svg" alt="My career from full-stack developer in 2017 to senior software engineer since 2022" width="520">
  </picture>
</p>

<details>
<summary>Career timeline in text</summary>

- **2017–2021 · Full-stack developer.** Built C# and .NET services and interfaces in Angular, Vue and React.
- **2021 · Lead developer.** Led a small team that split a monolith into microservices.
- **2021–2022 · Frontend team lead.** My team worked on three products in parallel and shipped all three.
- **Since 2022 · Senior software engineer.** I design systems, review code and interview engineers on a product team in Minsk.

</details>

## Contact

For engineering roles or collaborations, reach me on [LinkedIn](https://www.linkedin.com/in/veeskela/) or at [paulalexeev10@gmail.com](mailto:paulalexeev10@gmail.com).

- **LV24 and Harvest** · [Telegram](https://t.me/LV24by)
- **Personal** · [Instagram](https://www.instagram.com/levap_veeskela/)
- **Open source** · Open an issue in the relevant repository, such as [LV24 Brain](https://github.com/LevapVeeskela/lv24-brain/issues).
