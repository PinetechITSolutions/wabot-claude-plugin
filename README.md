# WhatsApp Business by Wabot

Run WhatsApp Business from Claude with your [Wabot](https://wabot.shop) account: send approved templates and replies, manage templates and contacts, build forms and keyword automations, read customer conversations, and manage client accounts. The plugin connects Claude to the Wabot connector at `https://api.wabot.shop/mcp` and adds skills that teach Claude how WhatsApp Business messaging works: approved templates, the 24-hour customer-care window, Meta's template approval, consent, and confirming before anything is sent.

Wabot is a WhatsApp Business Platform tool by Pinetech IT Solutions. It is an independent product and is not affiliated with or endorsed by WhatsApp or Meta. You need a Wabot account with a connected WhatsApp Business number.

## What Claude can do with it

| Area | Tools |
| --- | --- |
| Account and setup | `get_account`, `list_channels`, `get_setup_status`, `get_plan_status`, `connect_whatsapp_number`, `get_billing_link`, `list_workspaces`, `select_workspace` |
| Templates | `list_templates`, `get_template`, `create_template`, `get_template_status`, `update_template` |
| Contacts | `find_contact`, `create_contact`, `search_contacts`, `import_contacts`, `list_tags`, `tag_contacts` |
| Messaging | `send_template_message`, `send_session_message` |
| Conversations | `list_recent_chats`, `get_messages`, `wait_for_reply`, `subscribe_replies`, `unsubscribe_replies`, `list_reply_subscriptions` |
| Campaigns | `list_campaigns`, `create_campaign_draft`, `launch_campaign`, `get_campaign_results` |
| WhatsApp Flows (forms) | `list_whatsapp_flows`, `get_whatsapp_flow`, `create_whatsapp_flow`, `update_whatsapp_flow`, `publish_whatsapp_flow`, `deprecate_whatsapp_flow`, `send_whatsapp_flow`, `list_whatsapp_flow_responses`, `list_whatsapp_flow_categories`, `list_whatsapp_flow_field_types` |
| Workflows (automations) | `list_workflows`, `get_workflow`, `preview_workflow_schematic`, `create_simple_autoflow`, `create_chained_autoflow`, `append_autoflow_child`, `update_simple_autoflow`, `create_master_workflow`, `set_workflow_status`, `list_workflow_triggers`, `list_workflow_actions` |
| AI agent | `get_ai_setup`, `set_ai_replies`, `list_ai_bots`, `create_ai_bot`, `update_ai_bot`, `add_ai_knowledge`, `list_ai_knowledge`, `remove_ai_knowledge` |
| Team | `get_team_performance`, `get_team_waiting_report` |
| Agency clients | `list_clients`, `add_client`, `send_client_connect_link`, `list_client_campaigns` |

Read-only tools run without a confirmation. Tools that send messages or change data ask for confirmation in Claude, and the skills tell Claude to show you the recipient and the exact text before any send. A sent WhatsApp message cannot be unsent.

## Skills

| Skill | Use it for |
| --- | --- |
| `get-started` | Checking what is set up, connecting a WhatsApp number, choosing a workspace, plan and billing questions |
| `whatsapp-outreach` | Sending a template or a reply to a customer, with the 24-hour window handled |
| `whatsapp-templates` | Writing templates that pass Meta's review, variables, approval and rejections |
| `whatsapp-contacts` | Finding, adding, importing and tagging contacts |
| `whatsapp-inbox` | Reading and summarising conversations and watching for replies |
| `whatsapp-forms` | Building, publishing and sending WhatsApp Flows, and reading the answers |
| `whatsapp-automations` | Keyword replies and multi-step workflows |
| `agency-clients` | Client accounts for agencies: add a client, connect link, reports across clients |

## Install

**From the Claude directory (claude.ai, Claude Desktop, Cowork, Claude Code).** Open the directory, find "WhatsApp Business by Wabot", add it, and sign in with your Wabot email and password when Claude asks.

**In Claude Code from this repository.**

```
claude plugin marketplace add PinetechITSolutions/wabot-claude-plugin
claude plugin install wabot@pinetech-wabot
```

Then run `/mcp` in a Claude Code session and sign in to Wabot when prompted.

**Without a marketplace.** Clone this repository and start Claude Code with `claude --plugin-dir ./wabot-claude-plugin`.

## Sign in

The first time Claude uses a Wabot tool it opens a Wabot sign-in page on `api.wabot.shop`. Enter the email and password you use at `app.wabot.shop`, pick the workspace Claude may use if you have more than one, and approve. Claude receives a token for that workspace only; your password is never shared with Claude or Anthropic. You can disconnect at any time from the connector settings in Claude.

Cursor, Codex and other MCP clients can also connect with the Client ID and Client Secret from Wabot under Account, Developer, Client Settings. See the [documentation](https://docs.wabot.shop/integrations/claude).

## Example prompts

- "What is set up on my Wabot account, and what should I do next?"
- "Find the contact with phone 919876543210 and send them the approved template `order_shipped` with the tracking link https://example.com/track/123."
- "List recent WhatsApp chats and tell me which customers are waiting for a reply."
- "Create a utility template called `appointment_reminder` that reminds the customer of their appointment time and location, then check whether Meta approved it."
- "Import these contacts and tag them `expo-leads`."
- "Build a short lead form in WhatsApp that asks for name, city and budget."
- "When someone sends the word PRICE, reply with my `price_list` template."

## More Wabot plugins

Focused plugins for one job each live at [PinetechITSolutions/wabot-claude-plugins](https://github.com/PinetechITSolutions/wabot-claude-plugins): WhatsApp Inbox by Wabot, WhatsApp Campaigns by Wabot and WhatsApp AI Agent by Wabot. They use the same connector, so installing them alongside this plugin gives Claude one set of Wabot tools.

## Data handling and privacy

- The plugin contains no code that runs on your machine. It declares one remote MCP server, `https://api.wabot.shop/mcp`, operated by Pinetech IT Solutions, and eight skills (plain Markdown).
- Claude sends tool calls to that server: the arguments you ask for (phone numbers, template names, message text) and the OAuth token for your Wabot workspace. The server answers with data from your own Wabot account. Nothing is sent to any other destination.
- Wabot stores messages, contacts and templates as part of your account, as described in the [Wabot privacy policy](https://wabot.shop/privacy-policy-2/). WhatsApp delivery is performed by Meta's WhatsApp Cloud API.
- Wabot keeps an audit log of tool calls (tool name, account, time) for security. It does not store your Claude conversation.
- Terms: [https://wabot.shop/terms-conditions/](https://wabot.shop/terms-conditions/).

## Privacy Policy

This plugin is governed by the Wabot privacy policy at [https://wabot.shop/privacy-policy-2/](https://wabot.shop/privacy-policy-2/). Data collected: the tool arguments you ask Claude to send and the results returned from your Wabot account. Usage and storage: processed by the Wabot API to perform the requested action; messages, contacts and templates are stored in your Wabot account. Third-party sharing: WhatsApp messages are delivered through Meta's WhatsApp Cloud API; no other third parties receive data. Retention: as set by your Wabot account and plan; OAuth tokens expire after one hour and refresh tokens after 60 days or when you disconnect. Contact: hello@wabot.shop.

## Support

Email [hello@wabot.shop](mailto:hello@wabot.shop) or read the [Wabot help center](https://docs.wabot.shop). Issues with this plugin can be opened in this repository.

## License

MIT. See [LICENSE](./LICENSE).
