# AutoWarning Guide v1.0

A static automotive reference website for dashboard warning lights and generic OBD-II diagnostic trouble codes.

## Included
- Modern responsive dark automotive design
- 20 dashboard warning-light reference entries
- 20 generic OBD-II code reference entries
- Individual static SEO-friendly article pages
- Client-side search across titles, codes, descriptions, categories, and search terms
- Warning-light and OBD-II category indexes
- Cloudflare Pages-compatible static output
- Editorial, privacy, about, and contact starter pages

## Requirements
- Node.js 20.3.0+ recommended
- npm

## Run locally
```bash
npm install
npm run dev
```

## Build
```bash
npm run build
npm run preview
```
The static site is generated in `dist/`.

## Deploy to Cloudflare Pages
1. Upload this project to a GitHub repository.
2. In Cloudflare, create a Pages project and connect the repository.
3. Framework preset: Astro.
4. Build command: `npm run build`.
5. Build output directory: `dist`.
6. Deploy.

Alternatively, build locally and deploy the `dist/` folder using Cloudflare Pages direct upload.

## Before public launch
- Replace `YOUR-DOMAIN.example` in `public/robots.txt` and the homepage structured data with the real domain.
- Add a real monitored contact email or contact form.
- Review and expand the privacy policy to match analytics, advertising, and affiliate services actually enabled.
- Verify each article against current manufacturer service information and authoritative references.
- Add citations/source links to individual articles before treating them as fully researched editorial content.
- Review severity and safety wording for vehicle-specific differences.
- Add original or properly licensed warning-symbol illustrations.
- Test search, mobile layouts, navigation, and every generated URL.

## Content editing
- Dashboard warning lights: `src/data/warning-lights.json`
- OBD-II codes: `src/data/obd-codes.json`
- Search index: `public/search-index.json`

When adding or editing an entry, update the search index as well. Article pages are generated from the JSON records during the Astro build.

## Important
This is an educational starter reference, not a professional diagnostic service. A trouble code identifies a detected condition, not necessarily a failed component. Always follow the vehicle owner's manual and use qualified diagnosis for safety-critical issues.


## Version 1.1.0 — Dashboard illustrations

- Added 20 original SVG dashboard warning-light illustrations in `public/images/warning-lights/`.
- Warning-light directory cards and individual detail pages now use the matching local SVG.
- No external image service or runtime image dependency is required.
- Illustrations include descriptive alt text and responsive sizing.

To publish this update, replace the files in your existing GitHub repository with this project version and push the changes. Cloudflare Pages will rebuild automatically.


### Dashboard symbol illustrations
The warning-light directory uses simple, generic dashboard-style SVG reference symbols (rather than decorative cards or stock photos). These are educational approximations: manufacturers may use different shapes, colors, and behaviors. Readers should verify the exact indicator in their vehicle owner manual.
