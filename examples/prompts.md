# Working Suprsonic prompts for Gemini CLI

Install the extension first:

```bash
gemini extensions install https://github.com/founden-bot/suprsonic-gemini-extension
```

The first tool call opens a browser window to sign in to Suprsonic (25 free credits on a new account).

## Web data and research

1. **Competitor release check:**
   `Search Google News for "Firecrawl pricing" with Suprsonic, scrape the official pricing page in fast mode, and return a markdown comparison table with citations.`
2. **Site intelligence + screenshot:**
   `Run Suprsonic site-intel on linear.app and capture a 1280x720 screenshot of https://linear.app.`
3. **Google Maps lead list:**
   `Search Google Maps via Suprsonic for "boutique hotels in Lisbon", return the top 10 with websites and phone numbers, and pull reviews for the #1 listing.`

## Voice, audio, and images

4. **Transcribe a YouTube video with speaker labels:**
   `Transcribe https://www.youtube.com/watch?v=jNQXAC9IVRw using Suprsonic with speaker_labels enabled and list the timestamped transcript.`
5. **Generate spoken audio (TTS):**
   `Generate a spoken 1-sentence welcome message using Suprsonic tts.`
6. **Generate a product visual:**
   `Use Suprsonic images to create a 16:9 clean studio photo of a wireless microphone on brushed aluminum.`

## B2B enrichment

7. **Enrich a company and verify an email:**
   `Enrich vercel.com with Suprsonic companies and verify security@vercel.com with email-verify.`

Need more credits once the free 25 run out? Add credits once with no subscription:
https://suprsonic.ai/get-api-key?buy_pack=starter_500&utm_source=github&utm_medium=gemini-extension&utm_campaign=examples
