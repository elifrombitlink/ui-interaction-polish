---
name: ui-interaction-polish
description: Audit, design, implement, and test purposeful UI/UX microinteractions in websites, apps, portals, dashboards, forms, dialogs, and signing flows. Use for motion polish, confirmation feedback, shared-element expansion, icon transitions, drag resistance, mask reveals, focus staging, touch targets, choice architecture, perceived responsiveness, mobile parity, or accessible interaction design. Preserve the existing design system and avoid decorative animation, misleading success, and unnecessary dependencies.
license: MIT
metadata:
  version: "1.0.0"
  author: "elifrombitlink"
---

# UI Interaction Polish

Make interfaces feel responsive, understandable, and physically coherent without changing their identity. These nine principles are a decision framework, not a requirement to animate everything. A static, immediately understandable control may be the best outcome.

## Start with the product

1. Inspect existing components, tokens, interaction states, layout breakpoints, accessibility conventions, motion preferences, and test commands. Identify the actual tasks users perform and distinguish observed defects from subjective preferences.
2. Preserve typography, color, logo, shape, spacing, navigation architecture, and framework unless the user requests a redesign. Prefer shared components and native controls. Coordinate with existing design skills instead of overriding them.
3. Choose high-impact surfaces: primary actions, repeated controls, disclosures, menus, dialogs, forms, loading/error/success states, and mobile navigation. For each candidate identify the user benefit, trigger, state transition, accessible alternative, and potential risk. Skip a technique if it does not solve a real problem.
4. Implement the smallest coherent change, then inspect both desktop and mobile. Avoid adding animation libraries solely for a few CSS transitions. Use the project's existing tools where possible.

## Nine principles

### 1. Pulse to confirm

Give a brief, localized acknowledgment of a real successful action: a saved preference, completed copy, confirmed submission, or recorded signature. Prefer a small ring, check state, or slight scale change plus persistent text where the result matters. A 220–350 ms single pulse is a starting point, not a standard. Do not use a continuous pulse or make motion the only indication of success. Respect reduced motion.

### 2. Expand the same element

When a compact element reveals related detail, preserve its visual identity and position. Examples: expanding a row in place, moving a selected-tab indicator, opening a card into its detail view. Use native disclosures or supported intrinsic-size animation where suitable. For shared-element transitions, match the actual originating element and destination; do not pretend unrelated fades are continuity. Ensure content remains accessible and the user can interrupt or reverse the transition. Do not animate arbitrary height guesses that clip content.

### 3. Crossfade icons with subtle blur

For state-changing icons in the same control (menu/close, play/pause, expand/collapse), keep the outer control and hit area stable. Overlap icons in a fixed slot; crossfade opacity and optionally add a small scale adjustment and 1–2 px blur on the departing icon. Aim for roughly 100–180 ms initially. Update accessible name/state immediately, and avoid blur on text, critical information, or large surfaces. Make the current state obvious without animation.

### 4. Rubber-band past an edge

For actual direct manipulation (dragging a sheet, carousel, or bounded object), movement beyond a meaningful boundary can be damped and returned to a legal resting point. Preserve natural native scrolling when it already works. Do not invent drag behavior for ordinary buttons or intercept OS gestures. When implementing custom dragging, handle pointer cancellation, bounds, focus, keyboard and single-pointer alternatives, release velocity, and reduced-motion behavior. See [pattern notes](references/patterns.md) for a resistance function.

### 5. Reveal with masks

A local clipped reveal can explain where a menu or popover originates. Prefer a short reveal anchored to the trigger, with no layout jumps or invisible active controls. Keep scrolling, focus outlines, and long text intact; never mask an entire form or make content wait for decorative motion. Use feature detection and a simple show/hide fallback. Do not treat masks as security or access control.

### 6. Stage the focus

Establish one clear next action per task or step, using hierarchy, proximity and concise copy. Progressively disclose secondary details without hiding essential requirements. Put pending and error messages near the triggering control; on navigation or a meaningful step change, move keyboard focus only when appropriate (e.g., dialog, newly available verification field, completion heading). Restore focus when closing modal content; avoid focus theft while editing, scrolling, or background refresh. Never delay critical information for a reveal effect.

### 7. Fitts's Law

Reduce travel distance and increase effective target size and spacing for frequent actions. On the web aim for 44 × 44 CSS px touch targets where practical, with exceptions based on actual layout and accessibility. WCAG 2.2 AA SC 2.5.8 specifies 24 × 24 CSS px or qualifying exceptions; 44 × 44 is the enhanced AAA target, not an AA requirement. Measure actual hit areas, not glyph size. Avoid placing destructive actions beside routine actions without separation or confirmation.

### 8. Hick–Hyman Law

Organize choices by intent. Group related options, provide meaningful labels and sensible defaults, separate unrelated tasks, and defer infrequent detail while keeping it discoverable. Use tabs for peer tasks and native grouped selects for longer choice lists when appropriate. Do not arbitrarily cap choice counts or conceal necessary functions. Familiar expert workflows may benefit from direct access rather than extra steps.

### 9. Doherty threshold

Acknowledge input immediately, before network completion. The popular 400 ms responsiveness heuristic is not an animation duration, guaranteed productivity threshold, or universal SLA. Measure actual interaction latency where possible: for web INP, a good target is ≤200 ms at the 75th percentile. Avoid blocking the main thread; defer nonessential requests, retain current content when safe, and expose honest pending/error states. Only use optimistic updates for low-risk, reversible actions with rollback and reconciliation. Never optimistically declare payments, signatures, authorization, deletion, or email delivery successful. Distinguish accepted/submitted from completed/delivered.

## Implementation rules

- Start feedback immediately; use short motion (typically 100–220 ms, slightly longer for meaningful confirmation). Adjust to distance, interruption, and context. No artificial sleeps or loading indicators that delay completed work.
- Use `transform` and `opacity` for simple animation. Profile expensive layout, filter, or clipping effects; do not blanket-apply `will-change`. Intrinsic-size animation is a progressive enhancement.
- Honor `prefers-reduced-motion`; remove nonessential transitions, blur, parallax, and spring movement. Keep status messages and visible state changes. Do not prevent browser zoom or native assistive interaction.
- Keep semantic buttons, labels, `aria-expanded`, selected states, keyboard activation, visible focus, appropriate live announcements, and modal focus management. Do not hide focusable content visually while leaving it interactive.
- Use current design tokens, logical properties, adequate contrast, dark mode and forced-colors behavior. Make long labels, errors, and values wrap; retain safe areas and scrolling. Avoid overlays that cover the keyboard or controls.
- Preserve server validation, authentication, authorizations, privacy, and transactional semantics. Never bypass security in the name of speed. Synthetic browser tests must not contact real recipients, mutate real records, or claim production acceptance.

## Verify before claiming success

Read [the verification checklist](references/verification.md). At minimum, run project build/tests, test narrow and wide viewports, keyboard, reduced motion, slow and failed requests, fast repeated toggles, long content, and light/dark themes if supported. Inspect actual focus and hit targets. Use physical devices and real performance measurements before claiming device compatibility or measured latency. Report anything you could not test, and keep pending, passed, and failed checks distinct.

Deliver a concise change summary: what changed, why, which principles were intentionally skipped, verification results, and remaining limitations. Do not report a deployment or successful test that did not occur.

For additional rationale and sources, read [research notes](references/research.md). For original framework-neutral examples, see [pattern notes](references/patterns.md) and [example CSS](examples/interactions.css).
