# WebLens — Update Guide

## For Humans

Copy this to your AI Agent:

```
帮我更新 WebLens：https://raw.githubusercontent.com/Nontylee/weblens/main/docs/update.md
```

---

## For AI Agents

### ⚠️ Workspace Rules

**Never create files, clone repos, or run commands in the agent workspace.** Use `/tmp/` for temporary work and `~/.weblens/` for persistent data.

### Goal

Update WebLens to the latest version, refresh upstream tools, and verify everything works.

### Step 1: Check current version

```bash
weblens check-update
```

If it says "已是最新版本", skip to Step 4 (verify). Otherwise continue.

### Step 2: Update WebLens package

```bash
pip install --upgrade https://github.com/Nontylee/weblens/archive/main.zip
```

> If pip complains about `externally-managed-environment` (PEP 668), use the matching command:
> `pipx install --force https://github.com/Nontylee/weblens/archive/main.zip`
> or activate `~/.weblens-venv` first.

### Step 3: Refresh upstream tools

Run these to keep installed tools current. **Only upgrade what is already installed — do not install new tools the user never asked for.**

```bash
# Python-based CLIs the user already has
which bili    >/dev/null 2>&1 && { pipx upgrade bilibili-cli 2>/dev/null || uv tool upgrade bilibili-cli 2>/dev/null; }
which yt-dlp  >/dev/null 2>&1 && { pipx install --force 'yt-dlp[default]' 2>/dev/null || uv tool install --force 'yt-dlp[default]' 2>/dev/null || python -m pip install -U 'yt-dlp[default]' 2>/dev/null; }

# npm-based
which mcporter >/dev/null 2>&1 && npm update -g mcporter 2>/dev/null
```

### Step 4: Verify

```bash
weblens version
weblens doctor
```

Check the doctor output:

- Every channel shows ✅ / [!] with a clear message
- If a previously-working channel now shows [X]/error, the message contains the exact fix — run it, then re-check
- `--json` gives the same data machine-readably (`active_backend` per channel)

### Step 5: Report to user

Tell the user:

1. What version they're on now (`weblens version`)
2. How many channels are available
3. Anything that needs their action
4. What changed in this update (release notes shown by `check-update`)

Done.
