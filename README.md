# Digital Product Platform Fee & Net Payout Calculator

A free, single-page web tool that compares what creators actually keep after platform fees on systeme.io, Kit, Payhip, Gumroad, Stripe Managed Payments and other digital product platforms — and how much more they'd earn than on Lemon Squeezy (which stops processing payments on March 31, 2027).

- **Live tool:** static site, no build step, no external requests (inline CSS & JS in `index.html`)
- **Fees verified:** December 2026

## Files

| File | Purpose |
| --- | --- |
| `index.html` | Digital Product Platform Fee & Net Payout Calculator (`/`) — includes an **Embed this calculator** builder (customize default price/sales, live preview, 1-click `<iframe>` copy) |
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
| `robots.txt` | Allows all crawlers |

Each page is self-contained (inline CSS and JavaScript, no external requests) and shares the `.topnav` pill navigation linking all 10 calculators. Every page's footer links to `/#embedWidget`, the embed builder on the homepage.

## Deploy on Vercel

1. Import this repository at https://vercel.com/new
2. Framework preset: **Other** (no build command, output directory: root)
3. Deploy
