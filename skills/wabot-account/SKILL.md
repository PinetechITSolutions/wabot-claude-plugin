---
name: wabot-account
description: "Get a Wabot account ready for WhatsApp Business work in Claude: check what is set up, connect a WhatsApp number, pick the right workspace and find the next step. Use when the user is new to Wabot, asks how to start or connect WhatsApp, asks about their plan, trial or limits, or when a tool answers that setup is required."
---

# Your Wabot account

## 1. See where the account stands

Call `get_setup_status` first. It reports what is set up (number, templates, contacts, automations, campaigns) and one `next_step`, with the prompt the user can ask for it. Follow that next step; do not hand the user a long checklist.

## 2. Connect a WhatsApp number

Nothing can be sent until a WhatsApp Business number is connected. `connect_whatsapp_number` returns a one-click link that signs the user in to Wabot and opens the connect page. Give the user the link and explain what happens:

- They log in with Facebook and choose or create a WhatsApp Business account.
- They can connect a new number, or a number already used in the WhatsApp Business app.
- Claude cannot do this step for them; it happens in their browser.

Afterwards, `get_account` or `list_channels` shows the connected number and its `whatsappPhoneId`.

## 3. Pick the workspace

One login can have several Wabot workspaces: the user's own accounts, an account they are a team member of, and client accounts for agencies. `list_workspaces` shows them and which is current. `select_workspace` switches; every later tool call works on that workspace. When there is more than one, say which workspace you are working in before changing anything.

## 4. First things worth doing

Suggest one, based on `next_step` and what the user wants:

- **Send a first message**: create a template and wait for Meta's approval (the `whatsapp-templates` skill), then send it (the `whatsapp-outreach` skill).
- **Bring in contacts**: the `whatsapp-contacts` skill.
- **Auto-reply to a keyword**: the `whatsapp-automations` skill.
- **Collect details with a form**: the `whatsapp-forms` skill.

## Plan, trial and billing questions

- `get_plan_status` gives the plan name, whether it is free or paid, the trial end date, the last 30 days of usage and a link to the pricing page. Prices are not in the answer; send the user to the linked page and do not quote prices from memory.
- `get_billing_link` returns a one-click link to the plans page or the wallet.
- WhatsApp message charges are set by Meta and billed for delivered template messages; replies inside the 24-hour window are free of Meta charges.

## If a tool says permission is missing

An answer with `required_grant` means the connection to Wabot lacks that permission. Suggest the user reconnect Wabot in Claude; if it still fails, Wabot support can check the account. The user reaches support from **Help** in the Wabot menu, and the contact details are also in this plugin's README. The agency client tools work only when the user signed in to Wabot through Claude.
