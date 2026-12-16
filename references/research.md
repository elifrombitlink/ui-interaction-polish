# Research and attribution

This is an original synthesis inspired by the nine readable techniques in a public social-video screenshot credited to `@theecommguy`: confirmation pulses, same-element expansion, icon crossfades, drag resistance, mask reveals, focus staging, Fitts, Hick, and the Doherty heuristic. The tenth item was obscured and is intentionally omitted. The original reel's complete reference list was not independently established. No reel images, transcript, private project code, or third-party skill instructions are redistributed. This skill is independent and not endorsed by the creator, Apple, Anthropic, or Emil Kowalski.

## Motion and interface design

- Apple, [Designing Fluid Interfaces (WWDC 2018)](https://developer.apple.com/videos/play/wwdc2018/803/): continuity, direct manipulation, momentum and resistance near boundaries. These ideas motivate the drag and transition guidance; this is not a requirement to mimic iOS on every platform.
- Apple, [Motion](https://developer.apple.com/design/human-interface-guidelines/motion) and [Feedback](https://developer.apple.com/design/human-interface-guidelines/feedback): platform guidance on communicating state and using motion purposefully.
- Emil Kowalski, [Design Engineering](https://emilkowal.ski/) and [skills repository](https://github.com/emilkowalski/skills): complementary material for web interaction design. This package contains independently written instructions, not a fork.
- Anthropic, [frontend-design skill](https://github.com/anthropics/skills/tree/main/skills/frontend-design): a complementary design skill; use existing product style rather than indiscriminately applying a new visual identity.

## Human factors and responsiveness

- Fitts, P. M. (1954), “The information capacity of the human motor system in controlling the amplitude of movement,” *Journal of Experimental Psychology*, 47(6), 381–391. [DOI](https://doi.org/10.1037/h0055392). The model relates pointing movement time to target distance and width under studied conditions. It does not prescribe a specific web button size.
- Hick, W. E. (1952), “On the rate of gain of information,” *Quarterly Journal of Experimental Psychology*, 4(1), 11–26. [DOI](https://doi.org/10.1080/17470215208416600). Hyman, R. (1953), “Stimulus information as a determinant of reaction time,” *Journal of Experimental Psychology*, 45(3), 188–196. [DOI](https://doi.org/10.1037/h0056940). These studies motivate organizing choices; real interfaces also involve familiarity, search and task context.
- Jon Yablonski, Laws of UX: [Fitts's Law](https://lawsofux.com/fittss-law/), [Hick's Law](https://lawsofux.com/hicks-law/), [Doherty Threshold](https://lawsofux.com/doherty-threshold/). Accessible secondary summaries; treat the 400 ms heuristic as guidance rather than a universal causal guarantee.
- Doherty and Thadani (1982), rapid-response time research at IBM: historical context for the responsiveness heuristic. Modern web metrics are different from network completion time.
- Google/web.dev, [Interaction to Next Paint](https://web.dev/articles/inp): next-paint responsiveness, good threshold at or below 200 ms at the 75th percentile. This is a performance target, not an animation duration.

## Accessibility and specification

- W3C, [WCAG 2.2 Target Size (Minimum), SC 2.5.8](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum): AA target size of 24 × 24 CSS px, with defined exceptions.
- W3C, [Target Size (Enhanced), SC 2.5.5](https://www.w3.org/WAI/WCAG22/Understanding/target-size-enhanced): AAA 44 × 44 CSS px, with exceptions.
- W3C, [Animation from Interactions](https://www.w3.org/WAI/WCAG22/Understanding/animation-from-interactions), [Dragging Movements](https://www.w3.org/WAI/WCAG22/Understanding/dragging-movements), and [ARIA Authoring Practices](https://www.w3.org/WAI/ARIA/apg/): motion alternatives, drag alternatives, and accessible interaction patterns.
- [Agent Skills specification](https://agentskills.io/specification): directory and metadata format.

The durations, small blur amount, resistance function and review matrix in this package are original practical starting points, not quoted standards or verified claims of optimality. Accessibility conformance requires auditing the actual application.
