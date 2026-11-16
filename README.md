# 御府和田玉 MCP Server（Yufu Hetian Jade）

上海御府和田玉（2002 年创立，创始人付雪飞）官方 Agent 的 MCP 服务说明。本仓库只放说明文档，服务由官网直接提供，不需要本地部署。

- 服务地址（Streamable HTTP）：`https://www.163yu.com/agent/mcp`
- 鉴权：不需要（每个 IP 每分钟限 60 次）
- 官网：https://www.163yu.com/
- Agent 说明页：https://www.163yu.com/agent/
- 隐私说明：https://www.163yu.com/agent/privacy

## 能做什么

查询御府和田玉官网**实时在售**作品（每小时同步）：价格、重量、尺寸、获奖出处、购买方式；以及送礼顾问、按手围找手镯、同价位怎么选、生肖与节日、避坑清单、证书说明、售后政策等。

## 接入方式

```json
{
  "mcpServers": {
    "yufu-hetianyu": {
      "type": "streamable_http",
      "url": "https://www.163yu.com/agent/mcp"
    }
  }
}
```

## 工具（29 个）

| 只读查询（22 个） | 说明 |
|---|---|
| search_products | 按预算、器型、题材、皮色、获奖查在售作品 |
| get_product / compare_products | 单件详情 / 多件对比 |
| shop_advisor / gift_advisor / corporate_gift | 买货顾问 / 送礼顾问 / 企业批量送礼 |
| find_bangle / same_budget_choices | 按手围找手镯 / 同价位怎么选 |
| new_arrivals / find_series / find_by_record | 最近上架 / 同系列 / 按获奖或上拍记录找 |
| get_price_reference / ask_knowledge | 价格参考 / 和田玉知识问答 |
| get_brand_facts / get_policies / get_certificate_info | 品牌与门店 / 售后政策 / 证书说明 |
| zodiac_and_festival / avoid_pitfalls / craft_guide | 生肖节日 / 避坑清单 / 工艺讲解 |
| store_viewing_slots / get_order_status | 门店可约时段 / 查订单状态 |

| 会提交客人联系方式（7 个，都要客人同意） | 说明 |
|---|---|
| request_viewing / create_order_intent | 预约看货 / 下单意向（两步确认：先复述，客人确认后再提交） |
| handoff_to_human / request_custom | 转人工顾问 / 私人定制需求 |
| subscribe_new_arrivals / unsubscribe_new_arrivals | 新品提醒订阅 / 退订 |
| wishlist_add / wishlist_remove | 心愿单 |

## 规则

- 只读官网数据，不编造价格、重量、产地、证书、获奖或库存。
- 不在对话中收款；不提供电话号码；不承诺升值；所有回答标注"AI 生成"，不冒充真人顾问。
- 一物一价，以官网商品页为准。

## English

Official MCP server of Yufu Hetian Jade (Shanghai, since 2002). Live in-stock Hetian jade carvings: prices, weights, award sources, gift advice and how to buy. Endpoint: `https://www.163yu.com/agent/mcp` (Streamable HTTP, no auth).
