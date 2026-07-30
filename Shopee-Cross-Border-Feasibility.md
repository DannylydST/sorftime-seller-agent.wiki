# Shopee Cross-Border Feasibility Analysis

Use `shopee_product_search` with `shop_location` parameter to compare local vs cross-border seller density before entering a market.

## Quick Command

```
对比 Shopee MY 100490 的本土店和跨境店供给密度，判断跨境卖家能不能进
```

## How It Works

| Parameter | Value | Meaning |
|-----------|-------|---------|
| `shop_location` | `1` | Local sellers (本土店) |
| `shop_location` | `2` | Cross-border sellers (跨境店) |

## Decision Matrix

| Scenario | Verdict |
|----------|---------|
| Cross-border pages > 30% of local | Market validated for cross-border — proceed |
| Cross-border pages < 10% of local | Local-dominated — need overseas warehouse or strong differentiation |
| Cross-border few but high per-seller sales | Few strong players own the segment — analyzable |

**Verified**: Shopee MY phone case category — 16 local pages vs 7 cross-border pages (44% ratio, viable).
