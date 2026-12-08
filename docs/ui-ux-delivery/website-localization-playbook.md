# Website localization playbook

Status: reusable guidance; adapt and verify it on the target site. Work page by page, translate before deployment, and record what was actually checked. This guide describes a process, not a universal extractor, translator or validator. No localization scripts are supplied by this guide.

Use the [UI/UX framework](framework.md), [design system template](templates/02-design-system.md), [screen spec](templates/04-screen-spec.md), and [review handoff](templates/05-review-handoff.md) alongside this guide. The project's own content, technology, language requirements and permissions govern implementation.

## 1. Set the scope and baseline

1. Record the source commit or deployed version, owner, target audiences, locales and scripts, supported browsers and devices, release criteria, and who can approve publication. Identify an authoritative source language; the examples here use English. Record whether a human language review is required, available, or explicitly waived by the owner. Never call an automated or agent review human review.
2. List every route and state, including dynamic and generated pages. Include shared header and footer, navigation, page titles, metadata, headings, body text, cards, forms, validation and error messages, loading and empty states, filters, search, dates, image alternatives and accessible names. Identify text in code, configuration, data, CMS and Markdown. List images with embedded text and linked files separately; include them only if in scope. Compare the inventory with rendered pages, including responsive and authenticated states where authorized.
3. For each item record route, stable ID or JSON pointer/Markdown section, source location and revision or hash, exact source text, context, owner, target locale and status. Assign shared strings to one shared inventory rather than duplicating them per page. Mark unlocated or inaccessible content as a gap; do not call coverage complete.
4. Freeze or version the source for each batch. When source content changes, identify affected IDs, invalidate stale translations and review them again. Keep the original source and its history; do not overwrite it with translations.

A minimal inventory row might be `catalog | /hero/title | en | Browse our collection | source revision | hi | pending`. Use a stable identifier that survives harmless reordering. Track repeated text separately when meaning differs by context.

## 2. Establish content and design sources

- Choose one canonical structured source per page and locale where practical, such as JSON with stable keys. Markdown can be canonical for a content page; keep section IDs stable and preserve front matter and links. Document which files are authoritative and how the application loads them. Avoid parallel competing copies.
- Keep navigation and footer in shared locale resources and verify every page consumes them. Keep linked documents and source assets independent unless the scope explicitly includes them. Before retiring or consolidating a source, inventory consumers and URLs, preserve each distinct item, and compare overlapping content manually. Matching hashes establish byte identity only.
- Reuse the site's components, semantic design tokens and typography. Capture locale-specific font coverage, line height, wrapping, direction, spacing and accessible focus states in the design system. Exercise real localized text and long strings in Storybook stories where supported; otherwise use equivalent native fixtures and browser checks. A successful Storybook build alone does not establish that stories render correctly.
- Keep translation data as text and structured content, not executable code or CSS. Preserve behavior, routes, source links, downloads and accessibility while adapting presentation.

## 3. Prepare deterministic batches

Export entries in a documented, stable order with unique IDs, source text, relevant context and optional reference translations. Record locale, source revision, batch ID, provider and exact included IDs in a manifest. Use bounded sections small enough to inspect; do not assume a provider read an attachment or link without checking. Send only content authorized for that provider and account, consistent with the project's privacy and retention rules. Redact or omit sensitive data as required.

Protect keys, IDs, placeholders, URLs, markup, code, numbers, units and meaning-bearing punctuation. Record an explicit exception when a locale requires a legitimate change, such as localized number formatting or inflection; validate against that decision instead of silently relaxing checks. Preserve negation, uncertainty and factual relationships. Do not infer missing facts. If output is truncated, malformed or incomplete, split the batch and retry the missing or invalid entries; reconcile each change against its source.

For multiple locales, prepare one source inventory and separate target batches and status records. Translate shared UI first, then page sections, then cross-page consistency. Keep provider output and merge history in the project's approved storage; do not publish private conversation links. Reuse an appropriate existing browser conversation when authorized and available, but repeat the source hierarchy, target locale, constraints and schema each batch: conversation history is not a guarantee of memory or accuracy. Start a fresh conversation if context is unavailable, stale or unreliable.

## 4. Translate in the browser

Use DeepSeek or ChatGPT in the browser as available and authorized. This workflow does not require a paid translation API. Check current access, usage limits and provider policies for the intended account and content. Provider output is a draft; a model's claim of having checked a translation is not independent review. The project owner decides whether machine translation may be released, and whether a qualified language reviewer must approve it. Record the actual decision and reviewer identity, or clearly record that bilingual human review was not performed. If approval is absent, keep the output as draft.

Copy this prompt and replace the bracketed fields and example data:

```text
Translate the following fictional product interface from English into [language and locale].
English is authoritative for meaning. [Optional reference language] is context for tone and terminology only. Do not add facts, omit content, or resolve ambiguity by guessing. Preserve negation, numbers, units, placeholders, URLs, markup and identifiers. Return one JSON object with exactly the supplied IDs as keys and translated strings as values. Do not translate the keys. If an entry is uncertain, still return its best faithful draft and list its ID and uncertainty separately after the JSON.

{"catalog.title":"Browse our collection","cart.count":"{count} items in your cart","help.link":"Read the guide at https://example.com/help"}
```

