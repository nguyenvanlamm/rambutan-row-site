# Design Optimization: https://nguyenvanlamm.github.io/rambutan-row-site/

Run: design-optimizer · 2026-12-09T07:40Z · mode: apply (opt-in yes, human pre-approved every gate, recorded at G4)
Evidence: .reports/design-optimizer/evidence/manifest.json (captured from the worktree at 49f3246, served locally) · AX ownership case: A
Members: dont-make-me-think √ COMPLETE (Thinking cost MODERATE) · ux-ax-review ~ PARTIAL (its only open point was an untracked `fonts/` folder that appeared during its run: that was this run's apply step starting early; its audited files hash-matched, so every finding stands) · website-agent-readiness √ PASS (2/5, scan reused from search-optimizer, not re-run) · viral-product-evaluator √ PASS (52/100) · frontend-design √ COMPLETE (apply)

## Summary
- Thinking cost (dont-make-me-think): MODERATE
- Agent-readiness score: 2/5 Bot-Aware (scanned once, 2026-12-09, before the search and design fixes were deployed)
- Virality score: 52/100 (Needs work)
- Findings: 0 P0 · 5 P1 · 7 P2 · 4 P3 (7 cross-member duplicates merged)

## Findings

| ID | Pri | Check | Finding | Evidence | Owner | Also reported by | Fix route / status |
|---|---|---|---|---|---|---|---|
| D-01 | P1 | brand | Site look is not the game's approved Stand Notice: rounded 8-18 px corners, system/Noto/Arial fonts, off-spec colours (#1A3591, #D9368B, #C6E33A), no plates, white cells or road-sign wordmark | ux-ax E2-E6; index.html:102-130 (before) | ux-ax-review (F1) | — | **Applied** (frontend-design): shared `site.css`, square corners, self-hosted Barlow (OFL), sign plate, ink plates, white primary cell, triangle marks |
| D-02 | P1 | brand | Real screenshots never shown; hero is a hand-drawn SVG unlike the game | index.html:168-224 (before) | ux-ax-review (F2) | dont-make-me-think U-02; viral #2 | **Applied**: game shot in hero, row1 + home in How a row plays, srcset 320/640, width/height, alt |
| D-03 | P1 | responsive | Sideways scroll at 320/360 px (scrollWidth 369), Support cut off, nav links 20 px tall; nav hides "How it works" on mobile | ux-ax E-responsive; index.html:147 | ux-ax-review (F3) | dont-make-me-think U-06 | **Applied**: header wraps, links ≥ 44 px, all links shown; no overflow 320-1440 |
| D-04 | P1 | conversion | "Coming soon" is a dead span styled as the main button; no real action in the hero | index.html:111-115,163,293 | ux-ax-review (F5) | dont-make-me-think U-01; viral #1 (P28) | **Applied**: flat status plate; primary cell "See how a row plays" → #how |
| D-05 | P1 | virality | Nothing to pass the game on with before launch | viral P28 | viral-product-evaluator (#1) | — | **Applied**: "Send to a puzzle friend" (Web Share API, copy-link fallback; nothing sent to any server) |
| D-06 | P2 | clarity | Support "How to play" is one 170-word paragraph; the win sentence reads as if a basket in the channel is a win | support.html:98 | dont-make-me-think (U-03) | — | **Applied**: 5 numbered steps; win rule reworded |
| D-07 | P2 | clarity | Game words unexplained (row, roost, honesty box, "a cane with a foot", Splash!/Too hot!/Spilled!) | index.html:223-260 | dont-make-me-think (U-04) | — | **Applied**: "A row is one level", honesty box explained, result words with meanings, caption reworded |
| D-08 | P2 | clarity | Two sections explain the same loop in six cards | index.html:229-249 | dont-make-me-think (U-05) | — | **Applied**: one 3-step "How a row plays", twist as step 02 |
| D-09 | P2 | virality | Hero lacks numbers; "about ten seconds" vs "six to eight seconds" | index.html hero | viral-product-evaluator (#3) | — | **Applied**: "About ten seconds a try" (draw + 6-8 s timer), "120 rows, 60 free" first in trust row |
| D-10 | P2 | accessibility | index.html has no `<main>` landmark | index.html | ux-ax-review (F4) | — | **Applied**: `<main>` + skip link on all pages |
| D-11 | P2 | clarity | Privacy and support have no top nav | privacy.html:84, support.html:90 | dont-make-me-think (U-07) | — | **Applied**: Home · Support · Privacy with `aria-current` |
| D-12 | P2 | virality | No prices on the page | viral P16 | viral-product-evaluator (#6) | — | **Not applied**: prices are placeholders until G3 (S5 in progress); add after G3 |
| D-13 | P3 | structured-data | Game has no publisher; support Organization has no @id | index.html JSON-LD | ux-ax-review (F6) | — | **Applied**: `Organization #publisher`, referenced from game, website and support |
| D-14 | P3 | clarity | Closing band repeats the hero and links to the support wall of text | index.html:289-295 | dont-make-me-think (U-08) | — | **Applied**: closing band offers share + "Questions? Write to us" |
| D-15 | P3 | meta-tags | Social card text small at feed size | og-image.png | viral-product-evaluator (#9) | — | **Not applied**: card kept; revisit with the store screenshots at S8 |
| D-16 | P3 | virality | No quiz/shareable moment, no gameplay loop, no maker note, no comparison, no testimonials | viral #4, #5, #7, #8; P14, P29 | viral-product-evaluator | — | **Not applied**: need new art or a recorded clip, personal details, or a live app; after launch |
| D-17 | P3 | agent-readiness-scan | 14 scan checks fail (Link headers, markdown negotiation, DNS-AID, API/OAuth/MCP/A2A/skills/WebMCP/ARD/PAP) | evidence/agent-readiness/scan.json | website-agent-readiness | — | Not fixable/applicable on GitHub Pages for a static game page; see search-optimization.md S-08/S-09. No issues filed |

## Skipped (owned elsewhere)
| Check | Skipped by | Owner |
|---|---|---|
| clarity | ux-ax-review | dont-make-me-think |
| robots-sitemap, markdown-pages, crawler-access | ux-ax-review | website-agent-readiness (case A; results in search-optimization.md S-01, S-06, S-08) |

## Covered with no finding
| Check | Owner | Note |
|---|---|---|
| performance | ux-ax-review | lab only: ~22 KB, 1 request, CLS 0 before; after: fonts 4×~19 KB preloaded 2, lazy below-fold images |
| llms-txt | ux-ax-review | present and accurate (added by search-optimizer) |
| ai-actions | ux-ax-review | no AI actions needed on a static game page |

## Not covered
| Check | Reason |
|---|---|
| — | every canonical check has an owner in this run |

## Member reports
- reports/dont-make-me-think/usability-review.md
- reports/ux-ax-review/UX_AX_REVIEW.md, ux-ax-findings.json
- reports/viral-product-evaluator/viral-evaluation.md
- reports/frontend-design/apply-report.md
- after-screenshots/ (320, 390, 820, 1440 px)
