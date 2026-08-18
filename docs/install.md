# WebLens — Installation Guide

## For Humans

Copy this to your AI Agent:

```
帮我安装 WebLens：https://raw.githubusercontent.com/Nontylee/weblens/main/docs/install.md
```

> 🛡️ **Safe by default:** `weblens install` only checks the machine and lists missing dependencies.
> Only use `--system` after the user explicitly approves system-level installs.

---

## For AI Agents

### Goal

Install WebLens and all upstream tools so your user's agent has internet reading/search access. After installation, you use the upstream tools directly (yt-dlp, mcporter, gh CLI, bili-cli, feedparser, Jina Reader) — WebLens is the selector, installer, health checker and router, never a wrapper.

All 8 channels are **zero-config**: no login, no API key, no ban risk.

### ⚠️ Boundaries

When fixing issues, stay within these limits:

- **DO NOT** run commands with `sudo` unless the user explicitly approved
- **DO NOT** modify system files outside `~/.weblens/`
- **DO NOT** install packages not listed in this guide
- **DO NOT** disable firewalls, security settings, or system protections
- **DO NOT** clone repos, create files, or run commands inside the agent workspace
- If something requires elevated permissions, **tell the user** and let them decide

### 📁 Directory Rules

All WebLens files go in dedicated directories — **never in the agent workspace**:

| Purpose | Directory |
|---------|-----------|
| Config | `~/.weblens/` |
| Temporary files | `/tmp/` |
| Skills | `~/.openclaw/skills/weblens/` etc. |

### Step 1: Install the basics

```bash
# 推荐：pipx（最省心）
pipx install https://github.com/Nontylee/weblens/archive/main.zip
weblens install --env=auto               # Read-only check (default)
# After the user explicitly approves system changes:
weblens install --env=auto --system

# 如果你的 Python 来自 Homebrew / 遇到 PEP 668（externally-managed-environment）
# 用虚拟环境安装：
python3 -m venv ~/.weblens-venv
source ~/.weblens-venv/bin/activate
pip install https://github.com/Nontylee/weblens/archive/main.zip
weblens install --env=auto
```

The default command checks core infrastructure (gh CLI, Node.js, mcporter, Exa search, yt-dlp config) without changing the host. With explicit `--system` approval it installs the missing pieces.

**Install modes:**

```bash
weblens install --env=auto             # Check only; safe default
weblens install --env=auto --safe      # Same check-only behavior
weblens install --env=auto --system    # Explicitly allow external/system installs
weblens install --env=auto --dry-run   # Preview what --system would do
```

### Step 2: The 8 zero-config channels

No extra configuration needed — after `--system` install, these are ready:

| Channel | Tool | Example |
|---------|------|---------|
| Web | Jina Reader | `curl -s "https://r.jina.ai/URL"` |
| YouTube | yt-dlp | `yt-dlp --write-sub --skip-download -o "/tmp/%(id)s" "URL"` |
| RSS | feedparser | `python3 -c "import feedparser; ..."` |
| GitHub | gh CLI | `gh search repos "query" --sort stars` |
| Bilibili | bili-cli | `bili search "query" --type video -n 5` |
| V2EX | public API | `curl -s "https://www.v2ex.com/api/topics/hot.json" -H "User-Agent: weblens/1.0"` |
| Xueqiu | public API | via `weblens.channels.xueqiu` |
| Exa Search | mcporter | `mcporter call exa.web_search_exa query="..." numResults=5` |

> **Network note (restricted networks):** if a channel needs a proxy, save it with `weblens configure proxy` and export `HTTP_PROXY` / `HTTPS_PROXY` before calling upstream tools.

### Step 3: Fix what's broken

Run `weblens doctor` and check the output. Try to get as many channels to ✅ as possible. If something failed or shows ❌/⚠️, diagnose and fix — but stay within the boundaries above. Only ask the user when you genuinely need their input.

### Step 4: Final check

Run `weblens doctor` one final time and report the results to your user.

---

## Quick Reference

| Command | What it does |
|---------|-------------|
| `weblens install --env=auto` | Read-only dependency and channel check (default) |
| `weblens install --env=auto --system` | Explicitly install/configure core external tools |
| `weblens install --env=auto --dry-run` | Preview what would be done |
| `weblens doctor` | Show channel status |
| `weblens watch` | Quick health + update check (for scheduled tasks) |
| `weblens check-update` | Check for new versions |
| `weblens configure proxy` | Save a network proxy (hidden input) |
| `weblens uninstall` | Remove config and skill files |

After installation, use upstream tools directly. See SKILL.md for the full command reference.
