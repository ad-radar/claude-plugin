---
name: weekly-winners-brief
description: Builds a short weekly briefing for a creative team on what is new and winning in the user's niche on Meta, from the Ad Radar library. Pulls the newest winning ads in the niche (search_ads sorted by recent, plus trending_ads), reads the top ones with get_ad, compares their tags with winning_patterns, and returns 5 to 8 ads with brand, opening line, estimated spend, days live and links, the patterns of the week and three things to brief. Use when the user asks what is new or trending in their niche this week, wants a weekly creative brief, a Monday swipe digest or ideas for this week's creative sprint. Needs a connected Ad Radar account for the full brief (trending_ads alone works without one); Meta ads only; spend is estimated.
when_to_use: Requests like "what's new in my niche this week", "weekly winners", "creative brief for the team", "what should we test this week", "Monday ad digest for skincare".
argument-hint: "<niche or product category> [video | image]"
allowed-tools: mcp__plugin_ad-radar_ad-radar__search_ads mcp__plugin_ad-radar_ad-radar__trending_ads mcp__plugin_ad-radar_ad-radar__get_ad mcp__plugin_ad-radar_ad-radar__winning_patterns mcp__plugin_ad-radar_ad-radar__list_taxonomy
---

# Weekly winners brief

Input: `$ARGUMENTS` (the niche or product category, optional format).

The reader is a creative team with ten minutes. Keep the brief short, specific and checkable.

## Tools

Ad Radar tools from this plugin are named `mcp__plugin_ad-radar_ad-radar__<tool>`. If Ad Radar is connected another way, use the same tool names with that prefix. If a library call fails with `Missing API token`, `token_missing`, 401 or a plan error, say so, build a reduced brief from `trending_ads` only (it needs no account), and point to `/ad-radar:setup`.

## Steps

1. **Resolve the niche.** If no niche is given, ask for it once. Map it to one or two `niche` slugs; call `list_taxonomy` if you are not sure of the slug.

2. **Newest winners in the niche.** `search_ads` with `tags: { "niche": ["<slug>"] }`, `sort: "recent"`, `limit` 30, `media` if the user named a format.

3. **What is moving fastest.** `trending_ads` with `niche` = the slug and `limit` 8 (ranked by reactions per day among active ads launched in the last 120 days).

4. **Define "this week".** For the candidates, use `get_ad` on up to 8 ads and read `winnerObservation` (when Ad Radar first saw the ad above $50k estimated spend) and days running. An ad counts as new this week if it was first observed as a winner in the last 7 days, or launched in the last 7 days.
   - If fewer than 3 ads qualify, widen to the last 14 days, then 30 days, and write the window you used in the header. Do not pad the list with old ads labeled as new.

5. **Patterns of the week.** Count the tags (hook_pattern, hook_mechanism, angle, pformat or vformat, awareness, landing) across the ads you kept. Call `winning_patterns` (same format) and note which of this week's tags also win more often than average across the library, with their lift. `winning_patterns` is library-wide, not per niche: say so.

6. **Write three briefs.** Each one is a test the team can shoot this week: the hook pattern, the angle, the format, one example ad from the list to study, and what to change for the user's brand. Do not copy lines from the ads.

## Rules

- Spend is an estimate modeled on public engagement: write "est. $<value>", never "budget".
- Quote opening lines exactly.
- Every ad in the brief must have a link (Ad Library or post) so the team can watch it.
- No numbers the tools did not return.

## Output format

```
# <Niche> winners: week of <date> (window: last <7|14|30> days)
Source: Ad Radar. Every ad below has $50k+ estimated spend on Meta.

## New and winning
| # | Brand | Opening line | Est. spend (estimated) | Days live | Format | Link |
(5 to 8 rows)

## Patterns this week
- <tag>: <n> of <N> ads. Library-wide lift: <x>x (from winning_patterns)
- ...

## Brief this week
1. **<test name>**: hook <pattern>, angle <angle>, format <format>. Study: #<row>. For us: <one line>.
2. ...
3. ...

## Watch list
- <1 or 2 ads that are trending fast but not yet clearly winning, if any>
```

Offer `/ad-radar:swipe-a-winner` on any row.
