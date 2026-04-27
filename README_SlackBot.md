# WanderCheap Slack Bot Setup Guide

To showcase this project for **WanderCheap.com**, follow these steps to set up the n8n workflow and connect it to your Slack workspace.

## 1. Create a Slack App
1. Go to [Slack API: Your Apps](https://api.slack.com/apps).
2. Click **Create New App** -> **From Scratch**.
3. Name it `WanderCheap Bot` and select your workspace.
4. Under **Interactivity & Shortcuts**, toggle **Interactivity** to ON.
5. Under **Slash Commands**, create a new command:
   - Command: `/bot`
   - Request URL: (Get this from your n8n Webhook node once imported)
   - Usage Hint: `[status | ai your_question]`
6. Under **OAuth & Permissions**, add these Scopes:
   - `chat:write`
   - `commands`
7. Install the app to your workspace and copy the **Bot User OAuth Token**.

## 2. Import to n8n
1. Open n8n and click **Workflows** -> **Import from File**.
2. Select `slack_bot_automation.json`.
3. Create a new **Google AI (Gemini)** credential:
   - Go to [Google AI Studio](https://aistudio.google.com/app/apikey).
   - Create a free API key.
   - Paste it into n8n.
4. Create a new **Slack API** credential and paste your **Bot User OAuth Token**.
5. In the **Slack Webhook** node, copy the **Production URL** and paste it into Slack.

## 3. Test It
- In Slack, type `/bot status` to see the WanderCheap system status.
- Type `/bot ai find me cheap flights from London to Tokyo in June` to see Gemini's live search power!

## 4. Showcase on Portfolio
- Record a short video of you using the command in Slack.
- Export the final workflow with your custom improvements to GitHub.
