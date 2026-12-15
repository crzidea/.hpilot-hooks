# Harness Pilot (hpilot) Hooks

A collection of shell hook scripts for **Harness Pilot** (`hpilot`) that handle automated stage lifecycle notifications and commit reports via Telegram.

## 📋 Overview

This repository provides lifecycle hook scripts designed to integrate Harness Pilot (`hpilot`) workflow stages with Telegram notifications:

- **`send-stage-notification.sh`**: Main Harness Pilot hook script. Tracks stage progress (start, success, failure), iteration counts, retry attempts, and automatically generates detailed commit summaries for Git repositories modified during a "Commit" stage.
- **`send-telegram-message.sh`**: Telegram notification utility that formats and sends messages via Telegram Bot API (`curl`) using HTML formatting.

---

## 🚀 Features

- **Lifecycle Stage Tracking**: Reports when workflow stages start, succeed, or fail with status badges (🚀 Starting, ✅ Completed, ❌ Failed).
- **Commit Summary Reporting**: Automatically detects root and nested Git repositories in the workspace and appends commit hashes, commit subjects, and diff stats (`--shortstat`) to the Telegram notification.
- **State Baseline Persistence**: Tracks Git `HEAD` commits before stage execution to measure accurate diffs upon completion.
- **HTML Message Formatting**: Properly escapes special characters (`&`, `<`, `>`) and produces cleanly formatted HTML notifications.

---

## 📦 Installation

Clone this repository into your `~/.hpilot/hooks` directory:

```bash
mkdir -p ~/.hpilot
git clone https://github.com/crzidea/.hpilot-hooks.git ~/.hpilot/hooks
```

Ensure the scripts have execution permissions:

```bash
chmod +x ~/.hpilot/hooks/*.sh
```

---

## ⚙️ Configuration & Requirements

Supports Linux and macOS, including the Bash 3.2 bundled with macOS. Requires Bash, Git, curl, standard command-line utilities, and either `md5sum` (Linux) or `md5` (macOS). `jq` is optional and enables displaying the Telegram message ID.

### 1. Telegram Credentials

Create an environment configuration file at `~/.hpilot/telegram.env` (or pass a custom path via `HPILOT_TELEGRAM_ENV_FILE`):

```bash
HPILOT_TELEGRAM_BOT_TOKEN="your_bot_token_here"
HPILOT_TELEGRAM_CHAT_ID="your_chat_id_here"
```

### 2. Harness Pilot Configuration (`~/.hpilot/config.yaml` or `hpilot.yaml`)

Add the hooks to your `~/.hpilot/config.yaml` (or workspace `.hpilot/config.yaml` / `hpilot.yaml`) configuration file:

```yaml
hooks:
  before_stage: ~/.hpilot/hooks/send-stage-notification.sh
  after_stage: ~/.hpilot/hooks/send-stage-notification.sh
```

### 3. Environment Variables

The scripts accept the following environment variables (automatically set by Harness Pilot or configured manually):

| Environment Variable | Default Value | Description |
| :--- | :--- | :--- |
| `HPILOT_HOOK_PHASE` | `""` | Set to `before_stage` to record baseline commit states |
| `HPILOT_STAGE_NAME` | `Unknown` | Name of current Harness Pilot workflow stage |
| `HPILOT_STAGE_SUCCESS` | `""` | `true`, `false`, or empty depending on stage status |
| `HPILOT_STAGE_ITERATION` | `1` | Current iteration index |
| `HPILOT_STAGE_MAX_ITERATIONS` | `1` | Total iterations for current stage |
| `HPILOT_STAGE_ATTEMPT` | `1` | Current attempt index |
| `HPILOT_STAGE_MAX_RETRIES` | `1` | Total maximum retries |
| `HPILOT_TELEGRAM_ENV_FILE` | `~/.hpilot/telegram.env` | Path to Telegram credentials file |

---

## 🛠️ Usage

### Direct Telegram Message

Send a custom text/HTML message via STDIN:

```bash
echo "<b>Notification:</b> Deployment complete!" | ./send-telegram-message.sh
```

### Stage Notification Hook

Execute at the start or end of a Harness Pilot stage:

```bash
# Before stage starts (records Git HEAD baseline)
HPILOT_HOOK_PHASE="before_stage" HPILOT_STAGE_NAME="Build" ./send-stage-notification.sh

# After stage completes
HPILOT_STAGE_NAME="Commit" HPILOT_STAGE_SUCCESS="true" ./send-stage-notification.sh
```

---

## 📁 Repository Structure

```
.
├── .gitignore                  # Ignore state directory
├── send-stage-notification.sh  # Harness Pilot stage notification hook
├── send-telegram-message.sh    # Telegram API client script
├── tests/                      # Unit tests for hook scripts
└── README.md                   # Repository documentation
```
