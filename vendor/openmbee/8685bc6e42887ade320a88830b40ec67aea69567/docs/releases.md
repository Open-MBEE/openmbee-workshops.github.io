# Releases

## 0.1.0 — prepared, unpublished

Initial extracted system: official colors and ABeeZee Regular; supporting website
palette, spacing, buttons, panels, organization cards, resource links, labels, and
a dark section variant. Existing supplied artwork remains unchanged.

Before publication, the layout was simplified: `openmbee/logo/` moved to
`assets/logos/` and `openmbee/guidelines/` moved to `guidelines/`. Consumers of the
earlier checkout must update image and documentation paths; CSS/font paths are unchanged.

See the [maintenance guide](maintaining.md) for implementation and review expectations.

## Maintainer release procedure

1. Run `python3 scripts/check.py` and review examples in a browser.
2. Confirm distribution rights for supplied brand artwork; retain the repository MIT
   license and font OFL in the archives.
3. Set `VERSION`, update this changelog, and run `bash scripts/package.sh`.
4. Review archive contents. Each contains CSS, fonts/OFL, assets/guidelines,
   examples and documentation under `openmbee-branding-VERSION/`.
5. Commit and tag the reviewed version through the normal maintainer process.
   Publish a GitHub release with the ZIP, tar.gz and SHA-256 file from `dist/`.
6. Have consumers vendor that exact archive and record its checksum. Never link
   production CSS to a moving branch. Preserve relative font and image paths.

No commit, tag, upload, or website migration is performed by the package script.
Archives are portable but not byte reproducible: timestamps can change checksums.

Use semantic versions: patch for compatible fixes, minor for additions, major for
removed/renamed tokens, changed component contracts or incompatible visual defaults.
During 0.x, explicitly describe any breaking change in each release. Upgrade in a
separate website change, compare representative pages, and retain the old vendored
release until verification succeeds. Roll back by restoring the prior version paths.
