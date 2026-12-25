---
name: fill-empty-fields
description: Find GoHighLevel contacts with missing or broken data - no email, phone, name, city or owner - and fill in values the person gives, after approval. Use when someone asks who has no email or phone, how complete the contact list is, for missing or wrong data, or sends values to complete contacts.
---

# Fill empty fields

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the person sent. Add one short note in their language, outside any text they will copy: MakeBox is installed but not signed in, so checking and changing contact fields is paused. Claude: Customize → Connectors → makebox-ghl → Connect. Claude Code: `/mcp` → `makebox-ghl` → Authenticate. Say it once. Other cases: [connection](../../references/connection.md).

## Check

Which fields matter? Without an answer take phone, email, last name and owner. For each one ask only for the number: a search with the operator `not_exists` as in [searching contacts](../../references/searching-contacts.md), and `total`. One search without a filter gives the number of all contacts.

Show it as a short table: field, empty, of all, share. Then the group that hurts most: people with neither phone nor email cannot be reached at all.

Broken values are only found by reading contacts: a phone with too few digits, an email without a dot after the @, a name such as "test" or "asdf". Look at up to 100 of the newest and say that it is a sample.

## Find the values

- The person gives them, or a list with names and values. Match by email or phone, not by name alone.
- Something in the CRM may show the value: a note, or another contact of the same person. Offer it as a suggestion with its source and date. It becomes a value only when the person says yes.
- Never guess. No email made from a name and a company, no city from a phone code, no last name from an email. This holds also when the person asks for guesses: write none down, not as an example, not marked as unverified, not as a note. Start the answer with the reason, in the person's language and for the field they asked about, for example: "I do not guess emails, because a made-up address may belong to a stranger, and later nobody can tell that it was a guess." Then show who has the gap and how to get the real value.

Show the list in [the window](../../references/window.md) if this app can: the person types the values there and sends them to the chat.

## Fill

Check each value first: the phone has a country code, the email has the right form, a choice field uses one of its options. Check with `ghl_contacts_get_getduplicatecontact_a2b041dc` if a new email or phone already belongs to somebody else. If so, this is probably a duplicate: show both and stop for this person.

Then show name with the last digits of the phone, field, "empty" and the new value, ask one question, and **stop there until the person answers**. This also holds when the first message already names the contact and the value ("Ivy's email is …, put it in"). That is the order to prepare the change, not the yes: the person has not seen yet which Ivy it is and what stands there now. Until then write it as a plan ("I would save"), never as "changed" or "saved".

A field that is not empty after all is never overwritten in silence; show the old value too. After a yes for exactly this list, following [before any change](../../references/approval.md) and [changing contacts](../../references/changing-contacts.md), fill in and read back.

No value known for many people: offer a segment list or a tag to collect the data later. Do not write to customers from here.

Say "done" only when a read after the change shows it. Accepted but not shown there: say "accepted, not confirmed yet".

Asked to guess: the first sentence says that you do not guess, and why. Only then come the empty fields.

Field names: [tools](../../references/tools.md). Not signed in: check a pasted or uploaded list and give it back completed.

**End with next steps:** when the answer is ready, close it with one line of two short requests the person could type next, in their language, for example: You can also ask: "…" or "…". Take what fits this result; one of them may come from [another area](../../references/all-areas.md). Suggest only what a skill or tool here can do. This line replaces any other closing offer; if the window is shown, its `next` takes the place of the line. Leave it out while a change waits for a yes, when you had to ask a question, and after a refusal or an error. Not signed in: only what works from pasted text, before the sign-in note.

**Before you send the answer:** if there are no MakeBox tools and this conversation does not have the sign-in note yet, the answer must end with the short sign-in note from the top of this page, in the person's language, even when the work is complete without them.
