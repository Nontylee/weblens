# 🔭 WebLens

**Give your AI agent eyes to see the internet — zero login, zero API key, no ban risk.**

WebLens is a capability layer: it helps your AI agent (Claude Code, Cursor, OpenClaw, etc.) install, configure, and health-check **8 zero-friction internet data sources**. Once installed, agents call the upstream tools directly — no wrapper layer.

Every channel is **login-free, key-free, and ban-risk-free** — read-only public data only.

## ✨ Why WebLens

AI agents write code and documents well, but struggle to look things up online: YouTube subtitles are out of reach, GitHub search needs setup, web pages come back as raw HTML, RSS requires custom code.

WebLens packages all of that friction into a single command. After install, the agent knows which tool to call.

## 📦 Platforms (8, all zero-config)

| Platform | Capability | Tool |
|----------|-----------|------|
| 🌐 Web | Read any page as Markdown | Jina Reader |
| 📺 YouTube | Subtitles, video search | yt-dlp |
| 📡 RSS | Feed parsing | feedparser |
| 📦 GitHub | Public repos, code, issue search | gh CLI |
| 📺 Bilibili | Video search, detail, ranking | bili-cli |
| 💻 V2EX | Topics, nodes, users, replies | public API |
| 📈 Xueqiu | Stock quotes, search, hot posts | public API |
| 🔍 Web search | AI semantic search | Exa |

## 🚀 Quick start

Copy this to your AI agent:

```
Install WebLens: https://raw.githubusercontent.com/Nontylee/weblens/main/docs/install.md
```

After install, check health:

```bash
weblens doctor
```

## 🔧 Commands

```bash
weblens doctor                          # health check
weblens install --env=auto              # read-only check (default)
weblens install --env=auto --system     # install system dependencies
weblens install --env=auto --dry-run    # preview
weblens uninstall                       # remove config + skills
```

## 🛡️ Security

| Measure | Notes |
|---------|-------|
| 🔒 No credentials | No login, no API key, nothing stored |
| 🛡️ Safe by default | `install` only checks unless `--system` |
| 🔍 Dry run | `--dry-run` previews without changes |

## 📄 License

[MIT](LICENSE)
