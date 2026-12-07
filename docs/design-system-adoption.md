# OpenMBEE design system adoption

## Source and status

Adopted 2026-12-07 from https://github.com/Open-MBEE/design-system-assets.
The GitHub releases endpoint returned no published releases. This is a provisional
integration of full commit `8685bc6e42887ade320a88830b40ec67aea69567`, not a released 0.1.0.

- Source archive: https://codeload.github.com/Open-MBEE/design-system-assets/tar.gz/8685bc6e42887ade320a88830b40ec67aea69567
- Downloaded archive SHA-256: `a32b466d62bfba71e7f14d0dc7f2c490614ae926826dc2e411281c309951058b`
- Vendor location: `vendor/openmbee/8685bc6e42887ade320a88830b40ec67aea69567/`
- No publisher checksum was available. This records the downloaded archive's digest;
  it is not an independent authenticity or artwork-rights verification.

Read the pinned adoption guide, DESIGN.md, getting-started guide, component reference,
logo usage notes, release notes, brand audit, and official PDF guidelines. The PDF's
clear-zone diagram was rendered and inspected. Those references are retained in
vendor alongside the MIT license and unchanged font OFL.

No upstream logo artwork was copied into the website. Existing website logos,
favicon, speaker photos, and workshop graphics remain unchanged. The upstream
asset usage notes are retained; artwork distribution rights remain unresolved
upstream and must be confirmed before introducing copied upstream artwork.

## Integration and mapping

All four root HTML pages load local `fonts.css`, `tokens.css`, `foundations.css`,
and `components.css`, followed by `brand/brand.css`. Google Fonts requests are
removed. The body opts into `openmbee-theme openmbee-dark` to preserve the existing
site palette. No package manager, dependency, build step, or JavaScript is added.

| Website pattern | Shared pattern |
| --- | --- |
| Page width | `openmbee-container` |
| Event, keynote, day and callout panels | `openmbee-panel` |
| Sponsor cards | `openmbee-organization-card` |
| Headline sponsor emphasis | `openmbee-panel--featured` alongside its panel base |
| Agenda and contribution buttons | `openmbee-button` |
| Keynote and sponsor grids | `openmbee-grid` |
| Agenda link group | `openmbee-actions` |
| Hero logo field | `openmbee-logo` |
| Introductory paragraph | `openmbee-lead` |

The featured sponsor also carries the `openmbee-panel` base required by its modifier.
Existing selectors remain as site-specific layout hooks. `brand/brand.css` bridges
legacy color aliases to shared semantic tokens and resolves inline stylesheet
specificity. It retains three chronological event tiles on wide screens, reading
widths, roomier section rhythm, dark disclosure navigation, sponsor hierarchy,
portrait crops, registration notes and the responsive menu. Component shapes,
paddings, typography, surfaces, focus and action colors use the shared tokens.
The hero logo retains the user-preferred dark-blue field rather than the shared black field; supplied artwork proportions are retained. The user-supplied horizontal SVG was verified byte-for-byte identical to the existing website asset.
Vendor files are not edited. Remaining inline styles belong to the website.

Navigation labels, URLs, anchors, text, registration destinations, PDF link,
external new-tab attributes, and `navigation.js` are preserved.

## Validation performed

- `node --test tests/navigation.test.cjs`: all three tests pass.
- `git diff --check`: passes.
- HTML parser comparison with pre-adoption copies: identical visible text and
  anchor href/target/rel sequences on all four pages.
- Local stylesheet, script and image paths resolve; vendored CSS, TTF and OFL
  match the pinned source byte for byte.
- Headless Chrome: all four pages at actual 500px and 1440px viewport widths,
  local font available, no missing images, no horizontal document overflow.
- Same-origin iframe checks at actual 320px and 720px content viewport widths:
  all four pages have no horizontal document overflow. Chrome's command-line
  320px request produced a 500px layout viewport, so it is not reported as a
  320px viewport test.
- Inspected Chrome screenshot captures of homepage at requested 1440px and
  sponsors at requested 320px. Captures cover the visible portions, not full pages.
- Fixed announcement banner links to inherit dark text on the cyan surface.
  The inherited shared palette uses white/grey/cyan on dark blue and dark blue
  on cyan actions, matching the source audit's tested color pairs.

Not performed: full-page visual review of every page, interactive browser keyboard
review, true browser 200% zoom, screen-reader review, cross-browser testing, or
live deployment checks. Navigation unit tests simulate a DOM and are not a substitute
for those reviews. Only the existing dark theme is used; no light mode is introduced.
The site has no build command. Do not infer accessibility conformance from these checks.

## Upgrade and rollback

For an upgrade, inspect actual published releases, release notes, and adoption docs
at that same version. Download and verify supplied checksums when available; record
its exact URL, version, digest, date, and new vendor directory. Keep this directory
until the new version passes consumer validation. Change all four stylesheet prefixes
explicitly; compare site overrides against new tokens and component contracts.
Repeat content/link/resource checks and the manual validation above.

For rollback of this provisional adoption, revert the adoption changes in the four
HTML files and `brand/brand.css` together, restoring the pre-adoption stylesheet
loading and classes. Preserve the sponsor, JPL and spacing work that preceded it.
Do not simply remove vendor files while HTML still references them. Once rollback
is verified, remove only the unused version directory. No commit, push or deployment
was performed as part of this adoption.
