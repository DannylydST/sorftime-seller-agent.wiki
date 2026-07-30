# Shopee Cross-Border Feasibility Analysis

Use `shopee_product_search` with `shop_location` parameter to compare local vs cross-border seller density before entering a market.

## Quick Command

```
Compare local vs cross-border seller count for Shopee MY category 100490 — is cross-border viable?
```

## How It Works

| Parameter | Value | Meaning |
|-----------|-------|---------|
| `shop_location` | `1` | Local sellers (registered within the market country) |
| `shop_location` | `2` | Cross-border sellers (shipping from outside, typically China) |

## Decision Matrix

| Scenario | Verdict |
|----------|---------|
| Cross-border pages > 30% of local | Market validated for cross-border — proceed |
| Cross-border pages < 10% of local | Local-dominated — need overseas warehouse or strong differentiation |
| Cross-border few but high per-seller sales | Few strong players own the segment — analyzable but competitive |

**Verified**: Shopee MY phone case category — 16 local pages vs 7 cross-border pages (44% ratio, viable for cross-border entry).
