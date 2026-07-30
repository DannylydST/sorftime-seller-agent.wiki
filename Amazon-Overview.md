# Amazon — Full Marketplace Intelligence

32 MCP tools covering 14 Amazon sites. The most comprehensive platform in Sorftime.

## Sites
US, GB, DE, FR, IT, ES, JP, CA, MX, AU, IN, AE, SA, BR

> 💡 See it in action: [Use Case #1 — Blue Ocean Product Discovery](Use-Cases#1-amazon-fba--blue-ocean-product-discovery)

## Core Workflow

### 1. Category Assessment
1. `category_name_search` → find node_id
2. `category_report` → Top 100 data (sales, brands, prices, reviews, Amazon share)
3. `category_trend` → 12-month trend (volume ↑ + price stable = healthy)

### 2. Product Discovery
- `product_search` — multi-dimension filtering (price, sales, ratings, date range)
- `potential_product` — ⭐ [Hidden Profit Index](Exclusive-Methodology) (独家), all-category cross-ranking. Sorftime's proprietary recommendation engine — surfaces products with high hidden profit potential that traditional filtering misses
- `similar_product_feature` — common traits across bestsellers

### 3. Competitor Deep-Dive
- `product_detail` → full product profile
- `product_traffic_terms` — which keywords drive traffic, with impression share
- `competitor_product_keywords` — reverse ASIN keyword lookup
- `product_trend` — sales, price, rating history
- `product_reviews` — review content mining (35+ reviews per ASIN)

### 4. Keyword Strategy
- `keyword_detail` / `keyword_extends` / `keyword_search_results` — search volume, competition, related terms
- `keyword_list` — hot keyword rankings
- Build a 4-category keyword pool: core words, long-tail, competitor, seasonal

### 5. Profit Calculation
FBA fee estimation, break-even analysis, return rate sensitivity.

## Parameter Traps

| Tool Group | Marketplace Param |
|------------|------------------|
| Product, Category tools | `amz_site` |
| Keyword tools | `keyword_support_site` |
| `product_customers_say` | `site` ⚠️ (exception) |
