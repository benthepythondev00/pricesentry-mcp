# PriceSentry MCP Server: Competitor Price, Stock-Out and MAP Monitor

PriceSentry MCP is a hosted Streamable HTTP MCP server for read-only competitor price, stock-out and MAP monitoring. AI clients such as Claude, Cursor, VS Code, Windsurf, Codex and Goose connect to one JSON-RPC 2.0 endpoint to check public product URLs, list tracked competitor SKUs, read price history, review MAP price-floor exceptions and inspect run health.

- Endpoint: `https://pricesentry.listingrail.com/mcp/rpc` (Streamable HTTP, JSON-RPC 2.0)
- Authentication: `Authorization: Bearer <PriceSentry API key>`
- Tools: `check_urls`, `list_tracked_items`, `get_price_history`, `list_map_exceptions`, `get_run_health`
- Setup guide for 11 MCP clients: [pricesentry.listingrail.com/mcp](https://pricesentry.listingrail.com/mcp)
- Live product and free 5-URL checker: [pricesentry.listingrail.com](https://pricesentry.listingrail.com)
- OpenAPI 3.1: [pricesentry.listingrail.com/openapi.json](https://pricesentry.listingrail.com/openapi.json) (22 REST paths)
- Official MCP Registry: `com.listingrail.pricesentry/pricesentry` version `1.0.0`
- MCP client config: [mcp.json](mcp.json); registry manifest: [server.json](server.json)

## Connect

Add the server to Claude Desktop, Cursor, VS Code, Windsurf, Cline, Continue, Zed, JetBrains, Goose or another Streamable HTTP MCP client. Keep your PriceSentry API key private.

```json
{
  "mcpServers": {
    "pricesentry": {
      "url": "https://pricesentry.listingrail.com/mcp/rpc",
      "headers": {
        "Authorization": "Bearer YOUR_PRICESENTRY_API_KEY"
      }
    }
  }
}
```

Claude Code CLI:

```bash
claude mcp add --transport http pricesentry https://pricesentry.listingrail.com/mcp/rpc \
  --header "Authorization: Bearer YOUR_PRICESENTRY_API_KEY"
```

Get a workspace API key from the PriceSentry workspace after the 14-day no-card trial starts. Requests without a key receive HTTP 401 with `{"error":{"code":"unauthorized","message":"Authentication required"}}`. The tool catalog at `GET https://pricesentry.listingrail.com/mcp/tools` answers without a key, and the free REST checker `POST https://pricesentry.listingrail.com/api/check` checks up to 5 public product URLs with no account or card.

## Tools

| Tool | What it returns | Input limits |
| --- | --- | --- |
| `check_urls` | Checks up to 5 public competitor product URLs right now, Shopify JSON first with HTML fallback. Returns advertised price, currency, `stock_state` (`in_stock`, `sold_out`, `unknown`), variant, observation timestamp and whether checkout-only discounts are excluded. | `urls`: 1 to 5 public product URLs |
| `list_tracked_items` | Lists tracked competitor SKUs and variants for the authenticated account with last good price, stock state and health status. | `status`: `all` (default), `active`, `paused_mismatch`, `paused_broken` |
| `get_price_history` | Returns historical price, stock-state and MAP observations for one item or recent observations across the account. | `item_id` (optional), `limit` 1 to 200 (default 50) |
| `list_map_exceptions` | Returns confirmed in-stock MAP price-floor exceptions flagged for human review. It is read-only and never changes prices. | `limit` 1 to 200 (default 50) |
| `get_run_health` | Returns the per-run monitoring health summary with failing URLs grouped by domain and last good observations kept separate. | No arguments |

Example JSON-RPC call:

```bash
curl -s -X POST https://pricesentry.listingrail.com/mcp/rpc \
  -H "Authorization: Bearer YOUR_PRICESENTRY_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"check_urls","arguments":{"urls":["https://example-store.myshopify.com/products/espresso-grinder?variant=401001"]}}}'
```

`tools/list` discovers the five tool schemas. Every tool is read-only: nothing edits merchant prices, stock or MAP floors.

## Pricing (checked 19 Dec 2026)

| Plan | Monthly | Annual (10x monthly, 2 months free) | Billable SKUs | Checks | Price history |
| --- | --- | --- | --- | --- | --- |
| Starter | $49/month | $490/year | 500 | 4 per day | 90 days |
| Growth | $129/month | $1,290/year | 2,500 | 4 per day | 365 days |
| Scale | $249/month | $2,490/year | 10,000 | 4 per day | 730 days |

Every plan includes 4 scheduled checks per day, instant email, Slack and HMAC-signed webhook alerts, MAP price-floor flags for human review, CSV/Sheets/JSON export, failed-delivery replay and REST + MCP API access at $0 API surcharge. Every account starts with a 14-day no-card trial. The free checker handles 5 public product URLs with no account and no card. Live plan data: [pricesentry.listingrail.com/api/plans](https://pricesentry.listingrail.com/api/plans).

## Read-only monitoring behavior

PriceSentry checks merchant-supplied public competitor URLs four times a day and stores the advertised price, currency, matched SKU or variant, stock state and observation time. A failed fetch never becomes a sold-out alert or a false price change. Variant mismatches pause the item for remap instead of guessing, broken URLs are grouped by domain, the last good observation stays separate from the failed run, and a failed webhook delivery can be replayed once by observation ID. PriceSentry never edits merchant prices or inventory.

## REST API

Send the workspace key as `Authorization: Bearer <key>` or `X-API-Key: <key>`. The free checker needs no key.

| Endpoint | Purpose |
| --- | --- |
| `GET /health` | Service health (`{"ok":true,"service":"pricesentry","version":"0.1.0"}`) |
| `GET /api/plans` | Live plan limits, prices, trial days and `api_surcharge_pct` |
| `POST /api/check` | Keyless free check for 1 to 5 public product URLs |
| `GET /mcp/tools` | Keyless catalog of the five MCP tool schemas |
| `GET /openapi.json` | Sanitized OpenAPI 3.1 specification with 22 paths |
| `GET /api/items`, `POST /api/items` | Read or add tracked competitor SKUs |
| `GET /api/observations` | Price, stock and MAP observation history |
| `GET /api/map-exceptions` | Confirmed in-stock MAP price-floor exceptions |
| `GET /api/health-summary` | Run health summary and failing domains |
| `POST /api/runs/trigger` | Trigger a monitoring run |
| `GET /api/export.json`, `GET /api/export.csv` | JSON, CSV and Sheets exports |

The zero-dependency Python client, observation JSON Schema and sample rows live in [benthepythondev00/pricesentry-starter](https://github.com/benthepythondev00/pricesentry-starter).

## How it compares (list prices checked 19 Dec 2026)

- [Prisync](https://prisync.com/compare-plans/): Professional $99/month up to 100 products, Premium $199/month up to 1,000 products, Platinum $399/month up to 5,000 products. API access is charged an extra 20% on top of the monthly subscription, and MAP monitoring appears on Platinum. PriceSentry Starter is $49/month for 500 SKUs with REST and MCP API included at $0 surcharge and MAP flags on every plan.
- [PriceMole](https://apps.shopify.com/pricemole): Starter $99/month (100 products), Professional $249/month (1,000 products), Business $499/month (5,000 products, API access); 4.9 rating from 34 Shopify reviews. PriceSentry is $49/month for 500 SKUs with API and MCP on every plan, and it stays read-only instead of repricing.
- [Pricefy](https://www.pricefy.io/pricing): Free $0 up to 50 SKUs, Starter $49/month (100 SKUs), Pro $99/month (2,000 SKUs), Business $189/month (15,000 SKUs), Enterprise $499/month (25,000 SKUs, MAP/MSRP monitoring); 4.4 rating from 68 Shopify reviews. PriceSentry includes 500 SKUs and MAP flags at $49/month with API access included.
- [Pricewick](https://pricewick.cybermaxtools.com/): Free 5 products, Seller $9.99/month (50 products, every 12 hours), Pro $29.99/month (200 products, about every 6 hours, price lookup API 1,000 calls a day). Alerts arrive by webhook and RSS/JSON; email alerts are not available yet. PriceSentry adds email alerts, 500 SKUs at $49/month, a 14-day no-card trial and a hosted MCP server.

Dated comparisons: [vs Prisync](https://pricesentry.listingrail.com/compare/prisync), [vs PriceMole](https://pricesentry.listingrail.com/compare/pricemole), [vs Price2Spy](https://pricesentry.listingrail.com/compare/price2spy), [vs Pricefy](https://pricesentry.listingrail.com/compare/pricefy), [vs PriceKit](https://pricesentry.listingrail.com/compare/pricekit), [vs PriceOtus](https://pricesentry.listingrail.com/compare/priceotus). PriceSentry is an independent product and is not affiliated with any listed competitor.

## FAQ

### What is PriceSentry MCP?
PriceSentry MCP is a hosted Streamable HTTP MCP server at `https://pricesentry.listingrail.com/mcp/rpc` for read-only competitor price, stock-out and MAP monitoring. It speaks JSON-RPC 2.0 and exposes 5 read-only tools.

### What tools does the PriceSentry MCP server expose?
`check_urls`, `list_tracked_items`, `get_price_history`, `list_map_exceptions` and `get_run_health`. `GET https://pricesentry.listingrail.com/mcp/tools` returns the full tool schemas without a key.

### Does PriceSentry MCP need an API key?
Yes. Send `Authorization: Bearer <PriceSentry API key>` on `/mcp/rpc`. A workspace key comes with the 14-day no-card trial. For a keyless check, use the REST free checker `POST https://pricesentry.listingrail.com/api/check` with up to 5 public product URLs.

### How much does PriceSentry cost?
Starter is $49/month for 500 billable SKUs, Growth is $129/month for 2,500 SKUs and Scale is $249/month for 10,000 SKUs. Annual billing is 10x monthly ($490, $1,290 and $2,490). Every plan includes 4 checks per day, alert delivery by email, Slack and signed webhook, MAP flags, and REST + MCP API access with $0 API surcharge.

### How is PriceSentry different from Prisync, PriceMole and Pricefy?
PriceSentry is read-only and never changes merchant prices or stock. It includes REST and MCP API access on the $49/month Starter plan and flags MAP price-floor exceptions for human review on every plan. Prisync adds a 20% API surcharge and puts MAP on its $399 Platinum plan; PriceMole lists API access on its $499 Business plan; Pricefy's paid Starter plan is $49/month for 100 SKUs, while its free plan covers 50 SKUs.

## Verified listings and links

- Official MCP Registry: `com.listingrail.pricesentry/pricesentry` version 1.0.0, remote `https://pricesentry.listingrail.com/mcp/rpc`
- MCPize: [mcpize.com/mcp/pricesentry-competitor-price-alerts](https://mcpize.com/mcp/pricesentry-competitor-price-alerts)
- Glama connector: [glama.ai/mcp/connectors/com.listingrail.pricesentry/pricesentry](https://glama.ai/mcp/connectors/com.listingrail.pricesentry/pricesentry)
- Starter client and schema: [github.com/benthepythondev00/pricesentry-starter](https://github.com/benthepythondev00/pricesentry-starter)
- Privacy policy: [pricesentry.listingrail.com/privacy](https://pricesentry.listingrail.com/privacy)
- Terms of service: [pricesentry.listingrail.com/terms](https://pricesentry.listingrail.com/terms)

## License

MIT. See [LICENSE](LICENSE).
