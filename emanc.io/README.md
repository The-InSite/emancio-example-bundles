# Emancio — Website Content Export

- **Source site:** https://emanc.io/
- **Business name:** Emancio
- **Default language:** en
- **Content pages:** 4
- **Sections:** 15
- **Products:** 2
- **Verified local assets:** 4 file(s) in `./assets/`
- **Media size:** 728.2 KB
- **Language:** en
- **Extraction coverage:** 100% of page copy and 100% of links captured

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

- **Your Site's content, packed & ready to move** (`/`) — Interactive UI controls not exported (`Start free extraction`; listed under `sections[].dropped_controls`).
- **Your Site's content, packed & ready to move** (`/index-html/`) — Interactive UI controls not exported (`Start free extraction`; listed under `sections[].dropped_controls`).

## SEO & AI Readiness

Checks run on the source site at export time:

- **6 images have empty alt text**
- **3 pages have a <title> outside the 30–60 character sweet spot**
  - `https://emanc.io/privacy.html (17 characters)`
  - `https://emanc.io/refund.html (17 characters)`
  - `https://emanc.io/terms.html (26 characters)`
- **1 page has a meta description outside the 70–160 character sweet spot**
  - `https://emanc.io/privacy.html (67 characters)`
- **3 pages are missing a social share image (og:image)**
- **3 pages have no structured data (JSON-LD)**

## Security Heads-Up

- **No security issues found** — Fortunately, we couldn't find any security findings on your site (no hidden injected SEO links or unsafe files). No free gifts from us on this one.
