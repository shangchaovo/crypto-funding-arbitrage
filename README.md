# 加密终端 · 资金费率与衍生品研究

两家交易所显示同一个币的费率，先看它们各隔几小时结算。打开 [资金费率页](https://crypto-funding-arbitrage.pages.dev/#/funding)，在费率矩阵中找同一币种，比较折成 **8 小时**的数值；再到「跨所套利」看低费率端、高费率端和差额。任一侧费率的采集时间距今超过 15 分钟就会标记陈旧。页面上的年化只是把当前费率外推，实际收益取决于之后每一期的结算和交易成本。

本仓的前端提供以下四个研究页。点击截图可打开对应的在线板块。

| [资金费率](https://crypto-funding-arbitrage.pages.dev/#/funding) | [Meme 异动](https://crypto-funding-arbitrage.pages.dev/#/meme) |
| --- | --- |
| [![资金费率矩阵与候选列表](docs/screenshots/funding.png)](https://crypto-funding-arbitrage.pages.dev/#/funding) | [![链上交易池的量价与风险筛选](docs/screenshots/meme.png)](https://crypto-funding-arbitrage.pages.dev/#/meme) |
| [清算热图](https://crypto-funding-arbitrage.pages.dev/#/liquidation) | [期权 Wall](https://crypto-funding-arbitrage.pages.dev/#/options) |
| [![按价位估算的清算密集区](docs/screenshots/liquidation.png)](https://crypto-funding-arbitrage.pages.dev/#/liquidation) | [![按行权价拆分的 Call 与 Put 持仓](docs/screenshots/options.png)](https://crypto-funding-arbitrage.pages.dev/#/options) |

## 读懂资金费率表

- **现货与永续。** 默认筛出正费率且同所能匹配现货报价的项目。以买入现货、做空永续为假设，对照标记价、基差、成交量及每 8 小时估算资金费。「现货可买」表示接口返回匹配的报价，实际成交深度和价格还要看订单簿。
- **跨所费差。** 同一币种，按低费率端做多、高费率端做空计算差额。核对两边的数据时间、费率周期和置信标记；手续费、滑点、基差变化和两腿成交时差均会影响最终盈亏。
- **历史与模拟。** 双击矩阵中的币种行可看近 24 小时走势。历史在当前浏览器的 IndexedDB 中随刷新累积，首次使用可能为空。盈亏模拟器可以调整名义本金和持仓时长。
- **覆盖范围。** 公开永续接口包括 Gate、MEXC、Bitget、OKX、Hyperliquid 和 dYdX。Binance、Bybit 适配器保留，当前代码默认跳过地区受限的来源。现货报价来自 Gate、MEXC、Bitget、OKX；展示数量以当次响应为准。[数据适配](js/api.js) · [费差与置信计算](js/arbitrage.js)

## 其余三个板块各在测什么

| 板块 | 输入与读法 | 能得出什么结论 |
| --- | --- | --- |
| Meme 异动 | 对 Solana、Base、BSC、Ethereum 的 GeckoTerminal 池比较成交量、动量、买压和池龄，再结合 DexScreener 热度。GoPlus 检查榜前候选的合约特征。 | 排名用于发现值得复核的异动。默认过滤有买无卖等异常，合约待检时显示「检测中」，漏检风险仍在。[筛选逻辑](js/meme.js) |
| 清算热图 | 以 OKX 的 OI、K 线、多空比和订单簿，结合 5/10/25/50/100 倍杠杆分层估算 BTC、ETH、SOL、DOGE、XRP 的清算密集区。上方红色对应空头，下方绿色对应多头。 | 墙位与方向标签反映模型假设。公开数据没有逐仓入场价和强平价，热图不能用来确认实际清算单或特定交易者的意图。[估算模型](js/liquidation.js) |
| 期权 Wall | BTC、ETH 分别优先读取 Deribit，失败时尝试 OKX。到期日和行权价上的 Call/Put 持仓可与 Max Pain、PCR（Put OI / Call OI）对照。 | OI 表示未平仓合约，Max Pain 是按当前持仓计算的到期兑付最低点。「25Δ」偏度取 45 天内、最接近现价上下 12% 的 Put/Call 做 IV 近似，未按实际 Delta 配对。来源切换也会改变样本。[期权计算](js/options.js) |

## 本地运行与数据刷新

在仓库根目录运行以下命令，需要 Node.js，本地行情代理还会调用 `curl`。前端使用原生 ES Modules 与 hash 路由，无打包步骤，也无需交易所账户密钥。

```sh
node server.js
```

打开 [本机资金费率页](http://localhost:8765/#/funding)，可在导航中切换板块。首页用 [路由表](js/app.js) 装载 `js/boards/` 下的模块。

资金费率默认先检查 `data/rates.json`。5 分钟内的有效快照可以直接展示，超过该时限则尝试重新取数。外部请求先走代理，本机由 `server.js` 处理，Pages 使用限定目标域名的 [代理函数](functions/proxy.js)；失败时再尝试直连。部分交易所请求失败时可补用对应的旧缓存，页面标出缓存或异常状态。这个快照只覆盖资金费率数据。

手动刷新费率快照可按本机代理设置 `FUNDING_PROXY`，再运行 `node scripts/refresh-rates-local.js`。macOS 的可选定时任务模板间隔为 10 分钟，配套更新脚本在数据变更后还会尝试发布站点、提交并推送缓存。自建前先核对目标站点和仓库。[定时任务模板](launchd/) · [更新脚本](scripts/update-rates-cron.sh) · [测试脚本](scripts/)

公开站点采用 Cloudflare Pages 直接上传。自建站点需先配置自己的 Cloudflare 凭据和 `CLOUDFLARE_PAGES_PROJECT`，再用 `sh scripts/deploy-cloudflare-pages.sh` 上传；普通代码推送不会自动发布。[部署脚本](scripts/deploy-cloudflare-pages.sh)

仅供市场数据研究。软件采用 [MIT 许可证](LICENSE)，© 2026 shangchaovo。
