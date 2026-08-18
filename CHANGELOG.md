# Changelog

All notable changes to this project will be documented in this file.

---

## [0.1.0] - Initial Release

### 🎉 First release

- 8 zero-config channels: Web, YouTube, RSS, GitHub, Bilibili, V2EX, Xueqiu, Exa Search
- No login, no API key, no ban risk — read-only public data
- CLI with `install`, `doctor`, `configure`, `uninstall`, `skill`, `check-update`, `watch` commands
- Unified channel interface — each platform is a single pluggable Python file
- Multi-backend routing with ordered fallback (e.g. Bilibili: bili-cli → search API)
- Built-in diagnostics via `weblens doctor`
- Skill registration for Claude Code / OpenClaw / Cursor / OpenCode
