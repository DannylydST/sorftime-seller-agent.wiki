# Troubleshooting

## Common Issues

### "SORFTIME_MCP_KEY not set"
Run `python3 scripts/install.py` or set the env variable manually.

### Tool returns "No relevant data"
1. Check parameter names first — same concept uses different names across tools
2. Try a different site, node_id, or ASIN
3. Some tools have limited data coverage (e.g., `category_report_from_history`, `category_keywords`)

### Windows / Antigravity terminal exit `0xC0000142` or stale schema
- Update to latest `main` / `channel` branch (`--one-shot` path does not import `mcp` directly).
- If `python` or Sorftime subprocesses exit silently with `0xC0000142` in the Windows Google Antigravity terminal, set `"enableTerminalSandbox": false` in `~/.gemini/config/config.json`.
- Note: Use your **MCP Key** (`SORFTIME_MCP_KEY`) for MCP servers; the npm `sorftime-cli` expects an **Account-SK** instead.

### "Schema is X days old" / live endpoint verification
Run `python3 scripts/probe_endpoints.py` and `python3 scripts/audit_static_schemas.py` (or `python3 scripts/sync_manager.py full`) to verify and sync live tool schemas against the MCP server.

### Behavior-required site parameters
Even when a parameter is marked optional in JSON schema, the following endpoints reject calls unless the site code is provided:
- `category_products`, `category_voc_basedata` → `amz_site`
- `keyword_list`, `keyword_list_from_history`, `category_keywords` → `keyword_support_site`
- `shopee_category_report` → `shopee_site` (VN/ID/SG/TH/MY/TW/PH/BR)
- `temu_product_search`, `product_financial_analysis` → `site`
- `product_reviews` → `page` (100 reviews per page)

### Trend tools return weird array format
Shopee trend tools + Walmart trend/variation tools return `[date, val, date, val...]` flat arrays. Parse with: `pairs = list(zip(data[::2], data[1::2]))`

### Keyword favorite tools return raw arrays
`shopee_get_favorite_keyword_dict` → `["dict_name", ...]`, `shopee_get_favorite_keyword` → `["keyword", ...]`. These don't use the standard `{doc, data}` wrapper.

### Parameter name mismatch
| You're calling | With this param | But this tool needs |
|---------------|----------------|-------------------|
| Amazon keyword tools | `amz_site` | `keyword_support_site` |
| `product_customers_say` | `amz_site` | `site` |
| `similar_product_feature` | `asin` | `product_name` |
| Shopee keyword tools | `search_name` | `keyword` |

## Getting Help

- [Open an Issue](https://github.com/DannylydST/sorftime-seller-agent/issues)
- Email: service@sorftime.com
- [Full Skill Reference](https://github.com/DannylydST/sorftime-seller-agent/blob/main/SKILL.md)
