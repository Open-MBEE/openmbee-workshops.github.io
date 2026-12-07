# Brand audit

Inspected 2026-12-03. Sources:

- [Supplied official guidelines](../guidelines/OpenMBEE_brandguidelines.pdf),
  four pages; [existing asset notes](../assets/logos/README.md).
- [Main website](https://www.openmbee.org/) and its
  [stylesheet](https://www.openmbee.org/css/style.css).
- [Workshop website](https://workshops.openmbee.org/) and its
  [brand overrides](https://workshops.openmbee.org/brand/brand.css).

## Official identity

The PDF specifies dark blue `#10052F`, light blue `#64DDFA`, grey `#D6D6D6`, and
ABeeZee Regular. Primary logos work best on black. The supplied single colour
variant is for white backgrounds only. Preserve the clear zone shown in the PDF:
the text height plus the gap to the icon. Existing artwork is unchanged.

## Supporting website choices

The main site's `--text`, `--muted`, `--accent-ink`, `--alt`, `--line`, and `--violet`
map respectively to text `#1D1740`, muted `#5D587A`, link `#0A6F8C`, alternate
surface `#F3F2F8`, border `#E2E0EC`, and violet `#9D8CFF`. These are supporting UI
choices, not additions to the official palette. The shared system preserves the
1180px container, 14px card radius, 10px control radius, 26px card padding, and
30px panel padding. Buttons, panels, partner cards and resource links are extracted
from the main site's `.btn`, `.panel`, `.partner`, and `.res` patterns.

Workshop overrides use dark blue surfaces, white body text, grey muted text, and
light blue links. The optional dark scope follows that combination. Its alternate
surface and stronger border are supporting adaptations. The cyan and violet label
backgrounds are explicit opaque tints chosen for predictable contrast across scopes.
The shared library omits website navigation, hero artwork, sponsorship records,
page generation and content helpers. This is a focused extraction, not a complete
copy of either site's stylesheet.

## Contrast

WCAG relative luminance calculations in `scripts/check.py`; ratios rounded to two
decimal places. These text pairs exceed the 4.5:1 normal-text AA threshold.

| Foreground / background | Ratio |
| --- | --- |
| Body `#1D1740` / white | 16.82:1 |
| Muted `#5D587A` / white | 6.68:1 |
| Link/focus `#0A6F8C` / white | 5.73:1 |
| Muted / alternate `#F3F2F8` | 6.00:1 |
| Link / alternate | 5.15:1 |
| Dark text / light-blue action | 12.23:1 |
| White / dark blue | 19.36:1 |
| Grey / dark blue | 13.32:1 |
| Light blue / dark blue | 12.23:1 |
| Grey / dark alternate `#2A1D5C` | 10.11:1 |
| Light blue / dark alternate | 9.28:1 |
| Cyan label text / `#E3F9FE` | 5.25:1 |
| Violet label text `#4A37C9` / `#EDEAFF` | 6.64:1 |

Use dark text on cyan buttons, dark link ink on light surfaces, and cyan links on
dark surfaces. Do not use brand cyan, grey, or violet as small text on white.
Subtle borders are decorative; buttons and links have other visible affordances.
Disabled controls are inactive and excluded from the text contrast requirement.
These calculations do not establish full accessibility conformance. Browser layout,
zoom, keyboard, and screen-reader checks remain manual release gates.
