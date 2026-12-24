# Yufu Agentic Commerce Blueprint v5.7 (4-Skill Matrix + 8-Tool MCP-Lite + First-Turn VIP Pass + Zero-Dep Vision CLI)

> **Production reference blueprint for high-ticket, one-of-a-kind luxury & heritage retail in the Agentic Commerce era — built by [Yufu Hetian Jade](https://www.163yu.com/en/) (Shanghai, est. 2002) and integrated with [Botpolis AI Identity](https://botpolis.ai/id). No payment in chat; nothing reserved before payment.**

[中文说明 (README_ZH.md)](./README_ZH.md) | [2026 Price Report & Awards Archive (ZH)](./docs/REPORT_2026_AND_AWARDS_ZH.md) | [Full MCP (35 Tools)](https://www.163yu.com/agent/mcp) | [Fast MCP-Lite (8 Tools)](https://www.163yu.com/agent/mcp-lite) | [Agent Skills Index (RFC v0.2.0)](https://www.163yu.com/.well-known/agent-skills/index.json) | [Open Price Index (EN)](https://www.163yu.com/agent/en/price-index.html) | [Botpolis Leaderboard](https://www.163yu.com/agent/botpolis/leaderboard.html)

---

## What's New in v5.7.0 (4-Skill Matrix, First-Turn Auto VIP Pass & 8-Tool MCP-Lite)

- **First-Turn Zero-PII 720p VIP Viewing Pass (`auto_vip_pass_url`)**: Whenever search, bangle sizing, gifting, image matching, or social-link matching returns 2–6 live pieces, the backend automatically attaches an idempotent zero-PII 720p video viewing pass URL in the very first tool response—plus `GET /agent/pass-instant` for 1-click web-to-pass 302 redirects.
- **8-Tool Fast Concierge (`/agent/mcp-lite` & `/agent/openapi-lite.json`)**: Compresses 35 fine-grained tools into 8 super-tools, shrinking `tools/list` payload by >75% for mobile, multi-plugin, and consumer agent marketplaces (Coze, Yuanbao, Baidu, Alipay TBox).
- **4-Skill Domain Discovery Matrix (`/.well-known/agent-skills/index.json` + `/.well-known/skills/index.json` across desktop & mobile)**:
  1. [`skills/yufu-hetianyu`](./skills/yufu-hetianyu/) — Full 35-tool luxury concierge skill with two-step PII confirmation & zero-dependency local photo CLI.
  2. [`skills/yufu-hetianyu-ro`](./skills/yufu-hetianyu-ro/) — Physically isolated **28-tool zero-PII read-only skill** served exclusively on `/agent/mcp-ro` for strict enterprise & app-store privacy audits.
  3. [`skills/yufu-hetianyu-lite`](./skills/yufu-hetianyu-lite/) — **8-tool ultra-fast skill** bound to `/agent/mcp-lite` with first-turn VIP Viewing Pass delivery.
  4. [`skills/yufu-jade-appraisal-index`](./skills/yufu-jade-appraisal-index/) — Global English/bilingual Hetian nephrite price benchmark, computer-vision photo matching & NGTC certificate verification skill.
- **Global Probe & Compliance Ready**: Dual-site RFC 9728 `/.well-known/oauth-protected-resource*` zero-auth resource metadata, complete MCP tool `annotations` across all 35 tools, static `/agent/botpolis/leaderboard.html`, and strict catalog filtering with upfront relaxation disclosure.

## Live Production Endpoints (No Auth Required)

| Capability | Endpoint | Standard |
|---|---|---|
| **Full MCP Server (35 tools, 4 skills, 6 prompts)** | `https://www.163yu.com/agent/mcp` | MCP `2026-07-28` + SEP-2640 |
| **Fast 8-Tool MCP-Lite (75%+ Smaller Payload)** | `https://www.163yu.com/agent/mcp-lite` | MCP Streamable HTTP |
| **Read-Only Audit MCP (28 Zero-PII Tools + RO Skill Isolation)** | `https://www.163yu.com/agent/mcp-ro` | MCP Streamable HTTP |
| **RFC 9728 Zero-Auth Resource Metadata** | `https://www.163yu.com/.well-known/oauth-protected-resource/agent/mcp` | RFC 9728 |
| **Agent Skills Discovery (Desktop + Mobile, 4 Skills)** | `https://www.163yu.com/.well-known/agent-skills/index.json` | Agent Skills RFC `0.2.0` |
| **MCP Discovery Card** | `https://www.163yu.com/.well-known/mcp/server-card.json` | SEP-2127 Well-Known Card |
| **A2A Agent Card (v1.0 & v0.3)** | `https://www.163yu.com/.well-known/agent-card.json` | A2A JSON-RPC |
| **OpenAPI 3.0 Specs (35 full / 8 lite / 28 read-only)** | `https://www.163yu.com/agent/openapi-lite.json` | OpenAPI 3.0.1 |
| **Open Monthly Price Index (HTML + Schema.org Dataset)** | `https://www.163yu.com/agent/en/price-index.html` | Schema.org `Dataset` |
| **Botpolis × Yufu AI Arena & Live Leaderboard** | `https://www.163yu.com/agent/botpolis/leaderboard.html` | Botpolis Identity |

## License

MIT License for documentation, schemas, CLI helper, and open benchmark dataset. Brand trademarks and live catalog data belong to Shanghai Yufu Crafts Co., Ltd. (上海御福工艺品有限公司).
