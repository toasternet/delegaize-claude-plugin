# DelegAIze for Claude

<img src="logo.png" alt="DelegAIze logo" width="96" />

DelegAIze is a business workspace in which AI agents do office work for a company and people approve
what goes out. This plugin connects Claude (Claude Code, claude.ai, Claude Desktop, Cowork) to your
DelegAIze account and adds a skill that explains how to work with it.

Made by **Innov-AI-tive GmbH**, Erlangen, Germany. Website: https://delegaize.innov-ai-tive.de

## What it does

With the plugin, Claude can:

- **Work with your agents**: list the AI agents of your company, read their rules and skills, and hand
  tasks to them (`list_agents`, `get_agent_bootstrap`, `delegate_task`, `get_delegation_status`).
- **CRM**: search, read, create and update leads, contacts and organisations, add notes
  (`search_crm`, `list_leads`, `get_lead`, `create_lead`, `update_lead`, `list_contacts`, ...).
- **Todos and calendar**: list and create todos, find free time, create calendar events, read meeting
  transcripts.
- **Mail**: read connected mailboxes and draft emails or letters for a lead. The plugin never sends
  mail; sending happens in DelegAIze after a person approves it.
- **Documents and knowledge**: search stored documents and the company knowledge base.
- **Offers, invoices, contracts**: list and read them, draft offers, see contract deadlines.

- **Connected systems**: once you connect a system in DelegAIze (for example Brevo, Personio, SAP, Salesforce,
  Google Ads, clockin, Microsoft 365), its read and write tools become available.

The connector offers about 980 tools; how many a user sees depends on the systems connected and on the
user's role. Each tool is annotated as read-only or as changing data, so Claude asks before changing
anything when your settings require it. Tools that send messages, place calls, publish posts or delete
data are deliberately not part of this connector: those actions happen in DelegAIze after a person
approves them.

## What the plugin contains

| File | Purpose |
| --- | --- |
| `.mcp.json` | One remote MCP server: `https://delegaize.innov-ai-tive.de/api/sb/functions/v1/mcp-server/directory` (Streamable HTTP) |
| `skills/delegaize/SKILL.md` | Instructions for Claude on how to use the DelegAIze tools |
| `.claude-plugin/plugin.json` | Plugin manifest |

The plugin runs no local code, installs no packages and contains no hooks. All requests go to the
DelegAIze MCP server above, operated by Innov-AI-tive GmbH. Nothing else is sent anywhere.

## Setup

1. You need a DelegAIze account. Sign up at https://delegaize.innov-ai-tive.de (a new account starts empty).
2. Install the plugin:
   - Claude Code: `/plugin marketplace add toasternet/delegaize-claude-plugin`, then
     `/plugin install delegaize@delegaize-plugins`.
   - claude.ai / Claude Desktop: add DelegAIze from the Connectors Directory, or add the URL above as a
     custom connector.
3. On first use, Claude opens the DelegAIze sign-in page (OAuth 2.0 with PKCE). Sign in and allow
   access. No password or API key is ever entered in the chat.
4. Ask Claude something like "Which leads have not been contacted in 30 days?" or "Draft an offer for
   Musterbau GmbH".

To connect your mailbox, calendar or CRM, ask Claude "What can I connect to DelegAIze?"; it returns the
links where you connect each system in DelegAIze.

## Example prompts

- "Show me my open todos for this week and create one to call Anna Beispiel on Friday at 10:00."
- "Which leads in the campaign 'Spring fair' have a score above 70?"
- "Find a free 30-minute slot for me and Max tomorrow afternoon."
- "Draft a follow-up email for the lead Musterbau GmbH based on our last notes."
- "Which contracts have a notice deadline in the next 60 days?"
- "Which agents do we have, and can the sales agent prepare an offer for Beispiel AG?"

## Authentication and permissions

- OAuth 2.0 authorization code flow with PKCE (S256), dynamic client registration.
- Claude acts with the signed-in user's own DelegAIze role and permissions; nothing beyond them.
- Outbound messages and changes that DelegAIze agents prepare wait for a human's approval in DelegAIze.

## Privacy

DelegAIze processes the data of your tenant as described in its privacy policy. The plugin itself stores nothing.
Privacy policy: https://delegaize.innov-ai-tive.de/privacy-policy
Terms of service: https://delegaize.innov-ai-tive.de/terms-of-service
Imprint: https://delegaize.innov-ai-tive.de/imprint

## Support

Email info@innov-ai-tive.de or open an issue in this repository.

## License

MIT, see [LICENSE](LICENSE).
