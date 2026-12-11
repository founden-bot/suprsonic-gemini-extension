# Suprsonic for Gemini CLI

A [Gemini CLI](https://geminicli.com) extension that connects [Suprsonic](https://suprsonic.ai/mcp?utm_source=github&utm_medium=gemini-extension&utm_campaign=readme)'s hosted MCP server: Google search (web, News, Scholar, Shopping, Maps places and reviews) or an AI answer with citations, web scraping to Markdown (fast, JavaScript-rendered or anti-bot), screenshots, research reports, company enrichment, work email finding and verification, phone validation, website tech stack and WHOIS, image generation, text to speech and transcription.

## Install

```bash
gemini extensions install https://github.com/founden-bot/suprsonic-gemini-extension
```

Start Gemini CLI and ask for something that needs the web. The first call opens a Suprsonic sign-in in your browser (OAuth); a new account gets 25 free credits. Calls are charged only when they succeed.

Credits are bought once, with no subscription, and never expire: [$9 for 500](https://suprsonic.ai/get-api-key?buy_pack=starter_500&utm_source=github&utm_medium=gemini-extension&utm_campaign=readme), [$25 for 2,000](https://suprsonic.ai/get-api-key?buy_pack=builder_2000&utm_source=github&utm_medium=gemini-extension&utm_campaign=readme), or a [$25 balance priced per 1,000 calls](https://suprsonic.ai/get-api-key?buy_pack=balance_25&utm_source=github&utm_medium=gemini-extension&utm_campaign=readme).

The server is `https://suprsonic.ai/v1/mcp` (Streamable HTTP). Its tool list and prices: https://suprsonic.ai/llms.txt. Contact: support@suprsonic.ai.

## Usage terms

Suprsonic API calls and outputs may be used inside your own products, apps, agents, and client workflows. Reselling raw API access is not permitted.
