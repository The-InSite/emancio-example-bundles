# The InSite — Website Content Export

- **Source site:** https://theinsite.dev/
- **Business name:** The InSite
- **Default language:** en
- **Content pages:** 6
- **Sections:** 26
- **Language:** en
- **Extraction coverage:** 99.6% of page copy and 100% of links captured

## What is inside

```text
├── README.md                 # This overview
├── PROMPTS.md                # Ready-to-paste prompts for Cursor, Lovable & Claude
├── site-content.json         # Structured site content (en)
└── assets/                   # Deduplicated, verified images & PDFs
```

## Media paths

Every image and downloadable file referenced in `site-content.json` uses a local relative path under `./assets/...`.

## Dynamic & Interactive Components Not Extracted

Static content exports capture visible page copy, structure, and media, not client-side JavaScript state or backend handlers. The following components on the source site require rebuilding or reconnecting to a backend/API:

- **Get my free sneak peek Form** (`/`)
- **Add to Opt-Out List Form** (`/crawler/`)
- **The web has changed. What about your site?** (`/`) — Interactive UI controls not exported (`Get my free sneak peek`; listed under `sections[].dropped_controls`).
- **See your own site, renovated.** (`/`) — Interactive UI controls not exported (`Get my free sneak peek`; listed under `sections[].dropped_controls`).
- **Your business** (`/`) — Interactive UI controls not exported (`AccommodationHotel, guest house, cabin, apartments`, `SpaDay spa, wellness, treatments`, `RestaurantRestaurant, café, bar`, `Any other businessShops, clinics, offices, studios`; listed under `sections[].dropped_controls`).

## SEO & AI Readiness

Checks run on the source site at export time:

- **15 images have empty alt text**
- **4 pages have a <title> outside the 30–60 character sweet spot**
  - `https://theinsite.dev/crawler/ (24 characters)`
  - `https://theinsite.dev/privacy/ (27 characters)`
  - `https://theinsite.dev/refund/ (26 characters)`
- **2 pages have a meta description outside the 70–160 character sweet spot**
  - `https://theinsite.dev/pricing/ (167 characters)`
  - `https://theinsite.dev/terms/ (53 characters)`
- **4 pages are missing a social share image (og:image)**
- **4 pages have no structured data (JSON-LD)**

## Security Heads-Up

- **No security issues found** — Fortunately, we couldn't find any security findings on your site (no hidden injected SEO links or unsafe files). No free gifts from us on this one.
