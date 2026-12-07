# Research: agent instructions and design guidance

Retrieved and inspected: **2026-12-03**. Repository: `Open-MBEE/design-system-assets`, local checkout `/home/rohan/branding`, branch `main`. This is research and a proposal, not adopted policy, brand approval, or an accessibility certification. This research preceded the documentation implementation; its outlines below record the original proposals.

## Findings

Use a short root `AGENTS.md` for actionable repository instructions and task-specific reading pointers. Use a short root `DESIGN.md` as a human-readable design contract and index into the existing documentation. These are recommendations for this repository, not a universal two-file standard. Keep the official OpenMBEE PDF and supplied asset guidance authoritative for identity; external systems inform implementation practices, not OpenMBEE branding.

The repo already documents most required practices. Avoid copying its component reference, contrast table, maintenance procedure, and release guide into new files. Link to the maintained detail and reserve the entry points for stable decisions and commands. Agent discovery differs by product and version; a Markdown filename alone does not establish enforcement.

## Repository evidence

Read: [README](../README.md), [CONTRIBUTING](../CONTRIBUTING.md), [asset guide](../assets/logos/README.md), [brand audit](brand-audit.md), [getting started](getting-started.md), [components](components.md), [maintaining](maintaining.md), [releases](releases.md), [tokens](../design-system/tokens.css), [checker](../scripts/check.py), [packager](../scripts/package.sh), and [CI workflow](../.github/workflows/check.yml). The official PDF was text-extracted with `pdftotext -layout`; no new visual assessment of its diagrams was performed.

- **Authority:** [official brand PDF](../guidelines/OpenMBEE_brandguidelines.pdf), pages 1–4, and supplied asset notes. The PDF specifies dark blue `#10052F`, light blue `#64DDFA`, grey `#D6D6D6`, and ABeeZee Regular. It describes primary logos on black, the clear-zone diagram, icon use, and a single-colour option for white backgrounds. Consult the diagram itself for exact application. The asset notes attribute artwork to Robert Sheppard Design Limited; that attribution is not proof of distribution permission.
- **Supporting implementation:** the audit distinguishes website-derived text/link/surface colours, spacing, radii and components from official identity. Do not promote violet, UI tints, or website styling into the official palette.
- **Architecture:** portable namespaced CSS, bundled fonts, plain HTML examples, no required package installation or JavaScript. `--openmbee-` variables and `openmbee-` classes are public integration surfaces; foundations are scoped by `.openmbee-theme`, with optional `.openmbee-dark`.
- **Existing verification:** `python3 scripts/check.py` checks local paths/fragments, stylesheet loading, variable references, font header/license text, and fixed contrast pairs. It does not inspect computed styles, HTML semantics, browser layout, or full accessibility. CI additionally packages and verifies archives/checksums.
- **Compatibility and provenance:** releases are vendored by version/checksum; 0.1.0 is documented as prepared but unpublished. MIT covers repository software/documentation; font OFL must remain; artwork distribution rights need confirmation before public release. Do not infer those rights from MIT.

## External evidence versus proposed application

