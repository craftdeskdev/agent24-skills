# Agent24 skills

Agent skills for [Agent24](https://agent24.in), the WhatsApp AI agent for small businesses, in the open [Agent Skills](https://agentskills.io) format.

## Install

```bash
npx skills add craftdeskdev/agent24-skills
```

Or copy a folder from `skills/` into your agent's skills folder (for Claude Code: `~/.claude/skills/` or `.claude/skills/` in your project).

AI apps that can't install skills get the same playbooks from the Agent24 owner MCP server (`https://agent24.in/api/mcp`, tool `get_playbook`), and agents can read them from `https://agent24.in/.well-known/agent-skills/index.json`.

## Skills

- **[agent24-overview](skills/agent24-overview/SKILL.md)**: Explain Agent24 to someone and point them to sign up or pricing.
- **[find-a-business](skills/find-a-business/SKILL.md)**: Find a business website hosted on Agent24 and talk to that business's AI assistant.
- **[agent24-rest-api](skills/agent24-rest-api/SKILL.md)**: Use the Agent24 REST API for a business owner's own account.
- **[agent24-connect-your-system](skills/agent24-connect-your-system/SKILL.md)**: Connect a business's own system (its app, Zoho, HubSpot, a Google Sheet script, a shop CRM) to its Agent24 WhatsApp agent. Agent24 keeps the WhatsApp chat; your system keeps the records. Use when building or debugging webhooks from Agent24, API calls with an a24k_ key, sending WhatsApp messages or templates from code, syncing contacts, or catching up on missed events.
- **[agent24-fix-whatsapp-problems](skills/agent24-fix-whatsapp-problems/SKILL.md)**: Find out why a business's WhatsApp on Agent24 isn't working and what to fix. Use when customers say they got no reply, messages show "Not delivered", the bot stopped answering, messages stopped arriving, a template won't send, or a connected system didn't get its webhook. Uses the owner MCP server's read tools (get_whatsapp_health, list_message_failures, get_chat_messages, list_webhook_deliveries) and asks the owner before anything that reaches customers.
- **[agent24-grow-with-whatsapp](skills/agent24-grow-with-whatsapp/SKILL.md)**: Grow a small business with WhatsApp marketing on Agent24 - automatic follow-ups for quiet customers and open leads (written by the agent from each chat, also for a business that answers by hand), broadcasts to tagged or past customers with a cost estimate, marketing templates, click-to-WhatsApp ad results, and sharing new chats across the team. Use when the owner asks to follow up, re-engage old customers, announce an offer, send a broadcast, or see which ads bring buyers.
- **[agent24-run-my-business](skills/agent24-run-my-business/SKILL.md)**: Run a small business's day on Agent24 from the owner's AI assistant - a morning "what needs me today" check, customers waiting for an answer, follow-ups due, approvals waiting, today's orders and bookings, failed messages, and how the week went. Use when the owner asks "what's happening today", "anything I need to do", "how is the bot doing", or for a daily or weekly summary.
- **[agent24-set-up-my-business](skills/agent24-set-up-my-business/SKILL.md)**: Set up a small business's WhatsApp AI agent on Agent24 from the owner's AI assistant, through the owner MCP server. Use when the owner asks to set up their business ("set up my bakery", "add these products", "teach my agent our prices", "make my homestay bot"), change what the agent knows or how it talks, or get it ready to go live.

## What you need

- **Connecting your own system**: an Agent24 API key and a webhook signing secret from https://agent24.in/settings/integrations (owners and admins). Keep them in environment variables (`AGENT24_API_KEY`, `AGENT24_WEBHOOK_SECRET`); never paste them into chat or commit them.
- **Running or fixing a business from an AI app**: connect the owner MCP server at `https://agent24.in/api/mcp` (OAuth; how to sign in: https://agent24.in/auth.md).

API reference: https://agent24.in/api/v1/openapi.json

## Updates

These files are generated from what https://agent24.in serves, so they match the live product. Please open an issue for anything wrong or missing; pull requests to the skill text are copied back by hand.

## License

MIT
