# SEO Roast Roadmap — barkatcartons.com (26 Nov 2026)

**Verdict:** Fixed. Static HTML, Google/Bing/AI search crawlers (`GPTBot`, `OAI-SearchBot`, `PerplexityBot`, `ClaudeBot`, `Bingbot`) all return `HTTP 200`, On-Page + Local SEO are deployed (`b900e8a`), and Bing Webmaster Tools Site Scan is queued.

## Fixed Today (26 Nov 2026)
- **Cloudflare AI Crawlers (`HTTP 403 -> HTTP 200`):** Changed Cloudflare **AI Crawler and Agent access policies** (`Training`, `Agents`, `Search`) to **Allow (do not block)**. Verified `GPTBot`, `OAI-SearchBot`, `PerplexityBot`, `ClaudeBot`, `Claude-SearchBot`, and `Bingbot` all return `HTTP 200`.
- **Cloudflare API Token Saved:** Created active `barkatcartons-agent` API token (saved locally in `Tools_And_Scripts/.cf_token.json`, excluded from git).
- **Local SEO (`corrugated-box-hyderabad.html` & `about.html`):** Added verified Google Maps CID iframe (`cid=305341297154128408`) and full `LocalBusiness` JSON-LD (`hasMap`, `PostalAddress`, `GeoCoordinates`, `openingHoursSpecification`).
- **On-Page H1 & Title Alignment:** Updated generic H1s on `products.html`, `about.html`, `contact.html` and trimmed `mango-export-packaging-standard-pakistan.html` `<title>` to 50 chars.
- **Internal Body Link Architecture:** Brought all 10 pages to `>= 3` contextual body inbound links.
- **Bing Webmaster Tools & Outlook (`jibran_pcc@hotmail.com`):** Verified `Recommendations` shows `No pages found` (0 errors) and initiated a **Site Scan** (`100` pages limit, `Queued`). Checked Outlook inbox (clean; `geezek.com` domain renewed 1 year; `Exporters.SG` account flagged as not approved).

## Remaining Manual Actions (Account/CAPTCHA Gated)
1. **Bing Places Address Pin (`Hyderabad, TG, India` -> `Hyderabad, Sindh, Pakistan`):**
   - `jibran_pcc@hotmail.com` has no Bing Places listing; searching Bing Places shows `Barkat Packaging (Hyderabad, TG, India | 0333 2622963)` is already claimed and verified under **`jibr******@*****.com`** (`jibranpccc@gmail.com`).
   - Sign into [bingplaces.com](https://www.bingplaces.com/) with **`jibranpccc@gmail.com`** (or click **Request access from owner** while signed in as `jibran_pcc@hotmail.com`) and update the address to `Plot F 9, S.I.T.E. Industrial Area, Hyderabad, Sindh, 71800, Pakistan` (`25.39689, 68.35685`).
2. **GSC Manual Request Indexing (reCAPTCHA-gated):** Click **Request indexing** in Google Search Console for `kharboza-carton.html`, `products.html`, `calculator.html`, `about.html`, and `contact.html`.
