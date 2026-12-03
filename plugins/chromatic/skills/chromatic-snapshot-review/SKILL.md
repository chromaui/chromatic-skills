---
name: chromatic-snapshot-review
description: Audit Storybook stories for redundant Chromatic snapshots. Find exact duplicate captures and equivalent states across standalone stories, composed examples and Visual Regression or All Variants galleries, including sibling story folders.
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

Run both passes even in a Storybook with no galleries. Use the build inventory to find cross-story matches within the requested scope. Group likely peers by component implementation, story re-exports, composed renders and state. Search parent, nested and sibling folders and separately published titles. Similar rendered images can reveal candidates even when their titles and file paths differ. Follow the actual render, fixtures and providers to determine what each story exercises.

### 1. Find exact duplicates

Group successful head captures from the same build by browser and mode, then look for matches across story titles and folders. A test’s `EQUAL` result compares its own head with its baseline. Use image identifiers and dimensions to find leads. Confirm exact matches with identical image digests or by comparing decoded pixels. Compare complete standalone images and, when available, gallery tiles. Record the match. Even identical pixels can come from different components, branches or interactions; apply the coverage checks below before proposing a skip.

### 2. Find states another story already covers

Compare every remaining in-scope standalone, including each representative from pass one, with plausible standalone peers. Include composed examples and **Visual Regression** or **All Variants** galleries where present. Run this pass even when there are zero exact matches. For each candidate, name the retained story and point to the specific state, element or gallery cell. Check every state in a multi-example story.

Compare variant, size, theme, direction, visible slots, interaction and layout constraints. For example, two standalones might pass the same short label to the same neutral badge with identical providers, while one story decorator adds a caption. If that caption is only example text and the badge still has the same space and behavior, one standalone can cover both. A narrow toolbar that exercises badge truncation protects a different layout. In a gallery, four button styles in a horizontal row can cover a standalone’s four stacked examples, provided their arrangement is incidental.

Ask which regression the candidate could catch that the proposed replacement would miss. Preserve distinct implementation branches, consumer wiring, permissions, layout constraints and interaction assertions, even if today's final image is identical. A composed screen exercises its own integration; check whether the component state is actually visible at the required size and the integration remains protected.

### Verify each proposed skip

- Per-story code coverage is optional. Use matching-revision story source or equivalent story-specific evidence to verify the render path, inputs and assertions, alongside the rendered state and capture settings. If per-story execution data is available, use a branch difference to look for a distinct behavior. Matching coverage percentages, shared lines, a perceptual score or even identical pixels cannot establish interchangeability on their own. If only screenshots are available or a relevant path or assertion is unknown, record the visual match as **Investigate**, name the missing evidence and exclude it from confirmed savings.
- Inspect the candidate and replacement in the Chromatic MCP (`mode`, `kinds`, `status`, `result`, `webUrl`, capture parameters and `visualComparisons`), or use equivalent build and source evidence supplied for an offline review. For each affected browser and mode, verify the viewport, device scale factor, mode globals and capture settings on both sides. Inspect successful head captures exposed by the connected tools or supplied by the user. A failed interaction can produce an error screenshot. Confirm the retained state falls outside ignored regions or ignored selectors and that its diff threshold still protects the detail being tested. If the tools expose only image links, use supplied captures or matching local story source and identify the evidence used. Keep pixel equality unverified without full image evidence. An auth prompt or render error leaves coverage unverified.
- When a fixture suggests hidden or deferred content, inspect the matching source, or scroll nested panels, expand controls or wait for content in both stories in a local Storybook. If the standalone contains a useful state outside the captured area, recommend bringing that state into view.
- `parameters.chromatic.disableSnapshot: true` also stops Chromatic’s interaction and accessibility tests for that story. Check applicable assertions, DOM semantics and accessibility settings. Verify where those checks will run before recommending a skip. If a failed play prevents inspection, record the evidence gap and continue the snapshot audit. [Interaction tests](https://www.chromatic.com/docs/faq/interaction-tests-without-snapshots/) · [Accessibility configuration](https://www.chromatic.com/docs/accessibility/configure/)

## Make a decision per story

| Decision | Evidence and action |
| --- | --- |
| Keep | Identify the distinct visual or testing contract, including a component’s sole useful baseline. |
| Skip | Name the retained story and the specific equivalent state, or explain why a dev-only fixture has no contract to protect. Verify coverage across the affected modes, browsers and test kinds. A story already disabled requires no edit. |
| Fix then keep | The intended state is valuable but the capture misses it. For example, open the drawer in a deterministic `play` step or wait for loaded content with an assertion. Stabilize volatile data, fonts and animation for the contract being tested. |
| Investigate | The evidence leaves a decision open. Identify the precise comparison, assertion, mode, source setting or replacement story that would settle it. Give unexamined entries this status in a full manifest. |

Choose a retained story with clear intent that protects the whole state in every affected configuration. If a later comparison retires an earlier representative, verify each proposed skip directly against its final keeper. Count each story once. Report confirmed exact-match skips, then additional equivalent-state skips grouped by standalone, composed or gallery replacement, and their unique total. Keep conditional candidates outside that total. Label a proposed composite or missing child story as **conditional**. Name the states to add, keep the current tests until replacement coverage is verified, and account for any new tests in the estimate.

## Report the result

Lead with actionable skips, their replacements and the most important keeps. Include a linked, grouped manifest with a row per in-scope story for a full audit. For implementation tickets, include the published `importPath` and `exportName` for each proposed skip and its retained story when available. Link the build, Storybook or test using its durable URL (for tests, `webUrl`). Keep temporary signed image URLs out of shareable reports. Identify stories with missing source metadata by their published title and stable ID. Record the story ID/link, discovery evidence, effective snapshot setting and origin if known, observed build result, decision, reason, replacement and action. Shared facts can appear once per group. Include counts for inventory, decisions, evidence reviewed and outstanding checks. For a sampled audit, report the sample size against the inventory.

Verify effective settings from project, meta and story parameters at the matching revision, including overrides. The public test parameters expose selected capture settings. An absent test or an indexed story alone cannot establish its `disableSnapshot` setting. Distinguish a new capture, verified TurboSnap reuse, explicit exclusion, failure and unknown provenance. A successful head image can be inherited. For a visual snapshot total, sum the distinct story, mode and browser comparisons removed on an equivalent full capture. One skipped story can remove multiple comparisons. If the render matrix is unknown, report the number of distinct stories only. Actual billed usage needs separate usage evidence.

When explicitly asked to implement, merge `disableSnapshot: true` into existing `parameters.chromatic` on the approved stories, preserve their other settings, and verify retained coverage. Story-level changes keep the stories available in Storybook. Reserve meta-level changes for a reviewed whole component. Ignore and quarantine control review behavior and continue to generate tests. [Disable snapshots](https://www.chromatic.com/docs/disable-snapshots/)

See [the example request](template.md) for a whole-Storybook audit or a narrower review.
