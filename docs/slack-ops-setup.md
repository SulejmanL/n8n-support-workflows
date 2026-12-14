# Slack Slash-Command Automation Setup

Guide for running [`workflows/slack-slash-command-ops.json`](../workflows/slack-slash-command-ops.json) and Slack escalation inside [`workflows/support-chatbot-escalation.json`](../workflows/support-chatbot-escalation.json).

## 1. Create a Slack App

1. Open [Slack API Apps](https://api.slack.com/apps) and click **Create New App → From Scratch**.
2. Under **Slash Commands**, create `/bot`:
   - **Request URL:** Your active n8n production Webhook URL.
   - **Usage Hint:** `[status | ai your_question]`
3. Under **OAuth & Permissions**, add Bot Token Scopes:
   - `chat:write`
   - `commands`
4. Install the app to your workspace and store the **Bot User OAuth Token** inside n8n Credentials.

## 2. Configure n8n Nodes

- Attach your **Slack OAuth2 API** credential to the Slack response nodes.
- Attach your **Google Gemini** (or **OpenAI**) credential to the AI model node.
- Replace `YOUR_SLACK_CHANNEL_ID` with your target channel ID (e.g. `#support-escalations`).

## 3. Verify Commands

- `/bot status` → confirms webhook connectivity and returns live system status.
- `/bot ai <question>` → routes the prompt through the LLM node and replies directly in Slack.
