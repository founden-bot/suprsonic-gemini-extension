# Suprsonic for Gemini CLI

A [Gemini CLI](https://geminicli.com) extension that connects [Suprsonic](https://suprsonic.ai/mcp?utm_source=github&utm_medium=gemini-extension&utm_campaign=readme)'s hosted MCP server (28 live tools): Google search (web, News, Scholar, Shopping, Maps places and reviews) or an AI answer with citations, web scraping to Markdown (fast, JavaScript-rendered or anti-bot), screenshots, research reports, company enrichment, work email finding and verification, website tech stack and WHOIS, video download and frame-accurate clip cutting (YouTube, TikTok no watermark, Instagram Reels, Facebook, X), video ad creative breakdowns, timestamped video watching, SRT/VTT subtitle generation, image generation, text to speech, and transcription.

## Install

```bash
gemini extensions install https://github.com/founden-bot/suprsonic-gemini-extension
```

## Try a public link before signing in to Suprsonic

Start Gemini CLI and paste a command below. Replace the URL and question with your own. The command asks Gemini to send the public URL to Suprsonic as a free preview. The content of the page or the published captions comes back to Gemini. Keep private or signed links out of the request.

```text
/suprsonic:read https://docs.python.org/3/library/itertools.html What does pairwise return for a one-item list?
/suprsonic:captions https://www.youtube.com/watch?v=jNQXAC9IVRw Where does the speaker mention elephants?
```

Check the source link or timestamp in the answer. The first command reads static HTML. The second reads available YouTube or TikTok captions. Neither command authorizes a paid fallback. These previews need permission to send HTTPS requests. Your usual Gemini usage still applies.

For a CSV or list of links, preview the first [web page](https://suprsonic.ai/batch?workflow=web-scrape&utm_source=gemini-cli&utm_medium=readme) or [video](https://suprsonic.ai/batch?workflow=video-transcripts&utm_source=gemini-cli&utm_medium=readme) and check the estimate before running the batch.

## Authenticated tools

Suprsonic's hosted MCP tools use browser sign-in. New accounts get 25 free credits. Successful calls consume credits and failed calls cost zero.

## Working examples (first call in 1 minute)

After installing, start `gemini` and run any prompt below (more in [`examples/prompts.md`](examples/prompts.md)):

### 1. Live Google search + Markdown scrape
```text
Use Suprsonic search to find the latest Python 3.13 release notes on docs.python.org, then scrape the top page to Markdown and list the headline changes.
```

### 2. Google Maps places and reviews
```text
Use Suprsonic Google Maps search to list 10 specialty coffee roasters in Amsterdam with ratings and websites, then fetch reviews for the top result.
```

### 3. Audio / YouTube transcription and voice synthesis
```text
Use Suprsonic transcribe on https://www.youtube.com/watch?v=jNQXAC9IVRw with speaker labels, then summarize it in two sentences and generate an MP3 voiceover with Suprsonic tts.
```

### 4. Company enrichment, email verification, and image generation
```text
Use Suprsonic to enrich stripe.com, verify press@stripe.com, and generate a 16:9 clean editorial illustration of an API router.
```

### 5. Video ad breakdown, frame-accurate clip cutting, and SRT subtitles
```text
Use Suprsonic ad-breakdown on this TikTok ad URL to extract its 3-second hook, spoken script, CTA, and scene storyboard, then cut a 0:05 to 0:25 MP4 highlight clip with video-download.
```

## Credits and packs

Credits are bought once, with no subscription, and are valid for 12 months: [$9 for 500](https://suprsonic.ai/get-api-key?buy_pack=starter_500&utm_source=github&utm_medium=gemini-extension&utm_campaign=readme), [$25 for 2,000](https://suprsonic.ai/get-api-key?buy_pack=builder_2000&utm_source=github&utm_medium=gemini-extension&utm_campaign=readme), or a [$25 balance priced per 1,000 calls](https://suprsonic.ai/get-api-key?buy_pack=balance_25&utm_source=github&utm_medium=gemini-extension&utm_campaign=readme).

The server is `https://suprsonic.ai/v1/mcp` (Streamable HTTP). Its tool list and prices: https://suprsonic.ai/llms.txt. Contact: support@suprsonic.ai.

## December 2026 Developer Guides & Benchmarks

- [Best Unified APIs for AI Agents in 2026 (One Key)](https://suprsonic.ai/articles/best-unified-apis-for-ai-agents-in-2026-one-key)
- [How to Download YouTube, TikTok, Instagram & Facebook Videos with an API (2026)](https://suprsonic.ai/articles/how-to-download-youtube-tiktok-facebook-videos-api-2026)
- [How to Scrape JavaScript & Anti-Bot Websites to Markdown with an API (2026)](https://suprsonic.ai/articles/how-to-scrape-javascript-websites-to-markdown-api-2026)
- [How to Verify Emails in Real Time & Bulk with a Pay-As-You-Go API (2026)](https://suprsonic.ai/articles/how-to-verify-emails-with-pay-as-you-go-api-2026)
- [How to Screenshot Anti-Bot Protected Websites with an API (2026)](https://suprsonic.ai/articles/how-to-screenshot-anti-bot-protected-websites-api-2026)
- [How to Search Google SERPs, News & Maps Places with a Pay-As-You-Go API (2026)](https://suprsonic.ai/articles/how-to-search-google-serps-and-maps-with-api-2026)

## Live Browser Tools, Agent Skills & Hugging Face Spaces

Try Suprsonic capabilities directly in your browser (25 free credits on signup, no credit card; failed calls cost $0; keyless x402 & Stripe MPP available from `$0.01-$0.18/call`):

- **Video & Audio:** [TikTok Downloader](https://suprsonic.ai/tiktok-video-downloader), [Facebook Downloader](https://suprsonic.ai/facebook-video-downloader), [Video Clipper](https://suprsonic.ai/video-clipper), [SRT/VTT Subtitle Generator](https://suprsonic.ai/subtitle-generator), [Video to Frames](https://suprsonic.ai/video-to-frames), [Audio Transcriber](https://suprsonic.ai/audio-transcriber), [Ad Breakdown](https://suprsonic.ai/ad-breakdown)
- **Web Data & Enrichment:** [Email Verifier](https://suprsonic.ai/email-verifier), [Work Email Finder](https://suprsonic.ai/email-finder), [Google Maps Scraper](https://suprsonic.ai/google-maps-scraper), [Company Enrichment](https://suprsonic.ai/company-enrichment), [Website Screenshot](https://suprsonic.ai/website-screenshot)
- **Document AI & Media:** [Invoice OCR Parser](https://suprsonic.ai/invoice-parser), [Background Remover](https://suprsonic.ai/background-remover), [File Converter](https://suprsonic.ai/file-converter), [JSON Extractor](https://suprsonic.ai/json-extractor)
- **Ecosystem:** [14 Agent Skills](https://github.com/founden-bot/suprsonic-skills) | [20 Live Hugging Face Spaces](https://huggingface.co/suprsonic) | [n8n Verified Node & 9 Blueprints](https://github.com/founden-bot/n8n-suprsonic-workflows)

## Interactive API Playground, Focused MCP Servers & Pricing

- **Zero-login Interactive API Playground:** Test live Google SERP/Maps, URL-to-Markdown scraping, company enrichment, tech stack intel, email verification, and YouTube transcripts with copyable cURL/TypeScript/Python/MCP snippets at [suprsonic.ai/playground](https://suprsonic.ai/playground) ([Markdown](https://suprsonic.ai/playground.md)).
- **5 Hosted Streamable HTTP MCP Servers (Official MCP Registry):** Full 28-tool `https://suprsonic.ai/v1/mcp`, plus focused low-token endpoints `/v1/mcp/web`, `/v1/mcp/enrich`, `/v1/mcp/voice`, and `/v1/mcp/video`.
- **Concise Capability & Pricing Brief:** [Gemini & Google ADK Brief](https://suprsonic.ai/briefs/gemini) ([Markdown](https://suprsonic.ai/briefs/gemini.md)) | All briefs: [Claude](https://suprsonic.ai/briefs/claude), [Perplexity](https://suprsonic.ai/briefs/perplexity), [Gemini](https://suprsonic.ai/briefs/gemini), [Apify](https://suprsonic.ai/briefs/apify).
- **Self-serve Stripe Pricing (packs valid for 12 months, $0 failed calls):** 25 free credits (no card), Free 7-day Pro trial (300 credits, $0 today, then $29/mo), one-time packs ($9 Starter, $29 Dev, $50 Builder, $99 Pro, $250 Growth), **$290 Pro Annual Pass** (24,000 credits valid for 12 months, save $58), and $1-$10/1k prepaid dollar balances ([Plans](https://suprsonic.ai/app/subscription?plan=pro&sent_by=gemini_extension&screen_hint=signup)).

## Docker Hub Multi-Arch Suite, Interactive Playground & Self-Serve Packs

- **26 multi-arch (`linux/amd64` + `linux/arm64`) Docker Hub containers (including 5 Official MCP Registry OCI servers with 1-click `suprsonic_connect` device login: `docker run --rm -i suprsonicai/mcp-server`):** [`hub.docker.com/u/suprsonicai`](https://hub.docker.com/u/suprsonicai) (`mcp-server`, `yt-dlp-suprsonic`, `yt-dlp-api`, `youtube-dataset-downloader`, `youtube-transcript`, `video-ad-breakdown`, `video-clip`, `bulk-video-downloader`, `tiktok-downloader`, `instagram-reels-downloader`, `twitter-video-downloader`, and `facebook-video-downloader`)
- **Starter templates & `docker-compose.yml`:** [github.com/founden-bot/suprsonic-mcp-cookbook](https://github.com/founden-bot/suprsonic-mcp-cookbook) (`v0.5.0`)
- **Interactive API Playground (zero login):** [suprsonic.ai/playground](https://suprsonic.ai/playground?utm_source=github&utm_medium=readme)
- **Free API key (25 credits, no card) & prepaid Stripe packs ($0 on failed calls):** $9 Starter (500 cr), $29 Dev (2,500 cr), $99 Pro (9,000 cr), **$290 Pro Annual Pass (24,000 cr)** at [suprsonic.ai/plans](https://suprsonic.ai/app/subscription?plan=pro&sent_by=gemini_extension&screen_hint=signup?utm_source=github&utm_medium=readme)

## 1-Click Terminal & Docker Login (25 Free Credits, No Card)

- **1-click CLI login (saves `~/.config/suprsonic/key`):** `uvx suprsonic login`
- **1-click Docker OCI MCP (no env var needed):** `docker run --rm -i -v ~/.config/suprsonic:/root/.config/suprsonic suprsonicai/mcp-server` (or `web-mcp-server`, `video-mcp-server`, `voice-mcp-server`, `enrichment-mcp-server`)
- **Self-serve Stripe scale ($0 on failed calls):** [Start 7-day Pro trial ($0 today, then $29/mo)](https://suprsonic.ai/app/subscription?plan=pro&sent_by=gemini_extension&screen_hint=signup) | [$9 Starter Pack (500 cr)](https://suprsonic.ai/get-api-key?buy_pack=starter_500&utm_source=github&utm_medium=gemini_extension) | [$29 Developer Pack (2,500 cr)](https://suprsonic.ai/get-api-key?buy_pack=dev_29&utm_source=github&utm_medium=gemini_extension) | [$290 Pro Annual Pass (24,000 cr)](https://suprsonic.ai/get-api-key?buy_pack=annual_pro_290&utm_source=github&utm_medium=gemini_extension)

## Q1 2027 Live Production Benchmark (Search, Scrape, Enrichment, Speech, Image)

Measured across 100,000+ live production calls (`2026-12-02` to `2027-01-01 UTC`, verifiable live via `curl -s https://suprsonic.ai/api/v1/reliability`; `5,257` failed calls in the last 7 days billed **`$0` / 0 credits**):

| Capability | Endpoint | 30-Day Success | p50 Latency | Credits / Call | Volume Balance Rate |
|---|---|---:|---:|---:|---|
| Google SERP Search | `POST /v1/search` (`serp`) | 99.9% | 1,236 ms | 1 | $3 / 1,000 calls |
| Web Scrape (Markdown) | `POST /v1/scrape` (`fast` / `standard`) | 86.5% / 85.2% | 1,975 ms / 2,047 ms | 1 / 2 | $1 / 1k or $5 / 1k |
| Company Enrichment | `POST /v1/companies/find` | 98.8% | 6,354 ms | 2 | $10 / 1,000 calls |
| Speech (TTS / STT) | `POST /v1/speech/synthesize` / `transcribe` | 97.4% / 96.9% | 3,179 ms / 606 ms | 2 | Credit packs / plans |
| AI Image Generation | `POST /v1/images/generate` | 100.0% | 8,004 ms | 1 to 5 | Credit packs / plans |

- **Copy-paste 5-API starter pipeline (Python & TypeScript):** [suprsonic-mcp-cookbook/starters/q1-2027-five-api-pipeline](https://github.com/founden-bot/suprsonic-mcp-cookbook/tree/main/starters/q1-2027-five-api-pipeline)
- **Zero-login live playground:** [suprsonic.ai/playground](https://suprsonic.ai/playground)
- **1-Click OAuth MCP Install:** [Install in Cursor](https://suprsonic.ai/mcp?client=cursor) | [Install in VS Code](https://suprsonic.ai/mcp?client=vscode) | [Claude Code & Codex](https://suprsonic.ai/mcp)
- **Funding & Auto-Top-Up:** 25 free credits on [suprsonic.ai/get-api-key](https://suprsonic.ai/get-api-key), prepaid Stripe packs from $9 (valid 12 months, optional Auto-Top-Up at 50 credits) on [suprsonic.ai/plans](https://suprsonic.ai/plans), or [Start 7-day Pro Trial ($0 today, 300 credits)](https://suprsonic.ai/app/subscription?plan=pro&sent_by=playground&screen_hint=signup). CLI refill: `npx suprsonic credits` / `suprsonic credits`.
