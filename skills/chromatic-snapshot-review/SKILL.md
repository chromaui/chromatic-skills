---
name: chromatic-snapshot-review
description: Audit a published Storybook, component or set of story files for redundant Chromatic snapshots. Find duplicate captures and standalone states already covered by a Visual Regression or All Variants gallery, including stories filed in sibling folders.
metadata:
  short-description: Find redundant Chromatic snapshots
---

# Chromatic snapshot review

Answer which stories still earn a Chromatic test. Keep each recommendation traceable to the build, stories and coverage reviewed. A snapshot audit is read-only.

## Establish the scope

- For a published URL, use the signed-in Chromatic MCP. Preserve a linked `?path=/story/…` as the starting story. When the user asks about the whole Storybook, inventory the whole build.
- Discover the connected tools. For the current account-level server, use `chromatic_search_schema` to check fields and `chromatic_query` for named, read-only queries with variables. Resolve the published origin with `storybook(url: $url) { buildUrl storybookUrl }`. Follow the returned project and build number using `project(id:) { build(number:) }`. Record the canonical URL, branch, commit, status and any build limits. Use `chromatic_get_latest_build` when the request actually concerns the latest build on a branch.
- For a completed build, query `... on CompletedBuild { specCount testCount tests(first: …, after: …) { … } }`. Collect all test pages. When using the MCP catalog, page through `storybook.components` and each component’s `stories`, including nested continuations. Group tests by story and mode. Report build-tested stories, tests and visual comparisons separately.
- To reconcile the published catalog, read the pinned publication’s `index.json` from a user-supplied local file or pasted JSON. Require an `entries` map and separate stories from docs by entry type. Preserve each story’s `id`, `importPath` and `exportName` when present. Match index IDs to project-unique test `csfId` values. When an ID is missing, check the component title and story identity before joining. Record ambiguous matches and entries present on only one side.
- Without the index, continue with the MCP’s build-tested inventory and identify that scope in the report. If counting untested stories or identifying export paths matters to the request, give the user a link to the pinned publication’s `index.json` to open in their signed-in browser and supply as a file. Report docs-entry counts only when the publication supplies them.
- A project-specific Storybook MCP connected to the same publication may supply component documentation and usage examples. For source audits, inspect matching story files, preview configuration, imported fixtures and decorators. If the account MCP cannot read the build, continue from matching local evidence and state which fields are unknown. Verify the revision before using a local checkout or a prepared review.

## Run both comparison passes by default

Use both passes within the requested scope. For each component, look for its gallery and standalone examples together. When starting from an overview, search for its gallery. When starting from a gallery, search the parent component and its nested and sibling story folders for examples, including separately published Storybook titles such as `Button/Extra examples` or `ChartTable/stories/overview`. With source access, follow the component import across adjacent story files. With only the publication, use the MCP catalog, index import paths when available, and rendered evidence to verify that the stories exercise the same implementation. Respect explicit limits on which stories the user wants recommendations for.

### 1. Find exact duplicates

Compare current head images from the same build, browser and mode. A test’s `EQUAL` result compares its own head with its baseline. Use image identifiers and dimensions to find leads. Confirm exact matches with identical image digests or by comparing decoded pixels from supplied captures. A URL or thumbnail alone is insufficient. Compare complete images between standalones and check whether an entire standalone image appears as a tile in a gallery. If only the foreground matches, inspect the surrounding layout. Record the matching story or tile.

### 2. Find states already covered by a gallery

For each discovered **Visual Regression**, **All Variants** or project-equivalent gallery, inspect its actual rendered rows, cells and sections. Review every remaining in-scope standalone for that component, including siblings and representatives retained in pass one. Run this pass even when the exact-image search finds zero matches. If no related gallery is available, record that finding and use the standalone comparisons.

Map the standalone’s visible states to specific gallery examples. Compare variant, size, theme, direction, visible slots, interaction end state and layout constraints. Different headings, fixture values, outer whitespace or arrangement of independent examples can be incidental. For example, four button styles stacked in a Storybook demo can all be covered by the gallery’s horizontal row. Name the row and explain which differences are incidental. Check every state in a multi-example story. A gallery with four sizes still leaves a standalone’s fifth size uncovered.

Preserve a standalone when it exposes a distinct regression, such as clipping, a selected edge segment, a missing warning icon, or alignment across cards of unequal height. Check combined states together when their interaction affects layout. A gallery caption, blank tile or matching component name alone cannot establish coverage. When a difference could matter and the available evidence does not settle it, mark the candidate conditional and say exactly what to verify.

