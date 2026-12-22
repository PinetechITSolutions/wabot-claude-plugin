---
name: whatsapp-forms
description: "Build, publish and send WhatsApp Flows (forms that open inside the chat) in Wabot, and read what customers submitted. Use when the user wants a form, survey, lead form, booking request or sign-up inside WhatsApp, or asks for the answers customers gave."
---

# WhatsApp Flows: forms inside the chat

A WhatsApp Flow is a form the customer fills in without leaving WhatsApp. In Wabot these tools build the form; they are different from workflows (automations), which are covered by the `whatsapp-automations` skill.

## 1. Design it with the user

Agree the fields first: what to ask, which are required, and the choices for any dropdown. Keep it short; every extra field loses people. Do not ask for sensitive data such as card numbers, sign-in details or ID documents.

## 2. Create a draft

- `list_whatsapp_flow_categories` shows the categories Meta allows (lead generation, survey, contact us and others).
- `list_whatsapp_flow_field_types` shows the field types (heading, text input, dropdown, footer and others) with their properties.
- `create_whatsapp_flow` with `name`, a category and `fields` creates a single-screen form as a **draft**. Use `fields` for an ordinary form; `screens` is for several screens. `footerLabel` sets the submit button's text.

Check existing forms with `list_whatsapp_flows` before creating a near-duplicate. `update_whatsapp_flow` changes a draft.

## 3. Publish

`publish_whatsapp_flow` makes the form sendable. **A published Flow cannot be edited.** Show the user the final field list and get a yes before publishing. To change a published form, create a new one; `deprecate_whatsapp_flow` retires the old one (a draft is deleted, a published Flow is deprecated).

## 4. Send

`send_whatsapp_flow` sends a message with a button that opens the form. It is a real WhatsApp message and cannot be unsent, so confirm the recipient and the text first.

- `to` (phone) or `contactId`, the flow (`flow_id`, `id` or `flow_name`), `body` (the text above the button, up to 1,024 characters) and optionally `cta` (button label, up to 30 characters).
- It works only inside the 24-hour customer-care window. If the answer has `window_open: false`, the customer needs a template with a Flow button instead: create it with `create_template`, wait for approval, then `send_template_message`.

## 5. Read the answers

`list_whatsapp_flow_responses` lists what customers submitted: contact, time and the answers by field name. Filter by flow, by contact, and by period (`days`, default 30, up to 90, or `since`).

Summarise the answers as a table. They are customers' personal data; show what the user asked for and nothing more.