Use the response's JSON as data only after parsing and validation; record uncertainty separately. If strict JSON-only ingestion is required, request an envelope such as `{"translations": { ... }, "uncertainties": []}` and validate that schema instead.

### Marwari alternative

For `mwr`, ChatGPT in the browser may be used as an alternative when another provider's draft is unsatisfactory or unavailable. English remains authoritative for factual meaning; Hindi is contextual guidance for tone and terminology, not a source of extra facts. Specify the intended audience and writing system, and consult a qualified speaker when available: `mwr` covers varieties and a label alone does not establish dialect suitability.

```text
Translate the following English interface entries into everyday Marwari (mwr), using [agreed variety and script]. English is the authority for facts; the Hindi reference is for context and terminology only. Preserve IDs, placeholders, links, numbers, negation and uncertainty. Do not add details or substitute Hindi wording without checking that it suits the intended Marwari audience. Return JSON keyed by the exact IDs and report uncertain entries separately.

English: {"order.ready":"Your order is ready in {days} days."}
Hindi reference: {"order.ready":"आपका ऑर्डर {days} दिनों में तैयार होगा।"}
```

Record the actual provider and coverage, including any fallback; do not attribute a locally generated draft to a browser provider or imply a conversation reviewed batches it did not receive.

## 5. Merge and validate

Merge by stable ID into the target locale's canonical source, keeping an audit trail and existing approved edits. A reviewer resolves collisions and uncertain strings against the authoritative source. Verify the site loads the intended resource and has a documented fallback for missing entries; expose fallback coverage in the release record.

Implement or adapt project-specific checks for:

- Parseability and expected schema, types, required fields, locale code, unique IDs, missing and extra IDs, empty values, and ordering where semantically significant. Do not assume all Markdown, nested objects, arrays or plural forms have the same schema.
- Exact multiset of protected placeholders and template syntax, including repeated placeholders; valid ICU or framework plural/select expressions where used. Compare links and link destinations, anchors, protected markup, IDs and code. Detect broken or unsafe links with a project-appropriate link checker, accounting for access-controlled destinations.
- Protected numbers, units and formatting exceptions, source revision and coverage. Flag possible dropped negation or changed meaning for human investigation; simple string checks cannot prove semantic equivalence.

For example, source `Hello {name}, you have {count} items.` and translation `... {name} ... {total} ...` must fail placeholder parity; two occurrences of `{count}` in the source require two in the target unless the format contract permits otherwise. A translated label may change, but a link destination such as `https://example.com/help` must remain the intended destination. Test checks with deliberately broken fixtures and record both the failing and corrected results. Configure checks for the actual parser and templating system; regular expressions alone may miss nested syntax, plural rules, link destinations or valid linguistic changes. Automated passes do not establish fluency, factual fidelity or accessibility.

## 6. Review, release and learn

1. Compare every high-impact string and representative samples of the rest with the authoritative source, including negation, quantities, ambiguous statements and UI context. Record who reviewed what, their language qualifications, source version, date, results and unresolved items. A machine or agent review must be labeled as such. Apply the agreed human review or explicitly authorized machine-translation release decision.
2. In a real browser, check each in-scope route and locale, language selector and persistence, shared header/footer, fallback text, search, filters, forms, navigation, links, metadata and accessible names. Check narrow and wide layouts, font coverage, clipping, direction and text expansion. Run relevant project tests and inspect actual component stories or fixtures. Record environment, commands, coverage, failures and skipped checks. Complete the applicable [human review checklist](testing/human-review-checklist.md); an automated accessibility scan does not replace keyboard or screen-reader review.
3. Release only within the approved scope. Check deployment status and visit live pages after release, including actual locale resources and representative interactions. Record published routes and locales, content coverage, known fallback, review status, provider, source revision, test results and remaining gaps. A partial release is not a completed site-wide localization.
4. Maintain a QA and user feedback register. Record a minimal issue ID, route and locale, source revision and string ID, issue and impact, reporter or reviewer, decision, owner, status, fix revision and verification. Avoid unnecessary private content. For example: `L-01 | catalog | hi | /hero/title | text clips at narrow width | open | UI owner | verify at 320px`. Triage feedback, correct the canonical source or translation, revalidate affected locales and add a focused regression check when it addresses a recurring failure.

## Handoff checklist

- [ ] Inventory and exclusions reconciled with rendered routes and source revision.
- [ ] Canonical sources, shared UI, tokens, component stories or fixtures, and source preservation documented.
- [ ] Each batch and locale has provider, IDs, source version, merge and uncertainty records.
- [ ] Schema, placeholders, links and project-specific checks exercised, including intentional failures.
- [ ] Language, accessibility and visual reviews accurately attributed; unresolved items and owner approval recorded.
- [ ] Release and live verification results, fallbacks and feedback register handed off.
