# Website design system and migration plan

Use this checklist to give an existing website a consistent design, reuse components across projects, and protect the content and features people already rely on. Copy this guide into your project. Fill in the project details before starting, then update the tracker as each stage is completed.

## Project details

| Field | Value |
| --- | --- |
| Project | [Name] |
| Repository / branch | [Link and branch] |
| Live URL | [Link] |
| Rollback target | [Release or commit and recovery instructions] |
| Design inventory or tracking sheet | [Link] |

| Stage | Owner | Status | Evidence |
| --- | --- | --- | --- |
| 1. Baseline and recovery | TBD | Not started | TBD |
| 2. Website inventory | TBD | Not started | TBD |
| 3. Shared visual design | TBD | Not started | TBD |
| 4. Design tokens | TBD | Not started | TBD |
| 5. Reusable components | TBD | Not started | TBD |
| 6. Migration | TBD | Not started | TBD |
| 7. Verification | TBD | Not started | TBD |
| 8. Release | TBD | Not started | TBD |

## 1. Establish the baseline and recovery path

- [ ] Record the source commit, deployed version, and where the site is hosted. Investigate any differences between the source and production.
- [ ] Save dated copies of relevant source, content, assets, and deployment configuration. Record how to restore the prior release and check that the backup is usable.

**Done when:** The current release and backup are identified and the recovery procedure has been verified.

## 2. Inventory the website

- [ ] List public routes from navigation, the sitemap, and the application. Include dynamic pages, documents, and downloads.
- [ ] Record what each route must preserve, including text, images and alt text, links, search, filters, navigation, form behavior, and metadata. Capture desktop and mobile screenshots for key pages and each page type.
- [ ] Identify the source for each type of content and note any gaps in what can be inspected.

**Done when:** Each route has a baseline and a list of features to preserve.

## 3. Choose the shared visual design

- [ ] Select representative pages for reading, navigation, and interaction. Compare what works well across those pages.
- [ ] Use the design inventory or tracking sheet linked under Project details as a checklist. Review colors, typography, spacing, layout, borders, focus, and motion. Choose branding and values for the project itself.
- [ ] Agree on shared headers, footers, buttons, and other recurring patterns. Record intentional variations and check readability, keyboard access, and mobile layouts.

**Done when:** A design guide records the chosen patterns, important states, and intentional variations.

## 4. Define and validate design tokens

- [ ] Store tokens in version control using DTCG JSON. Keep raw values in a primitive file and their purposes in a semantic file. For example, a page background token can point to a palette color.
- [ ] Name primitive colors by hue and scale (e.g. `color.slate.900`), and other primitives by their scale or family (e.g. `space.4` or `font.sans`). Reserve UI roles such as `text.muted`, `accent.primary`, and `surface.section` for semantic tokens. Declare `$type` once per group when the tokens share a type. Check the files against the [DTCG 2025.10 format](https://www.designtokens.org/tr/2025.10/format/) and verify that aliases resolve.
- [ ] Build the initial set from the agreed design. Keep decorative dividers, control boundaries, and focus indicators distinct where they serve different purposes.
- [ ] Run a small compiler pilot. Terrazzo is one option for generating CSS variables. Verify that both files load together, references resolve, and the resulting variables have the intended values.
- [ ] Measure contrast against the actual rendered backgrounds. For WCAG 2.2 AA, require at least 4.5:1 for normal text and 3:1 for large text under [text contrast](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html). Require 3:1 against adjacent colors for visual cues needed to identify controls or their states, including custom focus indicators where applicable, under [non-text contrast](https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html). Add theme overrides when the project needs more than one theme.

**Done when:** The token source and generated styles are reproducible, and the intended color pairings have been checked.

### Examples to explore

- Primer provides examples of [base color tokens](https://github.com/primer/primitives/tree/main/src/tokens/base/color), [functional and theme tokens](https://github.com/primer/primitives/tree/main/src/tokens/functional), and [token authoring guidance for agents](https://github.com/primer/primitives/blob/main/contributor-docs/agents/token-authoring.md).
- Adobe Spectrum publishes a [color palette token file](https://github.com/adobe/spectrum-design-data/blob/main/packages/tokens/src/color-palette.json) and [interactive token tools](https://opensource.adobe.com/spectrum-design-data/tools/) for inspecting values and relationships.
- [Primer Stylelint configuration](https://github.com/primer/stylelint-config) is an example of a shared CSS lint configuration. Check its rules against your project's requirements before adopting it.

## 5. Build and document reusable components

- [ ] Start with the most frequently repeated patterns. For each one, capture its purpose, inputs, variants, interaction states, mobile behavior, and accessibility requirements.
- [ ] Record the rules in `AGENTS.md` or the contributor guide. Require component styles to consume semantic variables. Document where to change values and how to add a missing token.
- [ ] Add a required CI lint check using Stylelint or the project's equivalent. Fail on hard-coded color literals (hex, `rgb`, `hsl`, `oklch`, named colors), raw spacing lengths, or direct primitive references in component styles. Scope the check to authored component styles and document any exceptions. Verify that CI accepts compliant examples and fails one example for each forbidden pattern.
- [ ] Preview components in Storybook or the project's equivalent. Test relevant states, keyboard use, focus, and narrow layouts. If components will be shared across projects, publish a version and verify it in a second project.

**Done when:** The components have working examples, documented usage, and evidence of the required checks.

## 6. Migrate in stages

- [ ] Build in an isolated environment and begin with representative pages. Choose a framework and deployment approach suited to the site's content and interactions.
- [ ] Reuse source content and shared components as appropriate. Migrate remaining routes in groups and track their status in the inventory.
- [ ] Preserve working URLs, downloads, titles, descriptions, canonicals, sitemap coverage, and structured data where applicable. Test redirects for URLs that change.

**Done when:** A staging build accounts for every route and records intended changes.

## 7. Verify the replacement

- [ ] Compare each route with its baseline. Check content, links, files, metadata, and key interactions. Save desktop and mobile visual diffs. Record explicit reviewer sign-off for each accepted difference.
- [ ] Attach an automated link and redirect report, an axe accessibility scan or equivalent, and a Playwright interaction report or equivalent. Verify navigation, forms, search, filters, and download or copy actions where present. Record manual keyboard and screen reader checks, contrast results, and page performance comparisons. Require working links, expected redirects, and passing interaction checks. Resolve confirmed accessibility failures before release.
- [ ] Resolve all release-blocking defects and confirm every accepted visual or behavioral difference has reviewer sign-off.

**Done when:** The route inventory links to verification results, and the release criteria are met.

## 8. Publish and verify

- [ ] Review the tested release and confirm the rollback target before switching production traffic.
- [ ] Publish the same version that passed staging checks. Verify key pages and interactions on the public site afterward.
- [ ] Record the deployed version, verification results, and recovery reference.

**Done when:** Production checks pass and the team can identify the prior release and how to restore it.
