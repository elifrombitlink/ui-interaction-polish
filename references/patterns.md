# Pattern notes

Use these examples as starting points, not drop-in replacements for existing components.

## Confirm a real action

State machine: idle → pending → succeeded or failed. Update the local pressed/pending state synchronously, disable or deduplicate repeated writes as appropriate, then await the authoritative result. Restore the control even on failure. If a response is lost, state that completion could not be confirmed, rather than that no action occurred. A retry of a non-idempotent action needs special care.

Example (framework-neutral pseudocode):

```js
async function submit() {
  if (pending) return;
  pending = true;
  showStatus('Saving…', 'pending');
  try {
    const result = await save();
    if (!result.confirmed) throw new Error('Save not confirmed');
    showStatus('Saved', 'success');
    // A one-shot class or data state can trigger a local confirmation pulse.
  } catch (error) {
    showStatus('Could not confirm the save. Check before retrying.', 'error');
  } finally {
    pending = false;
  }
}
```

Optimistic local state is appropriate for reversible likes or preferences if the API supports reconciliation. For overlapping requests, use a version/request ID or queue so an old response cannot undo a newer choice. An email provider accepting a request is not proof that the recipient received it.

## Expand in place

Prefer `<details><summary>…</summary>…</details>` where semantics fit. The closed state must not leave hidden controls keyboard-focusable. If browser support is uncertain, use the native behavior first. If implementing a custom overlay, keep focus management, accessible dialog labeling, Escape, close, and focus restoration. A shared-element animation is optional; never require a visual effect for navigation.

## Icon swap

The button remains the same DOM element and size. Use a fixed grid slot with both icons overlaid, `aria-hidden="true"` on decorative SVGs, a stable visible or accessible label, and the appropriate accessible state (`aria-expanded`, `aria-pressed`, or changing action label). Avoid conflating these different semantics.

## Bounded drag resistance

For a hypothetical draggable panel, let `x` be the proposed position and `[lo, hi]` the permitted range. The following continuous mapping makes extra displacement diminish without introducing a jump at the boundary:

```js
function rubberBand(x, lo, hi, resistance = 80) {
  const bounded = Math.min(hi, Math.max(lo, x));
  const delta = x - bounded;
  return bounded + Math.sign(delta) * resistance *
    (1 - Math.exp(-Math.abs(delta) / resistance));
}
```

`resistance` must be positive and tuned to the component's units. On release, resolve to a legal endpoint; use a short, interruptible return or immediately settle in reduced-motion mode. This is not a full drag system. Preserve pointer capture/cancel, keyboard controls, a non-drag alternative, nested scrolling, and native gestures. Do not attach this to ordinary page scrolling just for style.

## Choice architecture and loading

For a workflow with seven document types, group by task (services, privacy, policies, other), with one clear primary action and a separate history view. Keep the builder independent of the history request. Fetch history when first needed, deduplicate requests, retry failures, invalidate stale data after a mutation, and never discard unsaved form values while switching views.

## Focus staging

- Disclosure: focus normally stays on the toggle; reveal content directly after it.
- Dialog: follow the platform's modal conventions; initial focus is context-specific; return focus to the trigger.
- Form failure: keep input and show field-level error text, associated descriptions and an appropriate focus target.
- Verification: on explicit step advance, focus the code field; do not steal focus during unrelated updates.
- Completion: retain a useful next action and put a status where it is visible. Do not move focus on background updates or on a mere cosmetic animation.

## Performance

First reduce unnecessary work, duplicated requests, and main-thread tasks. Only then tune motion. Use browser traces and real-user metrics where available. A screenshot or a passing build does not measure INP. A short local pending state is useful even when a request takes several seconds.
