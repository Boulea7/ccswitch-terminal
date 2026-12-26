<div align="center">

<img src="assets/ccswitch-terminal-banner.webp" alt="ccswitch-terminal banner" width="100%">

# ccswitch-terminal

**把 Claude Code、Codex CLI、Gemini CLI、OpenCode、OpenClaw 放到同一個切換面板裡**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![CI](https://github.com/Boulea7/ccswitch-terminal/actions/workflows/ci.yml/badge.svg)](https://github.com/Boulea7/ccswitch-terminal/actions/workflows/ci.yml)
[![Python 3.9+](https://img.shields.io/badge/python-3.9%2B-blue.svg)](https://www.python.org/)
[![Zero Dependency](https://img.shields.io/badge/zero--dependency-stdlib_only-success.svg)](#快速開始)

[简体中文](README.md) · 繁體中文 · [English](README_EN.md) · [日本語](README_JA.md) · [Русский](README_RU.md) · [Español](README_ES.md) · [Português](README_PT.md)

[CI 工作流程](https://github.com/Boulea7/ccswitch-terminal/actions/workflows/ci.yml) | [CodeQL](https://github.com/Boulea7/ccswitch-terminal/actions/workflows/codeql.yml) | [Issue 範本](https://github.com/Boulea7/ccswitch-terminal/issues/new/choose) | [變更紀錄](CHANGELOG.md) | [發佈流程](RELEASING.md) | [貢獻指南](CONTRIBUTING.md) | [安全說明](SECURITY.md) | [支援](SUPPORT.md)

</div>

---

## 專案簡介

`ccswitch` 是一個只用 Python 標準函式庫實現的本機 CLI。它適合同時使用多個 AI 終端機工具、又不想反覆手動編輯設定檔的人。

它做三件事：

- 用一個入口切換 Claude Code、Codex CLI、Gemini CLI、OpenCode、OpenClaw。
- 把 provider、alias、profile、歷史紀錄、復原資訊放在同一套本機狀態裡。
- 遇到 secret 缺失、設定衝突、runtime lease 殘留或快照異常時停止操作，以免只寫入部分設定。

這份 README 用 `openrouter -> op` 當主要範例。Vertex AI、AWS 代管閘道、自行架設的 OpenAI / Anthropic 相容服務也可以按同樣方式設定。

## 功能亮點

| 功能 | 說明 |
|------|------|
| 多工具切換 | Claude Code、Codex CLI、Gemini CLI、OpenCode、OpenClaw 共用一套 provider 管理 |
| 短別名 | `openrouter -> op` 後可以直接用 `ccsw op`、`cxsw op` |
| Profile 佇列 | 給不同工具設定不同候選 provider，例如 Codex 先用 `op`，失敗時再試 `vx` |
| 官方 Codex 登入狀態 | 支援把官方 ChatGPT 登入狀態儲存為 `pro`、`pro1` 等本機快照後順序切換 |
| 臨時執行 | `ccsw run ...` 只影響目前指令，不悄悄改掉已儲存的 active provider |
| 診斷與復原 | `doctor`、`history`、`rollback`、`repair` 用於檢查和復原本機狀態 |

## 快速開始

> [!IMPORTANT]
> `ccswitch` 管理的是已經安裝好的 CLI。Claude Code、Codex CLI、Gemini CLI、OpenCode、OpenClaw 本身需要你先安裝好。

### 用 Claude Code 或 Codex 安裝

這是最推薦的安裝入口。把下面這段提示詞複製到 Claude Code 或 Codex，它會安裝 `ccswitch`、新增第一個 provider、建立 alias，並做基礎驗證。

```text
請幫我安裝 ccswitch：
https://github.com/Boulea7/ccswitch-terminal

步驟：
1. 複製到 ~/ccsw
2. 執行 bash ~/ccsw/bootstrap.sh
3. 重新載入 shell：source ~/.zshrc (Bash: source ~/.bashrc)
4. 用 python3 ~/ccsw/ccsw.py -h 驗證安裝

然後幫我新增一個 provider，要求使用環境變數引用金鑰：
- provider 名稱：openrouter
- 安裝後建立別名：`op -> openrouter`
- Claude URL：<替換成服務供應商文件裡的 Anthropic 相容網址>
- Claude token 環境變數：OR_CLAUDE_TOKEN
- Codex URL：<替換成服務供應商文件裡的 OpenAI 相容網址>
- Codex token 環境變數：OR_CODEX_TOKEN
- Gemini key 環境變數：OR_GEMINI_KEY

我會自行在 ~/ccsw/.env.local 填寫金鑰。請勿讀取或輸出檔案內容。
在 ccswitch 設定裡只儲存 $ENV_VAR 引用。

完成後繼續執行：
1. `ccsw alias op openrouter`
2. `ccsw op`
3. `cxsw op`
4. `ccsw show`
5. 最後用繁體中文簡短說明改了什麼
```

常見 provider 命名可以保持簡單：

| Provider | Alias |
|----------|-------|
| `openrouter` | `op` |
| `vertex` | `vx` |
| `aws` | `aws` |

### 手動安裝

```bash
git clone https://github.com/Boulea7/ccswitch-terminal ~/ccsw
bash ~/ccsw/bootstrap.sh
source ~/.zshrc   # 或 source ~/.bashrc
python3 ~/ccsw/ccsw.py -h
```

想先看安裝指令碼準備改什麼：

```bash
bash ~/ccsw/bootstrap.sh --dry-run
```

<details>
<summary><b>Shell 說明</b></summary>

- `bootstrap.sh` 完成後，`ccsw <provider>` 預設等價於 `ccsw claude <provider>`。
- `cxsw`、`gcsw`、`opsw`、`clawsw` 都是帶內建 `eval` 的快捷封裝。
- `gcsw op` 會更新 Gemini 設定和 `active.env`。只有匯出的環境變數限於目前的 shell 及其子行程。
- 如果使用 `fish`、PowerShell 或 nushell，優先呼叫 `python3 ccsw.py ...`，再把匯出的環境變數按對應 shell 語法處理。

</details>

## 設定第一個 Provider

1. 把真實金鑰寫進 `~/ccsw/.env.local`。

```dotenv
OR_CLAUDE_TOKEN=<your-claude-token>
OR_CODEX_TOKEN=<your-codex-token>
OR_GEMINI_KEY=<your-gemini-key>
```

2. 新增 provider。`ccswitch` 中只儲存 `$ENV_VAR` 引用。

```bash
ccsw add openrouter \
  --claude-url '<替換成你的 Anthropic 相容網址>' \
  --claude-token '$OR_CLAUDE_TOKEN' \
  --codex-url '<替換成你的 OpenAI 相容網址>' \
  --codex-token '$OR_CODEX_TOKEN' \
  --gemini-key '$OR_GEMINI_KEY'
```

3. 建立別名並切換 Codex。

```bash
ccsw alias op openrouter
cxsw op
ccsw show
```

確認 `ccsw show` 的 `codex` 那一行顯示 `openrouter`。`ccsw all op` 只會切換這個服務已設定的工具。使用 `opsw` 或 `clawsw` 前，還要分別設定 OpenCode 或 OpenClaw。

> [!NOTE]
> `.env.local` 仍然是明文檔案。它應該只留在本機，並保持未追蹤、已被 git 忽略。預設不允許將明文金鑰直接寫入設定檔，除非明確傳 `--allow-literal-secrets`。

## 常用指令

```bash
# 切換
ccsw op                         # Claude Code
cxsw op                         # Codex CLI
gcsw op                         # Gemini CLI
opsw op                         # OpenCode
clawsw op                       # OpenClaw
ccsw all op                     # 切換所有已設定的工具

# Provider 和 alias
ccsw list
ccsw show
ccsw add <provider>
ccsw remove <provider>
ccsw alias <alias> <provider>

# Profile 佇列
ccsw profile add work --codex op --claude op
ccsw profile show work
ccsw profile use work

# 診斷和復原
ccsw doctor all
ccsw doctor codex op --deep
ccsw history --limit 20
ccsw rollback codex
ccsw repair codex
ccsw import current codex rescued-codex

# 僅針對此指令使用 profile 候選 provider
ccsw run codex work -- codex exec "hello"
```

## Codex 官方登入與多帳號

如果你想給 Codex CLI 保留一個「切回官方 ChatGPT 登入狀態」的入口，可以新增一個 Codex-only provider：

```bash
ccsw add pro --codex-auth-mode chatgpt
cxsw pro
```

可在 provider 級別明確控制 Codex WebSocket：`--codex-websockets true|false`。未指定時，第三方 provider 預設 `false`；ChatGPT auth 在 future sync 開啟時預設 `true`。

如果要在同一台機器上保留多個官方帳號，可以把目前帳號儲存為 `pro`，再登入並儲存第二個帳號為 `pro1`：

```bash
ccsw capture codex pro
ccsw login codex pro1
cxsw accounts
cxsw status
cxsw pro
cxsw pro1
```

`capture` 會儲存目前官方登入狀態；`login` 會先臨時移走本機 `auth.json`，再執行官方 `codex login` 並儲存新帳號。它不會先執行 `codex logout`，這樣可以避免把剛儲存的舊帳號 refresh token 立即作廢。`accounts` 和 `status` 用來查看本機快照、目前帳號和 Codex route 是否相符。

```bash
# 預設關閉，只影響後續新開的官方 Codex 工作階段
cxsw sync on
cxsw pro
cxsw sync status
cxsw sync off

# 只儲存共享工作階段的下一步建議，不自動切 provider 或 fork
cxsw share prepare work pro --from last
cxsw share status work
cxsw share clear work
```

<details>
<summary><b>Codex 官方登入狀態的邊界</b></summary>

- `--codex-auth-mode chatgpt` 會把 Codex 切回內建 `openai` provider，並清掉 `OPENAI_BASE_URL` / `OPENAI_API_KEY` 這類會和官方登入狀態衝突的覆蓋項。
- 多帳號快照只適合這台機器上的順序切換，不適合手動複製 `~/.codex/auth.json` 做跨機器共享。
- `sync on` 只影響之後再次執行的 `cxsw pro`，不會遷移舊工作階段。
- `share prepare` 只儲存建議指令，例如 `cxsw pro` 和 `codex fork ...`，不會自動進入工作階段。
- `ccswitch` 只管理 Codex CLI 的 `auth.json` / `config.toml` 和 provider lane。Codex Apps、remote MCP server、OAuth、代理和 WebSocket 連接由 Codex 自己處理；如果看到 `codex_apps`、`openaiDeveloperDocs`、`deepwiki` 之類 MCP 啟動失敗，先用 `cxsw status` 確認本機帳號狀態，再檢查 Codex 版本、網路代理和 MCP 授權。

</details>

## 進階功能

<details>
<summary><b>Profile、doctor、run</b></summary>

Profile 適合給不同工具設定不同候選 provider：

```bash
ccsw profile add work \
  --claude op \
  --codex op,vx \
  --gemini aws

ccsw profile use work
```

`ccsw doctor all --json` 以 NDJSON 格式輸出，每行是單一工具的 JSON 物件。加上 `--cached` 只會讀取上次的檢測結果。

```bash
ccsw doctor all
ccsw doctor codex op --deep
ccsw doctor codex op --json
```

`run` 只影響這一條指令。它可以按 profile 佇列嘗試候選 provider，但不會改掉儲存的 active provider：

```bash
ccsw run codex work -- codex exec "hello"
```

</details>

<details>
<summary><b>import、rollback、repair</b></summary>

- `import current`：把目前 live config 儲存進 provider store。
- `rollback`：當 live 狀態仍和歷史紀錄一致時，回到上一個 provider。
- `repair`：處理被中斷的 `run` 留下的 stale runtime lease。

```bash
ccsw import current claude rescued-claude
ccsw import current codex rescued-codex
ccsw rollback codex
ccsw repair all
```

</details>

<details>
<summary><b>指定其他設定目錄</b></summary>

如果某個 CLI 的設定資料夾不在預設 home 位置，可以用 `settings` 指過去：

```bash
ccsw settings get
ccsw settings set codex_config_dir ~/.codex-alt
ccsw settings set openclaw_config_dir ~/.openclaw-alt
```

WSL 下優先使用 `/mnt/c/...` 這類 POSIX 路徑。

</details>

<details>
<summary><b>Codex 0.116+ 設定說明</b></summary>

對 Codex，`ccswitch` 寫的是自訂 `model_provider`，不再只依靠舊版的頂層 `openai_base_url`。

```toml
model_provider = "ccswitch_active"

[model_providers.ccswitch_active]
name = "ccswitch: openrouter"
base_url = "https://api.example.com/openai/v1"
env_key = "OPENAI_API_KEY"
supports_websockets = false
wire_api = "responses"
```

切換 provider 會使用各自儲存的 `supports_websockets` 值。明確設定該值時，即使 future sync 關閉，也會使用 shared lane 以確保設定真正生效。

這對「支援 HTTP Responses、但不支援 Responses WebSocket」的 OpenAI 相容中轉尤其重要。

</details>

<details>
<summary><b>ccswitch 會寫哪些檔案</b></summary>

| 工具 | 主要寫入位置 |
|------|--------------|
| Claude Code | `~/.claude/settings.json` |
| Codex CLI | `~/.codex/auth.json` 和 `~/.codex/config.toml` |
| Gemini CLI | `~/.gemini/settings.json` 和 `~/.ccswitch/active.env` |
| OpenCode | `~/.ccswitch/generated/opencode/` 下的 overlay |
| OpenClaw | `~/.ccswitch/generated/openclaw/` 下的 overlay |

主狀態存放在 `~/.ccswitch/ccswitch.db`，`~/.ccswitch/providers.json` 繼續保留作相容快照。

</details>

## FAQ

<details>
<summary><b>為什麼 <code>ccsw op</code> 能用，但 <code>python3 ccsw.py op</code> 不行？</b></summary>

`ccsw op` 是 `bootstrap.sh` 裝進去的 shell wrapper，它在省略工具名時預設補成 `claude`。Python CLI 本體仍然需要明確子指令，比如 `claude`、`codex`、`all`。

</details>

<details>
<summary><b>是不是建議每個 provider 都配 alias？</b></summary>

建議。頻繁切換時，`ccsw op`、`cxsw op`、`ccsw all vx` 這類短指令更好輸入，也更適合寫進 profile。

</details>

<details>
<summary><b><code>[claude] Skipped: token unresolved</code> 是什麼意思？</b></summary>

說明這個 provider 指向了某個環境變數，例如 `$OR_CLAUDE_TOKEN`，但目前環境裡沒有它。把它寫進 `.env.local`，或者在目前 shell 裡手動 `export`。

</details>

<details>
<summary><b>除了 OpenRouter，還能不能配 Vertex AI、AWS，或者自己的中轉？</b></summary>

可以。`openrouter` 只是這份 README 的主要範例。把 URL 和憑證替換成服務供應商文件裡的實際值，再給它起一個順手的別名，比如 `vx` 或 `aws`。

</details>

## 更多文件

- 發佈說明：[CHANGELOG.md](CHANGELOG.md)
- 發佈流程：[RELEASING.md](RELEASING.md)
- 貢獻指南：[CONTRIBUTING.md](CONTRIBUTING.md)
- 安全說明：[SECURITY.md](SECURITY.md)
- 支援入口：[SUPPORT.md](SUPPORT.md)
- 社區規則：[CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)

## 開發與驗證

```bash
bash bootstrap.sh --dry-run
python3 ccsw.py -h
python3 -m unittest discover -s tests -q
```

如果只是文件改動，至少重新檢查公開文件、範例指令和交叉連結。

## 相依套件

需要 Python 3.9+。本專案只用到標準函式庫，也不需要額外 `pip install`。

## License

[MIT](LICENSE)

<div align="right">

[回到頁首](#ccswitch-terminal)

</div>
