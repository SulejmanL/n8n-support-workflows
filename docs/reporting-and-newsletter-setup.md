# Newsletter Pipeline & Automated Reporting Setup

## 1. Bilingual Newsletter Pipeline (`workflows/bilingual-newsletter-pipeline.json`)

Used in production by [wandercheap.com](https://wandercheap.com) (`EN` and `SR` forms).

- **Expected POST payload:**
  ```json
  {
    "email": "reader@example.com",
    "lang": "en",
    "page": "/calculator"
  }
  ```
- **Google Sheet columns:** `Email`, `Language`, `Source Page`, `Subscribed At`
- **Validation:** Trims and lowercases addresses, checks basic RFC structure and length (`<= 254`), normalizes locale (`en` | `sr`), and returns structured `200` / `400` JSON responses.

## 2. Automated Reporting Pipeline (`workflows/automated-deal-reporting.json`)

Consolidates scheduled RSS feeds into a live Google Sheets dashboard.

- **Google Sheet columns:** `Title`, `Link`, `Source`, `Date`
- **Schedule:** Triggered via the n8n Schedule Trigger node; replace `YOUR_GOOGLE_SHEET_ID` with your destination spreadsheet ID before activating.
