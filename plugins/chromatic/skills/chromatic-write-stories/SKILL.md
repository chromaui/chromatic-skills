---
name: chromatic-write-stories
description: Decide when to add or update Storybook stories as part of a UI feature, design change, or bug fix, and write reliable stories for Chromatic. Use for new components, changed visual states or interactions, and explicit story-authoring requests.
metadata:
  short-description: Write stories for meaningful UI changes
---

# Write stories for Chromatic

Start with one question: what could a reviewer see or a user do differently after this change? Name that outcome before choosing a story. For an implementation request, make the warranted story edits alongside the UI change. For a review or planning request, give the coverage decision and proposed edit.

## Choose the right coverage

Read the changed component, its consumers, nearby stories and relevant tests. Find the owning Storybook in the workspace. Check its story globs, framework, package versions, preview decorators, and existing mocks. Search sibling story folders and galleries by component import as well as title. When available, use that project's Storybook MCP for authoring instructions, story lookup, preview and tests. A connected Chromatic MCP can identify existing published coverage or verify a build for the matching project and revision.

| Change | Story decision |
| --- | --- |
| New component, user-facing state or meaningful usage | Add the smallest example that demonstrates the contract. Start with a realistic default. Choose additional states that could regress independently, such as an empty result, restricted action, or narrow layout. |
| New visual variant of an existing component | Extend the matching story or a named cell in the team's Visual Regression / All Variants gallery when reviewers can still distinguish the state. If the gallery already exercises the affected state at the relevant size and theme, cite it. |
| Visual or interaction bug | Reuse a story that exposes the bug, or add its smallest reproducible case. Exercise the real trigger, input, viewport and outcome that made the bug visible. Add a behavior assertion if a screenshot alone could miss it. |
| New user journey or distinct intermediate state | Add a focused interaction story. A dialog opening and a successful submission can need separate stories when both screens warrant visual review. |
| Internal refactor, server-only change, existing state already covered | Use the existing story or a unit/integration test appropriate to the behavior. State which story covers it or why a story would add no evidence. |

Give states concrete names such as `PaymentDeclined` or `PreviewOpen`. Group simple variants when that improves review. Give states their own story when keyboard, focus, viewport, provider or interaction setup matters. Choose named Chromatic modes when a theme, viewport or locale is itself part of the contract. A full matrix of every prop combination rarely helps reviewers.

## Write it in the project's dialect

- Preserve existing story IDs, exports and parameters where practical. Use the installed renderer's story format and test imports. For a typed CSF 3 project, follow its `satisfies Meta<typeof Component>` and `StoryObj<typeof meta>` convention. For CSF factories, use the project's `preview.meta` and `meta.story`. Follow the repository's naming, file layout and docs tags.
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
