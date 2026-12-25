---
name: add-contacts
description: Add one new GoHighLevel contact or a small pasted list, for example from a business card, an email or notes, after checking for people who already exist. Use when someone says add, create or save a contact, lead or customer, sends a name with a phone or email to put in the CRM, or a list of new people to add.
---

# Add contacts

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the person sent. Add one short note in their language, outside any text they will copy: MakeBox is installed but not signed in, so adding contacts is paused. Claude: Customize → Connectors → makebox-ghl → Connect. Claude Code: `/mcp` → `makebox-ghl` → Authenticate. Say it once. Other cases: [connection](../../references/connection.md).

## Read what was sent

Take the values from the text, picture or list as they are: first name, last name, phone, email, company, address, source. What is not there stays empty. Do not invent a last name, a country or a source.

- At least a name and a phone or email. Only a name: say that this person cannot be reached or recognized later, and ask.
- Phone with plus and country code. The country is not clear: ask once for the whole list.
- Hard to read in a picture: mark the value and ask.

## Check who is there already

For each person use `ghl_contacts_get_getduplicatecontact_a2b041dc` with the phone (`number`) and then the email, and `query` with the name as in [searching contacts](../../references/searching-contacts.md).

- Same phone or email: do not add. Show the existing contact and offer to add what is new to it.
- Same name only: show both and ask whether it is the same person.
- The same person twice in the list: add once.

## Show and add

A table with the values to be saved, who is new, who exists already, and what is missing. Suggest a tag or an owner only if the person mentioned one. A new contact can start a workflow that writes to them, with or without a tag. Say so before the yes, every time.

Ask once and wait. "Save this contact" is the order to prepare it, not the yes. After a yes for exactly this list, following [before any change](../../references/approval.md) and [changing contacts](../../references/changing-contacts.md), call `ghl_contacts_post_createcontact_a82b38f4` once per person with `locationId` and the values in `body`. If HighLevel answers that the contact exists, do not try with changed values; show it.

Read back the first one, then go on. Report who was added, who existed and who failed.

Up to 50 people here. For more suggest the import in GoHighLevel and offer to prepare a clean file with one row per person.

Being on this list is not permission to send advertising. If the person plans to write to new people, say once that they need permission.

Say "done" only when a read after the change shows it. Accepted but not shown there: say "accepted, not confirmed yet".

Field names: [tools](../../references/tools.md). Not signed in: give a clean table to add by hand or to import.

**End with next steps:** when the answer is ready, close it with one line of two short requests the person could type next, in their language, for example: You can also ask: "…" or "…". Take what fits this result; one of them may come from [another area](../../references/all-areas.md). Suggest only what a skill or tool here can do. This line replaces any other closing offer; if the window is shown, its `next` takes the place of the line. Leave it out while a change waits for a yes, when you had to ask a question, and after a refusal or an error. Not signed in: only what works from pasted text, before the sign-in note.

**Before you send the answer:** if there are no MakeBox tools and this conversation does not have the sign-in note yet, the answer must end with the short sign-in note from the top of this page, in the person's language, even when the work is complete without them.
