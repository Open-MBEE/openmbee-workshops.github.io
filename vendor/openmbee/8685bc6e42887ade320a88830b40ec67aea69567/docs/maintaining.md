# Maintaining the design system

Keep shared changes small and usable by plain static sites. Read the
[official guidelines](../guidelines/OpenMBEE_brandguidelines.pdf) and
[brand audit](brand-audit.md) before changing visual defaults.

## Decide where a change belongs

| Change | Location |
| --- | --- |
| Approved logo artwork | `assets/logos/`; retain originals and document their source |
| Official brand guidelines | `guidelines/`; preserve supplied documents |
| Reusable named colors, spacing, type, radii | `design-system/tokens.css` |
| Scoped typography, layout, theme behavior | `design-system/foundations.css` |
| Reusable component and variant styles | `design-system/components.css` |
| Font loading or licensed font files | `design-system/fonts.css` and `design-system/fonts/` |
| Demonstration markup | `examples/`; load the actual shared styles |
| Usage, provenance, accessibility, upgrade instructions | `docs/` |
| Navigation, content, sponsor records, generators, site-specific layouts | Consuming website repository |

Start with a real consumer need. If a pattern is specific to one page, keep it in
that website until there is a useful shared contract. This repository does not
need a framework or package dependency for routine CSS and HTML changes.

## Change an existing component

1. Read its CSS, documentation, examples, and known website usage. Identify which
   selectors, variables, and markup consumers already rely on.
2. Preserve existing behavior where practical. Use `openmbee-` class names and
   `--openmbee-` custom properties. Keep element styles inside the theme scope.
3. Update examples for each affected variant, including dark surfaces where relevant.
   Use real links or native controls and appropriate heading levels.
4. Update [components.md](components.md) for markup or behavior changes and
   [brand-audit.md](brand-audit.md) for palette or provenance changes.
5. Complete the checks below and describe any consumer migration in
   [releases.md](releases.md). Do not silently rename or remove a public class/token.

## Add a component or token

Document its purpose, base class, supported modifiers, required markup, responsive
behavior, and accessibility requirements. Include copyable HTML and a working
example. Reuse existing tokens before introducing new ones. State whether a new
color is an official brand value or a supporting UI choice; do not infer official
approval from its use on a website.

## Validate a change

Run from the repository root:

```sh
python3 scripts/check.py
bash scripts/package.sh
```

The Python check validates example asset paths and local fragments, shared stylesheet
loading, token references, the bundled font header/license, and a fixed set of contrast
pairs. When changing colors, update the relevant pairs in `scripts/check.py` and the
contrast table together. It does not derive contrast from rendered CSS, detect every
accessibility issue, validate HTML semantics, or test browser layout.

Open `examples/index.html`, `examples/organizations.html`, and
`examples/resources.html` locally in a browser. Check narrow and wide layouts,
200% zoom, long content, keyboard focus, disabled buttons, dark sections, and
screen-reader reading order and names. Check a representative consuming page when
possible. Record exactly what you checked and any checks you could not perform.

Inspect the generated archives: verify CSS, fonts/OFL, original assets, examples,
and docs are present and that examples open from the extracted directory.
Packaging success alone does not verify appearance. `dist/` is ignored; do not
commit generated archives as source.

## Review and handoff

In the change description, explain the consumer need, resulting behavior, affected
public classes/tokens, compatibility impact, documentation changes, and validation.
Include migration steps for breaking changes. Separate brand authority decisions
from implementation choices; record the source of any newly supplied assets.
Do not claim approval or testing that has not occurred.

The [release guide](releases.md) covers versioning, publication, consumer upgrades,
and rollback. The repository includes an MIT license for software and documentation. Confirm
distribution rights for supplied artwork before public release; the bundled font
keeps its existing OFL license. After publication,
update a real consumer to the exact release and verify it before expanding the library.
