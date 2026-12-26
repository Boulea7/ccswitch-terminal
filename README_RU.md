<div align="center">

<img src="assets/ccswitch-terminal-banner.webp" alt="banner ccswitch-terminal" width="100%">

# ccswitch-terminal

**Одна точка переключения для Claude Code, Codex CLI, Gemini CLI, OpenCode и OpenClaw**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![CI](https://github.com/Boulea7/ccswitch-terminal/actions/workflows/ci.yml/badge.svg)](https://github.com/Boulea7/ccswitch-terminal/actions/workflows/ci.yml)
[![Python 3.9+](https://img.shields.io/badge/python-3.9%2B-blue.svg)](https://www.python.org/)
[![Zero Dependency](https://img.shields.io/badge/zero--dependency-stdlib_only-success.svg)](#быстрый-старт)

[简体中文](README.md) · [繁體中文](README_ZH_TW.md) · [English](README_EN.md) · [日本語](README_JA.md) · Русский · [Español](README_ES.md) · [Português](README_PT.md)

[CI](https://github.com/Boulea7/ccswitch-terminal/actions/workflows/ci.yml) | [CodeQL](https://github.com/Boulea7/ccswitch-terminal/actions/workflows/codeql.yml) | [Issues](https://github.com/Boulea7/ccswitch-terminal/issues/new/choose) | [Changelog](CHANGELOG.md) | [Releasing](RELEASING.md) | [Contributing](CONTRIBUTING.md) | [Security](SECURITY.md) | [Support](SUPPORT.md)

</div>

---

## Обзор

`ccswitch` — утилита для переключения провайдеров в нескольких терминальных приложениях. Она работает локально и использует только стандартную библиотеку Python.

Что делает утилита

- Переключает Claude Code, Codex CLI, Gemini CLI, OpenCode и OpenClaw из одного места.
- Хранит настройки провайдеров, псевдонимы, профили и историю переключений на этом компьютере.
- Прерывает операцию, если ключ недоступен, настройки конфликтуют или после предыдущего запуска осталась блокировка.

В примерах `op` — псевдоним провайдера `openrouter`. Аналогично можно настроить Vertex AI, шлюз на AWS или свой сервис с API, совместимым с OpenAI или Anthropic.

## Основные возможности

| Возможность | Что даёт |
|-------------|----------|
| Переключение инструментов | Единый список провайдеров для Claude Code, Codex CLI, Gemini CLI, OpenCode и OpenClaw |
| Псевдонимы | Задайте `op` для `openrouter`, затем используйте `ccsw op` и `cxsw op` |
| Очереди в профилях | Укажите порядок провайдеров для каждого инструмента. Например, Codex сначала попробует `op`, затем `vx` |
| Вход через ChatGPT | Сохраните данные входа в Codex локально под именами `pro` и `pro1` |
| Разовый запуск | `ccsw run ...` запускает одну команду без смены сохранённого провайдера |
| Инструменты восстановления | `doctor`, `history`, `rollback` и `repair` помогают проверить и восстановить локальное состояние |

## Быстрый старт

> [!IMPORTANT]
> `ccswitch` управляет уже установленными CLI. Он не устанавливает Claude Code, Codex CLI, Gemini CLI, OpenCode или OpenClaw за вас.

### Установка через Claude Code или Codex

Скопируйте запрос в Claude Code или Codex. Подставьте адреса своего провайдера и подготовьте ключи на компьютере.

```text
Пожалуйста, установите ccswitch из репозитория:
https://github.com/Boulea7/ccswitch-terminal

Шаги:
1. Клонируйте в ~/ccsw
2. Выполните bash ~/ccsw/bootstrap.sh
3. Обновите настройки оболочки через source ~/.zshrc (Bash: source ~/.bashrc)
4. Проверьте командой python3 ~/ccsw/ccsw.py -h

Добавьте провайдера, используя ссылки на переменные окружения.
- имя провайдера: openrouter
- псевдоним: op
- Claude URL: <адрес API, совместимого с Anthropic>
- переменная для токена Claude: OR_CLAUDE_TOKEN
- Codex URL: <адрес API, совместимого с OpenAI>
- переменная для токена Codex: OR_CODEX_TOKEN
- переменная для ключа Gemini: OR_GEMINI_KEY

Я сам внесу ключи в ~/ccsw/.env.local. Не читайте и не выводите содержимое файла.
В ccswitch храните только ссылки вида $ENV_VAR.

После этого:
1. выполните `ccsw alias op openrouter`
2. выполните `ccsw op`
3. выполните `cxsw op`
4. выполните `ccsw show`
5. кратко объясните по-русски, что изменилось
```

Примеры имён и псевдонимов

| Provider | Alias |
|----------|-------|
| `openrouter` | `op` |
| `vertex` | `vx` |
| `aws` | `aws` |

### Ручная установка

```bash
git clone https://github.com/Boulea7/ccswitch-terminal ~/ccsw
bash ~/ccsw/bootstrap.sh
source ~/.zshrc   # или source ~/.bashrc
python3 ~/ccsw/ccsw.py -h
```

Предпросмотр изменений в оболочке:

```bash
bash ~/ccsw/bootstrap.sh --dry-run
```

<details>
<summary><b>Функции оболочки</b></summary>

- После `bootstrap.sh` команда `ccsw <provider>` эквивалентна `ccsw claude <provider>`.
- Функции `cxsw`, `gcsw`, `opsw` и `clawsw` применяют настройки через `eval`.
- `gcsw op` обновляет настройки Gemini и файл `active.env`. Только экспортированные переменные действуют в пределах текущей оболочки и её дочерних процессов.
- В `fish`, PowerShell и Nushell вызывайте `python3 ccsw.py ...` и адаптируйте команды экспорта POSIX к синтаксису вашей оболочки.

</details>

## Настройка первого провайдера

1. Сохраните ключи в `~/ccsw/.env.local`.

```dotenv
OR_CLAUDE_TOKEN=<your-claude-token>
OR_CODEX_TOKEN=<your-codex-token>
OR_GEMINI_KEY=<your-gemini-key>
```

2. Добавьте провайдера. Одинарные кавычки сохраняют ссылку `$ENV_VAR` без подстановки значения.

```bash
ccsw add openrouter \
  --claude-url '<replace-with-your-anthropic-url>' \
  --claude-token '$OR_CLAUDE_TOKEN' \
  --codex-url '<replace-with-your-openai-url>' \
  --codex-token '$OR_CODEX_TOKEN' \
  --gemini-key '$OR_GEMINI_KEY'
```

3. Создайте псевдоним и переключите Codex.

```bash
ccsw alias op openrouter
cxsw op
ccsw show
```

В выводе `ccsw show` найдите `openrouter` в строке `codex`. Команда `ccsw all op` переключает только настроенные для этого провайдера инструменты. Для `opsw` и `clawsw` отдельно настройте OpenCode и OpenClaw.

> [!NOTE]
> Ключи в `.env.local` хранятся открытым текстом. Держите файл на этом компьютере и не добавляйте его в Git. По умолчанию утилита отклоняет ключи, переданные напрямую без `--allow-literal-secrets`.

## Основные команды

```bash
# Переключение
ccsw op                         # Claude Code
cxsw op                         # Codex CLI
gcsw op                         # Gemini CLI
opsw op                         # OpenCode
clawsw op                       # OpenClaw
ccsw all op                     # все настроенные инструменты

# Провайдеры и псевдонимы
ccsw list
ccsw show
ccsw add <provider>
ccsw remove <provider>
ccsw alias <alias> <provider>

# Очереди в профиле
ccsw profile add work --codex op --claude op
ccsw profile show work
ccsw profile use work

# Диагностика и восстановление
ccsw doctor all
ccsw doctor codex op --deep
ccsw history --limit 20
ccsw rollback codex
ccsw repair codex
ccsw import current codex rescued-codex

# Использовать кандидатов из профиля только для этой команды
ccsw run codex work -- codex exec "hello"
```

## Вход в Codex через ChatGPT и смена аккаунтов

Чтобы вернуться к входу через ChatGPT, добавьте отдельного провайдера для Codex.

```bash
ccsw add pro --codex-auth-mode chatgpt
cxsw pro
```

Параметр `--codex-websockets true|false` задаёт режим WebSocket для провайдера. По умолчанию для сторонних провайдеров действует `false`, а при входе через ChatGPT с включённой синхронизацией будущих сеансов — `true`.

Чтобы держать несколько официальных аккаунтов на одной машине, сохраните текущий аккаунт как `pro`, затем войдите и сохраните второй аккаунт как `pro1`:

```bash
ccsw capture codex pro
ccsw login codex pro1
cxsw accounts
cxsw status
cxsw pro
cxsw pro1
```

`capture` сохраняет текущие данные входа. Команда `login` временно убирает локальный файл `auth.json`, запускает `codex login` и сохраняет данные нового аккаунта. Она пропускает `codex logout`, чтобы сохранить действие токена обновления предыдущего аккаунта. Команды `accounts` и `status` позволяют сверить сохранённые аккаунты, текущий аккаунт и маршрут Codex.

```bash
# По умолчанию выключено. Действует только для новых сеансов Codex через ChatGPT
cxsw sync on
cxsw pro
cxsw sync status
cxsw sync off

# Сохраняет рекомендации для общего сеанса без переключения и создания копии
cxsw share prepare work pro --from last
cxsw share status work
cxsw share clear work
```

<details>
<summary><b>Ограничения входа в Codex через ChatGPT</b></summary>

- `--codex-auth-mode chatgpt` выбирает встроенный провайдер `openai` и сбрасывает конфликтующие переменные `OPENAI_BASE_URL` и `OPENAI_API_KEY`.
- Переключайте аккаунты по очереди на одном компьютере. Не копируйте `~/.codex/auth.json` между устройствами.
- `sync on` действует со следующего вызова `cxsw pro` и не переносит старые сеансы.
- `share prepare` сохраняет предлагаемые команды, например `cxsw pro` и `codex fork ...`. Сеанс нужно открыть вручную.
- `ccswitch` управляет файлами `auth.json` и `config.toml` и выбором провайдера Codex CLI. За Codex Apps, удалённые серверы MCP, OAuth, прокси и WebSocket отвечает Codex. При ошибке запуска `codex_apps`, `openaiDeveloperDocs` или `deepwiki` проверьте аккаунт через `cxsw status`, затем версию Codex, прокси и разрешения MCP.

</details>

## Дополнительные возможности

<details>
<summary><b>Профили, doctor и run</b></summary>

Задайте в профиле порядок провайдеров для каждого инструмента. Сначала настройте все упомянутые провайдеры и псевдонимы.

```bash
ccsw profile add work \
  --claude op \
  --codex op,vx \
  --gemini aws

ccsw profile use work
```

Команда `ccsw doctor all --json` выводит по одному объекту JSON на строку для каждого инструмента (NDJSON). Параметр `--cached` показывает только последние сохранённые результаты.

```bash
ccsw doctor all
ccsw doctor codex op --deep
ccsw doctor codex op --json
```

`run` перебирает кандидатов из профиля для одной команды, сохраняя прежний выбор провайдера.

```bash
ccsw run codex work -- codex exec "hello"
```

</details>

<details>
<summary><b>Import, rollback и repair</b></summary>

- `import current` сохраняет текущую конфигурацию в списке провайдеров.
- `rollback` возвращает предыдущего провайдера, если настройки по-прежнему совпадают с записью в истории.
- `repair` снимает устаревшую блокировку после прерванного запуска `run`.

```bash
ccsw import current claude rescued-claude
ccsw import current codex rescued-codex
ccsw rollback codex
ccsw repair all
```

</details>

<details>
<summary><b>Переопределение директорий конфигурации</b></summary>

Если инструмент хранит настройки в нестандартном каталоге, укажите его через `settings`.

```bash
ccsw settings get
ccsw settings set codex_config_dir ~/.codex-alt
ccsw settings set openclaw_config_dir ~/.openclaw-alt
```

Для WSL предпочтительны пути в формате POSIX вроде `/mnt/c/...`.

</details>

<details>
<summary><b>Настройки Codex 0.116+</b></summary>

Для Codex утилита задаёт `model_provider` и записывает отдельный блок настроек провайдера. Раньше для этого использовался параметр верхнего уровня `openai_base_url`.

```toml
model_provider = "ccswitch_active"

[model_providers.ccswitch_active]
name = "ccswitch: openrouter"
base_url = "https://api.example.com/openai/v1"
env_key = "OPENAI_API_KEY"
supports_websockets = false
wire_api = "responses"
```

При переключении применяется сохранённое значение `supports_websockets`. Если вы задали его явно, используется общая конфигурация даже при отключённой синхронизации будущих сеансов.

Это важно для шлюзов с API OpenAI, которые поддерживают Responses по HTTP, но не по WebSocket.

</details>

<details>
<summary><b>Что записывает ccswitch</b></summary>

| Инструмент | Основное место записи |
|------------|-----------------------|
| Claude Code | `~/.claude/settings.json` |
| Codex CLI | `~/.codex/auth.json` и `~/.codex/config.toml` |
| Gemini CLI | `~/.gemini/settings.json` и `~/.ccswitch/active.env` |
| OpenCode | дополнительный файл настроек в `~/.ccswitch/generated/opencode/` |
| OpenClaw | дополнительный файл настроек в `~/.ccswitch/generated/openclaw/` |

Текущее состояние хранится в `~/.ccswitch/ccswitch.db`. Файл `~/.ccswitch/providers.json` сохраняется для совместимости.

</details>

## FAQ

<details>
<summary><b>Почему работает <code>ccsw op</code>, но не работает <code>python3 ccsw.py op</code>?</b></summary>

Функция оболочки `ccsw`, которую устанавливает `bootstrap.sh`, по умолчанию подставляет `claude`. При прямом вызове Python укажите подкоманду, например `claude`, `codex` или `all`.

</details>

<details>
<summary><b>Стоит ли создавать псевдонимы для провайдеров?</b></summary>

Обычно да. Если вы часто переключаетесь, команды вроде `ccsw op`, `cxsw op` и `ccsw all vx` проще вводить и проще использовать в профилях.

</details>

<details>
<summary><b>Что означает <code>[claude] Skipped: token unresolved</code>?</b></summary>

Провайдер ссылается на недоступную переменную окружения, например `$OR_CLAUDE_TOKEN`. Задайте её в `.env.local` или экспортируйте в текущей оболочке.

</details>

<details>
<summary><b>Можно ли использовать Vertex AI, AWS или свой шлюз вместо OpenRouter?</b></summary>

Да. Замените адреса и ссылки на ключи в примере `openrouter` на свои и задайте удобный псевдоним, например `vx` или `aws`.

</details>

## Дополнительная документация

- История изменений: [CHANGELOG.md](CHANGELOG.md)
- Release workflow: [RELEASING.md](RELEASING.md)
- Руководство по вкладу: [CONTRIBUTING.md](CONTRIBUTING.md)
- Security policy: [SECURITY.md](SECURITY.md)
- Support guide: [SUPPORT.md](SUPPORT.md)
- Правила сообщества: [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)

## Разработка и проверка

```bash
bash bootstrap.sh --dry-run
python3 ccsw.py -h
python3 -m unittest discover -s tests -q
```

Если менялась только документация, проверьте примеры команд и ссылки между документами.

## Требования

Достаточно Python 3.9 или новее. Устанавливать дополнительные пакеты через `pip` не нужно.

## License

[MIT](LICENSE)
