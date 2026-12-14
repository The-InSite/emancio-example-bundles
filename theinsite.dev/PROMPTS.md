# Ready-to-Paste AI Builder Prompts

Use these prompts in **Cursor**, **Lovable**, **Claude**, or **v0** with this folder open. All factual copy, navigation, contact details, offerings, FAQs, and local `./assets/...` media are already extracted in `site-content.json`.

---

## 1. Cursor / Claude Code (Full Astro, Next.js, or React Static Site)

```text
Build a fast, modern, responsive static website for "The InSite" using ONLY the structured content in ./site-content.json and the local media files in ./assets/.

Requirements:
- Treat ./site-content.json as the single source of truth: do NOT invent prices, addresses, phone numbers, amenities, or testimonials.
- Render all images and file downloads from the local ./assets/ paths already referenced in site-content.json (ignore provenance URL fields like original_url or source_href).
- Sections: render sections[].blocks[] when non-empty; sections[].headings and sections[].texts are flat summaries mirroring blocks[] (use them only as a fallback when blocks[] is empty—never render both, or copy will duplicate).
- Routing: sections with page_slug "__home__" belong on "/"; other page_slug values and content_pages[] map to "/<slug>/" (do not emit a duplicate "/home/" route if content_pages[] also has "home").
- Links: navigation.primary[].route is a ready route path; actions[].ref ({ type, slug }) resolves to "/", "/about/", "/blog/", "/blog/<slug>/", "/events/", "/events/<slug>/", "/faq/", "/rooms/", "/<slug>/" (content_page or property), or "/<slug>/rooms/" (property_rooms); href is used for external URLs, tel:, mailto:, or ./assets/ downloads. Skip any unbuilt/unresolved item with no route, ref, href, or navigable children.
- Forms & interactive widgets: when forms[] is present, it lists extracted form schemas (heading, routes[], fields[], submit_labels[]) without backend action URLs or raw <form> HTML—recreate them as clean frontend forms wired to your own handler or mailto:. When sections[].dropped_controls[] is present or README.md notes dynamic components (e.g. client-side "Loading …" widgets), recreate them intentionally wired to live data/handlers rather than rendering dead buttons or loading placeholders.
- SEO & JSON-LD: use seo.title and seo.description, and generate fresh JSON-LD from business, contact, location, and seo rather than copying seo.structured_data verbatim (which may retain source-host URLs or HTML).
- Keep the layout accessible (semantic landmarks, proper heading hierarchy, alt text from each image's alt field) and mobile-first.
```

---

## 2. Lovable / v0 (Fresh Visual Redesign)

```text
I have uploaded a complete structured content export for "The InSite" (Single-language export (`site-content.json`).).

Design a fresh, editorial, high-craft website using the exact copy, section structure, contact details, and local ./assets/ images from site-content.json.
- Keep every factual detail (name, address, phone, email, opening hours, booking links, legal/policy notices) verbatim from site-content.json.
- Use the palette/theme hints in site-content.json if present, or propose a refined, high-contrast color system and typography pairing suited to a business brand.
```

---

## 3. Copy & SEO Polish Pass (Claude)

```text
Read ./site-content.json.
1. List any missing SEO descriptions, empty image alt texts, or incomplete sections.
2. Propose clearer headings and meta descriptions without changing any factual claims, locations, prices, or contact details.
3. Output a clean checklist or patch against ./site-content.json.
```
