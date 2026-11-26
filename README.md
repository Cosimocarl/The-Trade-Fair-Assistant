# Trade Fair Assistant

An n8n pair project for a sales team that follows up on trade fair conversations. A salesperson pastes rough notes into chat and receives an internal email with a meeting summary, public company sources, a suggested priority and the agreed next action.

## How it works

The Chat Trigger passes notes to an AI Agent powered by Gemini. The agent can search for company background through Tavily using an HTTP Request tool. It considers training needs, budget approval and buying timeline or proposal requests. A confirmed headcount below ten lowers priority by one level where possible.

An IF node checks for the exact text `Trade Fair Summary - 0 Companies`. When it appears, the chat requests meeting notes and skips email. Otherwise the workflow extracts the email subject from the HTML title, creates an HTML file and sends the report in the Gmail message body. The final chat response reports Gmail's send status.

## Reproduce the demo

1. Download [workflow.json](workflow.json). In n8n, create a workflow and choose **Import from File**.
2. Select your Gemini credential and an available model in **Google Gemini Chat Model**.
3. In **HTTP Request**, select a Header Auth credential with name `Authorization` and value `Bearer YOUR_TAVILY_API_KEY`.
4. In **Send a message**, connect your Gmail OAuth credential and enter your own test inbox in **To**.
5. Open the workflow's test chat and paste the fictional notes below.

> The company name was not recorded. The training manager needs leadership training for first-time managers. This year's budget is approved. The manager is comparing providers. We agreed to follow up within two weeks.

Expected: one internal email, medium priority and a follow-up within two weeks. The decision date is unknown. With no company name, the agent should skip web research. To exercise the research branch, repeat with an identifiable company and inspect the HTTP tool result and source links.

## Limits

The prototype relies on model interpretation and the wording of its zero-company marker. A different phrase can bypass the IF check. Public sources may be outdated. Gmail acceptance confirms submission for sending. A future version could route on a structured company count and create calendar reminders for confirmed follow-ups.
