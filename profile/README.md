<p align="center"><img src="banner.svg" alt="CartIQ: open-source tools for commerce AI" width="100%"></p>

**CartIQ is a grounded market-reasoning API for commerce.** It resolves product catalogs across
markets into one graph and answers questions agents and people actually ask about it: what is
this product, who sells it and for how much, how has the price moved, what are the alternatives,
and where is the market thin. Every answer says what it does not know.

These repositories are the open-source tools around it.

## Connect an agent

```bash
# Claude Code, using the stdio MCP server
claude mcp add cartiq -e CARTIQ_API_KEY=your_key -- cartiq-mcp
```

Or point any MCP client that speaks HTTP at `https://serve.cartiq.net/markets/{market}/mcp`
with your key as a bearer token.

## Tools

| Repository | What it is |
|---|---|
| [**mcp**](https://github.com/cartiq-ai/mcp) | MCP server: CartIQ's market tools in Claude, Cursor and any MCP client |
| [**cli**](https://github.com/cartiq-ai/cli) | `cartiq` on the command line: search, offers, price history, market gaps |
| [**sdk-ts**](https://github.com/cartiq-ai/sdk-ts) | TypeScript SDK (`@cartiq/sdk`), zero dependencies, runs anywhere `fetch` does |
| [**sdk-python**](https://github.com/cartiq-ai/sdk-python) | Python SDK (`cartiq`), sync and async |
| [**ui**](https://github.com/cartiq-ai/ui) | Reference commerce search UI in Astro, with a mock mode that runs without a key |
| [**skills**](https://github.com/cartiq-ai/skills) | Agent Skills for product research and market-gap analysis, plus an example agent |
| [**crawler**](https://github.com/cartiq-ai/crawler) | Sitemap-driven e-commerce crawler that extracts product data with small local LLMs |
| [**citation-tracker**](https://github.com/cartiq-ai/citation-tracker) | Track which domains AI answer engines cite for your commerce queries |

Archived for reference: [platform-v1](https://github.com/cartiq-ai/platform-v1),
[voice-cart](https://github.com/cartiq-ai/voice-cart),
[ondc-buyer-flows](https://github.com/cartiq-ai/ondc-buyer-flows),
[hugo-site](https://github.com/cartiq-ai/hugo-site).

## API

Interactive reference: [`openapi.json`](https://serve.cartiq.net/openapi.json). API keys:
[cartiq.net](https://www.cartiq.net). Questions: hello@cartiq.net. Security reports:
security@cartiq.net (see [SECURITY.md](https://github.com/cartiq-ai/.github/blob/main/SECURITY.md)).

All repositories are MIT licensed. Contributions welcome; start with
[CONTRIBUTING.md](https://github.com/cartiq-ai/.github/blob/main/CONTRIBUTING.md).
