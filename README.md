# Empire Sentinel MCP client examples

Uptime monitoring that starts free with your first URL: up to 50 monitors per account checked every 2 minutes. Pro $9 a month.

This repository holds small, working examples for the hosted **Empire Sentinel** MCP server. It is maintained by Elite AI Empire. The server itself is hosted; nothing here runs it.

- Product: https://cloud.eliteaiempire.com/monitoring/
- MCP endpoint (streamable HTTP): `https://status.eliteaiempire.com/mcp`
- OpenAPI: https://cloud.eliteaiempire.com/monitoring/openapi.json
- Pricing, machine readable: https://cloud.eliteaiempire.com/monitoring/pricing.json
- Discovery file: https://cloud.eliteaiempire.com/monitoring/.well-known/mcp.json

## Tools

| Tool | What it does |
|---|---|
| `get_company_info` | Who runs Empire Sentinel and how to reach them. |
| `list_pricing` | Live plans and prices (same data as the pricing page). |
| `get_checkout_link` | Create a Stripe Checkout link for a plan. The session is left unpaid until a person pays. |
| `search_site` | Keyword search over the public pages. |

## Try it

```bash
bash examples/initialize.sh
python3 examples/client.py
```

`examples/client.py` uses only the Python standard library. It sends `initialize` and `tools/list` and prints the result. No key is needed for the public read tools. Tools that need an account say so in their description.

## Registry

Listed in the official MCP registry. Server manifest: `server.json`.

## Licence

MIT. See `LICENSE`.
