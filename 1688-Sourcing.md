# 1688 Factory Sourcing

5 MCP tools for finding Chinese suppliers, comparing prices, and validating quality.

## Toolchain

| Tool | What It Does |
|------|-------------|
| `ali1688_similar_product` | Search by keyword → 100 results with price/product_id/store/30d sales |
| `ali1688_product_search` | Multi-dimension filter: supplier type, repurchase rate, service score, rights |
| `ali1688_product_request` | Product detail: price, MOQ, supplier info (16 fields) |
| `ali1688_product_variations` | SKU breakdown: price, stock, weight, dimensions per variant |
| `ali1688_product_search_from_image` | Reverse image search — find same/similar products by photo |

## Supplier Quality Filters

```bash
supplier_type: 1          # 实力商家 (verified merchant)
supplier_type: 2          # 超级工厂 (super factory)
supplier_member_type: 1   # 深度认证 (deep verified)
rights: "1,2,3"           # 7天无理由 + 运费险 + 48小时发货
repurchase_rate_min: 0.3  # 复购率 > 30%
service_score_min: 4.5    # 服务评分 > 4.5
cumulative_sale_count_min: 500
recent_30_day_sale_min: 50
```

## Verified

- Phone case search: 100 results, ¥0.12-25
- SKU detail: 83 variants with exact stock, weight, dimensions
- Image search: working — matched products by uploaded photo