| Primary-source evidence | Recommendation for this repository |
| --- | --- |
| **OpenAI:** Codex discovers global and project instructions, checks `AGENTS.override.md` before `AGENTS.md`, and combines applicable directory instructions; fallback names are configurable. [S1] | Start with one root `AGENTS.md`; nested overrides are unnecessary for this small repo. Explicitly direct visual tasks to `DESIGN.md` and the relevant docs. Do not change user configuration to make `DESIGN.md` discoverable. |
| **GitHub:** repository-wide Copilot guidance uses `.github/copilot-instructions.md`; path rules use `.github/instructions/*.instructions.md`. Copilot on GitHub also documents agent files, including nearest-directory `AGENTS.md` precedence; feature support varies. [S2] | Use the shared root instructions first. Only add a thin Copilot-specific entry point if an actual supported workflow needs it; verify that workflow rather than promising all Copilot surfaces behave identically. |
| **Anthropic:** `CLAUDE.md` provides project instructions. Current docs also support direct `AGENTS.md` loading from v2.1.277, normally when no qualifying `CLAUDE.md` exists at/above the working directory. Availability/settings can change this. `@AGENTS.md` imports are a documented fallback. Guidance should be concise; auto memory is separate. [S3] | Verify the installed version and loaded instruction sources before adding adapters. Avoid automatically creating `CLAUDE.md`, settings, or duplicate policy. A prose link is a reading pointer, not a guaranteed import. |
| **GOV.UK:** proposals need evidence of usefulness and uniqueness. Publication criteria include usability research with disabled users, consistency, versatility, and browser/assistive-technology/device testing. [S4] | Require a concrete consumer need, reuse an existing pattern when possible, and record contexts actually tested. Do not copy GOV.UK's institutional process or claim its research coverage for OpenMBEE. |
| **Carbon contributions:** experiments are separated from stable assets; component documentation covers usage, style, code, and accessibility. [S5] | Keep speculative page-specific patterns in consuming sites until a shared need is demonstrated. Extend the existing component reference and runnable examples together. No separate incubation service is needed. |
| **Carbon colour tokens:** token tables specify roles and theme-dependent values rather than only palette swatches. [S6] | Prefer existing semantic text, link, surface, action and focus variables. Document intended foreground/background pairs and light/dark behavior. Do not copy Carbon colours or introduce a token framework. |
| **DTCG Format 2025.10:** specifies an exchange format with types, descriptions, references and deprecation metadata. It is a Design Tokens Community Group report, explicitly not a W3C Standard. [S7] | Keep CSS custom properties as the current source of truth. Use the concepts for documentation; only propose a DTCG JSON export if a real tool integration requires it, with one authoritative source and round-trip validation. |
| **W3C WCAG 2.2:** includes text alternatives, colour independence, contrast, resize/reflow, keyboard operation, visible/unobscured focus, and target-size criteria. Normal-text AA contrast is generally 4.5:1, with defined exceptions. [S8] | Document applicable criteria and test contexts. Keep automated checks plus manual evaluation. Existing 44px button height is a local design choice, not proof that all target-size requirements or WCAG conformance are satisfied. |

**Discovery limit:** none of the instruction-discovery sources above establishes universal automatic loading of `DESIGN.md`. Treat it as ordinary repository documentation reached through an explicit instruction or user request. Tool-specific fallback/import support must not be described as a cross-agent standard. Instructions also do not replace CI, permissions, maintainer review, or authorization to publish.

## Proposed concise document outlines

These outlines are proposals only. Suggested size targets below are editorial choices, not product limits.

### Root `AGENTS.md` — approximately 40–60 lines

1. **Purpose and scope:** shared static-site brand assets/CSS/examples; retain the dependency-free architecture. Site content, navigation, generators and sponsor records belong in consumers.
2. **Read for the task:** use the routing table below. State that brand identity comes from the supplied PDF/asset notes and that website UI choices are separately recorded.
3. **Change rules:** read CSS, examples, docs and affected consumer contracts; preserve supplied assets, namespaces, theme scoping and licenses; reuse tokens; update relevant documentation/examples together. Ask before production dependencies. Preserve unrelated work.
4. **Verify from repository root:** name actual commands and manual checks; explain coverage limits and require reporting skipped checks. Documentation-only work needs no new implementation tests, consistent with CONTRIBUTING.
5. **Review and delivery:** explain need, public API/visual compatibility, provenance, checks and migration. Follow CONTRIBUTING's maintainer review process; do not invent additional approval requirements or treat agent output as brand approval. Do not commit, tag, publish or change settings without authorization.

| Task | Required reading pointer |
| --- | --- |
| Logos, colours, typography or asset replacement | `guidelines/OpenMBEE_brandguidelines.pdf`, `assets/logos/README.md`, `docs/brand-audit.md` |
| Shared visual changes | proposed `DESIGN.md`, `docs/maintaining.md`, relevant CSS and examples |
| Component or token contract | `docs/components.md`, `design-system/tokens.css`, affected foundations/components and examples |
| Consumer adoption or override | `docs/getting-started.md`, `docs/releases.md` |
| Packaging or publication | `docs/releases.md`, `scripts/package.sh`, `.github/workflows/check.yml` |

### Root `DESIGN.md` — approximately 60–90 lines

1. **Purpose and authority:** design contract for static-site consumers; link official PDF/assets first, audit second. Describe how unresolved brand questions go to the maintainer and asset rights holder as appropriate; record decisions rather than guessing approval.
2. **Identity essentials:** a short pointer to palette/type/logo rules, with source page references; preserve artwork and aspect ratios. Keep exact detailed rules in the asset guide rather than duplicating its tables.
3. **System principles:** reusable patterns from real consumer needs; scoped CSS; native HTML; local fonts; site-specific content stays outside the library.
4. **Tokens and themes:** distinguish official palette primitives from supporting UI/semantic roles. Reuse current variables; state light/dark foreground/background requirements, override effects and source location. Link the contrast audit and checker.
5. **Component contract:** purpose, when to use/avoid, base/modifier classes, required semantic markup, variants/states, responsive/long-content behavior, accessibility and copyable example; link `docs/components.md` and the three example pages.
6. **Validation and compatibility:** point to maintenance/release guides; require declared test context, limitations, affected public classes/tokens and migration notes. Separate a proposed design decision from a reviewed implementation.
7. **Provenance:** link asset/font/license records; record source, creator, retrieval/version, transformations, permission/license and attribution for new material. An unknown permission remains unknown until confirmed.

