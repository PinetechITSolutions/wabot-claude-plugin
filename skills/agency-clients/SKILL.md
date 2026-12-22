---
name: agency-clients
description: "For agencies that manage WhatsApp for several businesses in Wabot: list client accounts, see which need attention, add a client, send a connect link, work inside one client's account and compare campaign results across clients. Use when the user mentions clients, client accounts, onboarding a client or agency reporting."
---

# Manage client accounts (agencies)

These tools are for logins with client management switched on in Wabot (Account type: Agency) and only work when the user signed in to Wabot through Claude. If it is off, the answer says how to switch it on; pass that on.

Each client has an account of its own: its own WhatsApp number, contacts, templates, plan and wallet. Nothing is shared between clients.

## See all clients

`list_clients` lists the client accounts, most urgent first: each client's WhatsApp number and its quality, plan and end date, wallet balance, messages in the last 30 days, the state of the latest connect link (sent, opened, expired, connected) and `needs_attention`.

For "which clients need attention?", group the answer by reason: no number yet, low number quality, plan ending soon, plan ended, wallet empty. Lead with what needs action today.

## Add a client

`add_client` needs only `name`, the client's business name. Optional: `business_type`, `country`, `currency` and `timezone` (they default to the agency's own), and `contact_name`, `contact_email` and `contact_phone` for the agency's records and for sending the connect link. The account is ready in about a minute.

Confirm the business name and country with the user before creating; do not invent contact details.

## Get the client's number connected

`send_client_connect_link` makes a link for one client. The client opens it, logs in with Facebook and connects their own WhatsApp number, without needing a Wabot login.

- The link works for 7 days and connects one number.
- A new link cancels the previous one, so do not make a second link while the client is using the first.
- The link is shown only in this answer. The answer includes a ready message and `share_on_whatsapp`, a link that opens WhatsApp with that message. `email_client: true` also emails it to the client's contact email.

Give the user the message to forward; Claude does not send it to the client itself unless asked.

## Work inside one client's account

`select_workspace` with the client's `account_id` switches the session to that client. Every later call (templates, contacts, campaigns, AI agent) then works on that client's account. Say clearly which client you are working in, and switch back or to the next client when done. `list_workspaces` shows the current one.

Before any send or launch, repeat the client's name in the confirmation, so a message meant for one client is never sent from another.

## Report across clients

`list_client_campaigns` returns each client's latest campaigns with sent, delivered, read, failed, link clicks, replies and read rate, plus totals. `days` sets the period (default 30, up to 90) and `per_client` how many campaigns each (default 3). It covers up to 25 clients per call.

Present a table with one row per client, then two or three observations. For one campaign in depth, switch to that client and use `get_campaign_results`.
