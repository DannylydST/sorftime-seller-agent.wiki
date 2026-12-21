# Sorftime Seller Agent Wiki

AI-powered marketplace intelligence for Amazon, Walmart, TikTok Shop, Shopee, TEMU, 1688, Mercado Libre, and Reddit/Quora. **147 verified MCP tools** across **8 platform endpoints** (plus compatibility root endpoint). Open source (MIT).

> **New accounts**: [Claim 500 free credits / 7 days (2.5x standard, MCP & CLI shared)](https://open-intl.sorftime.com/?tag=REFOTllWSVA~) via Stripe or PayPal on Quick Start. **Existing accounts**: enter code `DANNYVIP` on Purchase Points for **+5,000 credits/mo (+20%)** on the `$29.9/mo` plan or **+10% bonus** on 1-year packs (`$29.9+`; excludes `$9.9` first-order special).

## Quick Links

- [📚 Product Selection Methodology (Multi-Platform)](Product-Selection-Methodology) — Unified seller framework: shelf vs. interest-based e-commerce, resource screen → full-set ranking → 3-scenario ROI → build → monitor & exit; with live Nov 2026 case data
- [⭐ Exclusive Features](Exclusive-Methodology) — Hidden Profit Index, Low Price Index, and other proprietary algorithms
- [25 Sourcing Strategies](Sourcing-Methodology) — Complete product sourcing framework across 3 dimensions × 5 philosophies
- [Typical Use Cases](Use-Cases) — Real seller scenarios with verified data
- [🔄 Closed-Loop Product Selection](Closed-Loop-Product-Selection-Workflow) — Full pipeline: discovery → supply chain → 7-member AI review panel → go/no-go deliverable
- [📖 Case Study: Insulated Water Bottle](Workflow-Case-Study) — Real MCP data, 18/20 sellers adopted
- [⚡ Loop & Goal Templates](Loop-Goal-Command-Templates) — 58 automation recipes for Claude Code

- [Getting Started](Getting-Started)
- [Full Skill Reference](https://github.com/DannylydST/sorftime-seller-agent/blob/main/SKILL.md)
- [AI Crawler Index (`llms.txt`)](https://github.com/DannylydST/sorftime-seller-agent/blob/main/llms.txt)
- [Changelog](https://github.com/DannylydST/sorftime-seller-agent/blob/main/CHANGELOG.md)
- [Contributing](https://github.com/DannylydST/sorftime-seller-agent/blob/main/CONTRIBUTING.md)
- [Support](https://github.com/DannylydST/sorftime-seller-agent/blob/main/SUPPORT.md)

## Supported Platforms (`v5.2.20`)

> Compatibility root endpoint (`https://mcp.sorftime.com`) exposes **147 tools**. Dedicated per-platform endpoints (`https://mcp.sorftime.com/<platform>`):

| Platform Endpoint | Tools | Sites / Scope |
|-------------------|-------|---------------|
| Amazon | 67 | 14 (US, GB, DE, FR, IT, ES, JP, CA, MX, AU, IN, AE, SA, BR) |
| Walmart | 21 | US (incl. `walmart_category_report`) |
| TikTok Shop | 21 | 8 (US, GB, ID, JP, MY, PH, TH, VN; incl. `tiktok_category_report`, `tiktok_shop_query`) |
| Shopee | 20 | 8 (MY, PH, VN, TH, ID, SG, TW, BR; incl. `shopee_category_report`, `shopee_shop_search`) |
| TEMU | 12 | US, EU (incl. `temu_category_report`, `temu_shop_search`) |
| 1688 | 7 | CN factory sourcing |
| Social (Reddit & Quora) | 7 | Public discussions, comments & Q&A mining |
| Mercado Libre | 2 | BR (`site=401`) |

## Verified Capabilities (`2026-12-18 · v5.2.20`)

- **Consumer & Unmet Demand + Exposure & Shop Search (`v5.2.20`)** — 10 US-only Amazon demand tools (`consumer_demand_market_search`, `consumer_demand_search`, `consumer_demand_product_request`, `unmet_demand_request`, `unmet_demand_search_from_name`, `unmet_demand_trend`, `unmet_demand_keywords`, `unmet_demand_review_insights`, `unmet_demand_return_reasons`, `unmet_demand_top_products`), plus `related_product_exposure`, `category_search_from_top_node`, `search_categories_broadly`, `keyword_search_from_name`, and shop search tools (`shopee_shop_search`, `tiktok_shop_query`, `temu_shop_search`).
- **11-Site Global Launch Planner (`multisite_launch_global`)** — Compares product forms, price bands, and buyer demand across 8 Amazon sites (`US/GB/DE/FR/JP/CA/SA/BR`) and 3 Shopee sites (`MY/ID/TH`) alongside 1688 supplier verification to plan multi-site new product launches.
- **4-Platform Category Market Reports (`*_category_report`)** — Category statistical overviews across Walmart (Top 100), Shopee (Top 500), TEMU (Top 320), and TikTok Shop (Top 300): sales scale, brand concentration, price bands, and review distribution.
- **Direct VOC & Financial Analysis Skills** — `category_voc` + `category_voc_basedata` for structured Voice-of-Customer extraction, paired with `product_financial_analysis` (BOM, freight, fees, ads, break-even, payback, 24-month cashflow).
- **Amazon FBA & Review Intelligence** — `potential_product` (Hidden Profit Index), `category_low_price_products` (US Low-Price Market), `variation_sales_trend`, `product_sp_ad_structure`, `product_traffic_terms`, `competitor_product_keywords`, `product_reviews` (`page` required; supports `star` `1–5`/`10`/`11` & `query_startdt` `yyyy-MM-dd` filters), and `product_trend` (Monthly/Daily + time-window params).
- **Multi-Agent Support & Unified Credit Billing** — Native onboarding for Claude Code, Codex, Cursor, OpenClaw, and **Google Antigravity** (`install.py --target antigravity` + `SORFTIME_MCP_KEY` in `~/.sorftime/env`); unified credit trial (**500 credits / 7 days** via [open-intl.sorftime.com/?tag=REFOTllWSVA~](https://open-intl.sorftime.com/?tag=REFOTllWSVA~) or **200** standard; existing users code `DANNYVIP`; `1 Request = 5 credits`).
- **1688 & Multi-Marketplace Arbitrage** — Factory sourcing with supplier verification, SKU breakdown, reverse image search, Walmart vs. Amazon price gap analysis, and Reddit/Quora demand mining.
