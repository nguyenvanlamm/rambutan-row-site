# UX / AX Review — Rambutan Row landing site

## Executive Summary

**Outcome: PARTIAL**. Every non-skipped aspect has a status, but an unexpected change appeared in the target during the run and this audit can't resolve it: an untracked `fonts/` folder (Barlow woff2 and OFL licence, written 14:41:54 +07). This run didn't create it, and the audited HTML/txt files are byte-identical to the baseline. This is not a quality grade. 6 findings (0 critical, 0 high, 4 medium, 2 low), 7 plan tasks.

Strengths: honest, specific copy; all sampled text passes WCAG AA contrast (lowest 6.76:1); one ~22 KB request per page with CLS 0; valid JSON-LD that matches the visible FAQ; an accurate, well-formed llms.txt; reduced-motion respected.

Top priorities:
1. **T4 / F1** – Re-skin the three pages to the approved Stand Notice direction (palette, Barlow type, sharp corners, road-sign wordmark). The site is the one surface that doesn't look like the game or its own share card.
2. **T5 / F2** – Show the real game screenshots (already in `img/`) instead of only the hand-drawn SVG.
3. **T2 / F3** – Fix sideways scrolling at 320–360 px: the header nav pushes "Support" off screen.

## Scope and Evidence

- **Mode:** evidence-only (orchestrated by `design-optimizer`), plus local rendering probes against the worktree served at `http://127.0.0.1:8765/`. Evidence captured 2026-12-09T07:40:00Z (lab, not field data). Target: worktree `s9-site` at 49f3246. The live GitHub Pages copy is older and was not fetched.
- **Audience/goal:** iPhone players discovering an unreleased, English-only puzzle game. They should understand it, trust it, and come back at launch. There is no store link yet. AI/search agents should be able to summarise it accurately.
- **Sample:** `index.html`, `privacy.html`, `support.html`. Excluded: robots/sitemap/markdown/crawler checks (skipped, see below), `og-image.png` as a social card (owned by viral-product-evaluator), and the live URL.
- **Reviewer path:** inline. This run is already a delegated member of an orchestrated run, and the 3-page bundle was small enough to review directly, so no nested workers were spawned.
- **Tools:** Playwright headless Chromium 1217 on Linux (viewports 320/360/375/390/1440, CDP platform fonts), Python contrast calculator (WCAG relative luminance), JSON parsing. No real iPhone, no screen reader, no external validators (nothing was sent to third parties).

