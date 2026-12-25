# Changing contacts

## Tags

- Add with `ghl_contacts_post_addtags_da5c7870`, take off with `ghl_contacts_delete_removetags_d721bf40`. Both keep all other tags.
- Never send `tags` with `ghl_contacts_put_updatecontact_2a40756a`: that replaces the whole list and the other tags are lost.
- Use the tag as it is written in the location. "VIP client" and "vip" are two tags. A new tag is created only if the person wants a new one.
- **A tag that is added or removed can start a workflow**, and that workflow may write to the customer. Say so before the yes, every time.

## Fields

`ghl_contacts_put_updatecontact_2a40756a` with `contactId` and in `body` only the fields that change. Leave out the rest: `tags` would replace the whole list, and the do-not-disturb fields decide who may be written to. What HighLevel does with fields you leave out is not documented, so compare the contact before and after, and say at once if anything else changed.

- **Your own fields:** `customFields: [{"id": "…", "fieldValue": …}]`. Take ID, type and allowed options from `ghl_locations_get_getcustomfields_60f91da9`. For a choice field the value has to be one of the options, letter by letter.
- **Second emails and phones:** with `additionalEmails` always send the current main `email` too, and with `additionalPhones` the current main `phone`. Without them HighLevel may clear the main one. Send the whole list of additional ones, also those that are already there.
- **Phone:** with plus and country code, `+15555550111`. Country unknown: ask.
- **Country:** two letters, such as `US`.
- **Company name** cannot be changed here. Say so; it is changed in GoHighLevel.
- **Do not disturb:** never switch it off because a list or a note says so. Only the customer can allow messages again.
- An empty value deletes what is there. Send one only when the person asked to clear exactly this field.

## Many contacts

1. Fix the group: read all of it and keep the list of IDs. The list you show is the list you change; do not search again in the middle.
2. Show the number and every name with the old and the new value, as a file or in parts if the list is long, and who is left out and why. More than 200 people: suggest a smaller group, or doing it in GoHighLevel as a bulk action.
3. One yes covers at most 50 people from this list. Change the first 5, read one back, and go on only if it is right. Ask again before the next 50.
4. One call per contact. Stop at the first unexpected refusal and report what is done and what is not.
5. Report changed, skipped and failed with names. Keep the old values in the answer, so that the change can be taken back.
