# OpenMBEE workshops website

Static HTML for workshops.openmbee.org, published through this repository's GitHub Pages setup. No build step or package installation is required.

## Contributing

Follow [CONTRIBUTING.md](CONTRIBUTING.md): feature branch → PR into `develop` → PR from `develop` into `main`. Coordinate overlapping edits and urgent exceptions in the group. Maintainer setup is documented in [branch protection setup](docs/branch-protection.md).

## Content and editing

- `index.html`: workshop overview, event tiles with registration links, and brief keynote/activity highlights.
- `iw-workshop.html`: IW overview, registration, brief session highlights, and links to the full IW wiki program.
- `caltech-program.html`: Caltech and reception registration, keynote/activity highlights, and links to the full workshop wiki program.
- `travel.html`: recommended Pasadena hotels, arrival guidance, and links to venue information. Hotel recommendations use standard public links, without workshop room blocks or special rates.
- `awards.html`: award categories and the 2027 award announcement at the Caltech workshop.
- `sponsors.html`: sponsor roles, giving levels, sponsorship contact, and the prospectus in `OMBEE2027/openmbee-2027-sponsorship.pdf`.
- `brand/brand.css`: shared OpenMBEE brand styling; page layout styles also live in each HTML file.
- `navigation.js`: shared desktop/mobile menus and keyboard interactions.
- `brand/` and `OMBEE2027/`: logos and announcement artwork.

Maintain the detailed program exclusively on the wiki:

- [INCOSE IW OpenMBEE program](https://github.com/Open-MBEE/openmbee-workshops.github.io/wiki/INCOSE-IW-2027-OpenMBEE-Workshop)
- [Caltech workshop and JPL reception program](https://github.com/Open-MBEE/openmbee-workshops.github.io/wiki/OpenMBEE-Workshop-2027)

Edit HTML directly. Keep only brief keynote/activity highlights on the website; do not copy session-by-session schedules, draft timing tables, or pending agenda slots into the pages. There is no program JSON, template, or page-generation workflow.

Preserve the registration links inside the homepage event tiles and their existing wording. IW and Caltech have separate Google Forms, and the JPL reception requires its own registration for advance visitor checking. Check forms for current availability and requirements. Confirm fees, deadlines, access instructions, and any separate INCOSE registration requirements with the organizers before publishing policy claims. Form settings must be maintained separately.

Keep the registration banners on the homepage, IW page, and Caltech page in sync with the event tiles and registration details. The JPL reception deadlines are December 31, 2026 for foreign nationals and January 15, 2027 for all other attendees. Caltech workshop registration closes January 8, 2027.

The opening reception is February 3 at JPL; the Caltech workshop is February 4–5. Planned OpenMBEE IW sessions are January 30 and February 1, within the wider January 30–February 2 International Workshop. Consult the wiki for changes.

## Validation

Run `node --test tests/navigation.test.cjs` and `git diff --check`. Check local links, registration destinations, desktop/mobile navigation, keyboard focus, and page layout before publishing. The navigation tests exercise behavior with a simulated DOM; they do not replace browser or accessibility review.

Keep `CNAME`, `.nojekyll`, and the existing GitHub Pages configuration when publishing.

## Local preview

Run `python3 -m http.server 8000` from the repository root, then open `http://localhost:8000/sponsors.html`. External web links must use `target="_blank"` and `rel="noopener noreferrer"`.

## Design system

The site pages use a pinned, local OpenMBEE design system with self-hosted ABeeZee. See [adoption notes](docs/design-system-adoption.md) for the provisional source commit, archive checksum, component mapping, validation limits, and upgrade/rollback steps. Keep site overrides in `brand/brand.css`; do not edit `vendor/` files.
