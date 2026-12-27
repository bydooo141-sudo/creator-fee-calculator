# Digital Product Platform Fee & Net Payout Calculator

A free, single-page web tool that compares what creators actually keep after platform fees on systeme.io, Kit, Payhip, Gumroad, Stripe Managed Payments, Paddle, Polar, Dodo Payments and Creem — with a **Seller country / payout region** filter (United States · South Korea · Global / Other) — and how much more they'd earn than on Lemon Squeezy (which stops processing payments on March 31, 2027).

The homepage calculator has a **Seller country / payout region** control. On *South Korea (MoR / Non-Stripe)* it ranks only merchant-of-record platforms with verified Korean payouts (Paddle, Polar, Dodo Payments, Creem, Gumroad, Payhip) and flags **Stripe Managed Payments** and Kit as unavailable for KR-based sellers; systeme.io is shown as not ranked (not a merchant of record). Fees and Korean payout eligibility were verified on 2026-12-20 from the providers' own pricing/supported-country pages (sources listed on the page).

- **Live tool:** static site, no build step, no external requests (inline CSS & JS in `index.html`)
- **Fees verified:** December 2026 (MoR alternatives and Korea payout eligibility: December 20, 2026)
- **Pre-rendered defaults:** each page's default KPI values, tables and charts are written into the static HTML by `scripts/prerender.py` (run after any calculator change; `--check` verifies sync).
- **Affiliate click measurement:** every systeme.io CTA points to `/go/systeme/<page>`, a static first-party redirect page on this domain — Vercel Hobby Web Analytics counts it in the Pages report (cookie-free), then the visitor is forwarded to `https://systeme.io/?sa=…` exactly as before. `/go/` is `noindex, nofollow` and disallowed in `robots.txt`; it is not in `sitemap.xml`.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | Digital Product Platform Fee & Net Payout Calculator (`/`) — includes the seller-country / payout-region filter, Korea-eligible MoR platforms, and an **Embed this calculator** builder (customize default price/sales, live preview, 1-click `<iframe>` copy **plus a plain HTML attribution backlink** for the host page) |
| `course-calculator.html` | Course & Membership Platform Fee Calculator (`/course-calculator`) |
| `patreon-vs-substack.html` | Patreon vs Substack Membership Fee Calculator (`/patreon-vs-substack`) |
| `etsy-vs-gumroad.html` | Etsy vs Gumroad vs Payhip vs systeme.io Digital Downloads Calculator (`/etsy-vs-gumroad`) |
| `email-list-cost.html` | Creator Email List & Newsletter Cost Calculator (`/email-list-cost`) |
| `stan-store-vs-beacons.html` | Stan Store vs Beacons vs Linktree vs systeme.io Link-in-Bio Store Fee Calculator (`/stan-store-vs-beacons`) |
| `shopify-vs-gumroad.html` | Shopify vs Gumroad vs Payhip vs systeme.io Digital Products Calculator (`/shopify-vs-gumroad`) |
| `newsletter-monetization.html` | Paid Newsletter Revenue & Fee Calculator (`/newsletter-monetization`) |
| `coaching-platform-fees.html` | 1:1 Coaching & Consulting Fee Calculator (`/coaching-platform-fees`) |
| `ebook-template-profit.html` | Ebook & Notion Template Profit Calculator (`/ebook-template-profit`) |
| `embed.html` | Lightweight, responsive iframe widget (`/embed`) — same fee math, no header/FAQ/footer, bottom attribution bar. Query params: `price`, `sales` (alias `units`), `intl`, `refund`, `gumroad=direct|discover` (e.g. `/embed?price=49&sales=20`). `noindex`, sends `stackfee-embed-height` postMessage so the host snippet can auto-resize the iframe. |
| `sitemap.xml` | All 10 calculator URLs for search engines |
| `vercel.json` | Clean URLs, security headers and cache headers for Vercel. `/((?!embed).*)` keeps `X-Frame-Options: SAMEORIGIN`; `/embed` omits it and sends `Content-Security-Policy: frame-ancestors *` so the widget can be iframed on other sites |
| `robots.txt` | Allows all crawlers; disallows `/go/` redirect pages |
| `scripts/prerender.py` | Pre-renders the default calculation results into the static HTML of all 10 pages (QuickJS + DOM stub; `--check` verifies the static HTML matches what JS computes on load) |
| `scripts/build_go_redirects.py` · `scripts/affiliate_redirects.json` | Routes every `a[data-affiliate]` link through a static first-party `/go/systeme/<page>` redirect page; `--check` verifies affiliate hrefs, redirect pages, robots.txt and sitemap are in sync (idempotent — run after adding/changing an affiliate link) |
| `go/systeme/*.html` | Generated redirect pages (`noindex, nofollow`): load `/_vercel/insights/script.js` so the visit is counted as a page view in Vercel Web Analytics, queue an `affiliate_redirect` event, then `location.replace()` to the exact original systeme.io affiliate URL (query `sa=` intact) after ~200 ms; `<meta http-equiv="refresh" content="1;url=…">` and a manual Continue link are the no-JS fallbacks |

Each page is self-contained (inline CSS and JavaScript, no external requests) and shares the `.topnav` pill navigation linking all 10 calculators. Every page's footer links to `/#embedWidget`, the embed builder on the homepage. The copied embed snippet contains the `<iframe>` plus an external attribution line (`<p>… by <a href="https://creator-fee-calculator.vercel.app/?utm_source=embed" target="_blank" rel="noopener">StackFee</a></p>`) that sits outside the iframe on the host page.

## Deploy on Vercel

1. Import this repository at https://vercel.com/new
2. Framework preset: **Other** (no build command, output directory: root)
3. Deploy
