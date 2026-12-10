# Getting started

## Choose what to adopt

- **Brand assets only:** choose a logo from [the asset guide](../assets/logos/README.md)
  and follow its background, clear-space, and aspect-ratio rules.
- **Tokens only:** load `tokens.css` and use its variables in your own CSS.
- **Shared components:** load the stylesheets below and opt in with
  `.openmbee-theme`. Start with the supplied HTML rather than recreating the styles.

## Copy a version into your website

Download a specific published release and verify its SHA-256 checksum. Copy
`design-system/` and `assets/` together into, for example,
`vendor/openmbee/0.1.0/`. Keep the font directory beside `fonts.css`.
Version 0.1.0 is prepared locally; do not assume a hosted release exists yet.

```html
<link rel="stylesheet" href="vendor/openmbee/0.1.0/design-system/fonts.css">
<link rel="stylesheet" href="vendor/openmbee/0.1.0/design-system/tokens.css">
<link rel="stylesheet" href="vendor/openmbee/0.1.0/design-system/foundations.css">
<link rel="stylesheet" href="vendor/openmbee/0.1.0/design-system/components.css">
<section class="openmbee-theme">
  <div class="openmbee-container openmbee-section">
    <h2>Engineering together</h2>
    <a class="openmbee-button" href="/participate.html">Participate</a>
  </div>
</section>
```

Paths in the example are relative to the HTML page. Adjust the `vendor/` prefix
for nested pages or your site's asset root. Serve the font as a font asset and keep
its OFL file in the copied distribution. There are no remote font or CSS requests.

## Fonts and customization

`fonts.css` is optional; it hosts ABeeZee Regular with `font-display: swap`.
Only regular weight is bundled. Do not rely on a synthesized bold face for brand
headings. Font upstream: https://github.com/google/fonts/tree/main/ofl/abeezee
(downloaded 2026-12-03, unchanged TTF and OFL).

Tokens use `--openmbee-`; classes use `openmbee-`. Foundations style elements only
inside `.openmbee-theme`. The root tokens themselves do not restyle elements.
Components assume a theme ancestor (or the same element) and the documented load order.
Override variables on your theme wrapper after loading the styles. Recheck contrast
when changing semantic colors. Add `.openmbee-dark` to a section for the dark palette.

Keep custom overrides in your website's stylesheet rather than editing vendored
files. For example, load this after the shared styles:

```css
.community-page {
  --openmbee-width-site: 1000px;
}
```

```html
<main class="openmbee-theme community-page">
  <div class="openmbee-container">Your page content</div>
</main>
```

Use official palette values for brand identity. Treat radius, spacing and semantic
surface choices as UI conventions. See the [audit](brand-audit.md) before changing
colors; overrides can invalidate the recorded contrast results.

## Verify the integration

1. Open a representative page at 320px and desktop widths and at 200% zoom.
2. Tab through links and buttons; confirm focus stays visible on light and dark areas.
3. Confirm the font and images load from your own site without missing requests.
4. Check headings, link names, and image alternatives with a screen reader.
5. Record the adopted version, archive checksum, source, and any overrides in your
   website's documentation. Review [release notes](releases.md) before upgrades.

If styles do not appear, check paths and stylesheet order, then check that the
component is within `.openmbee-theme`. If a modifier has no effect, include its
base class too. If fonts fail, check the relative `fonts/ABeeZee-Regular.ttf` path.
If the result differs from the examples, inspect the consuming site's resets and
later CSS rules for overrides.

## Website migration

After maintainers publish a release, vendor its exact archive in the website and
record the version/checksum. Replace `.panel` with `.openmbee-panel`, `.btn.primary`
with `.openmbee-button`, `.btn.ghost` with `.openmbee-button--secondary` plus the base
class, `.partner` with `.openmbee-organization-card`, `.res` with
`.openmbee-resource-card`, and `.tag` with `.openmbee-label`.

Update generators to emit these classes. Keep site navigation, content, sponsorship
records, diagrams, and scripts in the website. Remove migrated CSS only after comparing
representative pages and checking mobile layout, contrast, focus, and link behavior.
The website migration is pending a published release; this repository does not change it.
