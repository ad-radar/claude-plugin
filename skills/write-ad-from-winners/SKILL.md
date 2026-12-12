---
name: write-ad-from-winners
description: Writes a new Meta ad (video script or static copy) for the user's product on the structure of the closest winning ads in Ad Radar. Takes a product description or a product URL, calls ad_brief first, then get_ad on the best reference, and returns a finished script with timed beats, alternative hooks, primary text and headline. Keeps the reference's structure and changes every word; never reuses a brand's lines, names, numbers or claims. Use when the user wants to write, draft or script a new Facebook or Instagram ad, UGC script, hook set or ad copy for their own product. Needs a connected Ad Radar account; Meta ads only; spend figures are estimates.
when_to_use: Requests like "write an ad for my product", "30-second UGC script for ...", "write ad copy based on what's winning", "give me hooks for ...", "make me a Facebook ad for this URL".
argument-hint: "<product description or product URL> [length, format, angle]"
allowed-tools: mcp__plugin_ad-radar_ad-radar__ad_brief mcp__plugin_ad-radar_ad-radar__get_ad mcp__plugin_ad-radar_ad-radar__list_taxonomy mcp__plugin_ad-radar_ad-radar__winning_patterns
---

# Write an ad from the closest winners

Input: `$ARGUMENTS` (a product description, a product URL, or both, plus optional length, format and angle).

The goal is one finished ad the user can shoot or run, built on the structure of a real winning ad in their space, written entirely in new words.

## Tools

Ad Radar tools from this plugin are named `mcp__plugin_ad-radar_ad-radar__<tool>`. If Ad Radar is connected another way, use the same tool names with that prefix. If a call fails with `Missing API token`, `token_missing`, 401 or a plan error, stop and follow `/ad-radar:setup`.

## Steps

1. **Pin down the product.**
   - If the input has a URL, read the page (WebFetch or the browser tool available) and extract: what the product is, who it is for, the main benefit, the mechanism (why it works), the offer and price, and any proof the brand can actually show (reviews count, studies, guarantees).
   - If the input is text, take the same facts from it.
   - If you still cannot say what it is and who it is for, ask one short question. Otherwise do not ask; state your assumptions in the output.
   - Note the requested length (default 30 seconds for video) and format (video by default; static image if the user asks for a static or image ad).

2. **Call `ad_brief` first.** Arguments:
   - `product`: one plain sentence of 10 to 500 characters: what it is, who it is for, main benefit. Example: "calming chews for anxious dogs, for owners whose dog panics during storms".
   - `format`: `video` (default), `image` for static ads, or `all`.
   - `references`: 3 (use 5 if the first results look like a poor fit).
   - `niche`: only if you know the exact slug (for example `pet`, `skin`, `sleep`, `weight`, `oral`). If unsure, leave it out and let the tool infer it, or call `list_taxonomy` to get the valid slugs.

3. **Pick the best reference.** From `references`, choose one ad, in this order of priority:
   1. Same buyer problem or desire as the user's product.
   2. Same format and similar length to what the user asked for.
   3. Strongest signals: higher estimated spend, more days running, strong proof level.
   State in one line why you picked it and name the runner-up.

4. **Call `get_ad` on the chosen reference** (`key` = its adKey) to read the full transcript, copy, CTA, tags and links. Map its beats with timestamps: hook, problem, mechanism, proof, offer, CTA (use the timed beats from `ad_brief` when present).

5. **Use the niche data.** From `ad_brief`, read `hooks` (winning opening lines near the product) and `patterns` (which hook patterns, angles, formats and proof levels win more often in the niche, with lift). Apply the top one or two patterns that fit the product. Do not copy any hook text.

6. **Write the ad.**
   - Keep the reference's beat order, pacing and the job of each beat.
   - Change every word. No sentence, phrase of five or more words, brand name, product name, person name, number, statistic, testimonial or claim from the reference may appear in the new ad.
   - Every claim must come from the user's product facts. If a beat needs proof the user has not given, write the line with a placeholder like `[PROOF: number of customers]` and list it under "Claims to verify".
   - No medical, financial or before/after promises the user cannot back. No invented reviews or numbers.
   - Write how people talk on camera: short sentences, one idea per line.

7. **Self-check before answering.** Compare the draft line by line with the reference transcript and copy. Rewrite any line that shares five or more consecutive words or the same distinctive phrase. Check the script fits the requested length (about 2.5 spoken words per second).

## Output format

```
## Reference
<Brand>: "<opening line of the reference>"
Estimated spend: $<value> (estimated from public engagement) | Days running: <n> | Format: <format tags>
Links: <Ad Library link> | <post link>
Why this one: <one line>. Runner-up: <brand>.

## Structure kept
| Time | Beat | What the beat does in the reference |

## Your ad: <length>, <format>
| Time | Beat | Voiceover / on-screen text | Visual |

## Alternative hooks
1. <hook> (pattern: <hook_pattern slug>)
2. ...
3. ...

## Meta copy
Primary text: <2 to 4 short lines>
Headline: <under 40 characters>
CTA button: <Shop Now | Learn More | ...>

## Claims to verify
- <every placeholder or claim the user must back before running>

## Assumptions
- <anything you inferred about the product>
```

For a static ad, replace the script table with: image concept, on-image headline, sub-line, and the same Meta copy block.

## Limits

- Ad Radar covers Meta ads only (Facebook and Instagram) and only ads with $50k or more of estimated spend.
- Spend is an estimate modeled on public engagement. Always write "estimated" next to it.
- A winning structure raises the odds; it does not guarantee results. Tell the user to test it.
