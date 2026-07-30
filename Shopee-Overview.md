# Shopee — Complete Seller Workflow

Shopee covers 8 sites across Southeast Asia and Latin America. Sorftime provides 15 MCP tools covering categories, products, keywords, shops, and trends.

## Why Shopee Matters

- 8 markets: MY, PH, VN, TH, ID, SG, TW, BR
- Shop-first platform — store analysis matters more than single-product analysis
- Cross-border vs local seller dynamics are critical to entry decisions
- Local-language category names (Bahasa, Thai, Vietnamese) — tools handle language bridging

> 💡 See it in action: [Use Case #2 — Cross-Border Entry](Use-Cases#2-shopee--cross-border-market-entry-decision) · [Use Case #6 — Keywords](Use-Cases#6-keyword-strategy--building-a-keyword-library) · [Use Case #7 — Store Intel](Use-Cases#7-store-intelligence--competitor-business-model-analysis) · [Use Case #8 — Cohorts](Use-Cases#8-shopee-cohort-analysis--when-to-enter-a-market)

## Core Workflow

### 1. Category Discovery
Use `shopee_category_search_from_name` to find categories. English works on MY/SG/PH. For TH/VN/ID, use local language or fall back to product search.

### 2. Market Viability
`shopee_category_request` returns Top 20 Best Sellers with price, sales, shop type, brand, and ratings.

### 3. Cross-Border Feasibility (Critical)
→ [Full Guide](Shopee-Cross-Border-Feasibility)

Compare local vs cross-border seller density to decide if your business model works in this market.

### 4. Cohort Analysis
`shopee_category_trend` with 70+ metric options. Key ones:
- `Listed1MonthSalesVolumeRatio` — new product survival rate
- `FlagshipStoreMonthlySalesRatio` — brandification trend
- `Top10SellerSalesVolumeRatio` — market concentration

### 5. Store Intelligence
`shopee_shop_request` returns shop scale (Top500 product count, total sales, revenue), shop type (Flagship/Preferred/Regular), and product matrix.

## Verified Data (2026-07-30)

- MY phone case market: 16 local pages vs 7 cross-border pages
- MY UGREEN Flagship Store: 253 products in Top500, RM 3.3M monthly revenue
- All 8 sites verified via `shopee_category_search_from_name`
