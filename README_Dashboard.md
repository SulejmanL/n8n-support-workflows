# WanderCheap Travel Deal Dashboard Setup Guide

This project demonstrates how to consolidate real-time budget travel deals from multiple sources (like Fly4Free and HolidayPirates) into a dashboard using Google Sheets.

## 1. Prepare Google Sheets
1. Create a new Google Sheet named `WanderCheap Deals Dashboard`.
2. Add the following headers to the first row: `Title`, `Link`, `Source`, `Date`.
3. Copy the **Spreadsheet ID** from the URL.

## 2. Import to n8n
1. Open n8n and click **Workflows** -> **Import from File**.
2. Select `reporting_dashboard.json`.
3. Create a new **Google Sheets OAuth2 API** credential.
4. Update the **Google Sheets Dashboard** node with your **Spreadsheet ID**.

## 3. Test It
1. Click **Execute Workflow** in n8n.
2. The workflow will scrape the latest travel deals and log them into your dashboard.
3. Activate the **Daily Schedule** node to keep the deals fresh.

## 4. Portfolio Highlight
- Showcase how you've turned a manual deal-finding process into a fully automated travel intelligence tool for **WanderCheap.com**.
- Highlight the **RSS Feed** and **Web Scraping** logic used to gather data.
