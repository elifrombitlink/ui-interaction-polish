# Verification checklist

Record each as passed, failed, not applicable, or not tested; attach evidence where available. Do not infer live production status from a successful build.

## Scope and design

- Existing palette, typography, spacing, icons, hierarchy and framework preserved unless a redesign was requested.
- Each applied technique has a clear task benefit; no gratuitous motion, fake rubber-banding, or additional dependencies.
- Primary actions, secondary actions, error feedback and destructive actions are distinguishable without motion or color alone.

## Responsive and accessibility

- Try 320, 390, 430, 768 and 1440 CSS pixel widths (adapt to project breakpoints); verify orientation, long strings, zoom, scrolling, safe areas and on-screen keyboard.
- Desktop and mobile retain equivalent functionality and content. Check actual phone hardware when available; emulation is not a physical-device test.
- Verify light/dark/forced-colors where relevant and reduced-motion preferences.
- Tab/Shift+Tab, Enter/Space, arrows for composite controls, Escape for dismissible overlays, focus restoration, screen-reader names and states, labels, error associations and appropriate live regions.
- Measure interactive hit boxes and spacing. Check WCAG 2.2 target-size exceptions rather than claiming conformance from one 44px CSS rule.
- Closed/hidden content cannot receive unintended focus; no clipped outlines, invisible controls or masked critical text.

## Interaction and correctness

- Test success, failure, slow response, lost response, disabled controls, repeated clicks, rapid reversals, navigation away, and retry.
- No fabricated success or optimistic irreversible actions. Local state matches server truth after failure. Preserve consent and authorization.
- Disclosure content of variable height expands without clipping; use native fallbacks in unsupported browsers.
- Icon swapping does not move the target or lag accessible state. Any drag resistance has a legal resting point, cancellation handling and non-drag alternative.
- Forms keep input after errors; pending and error status is near the action; success is persistent where needed.

## Performance and regressions

- Run existing build, lint, unit, integration and browser tests as relevant. Add targeted regression checks for changed behavior.
- Inspect animation for jank and layout shifts. Verify no unnecessary requests block entry to the main task.
- Measure real interaction performance where possible and distinguish lab measurements from field data. Good INP is ≤200 ms at p75; don't claim it without measurement.
- Use synthetic data and isolated endpoints for risky flows; do not send real emails, create real orders, sign real contracts or change production records in tests.

## Handoff

Report changes and rationale, skipped techniques, tests actually executed and results, untested environments, and deployment status. Preserve unrelated work. Treat a failure as a defect to investigate, not a reason to delete the test.
