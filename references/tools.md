# Tools this plugin uses

Exact names on the MakeBox server. `*` marks a required field. For reading, send only the fields you need. For a tool that updates a record, read the record first; what to send and what to leave out stands at each tool and in the skill. Where neither says what to leave out, send back every value you read.

If a name is missing on the server, look for the same function with `search_api_catalog`. Do not guess a name. The connection has many more tools: for work in another area use the skill `more-gohighlevel-tools`. Never delete a location and never buy a phone number.

## Read

**`ghl_contacts_post_searchcontacts_421bca85`**: find contacts by text, filters and order; everything goes in `body`: `query`, `filters`, `sort`, `page`, `pageLimit`

- `body*` object

**`ghl_contacts_get_getcontact_4470314e`**: read one contact with all fields and tags

- `contactId*`

**`ghl_contacts_get_getduplicatecontact_a2b041dc`**: check if a contact with this phone or email exists

- `number`
- `email`

**`ghl_contacts_get_getallnotes_9de84376`**: read the notes of one contact

- `contactId*`

**`ghl_contacts_get_getalltasks_90e6945a`**: read the tasks of one contact

- `contactId*`

**`ghl_contacts_get_getappointmentsforcontact_57add2cd`**: read the visits of one contact

- `contactId*`

**`ghl_conversations_get_searchconversations_4b1b2a69`**: see the last message of one contact

- `contactId`
- `limit` number

**`ghl_opportunities_get_searchopportunity_467c06fa`**: see the deals of one contact

- `status` open|won|lost|abandoned|all
- `limit` number
- `contactId`

**`ghl_opportunities_get_getpipelines_5e945698`**: turn the stage ID of a deal into the name of the stage

- No fields.

**`ghl_users_get_getuser_e827a925`**: turn a user ID into a team member's name

- `userId*`

**`ghl_locations_get_gettags_296aa530`**: list all tags of the location

- No fields.

**`ghl_locations_get_getcustomfields_60f91da9`**: list your own contact fields with type and allowed options

- `model` contact|opportunity|all

**`ghl_locations_get_getsubaccountformerlylocation_6999e859`**: see if the location allows duplicate contacts

- No fields.

## Change, only after a yes

Each also needs `confirmation` with its own exact name. See [before any change](approval.md).

**`ghl_contacts_post_createcontact_a82b38f4`**: add one new contact

- In `body`: `firstName`, `lastName`, `email`, `locationId*`, `phone`, `address1`, `city`, `state`, `postalCode`, `website`, `timezone`, `tags` [string], `customFields` [{id*, key, fieldValue, field_value} | {id*, key, fieldValue, field_value} | {id*, key, fieldValue, field_value} | {id*, key, fieldValue, field_value}], `source`, `country`, `companyName`, `assignedTo`

**`ghl_contacts_put_updatecontact_2a40756a`**: change fields of one contact

- `contactId*`
- In `body`: `firstName`, `lastName`, `email`, `phone`, `address1`, `city`, `state`, `postalCode`, `website`, `timezone`, `customFields` [{id*, key, fieldValue, field_value} | {id*, key, fieldValue, field_value} | {id*, key, fieldValue, field_value} | {id*, key, fieldValue, field_value}], `source`, `country`, `assignedTo`, `additionalEmails` [{email*}], `additionalPhones` [{phone*, phoneLabel:Home|Work|Mobile|Landline}]
- Never send `tags` or the do-not-disturb fields here: they replace what is there. Leave out every other field that was not approved, with one exception: with `additionalEmails` always send the current main `email`, and with `additionalPhones` the current main `phone`. Compare the whole record afterwards.

**`ghl_contacts_post_addtags_da5c7870`**: add tags to one contact and keep the others

- `contactId*`
- In `body`: `tags*` [string]

**`ghl_contacts_delete_removetags_d721bf40`**: take named tags off one contact and keep the others

- `contactId*`
- In `body`: `tags*` [string]

**`ghl_contacts_post_createnote_37aa274d`**: add one note to a contact

- `contactId*`
- In `body`: `body*`, `title`
