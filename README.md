# Contact Manager for GoHighLevel

Find the right people in GoHighLevel, see everything about one of them, and clean up the list without risky mass changes.

## What you can do

- **Find people and segments.** "New contacts this month without an email" or "everybody with the tag quote sent in Austin".
- **Show one contact card.** Details, tags, notes, tasks, visits, deals and the last message on one page.
- **Spot duplicates.** Claude explains why two contacts look like the same person and which one to keep, and can tag the other one.
- **Fill empty fields.** See who has no phone, email or city, and fill in what you know.
- **Change many safely.** Tags and fields for a group: first the list with every name, the old and the new value, then a small first part, then the rest, at most 50 people for one yes.
- **Add contacts.** One person or a pasted list, checked for people you already have.

## Try it

- "Show me everything about Maya Rowe."
- "Find duplicate contacts from the last 3 months."
- "Who has no email address?"
- "Add the tag spring offer to everybody in Austin."

## The window in the chat

Pairs that look like the same person, side by side, with the one to keep marked. A second tab shows contacts with empty fields and a place to type the missing value. It appears where the app can show an artifact or an inline visual; elsewhere you get a normal table or list. The window itself changes nothing. Its button hands your choice back to the chat.

## What it changes

Searching and showing change nothing. Before a change you see names, old values and new values. After your yes Claude changes the contacts one by one and checks them. A new contact, or a tag that is added or removed, can start an automation in GoHighLevel, so Claude says so first.

The plugin connects to the MakeBox server at `https://mcp.makebox.ai/ghl/mcp`. The same connection has more tools than this plugin uses, for other parts of GoHighLevel, also ones that send, change and delete. The skills here do not use them, and Claude is told to show you every change and ask first.

## What you need

A MakeBox account with your GoHighLevel location connected. Without it Claude can check a pasted or uploaded contact list for duplicates and gaps.

Sign in once: in Claude open Customize, Connectors, makebox-ghl, Connect. In Claude Code use `/mcp`, choose `makebox-ghl`, then Authenticate. Signing in does not start a plan; working with your CRM needs one. Then connect your location in your account with its Location ID and a Private Integration Token. Enter the token only there, never in the chat. Your account: https://mcp.makebox.ai/account/

This plugin is part of MakeBox for GoHighLevel and uses the same account as the other MakeBox plugins for GoHighLevel. Choose this one for the contact list itself. For answering people use Conversations & SMS or Lead Follow-Up, for deals Sales Pipeline, for to-dos Task Manager.

## Data

Every request and every answer passes through the MakeBox server, including message texts and contact details, with the access you gave your location. Claude asks only for what the task needs. What Claude reads, such as names, phone numbers, emails, addresses, tags, notes, tasks, visits, deals and the last message, becomes part of your conversation with Claude. The plugin contains no scripts that run on your computer, no hooks and no keys. The window is one HTML page with no outside requests. See the [privacy policy](https://mcp.makebox.ai/account/privacy-ghl.html) and [terms](https://mcp.makebox.ai/account/terms-ghl.html).

## Good to know

This plugin does not merge or delete contacts. It finds duplicates, explains them and marks them, and you merge them in GoHighLevel. Large lists are read and changed in parts.

Help: https://mcp.makebox.ai/account/support-ghl.html

MakeBox is independent and is not endorsed by HighLevel. Compatibility and feature availability depend on the underlying agency and provider settings.
