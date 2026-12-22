---
name: whatsapp-automations
description: "Create and manage Wabot workflows that reply automatically on WhatsApp when a customer sends a keyword or taps a button. Use when the user wants an auto-reply, keyword reply, welcome message, menu, multi-step chat flow or other WhatsApp automation, or wants to see or switch off existing workflows."
---

# WhatsApp automations (workflows)

A workflow in Wabot (Automation > Workflows in the app) reacts to something a customer does, such as sending a message that contains a word, and answers with an approved template. A workflow that matches a message answers before the AI agent does.

## Look first

- `list_workflows` lists the account's workflows with their steps; filter with `search` or `isActive`.
- `preview_workflow_schematic` returns a diagram and a step list for one workflow. Use it to show the user what exists or what was just built.
- `get_workflow` returns the full detail of one workflow.
- `list_workflow_triggers` and `list_workflow_actions` list what a workflow can react to and what it can do. Call them before building.

## Build a keyword reply

`create_simple_autoflow`: when an incoming text message matches, send an approved template.

- `name`: a clear name.
- `matchText` and `matchOperator`: `equal_to`, `includes`, `starts_with`, `not_equal_to` or `not_includes`. Prefer `includes` for a keyword, so "price?" and "Price please" both match.
- `templateName`: an **approved** template (`list_templates`). If none fits, create one first and wait for approval.
- `variables`: values for the template's placeholders.
- `delaySeconds`: optional wait before the reply.
- `mediaUrl`: for a template with a media header.
- `activate`: workflows are created **switched off** unless this is `true`.

## Build a multi-step conversation

`create_chained_autoflow` creates 2 to 10 steps in one call. The first step is usually a keyword that sends a template with buttons; each later step answers the button the customer tapped (its `matchText` is the button's title) with another template. `append_autoflow_child` adds a step to an existing workflow, and `update_simple_autoflow` changes a step.

Plan the conversation with the user as a short list before building: what the customer sends, what they get, which buttons, and what each button leads to. Every step needs its own approved template.

## Switch on, confirm, test

1. Build with the workflow off, then show the user the plan with `preview_workflow_schematic`.
2. A live workflow messages real customers. Get a clear yes, then `set_workflow_status` with `isActive: true`.
3. Ask the user to send the keyword from their own phone and check the reply with `get_messages`.

`set_workflow_status` with `isActive: false` switches a workflow off at once.

## Avoid

- Keywords so common they fire on ordinary messages ("hi", "ok") unless that is the intent.
- Two workflows that match the same message.
- Marketing content in replies to people who did not ask for it.
