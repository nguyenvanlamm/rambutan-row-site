# Usability Review: Rambutan Row site (index, privacy, support)

> Orchestrated by: design-optimizer

**Result:** COMPLETE — 8 issues (0 🔴 · 5 🟡 · 3 🟢); 10 of 10 applicable lenses scored

## Thinking Cost: MODERATE

> The idea of the game lands in 5 seconds, but visitors never see the real game: the hero is a drawing, and the biggest, brightest "button" on the page does nothing.

## The one thing per page

| Page | The one thing | Lands? |
|---|---|---|
| index.html | "Draw one sugar cane; bats that hit it hang on. Coming soon to iPhone." | ✅ H1 + lede + pill, above the fold at 1440 and 390 |
| privacy.html | "The game collects no data about you." | ✅ First paragraph (privacy.html:88) |
| support.html | "Email lamnv260398@gmail.com for help." | ✅ First H2 "Contact" (support.html:94); the How to play block below it is hard to read (U-03) |

## Scorecard

```mermaid
xychart-beta
  title "Usability Scores"
  x-axis ["Self-evident", "Scanning", "Hierarchy", "Words", "Navigation", "Trunk test", "Landing", "Affordances", "Mobile", "Goodwill"]
  y-axis "Score" 0 --> 10
  bar [7, 7, 6, 6, 7, 8, 8, 5, 7, 9]
```

| Lens | Score | Why |
|---|---|---|
| Self-evidence | 7/10 | The core idea is clear; game words (row, block, roost, foot, drip line) are not explained (U-04) |
| Scanning | 7/10 | Clear H2s and cards; the support How to play section is one 170-word paragraph (U-03) |
| Visual hierarchy | 6/10 | The non-clickable `.soon` pill carries the most visual weight on the page (U-01) |
| Word economy | 6/10 | The "Block the gap" and "How it works" sections say the same thing twice in 6 cards (U-05) |
| Navigation | 7/10 | 3-link nav plus anchors; mobile hides "How it works" (U-06) |
| Trunk test | 8/10 | Every page has the "Rambutan Row" sign and a clear H1; privacy and support have no top nav (U-07) |
| Landing clarity | 8/10 | H1 "Guard the fruit. The bats hang on." + lede + "Coming soon" explain the game in under 5 s |
| Affordances | 5/10 | `.soon` looks like a primary button (fill, 3 px bottom shadow) but is a `<span role="note">` (U-01) |
| Mobile | 7/10 | One column, readable type, pill fills the width; the illustration falls below the 390 px fold |
| Goodwill | 9/10 | Upfront "No ads / No account / No lives or energy / Plays offline"; clear price model in the FAQ |

## Issues

### 🟡 U-01 "Coming soon" pill looks like a button but does nothing
- **Problem:** The chartreuse `.soon` pill has a button's fill and drop shadow; users tap or click it and nothing happens.
- **Impact:** Users get a dead click on the page's most prominent element, twice (hero and final section).
- **Fix:** Make `.soon` read as a status badge, not a button: drop `box-shadow`, use a transparent background with a 2 px `var(--cane)` border and cane-coloured text, and keep the copy "Coming soon to the App Store".
- **Where:** index.html:111-114 (`.soon` CSS), :163 (hero), :293 (`#get`); index-desktop-fold.webp, index-mobile-fold.webp

### 🟡 U-02 Real game screenshots are not shown; the hero is a drawing
- **Problem:** The hero `figure.scene` is a hand-drawn SVG, and img/game-640.webp, row1-640.webp and home-640.webp appear nowhere on the page.
- **Impact:** Visitors cannot see what the game actually looks like and must imagine it from the text.
- **Fix:** Put img/game-640.webp in an iPhone-shaped frame in `.scene` (keep the figcaption), and add row1-640.webp and home-640.webp beside the "How it works" cards.
- **Where:** index.html:168-224 (`figure.scene`), :241-255 (`#how`)

### 🟡 U-03 Support "How to play" is one wall of text with a win rule that reads backwards
- **Problem:** It is a single 170-word paragraph. "If the timer runs out with no bat on the basket, the basket in the channel, near a fire barrel or tipped over, you win" reads as if a basket in the channel counts as a win.
- **Impact:** Players and App Review readers have to reread it and may learn the wrong rule.
- **Fix:** Split it into a 5-step `<ol>` (Draw, Drop, Bats latch on, Win, Helpers). Rewrite the win rule: "You win when the timer runs out and no bat has reached the basket, and the basket has not fallen into a channel, landed by a fire barrel or tipped over."
- **Where:** support.html:98 (`#how-to-play` paragraph); support-mobile-full.webp

### 🟡 U-04 Game words are used before they are explained
- **Problem:** "row", "block", "roost", "drip line", "cane gauge", "honesty-box", "a cane with a foot" and the result chips "Splash! / Too hot! / Spilled!" all appear without a definition.
- **Impact:** A first-time visitor stops to decode words like "120 rows" (levels?) and the hero caption.
- **Fix:** Write "120 rows (levels)" in the H2 or intro. Change the caption to "Bend a foot at the bottom and the cane stands. A straight cane tips once the bats hang on." Add a `title`/subtext to each result chip, e.g. "Splash! basket in the channel".
- **Where:** index.html:223 (figcaption), :232, :246-247, :252 (`ul.words`), :259-260

