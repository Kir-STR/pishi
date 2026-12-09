# pishi

Плагин-редактор текстов: правка по задаче текста; информационный стиль по книгам Ильяхова и Сарычевой —
подход по умолчанию для утилитарных текстов. Правила живут в одном скилле; из него ставится в Claude Code,
claude.ai, ChatGPT и Codex.

## Структура

```
.claude-plugin/plugin.json       манифест плагина
.claude-plugin/marketplace.json  marketplace из одного плагина
skills/pishi/        единственная копия правил: SKILL.md, references/, scripts/scan.py
agents/editor.md                 субагент-редактор, только Claude Code
commands/redakt.md               /pishi:redakt <путь>, только Claude Code
commands/feedback.md             /pishi:feedback <что не так>, только Claude Code
build.ps1                        zip скилла → dist/pishi.zip (dist/ в .gitignore)
stand/                           скрипты прогона сценариев; ответы — в stand/runs/ (в .gitignore)
README.md                        описание репо и установка для людей
LICENSE                          MIT
docs/superpowers/                спеки и планы
docs/scenarios.md                сценарии для сравнения версий скилла
```

## Где работает

| Платформа | Что ставится |
|---|---|
| Claude Code | плагин целиком |
| Claudian (Obsidian) | плагин из Claude Code (`~/.claude/plugins`) |
| claude.ai | скилл (zip из `build.ps1`) |
| ChatGPT веб/мобильный | скилл (тот же zip) |
| Codex CLI | скилл из плагина |
| ChatGPT десктоп | скилл из плагина |

Установка — в README.md. Codex читает `.claude-plugin/`, отдельный манифест не нужен.
Агент и команда есть только в Claude Code. Для других платформ обёрток не пишем: они читают SKILL.md напрямую.

## Правила

- Зависимость в одну сторону: агент и команда ссылаются на скилл. SKILL.md и references/ не упоминают
  агента, команду и конкретные платформы — тот же текст читают Claude, ChatGPT и Codex.
- Правила редактуры — только в `skills/pishi/`. Агент и команда их не пересказывают, а отсылают к SKILL.md.
- Frontmatter SKILL.md — только `name` и `description` (формат Agent Skills, общий для платформ; description ≤ 1024 символов).
- Коммиты — прямо в `main`, по слову пользователя. Отдельная ветка — когда задаче нужна изоляция.
- `scan.py` — только стандартная библиотека Python 3; stdin и stdout — UTF-8 независимо от кодировки консоли
  (Windows PowerShell 5.1 передаёт pipe не в UTF-8 — там передавать путь к файлу).
  Скилл и агент обязаны работать без `scan.py`: в версии для каталога его нет (ниже).
- Не держать копию скилла в `~/.claude/skills/` или `~/.codex/skills/` — платформа увидит два одинаковых скилла.
  Скилл, загруженный в claude.ai, Claude Code подтягивает как `anthropic-skills:pishi`; отключается
  `"skillOverrides": {"anthropic-skills:pishi": "off"}` в `~/.claude/settings.json` — ключ с полным именем:
  короткий `"pishi"` совпадает с именем скилла плагина и копию из claude.ai не отключает (проверено).
- После правки скилла платформы обновляются по-разному:
  - Claude Code с локальным marketplace читает репо напрямую — новая сессия или `/reload-plugins`;
  - Codex копирует плагин при установке — повторить `codex plugin add pishi@pishi`
    (для GitHub-marketplace перед этим `codex plugin marketplace upgrade pishi`);
  - claude.ai и ChatGPT — выпустить релиз (ниже) и перезалить zip;
  - ChatGPT десктоп — способ обновления не проверен.
- Готовый zip раздаётся через GitHub Releases, не через git: README ссылается на
  `releases/latest/download/pishi.zip`. Релиз — по слову пользователя, после push в `main`:
  `pwsh ./build.ps1`, затем `gh release create vГГГГ.ММ.ДД dist/pishi.zip --target <sha>`.
- Каталог плагинов Anthropic (claude.ai, Cowork, Claude Code) берёт версии из подвижного тега `stable`,
  а не из `main`. От неверифицированных организаций каталог принимает только Markdown, текст, JSON, YAML
  и картинки и отказывает версии с файлом, который агент может принять за свои инструкции (2026-12-09 —
  AUTO_REFUSED из-за `CLAUDE.md`). Поэтому `stable` ставится на ветку `anthropic-catalog` — это `main`
  без скриптов (`scan.py`, `build.ps1`, `stand/`), без `CLAUDE.md` и `docs/`.
  Выпуск в каталог — тоже по слову пользователя: `git switch anthropic-catalog`, `git merge main` (новые
  файлы из этого списка приходят без конфликта, правка уже удалённого — с конфликтом modify/delete; то и другое
  убирать `git rm`), проверка ветки из раздела «Проверка» — до тега; `git tag -f stable anthropic-catalog`, `git push origin anthropic-catalog`,
  `git push -f origin stable`, `git switch main`.
  Подаёт пользователь из личного аккаунта claude.ai (Pro). Иконку листинга (PNG в `.claude-plugin/`) портал
  берёт один раз, при первом сохранении; позже её не сменить.
- При смене позиционирования или заметной функции проверить, не устарели ли описание репо на GitHub (About)
  и страница `pishi/index.md` в репо сайта Kir-STR/Kir-STR.github.io; устаревшее править по слову пользователя.
- Пути к картинкам плагина не писать в `коде` и блоках кода ни в одном файле репо: каталог видит в этом
  возможный запуск картинки как кода и задерживает каждую версию на ручную проверку (UNREAD_ASSET_REFERENCED).

## Проверка

Тестовый текст — `docs/sample.txt` (локально, не в git).

- Правка правил скилла: до неё прогнать `docs/scenarios.md` на текущей версии и сохранить ответы вне git
  (`stand/runs/`; команды — в начале `docs/scenarios.md`), после — на новой; сравнить по критериям сценариев. Claude Code читает плагин из репо на лету, поэтому
  базовую линию снимать до первой правки.
- Новое правило в скилл — только под сценарий из `docs/scenarios.md`, который текущая версия проваливает.
  Сценарий, критерий провала и число прогонов записать до запуска.
- Перед релизом правки правил, после полного прогона, пользователь сам оценивает 3–4 пары ответов
  «старая — новая»: сценарии выбраны до прогона из затронутых, версии без подписей, порядок случайный.
- `python skills/pishi/scripts/scan.py <файл> --json` и то же через pipe: одинаковый JSON, код 0.
- `claude plugin validate .`: passed; предупреждения только про `version` и `CLAUDE.md`.
- `pwsh ./build.ps1`: в zip одна папка `pishi/` с SKILL.md внутри, имена через `/`.
- Ветка `anthropic-catalog`: `git ls-tree -r --name-only anthropic-catalog` без `.py`, `.ps1`, `CLAUDE.md`
  и `docs/`; `claude plugin validate .` на ней — passed, предупреждение только про `version`.
- Claude Code: `/plugin marketplace add ./pishi` из родительского каталога → установка → `/pishi:redakt <тестовый файл>`.
- Codex: `codex plugin marketplace add <путь к репо>` → `codex plugin add pishi@pishi` →
  в `codex debug prompt-input` есть `pishi:pishi`.
