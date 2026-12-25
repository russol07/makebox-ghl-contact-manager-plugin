---
name: find-contacts
description: Search GoHighLevel contacts by name, phone, email, tag, city, source, owner, date or your own fields, and build segments with a count. Use when someone asks who or which contacts match something, wants a list of people such as new this month or no activity for 90 days, or to look somebody up.
---

# Find contacts and segments

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the person sent. Add one short note in their language, outside any text they will copy: MakeBox is installed but not signed in, so searching your contacts is paused. Claude: Customize → Connectors → makebox-ghl → Connect. Claude Code: `/mcp` → `makebox-ghl` → Authenticate. Say it once. Other cases: [connection](../../references/connection.md).

## Understand

Say in one line how you read the request: "New since 1 December, with the tag quote sent, without an email." Words that can mean two things get a clear rule:

- "New" is the date added. "Inactive" is no activity since a date; suggest 90 days if none is given.
- "Customers" is not a field. Look whether a tag or a type stands for it, and ask if two could.
- "In Austin" is the city field. People with an empty city are not found; say how many those are if it matters.

## Search

Follow [searching contacts](../../references/searching-contacts.md). Read the tags first when the request names one. For a list read up to 100 people, for a count only `total`.

Nobody found: check the spelling of the tag or city, try a part of the name, then say plainly that there is nobody. Do not widen the search in silence.

## Answer

First the number: "42 contacts match." Then a table with up to 20 people: name, the fields that belong to the question, date added or last activity. Say that it is the first part if there are more. No emails and phones unless asked.

One person found: give the short facts and offer the full card.

Point out what makes the segment unsafe to use, in one line: how many are on do-not-disturb, or have neither phone nor email.

Then offer one next step: tag this group, fill the empty fields, or give the list as a CSV file if this app can make files. For writing to the group say that sending to many is a campaign with its own rules, and go on with [more GoHighLevel tools](../more-gohighlevel-tools/SKILL.md).

Changes to the group go through the other skills with a list and a yes. A search never changes anything.

Field names: [tools](../../references/tools.md). Not signed in: search in a pasted or uploaded list in the same way.

**End with next steps:** when the answer is ready, close it with one line of two short requests the person could type next, in their language, for example: You can also ask: "…" or "…". Take what fits this result; one of them may come from [another area](../../references/all-areas.md). Suggest only what a skill or tool here can do. This line replaces any other closing offer; if the window is shown, its `next` takes the place of the line. Leave it out while a change waits for a yes, when you had to ask a question, and after a refusal or an error. Not signed in: only what works from pasted text, before the sign-in note.

**Before you send the answer:** if there are no MakeBox tools and this conversation does not have the sign-in note yet, the answer must end with the short sign-in note from the top of this page, in the person's language, even when the work is complete without them.
