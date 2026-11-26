---
name: delegaize
description: Work with DelegAIze, the business workspace with AI agents, CRM (leads, contacts, organisations), todos, calendar, mail drafts, documents, offers, invoices and contracts. Use when the user asks about their leads or customers, wants a todo, appointment, offer or mail draft, asks what their DelegAIze agents can do, or wants to hand work to one of them.
---

# Working with DelegAIze

DelegAIze is a business workspace in which AI agents do office work for a company and people approve
what goes out. The DelegAIze MCP tools reach the user's own DelegAIze account (one tenant = one
organisation). Everything below uses only tools of this plugin's DelegAIze connector. Sending
messages and deleting data are not available through this connector; they happen in DelegAIze after a
person approves them.

## Orientation

- `whoami` shows the tenant, the user and their role. Use it once when it is unclear whose data you see.
- `list_my_tenants` lists further organisations the user may access (for example a customer that
  granted access). Changing the active organisation is done in the DelegAIze app.

## The tenant's agents

Companies set up agents in DelegAIze with their own rules, processes (skills) and knowledge, such as
a sales agent with price lists or a mail triage agent.

1. `list_agents` shows them. If one is responsible for the user's request, read its
   `get_agent_bootstrap(agent_id)` and follow its rules and skills instead of inventing prices,
   templates or processes.
2. To hand work to an agent, use `delegate_task` with `to_agent_id` and a complete `message`
   (what to do, where to report). Report it to the user as "handed to <agent>", not as done, and
   check later with `get_delegation_status`.
3. Agents never send mail or change connected systems on their own: such actions wait for a human in
   DelegAIze. `list_pending_tool_calls` shows what is waiting; approval itself happens in the
   DelegAIze app.
4. `suggest_agents` proposes agents for a company that has none yet.

## CRM

- Find: `search_crm` (combinable filters over people and organisations), `list_leads` (search,
  status, category, campaign, score), `count_leads` (size of a segment), `list_contacts`,
  `list_accounts`.
- Details: `get_lead`, `get_contact`, `get_account`, `list_record_notes`.
- Change: `create_lead`, `update_lead`, `create_contact`, `update_contact`, `create_account`,
  `add_record_note`. Confirm with the user before changing existing records.
- Campaigns: `list_campaigns`, `get_campaign`.

## Todos, calendar, meetings

- `list_todos`, `create_todo` (title, due_at, priority, lead_id), `update_todo` (also to mark done).
- `list_calendar_events`, `find_free_time` (one or several people), `create_calendar_event`.
- `list_meetings`, `get_meeting_transcript` for recorded meetings.
- Times without a UTC offset are read in the user's timezone.

## Mail, documents, knowledge

- `list_emails`, `get_email` read the connected mailboxes; `list_drafts` shows drafts.
- `draft_message` drafts an email or letter for a lead. Nothing is sent from this plugin; sending
  happens in DelegAIze after a person approves it.
- `list_documents`, `get_document_text`, `search_knowledge` find stored documents and the company
  knowledge base; `add_knowledge` stores a new entry.

## Offers, invoices, contracts

- `list_offers`, `get_offer`, `draft_offer` (creates a draft offer, nothing is sent).
- `list_invoices`, `get_invoice`.
- `list_contracts`, `get_contract`, `list_deadlines` (notice periods and other deadlines).

## Connecting systems

A new account starts empty. `list_integration_catalog` lists what can be connected (mail, calendar,
CRM/ERP, telephony and more), `list_my_integrations` what is connected, and
`request_integration_access` returns the link where the user connects a system. Never ask for or
accept passwords, API keys or tokens in the chat; credentials are entered only in DelegAIze.

## Connected systems

Once a system is connected in DelegAIze, the connector also offers its tools, named after the system:
for example `list_brevo_contacts`, `list_personio_persons`, `list_sap_sales_orders`,
`get_google_ads_metrics`, `list_clockin_projects` or `create_salesforce_record`. A tool of a system that is
not connected yet answers with what needs to be connected; then use `request_integration_access` for the link.
Read tools of connected systems can run freely; write tools change data in that system, so confirm with
the user first.

## Privacy

Data stays in the user's DelegAIze tenant. Quote only what the task needs. Privacy policy:
https://delegaize.innov-ai-tive.de/privacy-policy
