# UI Interaction Polish

A portable, framework-neutral Agent Skill for making interfaces more responsive, coherent and accessible without redesigning the product.

## What it covers

Nine practical techniques: confirmation pulses, in-place expansion, icon crossfades, boundary resistance, mask reveals, focus staging, Fitts's Law, Hick–Hyman Law, and the Doherty responsiveness heuristic. Includes implementation guardrails, original examples, research links and a verification checklist. No dependencies, credentials, API calls or runtime scripts are required.

## Install

Copy this entire `ui-interaction-polish` directory into a skill directory supported by your agent. For example, in a project using Claude Code, place it in `.claude/skills/ui-interaction-polish/`. For other Agent Skills-compatible agents, consult the host's skill discovery paths. The folder name must match the `name` in `SKILL.md`.

## Example requests

- Audit this dashboard and improve microinteractions while preserving its current design system.
- Polish this form's save, error and completion states. Ensure mobile and reduced-motion support.
- Improve this menu's transition and touch targets without introducing a new animation library.
- Check whether these interaction patterns actually improve usability or just add motion.

The agent should select suitable techniques, implement with the project's existing components and verify the result. The skill is guidance, not a UI library or an automated accessibility certification.

## Contents

- `SKILL.md` — instructions and activation metadata
- `references/patterns.md` — implementation and state-management examples
- `references/verification.md` — responsive, accessibility and correctness checklist
- `references/research.md` — provenance, references and limitations
- `examples/interactions.css` — illustrative motion CSS
- `LICENSE` — MIT

## License

MIT. Original instructional material and examples. External sources are linked for further reading, not bundled. See the research notes for attribution and limitations.
