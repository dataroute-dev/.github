# DataRoute

**Unified public data API gateway and single-endpoint Streamable HTTP MCP hub.** One Bearer API key (`DATAROUTE_API_KEY`) and one non-expiring USD balance cover 20 live public data routes across Social, Sites, Web Capture, and Search — with HTTP 200-only schema-validated billing.

- 🌐 Website & Console: [dataroute.dev](https://dataroute.dev) · [Pricing](https://dataroute.dev/pricing) · [MCP Hub](https://dataroute.dev/mcp-docs) · [Playground](https://dataroute.dev/playground) · [About](https://dataroute.dev/about)
- 📚 Public Docs & Machine-Readable Specs: [dataroute-dev/docs](https://github.com/dataroute-dev/docs) · [OpenAPI 3.1](https://dataroute.dev/openapi.json) · [llms.txt](https://dataroute.dev/llms.txt) · [llms-full.txt](https://dataroute.dev/llms-full.txt) · [Live Catalog](https://dataroute.dev/v1/catalog)
- 🔌 MCP & Registry Listings: [dataroute-dev/dataroute-mcp](https://github.com/dataroute-dev/dataroute-mcp) (`npx dataroute-mcp`) · Official MCP Registry (`io.github.dataroute-dev/dataroute-mcp@0.1.0`) · [Glama Connector](https://glama.ai/mcp/connectors/io.github.dataroute-dev/dataroute-mcp) · Hosted Endpoint: `https://dataroute.dev/mcp` (4 profiles: flagship, pillar-scoped, route-scoped, discovery)
- 🧩 Automation & Marketplace: [n8n Community Node (`n8n-nodes-dataroute`)](https://github.com/dataroute-dev/n8n-nodes-dataroute) (`npm install n8n-nodes-dataroute`) · [Dify Plugin (`dify-plugin-dataroute`)](https://github.com/dataroute-dev/dify-plugin-dataroute) · [RapidAPI Hub](https://rapidapi.com/qizhengjiang/api/dataroute-public-data-api)
- 📦 Official SDKs (MIT): [Go (`dataroute-go`)](https://github.com/dataroute-dev/dataroute-go) ([pkg.go.dev](https://pkg.go.dev/github.com/dataroute-dev/dataroute-go@v0.1.0)) · [Python (`dataroute-python`)](https://github.com/dataroute-dev/dataroute-python) ([PyPI `dataroute@0.1.0`](https://pypi.org/project/dataroute/) · `pip install dataroute`) · [TypeScript / JS (`dataroute-js`)](https://github.com/dataroute-dev/dataroute-js) (`npm install dataroute`)

## Live Coverage (20 V1 Routes)

- **Social (12):** X / Twitter (tweet, user, timeline, following, search), Reddit (subreddit listings & search, post detail + nested comment tree), YouTube (video metadata + transcript, channel uploads), TikTok (profile, video), Instagram (profile).
- **Sites (2):** Domain DNS / TLS / RDAP infrastructure profile (`site_profile`) and Tranco & Majestic authority ranks (`site_ranks`).
- **Web Capture (4):** Page-to-Markdown (`web_to_markdown`), desktop/mobile screenshot (`web_screenshot`), 4-page site dossier (`web_site_dossier`), and schema-guided JSON extraction (`web_extract`).
- **Search (2):** Regional autocomplete suggestions (`search_suggest`) and Google organic SERP (`search_serp`).

**DataRoute 是面向开发者与 AI Agent 的统一公开数据 API 网关与托管 MCP 枢纽，一把 API Key 覆盖社交、站点情报、网页采集与搜索共 20 条线上公开数据路由，按通过结构校验的 HTTP 200 响应计费，失败请求 $0.00，美元点数永不过期。**

Support: `support@dataroute.dev` · Security: `security@dataroute.dev`

<sub>The DataRoute product source is closed. This organization hosts public specifications, documentation, MCP tooling, workflow integrations, and official client SDKs.</sub>
