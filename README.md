# datelock-site

Marketing and legal site for **DateLock**, a Shopify app: customers pick a delivery date before
checkout, checkout needs one to finish, and the date is saved on the order.

- **Live:** https://getdatelock.com
- **App Store listing:** https://apps.shopify.com/datelock

## About

Static [Jekyll](https://jekyllrb.com/) site served by GitHub Pages on a custom domain. It is
kept separate from the application so the marketing and legal pages stay available
independently of the app, with no cold start.

| Path | Contents |
|---|---|
| `index.md` | Landing page |
| `privacy-policy.md` | Privacy Policy |
| `terms-of-use.md` | Terms of Use |
| `data-processing-agreement.md` | Merchant Data Processing Agreement (GDPR Art. 28) |
| `holiday-closures.md` | Guide: closing for the holidays with blackout dates |
| `shopify-estimated-delivery-date.md` | Guide: Shopify's estimated delivery dates (Automated/Manual/Off) vs a picker; avoid two dates |
| `shopify-packing-slip-delivery-date.md` | Guide: print the chosen date on Shopify packing slips (snippet = app home #16; tested 12-07, not in Shopify's variable list); bulk print by tag |
| `shopify-blackout-dates.md` | Guide: blackout dates, ranges and closed days; what Shopify has; checkout refusal; lead time counts closed days |
| `add-delivery-date-shopify.md` | Guide: short answer to "how to add a delivery date in Shopify", links into the setup guide |
| `bakery.md` | Guide: DateLock for bakeries (Bakery preset, notice, closed days, daily tag) |
| `florist.md` | Guide: DateLock for florists (same-day cutoff, busy weeks, phone orders); no Buy it now or card-message claims while F7 is open |
| `setup-guide.md` | Guide: full setup, step by step (mirrors the app home page; the email snippet is copied from `EMAIL_SNIPPET` in the app's `app._index.tsx`, so change both together) |
| `404.html` | Not-found page (GitHub Pages serves it with status 404) |
| `favicon.ico` | Browser tab icon (16, 32, 48 px) |
| `robots.txt` | Lets every crawler in and points to `sitemap.xml` (built by jekyll-sitemap) |
| `_layouts/`, `_includes/` | Page templates and shared partials |
| `assets/` | Stylesheet, icons, screenshots, and demo media |

Each page's `last_modified_at` front matter becomes its sitemap `<lastmod>`. Change it on every real content edit.

---

© PandaTech. Site content and brand assets are proprietary; all rights reserved.
