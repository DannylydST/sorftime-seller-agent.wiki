# Loop Engineering — Automated Monitoring

Set up recurring monitoring so your AI agent watches markets while you sleep.

## Loop Types in Sorftime Seller Agent

| Type | Use Case | Example |
|------|----------|---------|
| Daily | Top 20 scan, price alerts | `/loop 1d` monitor Shopee MY 100490 ranking changes |
| Weekly | Hot keyword tracking, store health | `/loop 7d` compare keyword rankings, flag new entries |
| Monthly | Seasonality prep, trend review | `/loop 30d` update peak season forecast |

## Recommended Loop Setups

### Shopee Category Monitoring
```
/loop 1d Pull Shopee MY 100490 Top 20 — flag new entries, exits, and >10% price changes vs yesterday
```

### Competitor Price Alert
```
/loop 1d Track Shopee MY 44411123270 daily sales & price — alert if sales drop >50% or price changes
```

### Weekly Store Health Check
```
/loop 7d Check Shopee MY 82080415 Top500 count & total sales — alert if >15% change vs last week
```

### Cross-Platform Arbitrage Scan
```
/loop 7d Scan Walmart vs Amazon price gaps — alert if new product gap exceeds 20%
```

### Keyword Trend Watch
```
/loop 7d Pull Shopee MY hot keyword Top 20 — flag new entries and rank jumps >5 positions
```

## Where Loops Work

| Platform | Category | Product | Shop | Keywords |
|----------|:--------:|:-------:|:----:|:--------:|
| Shopee | ✅ | ✅ | ✅ | ✅ |
| Amazon | ✅ | ✅ | — | ✅ |
| Walmart | ✅ | ✅ | — | ✅ |
