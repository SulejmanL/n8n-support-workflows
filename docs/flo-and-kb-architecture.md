# Flo AI Assistant & Live Website KB Crawler Architecture

These two workflows power the live interactive AI experiences on [pixelflow.cloud](https://pixelflow.cloud).

## 1. Flo AI Support Assistant (`workflows/flo-ai-support-assistant.json`)

- **Role:** Grounded website support and intake assistant answering questions about services, process, and past work while cleanly guiding visitors to leave contact details or book a call.
- **Design choices:**
  - Grounded knowledge context injected server-side so answers stay accurate without hallucinating pricing or commitments.
  - Explicit response formatting and error handling so visitors never experience silent chat drops.
  - Lightweight webhook architecture requiring zero external vector database infrastructure.

## 2. Website KB Crawler & Q&A Sandbox (`workflows/kb-live-crawler-qa-bot.json`)

- **Role:** Allows prospective SaaS teams to enter their public website URL, extract usable text across key pages, and test an AI support assistant grounded strictly in their own site content.
- **Hardening & debugging notes (verified node-by-node in n8n Executions):**
  - **Hostname normalization:** Matches both apex (`example.com`) and `www.example.com` internal links so valid documentation/about/pricing pages are not dropped.
  - **Anti-bot & CAPTCHA detection:** Detects bot-challenge HTML shells and empty JS-only responses, returning a clear status that unlocks the frontend paste / `.txt` / `.md` upload fallback.
  - **SSRF protection:** Rejects non-HTTP(S) schemes, raw IPv4/IPv6 addresses, `localhost`, and private network hosts before making outbound requests.
  - **Rate-limit failover:** The primary `Gemini Flash-Lite (Primary)` node uses `onError: continueRegularOutput`. If it returns an error, an empty answer, or a `429`, the `Gemini OK?` check routes the same prompt to `Gemini Flash (Fallback)`, so visitors never see a raw backend error.

## Testing With cURL

```bash
curl -X POST https://your-n8n-host/webhook/kb-demo \
  -H "Content-Type: application/json" \
  -d '{"action":"scan","url":"https://wandercheap.com"}'
```
