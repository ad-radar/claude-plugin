---
name: competitor-ad-research
description: Shows what a competitor brand or a whole niche is scaling on Meta, from the Ad Radar library of winning ads. Calls search_ads, advertiser_hooks and winning_patterns (get_ad for the top ads) and returns a short report with brand, opening line, estimated spend (always labeled estimated), days live and links, plus the hooks and angles being repeated and what to test. Use when the user asks what a competitor is running, which ads a brand is scaling, what is working in a niche or category, or wants a competitor ad teardown. Needs a connected Ad Radar account; covers only Facebook and Instagram ads with $50k or more in estimated spend, so a brand with no winners will not appear.
when_to_use: Requests like "what is <brand> running on Facebook", "spy on <competitor>'s ads", "what's working in oral care right now", "which ads are scaling in the pet niche", "competitor ad research for <brand>".
argument-hint: "<brand name, website or niche> [filters: min days live, video or image]"
allowed-tools: mcp__plugin_ad-radar_ad-radar__search_ads mcp__plugin_ad-radar_ad-radar__advertiser_hooks mcp__plugin_ad-radar_ad-radar__winning_patterns mcp__plugin_ad-radar_ad-radar__get_ad mcp__plugin_ad-radar_ad-radar__list_taxonomy
---

# Competitor and niche ad research

Input: `$ARGUMENTS` (a competitor brand, its website, or a niche, plus optional filters).

## Tools

Ad Radar tools from this plugin are named `mcp__plugin_ad-radar_ad-radar__<tool>`. If Ad Radar is connected another way, use the same tool names with that prefix. If a call fails with `Missing API token`, `token_missing`, 401 or a plan error, stop and follow `/ad-radar:setup`.

## Decide the mode

- **Brand mode**: the input names a company, a product brand or a website domain.
- **Niche mode**: the input names a category or a problem (for example "oral care", "dog anxiety", "sleep supplements").
- If it is ambiguous, run brand mode first; if no ads match, fall back to niche mode and say so.

## Brand mode

1. `search_ads` with `query` = the brand name (or the domain without `www.`), `limit` 20. Read `advertiserId` from the rows whose advertiser matches the brand. If several advertiser ids match (sub-brands, regional pages), keep all and say so.
2. `search_ads` with `advertiserId`, `sort: "score"`, `limit` 20. Run it again with `includePastWinners: true` only if the user asks for history or fewer than 3 active ads come back.
3. `advertiser_hooks` with the same `advertiserId`: the hooks, hook mechanisms and angles the brand uses most.
4. `winning_patterns` (`format` matching the brand's main format: `video`, `image` or `all`) to compare the brand's mix with what wins more often across the library.
5. `get_ad` on the top 3 ads by score to get the full opening line, days running, estimated spend and links.

## Niche mode

1. If you are not sure of the niche slug, call `list_taxonomy` and pick the slug(s) from the `niche` dimension (for example `oral`, `pet`, `sleep`, `skin`, `weight`).
2. `search_ads` with `tags: { "niche": ["<slug>"] }`, `sort: "score"`, `limit` 30, plus `minDays` or `media` if the user asked. If the user's words are narrower than the slug (for example "dog anxiety" inside `pet`), add them as `query`.
3. Group the rows by advertiser. Take the 3 advertisers with the most or highest-scoring ads and call `advertiser_hooks` on each.
4. `winning_patterns` to see which hook patterns, angles and formats beat the library average.
5. `get_ad` on the top 3 to 5 ads to confirm opening lines and links.

## Rules

- Spend is an estimate modeled on public Meta Ad Library engagement. Write it as "est. $<value>" and never call it budget or revenue. If `spendLowerBound` is true, write "at least est. $<value>".
- Quote opening lines exactly as they appear in the transcript or copy. Do not paraphrase inside quotes.
- If a brand or niche returns no ads, say that Ad Radar only holds winners above $50k estimated spend, so no result means none of its ads crossed that line (or the brand is not tracked yet), not that it runs no ads.
- Do not guess numbers that the tools did not return.

## Output format

Keep it to one screen.

```
# <Brand or niche>: what is scaling on Meta
Source: Ad Radar, <n> winning ads (each $50k+ estimated spend). Date: <today>.

| # | Brand | Opening line | Est. spend (estimated) | Days live | Format | Links |
|---|-------|--------------|------------------------|-----------|--------|-------|
| 1 | ...   | "..."        | est. $...              | ...       | UGC selfie, video | [Ad Library](...) · [Landing](...) |

## What they repeat
- Hooks: <top hook patterns / mechanisms with counts from advertiser_hooks>
- Angles: <top angles with counts>
- Formats and landing pages: <what shows up most>

## Against the library
- <2 or 3 lines: where their mix matches or misses what winning_patterns says wins more often, with the lift numbers>

## What to test
- <2 or 3 concrete tests the user could run, each tied to a row above>
```

Up to 10 rows in the table. Offer `/ad-radar:swipe-a-winner` on any row, or `/ad-radar:write-ad-from-winners` for the user's own product.
