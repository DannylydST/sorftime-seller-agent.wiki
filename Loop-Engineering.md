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
/loop 1d 拉取 Shopee MY 100490 Top 20，对比昨日，标新进/掉榜/价格变化>10%
```

### Competitor Price Alert
```
/loop 1d 追踪 Shopee MY 44411123270 日销量和价格，暴跌50%或变价告警
```

### Weekly Store Health Check
```
/loop 7d 检查 Shopee MY 82080415 Top500 商品数和总销量，变化>15%告警
```

### Cross-Platform Arbitrage Scan
```
/loop 7d 扫描 Walmart vs Amazon 价差，新品差距>20%告警
```

## Where Loops Work

| Platform | Category | Product | Shop | Keywords |
|----------|:--------:|:-------:|:----:|:--------:|
| Shopee | ✅ | ✅ | ✅ | ✅ |
| Amazon | ✅ | ✅ | — | ✅ |
| Walmart | ✅ | ✅ | — | ✅ |