| ID | Source | Observation (short) |
|---|---|---|
| E1 | evidence/manifest.json | Capture 07:40Z from worktree 49f3246; page.html and llms.txt identical to worktree |
| E2 | index.html:83-148 | Off-spec tokens (#1A3591, #10246B, #2648B5, #D9368B, #C6E33A); system/Avenir font stacks; radii 8/10/14/18 px |
| E3 | screenshots index-{desktop,mobile}-{fold,full}.webp | Rounded pill wordmark, rounded button-like "Coming soon", rounded cards, SVG scene only |
| E4 | privacy.html:68-80, support.html:74-86 + their screenshots | Secondary pages' sign uses a different font stack, so it renders in Arial vs Noto Sans on index |
| E5 | og-image.png, img/home-320.webp, img/game-320.webp | Game and share card already use Stand Notice: square road-sign plate + arrow, condensed type, black plates, white cells |
| E6 | Playwright CDP fonts | h1/.sign render in Noto Sans (index); .sign in Arial (privacy/support); radius 8 px |
| E7 | Playwright overflow probe | index scrollWidth 369 at 320 and 360 px; nav/"Support" overflow; none at ≥375; privacy/support OK |
| E8 | Playwright target sizes | Header nav links 20 px tall, 18 px gaps |
| E9 | contrast.py | All sampled text ≥ 6.76:1 (details below) |
| E10 | index.html:151-304 | No `<main>` on index; privacy/support have one; heading order fine; SVG has role=img + title |
| E11 | JSON-LD on all 3 pages | All parse; screenshot URLs (index.html:46-50) not shown on any page; no publisher |
| E12 | Playwright + curl | 1 request/page, index 21,915 B, LCP 40-80 ms localhost, CLS 0 |
| E13 | llms.txt:1-23 | Proposal-conformant; facts agree with pages |
| E14 | agent-readiness/scan.json | Level 2/5; protocol items (MCP, A2A, API catalog, WebMCP, Link headers) fail |
| E15 | index.html:111-115,163,289-296 | "Coming soon" is `span role=note` styled as a raised button; hero has no real action |

Contrast measurements (E9): ink #F3F7FF on #1A3591 **9.97:1**; muted #C2CDEE on #1A3591 **6.76:1**; nav muted on #10246B **8.92:1**; chartreuse #C6E33A link/em on #1A3591 **7.36:1**; 14 px `.num` #C6E33A on card #142C7C **8.60:1**; card muted text **7.89:1**; `.soon` #1B2408 on #C6E33A **11.09:1** (0.85-opacity small line **7.55:1**); footer muted on #0E2419 **10.32:1**; white link on #2648B5 / #7A3A9A **7.85 / 7.24:1**. For the planned re-skin, the approved pairs measure: white on #0B0B0C 19.67:1; #C4DE30 on #0B0B0C 12.96:1; #0B0B0C on #C4DE30 12.96:1; white on #1533AC 9.99:1; white on #2B52D6 6.40:1; white on #C8268A 5.12:1; #C4DE30 on #1533AC 6.59:1. Hairlines rgba(255,255,255,.26) measure 2.22:1 on #0B0B0C and 1.96:1 on #1533AC. That is fine for decorative rules, but don't use them as the only boundary of an interactive control (WCAG 1.4.11 needs 3:1).

## Human UX

| Aspect | Status | Rationale | Evidence / Findings |
|---|---|---|---|
| clarity | not-tested | skipped — owned by dont-make-me-think | — |
| brand | issues | The approved direction (and the game and share card) use sharp corners, Barlow type, black plates and a road-sign wordmark. The site uses rounded pills and cards, system fonts (rendered Noto Sans/Arial), shifted colour values and an SVG that doesn't resemble the game. | E2–E6 / F1, F2 |
| responsive | issues | No overflow at 375/390/1440 or on privacy/support at 320. Index overflows at 320 and 360 because the nav can't wrap. Nav hit areas are 20 px tall. | E3, E7, E8 / F3 |
| accessibility | issues | Contrast passes AA everywhere sampled. Reflow fails at 320 px (WCAG 1.4.10), and index lacks a `main` landmark. Not tested: screen reader, manual keyboard order, focus ring on `summary`. | E7, E9, E10 / F3, F4 |
| performance | pass | Lab only: a single inline-CSS HTML request per page, no fonts, scripts or images, CLS 0. No field CWV. Adding fonts and screenshots (T4/T5) has acceptance checks to keep this. | E12 |
| conversion | issues | The value is stated well, but the primary CTA is a dead, button-looking pill, and the page never shows the real game. | E3, E15 / F5, F2 |

## AI/Search AX

| Aspect | Status | Rationale | Evidence / Findings |
|---|---|---|---|
| robots-sitemap | not-tested | skipped — owned by website-agent-readiness | — |
| structured-data | issues | WebSite + VideoGame/MobileApplication + FAQPage parse and match the visible text. Two gaps: the declared screenshots aren't visible, and there is no publisher entity. Rich-result eligibility was not assessed (FAQ rich results are limited by Google regardless). | E11 / F2, F6 |
| markdown-pages | not-tested | skipped — owned by website-agent-readiness | — |
| llms-txt | pass | H1, summary blockquote, key facts, curated canonical links, contact. Accurate vs pages. llms.txt is a proposal, so no provider adoption is claimed. It lives under `/rambutan-row-site/`, not the host root. | E1, E13 |
| crawler-access | not-tested | skipped — owned by website-agent-readiness | — |
| ai-actions | pass | No copy/share/open-in-AI controls, and none is needed for a 3-page pre-launch site. Canonical URLs and the share card are valid. The scan's MCP/A2A/API-catalog/WebMCP failures don't apply to a static site with no API. Optional, not defects. | E11, E14 |

## Prioritized Findings

**F1 — Site styling does not follow the approved Stand Notice direction** · brand · observed · medium · confidence high · E2, E3, E4, E5, E6
The game UI and `og-image.png` already show the target look. The site instead has 8–18 px radii (index.html:102,113,118,125,130), system/Avenir font stacks that render as Noto Sans on index and Arial for the privacy/support wordmark, a rounded outline-pill wordmark, and tokens shifted from the spec (#1A3591 vs #1533AC, #D9368B vs #C8268A, #C6E33A vs #C4DE30). There are no black plates, white primary cells or triangle marks. Visitors coming from the share card or the App Store will land on a different-looking brand.
*Fix:* one shared token block for all three pages: `--sky-hi #09185E; --sky #1533AC; --sky-lo #2B52D6; --glow #C8268A; --cane #C4DE30; --plate #0B0B0C; --rule rgba(255,255,255,.26)`. Set `border-radius:0` everywhere and self-host subset woff2 Barlow / Barlow Semi Condensed / Barlow Condensed with `font-display:swap`. Use the square road-sign wordmark plate with arrow from og-image.png, black plates for cards and FAQ, a white cell for the main action, and triangle bullets.

**F2 — Real game screenshots are never shown** · brand (+conversion, structured-data) · observed · medium · confidence high · E3, E5, E11
`img/game-*`, `img/row1-*` and `img/home-*` exist and are declared as JSON-LD `screenshot` (index.html:46-50), but no `<img>` uses them. The hero SVG (index.html:169-222) uses its own palette and has no game UI. At 390 px it starts below the CTA (E3).
*Fix:* show the three screenshots in a phone frame in the hero and in How it works, with `srcset` 320w/640w, width/height, descriptive alt, and lazy-loading below the fold.

**F3 — Sideways scroll at 320–360 px; Support link cut off; 20 px nav targets** · responsive (+accessibility) · observed · medium · confidence high · E7, E8
`header.top` (index.html:98) can't wrap, so the nav ends at x=369 (scrollWidth 369 at 320 and 360). At 320 the "Support" link is clipped (WCAG 1.4.10 Reflow). Nav links are 20 px tall. That passes WCAG 2.5.8 only through the spacing exception and falls well below Apple's 44 pt touch target.
*Fix:* `flex-wrap:wrap` on the header (or the nav under the wordmark below ~400 px), smaller gaps, and padding on nav links for a hit area of at least 44 px.

**F5 — The only call to action is a non-interactive pill styled as a button** · conversion · observed · medium · confidence medium · E3, E15
`span.soon role=note` (index.html:111-115, 163, 293) has a pressed-button shadow and a button shape, but tapping it does nothing. The hero offers no other next step. The effect on interest is unmeasured (no analytics), so no uplift is claimed.
*Fix:* restyle it as a Stand Notice status plate (black plate, triangle mark, no raised shadow) and add one real white-cell action, e.g. "See a row play" → screenshots/#how. When an App Store page exists (App Store pre-orders can open before release), swap in Apple's official badge with an App Store Connect campaign link. That counts taps with no site tracking and keeps the "no tracking" stance.

**F4 — index.html has no `main` landmark** · accessibility · observed · low · confidence high · E10
Privacy and support pages use `<main>`; the home page doesn't (WCAG 1.3.1).
*Fix:* wrap the hero and content sections in one `<main>`.

**F6 — No publisher/author entity in JSON-LD** · structured-data · observed · low · confidence high · E11
`#game` has no `publisher`/`author`, and support.html:46-51 declares an Organization without `@id`.
*Fix:* define one Organization `…/#publisher` (name, email), reference it from `#game` and the support page. Add no ratings, reviews or release date before they exist.

## Improvement Plan

| Task | Phase | Priority | Findings | Owner | Effort | Depends | Expected impact | Acceptance checks |
|---|---|---|---|---|---|---|---|---|
| T1 Measure on a real iPhone: Safari, VoiceOver, keyboard | 0 | P2 | — (measurement) | QA/a11y | S | — | Closes iOS font and AT gaps | Notes for 3 pages in iPhone Safari (font, no sideways scroll); VoiceOver rotor lists landmarks and headings; keyboard reaches every link and summary with visible focus |
| T2 Header reflow at 320 px, 44 px nav hit areas | 1 | P2 | F3 | frontend | S | — | No sideways scroll; Support link reachable | scrollWidth = clientWidth at 320/360/375/390; Support visible at 320; nav link boxes ≥ 44 px tall |
| T3 Add `<main>` to index.html | 1 | P3 | F4 | frontend | XS | — | Consistent landmarks | Exactly one `main` with hero and sections; header and footer outside |
| T4 Re-skin to Stand Notice tokens, Barlow, sharp corners | 2 | P2 | F1 | design/frontend | M | — | Site, share card and game read as one brand | No non-zero `border-radius`; platform fonts report Barlow family on h1/.sign/body at 390 and 1440 on all pages; tokens match spec; text pairs re-measured ≥ 4.5:1 (≥ 3:1 large); wordmark matches og-image plate; fonts self-hosted, subset, swap; CLS 0; T2 check still passes; privacy text diff empty |
| T5 Show real game screenshots | 2 | P2 | F2 | frontend/content | S | T4 | Visitors see the actual game; JSON-LD matches page | 3 screenshots visible at 390 and 1440 with srcset, width/height, alt; one in the 1440 first viewport and right after the hero copy at 390; every JSON-LD screenshot URL rendered; CLS 0 |
| T6 Status plate instead of a faux button, plus one real hero action | 2 | P2 | F5 | design/content | S | T4 | No dead tap; a next step now, a store link at launch | No non-interactive element styled as a button; exactly one focusable hero primary action that navigates; launch checklist item to swap in the App Store badge + campaign link |
| T7 Publisher Organization with stable @id | 2 | P3 | F6 | frontend/SEO | XS | — | Clearer entity graph | All JSON-LD parses; `#game` publisher/author point to one @id reused by support.html; no ratings, reviews or date added |

T5 and T6 depend on T4 so the screenshots frame and the status plate are built once in the new visual system. T2's acceptance check must still pass after T4 changes the header plate.

## Limitations and Next Step

- Rendering was checked only in headless Linux Chromium. iPhone Safari would substitute Avenir Next Condensed for headings, and that was not observed (T1). No screen reader or manual keyboard run. Performance numbers are localhost lab values, not field Core Web Vitals.
- The agent-readiness scan (2/5) was reused, not re-run, and was taken against the older live copy. Its protocol items belong to website-agent-readiness.
- `evidence/head.json` "title" concatenates the page title with the SVG `<title>`. That is an artifact of how head.json was derived, not a site defect: the document `<title>` at index.html:6 is correct.
- Target-state check: sha256 of every file in the worktree was taken before inspection and again after writing. All audited files are unchanged. One addition appeared that this audit did not make: untracked `fonts/` (barlow-400/600, barlow-condensed-600/700 .woff2, OFL-Barlow.txt), timestamped 2026-12-09 14:41:54 +07, most likely another member of the orchestrated run. Confirm who owns it. If it is kept, T4 can use these files, but Barlow Semi Condensed is not included.
- Privacy page: no meaning change is proposed. T4 restyles it only, and its acceptance check requires an empty text diff.
- No WCAG conformance, ranking, AI citation or conversion uplift is claimed.
- Artifacts: `/tmp/claude-1000/s/210885649963/scratchpad/design-optimizer/rambutan-row-site-20261209T0740Z/reports/ux-ax-review/UX_AX_REVIEW.md`, `/tmp/claude-1000/s/210885649963/scratchpad/design-optimizer/rambutan-row-site-20261209T0740Z/reports/ux-ax-review/ux-ax-findings.json`.

Would you like me to implement any of these fixes? Choose the finding/task IDs and scope.
