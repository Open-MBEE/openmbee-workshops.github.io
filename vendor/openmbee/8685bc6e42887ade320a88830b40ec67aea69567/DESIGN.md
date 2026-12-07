# Design of the OpenMBEE system

This system supplies portable brand assets and CSS for OpenMBEE static websites.
It uses plain HTML examples, local fonts, and no required JavaScript or build step.
Read this document when changing shared visuals or adopting the system in a website.

## Brand authority

The [official guidelines](guidelines/OpenMBEE_brandguidelines.pdf) and
[asset usage guide](assets/logos/README.md) define the identity. Preserve supplied
artwork, proportions, backgrounds, and isolation zones; consult the PDF diagrams
when applying clear space. The [brand audit](docs/brand-audit.md) separates those
rules from supporting website choices such as violet accents, UI tints, and radii.
An existing website treatment is evidence of implementation, not brand approval.
Bring unresolved identity questions to the maintainer rather than inventing rules.

## Architecture and boundaries

| File | Responsibility |
| --- | --- |
| `design-system/tokens.css` | Palette, semantic roles, spacing, typography, radii |
| `design-system/foundations.css` | Scoped typography, layout, and theme behavior |
| `design-system/components.css` | Reusable component styles and modifiers |
| `design-system/fonts.css` | Optional local ABeeZee loading |
| `examples/` | Working markup that loads the actual shared styles |

Preserve `--openmbee-` variables and `openmbee-` class names. Foundations opt in
through `.openmbee-theme`; they should not restyle a consumer's unrelated content.
Keep navigation content, sponsor records, generators, and site-specific layouts
in the consuming website. Introduce shared patterns in response to a real need.

## Tokens and components

Use semantic variables for text, links, surfaces, actions, and focus. Reuse existing
tokens before adding values. Overrides can change contrast; check the intended
foreground/background combination in both light and dark contexts. The
[audit](docs/brand-audit.md) records tested pairs and their limitations.

Each shared component needs a clear purpose, base class, supported modifiers,
semantic markup, variants/states, responsive behavior, accessibility guidance,
and copyable working HTML. Maintain these together in the
[component reference](docs/components.md) and [examples](examples/index.html).
Use native controls, descriptive links, meaningful headings, and visible focus.

## Validation and compatibility

Follow the [maintenance guide](docs/maintaining.md) for executable and manual checks.
Automated contrast and path checks are partial evidence; they do not establish
accessibility conformance. Report browser, viewport, keyboard, zoom, and assistive
technology checks actually performed, and explicitly identify skipped checks.

Public tokens, selectors, markup contracts, and visual defaults affect consumers.
Document incompatible changes and migration steps in the [release guide](docs/releases.md).
Consumers pin a version and keep overrides outside vendored files so upgrades and
rollback remain reviewable. For agent-assisted adoption, use the
[adoption guide](docs/adopt-with-agent.md).

## Provenance

Preserve the repository [MIT license](LICENSE) and bundled font
[OFL](design-system/fonts/OFL.txt). Confirm distribution rights for supplied artwork;
creator attribution alone does not establish permission. For new assets, record
source, creator, version/retrieval date, transformations, license/permission, and
required attribution. Keep unknown rights explicit.

The [research notes](docs/agent-design-research.md) explain external practices that
informed this documentation; external design systems do not define OpenMBEE identity.
