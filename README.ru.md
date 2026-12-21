<div align="right"><sub><a href="README.md">English</a> &nbsp;·&nbsp; <b>Русский</b> &nbsp;·&nbsp; <a href="README.zh.md">中文</a></sub></div>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/LevapVeeskela/LevapVeeskela/main/assets/hero-dark-ru.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/LevapVeeskela/LevapVeeskela/main/assets/hero-light-ru.svg">
    <img src="https://raw.githubusercontent.com/LevapVeeskela/LevapVeeskela/main/assets/hero-light-ru.svg" alt="Павел · Старший инженер-программист / ИИ-автоматизатор · Минск · LV24" width="100%">
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/LevapVeeskela/LevapVeeskela/main/assets/tagline-dark-ru.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/LevapVeeskela/LevapVeeskela/main/assets/tagline-light-ru.svg">
    <img src="https://raw.githubusercontent.com/LevapVeeskela/LevapVeeskela/main/assets/tagline-light-ru.svg" alt="Архитектура ПО · Приложения · ИИ и MCP" width="640">
  </picture>
</p>

<div align="center">

[Продукты](#user-content-продукты) &nbsp;·&nbsp; [Инженерия](#user-content-инженерные-решения) &nbsp;·&nbsp; [Экосистема LV24](#user-content-экосистема-lv24-и-ии-агенты) &nbsp;·&nbsp; [Открытый код](#user-content-открытый-код) &nbsp;·&nbsp; [Карьера](#user-content-карьера) &nbsp;·&nbsp; [Контакты](#user-content-контакты)

</div>

Я **Павел**, старший инженер-программист / ИИ-автоматизатор из Минска. С **2017 года** работаю в продуктовых командах. Специализируюсь на **архитектуре ПО** и **разработке систем с ИИ**.

В [LV24](https://lv24.by/about) я веду продукты от первых схем и моделей данных до публикации приложений в App Store и RuStore. Пишу серверный код и интерфейсы, разворачиваю сервисы и отвечаю за их работу после запуска.

## Над чем я сейчас работаю

- В нашей закрытой ИИ-лаборатории **LV24 Forge** изучаю, как улучшить архитектуру моделей, которые компании запускают на своём оборудовании.
- Создаю инструменты, помогающие автономным **ИИ-агентам** запоминать решения команды и работать в пределах выданных прав.
- Развиваю городскую платформу **LV24 City** и её интерактивную карту Беларуси.
- Делаю **кроссплатформенные приложения** и инструменты для разработчиков, от настольных утилит до расширений VS Code.

## Продукты

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/LevapVeeskela/LevapVeeskela/main/assets/agents-dark-ru.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/LevapVeeskela/LevapVeeskela/main/assets/agents-light-ru.svg">
    <img src="https://raw.githubusercontent.com/LevapVeeskela/LevapVeeskela/main/assets/agents-light-ru.svg" alt="Мои проекты — городские и мобильные приложения, «Жатва», LV24 Desktop Commander, VS Code и MCP, LV24 Brain и закрытая лаборатория LV24 Forge." width="640">
  </picture>
</p>

- **[LV24 City](https://lv24.by/)** объединяет концерты, киносеансы, заведения и местные новости на карте Беларуси. Мобильный клиент **LV24 Mobile** я разработал на Flutter для [iOS](https://apps.apple.com/by/app/lv24/id6834985323) и [Android](https://www.rustore.ru/catalog/app/by.lv24.lv24). [Скачать APK](https://lv24.by/downloads/lv24-android.apk)
- **[LV24 CV](https://lv24.by/cv)** помогает составить резюме в браузере, скачать его или поделиться ссылкой.
- **[«Жатва» (Harvest)](https://harvest.lv24.by/)** — рогалик на выживание для 1–4 игроков. Игра доступна в браузере, на [iOS](https://apps.apple.com/us/app/harvest-%D0%B6%D0%B0%D1%82%D0%B2%D0%B0/id6834985210) и [Android](https://harvest.lv24.by/download/harvest-android.apk). Версия для компьютеров пока не вышла.
- **[LV24 Desktop Commander](https://mcp.lv24.by/)** через MCP подключает ChatGPT, Claude и других ИИ-ассистентов к выбранным папкам на компьютере. Вы задаёте права доступа и можете проверить правки до сохранения.
- **[LV24 Brain](https://brain.lv24.by/)** хранит решения команды, результаты неудачных экспериментов и заметки для передачи задач в формате Markdown в Git-репозитории команды. Разработчики и ИИ-агенты могут продолжить с того места, где остановились.

## Инженерные решения

- **Архитектура и API.** Определяю границы микросервисов и показываю на диаграммах, как они обмениваются данными. В LV24 работал над переносом серверной части с NestJS на Go.
- **Карты и маршруты.** Храню геоданные в PostGIS, а на карте MapLibre показываю места поблизости и маршруты между ними.
- **Разработка под разные платформы.** Для веба использую React и TypeScript, для iOS и Android — Flutter. Настольные приложения под Windows, macOS и Linux создаю на Rust с Tauri или на Electron.
- **Игровая симуляция.** В «Жатве» клиент и сервер используют одну детерминированную симуляцию. Сервер повторяет действия игроков и сравнивает результат с записью забега.
- **Эксплуатация.** Настраиваю CI/CD и развёртывание в Docker. После релиза слежу за состоянием сервисов и разбираю сбои по журналам событий.
- **Инструменты разработчика.** Создаю CLI, SDK и серверы Model Context Protocol (MCP). Выношу общие правила из интерфейсов, чтобы одно и то же действие давало одинаковый результат в терминале и в приложении.

## Экосистема LV24 и ИИ-агенты

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/LevapVeeskela/LevapVeeskela/main/assets/ecosystem-dark-ru.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/LevapVeeskela/LevapVeeskela/main/assets/ecosystem-light-ru.svg">
    <img src="https://raw.githubusercontent.com/LevapVeeskela/LevapVeeskela/main/assets/ecosystem-light-ru.svg" alt="В LV24 Brain хранятся решения, LV24 Diagram строит схемы, LV24 Desktop Commander управляет доступом к проекту, lv24-opencode-consilium собирает оценки нескольких моделей, LV24 Vigil проверяет код, а LV24 Forge исследует архитектуру локальных моделей." width="640">
  </picture>
</p>

Перед изменением API я могу прямо из VS Code попросить ассистента найти в **LV24 Brain** обоснование прежнего решения команды. Для параллельной работы с Claude Code, Codex и OpenCode выделяю каждому агенту свои файлы. Перед объединением изменений запускаю тесты и проверяю код.

В LV24 помощник, Telegram-бот и сервис перевода обращаются к языковым моделям через общий шлюз. Для бизнеса мы интегрируем ИИ в существующие приложения и дообучаем модели под конкретные задачи, например для сортировки обращений по правилам компании.

## Открытый код

**Инструменты разработчика**

- [LV24 Brain](https://github.com/LevapVeeskela/lv24-brain) — память проекта для разработчиков и ИИ-агентов. Доступна через CLI на Go и MCP-сервер. [PyPI](https://pypi.org/project/lv24-brain/)
- [lv24-opencode-consilium](https://github.com/LevapVeeskela/lv24-opencode-consilium) — несколько моделей независимо оценивают предложение, а ведущая модель объединяет рекомендации в один план.
- [LV24 ChatGPT Extension](https://github.com/LevapVeeskela/lv24-chatgpt-extension) — предварительная версия неофициального расширения для работы с ChatGPT и Codex в чате VS Code.
- [lv24-diagram](https://github.com/LevapVeeskela/lv24-diagram) — архитектурные схемы в Mermaid и draw.io, в том числе диаграммы связей между таблицами PostgreSQL.
- [lv24-kernel](https://github.com/LevapVeeskela/lv24-kernel) · [lv24-instagram-official](https://github.com/LevapVeeskela/lv24-instagram-official) — типизированные пакеты для интеграции с официальным API Instagram.
- [Vigil](https://github.com/LevapVeeskela/lv24-vigil) — локальные проверки безопасности. Для разбора результатов можно подключить ИИ. [PyPI](https://pypi.org/project/lv24-vigil/) · [GitHub Action](https://github.com/marketplace/actions/vigil-security-scan)

**Настольные приложения и утилиты**

- [Brain Desktop](https://github.com/LevapVeeskela/lv24-brain-desktop) — приложение на Rust и Tauri для поиска по заметкам, настройки напоминаний и наблюдения за работой фонового агента.
- [LV24 SEO](https://github.com/LevapVeeskela/lv24-seo-optimizer) — отчёты о видимости сайта в Google, Bing и Яндексе. Есть [настольное приложение](https://github.com/LevapVeeskela/lv24-seo-optimizer-desktop) для технического аудита. [Документация](https://seo.lv24.by/) · [PyPI](https://pypi.org/project/lv24-seo/)
- [What is this?](https://github.com/LevapVeeskela/lv24-what-is-this) — позволяет задать локальной или облачной модели вопрос о файлах, выбранных в Проводнике Windows.
- [LV24 Vending](https://github.com/LevapVeeskela/lv24-vending-machine) — консольная утилита на Go локально сопоставляет торговые сигналы с фактическим движением рынка. Сделок не совершает.
- [cv](https://github.com/LevapVeeskela/cv) — конструктор резюме, который работает целиком в браузере.
- [WiFi Explorer](https://github.com/LevapVeeskela/lv24-Wifi-Explorer) — сравнение мощности сигнала сетей и загрузки каналов.

[Все репозитории](https://github.com/LevapVeeskela?tab=repositories) · [Homebrew](https://github.com/LevapVeeskela/homebrew-tap) · [Scoop](https://github.com/LevapVeeskela/scoop-bucket)

<details>
<summary>Скачать релизы</summary>

[LV24 Brain](https://github.com/LevapVeeskela/lv24-brain/releases) · [lv24-opencode-consilium](https://github.com/LevapVeeskela/lv24-opencode-consilium/releases) · [lv24-diagram](https://github.com/LevapVeeskela/lv24-diagram/releases) · [Vigil](https://github.com/LevapVeeskela/lv24-vigil/releases) · [LV24 SEO](https://github.com/LevapVeeskela/lv24-seo-optimizer/releases)

</details>

## Стек

| Область | Технологии |
| --- | --- |
| **Языки** | `TypeScript` `Go` `Python` `C#` `Rust` `Dart` |
| **Веб и мобильные приложения** | `React` `Angular` `Vue` `Flutter` `MapLibre` |
| **Десктоп и расширения** | `Rust` `Tauri` `Electron` `VS Code API` |
| **Бэкенд** | `Go` `NestJS` `ASP.NET Core` `Fastify` `FastAPI` |
| **Хранилища** | `PostgreSQL` `PostGIS` `Redis` `SQLite` `ClickHouse` |
| **Инфраструктура** | `Docker` `nginx` `Sentry` `GitLab CI/CD` |
| **ИИ и агенты** | `MCP` `OpenAI-compatible APIs` `GGUF` `Claude Code` `Codex` `OpenCode` |

## Карьера

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/LevapVeeskela/LevapVeeskela/main/assets/timeline-dark-ru.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/LevapVeeskela/LevapVeeskela/main/assets/timeline-light-ru.svg">
    <img src="https://raw.githubusercontent.com/LevapVeeskela/LevapVeeskela/main/assets/timeline-light-ru.svg" alt="Мой путь от фулстек-разработчика в 2017 году до старшего инженера с 2022 года" width="520">
  </picture>
</p>

<details>
<summary>Карьера в текстовом формате</summary>

- **2017–2021 · Фулстек-разработчик.** Писал сервисы на C# и .NET, интерфейсы на Angular, Vue и React.
- **2021 · Ведущий разработчик.** Руководил небольшой командой, которая разделила монолит на микросервисы.
- **2021–2022 · Руководитель команды фронтенда.** Мы параллельно разрабатывали три продукта и выпустили все три.
- **С 2022 года · Старший инженер-программист.** Проектирую системы, проверяю код и провожу технические собеседования в продуктовой команде в Минске.

</details>

## Контакты

По вопросам работы и совместных проектов пишите в [LinkedIn](https://www.linkedin.com/in/veeskela/) или на [paulalexeev10@gmail.com](mailto:paulalexeev10@gmail.com).

- **LV24 и «Жатва»** · [Telegram](https://t.me/LV24by)
- **Личное** · [Instagram](https://www.instagram.com/levap_veeskela/)
- **Открытый код** · Вопросы и предложения можно оставить в Issues нужного репозитория, например [LV24 Brain](https://github.com/LevapVeeskela/lv24-brain/issues).
