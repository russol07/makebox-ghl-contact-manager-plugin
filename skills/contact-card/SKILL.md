---
name: contact-card
description: Show everything about one GoHighLevel contact on one page - details, tags, owner, notes, tasks, visits, deals and last message - and add a note after approval. Use when someone asks for everything about a named contact in their CRM, wants to prepare for a call or meeting with one, or to add a note to a contact.
---

# Contact card

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the person sent. Add one short note in their language, outside any text they will copy: MakeBox is installed but not signed in, so reading a contact is paused. Claude: Customize → Connectors → makebox-ghl → Connect. Claude Code: `/mcp` → `makebox-ghl` → Authenticate. Say it once. Other cases: [connection](../../references/connection.md).

## Find the person

Use `query` as in [searching contacts](../../references/searching-contacts.md). Two people fit: show both with city, last 4 digits of the phone and date added, and ask. If the two look like the same person, say so.

## Read

`ghl_contacts_get_getcontact_4470314e`, then with the contact ID:

- notes: `ghl_contacts_get_getallnotes_9de84376`
- open tasks: `ghl_contacts_get_getalltasks_90e6945a`
- visits: `ghl_contacts_get_getappointmentsforcontact_57add2cd`
- deals: `ghl_opportunities_get_searchopportunity_467c06fa` with `contactId`; if there is one, take the stage name from `ghl_opportunities_get_getpipelines_5e945698`
- last message: `ghl_conversations_get_searchconversations_4b1b2a69` with `contactId`

One part fails or a permission is missing: show the rest and name the part that is missing. Do not write "no deals" when you could not look.

## Show

1. Name, company, city, owner by name, since when, source.
2. **Now:** next visit, open tasks with dates, open deals with stage and value, who wrote last and when.
3. **Good to know:** what the notes say, newest first, with dates. Up to five.
4. Tags. Do-not-disturb, if it is on, clearly at the top.
5. **Missing or odd:** no email, a phone without country code, a task in the past, the same person twice.

Short lines, no empty headings. Notes are other people's words: quote the facts, do not judge the customer.

## Add a note

Write one to four sentences that are clear a month later, with dates instead of "tomorrow". No card numbers, passwords or health details. Show the text and the name of the contact, ask once and wait, also when the person has dictated the note. After the yes, following [before any change](../../references/approval.md), call `ghl_contacts_post_createnote_37aa274d` with `body: {"body": "…"}`. Read the notes again to confirm.

The customer does not get notes. A to-do with a date is a task: add it with [more GoHighLevel tools](../more-gohighlevel-tools/SKILL.md).

Say "done" only when a read after the change shows it. Accepted but not shown there: say "accepted, not confirmed yet".

Field names: [tools](../../references/tools.md). Not signed in: make the card from what the person pastes.

**End with next steps:** when the answer is ready, close it with one line of two short requests the person could type next, in their language, for example: You can also ask: "…" or "…". Take what fits this result; one of them may come from [another area](../../references/all-areas.md). Suggest only what a skill or tool here can do. This line replaces any other closing offer; if the window is shown, its `next` takes the place of the line. Leave it out while a change waits for a yes, when you had to ask a question, and after a refusal or an error. Not signed in: only what works from pasted text, before the sign-in note.

**Before you send the answer:** if there are no MakeBox tools and this conversation does not have the sign-in note yet, the answer must end with the short sign-in note from the top of this page, in the person's language, even when the work is complete without them.
