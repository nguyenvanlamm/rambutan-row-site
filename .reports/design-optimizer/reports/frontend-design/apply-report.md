# Apply report: frontend-design (+ surgical clarity fixes) · Rambutan Row site

Run: design-optimizer apply · 2026-12-09 · worktree `worktree-s9-site` · opt-in: yes (human pre-approved every gate, recorded at G4)
Brief: the game's approved "Stand Notice" direction (`rambutan-row/design-demos/a-stand-notice.html`, `direction-approved.md`):
cobalt blue-hour sky #09185E / #1533AC / #2B52D6, fuchsia afterglow #C8268A, chartreuse cane #C4DE30, near-black plates
#0B0B0C, white primary cells, hairline rules, square corners, Barlow / Barlow Condensed, triangle and arrow marks,
road-sign wordmark plate. Privacy page: wording only, meaning unchanged.

## Direction (one line)
Turn the site into the game's own Home screen: road-sign wordmark plate, a white "Open Up"-style primary cell and a
near-black plate beside it, the Orchard as a numbered directory board, the real build screenshots instead of a drawn scene.

## Files
- `site.css` (new): one shared token block and components for all three pages (replaces three inline `<style>` blocks).
- `fonts/` (new): Barlow 400/600, Barlow Condensed 600/700, subset to Latin, woff2 (~19 KB each), `OFL-Barlow.txt`
  (SIL OFL 1.1, copied from the game's bundled font licence). Barlow Semi Condensed is not used on the site.
- `index.html`: body rebuilt (see findings below); JSON-LD gains an `Organization #publisher` referenced by the game.
- `support.html`: shared look + top nav; "How to play" split into 5 steps; the win sentence rewritten.
- `privacy.html`: shared look + top nav only; every sentence of the policy is unchanged (text diff empty apart from class names).

## Findings applied (IDs from design-optimization.md)
D-01 Stand Notice re-skin · D-02 real screenshots (hero: game; How it works: row1 + home) · D-03 header wraps, nav
targets ≥ 44 px, all nav links kept on mobile · D-04 "Coming soon" is a flat status plate, hero gets a real action
("See how a row plays" → #how) · D-05 Web Share button with copy-link fallback (hero and closing band) · D-06 support
How to play as steps + corrected win rule · D-07 jargon explained (row = level, honesty box, result words with
meanings, "a bend at the bottom" caption) · D-08 the two loop sections merged into one 3-step "How a row plays" with the
twist as step 02 · D-09 hero says "About ten seconds a try" and the trust row leads with "120 rows, 60 free" · D-10
`<main>` landmark + skip link on every page · D-11 nav on privacy/support with `aria-current` · D-12 closing band links
to the email instead of the support wall of text · D-13 publisher Organization `@id` linked from game and support.

## Checks
- Responsive (Playwright Chromium): 320, 390, 820, 1440 px on all three pages; `scrollWidth` ≤ viewport everywhere
  (before: 369 px at 320/360). Screenshots: `.reports/design-optimizer/after-screenshots/`.
- Contrast (computed, WCAG 2.x): white/#0B0B0C 19.67 · #C4DE30/#0B0B0C 12.96 · #D6DEFA/#1533AC 7.47 ·
  #D6DEFA/#2B52D6 4.78 · #A1A1A6/#0B0B0C 7.65 · #A1A1A6/#18181B 6.89 · white/#1C45CC 7.57 · white/#C8268A 5.12 ·
  #3A3A3F/white 11.31 · #0B0B0C/#C4DE30 12.96. Lowest text pair 4.78:1 (body size). Hairlines are decoration only;
  every control has a solid 2 px edge or a filled plate.
- Interaction: focus ring 3 px cane on every link/button; hover on cells, nav and links; share button tested with
  Web Share removed → "Link copied." and the clipboard holds the site URL; no console errors; all 4 font faces load.
- JSON-LD: all blocks parse. SEO audit script: 0 issues in site files (the hero-SVG `<title>` false positive is gone).
- Build: not run (static site, no build command). sync: worktree branched from `origin/main` at c9b97ba; no remote change since.

## Not applied (with reason)
- Prices on the page (viral #6): IAP prices are still placeholders until G3 (S5 is running); the page names the
  purchases without prices.
- "Which cane holds?" quiz (viral #4) and a gameplay video loop (viral #5): need new interactive art or a recorded
  build clip; left for after launch.
- Maker note with a name (viral #8) and testimonials (viral #14/#29): personal details / nothing to quote before launch.
- Comparison with "the usual draw-a-line puzzle" (viral #7): covered by the trust row (no ads, no lives or energy,
  no account); no competitor framing on a pre-launch page.
- Simpler social card (viral #9): the 1200×630 card from search-optimizer stays; revisit with the store screenshots.
- Real-iPhone Safari, VoiceOver and keyboard walk-through (ux-ax T1): not possible on this machine.

Result: COMPLETE. Wrote site.css, fonts/, and the three pages in the Stand Notice look with the real game screenshots.
