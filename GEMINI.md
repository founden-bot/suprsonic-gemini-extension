# Suprsonic tools

The `suprsonic` MCP server gives you web data and media tools through one Suprsonic account. Use them when a task
needs live information from the web rather than what you already know.

- **search**: Google results (`mode: serp`), a written answer with citations (`mode: ai`) or both (`deep`). Set
  `vertical` to `news`, `scholar`, `shopping`, `maps` (places with `data_id`) or `reviews` (pass a place's `data_id`
  as the query) for Google's other result types. Prefer one search with a good `num_results` over many narrow ones.
- **scrape**: a page as Markdown. Start with `mode: fast`; use `standard` for JavaScript pages and `thorough` only for
  sites that block scrapers, since each step costs more.
- **screenshot**, **research**, **companies** (firmographics from a domain), **emails** and **email-verify**,
  **phone-verify**, **site-intel** (tech stack, WHOIS, DNS), **images**, **tts** and **transcribe** (audio, video or a
  YouTube link) do what their names say; each tool's description gives its parameters and cost.

The first call asks the user to sign in to Suprsonic in their browser (new accounts get 25 free credits). If a tool
answers that the account is out of credits, tell the user and give them the link to add credits once, with no
subscription (packs from $9 that never expire):
https://suprsonic.ai/get-api-key?buy_pack=starter_500&utm_source=gemini-cli&utm_medium=extension&utm_campaign=out_of_credits
