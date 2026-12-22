# BuyerSculpt Studio

Responsive static website and operating toolkit for an independent B2B conversion and messaging studio.

## Site
- `index.html` — service landing page, clear scope/pricing references, illustrative examples, FAQ and browser-only Message Signal Check.
- `404.html`, `robots.txt` — static hosting support.
- `.github/workflows/pages.yml` — GitHub Pages deployment workflow.

## Operating toolkit
- `CLIENT_WORKFLOW.md` — enquiry-to-delivery process and stop conditions.
- `CLIENT_INTAKE.md` — client briefing template.
- `PROJECT_TRACKER.csv` — starter pipeline tracker.
- `EVIDENCE_TRAIL_TEMPLATE.md` — buyer signal register, claim ledger, conversion hypothesis and QA.
- `PROMOTION_KIT.md` — free, permission-based promotion copy.
- `SOCIAL_CONTENT_PACK.md` — organic post and community-response drafts.
- `sample-evidence-pack.html` — public, clearly fictional example of the working method.
- `favicon.svg` and `og-image.svg` — BuyerSculpt brand assets.
- `PROMOTION_PLAYBOOK_2026-12-09.md` — positioning, market evidence, channels and acquisition guardrails.
- `SITE_AUDIT.md` — competitive/product audit and launch standards.
- `MARKET_INTELLIGENCE_2026-12-09.md` — market signals and product decisions.
- `POSITIONING_DEMAND_SEO_ROADMAP_2026-12-11.md` — positioning, segment focus, demand validation, SEO/AI discoverability and product roadmap.
- `it-software-agencies.html` and `crm-revops-consultancies.html` — focused, buyer-intent pages for the initial target segments.
- `DAILY_OPERATIONS_2026-12-09.md` — dated acquisition status and blockers.
- `PRIVACY.md` — source privacy notice.
- `privacy.html` — public, linked privacy notice for the static site.
- `BRAND_VALIDATION_2026-12-11.md` — preliminary BuyerSculpt screening record and outstanding legal-clearance gates.

## Important status
The contact CTA prepares a local email draft to `hello.buyersculptstudio@gmail.com`. Visitors can open an email app or copy the brief into webmail. It is not a server-backed form and does not send automatic notifications. No enquiry database or analytics are configured. Payment readiness is not verified.

## GitHub Pages
1. Open **Settings → Pages**.
2. Under **Build and deployment**, select **GitHub Actions** as source.
3. Open **Actions** and confirm the deployment workflow succeeds.
4. Use the URL shown by the deployment job and test it on phone and desktop.
5. The Pages workflow stages only the public static files; operating notes and pipeline templates stay outside the website artifact. Run `python3 scripts/build_site.py` to validate and create a local `dist/` package for static hosting. The repo itself remains public; never commit client or private prospect data to it.
6. Keep canonicals, sitemap, robots and Open Graph URLs on the verified GitHub Pages domain until the independent replacement public hostname and migration/redirect plan are confirmed. Do not overwrite existing legacy Worker/sample links.

No paid domain, hosting upgrade, ads, subscriptions or metered automation are authorised. Do not describe the site as live until the HTTPS deployment URL is verified.