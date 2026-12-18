# Digital Product Platform Fee & Net Payout Calculator

A free, single-page web tool that compares what creators actually keep after platform fees on systeme.io, Kit, Payhip, Gumroad, Stripe Managed Payments and other digital product platforms — and how much more they'd earn than on Lemon Squeezy (which stops processing payments on March 31, 2027).

- **Live tool:** static site, no build step, no external requests (inline CSS & JS in `index.html`)
- **Fees verified:** December 2026

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The entire calculator — self-contained HTML, CSS and JavaScript |
| `vercel.json` | Clean URLs, security headers and cache headers for Vercel |
| `robots.txt` | Allows all crawlers |

## Deploy on Vercel

1. Import this repository at https://vercel.com/new
2. Framework preset: **Other** (no build command, output directory: root)
3. Deploy
