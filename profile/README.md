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
| [**cartiq-mcp**](https://github.com/cartiq-ai/cartiq-mcp) | MCP server: CartIQ's market tools in Claude, Cursor and any MCP client |
| [**cartiq-cli**](https://github.com/cartiq-ai/cartiq-cli) | `cartiq` on the command line: search, offers, price history, market gaps |
| [**cartiq-sdk-ts**](https://github.com/cartiq-ai/cartiq-sdk-ts) | TypeScript SDK (`@cartiq/sdk`), zero dependencies, runs anywhere `fetch` does |
| [**cartiq-sdk-python**](https://github.com/cartiq-ai/cartiq-sdk-python) | Python SDK (`cartiq`), sync and async |
| [**cartiq-ui**](https://github.com/cartiq-ai/cartiq-ui) | Reference commerce search UI in Astro, with a mock mode that runs without a key |
| [**cartiq-skills**](https://github.com/cartiq-ai/cartiq-skills) | Agent Skills for product research and market-gap analysis, plus an example agent |
| [**cartiq-crawler**](https://github.com/cartiq-ai/cartiq-crawler) | Sitemap-driven e-commerce crawler that extracts product data with small local LLMs |
| [**cartiq-citation-tracker**](https://github.com/cartiq-ai/cartiq-citation-tracker) | Track which domains AI answer engines cite for your commerce queries |

## API

Interactive reference: [`openapi.json`](https://serve.cartiq.net/openapi.json). API keys:
[cartiq.net](https://www.cartiq.net). Questions: hello@cartiq.net. Security reports:
security@cartiq.net (see [SECURITY.md](https://github.com/cartiq-ai/.github/blob/main/SECURITY.md)).

All repositories are MIT licensed.

## Contribute

Everything here is open source, and contributions are welcome. Most of it runs offline, with mocks and tests that need no API key.

- **Pick an issue** from the [public roadmap board](https://github.com/orgs/cartiq-ai/projects/1): look for `good first issue`, `help wanted` and `agent-ready`.
- Ask questions and share ideas in [Discussions](https://github.com/orgs/cartiq-ai/discussions).
- Read the [contributing guide](https://github.com/cartiq-ai/.github/blob/main/CONTRIBUTING.md) for how to claim an issue and open a pull request.

### Pick a track

Choose the kind of work you like, then take a `good first issue` in that track:

- **Rust: CLI and MCP server**: [cartiq-cli and cartiq-mcp](https://github.com/search?q=repo%3Acartiq-ai%2Fcartiq-cli+repo%3Acartiq-ai%2Fcartiq-mcp+is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22&type=issues)
- **SDKs: TypeScript and Python**: [cartiq-sdk-ts and cartiq-sdk-python](https://github.com/search?q=repo%3Acartiq-ai%2Fcartiq-sdk-ts+repo%3Acartiq-ai%2Fcartiq-sdk-python+is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22&type=issues)
- **Web UI and data tools**: [cartiq-ui, cartiq-crawler and cartiq-citation-tracker](https://github.com/search?q=repo%3Acartiq-ai%2Fcartiq-ui+repo%3Acartiq-ai%2Fcartiq-crawler+repo%3Acartiq-ai%2Fcartiq-citation-tracker+is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22&type=issues)
- **Agent Skills**: [cartiq-skills](https://github.com/search?q=repo%3Acartiq-ai%2Fcartiq-skills+is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22&type=issues)
- **No code: curated lists**: add a project you know to one of our awesome lists: [list issues](https://github.com/search?q=repo%3Acartiq-ai%2Fawesome-ecommerce-search+repo%3Acartiq-ai%2Fawesome-price-tracking+repo%3Acartiq-ai%2Fawesome-product-data+is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22&type=issues)

### Finished one? Try a second project

The tools sit on the same API, so your first project gives you a head start on the next:

- **cartiq-mcp → cartiq-skills**: the skills and the example agent run on top of the CartIQ MCP server, local `cartiq-mcp` or hosted.
- **cartiq-sdk-ts ↔ cartiq-sdk-python**: the same API in two languages; a fix in one often needs the same change in the other.
- **cartiq-cli ↔ cartiq-mcp**: both are Rust clients of the same market API.

[`integration` issues](https://github.com/search?q=org%3Acartiq-ai+is%3Aissue+is%3Aopen+label%3Aintegration&type=issues) connect a project to an agent framework or tool. Once you have a merged pull request, you can add yourself to **[CartIQ talent](https://github.com/cartiq-ai/talent)**, which links your merged work. Tips on making your work count: **[STANDING-OUT.md](https://github.com/cartiq-ai/.github/blob/main/STANDING-OUT.md)**.

## Contributors

<!-- contributors:start -->

<p align="left">
<a href="https://github.com/AhmadBilalDSA"><img src="https://github.com/AhmadBilalDSA.png?size=96" width="48" height="48" alt="AhmadBilalDSA" title="AhmadBilalDSA"></a>
<a href="https://github.com/atirupati7"><img src="https://github.com/atirupati7.png?size=96" width="48" height="48" alt="atirupati7" title="atirupati7"></a>
<a href="https://github.com/volkan-creator"><img src="https://github.com/volkan-creator.png?size=96" width="48" height="48" alt="volkan-creator" title="volkan-creator"></a>
<a href="https://github.com/Mahdere2"><img src="https://github.com/Mahdere2.png?size=96" width="48" height="48" alt="Mahdere2" title="Mahdere2"></a>
<a href="https://github.com/sapeyasapeya-create"><img src="https://github.com/sapeyasapeya-create.png?size=96" width="48" height="48" alt="sapeyasapeya-create" title="sapeyasapeya-create"></a>
<a href="https://github.com/techkayacodes"><img src="https://github.com/techkayacodes.png?size=96" width="48" height="48" alt="techkayacodes" title="techkayacodes"></a>
<a href="https://github.com/Pybsama"><img src="https://github.com/Pybsama.png?size=96" width="48" height="48" alt="Pybsama" title="Pybsama"></a>
<a href="https://github.com/jayc525"><img src="https://github.com/jayc525.png?size=96" width="48" height="48" alt="jayc525" title="jayc525"></a>
<a href="https://github.com/Ayush-Khemani"><img src="https://github.com/Ayush-Khemani.png?size=96" width="48" height="48" alt="Ayush-Khemani" title="Ayush-Khemani"></a>
<a href="https://github.com/vdimarco"><img src="https://github.com/vdimarco.png?size=96" width="48" height="48" alt="vdimarco" title="vdimarco"></a>
<a href="https://github.com/Atarayo0"><img src="https://github.com/Atarayo0.png?size=96" width="48" height="48" alt="Atarayo0" title="Atarayo0"></a>
<a href="https://github.com/NehaShekhawat30"><img src="https://github.com/NehaShekhawat30.png?size=96" width="48" height="48" alt="NehaShekhawat30" title="NehaShekhawat30"></a>
<a href="https://github.com/MinaEwedaa"><img src="https://github.com/MinaEwedaa.png?size=96" width="48" height="48" alt="MinaEwedaa" title="MinaEwedaa"></a>
<a href="https://github.com/yehia-official"><img src="https://github.com/yehia-official.png?size=96" width="48" height="48" alt="yehia-official" title="yehia-official"></a>
<a href="https://github.com/gravion-ux"><img src="https://github.com/gravion-ux.png?size=96" width="48" height="48" alt="gravion-ux" title="gravion-ux"></a>
<a href="https://github.com/Dimpi79"><img src="https://github.com/Dimpi79.png?size=96" width="48" height="48" alt="Dimpi79" title="Dimpi79"></a>
<a href="https://github.com/ayushdwivedi-stack"><img src="https://github.com/ayushdwivedi-stack.png?size=96" width="48" height="48" alt="ayushdwivedi-stack" title="ayushdwivedi-stack"></a>
<a href="https://github.com/Song-d-s"><img src="https://github.com/Song-d-s.png?size=96" width="48" height="48" alt="Song-d-s" title="Song-d-s"></a>
<a href="https://github.com/ShashankS1011"><img src="https://github.com/ShashankS1011.png?size=96" width="48" height="48" alt="ShashankS1011" title="ShashankS1011"></a>
<a href="https://github.com/Dani-Google"><img src="https://github.com/Dani-Google.png?size=96" width="48" height="48" alt="Dani-Google" title="Dani-Google"></a>
<a href="https://github.com/supriya150207"><img src="https://github.com/supriya150207.png?size=96" width="48" height="48" alt="supriya150207" title="supriya150207"></a>
<a href="https://github.com/himanshursingh21-cloud"><img src="https://github.com/himanshursingh21-cloud.png?size=96" width="48" height="48" alt="himanshursingh21-cloud" title="himanshursingh21-cloud"></a>
<a href="https://github.com/blazze-dev"><img src="https://github.com/blazze-dev.png?size=96" width="48" height="48" alt="blazze-dev" title="blazze-dev"></a>
</p>

Thank you to everyone who has contributed code, issues and ideas. Want to see your face here? Start with a [good first issue](https://github.com/orgs/cartiq-ai/projects/1) or say hello in [Discussions](https://github.com/orgs/cartiq-ai/discussions).

<!-- contributors:end -->
