# Adopt OpenMBEE with a coding agent

Use this guide in the repository of the website being changed. It describes an
integration task, not permission to deploy, publish, or change account settings.
Follow that website's applicable agent instructions and the user's requested scope.
The design-system repository's AGENTS.md is for maintaining this library.

## 1. Inspect the website and system

Read the website's instructions, README, layouts/templates, styles, assets, build
commands, and relevant tests. Identify representative pages and behaviors to preserve:
navigation, URLs, forms, scripts, content, analytics, and responsive layouts.
Use its existing framework and package manager; propose production dependencies
only when needed and obtain the user's agreement before adding them.

From the design-system repository, read [DESIGN.md](../DESIGN.md),
[getting started](getting-started.md), [components](components.md),
[official guidelines](../guidelines/OpenMBEE_brandguidelines.pdf),
[asset usage](../assets/logos/README.md), and [release notes](releases.md).
Summarize which existing pages/components map to shared patterns before editing.

## 2. Choose a fixed source

Check the repository's actual published releases. Prefer a specific published
release and verify its supplied checksums. Read the documentation at that same
version so instructions match the files being adopted.

If no release exists, state that clearly. For an evaluation, use a full commit SHA
and record the source and checksum of the downloaded archive. Explain that an
unreleased commit is provisional. Resolve artwork distribution questions before
publishing copied artwork; preserve all license and attribution files.

Record the release/tag or full SHA, source URL, archive SHA-256, date, and local
vendor location in the consuming website's documentation. Never depend on a moving
branch for production CSS. A checksum detects file changes; it does not by itself
establish trust in the source or grant asset rights.

## 3. Integrate incrementally

Copy `design-system/` and the needed `assets/` into a versioned local vendor folder.
Retain LICENSE, font OFL, asset attribution and usage notes. Keep fonts beside their
stylesheet so relative URLs work. Adjust HTML links for the website's page paths.

Load the optional `fonts.css`, then `tokens.css`, `foundations.css`, and
`components.css`, following the [working example](getting-started.md).
Apply `.openmbee-theme` only where intended. Reuse documented component markup and
base/modifier classes; use the right heading levels for each page.

Start with a representative page, then update shared templates or generators.
Preserve content, links, behavior, and accessibility. Keep site-specific CSS and
semantic-token overrides in the website, outside the vendored files. Preserve
supplied logo proportions and clear space. Recheck contrast after overrides.
Avoid replacing working navigation or forms merely to match a static example.

## 4. Verify the consumer

Run the website's documented build and relevant checks. Confirm local CSS, fonts,
and images load on nested pages and in the deployed path structure. Review changed
pages at narrow and wide widths, 200% zoom, with keyboard navigation, and in all
used light/dark contexts. Check long content, focus, headings, link names, image
alternatives, and screen-reader behavior when available.

Use the library's examples as references, not as evidence that the consuming site
passes. Record actual commands, results, manual test contexts, and skipped checks.
Fix regressions before expanding the migration. Keep the previous vendor version
available until verification succeeds.

## 5. Hand off a reviewable change

Report the pinned source and checksum, pages/templates changed, component mapping,
site overrides, checks performed/skipped, unresolved issues, and how to roll back.
Update the website's adoption documentation with upgrade instructions.
Commit, push, deploy, or publish only within the user's authorization. For future
upgrades, review release notes, change the pinned version explicitly, and repeat
consumer validation.
