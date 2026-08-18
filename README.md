# 🔭 WebLens

**给 AI Agent 装上互联网的眼睛 —— 零登录、零 API Key、无封号风险。**

WebLens 是一个能力层工具：它帮你的 AI Agent（Claude Code、Cursor、OpenClaw 等）安装、配置、体检**8 个零门槛互联网数据源**，装好后 Agent 直接调用上游工具读取和搜索，中间没有包装层。

所有渠道都**不需要账号登录、不需要 API Key、没有封号风险**——只读公开数据，干净、安全。

---

## ✨ 为什么是 WebLens

AI Agent 写代码、写文档很厉害，但让它上网查点东西就抓瞎：YouTube 字幕拿不到、GitHub 搜索要折腾认证、网页抓回来一堆 HTML、RSS 要自己写代码。

WebLens 把这些"折腾"打包成一条命令。装好之后，Agent 自己就知道该调什么工具。

## 📦 支持的平台（8 个，全部零配置）

| 平台 | 能力 | 底层工具 |
|------|------|---------|
| 🌐 网页 | 读任意网页转 Markdown | Jina Reader |
| 📺 YouTube | 字幕提取、视频搜索 | yt-dlp |
| 📡 RSS | 订阅源解析 | feedparser |
| 📦 GitHub | 公开仓库、代码、Issue 搜索 | gh CLI |
| 📺 B站 | 视频搜索、详情、排行 | bili-cli |
| 💻 V2EX | 帖子、节点、用户、回复 | 公开 API |
| 📈 雪球 | 股票行情、搜索、热帖 | 公开 API |
| 🔍 全网搜索 | AI 语义搜索 | Exa |

## 🚀 快速上手

复制这句话给你的 AI Agent（Claude Code、Cursor、OpenClaw 等）：

```
帮我安装 WebLens：https://raw.githubusercontent.com/Nontylee/weblens/main/docs/install.md
```

Agent 会自己完成安装和配置。

安装完成后，跑一条命令看体检结果：

```bash
weblens doctor
```

## 🔧 常用命令

```bash
# 体检：查看 8 个渠道的状态
weblens doctor

# 安全安装（只检查，不改系统）
weblens install --env=auto

# 显式安装系统依赖
weblens install --env=auto --system

# 预览将执行的操作
weblens install --env=auto --dry-run

# 卸载
weblens uninstall
```

## 🎯 装好就能用

不需要任何配置，直接告诉 Agent：

- "帮我看看这个网页" → `curl https://r.jina.ai/URL`
- "这个 GitHub 仓库是干嘛的" → `gh repo view owner/repo`
- "这个 YouTube 视频讲了什么" → `yt-dlp` 提取字幕
- "B站搜一下 AI 教程" → `bili search "AI 教程"`
- "全网搜一下 LLM 框架对比" → Exa 语义搜索
- "订阅这个 RSS" → `feedparser` 解析

Agent 读了 SKILL.md 之后自己知道该调什么。

## 🛡️ 安全性

| 措施 | 说明 |
|------|------|
| 🔒 无需凭据 | 所有渠道零登录、零 API Key，不存储任何账号信息 |
| 🛡️ 默认安全 | `weblens install` 默认只检查环境，不修改系统 |
| 👀 完全开源 | 代码透明，随时可审查 |
| 🔍 Dry Run | `--dry-run` 预览所有操作，不做任何改动 |

## 🗑️ 卸载

```bash
# 预览将删除的内容
weblens uninstall --dry-run

# 删除配置和 skill 文件
weblens uninstall
```

卸载 Python 包：`pip uninstall weblens`

## 📄 License

[MIT](LICENSE)
