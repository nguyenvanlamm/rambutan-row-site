# Viral Product Evaluation — Rambutan Row (landing site)

```
Result: PASS — all 32 principles scored from full evidence; only rubric judgment/visual flags remain
Virality Score: 52/100 — Needs work
Product: Rambutan Row — unreleased iPhone physics puzzle (draw one sugar cane; fruit bats that hit it hang on and add weight)
Evaluated: evidence-dir page.html + head.json + screenshots (worktree index.html at 49f3246, served on 127.0.0.1:8765) · /home/lam/Documents/projects/Game mobile/rambutan-row-site/.claude/worktrees/s9-site (+ read-only game repo /home/lam/Documents/projects/Game mobile/rambutan-row)
Orchestrated by: design-optimizer

PASS: 8/32   PARTIAL: 17/32   FAIL: 7/32
```

Context that shapes the reading: the game is pre-launch (no store link, no players, so no reviews yet), the site must stay static on GitHub Pages with no analytics, no email capture and no GitHub Actions, and the privacy policy promises no data collection. Several FAILs below (#14, #29, #1) are structural for a pre-launch free-to-play game; they are scored as written so the number stays comparable, and the fixes focus on what a static page can do now.

## Scorecard

### A. Pricing & monetization
```
FAIL  #1  No free plan ············ Rows 1–60 free forever ("Blocks 1 to 6, 60 rows, are free", index.html:260). Deliberate F2P model.
PART  #8  Hard paywall ············ No account or card; value gated later at block 7 (The Back Rows, lib/ui/block_sheet.dart:112).
PASS  #12 Popcorn pricing ·········· Free + 2 one-time IAPs (The Back Rows, Bat Yard; lib/ui/shop_screen.dart:23-24).
FAIL  #16 Pricing impossible to miss  No pricing section, no nav link, no dollar figure anywhere on the page; only FAQ "Is Rambutan Row free?" names the IAPs without prices.
PASS  #27 No subscription ·········· "Both are one-time purchases" (index.html:279); no subscription SKU in lib/store.
PART  #32 Priced above competitors · Back Rows $2.99 / Bat Yard $0.99 (shop_screen.dart:10, TODO: final prices come from the store). Genre peers in SPEC.md sell remove-ads at $1.99–$2.99 → mid-pack.   [⚠ confirm final store prices]
```

### B. Hero & headline
```
PART  #20 Sellable from hero ······· H1 + lede explain the mechanic, but the hero never says "puzzle" or "game" (only the CTA's small "iPhone" and the meta tags do), and the visual is a hand-drawn SVG, not gameplay.   [⚠ stranger 5-second test]
PASS  #7  Fifth-grader headline ···· "Guard the fruit. The bats hang on." — 7 plain words.
PASS  #18 Emotional headline ······· "The bats hang on." creates a "wait, what?" twist.   [⚠ gut check on intrigue]
PASS  #17 Memorable headline ······· Short, rhythmic, repeatable.   [⚠ next-day recall test]
PART  #3  Numbers not adjectives ··· Hero uses only "one sugar cane"; the strong numbers ("120 rows", "60 free", "six to eight seconds") sit below the fold.
PART  #24 Sells a human desire ····· Hero sells the mechanic; the payoff ("you find out whether your shape holds", a 10-second try, no ads/lives) is in section 2 and the trust row.   [⚠ judge pull]
```

### C. Message clarity & focus
```
PASS  #11 Does one thing ··········· One mechanic (one cane, hanging bats); Bat Yard sandbox is a clearly optional extra.   [⚠ judgment]
PART  #30 Under 10 words ··········· Clearest one-liner "Draw one sugar cane. Every bat that hits it hangs on and adds weight." = 14 words and only in og-image; "A physics puzzle for iPhone" (5) appears only in og-image.png, not on the page.
PART  #6  One idea per screen ······ "120 rows, one orchard" mixes progression, the 12-block list, two helpers and the paid sandbox.   [⚠ scan rhythm]
PART  #22 One call to action ······· No competing CTAs, but the only CTA-styled element is a non-clickable `<span class="soon" role="note">` (index.html:163, 293): the visitor has nothing to do.
FAIL  #28 CTA says what happens next "Coming soon to the App Store" is a status, not an action; it is styled as a button (chartreuse fill, drop shadow) but does nothing.
```

### D. Proof & differentiation
```
PART  #21 Empathy before selling ··· Section 2 frames the story stakes (bats wake, fly at the basket); the player's real pain (ads every level, lives/energy) is answered only as trust chips and FAQ, never named.   [⚠ judgment]
PASS  #9  Copy only you could write  "honesty-box stall", "sprinkler timer", "A cane with a foot stands. A straight one tips once the bats hang on.", Raided!/Splash!/Too hot!/Spilled!   [⚠ judgment]
FAIL  #14 Customer language ········ Pre-launch: no player or playtester phrasing anywhere.   [⚠ judgment]
PART  #26 No weak words ············ "about ten seconds a try" (index.html:244) hedges — and contradicts "Six to eight seconds" two sections up. Other "can"/"up to" uses are literal mechanics.
FAIL  #29 Testimonials ············· None (pre-launch).
FAIL  #31 Compares to competitors ·· No comparison; the strongest differentiator (no ads, no lives, hints never sold) is never set against the genre norm documented in SPEC.md.
PART  #19 Never seen before ········ Familiar draw-a-line physics genre with one fresh twist (bats latch on and add weight).   [⚠ novelty judgment]
```

### E. Show, don't tell
```
PART  #10 Shows product first ······ Hero shows an illustrated SVG scene. Real gameplay screenshots already ship in img/ (game-640.webp, row1-640.webp, home-640.webp) but are referenced only in JSON-LD, never shown on the page.
PART  #25 Try before buying ········ Static illustration only; nothing to interact with, no clip of a cane tipping.
FAIL  #15 Founder visible ·········· Footer "© 2026 Rambutan Row" + a personal Gmail; no maker name, face or voice.   [⚠ judgment]
```

### F. Visual & shareability
```
PART  #2  Three colors ············· Cobalt bg / off-white text / chartreuse accent, plus fuchsia glow; chartreuse is spent on the H1 em, trust dashes, card labels, links, the win chip and a non-clickable pill.   [⚠ visual]
PART  #4  Shareable footer ········· Closing "The stall opens soon." on a blue-to-fuchsia gradient is a nice beat, but it ends on the same dead pill and a "Read how to play" link — nothing to share or do.   [⚠ judgment]
PASS  #5  OG image like a thumbnail  og-image.png 1200×630, big sign + "Draw one sugar cane… hangs on and adds weight." + three real phone screens; full og:/twitter: set on all three pages.   [⚠ check punch at 300px feed size]
PART  #23 Memorable name ··········· Two real words, alliterative, but "rambutan" is unfamiliar/hard to spell for many US players.   [⚠ judgment; brand choice, not a fix target]
```

### G. Distribution context
```
PART  #13 Rides a wave ············· Sits in the charting draw-to-save/physics-line genre and the "no ads" backlash, but the page never names either.   [⚠ judgment]
```

## Top fixes — prioritized (impact × ease)

All fixes are static HTML/CSS/vanilla JS on GitHub Pages: no trackers, no third-party calls, nothing collected, no store link, no Actions.

1. **Turn the dead pill into a real Share button (Web Share API + copy-link fallback)** — fixes #22, #28, #4 · effort S
   - Now: `<span class="soon" role="note">Coming soon to the App Store</span>` (index.html:163 and :293), styled exactly like a button, does nothing.
   - Change: keep "Coming soon to the App Store · iPhone" as a plain label, and add one real `<button>` under it, repeated in the closing section: **"Send this to a puzzle friend"**. On click: `navigator.share({title:'Rambutan Row', text:'Draw one sugar cane. Every bat that hits it hangs on. Coming soon to iPhone.', url:location.origin+location.pathname})`; if `navigator.share` is missing, `navigator.clipboard.writeText(url)` and show "Link copied" in an `aria-live` span. Inline script, no third-party share widgets (they would contradict the privacy policy).
   - Why: pre-launch, sharing is the only action a visitor can take; today the page has zero actions and a button-shaped element that lies.

2. **Show the real game in the hero** — fixes #10, #20 (and lifts #25) · effort S
   - Now: hero figure is a stylised SVG; img/game-640.webp (31 KB, bats hanging off a bent cane in "Channel Rows · 4") sits unused.
   - Change: put game-640.webp (with game-320.webp srcset) in a phone frame as the hero visual; move the SVG + its great caption ("A cane with a foot stands…") into the "Block the gap" section; add the row1/home screens as a 3-shot strip under "How it works".
   - Why: show the product before explaining it — the real screen with bats dangling sells the twist in one glance.

3. **Name the category and lead with numbers in the hero lede** — fixes #20, #30, #3, #24, #26 · effort S
   - Now: "Draw one sugar cane to shield a basket of rambutans at a roadside orchard stall. Every fruit bat that hits the cane latches on and adds its weight, so your cane has to block the gap and carry the load." (40 words, no "puzzle", no digits)
   - Change: "**A 10-second physics puzzle for iPhone.** Draw one sugar cane to guard the fruit. Every bat that hits it hangs on — and your cane has to hold the weight." Trust row → "120 rows · 60 free · No ads · No lives · Plays offline". Make the timing consistent: change "about ten seconds a try" to "six to eight seconds a row".
   - Why: the ≤10-word "what is it" line and concrete numbers must be in the hero, not the meta tags.

4. **Add a "Which cane holds?" shareable moment** — fixes #25, #18, #4, #21 · effort M
   - Now: the page's best line, "A cane with a foot stands. A straight one tips once the bats hang on.", gives the answer away as a caption.
   - Change: a small static quiz section: two inline SVG canes (straight vs. with a foot), three bats about to latch; buttons "This one holds" under each; on tap, a CSS/SVG animation shows the bats latching and the straight cane tipping into the basket ("Raided!") or the footed one holding ("Not a bite!"). Result line + a share button: "I called it. Can you? — Rambutan Row" (same Web Share code as fix 1). Pure client-side, nothing stored or sent.
   - Why: try-before-buy and a curiosity-gap you can send to a friend are the two strongest pre-launch spread mechanics a static page can host.

5. **Add a short looping gameplay clip and make it the share payload where supported** — fixes #10, #25, #5 · effort M
   - Now: no motion anywhere; the twist (cane creaks, tips under hanging bats) is only described.
   - Change: record a 6–8 s muted loop of one row (cane drawn → bats latch → cane tips or holds → "Not a bite!") from the real build (the `game-ad-video` skill can capture it), ship as self-hosted MP4/WebM `<video autoplay muted loop playsinline>` with a poster frame, under ~1.5 MB. In the share button, if `navigator.canShare({files:[clip]})` is true, share the clip file itself with the URL.
   - Why: a bat-hanging-tip loop is the moment people repost; a link alone travels less far than the clip.

6. **Make pricing visible in one honest block** — fixes #16, #8, #32 · effort S
   - Now: prices appear nowhere on the page; FAQ says "optional in-app purchases" only.
   - Change: add a "Price" link in the nav and a 3-row block: "Rows 1–60: free · The Back Rows (rows 61–120): $2.99 once · Bat Yard sandbox: $0.99 once · No subscription, no ads, nothing to remove." Mark "US price at launch" until the store prices are final (lib/ui/shop_screen.dart:9 still has a TODO to read them from the store).
   - Why: a fair, one-time price is a selling point in a genre of weekly VIP subscriptions — hiding it wastes it.

7. **Add a "vs the usual draw-a-line puzzle" strip** — fixes #31, #21, #13 · effort S
   - Now: "No ads · No account · No lives or energy" chips, never contrasted with anything.
   - Change: a 2-column table, no competitor names: "The usual draw-a-line puzzle: ad after every level / lives and energy / hints sold / pay to remove ads / weekly VIP" vs "Rambutan Row: no ads, ever / no lives, new cane is free / Chalk Line earned, never sold / nothing to remove / two one-time buys". Source the left column from SPEC.md's competitor research.
   - Why: names the player's real pain first, then makes the switch obvious.

8. **Put a maker on the page** — fixes #15, (#14, #29 later) · effort S
   - Now: faceless; only "© 2026 Rambutan Row" and an email.
   - Change: a two-line maker note in the closing section — name (and photo if wanted) plus one sentence on why the game has no ads. At launch, add 2–3 real player quotes (named, with permission) — never invented ones.
   - Why: a visible person is shareable proof while there are no reviews yet.

9. **Sharpen the social card for feed size** — fixes #5 (polish) · effort S
   - Now: og-image.png is solid, but its 3-line, 14-word headline and three small phones get small at ~300 px wide in a feed.
   - Change: cut the text to "Every bat that hits it hangs on." and enlarge one phone crop (the bent cane with three bats) to fill the right half.
   - Why: a thumbnail wins on one big idea readable at a glance.

Remaining low-impact misses: #2 (accent spread — free up chartreuse for the one real button once fix 1 lands), #6 (split "120 rows" from the helpers/Bat Yard cards), #23 (name is a brand choice; keep it). #1 (free tier) and the pre-launch #14/#29 gaps are deliberate or time-bound — no fix now.

## What's already working

- #7/#17/#18 — "Guard the fruit. The bats hang on." is plain, short and intriguing; keep it.
- #9 — copy is unmistakably this game's own (honesty-box stall, sprinkler timer, Raided!/Splash!).
- #11 — one mechanic, one job; Bat Yard stays clearly optional.
- #12/#27 — free + two one-time purchases, no subscription.
- #5 — a correctly sized 1200×630 OG/Twitter card with real screens and full alt text on all three pages.

## Caveats

- Low-confidence (⚠) verdicts needing human eyes: #20 hero 5-second test, #18/#17 headline pull and recall, #24 desire, #6 rhythm, #21 empathy, #9 voice, #14, #19 novelty, #15 founder, #2 palette, #4 closing, #5 OG punch at feed size, #23 name for US players, #13 wave, #32 final store prices vs peers.
- Prices ($2.99 / $0.99) come from placeholder constants in the game repo (lib/ui/shop_screen.dart:9-10, TODO to read from the store) — confirm before publishing fix 6.
- The live site (https://nguyenvanlamm.github.io/rambutan-row-site/) is an older copy; this run scored the worktree at 49f3246 as captured in the evidence dir.
- Strategic deviations scored as written: free-to-play with 60 free rows (#1, #8); no testimonials or customer language exist pre-launch (#14, #29); no tracking/email capture by policy, so fixes avoid waitlists and analytics.
- Fixes 4 and 5 are the "shareable moment" work; fix 5 needs a recording from the game build (the game repo is being edited by another agent — record from a build, don't edit it).
- meta-tags is owned by this skill per the manifest; no skip-checks were passed.
- Human understanding of this report is unconfirmed.

Result: PASS — all 32 principles scored from full evidence; Virality Score 52/100 (Needs work), 9 top fixes
