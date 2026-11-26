# SEO Roast Roadmap — barkatcartons.com (26 Nov 2026)

**Verdict:** Your site serves clean static HTML to Google and Bing, but Cloudflare returns `HTTP 403` to `PerplexityBot` and `ClaudeBot`, and 6 of 10 pages had fewer than 3 contextual body links.

## Fixed in This Commit (On-Page + Local SEO + Internal Linking)
- **Local SEO (`corrugated-box-hyderabad.html`):** Added verified Google Maps CID iframe (`cid=305341297154128408`) and full `LocalBusiness` JSON-LD (`hasMap`, `PostalAddress`, `GeoCoordinates`, `openingHoursSpecification`).
- **On-Page H1 & Title Alignment:**
  - `products.html`: H1 `Products Catalogue` -> `Corrugated Boxes & Master Cartons Catalogue` (aligned with `<title>`).
  - `about.html`: H1 `About Barkat Packaging` -> `About Barkat Packaging — Carton Factory in S.I.T.E. Hyderabad`.
  - `contact.html`: H1 `Contact Barkat Packaging` -> `Contact Barkat Packaging — S.I.T.E. Hyderabad Factory`.
  - `mango-export-packaging-standard-pakistan.html`: `<title>` trimmed from 58 chars to 51 chars (`Mango Export Packaging Standard Pakistan (SRO 192)`).
- **Internal Body Link Architecture:** Added contextual body links across `products.html`, `about.html`, `contact.html`, `corrugated-box-hyderabad.html`, `mango-carton.html`, and `agro-packaging.html` so every core page receives `>= 3` body links.

## Prioritized Remaining Actions
1. **Cloudflare AI Crawl Control (`HTTP 403` on `PerplexityBot` & `ClaudeBot`):** In Cloudflare Dashboard (`barkatcartons.com` -> **AI Crawl Control** / **Security -> Bots**), allow `PerplexityBot` and `ClaudeBot` so AI answer engines can read pricing and product specs.
2. **GSC Manual Request Indexing:** Click **Request indexing** in Google Search Console for the 5 pages gated by reCAPTCHA (`kharboza-carton.html`, `products.html`, `calculator.html`, `about.html`, `contact.html`).
3. **Bing Places Pin Fix:** Correct the Bing Places listing coordinates from `Hyderabad, TG, India` to `Plot F 9, S.I.T.E. Industrial Area, Hyderabad, Sindh, Pakistan` (`25.39689, 68.35685`).
