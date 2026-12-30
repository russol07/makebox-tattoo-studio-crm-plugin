---
name: account-and-setup
description: Answer questions about what this plugin needs to work, namely the MakeBox account, its plan and a CRM. Use when someone has no GoHighLevel or no CRM yet, asks how to start or connect a location, sends a token, wants to change, upgrade, pay or cancel their MakeBox plan or find MakeBox invoices, or asks how to add this or another MakeBox plugin to Claude, Claude Code, ChatGPT or Codex. Not for invoices, plans or subscriptions the person sells to customers.
---

# Account and setup

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the person sent. Add one short note in their language, outside any text they will copy: MakeBox is installed but not signed in, so working in your CRM is paused. Claude: Customize → Connectors → makebox-ghl → Connect. Claude Code: `/mcp` → `makebox-ghl` → Authenticate. Say it once. Other cases: [connection](../../references/connection.md).

Answer only what they asked, briefly, in their language, with the exact place and its link. The person buys, changes or cancels a plan in the account, never you. Do not name amounts, discounts or free days from memory: the pages show the current ones.

There is one MakeBox account with two pages. The sign-in is the same, so nobody needs a second account:

- **Studio page**, https://mcp.makebox.ai/account/tattoo/: the two tattoo plans, for people who take their CRM from MakeBox.
- **General page**, https://mcp.makebox.ai/account/: the connector alone, for people with their own GoHighLevel, and agencies.

If you do not know which one fits, ask one question: do they already have GoHighLevel or another CRM built on it?

## No GoHighLevel or no CRM yet

The plugin works inside a CRM location on GoHighLevel. Without one Claude can still write replies and briefs and plan from pasted text, but never aftercare advice. Name both ways, a line or two each, without pushing one:

- **Their own GoHighLevel account.** They open it with HighLevel and pay HighLevel. Fits several businesses or an agency.
- **A tattoo plan from MakeBox.** A CRM built on HighLevel with the studio setup prepared, paid to MakeBox. Tattoo Essentials: a request form, artist calendars, deposits, reminders, the artist's own aftercare text, reviews. Tattoo AI Front Desk adds AI that answers calls, email campaigns and a website. What each has and what it costs: https://makebox.ai/tattoo-crm. They start it at https://mcp.makebox.ai/account/tattoo/#plans, together with the connector to Claude.

Always add two facts: the CRM and the MakeBox connector to Claude are two separate subscriptions, and MakeBox may earn a commission if they open HighLevel through the link on the page below.

Both side by side, no sign-in needed: https://makebox.ai/gohighlevel-plugins#new-crm. After a tattoo plan HighLevel sends the sign-in letter for the CRM, then they connect the location. With their own GoHighLevel they choose a plan on the general page first. If they already use GoHighLevel, LeadConnector or a white-label version of it, no new CRM is needed.

## Connect a location

1. Sign in and choose a plan: https://mcp.makebox.ai/account/tattoo/ for a tattoo plan, https://mcp.makebox.ai/account/ with their own GoHighLevel. All steps can be read before paying; saving a location needs a plan.
2. In the GoHighLevel location: Settings → Business Profile shows the Location ID.
3. In the same location: Settings → Private Integrations → create one with the permissions listed in the account under Connect, and copy the token. If the menu is missing, their agency admin has to allow it.
4. Enter both in the account under Connect: https://mcp.makebox.ai/account/tattoo/#connect?step=1, or https://mcp.makebox.ai/account/#connect?step=1 with their own GoHighLevel. Never in this chat.
5. Sign in from the assistant, pick the location, press Continue.

If they send a token or password here: do not repeat it, not even a part of it, and do not use it. Say that it is now in this chat, ask them to replace it in GoHighLevel, and to enter the new one only in the account.

If they say it is connected, check with `get_workspace_status`, then `get_location_summary`, and tell them which location answers.

## Plan, card, invoices, cancelling

With a tattoo plan, everything is on My plan, https://mcp.makebox.ai/account/tattoo/#plans:

- **Cancel the CRM:** the button on the card of the plan. It opens Stripe, where they confirm. Cancelled in the free days, nothing is charged for the CRM.
- **Card and invoices of the CRM:** the button next to it.
- **The connector to Claude:** its own card, Manage or cancel. The two are cancelled separately: without the connector the CRM stays, but Claude cannot work in it.
- **Switch between Tattoo Essentials and Tattoo AI Front Desk:** the button there writes to sales@makebox.ai. MakeBox switches it and tells them the price before anything is charged.

With their own GoHighLevel:

- **Change the plan:** Plans & billing, https://mcp.makebox.ai/account/#plans, then the button to upgrade or switch. It shows the exact amount before they confirm. Going from Location to Agency asks them to disconnect the location first and connect it again afterwards; their CRM data is not touched.
- **Card, MakeBox invoices, cancelling:** the same page, Manage subscription. It opens Stripe. A cancelled plan works until the end of the paid month, and nothing in the CRM is deleted.
- Colleagues are added under Home → Team.
- Their HighLevel account is a separate subscription, managed at HighLevel.

In both cases only the owner or an admin of the workspace can do this. Removing a plugin does not cancel anything. If a button is missing or they have an older MakeBox CRM, sales@makebox.ai cancels it on request.

## Add a plugin

- **Claude:** https://makebox.ai/gohighlevel-plugins → the plugin → Add to Claude. If it has no such button, it is not in the directory yet; its requests already work from here. Every MakeBox plugin for GoHighLevel uses the same account, location and plan, so another one costs nothing extra. Then sign in once: Customize → Connectors → makebox-ghl → Connect.
- **Codex:** the plugins are made for Claude, but the same connection works there. Settings → MCP servers → Add server, name `makebox-ghl`, type Streamable HTTP, address `https://mcp.makebox.ai/ghl/mcp`. Restart Codex and press Authenticate.
- **ChatGPT and other assistants:** the current steps are in the account under Connect, step 2: https://mcp.makebox.ai/account/#connect?step=2

## Not covered here

A refusal such as a missing plan, location or permission: [connection](../../references/connection.md). Work in the CRM: the other skills and [tools](../../references/tools.md). Anything else about their account: https://mcp.makebox.ai/account/support-ghl.html or sales@makebox.ai. Do not guess.

**Before you send the answer:** if there are no MakeBox tools and this conversation does not have the sign-in note yet, the answer must end with the short sign-in note from the top of this page, in the person's language, even when the work is complete without them.