## Practical verification and review recommendations

Keep the executable procedure in `docs/maintaining.md`; the future instructions should point to it and repeat only the two principal commands:

```sh
python3 scripts/check.py
bash scripts/package.sh
```

For release/archive work, use the existing CI checksum and archive checks (`sha256sum --check`, `unzip -t`, `tar -tzf`) as documented there, and inspect extracted examples. Packaging writes ignored `dist/` files; it neither publishes nor certifies appearance. Check that future root guidance intended for consumers is actually shipped: the current packager copies selected root files and `docs/`, so root `DESIGN.md` would not automatically enter archives. Decide its audience before changing packaging in a later implementation.

For CSS/markup changes, record browser/version and viewport, all three examples, light/dark contexts, hover/focus/disabled states, long text, 320px layouts, 200% zoom, keyboard navigation and screen-reader names/order. These extend the repository's existing procedure; they are not evidence that those checks have happened. If adopting a WCAG 2.2 AA target, review the full applicable criteria, including reflow and focus obscuration, rather than using the contrast table as a conformance claim. [S8]

Keep human review proportional to the existing contribution policy: maintainer review assesses shared-system fit, brand-source fidelity, accessibility evidence, compatibility and unresolved rights. Record breaking selector/token/markup or visual-default changes in release notes and provide migration/rollback instructions. Do not silently rename a semantic variable to match a new convention; preserve consumer compatibility or explicitly version the change. This follows the local release contract, not an external system's governance.

## Limits and follow-up decisions

- This work researched current official web documentation and inspected local text/code; it did not authenticate to GitHub, re-check remote protections/releases, install tools, exercise agent discovery, or perform browser/assistive-technology testing.
- PDF extraction confirms text, not exact geometric interpretation of clear space. Preserve the original PDF and inspect its diagrams when implementing logo usage.
- Artwork distribution permission remains unresolved in the repository documentation. No external design-system source can resolve it.
- The old Carbon component contribution URL failed retrieval; the current official contribution overview supplied the evidence used here.
- Before implementing, choose whether `DESIGN.md` is a repository-only index or a distributed consumer document. Keep platform-specific adapters optional and based on demonstrated usage.

## Exact external sources

All sources below were retrieved **2026-12-03**. Evidence above is paraphrased; recommendations are this report's proposed application.

- **S1 — OpenAI, Custom instructions with AGENTS.md:** https://developers.openai.com/codex/guides/agents-md/ — redirected to https://learn.chatgpt.com/docs/agent-configuration/agents-md. Instruction discovery, overrides, scope and configurable fallback names.
- **S2 — GitHub Docs, Adding repository custom instructions for GitHub Copilot:** https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/add-custom-instructions/add-repository-instructions. Repository/path/agent instruction types and support distinctions.
- **S3 — Anthropic, How Claude remembers your project:** https://code.claude.com/docs/en/memory. `CLAUDE.md`, imports, current conditional `AGENTS.md` support, effective instruction writing and separate auto memory.
- **S4 — GOV.UK Design System, Contribution criteria:** https://design-system.service.gov.uk/community/contribution-criteria/. Proposal and publication criteria.
- **S5 — IBM Carbon Design System, Contributing overview:** https://www.carbondesignsystem.com/getting-started/contributing/overview. Component incubation and documentation expectations.
- **S6 — IBM Carbon Design System, Color tokens:** https://www.carbondesignsystem.com/building-blocks/foundations/color/tokens. Named roles and theme values.
- **S7 — Design Tokens Community Group, Design Tokens Format Module 2025.10:** https://www.designtokens.org/tr/2025.10/format/. Exchange format, token metadata/references and publication status.
- **S8 — W3C, Web Content Accessibility Guidelines 2.2:** https://www.w3.org/TR/WCAG22/. Relevant sections: 1.1.1, 1.4.1, 1.4.3, 1.4.4, 1.4.10, 1.4.11, 2.1.1, 2.4.7, 2.4.11, 2.5.8 and conformance requirements.
