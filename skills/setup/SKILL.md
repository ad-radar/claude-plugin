---
name: setup
description: First-time setup for Ad Radar in Claude Code. Explains how to sign in to the Ad Radar MCP server (/mcp, pick ad-radar, Authenticate), checks that the tools answer, and shows what works without an account (trending_ads) and how to buy a plan from the chat (start_purchase opens a Stripe checkout the user pays; Claude never sees the card). Use when the user asks how to connect or set up Ad Radar, when an Ad Radar tool returns "Missing API token", token_missing, 401 or a plan error, or when no Ad Radar tools are available.
when_to_use: Requests like "set up Ad Radar", "connect Ad Radar", "Ad Radar is not working", "do I need an account", "how do I sign in to Ad Radar", "buy Ad Radar", or any Ad Radar tool call that fails on authentication.
argument-hint: "[optional: what you want to do once connected]"
allowed-tools: mcp__plugin_ad-radar_ad-radar__trending_ads mcp__plugin_ad-radar_ad-radar__get_plans mcp__plugin_ad-radar_ad-radar__list_taxonomy mcp__plugin_ad-radar_ad-radar__check_purchase
---

# Ad Radar setup

Get the user from "plugin installed" to "Ad Radar tools answer" in as few steps as possible. Do not ask for an API key: Claude Code signs in with OAuth.

## What the user is connecting

- Ad Radar is a library of winning Meta ads (Facebook and Instagram only), each with at least $50k of estimated spend. The spend figure is modeled on public engagement in the Meta Ad Library: it is an estimate, never a real budget.
- Every ad is tagged on ten dimensions: hook pattern, hook mechanism, narrative angle, reader awareness, proof level, production format, video type, landing page type, niche and CTA type. Video transcripts are searchable.
- The MCP server is `https://app.ad-radar.dev/api/mcp` (Streamable HTTP). This plugin registers it as the server `ad-radar`.
- The tools only read Ad Radar data. They cannot see or change the user's own Meta ad account.

## Tool names

With this plugin the tools are named `mcp__plugin_ad-radar_ad-radar__<tool>`. If the user connected Ad Radar another way (for example `claude mcp add` or a claude.ai connector), the same tool names appear with a different prefix. Use whichever is available.

## Steps

1. **Check the connection.** Call `list_taxonomy` (needs an account).
   - It returns the ten dimensions: the user is connected. Say so in one line and go to step 5.
   - It fails with `Missing API token`, `token_missing`, 401 or "needs authentication": go to step 2.
   - It fails with a plan or subscription error: the account has no active plan or trial. Go to step 4.
   - No Ad Radar tools exist at all: either the server is waiting for sign-in, or the plugin is not loaded. Ask the user to type `/mcp`. If `ad-radar` shows "needs authentication", go to step 2 (until sign-in, Claude Code does not expose any of the server's tools, the no-account ones included). If `ad-radar` is not in the list, tell the user to run `/plugin`, check that `ad-radar` is installed and enabled, then run `/reload-plugins` or restart Claude Code. If a server named `ad-radar` was also added by hand with `claude mcp add`, suggest keeping only one so the tools are not listed twice.

2. **Authenticate.** Give the user these exact steps:
   1. Type `/mcp`.
   2. Pick `ad-radar` (it may be listed as `plugin:ad-radar:ad-radar`).
   3. Choose **Authenticate**. A browser window opens.
   4. Sign in to Ad Radar and approve the connection. There is no token to copy.
   5. Come back to Claude Code. Then retry step 1.

   The sign-in gives Claude Code read-only access to the library through the MCP server. Access tokens last one hour and refresh automatically; the user can revoke the connection at any time in Ad Radar under Settings, API.

3. **If the browser does not open or sign-in fails:** point to https://ad-radar.dev/support. Do not suggest pasting tokens into the chat.

4. **No account or no active plan.** Explain the choice in two or three lines, then act only on what the user asks:
   - **Look first, no account:** call `trending_ads` (optional `niche` slug such as `pet`, `skin`, `sleep`, `weight`, `beauty`; `limit` 1 to 8). Show for each ad: brand, the opening line (first line of the transcript), estimated spend labeled "estimated", days running, and the Ad Library link. This is the only research tool that works without an account.
   - **See the plans:** call `get_plans` and list each plan with its price and what it includes, as returned. Do not quote prices from memory.
   - **Buy from the chat:** only when the user says they want to buy or start the trial, call `start_purchase` with the plan id they chose (`membership`, `agency`, `api-builder` or `api-scale`; for `membership` the default offer is the 7-day trial). Pass `email` only if the user gave it. Give the user the `checkout_url`. The user pays on Stripe's page with their own card, Apple Pay or Google Pay. You never see or enter payment details, and the call itself charges nothing.
   - **After they say they paid:** call `check_purchase` with the `checkout_id` and `claim_token` from `start_purchase`.
     - `ready`: an API key is returned once. Tell the user that in Claude Code they do not need it: they should sign in with step 2 instead. The key is for other MCP clients or the Data API; tell them to store it somewhere safe and do not repeat it later in the conversation.
     - `confirm_email`: the user signs in from the emailed link, then does step 2.
     - `awaiting_payment` or `processing`: wait for the user, then check again. Do not poll in a loop.
     - `expired`: offer to start a new checkout.
   - **If the Ad Radar tools are not reachable at all** (no account, so the user cannot sign in yet): the same no-account flow is available over plain HTTPS. Show real winning ads at https://ad-radar.dev/winning-ads. When the user asks to buy, send `POST https://app.ad-radar.dev/api/agent/checkout` with JSON `{"plan": "membership"}` (or `agency`, `api-builder`, `api-scale`; add `"email"` only if the user gave it), using curl or another HTTP tool, and give the user the `checkout_url` from the response. Keep the `claim_token` out of the chat output. After the user says they paid, call `GET <status_url>` with the header `Authorization: Bearer <claim_token>` and handle the statuses as above. Then do step 2. The contract is documented at https://ad-radar.dev/agents.

5. **Confirm and hand off.** Once `list_taxonomy` answers, tell the user what they can ask next and which skills fit:
   - `/ad-radar:write-ad-from-winners` to write a new ad for their product from the closest winning ads.
   - `/ad-radar:competitor-ad-research` to see what a competitor or a niche is scaling.
   - `/ad-radar:weekly-winners-brief` for a short briefing on what is new and winning in their niche this week.
   - `/ad-radar:swipe-a-winner` to turn one winning ad into a brief for their product.

   If the user passed a goal in `$ARGUMENTS`, continue with the matching skill.

## Output format

Short and practical:

```
Ad Radar: <connected | needs sign-in | no active plan>
Next step: <one instruction, or the numbered sign-in steps>
<optional: trending ads list, plans list, or checkout link>
```

## Limits to state when relevant

- Meta ads only (Facebook and Instagram). No TikTok, Google or YouTube ads.
- Only winners: ads under $50k of estimated spend are not in the library.
- Spend is estimated from public engagement. Always label it "estimated".
- An active plan or the 7-day trial is required for every tool except `trending_ads`, `get_plans`, `start_purchase` and `check_purchase`.
