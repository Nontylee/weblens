# 常见问题排查

## B站 / Bilibili: 搜索失败

**症状：** `weblens doctor` 显示 B站 ⚠️ 或 [X]，`bili search` 报错

**原因：** bili-cli 未安装，或安装已损坏（系统 Python 升级导致 venv 解释器丢失）。

**解决方案：**

```bash
# 安装（只读搜索，无需登录）
pipx install bilibili-cli
```

如果命令存在但无法执行（broken），强制重装：

```bash
uv tool install --force bilibili-cli
# 或
pipx reinstall bilibili-cli
```

> B站搜索还有零依赖兜底：公开搜索 API。bili-cli 都不可用时，doctor 会自动降级到搜索 API。

---

## YouTube / yt-dlp: 缺 JS runtime

**症状：** `weblens doctor` 显示 YouTube ⚠️，提示缺少 JS runtime

**原因：** 新版 yt-dlp 需要 Node.js 或 deno 作为 JS runtime。

**解决方案：**

```bash
# 安装 Node.js（macOS）
brew install node
# 或安装 deno
brew install deno

# 然后让 WebLens 自动配置
weblens install --env=auto --system
```

---

## 雪球 / Xueqiu: API 返回 400

**症状：** `weblens doctor` 显示雪球 ⚠️，报 HTTP 400

**原因：** 雪球公开 API 需要先访问首页获取匿名会话 Cookie（`acw_tc`），或被风控拦截。

**解决方案：** 通过网络代理访问，或稍后重试。保存代理：

```bash
weblens configure proxy
```

使用代理时，Agent 调用前导出：

```bash
export HTTP_PROXY="http://host:port"
export HTTPS_PROXY="http://host:port"
```

---

## V2EX: 连接失败

**症状：** `weblens doctor` 显示 V2EX ⚠️

**原因：** V2EX 公开 API 可能因网络环境无法直连（TLS EOF 或需要代理）。

**解决方案：** 配置代理（同上），或稍后重试。V2EX channel 内置了 curl TLS 兜底。

---

## 全网搜索 / Exa: 未配置

**症状：** `weblens doctor` 显示搜索 off，提示 mcporter 或 Exa 未配置

**解决方案：**

```bash
# 安装 mcporter
npm install -g mcporter

# 配置 Exa（免费，无需 API Key）
mcporter config add exa https://mcp.exa.ai/mcp --scope home
```

---

## 网页 / Jina Reader: 返回反爬验证页

**症状：** 读网页时返回 Cloudflare 验证页或 captcha

**原因：** 目标网站的反爬机制拦截了 Jina Reader。

**解决方案：** 换一个镜像，或改用浏览器手动查看。WebLens 会识别反爬页面并给出明确提示，不会返回垃圾内容。