### 🟡 U-05 Two sections explain the same loop
- **Problem:** "Block the gap. Carry the load." (3 cards) and "How it works" (3 cards) both cover draw → timer → keep bats off.
- **Impact:** Six cards to read for one idea; users skim past the twist.
- **Fix:** Merge them into one "How it works" section with 3 numbered cards, and fold "THE TWIST" text into card 02; delete the first `<section>`.
- **Where:** index.html:229-239 and :241-249

### 🟢 U-06 Mobile nav hides "How it works"
- **Problem:** `nav a:first-child { display: none; }` at ≤800 px removes the link that best answers "what is this game?".
- **Impact:** Mobile users have to scroll to find the explanation; FAQ and Support stay visible.
- **Fix:** Remove that rule. The three short labels fit next to the sign at 390 px, or shorten it to "How".
- **Where:** index.html:147; index-mobile-fold.webp

### 🟢 U-07 Privacy and Support have no top nav
- **Problem:** Only the sign links home; Support ↔ Privacy links exist only at the bottom.
- **Impact:** A reviewer switching between policy and support has to scroll to the footer.
- **Fix:** Add the same `<nav>` (Home · Support · Privacy) to the right of `.sign` on both pages.
- **Where:** privacy.html:84, support.html:90 (`a.sign`)

### 🟢 U-08 Final section's only link leaves the page for content the page already has
- **Problem:** "The stall opens soon." repeats the hero, and its only action, "Read how to play", jumps to support.html.
- **Impact:** A weak ending; visitors leave the landing page for a wall of text (U-03).
- **Fix:** Point the link to `#how` on the same page, or replace it with "Questions? Write to us" (mailto).
- **Where:** index.html:289-295 (`#get`)

## Issue Map

```mermaid
graph TD
  subgraph Header/Nav
    I6["🟢 U-06 mobile hides How it works"]
    I7["🟢 U-07 no nav on privacy/support"]
  end
  subgraph Hero
    OK1["✅ H1 + lede explain the twist"]
    I1["🟡 U-01 fake-button pill"]
    I2["🟡 U-02 drawing, not real screenshots"]
    I4["🟡 U-04 jargon in caption"]
  end
  subgraph Mid-page
    I5["🟡 U-05 duplicate explainer sections"]
    I4b["🟡 U-04 rows/blocks/result chips"]
    OK2["✅ FAQ answers price/ads/offline"]
  end
  subgraph Bottom & Support
    I8["🟢 U-08 weak final link"]
    I3["🟡 U-03 How-to-play wall + reversed win rule"]
  end
  style I1 fill:#ffbb33,color:#000
  style I2 fill:#ffbb33,color:#000
  style I3 fill:#ffbb33,color:#000
  style I4 fill:#ffbb33,color:#000
  style I4b fill:#ffbb33,color:#000
  style I5 fill:#ffbb33,color:#000
  style OK1 fill:#00C851,color:#fff
  style OK2 fill:#00C851,color:#fff
```

## Page Flow Analysis

```mermaid
graph LR
  A["Land on index"] --> B["Read H1 + lede ✅"]
  B --> C["Click 'Coming soon' pill 🟡 dead"]
  B --> D["Look at drawing 🟡 not the real game"]
  D --> E["Scroll: 6 overlapping cards 🟡"]
  E --> F["FAQ ✅"]
  F --> G["Read how to play → support wall 🟡"]
  style C fill:#ffbb33,color:#000
  style D fill:#ffbb33,color:#000
  style E fill:#ffbb33,color:#000
  style G fill:#ffbb33,color:#000
  style B fill:#00C851,color:#fff
  style F fill:#00C851,color:#fff
```

## What Works

- ✅ The H1 "Guard the fruit. The bats hang on." states the twist in 6 words
- ✅ "Coming soon to the App Store · iPhone · free to play with optional in-app purchases" is above the fold at both widths
- ✅ The trust row (No ads / No account / No lives or energy / Plays offline) answers objections in a few seconds
- ✅ The FAQ uses `<details>`, short questions and plain answers; the "When can I play?" answer is honest
- ✅ The privacy page leads with a one-sentence summary and uses scannable "stays on device / we do not do" lists
- ✅ Support's Contact section asks for exactly the information needed (device, block · row)

## Fix Priority

| Priority | Issue | Effort | Impact |
|---|---|---|---|
| 1 | U-01 Restyle `.soon` as a badge | Low | High |
| 2 | U-03 Split How to play into a list and fix the win rule | Low | High |
| 3 | U-02 Show the real game screenshots | Medium | High |
| 4 | U-04 Define row/foot/result words | Low | Medium |
| 5 | U-05 Merge the duplicate sections | Medium | Medium |
| 6 | U-06 Show "How it works" on mobile | Low | Low |
| 7 | U-08 Retarget the final link | Low | Low |
| 8 | U-07 Top nav on privacy/support | Low | Low |

## Evidence and Limits

- **Reviewed:** evidence-dir page.html + worktree source s9-site/{index,privacy,support}.html; screenshots index-desktop-fold/full, index-mobile-fold/full, privacy-desktop-fold, support-mobile-full (.webp, desktop 1440, mobile 390)
- **Measured:** none — visual inspection only (process_screenshots.py not run)
- **Not assessed:** none
- **Not tested:** clicks/taps (nav anchors, `<details>` toggles, mailto), hover states, keyboard focus, live resize; behaviour is read from the HTML and CSS only
- **Assumptions:** Assumption: no App Store URL exists yet, so a real store CTA is out of scope. Assumption: the support "win" sentence is a wording error, not the intended rule.

## Next Decision

Choose whether to run Redesign Mode on U-01 to U-05; it shows a dry-run diff before writing anything.