### Verify each proposed skip

- Query `mode`, `kinds`, `status`, `result`, `webUrl`, capture parameters and `visualComparisons` for the candidate and proposed replacement. For each affected browser and mode, verify the viewport, device scale factor, mode globals and capture settings on both sides. Inspect successful head captures exposed by the connected tools or supplied by the user. A failed interaction can produce an error screenshot. Confirm the retained state falls outside ignored regions or ignored selectors and that its diff threshold still protects the detail being tested. If the tools expose only image links, use supplied captures or matching local story source and identify the evidence used. Keep pixel equality unverified without full image evidence. An auth prompt or render error leaves coverage unverified.
- When a fixture suggests hidden or deferred content, inspect the matching source, or scroll nested panels, expand controls or wait for content in both stories in a local Storybook. If the standalone contains a useful state outside the captured area, recommend bringing that state into view.
- `parameters.chromatic.disableSnapshot: true` also stops Chromatic’s interaction and accessibility tests for that story. Check applicable assertions, DOM semantics and accessibility settings. Verify where those checks will run before recommending a skip. If a failed play prevents inspection, record the evidence gap and continue the snapshot audit. [Interaction tests](https://www.chromatic.com/docs/faq/interaction-tests-without-snapshots/) · [Accessibility configuration](https://www.chromatic.com/docs/accessibility/configure/)

## Make a decision per story

| Decision | Evidence and action |
| --- | --- |
| Keep | Identify the distinct visual or testing contract, including a component’s sole useful baseline. |
| Skip | Name the retained story and the specific equivalent state, or explain why a dev-only fixture has no contract to protect. Verify coverage across the affected modes, browsers and test kinds. A story already disabled requires no edit. |
| Fix then keep | The intended state is valuable but the capture misses it. For example, open the drawer in a deterministic `play` step or wait for loaded content with an assertion. Stabilize volatile data, fonts and animation for the contract being tested. |
| Investigate | The evidence leaves a decision open. Identify the precise comparison, assertion, mode, source setting or replacement story that would settle it. Give unexamined entries this status in a full manifest. |

Combine both passes into one shortlist. If the second pass retires a first-pass representative, point each dependent recommendation to the final retained story and verify that it covers the original state. Count each standalone once. Report first-pass exclusions, additional gallery exclusions and their unique total. Keep conditional candidates outside that total. An existing composite can retire an individual only when it already protects the state. Label a proposed composite or missing child story as **conditional**. Name the states to add, keep the current tests until replacement coverage is verified, and account for any new tests in the estimate.

## Report the result

Lead with actionable skips, their replacements and the most important keeps. Include a linked, grouped manifest with a row per in-scope story for a full audit. For implementation tickets, include the published `importPath` and `exportName` for each proposed skip and its retained story when available. Link the build, Storybook or test using its durable URL (for tests, `webUrl`). Keep temporary signed image URLs out of shareable reports. Identify stories with missing source metadata by their published title and stable ID. Record the story ID/link, discovery evidence, effective snapshot setting and origin if known, observed build result, decision, reason, replacement and action. Shared facts can appear once per group. Include counts for inventory, decisions, evidence reviewed and outstanding checks. For a sampled audit, report the sample size against the inventory.

Verify effective settings from project, meta and story parameters at the matching revision, including overrides. The public test parameters expose selected capture settings. An absent test or an indexed story alone cannot establish its `disableSnapshot` setting. Distinguish a new capture, verified TurboSnap reuse, explicit exclusion, failure and unknown provenance. A successful head image can be inherited. For a visual snapshot total, sum the distinct story, mode and browser comparisons removed on an equivalent full capture. One skipped story can remove multiple comparisons. If the render matrix is unknown, report the number of distinct stories only. Actual billed usage needs separate usage evidence.

When explicitly asked to implement, merge `disableSnapshot: true` into existing `parameters.chromatic` on the approved stories, preserve their other settings, and verify retained coverage. Story-level changes keep the stories available in Storybook. Reserve meta-level changes for a reviewed whole component. Ignore and quarantine control review behavior and continue to generate tests. [Disable snapshots](https://www.chromatic.com/docs/disable-snapshots/)

See [the example request](template.md) for a whole-Storybook audit or a narrower review.
