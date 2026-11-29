<div align="right"><sub><b>English</b> &nbsp;·&nbsp; <a href="README.ru.md">Русский</a> &nbsp;·&nbsp; <a href="README.zh.md">中文</a></sub></div>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/LevapVeeskela/LevapVeeskela/main/assets/hero-dark-en.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/LevapVeeskela/LevapVeeskela/main/assets/hero-light-en.svg">
    <img src="https://raw.githubusercontent.com/LevapVeeskela/LevapVeeskela/main/assets/hero-light-en.svg" alt="Paul — senior software engineer in Minsk. Local-first software for people and AI agents." width="100%">
  </picture>
</p>

<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/LevapVeeskela/LevapVeeskela/main/assets/tagline-dark-en.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/LevapVeeskela/LevapVeeskela/main/assets/tagline-light-en.svg">
  <img src="https://raw.githubusercontent.com/LevapVeeskela/LevapVeeskela/main/assets/tagline-light-en.svg" alt="Local-first tools for AI agents · Orchestration, memory and review over MCP · Multi-agent workflows, every day · Building LV24 and Harvest" width="640">
</picture>
</p>

<div align="center">

[AI &amp; agents](#user-content-ai-and-agents) &nbsp;·&nbsp; [Architecture](#user-content-architecture-and-scale) &nbsp;·&nbsp; [Open source](#user-content-open-source) &nbsp;·&nbsp; [LV24 &amp; Harvest](#user-content-live-products) &nbsp;·&nbsp; [Career](#user-content-career) &nbsp;·&nbsp; [Contact](#user-content-contact)

</div>

I'm **Paul**, a senior software engineer in Minsk with 9 years in product companies. At work that means React and TypeScript on the front, Go and .NET services behind them; in my own products, whatever the problem needs. I'm still the person who designs the data model, cuts the release, reviews the pull request and takes a turn on call.

Most of my own time goes into **AI engineering**: I build and maintain orchestration systems for coding agents, the memory and MCP tools they work with, and LLM features in production. The tools are local-first: they run on your machine and keep state in plain files, git or a local database. I also build **LV24**, a map-first city platform for Belarus, and **Harvest**, a cross-platform horde-survival roguelite.

## AI and agents

I work with agents every day, and I build the systems around them: who does what, what they remember, which tools they get and how the result is checked.

<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/LevapVeeskela/LevapVeeskela/main/assets/agents-dark-en.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/LevapVeeskela/LevapVeeskela/main/assets/agents-light-en.svg">
  <img src="https://raw.githubusercontent.com/LevapVeeskela/LevapVeeskela/main/assets/agents-light-en.svg" alt="How the tools fit together: AI agents call MCP servers and CLIs, which keep state on your machine" width="600">
</picture>
</p>

| Area | What I build and run | Where |
| --- | --- | --- |
| **Orchestration** | An orchestrator agent splits work into independent packages, runs parallel sub-agents in Claude Code, Codex and OpenCode with separate file ownership, then a review agent checks each result before integration. | daily practice |
| **Multi-model review** | Four experts on different models answer in parallel; a chair model merges one plan. Free tool-capable models are discovered, ranked and probed automatically. | [lv24-opencode-consilium](https://github.com/LevapVeeskela/lv24-opencode-consilium) |
| **Memory and handoffs** | Project state, decisions, failed attempts and handoffs that every agent reads at session start and writes at the end, on every machine. Session hooks for Claude Code, Codex and OpenCode. | [lv24-brain](https://github.com/LevapVeeskela/lv24-brain) |
| **Supervision** | A desktop supervisor starts the background agent, watches it, restarts it after a crash and shows schedules and runs. | [lv24-brain-desktop](https://github.com/LevapVeeskela/lv24-brain-desktop) |
| **Tools over MCP** | One domain core behind a CLI and an MCP server: security audit, SEO data, architecture diagrams, Wi-Fi diagnostics. | [lv24-vigil](https://github.com/LevapVeeskela/lv24-vigil), [lv24-seo-optimizer](https://github.com/LevapVeeskela/lv24-seo-optimizer), [lv24-diagram](https://github.com/LevapVeeskela/lv24-diagram) |
| **Guardrails** | Deterministic checks first, the model second: Vigil sends only the minimum context, and only to a model you choose. | [lv24-vigil](https://github.com/LevapVeeskela/lv24-vigil) |
| **VS Code extensions** | For a private local-LLM editor: a chat model provider with Agent Mode and language-model tools, a GGUF model browser for Hugging Face, language support for a runtime project. | private |
| **LLM in production** | LV24 sends every LLM call (assistant, Telegram bot, content translation) through one OpenAI-compatible secret proxy. | [lv24.by](https://lv24.by) |

## Architecture and scale

| Area | What I did |
| --- | --- |
| **Monolith to microservices** | Led a small team rewriting a monolith into microservices (2021). |
| **Service platform** | LV24 runs as 20+ NestJS and Go services behind an nginx edge, with PostgreSQL, a realtime service and ClickHouse for logs. |
| **Shared core** | One domain model behind several surfaces: CLI, MCP server, desktop app and Flutter client. |
| **Deterministic simulation** | Harvest runs one deterministic simulation on web, mobile, Steam desktop and the server, with a replay verifier. |
| **Capacity control** <img src="https://img.shields.io/badge/in%20development-F59E0B?style=flat-square" alt="in development" height="18" align="absmiddle"> | An OpenAI-compatible AI gateway with fair-queue admission and a PostgreSQL usage ledger; an orchestrator that runs per-user agent workspaces in containers. |
| **Teams and process** | Architecture for new projects, code review, task planning and technical interviews since 2017. |

## Open source

| Project | What it does | Stack | Release |
| --- | --- | --- | --- |
| **[lv24-brain](https://github.com/LevapVeeskela/lv24-brain)**<br><sub>[docs](https://brain.lv24.by) · [PyPI](https://pypi.org/project/lv24-brain/)</sub> | Project memory for AI coding agents and humans: the next session starts where the last one stopped. Markdown in your own git repo. | `Go` `MCP` `CLI` | [![lv24-brain release](https://img.shields.io/github/v/release/LevapVeeskela/lv24-brain?style=flat-square&label=&color=0369A1)](https://github.com/LevapVeeskela/lv24-brain/releases) |
| **[lv24-vigil](https://github.com/LevapVeeskela/lv24-vigil)**<br><sub>[PyPI](https://pypi.org/project/lv24-vigil/) · [Action](https://github.com/marketplace/actions/vigil-security-scan)</sub> | Local-first security auditor: deterministic rules first, then optional AI triage on your own model. | `Go` `MCP` | [![lv24-vigil release](https://img.shields.io/github/v/release/LevapVeeskela/lv24-vigil?style=flat-square&label=&color=0369A1)](https://github.com/LevapVeeskela/lv24-vigil/releases) |
| **[lv24-opencode-consilium](https://github.com/LevapVeeskela/lv24-opencode-consilium)** | A council of AI experts for OpenCode: several models review in parallel, a chair model merges one plan. | `TypeScript` `MCP` | [![lv24-opencode-consilium release](https://img.shields.io/github/v/release/LevapVeeskela/lv24-opencode-consilium?style=flat-square&label=&color=0369A1)](https://github.com/LevapVeeskela/lv24-opencode-consilium/releases) |
| **[lv24-seo-optimizer](https://github.com/LevapVeeskela/lv24-seo-optimizer)**<br><sub>[docs](https://seo.lv24.by) · [PyPI](https://pypi.org/project/lv24-seo/)</sub> | Free-first SEO control plane: Search Console, Yandex, Bing, CrUX and PSI, with scheduled email reports. | `Python` `MCP` | [![lv24-seo-optimizer release](https://img.shields.io/github/v/release/LevapVeeskela/lv24-seo-optimizer?style=flat-square&label=&color=0369A1)](https://github.com/LevapVeeskela/lv24-seo-optimizer/releases) |
| **[lv24-Wifi-Explorer](https://github.com/LevapVeeskela/lv24-Wifi-Explorer)** | Wi-Fi scanner for people and AI agents: desktop and Flutter apps, a CLI and an MCP server. | `TypeScript` `Flutter` | [![lv24-Wifi-Explorer release](https://img.shields.io/github/v/release/LevapVeeskela/lv24-Wifi-Explorer?style=flat-square&label=&color=0369A1)](https://github.com/LevapVeeskela/lv24-Wifi-Explorer/releases) |
| **[lv24-diagram](https://github.com/LevapVeeskela/lv24-diagram)** | Architecture as code over MCP: Mermaid, ER diagrams from a live PostgreSQL schema, repo scans and a draw.io bridge. | `TypeScript` `MCP` | [![lv24-diagram release](https://img.shields.io/github/v/release/LevapVeeskela/lv24-diagram?style=flat-square&label=&color=0369A1)](https://github.com/LevapVeeskela/lv24-diagram/releases) |

**Also public**

| Repository | What it is |
| --- | --- |
| [lv24-brain-desktop](https://github.com/LevapVeeskela/lv24-brain-desktop) | Desktop shell for LV24 Brain: tray, agent supervisor, signed updates |
| [cv](https://github.com/LevapVeeskela/cv) | CV builder that runs entirely in the browser |
| [lv24-vending-machine](https://github.com/LevapVeeskela/lv24-vending-machine) | Deterministic trading core with pluggable agents |
| [homebrew-tap](https://github.com/LevapVeeskela/homebrew-tap) · [scoop-bucket](https://github.com/LevapVeeskela/scoop-bucket) | Homebrew and Scoop packages for LV24 apps |

**Behind closed doors:** 13 more projects are in active development — an identity provider, a Rust runtime, a local-LLM code editor and more. Some may be open-sourced later.

## Live products

| Product | What it is | Platforms | Status |
| --- | --- | --- | --- |
| **[LV24](https://lv24.by)** | Map-first city platform for Belarus: news, events, cinema, places, exchange rates and services on one map. | Web, Flutter, API | <img src="https://img.shields.io/badge/live-22C55E?style=flat-square" alt="live" height="18" align="absmiddle"> |
| **[Harvest](https://harvest.lv24.by)** | Cross-platform horde-survival roguelite: one deterministic simulation everywhere. | Web, mobile, Steam desktop | <img src="https://img.shields.io/badge/live-22C55E?style=flat-square" alt="live" height="18" align="absmiddle"> |

## Career

<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/LevapVeeskela/LevapVeeskela/main/assets/timeline-dark-en.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/LevapVeeskela/LevapVeeskela/main/assets/timeline-light-en.svg">
  <img src="https://raw.githubusercontent.com/LevapVeeskela/LevapVeeskela/main/assets/timeline-light-en.svg" alt="Career timeline: full-stack developer 2017–2021, lead developer 2021, frontend team lead 2021–2022, senior software engineer since 2022" width="520">
</picture>
</p>

<details>
<summary>Text version</summary>

| Years | Role |
| --- | --- |
| 2017⁠–⁠2021 | **Full-stack developer.** C#/.NET back end; Angular, Vue and React front end. |
| 2021 | **Lead developer** of a small team rewriting a monolith into microservices. |
| 2021⁠–⁠2022 | **Frontend team lead.** Three products in development at once; all reached production. |
| 2022 – now | **Senior software engineer** on a product team in Minsk: architecture, code review, technical interviews. |

</details>

Every role since 2017 has been inside a product company.

## Stack

| Area | Technologies |
| --- | --- |
| **Languages** | `TypeScript` `Go` `Python` `C#` `Rust` `Dart` |
| **Front end and apps** | `React` `Angular` `Vue` `Flutter` `Tauri` `VS Code API` |
| **Back end** | `NestJS` `ASP.NET Core` `Go services` `Fastify` |
| **Data and infrastructure** | `PostgreSQL` `SQLite` `ClickHouse` `Docker` `nginx` |
| **AI** | `MCP` `OpenAI-compatible APIs` `Claude Code` `Codex` `OpenCode` `GGUF` |

## By the numbers

<div align="center">
<a href="https://github.com/LevapVeeskela?tab=repositories"><picture><source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=LevapVeeskela&amp;layout=compact&amp;langs_count=8&amp;bg_color=00000000&amp;hide_border=true&amp;disable_animations=true&amp;title_color=38BDF8&amp;text_color=94A3B8"><source media="(prefers-color-scheme: light)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=LevapVeeskela&amp;layout=compact&amp;langs_count=8&amp;bg_color=00000000&amp;hide_border=true&amp;disable_animations=true&amp;title_color=0369A1&amp;text_color=475569"><img src="https://github-readme-stats.vercel.app/api/top-langs/?username=LevapVeeskela&amp;layout=compact&amp;langs_count=8&amp;bg_color=00000000&amp;hide_border=true&amp;disable_animations=true&amp;title_color=0369A1&amp;text_color=475569" alt="Most used languages across public GitHub repositories" width="320"></picture></a>
<a href="https://github.com/LevapVeeskela"><picture><source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com/?user=LevapVeeskela&amp;background=00000000&amp;hide_border=true&amp;disable_animations=true&amp;stroke=38BDF8&amp;ring=8B5CF6&amp;fire=F59E0B&amp;currStreakNum=F8FAFC&amp;currStreakLabel=38BDF8&amp;sideNums=F8FAFC&amp;sideLabels=94A3B8&amp;dates=94A3B8"><source media="(prefers-color-scheme: light)" srcset="https://streak-stats.demolab.com/?user=LevapVeeskela&amp;background=00000000&amp;hide_border=true&amp;disable_animations=true&amp;stroke=0284C7&amp;ring=7C3AED&amp;fire=D97706&amp;currStreakNum=0B1220&amp;currStreakLabel=0369A1&amp;sideNums=0B1220&amp;sideLabels=475569&amp;dates=475569"><img src="https://streak-stats.demolab.com/?user=LevapVeeskela&amp;background=00000000&amp;hide_border=true&amp;disable_animations=true&amp;stroke=0284C7&amp;ring=7C3AED&amp;fire=D97706&amp;currStreakNum=0B1220&amp;currStreakLabel=0369A1&amp;sideNums=0B1220&amp;sideLabels=475569&amp;dates=475569" alt="GitHub contributions: total, current streak and longest streak" width="480"></picture></a>
</div>
<div align="center"><sub>Languages are counted across public repositories only.</sub></div>

## Contact

| For | Where |
| --- | --- |
| **Hiring** | [LinkedIn](https://www.linkedin.com/in/veeskela/) · [paulalexeev10@gmail.com](mailto:paulalexeev10@gmail.com) |
| **Agent tooling** | an issue in the repository you use, for example [lv24-brain](https://github.com/LevapVeeskela/lv24-brain/issues) |
| **LV24 and Harvest** | [lv24.by](https://lv24.by) · [harvest.lv24.by](https://harvest.lv24.by) · [Telegram](https://t.me/LV24by) |
| **Elsewhere** | [Instagram](https://www.instagram.com/levap_veeskela/) |

Open to interesting work — say hi in [Telegram](https://t.me/LV24by) or [email](mailto:paulalexeev10@gmail.com).
