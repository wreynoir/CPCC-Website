# Verify CPCC site changes

Static site: `index.html`, `merch.html`, `rules.html`, `apply.html`, `404.html`, `styles.css`, `script.js`, `assets/`. No build step.

## Preview

From the repo root:

```bash
python3 -m http.server 8000
```

Open `http://localhost:8000/`. GitHub Pages publishes `main` from `/` to [https://centralparkcroquet.com](https://centralparkcroquet.com) (`CNAME`). After merge, re-check production.

Check every page at **~1440px** and **~390px**. Nav switches to the hamburger below 768px.

## Pages and sections

On both viewports, confirm no horizontal page overflow (`document.documentElement.scrollWidth` equals the viewport width).

### `index.html`

- Desktop nav: Experience, About, Schedule, Gallery, Rules, Merch, Membership. Hash links land on `#experience`, `#about`, `#schedule`, `#gallery`, `#membership`. Logo (`href="#"`) stays on the homepage.
- Mobile: hamburger opens/closes the menu; a link click closes it.
- Hero image and logo load. Sections render: Experience cards, About, Board (5 people), Schedule (`May 16` Season Opener, Completed, “The 2026 season has concluded…”), Gallery (6 photos), merch teaser (`#shop` → `merch.html`).
- Membership (`#membership`): “Applications for the 2026 Season are closed.” and **Applications Closed**. No apply form or apply CTA.
- Footer: Instagram, `mailto:hello@centralparkcroquet.com`, newsletter form, `© 2026 Central Park Croquet Club. All rights reserved.`

### `merch.html`

- Nav links go to `index.html#…`, `rules.html`, `merch.html`.
- Three seasons: 2026 (Blueprint Tee $25, Tote $15), 2025 (Play It As It Lies Tee $25, Club Cap $15), 2024 (Inaugural Tee $25).
- Carousel arrows and dots change images. Clicking a product opens the lightbox; arrows, thumbs, Escape, and overlay click work. Lightbox thumbs may scroll horizontally; the page itself must not.
- Shopify Buy Buttons load in each product slot (Add to cart). Tote shows the handle-color selector. Cart toggle/drawer opens. Buttons stay centered and do not overflow on mobile.
- Footer year **2026**.

### `rules.html`

- TOC hash links work. Court diagram (`assets/court-diagram.png`) loads. Rule cards and View Schedule / Back to Top work.
- Footer year **2026**.

### `apply.html`

- Title and heading: **Applications Closed**. Copy says 2026 applications are closed. Back to Club / Back to the Club / Instagram work. No application form.
- Footer: `© 2026 Central Park Croquet Club.`

### `404.html`

- Open a missing path (e.g. `/no-such-page`). “Out of Bounds”, Return to Clubhouse, View Schedule. Footer year **2026**.

## Assets and console

- No broken images on the pages above. Filenames with spaces are URL-encoded in `merch.html`.
- Internal links resolve. External: Instagram, Google Fonts, GSAP (`cdn.jsdelivr.net`), Shopify Buy Button SDK.
- DevTools console: no errors on load or while using nav, merch carousels, lightbox, or cart. Shopify/network warnings from third-party scripts are OK if the buttons still render.
- New or replaced images should be web-sized. Current outliers: `assets/gallery-4.jpg` (~6 MB, 5712×4284) and several merch PNGs over 1 MB. Do not recompress unrelated assets unless asked.

## Leave these alone

- Shopify store display name **Governors Island Crawfish Boil** is intentional (shared store).
- Shopify product title **CCPC 2024 Shirt** is an intentional leftover typo. Site copy still says Inaugural Tee.
- Do not change Shopify products, IDs, or prices without explicit user approval. Current listed prices: shirts $25.00, tote and cap $15.00.
- Unreferenced files in `assets/` (`about.png`, `hero.png`, `merch.png`, older merch shots, `board-chair.jpg`, `gallery-mallet.png`) are leftovers, not broken-image failures.
