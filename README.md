# n8n Support & AI Automation Workflows

Production-tested **n8n** workflow blueprints for SaaS customer support, automated knowledge bases, Slack operations, lead/newsletter capture, and operational reporting.

Built and maintained by **[Sulejman Leković](https://github.com/SulejmanL)** · Live demos running on **[pixelflow.cloud](https://pixelflow.cloud)** and **[wandercheap.com](https://wandercheap.com)**.

> **Security note:** Every workflow JSON in this repository is sanitized. All credential IDs, Google Sheet IDs, and Slack channel IDs are replaced with explicit placeholders (`YOUR_*_CREDENTIAL_ID`, `YOUR_GOOGLE_SHEET_ID`, `YOUR_SLACK_CHANNEL_ID`). Zero API keys or private endpoints are committed.

---

## Workflow Catalog

| Blueprint | Nodes | What It Solves | Key Patterns |
| :--- | :---: | :--- | :--- |
| [`workflows/flo-ai-support-assistant.json`](workflows/flo-ai-support-assistant.json) | 15 | **Flo** — live website AI support & lead-capture assistant with structured handoff and zero silent drops. | Webhook validation, grounded context injection, lead capture, resilient fallback responses |
| [`workflows/kb-live-crawler-qa-bot.json`](workflows/kb-live-crawler-qa-bot.json) | 13 | Interactive Knowledge Base sandbox: crawls a user-submitted website URL, detects anti-bot/CAPTCHA blocks, and answers questions strictly from extracted text. | SSRF protection, per-IP rate limiting (`$getWorkflowStaticData`), `www.` hostname normalization, anti-bot detection, dual-LLM 429 failover |
| [`workflows/voice-video-to-sop-generator.json`](workflows/voice-video-to-sop-generator.json) | 11 | Multimodal documentation engine (`/ai-lab`): converts screen recordings, voice notes, or rough process notes into structured Help Center articles, internal SOPs, or onboarding guides with 1-click Markdown export. | Cloudflare Turnstile verification, per-email & monthly unit-economics caps, multimodal `gemini-3.5-flash` (`thinkingBudget: 0`, strict JSON schema), resilient Markdown compilation |
| [`workflows/support-chatbot-escalation.json`](workflows/support-chatbot-escalation.json) | 7 | LangChain AI support agent with conversation window memory, automatic Slack escalation for complex tickets, and Google Sheets audit logging. | LangChain Agent, Window Buffer Memory, conditional human-in-the-loop Slack handoff |
| [`workflows/slack-slash-command-ops.json`](workflows/slack-slash-command-ops.json) | 5 | Internal Slack `/bot` slash-command router supporting system status checks and on-demand LLM Q&A directly inside team channels. | Slack Webhooks, command routing, Gemini AI integration, Slack OAuth2 responses |
| [`workflows/bilingual-newsletter-pipeline.json`](workflows/bilingual-newsletter-pipeline.json) | 6 | Production webhook backend for bilingual (`EN` / `SR`) newsletter signups with strict payload validation, Google Sheets logging, and clean JSON status responses. | Email & locale validation, structured error handling, CORS-safe webhook responses |
| [`workflows/automated-deal-reporting.json`](workflows/automated-deal-reporting.json) | 6 | Scheduled multi-source RSS/web consolidation pipeline replacing manual spreadsheet tracking with automated daily updates. | Cron scheduling, multi-feed normalization, Google Sheets append pipeline |

---

## System Architecture

### 1. Live Website Knowledge Base Crawler & Dual-LLM Q&A (`kb-live-crawler-qa-bot.json`)

```mermaid
flowchart LR
    U[Website Visitor] -->|POST /webhook/kb-demo| W[Webhook Trigger]
    W --> G[Validation, SSRF Guard & IP Rate Limit]
    G -->|Blocked / Invalid| E[Clean JSON Error + Paste/Upload Fallback]
    G -->|action = scan| C[Multi-Page Crawler + www. Host Normalization]
    C --> A{Anti-Bot / CAPTCHA Check}
    A -->|Blocked Page| E
    A -->|Usable Text| OK[Return Indexed Knowledge Context]
    G -->|action = chat| P[Gemini Flash-Lite - Primary]
    P -->|Answer returned| R[Grounded Answer JSON]
    P -->|429 / Error / Empty| B[Gemini Flash - Fallback]
    B --> R
```

**Cost & latency design:**

| Decision | Value | Why |
| :--- | :--- | :--- |
| Retrieval | No embeddings / vector DB; extracted text injected directly into context | For a one-off demo, indexing cost and setup latency outweigh the benefit |
| Crawl budget | Max 12 prioritized pages, 1,500 chars per page, 16,000 chars total (~4k tokens) | Keeps every prompt small and predictable |
| Primary model | `gemini-3.5-flash-lite`, `temperature: 0.35`, `maxOutputTokens: 400` | Cheapest and fastest path for the common case |
| Fallback model | `gemini-3.8-flash`, called only when the primary fails, returns empty, or hits `429` | Pays for the stronger model only on failure |
| Conversation memory | Last 6 turns, 600 chars each; question capped at 400 chars | Bounds input tokens per request |
| Abuse budget | 100 scans / 8 per IP and 250 questions / 15 per IP per day | Hard ceiling on daily spend, enforced with rules instead of the model |

### 2. Support Escalation & Audit Loop (`support-chatbot-escalation.json`)

```mermaid
flowchart LR
    M[Incoming Support Message] --> A[LangChain AI Agent + Window Memory]
    A --> D{Needs Human?}
    D -->|Yes| S[Escalate to Slack Support Channel]
    D -->|No| L[Log Transcript to Google Sheets]
    S --> L
    L --> RES[Return Structured Response]
```

---

## Production Engineering Highlights

Real operational failure modes solved across these workflows:

1. **Eliminating Silent Support Drops:** Every webhook path returns an explicit JSON payload (including confirmation or contact-capture prompts when an upstream model times out), preventing users from ever hanging on an unanswered chat thread.
2. **SSRF & Abuse Hardening on Public Webhooks:** The KB crawler validates URL protocols (`http`/`https` only), blocks IP literals, `localhost`, and private ranges, and enforces per-IP daily scan/chat budgets via `$getWorkflowStaticData('global')`.
3. **Real-World Web Scraping Edge Cases:** Fixed `www.` vs. apex hostname mismatches that previously dropped valid internal links, and added anti-bot/CAPTCHA detection so blocked domains (like Amazon or Cloudflare challenges) trigger a clean paste/upload UI fallback instead of returning fake `"1 page indexed"` results.
4. **Resilient 429 Failover:** Caught HTTP `429` quota exhaustion in live n8n executions and wired automatic fallback to a secondary Gemini model (`gemini-3.8-flash`) so end users never see raw backend errors.

---

## Quick Import Guide

1. Open your **n8n** instance (Cloud or self-hosted).
2. Click **Workflows → Add workflow → Import from File**.
3. Pick any JSON file from [`workflows/`](workflows/).
4. Replace placeholder credentials (`YOUR_OPENAI_CREDENTIAL_ID`, `YOUR_SLACK_CREDENTIAL_ID`, `YOUR_GOOGLE_SHEETS_CREDENTIAL_ID`) with your own n8n credentials.
5. Replace `YOUR_GOOGLE_SHEET_ID` / `YOUR_SLACK_CHANNEL_ID` in the respective nodes and activate the workflow.

Detailed guides:
- [`docs/flo-and-kb-architecture.md`](docs/flo-and-kb-architecture.md) — Deep dive into Flo & the Website KB Crawler
- [`docs/slack-ops-setup.md`](docs/slack-ops-setup.md) — Configuring Slack slash commands & scopes
- [`docs/reporting-and-newsletter-setup.md`](docs/reporting-and-newsletter-setup.md) — Google Sheets columns & cURL test payloads
