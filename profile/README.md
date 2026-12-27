# DataRoute — Unified Public Data API & MCP Gateway

One API key (`DATAROUTE_API_KEY`) to route across public social, domain intelligence, web capture, and search data via REST (`/v1/*`) and Streamable HTTP MCP (`/mcp`).

> Product source code stays private. This GitHub organization hosts public specifications, OpenAPI contracts, machine-readable discovery artifacts, and developer documentation.

## Highlights

- **Unified REST API (`/v1/*`):** Normalized JSON envelope (`ok`, `request_id`, `route`, `data`, `provenance`, `billing`) covering Social (X, Reddit, YouTube), Sites (domain DNS/TLS/RDAP profile & authority ranks), Web Capture (URL-to-Markdown, screenshots, bounded dossiers), and Search autocomplete, plus free `/v1/catalog`, `/v1/account`, and `/v1/requests/{id}` endpoints and authenticated `/v1/web/artifacts/{sha256}` downloads.
- **Streamable HTTP MCP (`/mcp`):** JSON-RPC 2.0 at `https://dataroute.dev/mcp` with 4 mount profiles:
  - Default flagship: `https://dataroute.dev/mcp`
  - Pillar filter: `https://dataroute.dev/mcp?pillars=social,web` (`social`, `sites`, `web`, `search`)
  - Explicit routes: `https://dataroute.dev/mcp?routes=<id1>,<id2>` (up to 20 live routes)
  - Discovery mode: `https://dataroute.dev/mcp?profile=discover` (`catalog_search`, `catalog_describe`, `route_call`, `account_balance`)
- **Schema-Validated HTTP 200-Only Billing:** Non-expiring face-value prepaid USD credit packs (`$10 / $25 / $50 / $100 / $250`, `$1.00` paid = `$1.00` balance). Only schema-validated HTTP 200 responses deduct micro-USD credits; all 4xx/5xx or schema validation failures settle at `$0.00`. Supports `Idempotency-Key` replay protection and `X-Freshness-Mode` cache controls (`prefer_cache`, `refresh`, `cache_only`).

## Explore

- **Official Site & Console:** [https://dataroute.dev](https://dataroute.dev)
- **Pricing & Credit Packs:** [https://dataroute.dev/pricing](https://dataroute.dev/pricing)
- **MCP Hub & Client Setup:** [https://dataroute.dev/mcp-docs](https://dataroute.dev/mcp-docs)
- **Interactive Playground:** [https://dataroute.dev/playground](https://dataroute.dev/playground)
- **About & Policies:** [https://dataroute.dev/about](https://dataroute.dev/about)
- **OpenAPI 3.1.0 Spec:** [https://dataroute.dev/openapi.json](https://dataroute.dev/openapi.json)
- **LLM Index (`llms.txt`):** [https://dataroute.dev/llms.txt](https://dataroute.dev/llms.txt)
- **Extended Reference (`llms-full.txt`):** [https://dataroute.dev/llms-full.txt](https://dataroute.dev/llms-full.txt)
- **Live JSON Catalog:** [https://dataroute.dev/v1/catalog](https://dataroute.dev/v1/catalog)
- **Public Specs Repository:** [https://github.com/dataroute-dev/docs](https://github.com/dataroute-dev/docs)

## Scope & Contact

DataRoute serves strictly publicly accessible internet data across Social, Sites, Web Capture, and Search.

Support: `support@dataroute.dev` · Security: `security@dataroute.dev`
