# Cobblestone Shoe Repair — Website Concept Redesign

A responsive, multi-page front-end concept built with **plain HTML, CSS and Vanilla JavaScript**. No framework, backend, API integration, AI features, payment flow or online shop is used.

## Run locally
Open `index.html` in a browser, or serve this folder with a simple static server (recommended for fetch-based JSON data):

```bash
python -m http.server 8000
```
Then visit `http://localhost:8000`.

## Tools and technologies
- HTML5, CSS3, Vanilla JavaScript (ES6+)
- Google Fonts: DM Serif Display and Inter
- Browser Intl.DateTimeFormat, Geolocation, URLSearchParams, native form validation and file previews
- Google Maps embeds for published store addresses

## Project structure
- Eight content pages plus `404.html`
- `assets/css/styles.css`: shared responsive design system
- `assets/js/app.js`: interactions
- `assets/js/{services,products,stores,faq}.json`: single-source data files
- `screenshots/`: evidence folders and capture instructions
- `recording/`: screen-recording placeholder and instructions

## The 15 current-site problems and how this concept addresses them
1. About link opened `/reservations/`: replaced with a clean `about.html` route.
2. About copy said “over 60 years”: rewritten family history uses “since 1938 [Confirm with client]”.
3. Business name varied: uses “Cobblestone Shoe Repair” consistently.
4. Ladue and Town & Country details were missing: both locations are listed with `[Confirm with client]` for unpublished phone/hours.
5. Thirty services were a plain list: grouped into six categories, described and filterable by item/search.
6. No repair inquiry: added a four-step front-end repair request with photo checks and a clear non-booking success/summary message.
7. Hours were hard to read: store pages use separate day rows and highlight today through the data-driven status logic.
8. No open-now/directions: Central-time status and directions links are included; the geolocation action has a transparent fallback because verified coordinates are not provided.
9. Image alt text was missing/inconsistent: every authored content image has descriptive alt text.
10. Meta descriptions were missing/cut off: each page has its own concise title and description.
11. Typos/capitalization were inconsistent: visible copy and labels were normalized.
12. Unsourced statistic appeared on About: omitted entirely.
13. Repeated About copy/menu clutter: rewritten page content and shared, consistent navigation.
14. Footwear Facts were hidden/outdated: six rewritten Shoe Care Guide articles are visible.
15. Messy image filenames: project image assets and references use descriptive filenames; final stock image downloads should be named descriptively.

## Important data and launch checks
- Confirm the 1938 date with the client before removing `[Confirm]`.
- Sundays and Mondays are treated as closed as instructed; this is marked for confirmation.
- Ladue and Town & Country phone/hours are placeholders, not invented.
- Prices, turnaround times, warranties, payment methods and mail-in service are not stated.
- The repair form is front-end only. Photos are previewed locally; no data is transmitted or stored. The browser location permission flow is present, but distance sorting is intentionally awaiting verified store coordinates.
- The repair/replace checker provides general guidance only.
- The brief states there are 26 products but only names 15; the remaining 11 slots are confirmation placeholders, not invented products.
- Replace `YOUR-LIVE-DOMAIN` in `sitemap.xml` and `robots.txt` after deployment. Verified geo coordinates are also needed before adding the `geo` fields required by the brief.
- The `LocalBusiness`/`ShoeStore` JSON-LD for the two stores with published phone/hours is already embedded on the Locations page. Add verified geo coordinates once the client confirms them.
- Verify image licensing and download each chosen stock image from its Unsplash/Pexels source page, compress to WebP under 200 KB, and complete `CREDITS.md`. This build environment could not download external stock files, so remote image references are temporary and must be replaced by locally saved, credited files before final submission.

## Quality assurance still to perform on your computer
Test at 375px, 768px and 1280px+, check all navigation/forms and geolocation permission states, test Central-time status with Chrome Sensors set to Tokyo, run Lighthouse Desktop and Mobile, and validate Home with the W3C validator. Save genuine screenshots in the folders listed below. Do not report scores until captured.


## Visual refinement update
- Added a distinct visual atmosphere to each page hero while retaining the approved saddle-brown, brass, cream and charcoal palette.
- Repositioned the Home hero content to the lower-left corner for a stronger editorial composition.
- Refined typography scale, spacing, cards, image frames, buttons and footer details.
- Added a graceful visual fallback for remote images that fail to load.
- Stock photographs remain remote references and still need to be downloaded, compressed to WebP under 200 KB, and credited with verified Unsplash/Pexels source-page URLs before final hand-in.

## Distinct page redesign — December 2026
- Home: full-bleed image-led hero, expanded family/business story beside a large photo, fact rail, service-category tiles, before/after placeholder, store feature and review placeholders.
- Services: filter workbench with a dedicated category/search sidebar and a separate live results column.
- Repair Request: guided four-step form paired with a step-by-step information rail.
- Products: editorial product catalogue with four individually styled collection panels.
- Locations: two-column store directory with separate map gallery and location cards.
- About: expanded family-story composition with a chronological story rail and owner/training content.
- Shoe Care Guide: numbered editorial article index and separate repair-or-replace feature.
- FAQ: two-column help layout with a contextual information panel and keyboard-friendly accordion.
- Footer: the required concept disclaimer remains unchanged. A separate “Website design & build: Sahar Rezahi” line was added at the user's explicit request. **Note:** this personal credit conflicts with the original brief's instruction not to add the designer's name; remove that separate line if strict brief compliance is required.
- Home story copy is expanded using only details supplied in the project brief. The 1938 date remains marked for confirmation.

The redesigned HTML and CSS have been syntax-checked, and each page retains one H1 and the shared header/footer. Browser rendering, responsive-device testing, photo downloads/licensing, W3C validation, Lighthouse and live-link checks still need to be completed on a real browser/network before hand-in.


## December 2026 correction pass

- The service finder now includes an embedded 30-service fallback dataset, so the catalogue remains available when a local preview cannot fetch JSON (for example, when opened directly using `file://`).
- The home-page before/after slider now uses local WebP images and a working range control. The supplied comparison is a visual concept, not a verified customer case; replace it with client-approved photography before representing it as a real repair result.
- Added distinct full-page colour atmospheres and page-specific content treatments for Services, Repair Request, Products, Locations, About, Shoe Care Guide, FAQ and Home.
- The footer designer credit remains `Sahar Rezahi`, as requested.
