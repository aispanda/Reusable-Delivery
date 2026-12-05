# Website design system and migration plan

Use this checklist to give an existing website a consistent design, reuse components across projects, and protect the content and features people already rely on. Fill in the project details before work begins. Record the owner, status, and evidence link for each step.

## 1. Establish the baseline and recovery path

- Record the source commit, deployed version, and where the site is hosted. Investigate any differences between the source and production.
- Save dated copies of relevant source, content, assets, and deployment configuration. Record how to restore the prior release and check that the backup is usable.

**Done when:** The current release and backup are identified and the recovery procedure has been verified.

## 2. Inventory the website

- List public routes from navigation, the sitemap, and the application. Include dynamic pages, documents, and downloads.
- Record what each route must preserve, including text, images and alt text, links, search, filters, navigation, form behavior, and metadata. Capture desktop and mobile screenshots for key pages and each page type.
- Identify the source for each type of content and note any gaps in what can be inspected.

**Done when:** Each route has a baseline and a list of features to preserve.

## 3. Choose the shared visual design

- Select representative pages for reading, navigation, and interaction. Compare what works well across those pages.
- Use the design inventory or spreadsheet as a checklist. Review colors, typography, spacing, layout, borders, focus, and motion. Choose branding and values for the project itself.
- Agree on shared headers, footers, buttons, and other recurring patterns. Record intentional variations and check readability, keyboard access, and mobile layouts.

**Done when:** A design guide records the chosen patterns, important states, and intentional variations.

## 4. Define and validate design tokens

- Store tokens in version control using DTCG JSON. Keep raw values in a primitive file and their purposes in a semantic file. For example, a page background token can point to a palette color.
- Build the initial set from the agreed design. Keep decorative dividers, control boundaries, and focus indicators distinct where they serve different purposes.
- Run a small compiler pilot. Terrazzo is one option for generating CSS variables. Verify that both files load together, references resolve, and the resulting variables have the intended values.
- Check contrast against the actual backgrounds where text, controls, and focus indicators appear. Add theme overrides when the project needs more than one theme.

**Done when:** The token source and generated styles are reproducible, and the intended color pairings have been checked.

## 5. Build and document reusable components

- Start with the most frequently repeated patterns. For each one, capture its purpose, inputs, variants, interaction states, mobile behavior, and accessibility requirements.
- Use semantic tokens in component styles. Document where value changes belong and how to handle a missing token. Test any automated rules against both valid and invalid examples.
- Preview components in Storybook or the project's equivalent. Test relevant states, keyboard use, focus, and narrow layouts. If components will be shared across projects, publish a version and verify it in a second project.

**Done when:** The components have working examples, documented usage, and evidence of the required checks.

## 6. Migrate in stages

- Build in an isolated environment and begin with representative pages. Choose a framework and deployment approach suited to the site's content and interactions.
- Reuse source content and shared components as appropriate. Migrate remaining routes in groups and track their status in the inventory.
- Preserve working URLs, downloads, titles, descriptions, canonicals, sitemap coverage, and structured data where applicable. Test redirects for URLs that change.

**Done when:** A staging build accounts for every route and records intended changes.

## 7. Verify the replacement

- Compare each route with its baseline. Check content, links, files, metadata, and key interactions. Review visual differences on desktop and mobile.
- Run browser checks for navigation, forms, search, filters, and download or copy actions where present. Check keyboard and screen reader behavior, contrast, redirects, and page performance.
- Record any accepted differences and resolve defects that would prevent release.

**Done when:** The route inventory links to verification results, and the release criteria are met.

## 8. Publish and verify

- Review the tested release and confirm the rollback target before switching production traffic.
- Publish the same version that passed staging checks. Verify key pages and interactions on the public site afterward.
- Record the deployed version, verification results, and recovery reference.

**Done when:** Production checks pass and the team can identify the prior release and how to restore it.
