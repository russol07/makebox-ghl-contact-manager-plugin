---
name: change-many-contacts
description: Add or remove tags and change fields such as owner, city or source for one or many GoHighLevel contacts, with old and new values shown first, after approval. Use when someone wants to tag or untag people, assign contacts to a colleague, correct a contact, or make a bulk change.
---

# Change tags and fields

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the person sent. Add one short note in their language, outside any text they will copy: MakeBox is installed but not signed in, so changing contacts is paused. Claude: Customize → Connectors → makebox-ghl → Connect. Claude Code: `/mcp` → `makebox-ghl` → Authenticate. Say it once. Other cases: [connection](../../references/connection.md).

## Fix the group

One person: find them, and ask if two fit. A group: turn the words into a filter as in [searching contacts](../../references/searching-contacts.md) and read everyone in it, not only the first page. Say how you read the request and how many people it is.

"Everybody" or "all contacts" is a group too. Name the full number and ask what the change is for before you go on.

## Prepare

Read [changing contacts](../../references/changing-contacts.md).

- **Tags:** compare with the list of existing tags. A tag that is nearly the same already exists: suggest that one. People who have the tag already are left out.
- **Renaming a tag:** add the new one to everybody who has the old one, check, then take the old one off. Warn that workflows and lists that use the old name will not follow.
- **Owner:** the new owner needs a user ID. Take it from a contact they already own, and check the name with `ghl_users_get_getuser_e827a925`. Not found: ask for the name of a contact this colleague owns.
- **Fields:** only the ones asked for.

Leave out by yourself, and say so: only people who already have the value. Everybody else the person asked for stays in the list and in the number. Mark people on do-not-disturb in the list and offer to leave them out; do not take them out on your own.

## Show and ask

- what changes, in one sentence;
- how many people, and every name;
- old value and new value;
- that adding or removing a tag can start workflows, and that these may write to customers.

One question, then wait. An order that names everything ("set the city of Jon to Denver") is still not the yes, because the person has not seen the old value. A yes counts for this list only, and for at most 50 people of it.

## Do

Following [before any change](../../references/approval.md): the first 5, read one back, then the rest of the approved 50, one call per contact. Ask again before the next group. Never replace the whole tag list of a contact.

Report how many were changed, skipped and failed, with names for the last two. Say how to take it back, and offer to do so.

Taking a tag off people is done here. Deleting contacts, or deleting a tag from the whole location, has no ready steps: go on with [more GoHighLevel tools](../more-gohighlevel-tools/SKILL.md).

Say "done" only when a read after the change shows it. Accepted but not shown there: say "accepted, not confirmed yet".

Field names: [tools](../../references/tools.md). Not signed in: change a pasted list and give it back, ready to import.

**End with next steps:** when the answer is ready, close it with one line of two short requests the person could type next, in their language, for example: You can also ask: "…" or "…". Take what fits this result; one of them may come from [another area](../../references/all-areas.md). Suggest only what a skill or tool here can do. This line replaces any other closing offer; if the window is shown, its `next` takes the place of the line. Leave it out while a change waits for a yes, when you had to ask a question, and after a refusal or an error. Not signed in: only what works from pasted text, before the sign-in note.

**Before you send the answer:** if there are no MakeBox tools and this conversation does not have the sign-in note yet, the answer must end with the short sign-in note from the top of this page, in the person's language, even when the work is complete without them.
