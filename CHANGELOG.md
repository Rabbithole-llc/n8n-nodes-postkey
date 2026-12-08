# Changelog

## 0.1.2

- **Note** (Video Edit: Update) moved into an **Update Fields** collection, like the other optional fields.

## 0.1.1

- Optional fields moved into an **Options** collection: **Close After** (Conversation: Reply), **Title** (Media:
  Upload) and **Any Length** (Video Edit: Create Shorts). Workflows built on 0.1.0 need these set again.
- The Postkey Trigger no longer shows a setup notice; its requirements are in the README.

## 0.1.0

- The Postkey node: posts (create, get, update, delete, schedule, unschedule), media upload, DM automations (from a
  template, update, publish, pause), contacts (find, tag), the Inbox (conversations, reply), approvals, the event log,
  social accounts and the profile.
- Video edits: create an edit, clone a style, create shorts from a long video, get, update, undo a change; and video
  edit templates: create from an edit, get, update, list formats.
- Posts, automations, contacts, conversations, video edits and templates are picked from a list or given by ID; social
  accounts and templates are dropdowns.
- The Postkey Trigger node: registers its own webhook when the workflow is switched on, deletes it when it is switched
  off, and checks every delivery's Standard Webhooks signature.
- The Postkey API credential: an agent key, checked with GET /api/v1/me.
