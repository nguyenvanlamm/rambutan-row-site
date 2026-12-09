# SEO & AI-Bot Audit: Rambutan Row site

Orchestrated by: search-optimizer · 2026-12-09 · repo: rambutan-row-site (worktree `worktree-s9-site`) · live: https://nguyenvanlamm.github.io/rambutan-row-site/
Evidence dir: `.reports/search-optimizer/evidence/` (deployed copies compared with the committed files) · skip-checks: none (scan case A; Step 8 reuses the scan)
Framework: static HTML (GitHub Pages from `main`, no build step, no workflow)

## Before (scripts/audit_seo.py on the committed files)

0 critical · 7 warning · 3 info

| Sev | File | Category | Finding |
|---|---|---|---|
| Warning | index.html | technical-seo | Meta description 196 chars (recommended 140-160) |
| Warning | index.html | technical-seo | "Title too long (129 chars)": **false positive**, the script joins the hero SVG's `<title>` to the page title; the real `<title>` is 53 chars |
| Warning | index.html | structured-data | No `og:image` (no social card image at all) |
| Info | index.html | structured-data | No Twitter Card tags |
| Warning | privacy.html, support.html | structured-data | No JSON-LD; no OpenGraph tags |
| Info | privacy.html, support.html | structured-data | No Twitter Card tags |
| Warning | project | ai-bot | No robots.txt at the site path (404 live); the host-root robots.txt does not name this site's sitemap |
| Warning | project | technical-seo | No sitemap.xml (404 at the site path and the host root) |
| Info | project | ai-bot | No llms.txt at the site path (404 live); the host-root llms.txt does not list Rambutan Row |

Manual review:
- JSON-LD on index was a single bare `VideoGame` (no WebSite, no offers, no FAQPage although the page has an FAQ).
- Favicon was an inline data-URI SVG drawn for the site, not the game's own mark; no apple-touch-icon; theme-color `#1A3591` (site) vs the game's cobalt `#1533AC`.
- Content: honest "coming soon" with no store link, consistent across pages; H1 present; FAQ answers concrete. No thin pages.
- `.well-known/ai-plugin.json`: optional and obsolete; not applicable (no API).

## Research note (Step 3)

Policy reused from the sibling sites audited on 2026-12-06..08 (same host, same pipeline): explicit allow groups for
GPTBot, OAI-SearchBot, ChatGPT-User, ClaudeBot, Claude-User, Claude-SearchBot, PerplexityBot, Perplexity-User,
Google-Extended, Applebot-Extended, CCBot, plus `Content-Signal: search=yes, ai-input=yes, ai-train=yes`; llms.txt in the
llmstxt.org shape (H1, blockquote summary, sections of links). No fresh web search was run in this pass.

## Plan (Step 5) - approved under the human's pre-approval (recorded at G4)

1. P1 `robots-sitemap`: add `sitemap.xml` (3 URLs) and a path-level `robots.txt` with the sitemap line; list the sitemap in the host-root robots.txt (other repo, done in the same S9 stage).
2. P1 `meta-tags`: 1200x630 `og-image.png` made from the game's real build screenshots; OG + Twitter cards on all three pages; description cut to 152 chars.
3. P1 `structured-data`: index gets `@graph` with WebSite + VideoGame/MobileApplication (price 0 only, "coming soon", no store URL, screenshots) + FAQPage mirroring the visible FAQ (a visible "When can I play?" item added); privacy gets WebPage + BreadcrumbList; support gets ContactPage + BreadcrumbList.
4. P2 `llms-txt`: `llms.txt` with key facts and page links; list it in the host-root llms.txt (other repo).
5. P2 `crawler-access`: explicit AI-bot allow group + Content-Signal in the path robots.txt (documentation copy; crawlers read the host root, which already allows them).
6. P3 `meta-tags`: game's own `favicon.svg` (assets/logo), `apple-touch-icon.png` (180 px from the 1024 app icon), theme-color `#1533AC`.

## After (Step 7)

`audit_seo.py`: 0 critical · 1 warning (the SVG-title false positive above, gone once the design pass replaced the hero
SVG) · project: robots.txt names the AI bots, sitemap and llms.txt present. All JSON-LD blocks parse (`json.loads`).

## Step 8 - agent readiness

REUSED: `evidence/agent-readiness/scan.json` (isitagentready.com, scanned 2026-12-09, before these fixes were deployed):
**2/5 Bot-Aware**, 4 pass · 14 fail · 6 neutral. No second scan ran.

Result: COMPLETE - every planned item applied in the site worktree and validated; the host-root listing is done in the `nguyenvanlamm.github.io` repo in the same stage.
