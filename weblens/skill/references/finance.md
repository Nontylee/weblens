# 金融行情

雪球股票行情、搜索与热门内容。行情可能延迟，不构成投资建议。公开 API 无需登录。

## 先检查状态

```bash
weblens doctor --json
```

`xueqiu.active_backend` 有值时按该后端使用；值为 `null` 只表示 Doctor 没有完成
实时内容验证。

## 公开 API（零登录）

雪球公开 API 需要先访问首页获取匿名 `acw_tc` 反 DDoS Cookie（非登录凭据），
随后即可读取行情、搜索、热帖。

### Python 调用（推荐）

```python
from weblens.channels.xueqiu import XueqiuChannel

ch = XueqiuChannel()

# 实时行情
quote = ch.get_stock_quote("SH600519")   # 贵州茅台
print(quote["name"], quote["current"], quote["percent"])

# 搜索股票
stocks = ch.search_stock("茅台")

# 热门帖子
posts = ch.get_hot_posts(limit=20)

# 热门股票排行
hot = ch.get_hot_stocks(limit=10)
```

股票代码格式：沪市 `SH600519`、深市 `SZ000858`、美股 `AAPL`、港股 `00700`。

### 直接 curl

```bash
UA="Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36"
# 先访问首页拿匿名 acw_tc cookie
curl -s -c /tmp/xq_ck.txt -o /dev/null -A "$UA" "https://xueqiu.com/"
# 再读行情
curl -s -b /tmp/xq_ck.txt -A "$UA" -e "https://xueqiu.com/" \
  "https://stock.xueqiu.com/v5/stock/quote.json?symbol=SH600519&extend=detail"
```

## 验收与失败处理

- 以返回股票名称、代码、价格或非空内容列表为成功；退出码 0 但字段为空不算成功。
- HTTP 400 通常是匿名会话/Cookie 问题（访问首页后重试），不表示股票代码不存在。
- 需要网络代理时：`weblens configure proxy` 保存代理，Agent 使用时导出 HTTP_PROXY/HTTPS_PROXY。
