# Interactions and capture readiness

Start with the state the reviewer should see when the story finishes. Chromatic captures the result of a completed Storybook `play`; a `step` labels part of the test. To review both a dialog and what follows submission, let one story finish on the open dialog and another finish on the submission result.

## Drive the real interaction

Use the installed version's testing utilities. Storybook 9+ commonly uses `storybook/test`; Storybook 8 projects commonly use `@storybook/test`. Use the context's `canvas` and `userEvent` where supported. In older stories use `within(canvasElement)` and the project's instrumented user-event import.

- Prefer queries by role and accessible name. Use `getByRole` for content already present and `findByRole` for content that appears asynchronously. Scope a portal to its dialog in the preview document. If keyboard access is the behavior under test, drive the keyboard and assert focus, selection or dismissal.
- Await each user action, composed play and instrumented assertion. Keep actions outside retry callbacks. In `waitFor`, use an assertion that throws or rejects until the condition is met. Returning a boolean alone does not retry.
- Assert the visible result. Add a callback assertion when the emitted value is also part of the component API. Leave the UI in the state named by the story and release per-story fixtures on unmount.

## Wait for the asset that matters

Chromatic normally waits for requested images and fonts. Add a targeted wait when the application starts work later, shows a placeholder first, or positions content based on loaded dimensions. Use local, versioned fixtures. Let a broken fixture fail visibly.

In CSF 4 attach the play to the factory story with `export const PreviewOpen = meta.story({ play: async ({ canvas, canvasElement, userEvent }) => { /* steps */ } })`. The same play body works in the CSF 3 object below on Storybook 9+. The success fixture returns the imported image URL. Replace the names with the component's accessible labels.

```ts
import { expect, waitFor, within } from 'storybook/test';
import reportPreview from './fixtures/report-preview.png';

export const PreviewOpen: Story = {
  play: async ({ canvas, canvasElement, userEvent }) => {
    await userEvent.click(canvas.getByRole('button', { name: 'Preview report' }));
    const doc = canvasElement.ownerDocument;
    const dialog = await within(doc.body).findByRole('dialog', { name: 'Report preview' });
    const image = await within(dialog).findByRole('img', { name: 'First page' });
    if (!(image instanceof HTMLImageElement)) throw new Error('Expected a preview image');

    image.scrollIntoView({ block: 'nearest' });
    await waitFor(() => expect(image.currentSrc).toBe(new URL(reportPreview, doc.baseURI).href));
    await image.decode();
    await expect(image.naturalWidth).toBeGreaterThan(0);
  },
};
```

Use the current source check when the same node changes from a placeholder to a final URL. With `srcset`, check the expected candidate for that mode or use an application signal identifying the final asset. If the component replaces the image node, query the final node inside the readiness check so a stale reference cannot pass. A broken image can report `complete === true`.

| Visual contract | Readiness signal |
| --- | --- |
| Font-dependent wrapping or menu placement | Bundle the font. Wait for the specific face with the preview document's `fonts.load` if needed, then `fonts.ready` before opening or measuring the positioned element. Check the rendered result. |
| Video card or audio controls | Use a local poster or fixed fixture. For duration or enabled controls, wait for metadata (`readyState >= HTMLMediaElement.HAVE_METADATA`) and assert the visible label or control. When a decoded video frame matters, check `HAVE_CURRENT_DATA` or the player's frame-ready signal. Chromatic pauses video/GIF animations for capture; use a fixed poster when that is what reviewers should compare. |
| Canvas, chart, waveform or JavaScript animation | Wait for the component's actual draw-complete or data-ready signal. Use its supported reduced-motion or static-frame input when movement is incidental. |
| Intentionally loading, broken, or missing media | Assert the skeleton, fallback, or accessible error. Waiting for successful decode would contradict this story's purpose. |

Prefer observable conditions with a bounded failure over arbitrary sleeps. A longer timeout can accommodate slow execution but cannot identify which frame should be captured.

[Storybook interaction tests](https://storybook.js.org/docs/writing-tests/interaction-testing) · [Chromatic interactions](https://www.chromatic.com/docs/interactions/) · [Resource loading](https://www.chromatic.com/docs/resource-loading/) · [Animations](https://www.chromatic.com/docs/animations/) · [Image decoding](https://developer.mozilla.org/en-US/docs/Web/API/HTMLImageElement/decode) · [Media readiness](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement/readyState)
