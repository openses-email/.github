<p align="center"><img src="https://raw.githubusercontent.com/openses-email/.github/main/profile/logo.png" width="88" alt="OpenSES mascot"></p>

<h1 align="center">OpenSES</h1>

<p align="center"><strong>The open-source email platform for founders.</strong><br>
An open-source alternative to Loops, Resend, SendGrid, Mailgun and Postmark, running on your own Amazon SES.</p>

<p align="center"><a href="https://openses.email">Website</a> · <a href="https://openses.email/docs">Docs</a> · <a href="https://openses.email/self-host">Self-host</a> · <a href="https://app.openses.email">Dashboard</a></p>

OpenSES puts everything a product sends in one place:

- **Transactional email:** verification codes, receipts and password resets, sent from your app through the API or SMTP, grouped by kind.
- **Campaigns:** one email to a topic or segment, sent now or scheduled, with one-click unsubscribe.
- **Automations:** emails timed per person, such as onboarding, trial reminders and win-back.
- **Shared inbox:** `hi@` and `support@` addresses your team and AI agents can read, draft and reply from.
- **Templates, contacts, segments, signed webhooks and a searchable email log.**

Email goes out through your own AWS account, so you pay Amazon's price ($0.10 per 1,000 emails) and the sending reputation stays yours. Self-hosting is free.

## Repositories

| Repository | What it is |
| --- | --- |
| [openses](https://github.com/openses-email/openses) | The platform: dashboard, API and self-hosting setup |
| [mcp-server](https://github.com/openses-email/mcp-server) | MCP server for Claude, ChatGPT, Cursor and other assistants: remote at `https://api.openses.email/mcp`, or `npx -y openses-mcp` |
| [plugin](https://github.com/openses-email/plugin) | Claude plugin: MCP server, skill, and `/openses:inbox`, `/openses:delivery`, `/openses:health` |
| [agent-skill](https://github.com/openses-email/agent-skill) | Agent skill: `npx skills add openses-email/agent-skill` |
| [openses-node](https://github.com/openses-email/openses-node) | TypeScript SDK: `npm install openses-sdk` |
| [cli](https://github.com/openses-email/cli) | Command line: `npm install -g openses-cli` |
| [n8n-nodes-openses](https://github.com/openses-email/n8n-nodes-openses) | n8n nodes for sending, contacts, automations and the inbox, plus a trigger for delivery and inbound mail |

## Things to ask your assistant

> Go through support@ and save draft replies for the billing questions.

> Did my email to dana@example.com arrive? If not, why?

> Add jo@example.com to the newsletter and start the onboarding automation.

## Security

Report vulnerabilities privately to security@openses.email. Never post API keys, tokens or customer email in an issue.
