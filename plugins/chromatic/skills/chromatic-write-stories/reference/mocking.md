# Choose a mock boundary

Use inputs that leave the user-visible path intact. Reuse the project's existing fixtures, providers and handlers. A static example should run offline from a fresh render.

| Dependency | Useful boundary |
| --- | --- |
| Data and callbacks already accepted as props | Supply fixed, typed args. Use an explicit `fn()` when the story asserts a callback's arguments. Keep real component behavior and layout. |
| Router, store, query cache or user session | Use a story decorator with the real provider and a fresh instance seeded for that state. Reuse shared provider wiring. Give each story its own cache so a cached success cannot mask a loading or error case. |
| REST or GraphQL request | Use Mock Service Worker (MSW) at the request boundary so the real client exercises URL building, response handling and rendering. Match method and path, or operation name and relevant variables, to the client. |
| Browser-only, server-only or third-party module | Prefer the project's existing injection or Storybook module mocks. If the installed Storybook supports `sb.mock`, register it statically in preview and configure the mock per story before rendering. Use a mock file when importing the real module would execute an unwanted side effect. |

## Wire MSW before rendering

Check the installed versions of Storybook, MSW and `msw-storybook-addon` and the existing preview before adding setup. Verify the generated service worker is served by the owning Storybook's static directory at its deployed base path, and that the browser runner loads the same preview configuration. Keep a working integration in place.

- **CSF 4 with addon v3:** import the default `addonMsw` from `msw-storybook-addon` and register `addonMsw()` in the existing `definePreview({ addons: [...] })`. Register handlers before the component mounts. For example, a story-specific override can use `meta.story({ beforeEach({ msw }) { msw.use(emptyAttachmentsHandler); } })`.
- **Addon v2 with CSF 3:** import `initialize` and `mswLoader` from `msw-storybook-addon`. Call `initialize()` once in preview and add the loader function to the existing `loaders` array. Define handlers through `parameters.msw.handlers`. Named groups let a story override one endpoint and inherit other groups.
- **Addon v3 with CSF 3:** register `msw-storybook-addon` in main's `addons`. In preview import `mswLoader` from `msw-storybook-addon/csf3` and add the result of `mswLoader()` to the existing loaders. Use the story's `beforeEach({ msw })` to register overrides with `msw.use(...)`.

Example for CSF 3, addon v2 and MSW 2, assuming the project already has a `Story` type and the loader. Adapt the endpoint, shared group name and response shape to the real client. Older MSW 1 projects use `rest` and the resolver's `res`/`ctx` API.

```ts
import { http, HttpResponse } from 'msw';

export const Empty: Story = {
  parameters: {
    msw: {
      handlers: {
        attachments: http.get('/api/attachments', () => HttpResponse.json({ items: [] })),
      },
    },
  },
};

export const ServiceUnavailable: Story = {
  parameters: {
    msw: {
      handlers: {
        attachments: http.get('/api/attachments', () =>
          HttpResponse.json({ message: 'Try again' }, { status: 503 }),
        ),
      },
    },
  },
};
```

For GraphQL, use a named handler such as `graphql.query('Attachments', () => HttpResponse.json({ data: { attachments: [] } }))`. Scope it to the client endpoint with `graphql.link(...)` when multiple APIs use the same operation name. A GraphQL `errors` response and an HTTP failure can produce different UI.

## Keep asynchronous states independent

- Keep success, empty, pending and failure separate when the UI distinguishes them. Use local assets and fixed IDs, timestamps, locale and timezone where those inputs affect rendering. A mounted timer or random data generator can change the same story between runs.
- For a permanent loading example, prefer an actual pending-state input or a story-owned deferred service if available. Pending HTTP can hold up capture waiting for the network. For a retry flow, let the first request fail and the next succeed, create that response sequence anew for each run, and assert both the visible error and recovery.
- Install time, handlers and module return values before mount. Reset mutable fixtures, timers, storage, query caches and subscriptions you changed on teardown. In versions supporting a cleanup callback from `beforeEach`, return it so the final UI stays available for review until unmount.
- Check that the request was matched, that unexpected API requests are visible in the project's diagnostics, and that success/failure stories can run in either order. Keep application requests isolated even if ordinary static assets pass through.

[Storybook network mocking](https://storybook.js.org/docs/writing-stories/mocking-data-and-modules/mocking-network-requests) · [MSW addon v2](https://github.com/mswjs/msw-storybook-addon/tree/v2.0.6) · [MSW addon v3](https://github.com/mswjs/msw-storybook-addon/blob/ed4f4a4c63c136e6b9d2d6885d18724bc1e06c71/README.md) · [Storybook module mocking](https://storybook.js.org/docs/writing-stories/mocking-data-and-modules/mocking-modules)
