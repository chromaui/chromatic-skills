---
name: chromatic-write-stories
description: Decide when to add or update Storybook stories as part of a UI feature, design change, or bug fix, and write reliable stories for Chromatic. Use for new components, changed visual states or interactions, and explicit story-authoring requests.
metadata:
  short-description: Write stories for meaningful UI changes
---

# Write stories for Chromatic

Start with one question: what could a reviewer see or a user do differently after this change? Name that outcome before choosing a story. For an implementation request, make the warranted story edits alongside the UI change. For a review or planning request, give the coverage decision and proposed edit.

## Choose the right coverage

Read the changed component, its consumers, nearby stories and relevant tests. Find the owning Storybook in the workspace. Check its story globs, framework, package versions, preview decorators, and existing mocks. When available, use that project's Storybook MCP for authoring instructions, story lookup, preview and tests. A connected Chromatic MCP can identify existing published coverage or verify a build for the matching project and revision.

Before adding a story, search for the same state in existing standalone stories, including sibling folders. Follow the component import into composed stories that render it, and check galleries when present. A story with a different title can already exercise the changed state. Inspect its inputs and render path, including the relevant layout, mode and user actions. If the same regression would be visible or would fail an existing assertion there, name the story and reuse it. When relying on a Chromatic baseline, verify that the relevant state is visible and captured.

Per-story code coverage, when available, can help locate shared execution paths. You can also verify reuse directly from the story source, rendered state and assertions. Matching screenshots alone leave open whether separate paths or behaviors could regress independently. If that distinction matters and the evidence is missing, state what needs checking and preserve the requested coverage. A reuse decision during authoring leaves existing stories and their Chromatic settings in place.

| Change | Story decision |
| --- | --- |
| New component, user-facing state or meaningful usage | Add the smallest example that demonstrates the contract. Start with a realistic default. Choose additional states that could regress independently, such as an empty result, restricted action, or narrow layout. |
| New visual variant of an existing component | Reuse a standalone or composed story that already shows the affected variant at the relevant size and theme. Add a distinct example or extend a gallery when the variant is missing. Preserve the other states the existing story covers. |
| Visual or interaction bug | Reuse a story that exposes the bug, or add its smallest reproducible case. Exercise the real trigger, input, viewport and outcome that made the bug visible. Add a behavior assertion if a screenshot alone could miss it. |
| New user journey or distinct intermediate state | Extend an existing play when it can test the new behavior and preserve the story's intended final state. Otherwise add a focused interaction story. A static story showing a closed dialog cannot verify that pressing Escape returns focus to its trigger. |
| Internal refactor, server-only change, existing state already covered | Use the existing story or a unit/integration test appropriate to the behavior. State which story covers it or why a story would add no evidence. |

Give states concrete names such as `PaymentDeclined` or `PreviewOpen`. Group simple variants when that improves review. Give states their own story when keyboard, focus, viewport, provider or interaction setup matters. Choose named Chromatic modes when a theme, viewport or locale is itself part of the contract. A full matrix of every prop combination rarely helps reviewers.

## Choose the Component Story Format (CSF)

**Prefer CSF 4 for new files when the owning Storybook has adopted it. Otherwise use CSF 3.** For an existing file, keep its format unless the task includes a migration. A team can adopt CSF 4 one file at a time. Inspect the target file first, then neighboring stories and the owning app's preview or story template.

| What you see in the source | How to read it |
| --- | --- |
| The story imports the project's preview, calls `const meta = preview.meta({ component: Button })`, and declares `export const Primary = meta.story({ ... })`. | **CSF 4**, also called CSF Next or CSF factories. Follow the project's preview import, including any alias. The meta can stay local to the file. |
| The file default-exports component metadata and exports a plain story object such as `export const Primary = { args: { ... } }`. | **CSF 3**. In TypeScript, `satisfies Meta<typeof Button>` and `StoryObj<typeof meta>` are additional clues. JavaScript uses the same object syntax without the types. |
| A native `.stories.svelte` file declares its stories with `<Story>`. | Read the module script. `preview.meta(...)` indicates Svelte CSF 4 and `defineMeta(...)` indicates Svelte CSF 3. |

For a new file, use the owning app's current authoring guidance or new-file template when available. Otherwise, a preview exporting `definePreview(...)` is Storybook's signal to recommend CSF 4, even for the first story. With a plain preview and no evidence of factories, fall back to CSF 3. The installed Storybook major alone cannot establish which format a file uses. A legacy function story such as `Template.bind({})` indicates CSF 2; keep its syntax when extending the file. Use one format per file. [Storybook CSF reference](https://storybook.js.org/docs/11/writing-stories/csf) · [Storybook's authoring rules](https://github.com/storybookjs/storybook/blob/v11.0.0/code/core/src/cli/skills/content/build-write-stories-skill.ts#L15-L33)

## Write the story

- Preserve existing story IDs, exports and parameters where practical. Follow the installed renderer's test imports and the repository's naming, file layout and docs tags.
- Render the actual component. Start with args for public inputs, realistic data and explicit callback spies for asserted events. Add a render function for composition or controlled state only when needed. Reuse decorators for router, theme, cache or localization. Give each run its own mutable state.
- Choose the smallest boundary that preserves the behavior being tested. A fixture prop can illustrate a presentational component. A screen that fetches or retries needs its real request path exercised. Use the [mocking recipes](reference/mocking.md) for network handlers, module dependencies, clocks and cleanup.
- Use `play` when actions reach the state, behavior needs an assertion, or an asynchronous visual needs a readiness check. A static args story needs no ceremonial play function. Use the [interaction and media recipes](reference/interactions-and-media.md) when the story opens a portal, renders asynchronously, loads media or positions content after fonts load.
- Keep each story independently renderable, including after visiting another story or rerunning in the same tab. Preserve user-facing errors, keyboard behavior, accessibility semantics and meaningful loading states.

## Verify the result

1. Preview the affected story in the owning app using its existing command or Storybook MCP. Confirm the intended state appears at the relevant mode and viewport. For a gallery, inspect the specific cell.
2. Run the project's existing browser story tests or interaction runner for the affected stories. For an async or stateful case, replay or remount it and visit a neighboring story to check for leaks. When feasible for a regression, verify the original behavior fails the new assertion or exposes the visual defect.
3. Report the stories added, extended or reused, the state each covers, and what actually ran. A passing build verifies compilation; a passing browser play verifies its assertions. Claim a hosted capture only after inspecting a matching Chromatic build.

## References and examples

- [Mocking data, requests and modules](reference/mocking.md)
- [Interactions and media readiness](reference/interactions-and-media.md)
- [Example requests](template.md)
