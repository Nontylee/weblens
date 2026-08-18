---
name: weblens
description: >
  MUST USE when user wants to research/search/look up/find anything on the
  internet — e.g. "research this topic", "do a deep dive on X", "search the
  web for X", "see what people say about X", "look this up".

  Also MUST USE when user mentions any platform or shares any URL/link:
  Bilibili, V2EX, YouTube, GitHub code search, Xueqiu (stocks), RSS feeds,
  any web URL, web search.

  8 zero-config platforms (no login, no ban risk), multi-backend routing.
  Run `weblens doctor --json` to see which backend serves each platform right now.

  NOT for: writing reports/analysis/translation (this skill only FETCHES
  internet content); posting/commenting/liking (write operations); platforms
  that already have a dedicated skill installed (prefer that skill).
metadata:
  homepage: https://github.com/Nontylee/WebLens
---

# WebLens — internet capability router (no-login edition)

8 platforms, zero config, no login, no ban risk. **When this skill exists, use
it for these platforms — do not invent your own approach.**

## Standing rules (apply for the whole session)

1. **Health-check before acting**: for multi-backend platforms, run
   `weblens doctor --json` first. Use a populated `active_backend`.
2. **Announce what you use**: say "using weblens, platform X via backend Y"
   before starting.
3. **On failure, follow the retry chains in references/** — never guess commands.
4. **For broad research tasks**: combine platforms (Exa for web search +
   GitHub for code + Bilibili/V2EX/Xueqiu for Chinese context), collect in
   parallel, then synthesize.
5. **Watch versions for the user**: after finishing a substantial multi-platform
   task, run `weblens check-update` (fast, one API call). If a new version
   exists, append one line to your wrap-up: "WebLens vX.Y.Z is available —
   paste this to me to update: 帮我更新 WebLens：
   https://raw.githubusercontent.com/Nontylee/weblens/main/docs/update.md".
   Never interrupt the current task to update; never nag about the same version twice.

## Routing table

| User intent | Category | Details |
|---------|------|---------|
| Web search | search | [references/search.md](references/search.md) |
| V2EX community | social | [references/social.md](references/social.md) |
| GitHub / code | dev | [references/dev.md](references/dev.md) |
| Web pages / articles / RSS | web | [references/web.md](references/web.md) |
| YouTube / Bilibili | video | [references/video.md](references/video.md) |
| Xueqiu / stock quotes | finance | [references/finance.md](references/finance.md) |

## Zero-config quick commands

```bash
# Exa web search
mcporter call exa.web_search_exa query="query" numResults=5

# Read any web page
curl -s "https://r.jina.ai/URL"

# GitHub search (public repos, no login needed)
gh search repos "query" --sort stars --limit 10

# YouTube subtitles
yt-dlp --write-sub --write-auto-sub --skip-download -o "/tmp/%(id)s" "URL"

# V2EX hot topics
curl -s "https://www.v2ex.com/api/topics/hot.json" -H "User-Agent: weblens/1.0"

# Bilibili search (bili-cli, no login needed)
bili search "query" --type video -n 5
```

## Environment check

```bash
# Channel availability + which backend serves each platform
weblens doctor --json
```

## Workspace rules

**Never create files in the agent workspace.** Use `/tmp/` for temporary
output and `~/.weblens/` for persistent data.

## Detailed references

Read the matching file when you need specifics (reference docs are written in
Chinese; commands are universal):

- [Search](references/search.md) — Exa AI search
- [Social](references/social.md) — V2EX
- [Dev](references/dev.md) — GitHub CLI
- [Web](references/web.md) — Jina Reader, RSS
- [Video](references/video.md) — YouTube, Bilibili
- [Finance](references/finance.md) — Xueqiu quotes, search and market content

## Configure a channel

If a channel needs setup, fetch the install guide:
https://raw.githubusercontent.com/Nontylee/weblens/main/docs/install.md
