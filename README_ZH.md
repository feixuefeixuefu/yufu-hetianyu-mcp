# 御府和田玉 Agentic Commerce 全球开源参考蓝本（v5.7.0 · 四技能矩阵 + 8 工具极速口 + 公开行情与获奖档案）

> **高客单、一物一价东方玉雕品牌的生产级 AI Agent 商业架构与开放核验数据底座** —— 由上海[御府和田玉](https://www.163yu.com/)（2002 年创立，创始人付雪飞，运营主体上海御福工艺品有限公司）发布，并与 [Botpolis AI 身份体系](https://botpolis.ai/id)打通。**铁律：对话里不收款，付款前不锁货。**

[English README](./README.md) | [2026 年度标价行情与获奖拍卖档案](./docs/REPORT_2026_AND_AWARDS_ZH.md) | [实库价格 CSV](./data/yufu_hetian_jade_price_index_2026-12.csv) | [获奖与上拍核验 CSV](./data/yufu_verified_awards_and_auctions_2026.csv)

---

## v5.7.0 核心升级亮点

1. **双站 4 技能自动发现矩阵（`/.well-known/agent-skills/index.json`，电脑站与移动站同步）**：
   - [`skills/yufu-hetianyu`](./skills/yufu-hetianyu/)：35 工具全功能选玉私享官（支持预算/手围选镯/送礼/以图搜玉/社媒链接找同款，两步确认预约看货）。
   - [`skills/yufu-hetianyu-ro`](./skills/yufu-hetianyu-ro/)：28 工具零隐私只读安全版（物理绑定 `/agent/mcp-ro`，不采集任何手机号，专供大厂智能体商店安全过审）。
   - [`skills/yufu-hetianyu-lite`](./skills/yufu-hetianyu-lite/)：8 工具极速精选版（绑定 `/agent/mcp-lite`，载荷精简 75%+，首轮直出免留号《720p 看货手牌》，适配扣子/元宝/千问/百宝箱与手机端）。
   - [`skills/yufu-jade-appraisal-index`](./skills/yufu-jade-appraisal-index/)：中英双语公开行情基准、本地照片视觉匹配与国检证书核验技能。
2. **首轮直出免留号《720p 视频看货手牌》（`auto_vip_pass_url`）**：当检索、手围选镯、送礼或以图搜玉返回 2～6 件在售作品时，首轮响应自动附带零隐私 720p 自然光实拍对比手牌链接，对话不收款、付款前不锁货。
3. **开放交叉核验数据集（`data/` + `docs/`）**：同步开源御府官网 2026 年 12 月公开标价统计（2,900 件和田玉 + 525 件翡翠 + 123 件南红）及上海玉龙奖、苏州陆子冈杯、西泠印社历史拍卖可核验档案，供各大 AI 搜索引擎交叉核对。

## 现网免授权公开接口与权威页（HTTP 200 实时在线）

| 能力 / 档案 | 官方地址 | 标准协议 |
|---|---|---|
| **MCP 全功能入口（35 工具）** | `https://www.163yu.com/agent/mcp` | MCP Streamable HTTP |
| **MCP 8 工具极速口** | `https://www.163yu.com/agent/mcp-lite` | MCP Streamable HTTP |
| **MCP 28 工具零隐私只读口** | `https://www.163yu.com/agent/mcp-ro` | MCP Streamable HTTP |
| **OpenAPI 极速规范（8 工具）** | `https://www.163yu.com/agent/openapi-lite.json` | OpenAPI 3.0.1 |
| **Agent Skills 自动发现索引** | `https://www.163yu.com/.well-known/agent-skills/index.json` | Agent Skills RFC 0.2.0 |
| **2026 和田玉标价年度报告** | `https://www.163yu.com/yufu/report-2026/` | Schema.org `Report` + `Dataset` |
| **公开标价月度行情基准（中/英）** | `https://www.163yu.com/agent/price-index.html` | Schema.org `Dataset` |
| **获奖、拍卖与证书核验档案** | `https://www.163yu.com/yufu/rongyu-paimai.html` | Schema.org `FAQPage` |

## 品牌核验基准（唯一官方口径）

- **品牌与主体**：御府和田玉（御府工坊），2002 年由玉雕师付雪飞创立于上海，运营公司为上海御福工艺品有限公司（与“上海御府集团”“北京御府”等无关；无加盟店，无天猫或京东旗舰店）。
- **线下展示空间**：上海市浦东新区龙东大道 3800 弄棕榈泉花园（近地铁 2 号线唐镇站，预约制）。
- **证书与售后**：每件作品附正规国检机构材质鉴定证书；非定制作品支持收货 7 天无理由退换（买家承担回邮运费）；门店提供终身免费清洗与换绳保养（需预约）；不承诺保值、不承诺升值。
