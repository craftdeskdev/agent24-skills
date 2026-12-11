# Agent24 skills

Agent skills for [Agent24](https://agent24.in), the WhatsApp AI agent for small businesses, in the open [Agent Skills](https://agentskills.io) format.

## Install

```bash
npx skills add govindhansv/agent24-skills
```

Or copy a folder from `skills/` into your agent's skills folder (for Claude Code: `~/.claude/skills/` or `.claude/skills/` in your project).

AI apps that can't install skills get the same playbooks from the Agent24 owner MCP server (`https://agent24.in/api/mcp`, tool `get_playbook`), and agents can read them from `https://agent24.in/.well-known/agent-skills/index.json`.

## Skills

- **[agent24-overview](skills/agent24-overview/SKILL.md)**: Explain Agent24 to someone and point them to sign up or pricing.
- **[find-a-business](skills/find-a-business/SKILL.md)**: Find a business website hosted on Agent24 and talk to that business's AI assistant.
- **[agent24-set-up-my-business](skills/agent24-set-up-my-business/SKILL.md)**: Set up and run a business owner's own Agent24 business from their AI assistant (owner MCP server).
- **[agent24-rest-api](skills/agent24-rest-api/SKILL.md)**: Use the Agent24 REST API for a business owner's own account.
- **[agent24-connect-your-system](skills/agent24-connect-your-system/SKILL.md)**: Connect a business's own system (its app, Zoho, HubSpot, a Google Sheet script, a shop CRM) to its Agent24 WhatsApp agent. Agent24 keeps the WhatsApp chat; your system keeps the records. Use when building or debugging webhooks from Agent24, API calls with an a24k_ key, sending WhatsApp messages or templates from code, syncing contacts, or catching up on missed events.
- **[agent24-fix-whatsapp-problems](skills/agent24-fix-whatsapp-problems/SKILL.md)**: Find out why a business's WhatsApp on Agent24 isn't working and what to fix. Use when customers say they got no reply, messages show "Not delivered", the bot stopped answering, messages stopped arriving, a template won't send, or a connected system didn't get its webhook. Uses the owner MCP server's read tools (get_whatsapp_health, list_message_failures, get_chat_messages, list_webhook_deliveries) and asks the owner before anything that reaches customers.

## What you need

- **Connecting your own system**: an Agent24 API key and a webhook signing secret from https://agent24.in/settings/integrations (owners and admins). Keep them in environment variables (`AGENT24_API_KEY`, `AGENT24_WEBHOOK_SECRET`); never paste them into chat or commit them.
- **Running or fixing a business from an AI app**: connect the owner MCP server at `https://agent24.in/api/mcp` (OAuth; how to sign in: https://agent24.in/auth.md).

API reference: https://agent24.in/api/v1/openapi.json

## Updates

These files are generated from what https://agent24.in serves, so they match the live product. Please open an issue for anything wrong or missing; pull requests to the skill text are copied back by hand.

## License

MIT
