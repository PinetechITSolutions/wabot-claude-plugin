---
name: whatsapp-contacts
description: "Find, add, import and tag WhatsApp contacts in Wabot. Use when the user wants to look up a contact, add or import contacts, organise contacts with tags, or find contacts by country, date added or last message."
---

# Manage WhatsApp contacts in Wabot

## Find

- `find_contact` looks up one contact by phone number.
- `search_contacts` finds contacts by `search` (name, phone or email), `tag`, `country_code`, `never_messaged`, `no_messages_since`, `created_after` and `created_before` (dates as `YYYY-MM-DD`). It returns `total` and up to 200 contacts per page with their tags.
- `list_tags` lists every tag with the number of contacts that carry it.

A contact who hides their number behind a WhatsApp username has no phone number but a `whatsapp_user_id`. Use the `contactId` for such a contact in every later call.

## Add

- `create_contact` adds one contact if it does not already exist. Give the phone with country code.
- `import_contacts` adds up to 200 at once as `[{name, phone, email, tags}]`. Existing numbers are updated (missing name or email filled in, tags added) and new ones created. The answer reports `created`, `updated` and `skipped`; numbers that are too short are skipped. For longer lists, import in batches of 200.

Before importing, check the list with the user: every phone needs a country code, and everyone on it must have agreed to hear from the business on WhatsApp.

## Tag

Tags are how Wabot groups contacts, and how campaigns choose their audience.

- `tag_contacts` with `contact_ids` or `phones` tags specific people.
- `tag_contacts` with `match` tags everyone who fits the same filters `search_contacts` takes, up to 20,000 in one call. For example, the tag `uae-customers` with `country_code` 971 in `match` tags every contact with a UAE number.

The tag is created if it is new. Check `list_tags` first and reuse an existing tag where one fits. Count the matches with `search_contacts` and tell the user the number before a bulk tag. `match` with `all` set to true tags every contact; confirm before using it.

## Care with personal data

Contacts are personal data. Show only what the user asked for, do not export whole lists into the conversation when a count answers the question, and never guess a phone number.
