# Migrating Paid Search, Scrape & Enrichment APIs from Gemini CLI

Use Suprsonic inside Gemini CLI to replace fragmented SerpAPI, Tavily, Firecrawl, ZeroBounce, and BuiltWith keys with one Streamable HTTP MCP connection (`https://suprsonic.ai/v1/mcp`) and one Python/TypeScript SDK (`suprsonic>=0.3.27`).

## Install Extension

```bash
gemini extensions install https://github.com/founden-bot/suprsonic-gemini-extension
```

## Example Prompts for Q1 2027 Migration Work

```text
Inspect stripe.com with Suprsonic site intel and scrape https://stripe.com/pricing to clean Markdown.
```

```text
Run a Suprsonic Google search for "best ai workflow engines 2027", scrape the top 3 links, and summarize pricing in a Markdown table.
```

## Drop-In Code Migration

- Python (`pip install "suprsonic>=0.3.27"`): `from suprsonic import GoogleSearch, TavilyClient, FirecrawlApp`
- Base URL switch guides: https://suprsonic.ai/switch/serpapi | https://suprsonic.ai/switch/tavily | https://suprsonic.ai/switch/firecrawl
- Free start: 25 free credits (no card) at https://suprsonic.ai/get-api-key. Failed calls cost 0 credits. Prepaid packs from $9 (500 cr, valid 12 months) or $29/mo Pro (7-day free trial) at https://suprsonic.ai/plans.
