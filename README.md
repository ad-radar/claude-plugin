# Ad Radar plugin for Claude Code

This plugin connects Claude Code to [Ad Radar](https://ad-radar.dev), a library of winning Meta ads, and adds ready-made workflows on top of its tools.

Ad Radar is an ad research tool built for AI agents. It holds only winning Facebook and Instagram ads: ads with at least $50k of estimated spend, modeled on public engagement in the Meta Ad Library. Every ad is tagged on ten dimensions (hook pattern, hook mechanism, narrative angle, reader awareness, proof level, production format, video type, landing page type, niche and CTA type) and video transcripts are searchable.

One install gives you:

- The Ad Radar MCP server (`https://app.ad-radar.dev/api/mcp`, Streamable HTTP, OAuth sign-in, no token to copy).
- Five skills that call the Ad Radar tools in the right order and return a fixed output format.

## Install

In Claude Code:

```
/plugin marketplace add <github-owner>/<repo>
/plugin install ad-radar@ad-radar
```

Replace `<github-owner>/<repo>` with the GitHub repository that hosts this folder. To install from a local copy instead, pass the folder path:

```
/plugin marketplace add /path/to/this/folder
/plugin install ad-radar@ad-radar
```

The same commands work from your shell:

```
claude plugin marketplace add <github-owner>/<repo>
claude plugin install ad-radar@ad-radar
```

Then sign in once:

1. Type `/mcp`.
2. Pick `ad-radar`.
3. Choose **Authenticate**, sign in to Ad Radar in the browser and approve.

Or run `/ad-radar:setup` and Claude walks you through it and checks the connection.

If you already added Ad Radar by hand with `claude mcp add ... ad-radar ...`, remove that entry (`claude mcp remove ad-radar`) so you do not have two servers with the same tools.

## Skills

| Skill | What it does | When to use it |
|-------|--------------|----------------|
| `/ad-radar:setup` | Checks the connection, walks you through sign-in, shows what works without an account (`trending_ads`) and how to buy a plan from the chat. | First run, or when a tool says it needs a token or a plan. |
| `/ad-radar:write-ad-from-winners` | From a product description or URL to a finished ad: calls `ad_brief`, reads the best reference with `get_ad`, and writes a timed script, alternative hooks, primary text and headline. Keeps the structure, changes every word. | You need a new video script or static ad for your product. |
| `/ad-radar:competitor-ad-research` | What a competitor or a niche is scaling: `search_ads`, `advertiser_hooks`, `winning_patterns`, `get_ad`. Short report with brand, opening line, estimated spend, days live and links. | Competitor teardown, category research. |
| `/ad-radar:weekly-winners-brief` | What is new and winning in your niche this week, as a one-screen briefing with three tests for a creative team. | Weekly creative planning. |
| `/ad-radar:swipe-a-winner` | Turns one ad (adKey or Ad Library link) into a brief and first draft for your product with `get_swipe_prompt`, or explains why the ad works. | You found an ad you want to adapt. |

Claude also picks these skills on its own when your request matches. You can always ask in plain words, for example "write a 30-second UGC ad for my calming chews for anxious dogs".

## Tools

The plugin registers the MCP server as `ad-radar`. In Claude Code its tools are named `mcp__plugin_ad-radar_ad-radar__<tool>`.

With a signed-in account and an active plan or trial (read-only):

- `ad_brief`: describe a product, get the closest winning ads with big idea, mechanism, pain, promise and proof blocks, timed script beats, the winning hooks around it and the patterns that win more often in its niche. Start here to write a new ad.
- `search_ads`: search winning ads by text (headline, body, transcript, advertiser), the ten tags, days running, format, tier.
- `get_ad`: the full record of one ad, transcript and links included.
- `winning_patterns`: which tag values reach the top tier more often than average, with lift and example ads.
- `advertiser_hooks`: the hooks, hook mechanisms and angles one advertiser uses most.
- `get_swipe_prompt`: a brief template that rebuilds one ad for another product, or explains why it works.
- `list_taxonomy`: the valid values of the ten tag dimensions.

Without an account:

- `trending_ads`: winning video ads trending right now, with the full record.
- `get_plans`, `start_purchase`, `check_purchase`: see the plans and buy one from the chat. `start_purchase` returns a Stripe checkout link; you pay on Stripe's page and Claude never sees your card.

In Claude Code these four tools may not be listed until you sign in: Claude Code marks the server as needing authentication and hides its tools until then. If you have no account yet, run `/ad-radar:setup`: Claude shows example winners from https://ad-radar.dev/winning-ads and can open the same Stripe checkout through Ad Radar's agent checkout API (https://ad-radar.dev/agents).

## Limits

- Meta ads only (Facebook and Instagram). No TikTok, Google or YouTube ads.
- Only winners: ads under $50k of estimated spend are not in the library.
- Spend figures are estimates modeled on public engagement, useful to rank ads against each other, not a competitor's real budget. The skills always label them as estimated.
- The tools never connect to your own Meta ad account and cannot change campaigns, budgets or ads.
- An active Ad Radar plan or the 7-day trial is needed for every tool except `trending_ads`, `get_plans`, `start_purchase` and `check_purchase`. Plans and prices: https://ad-radar.dev/#pricing

## Privacy

- The plugin itself has no code, no hooks and no telemetry. It contains a server address and skill instructions in Markdown.
- What you ask the Ad Radar tools (product descriptions, search text, filters, ad ids) is sent to `app.ad-radar.dev`. Ad Radar records each MCP tool call with its query and filters, tied to your account, as described in the [privacy policy](https://ad-radar.dev/privacy). Do not put anything in a product description that you would not want stored.
- Sign-in uses OAuth. Claude Code keeps the tokens; Ad Radar stores only a hash. The tokens can only read Ad Radar data through the MCP server. You can revoke the connection at any time in Ad Radar under Settings, API.
- Purchases go through Stripe's checkout page. Payment details are entered by you on Stripe and never pass through Claude or this plugin.
- When you give a product URL, Claude reads the page with its own web tools. Only the short product description it writes from the page is sent to Ad Radar.

## Support

- Setup and examples: https://ad-radar.dev/mcp
- Help: https://ad-radar.dev/support
- Contact: Ad Radar, hello@ad-radar.dev
