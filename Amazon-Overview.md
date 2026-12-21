# Amazon — Full Marketplace Intelligence

**67 MCP tools** covering 14 Amazon sites. The most comprehensive platform in Sorftime (`v5.2.20`).

## Sites
US, GB, DE, FR, IT, ES, JP, CA, MX, AU, IN, AE, SA, BR

> 💡 See it in action: [Use Case #1 — Blue Ocean Product Discovery](Use-Cases#1-amazon-fba--blue-ocean-product-discovery)

## Core Workflow

### 1. Category Assessment
1. `category_name_search` → find `node_id`
2. `category_report` → Top 100 data (sales, brands, prices, reviews, Amazon share)
3. `category_low_price_products` → US Low-Price Market category product listings (20 per page)
4. `category_trend` → 12-month trend (volume ↑ + price stable = healthy)

### 2. Product Discovery
- `product_search` — multi-dimension filtering (price, sales, ratings, date range)
- `potential_product` — ⭐ [Hidden Profit Index](Exclusive-Methodology), all-category cross-ranking. Sorftime's proprietary recommendation engine — surfaces products with high hidden profit potential that traditional filtering misses
- `similar_product_feature` — common traits across bestsellers
- `variation_sales_trend` — historical monthly sales sequence by ASIN/variation

### 3. Competitor Deep-Dive & Voice of Customer
- `product_detail` → full product profile
- `product_traffic_terms` — which keywords drive traffic, with impression share
- `competitor_product_keywords` — reverse ASIN keyword lookup
- `product_sp_ad_structure` — reverse-lookup competitor Sponsored Products campaigns, ad groups, and keywords
- `product_trend` — sales, price, rating history (`period`: Monthly/Daily, `query_start`/`query_end`)
- `product_reviews` — review content mining (`page` required, up to 100 reviews/page; supports optional `star` filter `1–5` / `10`=1–3 stars negative / `11`=4–5 stars positive and `query_startdt` `yyyy-MM-dd`)
- `category_voc` + `category_voc_basedata` — structured VOC analysis across top subcategories

### 4. Keyword Strategy
- `keyword_detail` / `keyword_extends` / `keyword_search_results` — search volume, competition, related terms
- `keyword_list` — hot keyword rankings (supports optional `keyword_category` filters)
- Build a 4-category keyword pool: core words, long-tail, competitor, seasonal

### 5. Financial & Profit Analysis
- `product_financial_analysis` — full unit economics & 24-month cashflow model (BOM, upfront investment, freight, platform fees, ad spend, return rate, break-even, ROI).

### 6. 11-Site Global Launch Planning (`v5.2.18`)
- `multisite_launch_global` — takes `product_name` and `product_definition`, returning a multi-site launch framework across 8 Amazon marketplaces (`US / GB / DE / FR / JP / CA / SA / BR`), 3 Shopee markets (`MY / ID / TH`), and 1688 factory verification.

### 7. Consumer & Unmet Demand + Related Exposure (`v5.2.20`)
- **US-only demand family (`10` tools)**: `consumer_demand_market_search`, `consumer_demand_search`, `consumer_demand_product_request`, `unmet_demand_request`, `unmet_demand_search_from_name`, `unmet_demand_trend`, `unmet_demand_keywords`, `unmet_demand_review_insights`, `unmet_demand_return_reasons`, and `unmet_demand_top_products`.
- **Category, exposure & keyword search**: `category_search_from_top_node`, `search_categories_broadly`, `related_product_exposure`, and `keyword_search_from_name`.

## Parameter Traps

| Tool Group | Marketplace Param |
|------------|------------------|
| Product, Category & `category_voc*` tools | `amz_site` |
| Keyword tools | `keyword_support_site` |
| `product_customers_say`, `product_financial_analysis` | `site` ⚠️ (behavior-required) |
