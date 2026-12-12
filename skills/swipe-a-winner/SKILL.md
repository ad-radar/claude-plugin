---
name: swipe-a-winner
description: Turns one winning Meta ad into a creative brief and first draft for the user's product, using Ad Radar's get_swipe_prompt. Accepts an Ad Radar adKey ("meta:<id>"), a Meta Ad Library link or id, or an Ad Radar board link, plus a short product description. Reads the ad with get_ad, gets the swipe template, then returns the donor's beat map, a fit check, the brief and a draft that keeps the structure and changes every word. Use when the user pastes an ad link or id and asks to swipe, remake, adapt, rebuild or "do this for my product", or asks why a specific ad works (analysis mode). Needs a connected Ad Radar account; only ads in the Ad Radar library (Meta, $50k+ estimated spend) can be swiped.
when_to_use: Requests like "swipe this ad for my product", "remake this Ad Library ad", "turn meta:123 into a brief", "why does this ad work", "adapt this winner to my brand".
argument-hint: "<adKey or Ad Library link> <your product in one sentence>"
allowed-tools: mcp__plugin_ad-radar_ad-radar__get_ad mcp__plugin_ad-radar_ad-radar__get_swipe_prompt mcp__plugin_ad-radar_ad-radar__search_ads
---

# Swipe a winner

Input: `$ARGUMENTS` (one ad reference and the user's product).

## Tools

Ad Radar tools from this plugin are named `mcp__plugin_ad-radar_ad-radar__<tool>`. If Ad Radar is connected another way, use the same tool names with that prefix. If a call fails with `Missing API token`, `token_missing`, 401 or a plan error, stop and follow `/ad-radar:setup`.

## Steps

1. **Get the ad key.**
   - adKey like `meta:1234567890`: use it as is.
   - Meta Ad Library link (`facebook.com/ads/library/?id=<id>`): use the `id` value.
   - A bare number: use it as is; `get_ad` accepts bare ids and Ad Library ids.
   - No link, only a description ("the LIVFRESH toothpaste ad"): `search_ads` with `query` set to the description, show the top 3 matches and ask which one.

2. **Get the product.** If the user did not describe their product, ask for one sentence: what it is, who it is for, main benefit, and any proof they can show. If they only want to know why the ad works, skip this and use `kind: "analysis"` in step 4.

3. **Read the ad.** `get_ad` with `key`. If it is not found, explain that only ads in the Ad Radar library (Meta ads with $50k or more of estimated spend) can be swiped, and offer `/ad-radar:write-ad-from-winners`, which finds the closest winners for the product instead. Show the user: brand, opening line, estimated spend (labeled estimated), days running, format, link.

4. **Get the template.** `get_swipe_prompt` with:
   - `key`: the adKey,
   - `kind`: `"swipe"` (default) to rebuild the ad for the product, or `"analysis"` to explain why it works,
   - `product`: the user's product sentence,
   - `niche`: the user's angle or audience if they gave one,
   - `annotate`: true.
   The result is JSON; the instructions are in its `template` field.

5. **Run the template yourself.** Follow the `template` instructions on the user's product and produce the output below. Treat the template as a work brief, not as text to show the user verbatim.

6. **Hold the line on originality.** Keep the donor's beat order, pacing and the job of each beat. Change every word. No sentence, phrase of five or more words, brand or person name, number, testimonial or claim from the donor may appear in the draft. Claims must come from the user's product; mark anything they must prove as `[PROOF: ...]`.

## Output format (swipe)

```
## Donor
<Brand>: "<opening line>"
Est. spend: $<value> (estimated from public engagement) | Days running: <n> | Format: <tags> | <Ad Library link>

## Structure map
| Time | Beat | What it does | Why it works |

## Fit check
- Works for your product because: <one or two lines>
- Needs changing: <beats that do not transfer and what replaces them>

## Brief
- Angle: <one line>
- Audience and awareness: <one line>
- Format and length: <e.g. UGC selfie, 30 s>
- Hook options: 1. ... 2. ... 3. ...
- Proof to show on camera: <list>
- CTA: <one line>

## Draft
| Time | Beat | Voiceover / on-screen text | Visual |

## Claims to verify
- <list>
```

## Output format (analysis)

```
## <Brand>: "<opening line>"
Est. spend: $<value> (estimated) | Days running: <n> | <link>
- Audience and awareness level: ...
- Funnel (where the click goes): ...
- Why the hook works: ...
- Psychology of the argument: ...
- Weak spots: ...
- How the structure applies to <user's business>: ...
```

## Limits

- Meta ads only (Facebook and Instagram) with $50k or more in estimated spend.
- Spend is an estimate modeled on public engagement, not the brand's real budget.
- A proven structure is a starting point to test, not a guarantee.
