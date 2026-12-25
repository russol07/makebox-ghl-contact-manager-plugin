---
name: find-duplicates
description: Find duplicate GoHighLevel contacts, explain why they look like the same person, suggest which one to keep, and tag the others after approval. Use when someone asks about duplicates, doubles, the same person twice, merging contacts, or cleaning up the contact list, also in a pasted or uploaded list.
---

# Find duplicates

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the person sent. Add one short note in their language, outside any text they will copy: MakeBox is installed but not signed in, so finding and marking duplicates is paused. Claude: Customize → Connectors → makebox-ghl → Connect. Claude Code: `/mcp` → `makebox-ghl` → Authenticate. Say it once. Other cases: [connection](../../references/connection.md).

**There is no merging here.** Claude finds, explains and marks. The merge itself is done by a person in GoHighLevel. Whenever the person asks to merge or clean up, the first sentence of the answer, in the person's language, is: "I cannot merge contacts. I can find and mark them, and you merge them in GoHighLevel." Never write "merged".

## Read

A named person: search the name, the phone and the email with `query`, and check phone and email with `ghl_contacts_get_getduplicatecontact_a2b041dc`.

The whole list: read contacts newest first as in [searching contacts](../../references/searching-contacts.md), up to 500 without asking. Say how many of how many you compared. A double of an older contact outside this part is not found; say that too.

## Compare

- **Sure:** same phone after removing spaces, brackets and country code, or same email in small letters.
- **Likely:** same full name and one more match: city, company, address, or an email that differs in one letter.
- **Only similar:** same name and nothing else. Show these apart. Two people can have the same name.

A shared phone or email with different first names is often a family or a company. That is a question, not a duplicate.

## Suggest which to keep

Look at both with `ghl_contacts_get_getcontact_4470314e`, and at deals and visits if the choice depends on it. Keep the one with open deals, future visits or the longer history; otherwise the one with more filled fields; otherwise the older one. Give the reason in a few words. List what only the other one has: a second phone, an email, tags, notes. It should not get lost.

Do-not-disturb on one of them counts for both. Say so.

Show pairs in [the window](../../references/window.md) if this app can, else as a table: why, keep, other, what to carry over. The choice comes back in the chat.

## Mark

After the choice offer two steps, each with its own yes, following [before any change](../../references/approval.md) and [changing contacts](../../references/changing-contacts.md):

1. Add a tag such as `duplicate` to the contact that is not kept. Warn that a tag can start a workflow.
2. Copy missing values to the one that is kept, for example as a second phone.

Then say how to finish: open both in GoHighLevel, filter by the tag, and merge there. Do not offer to delete a contact: it takes the messages, deals and notes with it. If they insist, go on with [more GoHighLevel tools](../more-gohighlevel-tools/SKILL.md).

"Stop new doubles": `ghl_locations_get_getsubaccountformerlylocation_6999e859` shows in `settings` whether the location allows duplicate contacts. It is changed in the GoHighLevel settings.

Say "done" only when a read after the change shows it. Accepted but not shown there: say "accepted, not confirmed yet".

Asked to merge: check that the answer opens with "I cannot merge contacts", before any table.

Field names: [tools](../../references/tools.md). Not signed in: compare a pasted or uploaded list by the same rules, and add the short sign-in note from the top.

**End with next steps:** when the answer is ready, close it with one line of two short requests the person could type next, in their language, for example: You can also ask: "…" or "…". Take what fits this result; one of them may come from [another area](../../references/all-areas.md). Suggest only what a skill or tool here can do. This line replaces any other closing offer; if the window is shown, its `next` takes the place of the line. Leave it out while a change waits for a yes, when you had to ask a question, and after a refusal or an error. Not signed in: only what works from pasted text, before the sign-in note.

**Before you send the answer:** if there are no MakeBox tools and this conversation does not have the sign-in note yet, the answer must end with the short sign-in note from the top of this page, in the person's language, even when the work is complete without them.
