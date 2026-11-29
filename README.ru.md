<div align="right"><sub><a href="README.md">English</a> &nbsp;·&nbsp; <b>Русский</b> &nbsp;·&nbsp; <a href="README.zh.md">中文</a></sub></div>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/LevapVeeskela/LevapVeeskela/main/assets/hero-dark-ru.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/LevapVeeskela/LevapVeeskela/main/assets/hero-light-ru.svg">
    <img src="https://raw.githubusercontent.com/LevapVeeskela/LevapVeeskela/main/assets/hero-light-ru.svg" alt="Павел — старший инженер-программист из Минска. Local-first инструменты для людей и AI-агентов." width="100%">
  </picture>
</p>

<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/LevapVeeskela/LevapVeeskela/main/assets/tagline-dark-ru.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/LevapVeeskela/LevapVeeskela/main/assets/tagline-light-ru.svg">
  <img src="https://raw.githubusercontent.com/LevapVeeskela/LevapVeeskela/main/assets/tagline-light-ru.svg" alt="Local-first инструменты для AI-агентов · Оркестрация, память и ревью через MCP · Мультиагентная разработка каждый день · Делаю LV24 и Harvest" width="640">
</picture>
</p>

<div align="center">

[AI и агенты](#user-content-ai-и-агенты) &nbsp;·&nbsp; [Архитектура](#user-content-архитектура-и-масштаб) &nbsp;·&nbsp; [Open source](#user-content-open-source) &nbsp;·&nbsp; [LV24 и Harvest](#user-content-продукты) &nbsp;·&nbsp; [Карьера](#user-content-карьера) &nbsp;·&nbsp; [Контакты](#user-content-контакты)

</div>

Меня зовут **Павел**, я старший инженер-программист из Минска, 9 лет в продуктовых компаниях. На работе это React и TypeScript на фронтенде, Go и .NET на бэкенде; в своих продуктах — то, чего требует задача. Я по-прежнему сам проектирую модель данных, выпускаю релизы, ревьюю pull request’ы и дежурю по инцидентам.

Больше всего своего времени я отдаю **AI-инженерии**: разрабатываю и поддерживаю системы оркестрации для агентов-разработчиков, память и MCP-инструменты, с которыми они работают, и LLM-функции в продакшене. Инструменты local-first: работают на вашей машине и хранят состояние в обычных файлах, git или локальной базе. Ещё я делаю **LV24** — городскую платформу Беларуси, построенную вокруг карты, — и **Harvest** («Жатва»), кроссплатформенный roguelite на выживание против орд врагов.

## AI и агенты

Я работаю с агентами каждый день и строю системы вокруг них: кто что делает, что агенты помнят, какие инструменты получают и как проверяется результат.

<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/LevapVeeskela/LevapVeeskela/main/assets/agents-dark-ru.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/LevapVeeskela/LevapVeeskela/main/assets/agents-light-ru.svg">
  <img src="https://raw.githubusercontent.com/LevapVeeskela/LevapVeeskela/main/assets/agents-light-ru.svg" alt="Как устроены инструменты: AI-агенты вызывают MCP-серверы и CLI, а данные остаются на вашей машине" width="600">
</picture>
</p>

| Область | Что я разрабатываю и поддерживаю | Где |
| --- | --- | --- |
| **Оркестрация** | Агент-оркестратор делит задачу на независимые пакеты и запускает параллельных субагентов в Claude Code, Codex и OpenCode с раздельным владением файлами; затем агент-ревьюер проверяет каждый результат до интеграции. | ежедневная практика |
| **Ревью разными моделями** | Четыре эксперта на разных моделях отвечают параллельно, модель-председатель сводит всё в один план. Бесплатные модели с поддержкой инструментов находятся, ранжируются и проверяются автоматически. | [lv24-opencode-consilium](https://github.com/LevapVeeskela/lv24-opencode-consilium) |
| **Память и handoff** | Состояние проекта, решения, неудачные попытки и handoff’ы: каждый агент читает их в начале сессии и записывает в конце, на любой машине. Хуки сессий для Claude Code, Codex и OpenCode. | [lv24-brain](https://github.com/LevapVeeskela/lv24-brain) |
| **Супервизия** | Десктопный супервизор запускает фонового агента, следит за ним, перезапускает после сбоя и показывает расписания и запуски. | [lv24-brain-desktop](https://github.com/LevapVeeskela/lv24-brain-desktop) |
| **Инструменты через MCP** | Одно доменное ядро за CLI и MCP-сервером: аудит безопасности, данные SEO, архитектурные диаграммы, диагностика Wi-Fi. | [lv24-vigil](https://github.com/LevapVeeskela/lv24-vigil), [lv24-seo-optimizer](https://github.com/LevapVeeskela/lv24-seo-optimizer), [lv24-diagram](https://github.com/LevapVeeskela/lv24-diagram) |
| **Ограничители** | Сначала детерминированные проверки, потом модель: Vigil отправляет только минимальный контекст и только в выбранную вами модель. | [lv24-vigil](https://github.com/LevapVeeskela/lv24-vigil) |
| **Расширения VS Code** | Для закрытого редактора с локальными LLM: провайдер моделей для чата с Agent Mode и инструментами, браузер GGUF-моделей с Hugging Face, языковая поддержка для проекта рантайма. | закрытый проект |
| **LLM в продакшене** | LV24 отправляет все вызовы LLM (ассистент, Telegram-бот, перевод контента) через один OpenAI-совместимый прокси с секретами. | [lv24.by](https://lv24.by) |

## Архитектура и масштаб

| Область | Что я делал |
| --- | --- |
| **От монолита к микросервисам** | Руководил небольшой командой, переписывавшей монолит в микросервисы (2021). |
| **Платформа сервисов** | LV24 — это 20+ сервисов на NestJS и Go за nginx-шлюзом, PostgreSQL, realtime-сервис и ClickHouse для логов. |
| **Общее ядро** | Одна доменная модель за несколькими интерфейсами: CLI, MCP-сервер, десктопное приложение и Flutter-клиент. |
| **Детерминированная симуляция** | В Harvest одна детерминированная симуляция работает в вебе, на мобильных, в Steam-версии и на сервере, с верификатором реплеев. |
| **Управление нагрузкой** <img src="https://img.shields.io/badge/in%20development-F59E0B?style=flat-square" alt="in development" height="18" align="absmiddle"> | OpenAI-совместимый AI-шлюз со справедливой очередью допуска и учётом использования в PostgreSQL; оркестратор, который запускает рабочие пространства агентов для каждого пользователя в контейнерах. |
| **Команды и процесс** | Архитектура новых проектов, код-ревью, планирование задач и технические интервью с 2017 года. |

## Open source

| Проект | Что делает | Стек | Релиз |
| --- | --- | --- | --- |
| **[lv24-brain](https://github.com/LevapVeeskela/lv24-brain)**<br><sub>[документация](https://brain.lv24.by) · [PyPI](https://pypi.org/project/lv24-brain/)</sub> | Память проектов для AI-агентов и людей: следующая сессия начинается там, где закончилась прошлая. Markdown в вашем git-репозитории. | `Go` `MCP` `CLI` | [![lv24-brain release](https://img.shields.io/github/v/release/LevapVeeskela/lv24-brain?style=flat-square&label=&color=0369A1)](https://github.com/LevapVeeskela/lv24-brain/releases) |
| **[lv24-vigil](https://github.com/LevapVeeskela/lv24-vigil)**<br><sub>[PyPI](https://pypi.org/project/lv24-vigil/) · [Action](https://github.com/marketplace/actions/vigil-security-scan)</sub> | Local-first аудит безопасности: сначала детерминированные правила, затем по желанию разбор находок на вашей модели. | `Go` `MCP` | [![lv24-vigil release](https://img.shields.io/github/v/release/LevapVeeskela/lv24-vigil?style=flat-square&label=&color=0369A1)](https://github.com/LevapVeeskela/lv24-vigil/releases) |
| **[lv24-opencode-consilium](https://github.com/LevapVeeskela/lv24-opencode-consilium)** | Совет AI-экспертов для OpenCode: несколько моделей проверяют параллельно, модель-председатель сводит всё в один план. | `TypeScript` `MCP` | [![lv24-opencode-consilium release](https://img.shields.io/github/v/release/LevapVeeskela/lv24-opencode-consilium?style=flat-square&label=&color=0369A1)](https://github.com/LevapVeeskela/lv24-opencode-consilium/releases) |
| **[lv24-seo-optimizer](https://github.com/LevapVeeskela/lv24-seo-optimizer)**<br><sub>[документация](https://seo.lv24.by) · [PyPI](https://pypi.org/project/lv24-seo/)</sub> | SEO-панель на бесплатных источниках: Search Console, Яндекс, Bing, CrUX и PSI плюс отчёты на почту по расписанию. | `Python` `MCP` | [![lv24-seo-optimizer release](https://img.shields.io/github/v/release/LevapVeeskela/lv24-seo-optimizer?style=flat-square&label=&color=0369A1)](https://github.com/LevapVeeskela/lv24-seo-optimizer/releases) |
| **[lv24-Wifi-Explorer](https://github.com/LevapVeeskela/lv24-Wifi-Explorer)** | Сканер Wi-Fi для людей и AI-агентов: десктопное приложение, Flutter-клиент, CLI и MCP-сервер. | `TypeScript` `Flutter` | [![lv24-Wifi-Explorer release](https://img.shields.io/github/v/release/LevapVeeskela/lv24-Wifi-Explorer?style=flat-square&label=&color=0369A1)](https://github.com/LevapVeeskela/lv24-Wifi-Explorer/releases) |
| **[lv24-diagram](https://github.com/LevapVeeskela/lv24-diagram)** | Архитектура как код через MCP: Mermaid, ER-диаграммы по живой схеме PostgreSQL, сканирование репозитория и мост в draw.io. | `TypeScript` `MCP` | [![lv24-diagram release](https://img.shields.io/github/v/release/LevapVeeskela/lv24-diagram?style=flat-square&label=&color=0369A1)](https://github.com/LevapVeeskela/lv24-diagram/releases) |

**Ещё в открытом доступе**

| Репозиторий | Что это |
| --- | --- |
| [lv24-brain-desktop](https://github.com/LevapVeeskela/lv24-brain-desktop) | Десктопная оболочка LV24 Brain: трей, супервизор агента, подписанные обновления |
| [cv](https://github.com/LevapVeeskela/cv) | Конструктор резюме, который работает целиком в браузере |
| [lv24-vending-machine](https://github.com/LevapVeeskela/lv24-vending-machine) | Детерминированное торговое ядро с подключаемыми агентами |
| [homebrew-tap](https://github.com/LevapVeeskela/homebrew-tap) · [scoop-bucket](https://github.com/LevapVeeskela/scoop-bucket) | Пакеты приложений LV24 для Homebrew и Scoop |

**За закрытыми дверями:** ещё 13 проектов в активной разработке — identity-провайдер, Rust-рантайм, редактор кода с локальными LLM и не только. Часть, возможно, открою позже.

## Продукты

| Продукт | Что это | Платформы | Статус |
| --- | --- | --- | --- |
| **[LV24](https://lv24.by)** | Городская платформа для Беларуси: новости, афиша, кино, места, курсы валют и сервисы на одной карте. | Веб, Flutter, API | <img src="https://img.shields.io/badge/live-22C55E?style=flat-square" alt="live" height="18" align="absmiddle"> |
| **[Harvest («Жатва»)](https://harvest.lv24.by)** | Кроссплатформенный roguelite на выживание против орд: одна детерминированная симуляция везде. | Веб, мобильные, Steam (десктоп) | <img src="https://img.shields.io/badge/live-22C55E?style=flat-square" alt="live" height="18" align="absmiddle"> |

## Карьера

<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/LevapVeeskela/LevapVeeskela/main/assets/timeline-dark-ru.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/LevapVeeskela/LevapVeeskela/main/assets/timeline-light-ru.svg">
  <img src="https://raw.githubusercontent.com/LevapVeeskela/LevapVeeskela/main/assets/timeline-light-ru.svg" alt="Карьера: full-stack-разработчик 2017–2021, ведущий разработчик 2021, тимлид фронтенда 2021–2022, senior-инженер с 2022" width="520">
</picture>
</p>

<details>
<summary>Текстовая версия</summary>

| Годы | Роль |
| --- | --- |
| 2017⁠–⁠2021 | **Full-stack-разработчик.** Бэкенд на C#/.NET, фронтенд на Angular, Vue и React. |
| 2021 | **Ведущий разработчик** небольшой команды, переписывавшей монолит в микросервисы. |
| 2021⁠–⁠2022 | **Тимлид фронтенда.** Три продукта в разработке одновременно, все дошли до продакшена. |
| 2022 – сейчас | **Senior-инженер** в продуктовой команде в Минске: архитектура, код-ревью, технические интервью. |

</details>

С 2017 года — только продуктовые компании.

## Стек

| Область | Технологии |
| --- | --- |
| **Языки** | `TypeScript` `Go` `Python` `C#` `Rust` `Dart` |
| **Фронтенд и приложения** | `React` `Angular` `Vue` `Flutter` `Tauri` `VS Code API` |
| **Бэкенд** | `NestJS` `ASP.NET Core` `Go services` `Fastify` |
| **Данные и инфраструктура** | `PostgreSQL` `SQLite` `ClickHouse` `Docker` `nginx` |
| **AI** | `MCP` `OpenAI-compatible APIs` `Claude Code` `Codex` `OpenCode` `GGUF` |

## В цифрах

<div align="center">
<a href="https://github.com/LevapVeeskela?tab=repositories"><picture><source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=LevapVeeskela&amp;layout=compact&amp;langs_count=8&amp;bg_color=00000000&amp;hide_border=true&amp;disable_animations=true&amp;title_color=38BDF8&amp;text_color=94A3B8&amp;locale=ru"><source media="(prefers-color-scheme: light)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=LevapVeeskela&amp;layout=compact&amp;langs_count=8&amp;bg_color=00000000&amp;hide_border=true&amp;disable_animations=true&amp;title_color=0369A1&amp;text_color=475569&amp;locale=ru"><img src="https://github-readme-stats.vercel.app/api/top-langs/?username=LevapVeeskela&amp;layout=compact&amp;langs_count=8&amp;bg_color=00000000&amp;hide_border=true&amp;disable_animations=true&amp;title_color=0369A1&amp;text_color=475569&amp;locale=ru" alt="Основные языки в публичных репозиториях GitHub" width="320"></picture></a>
<a href="https://github.com/LevapVeeskela"><picture><source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com/?user=LevapVeeskela&amp;background=00000000&amp;hide_border=true&amp;disable_animations=true&amp;stroke=38BDF8&amp;ring=8B5CF6&amp;fire=F59E0B&amp;currStreakNum=F8FAFC&amp;currStreakLabel=38BDF8&amp;sideNums=F8FAFC&amp;sideLabels=94A3B8&amp;dates=94A3B8&amp;locale=ru"><source media="(prefers-color-scheme: light)" srcset="https://streak-stats.demolab.com/?user=LevapVeeskela&amp;background=00000000&amp;hide_border=true&amp;disable_animations=true&amp;stroke=0284C7&amp;ring=7C3AED&amp;fire=D97706&amp;currStreakNum=0B1220&amp;currStreakLabel=0369A1&amp;sideNums=0B1220&amp;sideLabels=475569&amp;dates=475569&amp;locale=ru"><img src="https://streak-stats.demolab.com/?user=LevapVeeskela&amp;background=00000000&amp;hide_border=true&amp;disable_animations=true&amp;stroke=0284C7&amp;ring=7C3AED&amp;fire=D97706&amp;currStreakNum=0B1220&amp;currStreakLabel=0369A1&amp;sideNums=0B1220&amp;sideLabels=475569&amp;dates=475569&amp;locale=ru" alt="Контрибуции на GitHub: всего, текущая и самая длинная серия" width="480"></picture></a>
</div>
<div align="center"><sub>Языки посчитаны только по публичным репозиториям.</sub></div>

## Контакты

| Кому | Куда писать |
| --- | --- |
| **По работе** | [LinkedIn](https://www.linkedin.com/in/veeskela/) · [paulalexeev10@gmail.com](mailto:paulalexeev10@gmail.com) |
| **Инструменты для агентов** | issue в нужном репозитории, например в [lv24-brain](https://github.com/LevapVeeskela/lv24-brain/issues) |
| **LV24 и Harvest** | [lv24.by](https://lv24.by) · [harvest.lv24.by](https://harvest.lv24.by) · [Telegram](https://t.me/LV24by) |
| **Ещё** | [Instagram](https://www.instagram.com/levap_veeskela/) |

Открыт к интересным проектам — напишите в [Telegram](https://t.me/LV24by) или на [почту](mailto:paulalexeev10@gmail.com).
