# WanderCheap Travel Genius AI Setup Guide

This project features the "WanderCheap Travel Genius", a state-of-the-art AI Agent built with LangChain nodes in n8n, designed specifically to help users find budget travel gems.

## 1. Credentials Needed
1. **OpenAI API Key**: The brain of the Travel Genius.
2. **Slack Bot Token**: Notifies you when a user needs human help with a booking.
3. **Google Sheets**: Automatically logs travel inquiries for analytics.

## 2. Import to n8n
1. Open n8n and click **Workflows** -> **Import from File**.
2. Select `ai_support_chatbot.json`.
3. Connect your **OpenAI**, **Slack**, and **Google Sheets** credentials.

## 3. Configure Nodes
- **AI Agent**: The "System Message" is pre-tuned for **WanderCheap.com** budget travel expertise.
- **Notify Human Support**: Enter your Slack **Channel ID**.
- **Log Conversation**: Enter your **Spreadsheet ID** (headers: `Timestamp`, `Customer Message`, `AI Response`, `Escalated`).

## 4. Test It
1. Send a message like "Where can I go in Europe for $30?" to the webhook.
2. If you say "I need to talk to a human", the AI will trigger the Slack escalation.

## 5. Portfolio Highlight
- Showcase the **Advanced AI Agency** and **Window Buffer Memory**.
- Position this as an "Autonomous Travel Consultant" that enhances the user experience on **WanderCheap.com**.
