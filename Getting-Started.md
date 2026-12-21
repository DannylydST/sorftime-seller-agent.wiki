# Getting Started

Install Sorftime Seller Agent and run your first marketplace query in under 3 minutes.

## Prerequisites

- Python 3.10+
- A [Sorftime account](https://open-intl.sorftime.com/?tag=REFOTllWSVA~) (**500-credit / 7-day** free trial via Stripe or PayPal, shared across MCP, CLI, and API; existing users enter code **`DANNYVIP`** on Purchase Points for `+20%` monthly on `$29.9/mo` or `+10%` on 1-year packs `$29.9+`, excluding `$9.9` first-order special)
- Any MCP-compatible AI agent (Claude Code, Codex, Cursor, **Google Antigravity**, OpenClaw)

## Installation

```bash
git clone https://github.com/DannylydST/sorftime-seller-agent.git
cd sorftime-seller-agent
python3 scripts/install.py          # or: python3 scripts/install.py --target antigravity
python3 scripts/probe_endpoints.py  # live MCP handshake across all 9 endpoints + credit check
python3 scripts/healthcheck.py
```

For **Google Antigravity**, `install.py --target antigravity` safely merges Sorftime into `~/.gemini/config/mcp_config.json` (with automatic `.bak` backup and strict `"url"` field formatting) and prints the equivalent `agy mcp add` command. Note: an MCP Key (`SORFTIME_MCP_KEY`) is for MCP endpoints; CLI users need an **Account-SK**.

## Your First Query

Pick your platform and ask your AI agent:

**Amazon**: "Find blue ocean products in yoga mats on Amazon US for a beginner seller"

**Shopee**: "Find phone case categories on Shopee Malaysia"

**Multi-marketplace**: "Compare yoga mat prices between Amazon US and Walmart US"

## What's Next

- [Shopee Overview](Shopee-Overview) — Southeast Asia's biggest marketplace
- [Amazon Overview](Amazon-Overview) — Full FBA toolchain
- [Typical Use Cases](Use-Cases) — 8 real seller scenarios
- [Troubleshooting](Troubleshooting) — Common issues and fixes
