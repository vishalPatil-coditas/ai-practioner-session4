---
name: review-ui
description: UI review of visual and front-end implementation - layout, spacing, typography, colour, design-system and component consistency, responsive behaviour, and front-end code quality. Use for a UI review, or as the UI reviewer inside /agent-review.
argument-hint: "[base-branch | PR number | paths | URL]"
---

# UI review

Read-only. Judges visual design and front-end implementation (how it looks and is built);
task flow and usability belong to `/review-ux`. Scope: the argument, else the current diff.

**Applicability:** if the change has no UI code (components, styles, templates, assets),
reply "Not applicable: <reason>" and stop.

Look for a design system, tokens, theme files or style guide in the repo or `docs/` first and
review against them; if none exists, review for internal consistency and say so. If a running
app or URL is available, you may use browser tools to inspect it at several viewport widths;
otherwise review from code and state that visual checks were not done.

## Checklist

1. **Design-system conformance:** uses existing components, tokens and variables instead of
   hard-coded colours, spacing, font sizes or z-index values; no one-off reimplementation of
   existing components.
2. **Layout and spacing:** consistent grid and spacing scale, alignment, hierarchy, no
   overflow or clipped content, sensible max widths, long text and long names handled.
3. **Typography:** scale, weights, line height, line length, truncation rules, font loading.
4. **Colour and contrast:** palette use, meets WCAG AA contrast (4.5:1 text, 3:1 large text
   and UI components), works in dark mode/themes if supported, states not conveyed by colour alone.
5. **Component states:** hover, focus, active, disabled, loading, error, selected and empty are
   all styled and consistent; visible focus indicators.
6. **Responsive behaviour:** breakpoints, touch targets of at least 44px, no horizontal
   scroll, images and tables adapt, no fixed pixel layouts that break.
7. **Icons, images, motion:** consistent style and sizing, alt text, optimised assets,
   `prefers-reduced-motion` respected, animations purposeful and short.
8. **Front-end code quality:** semantic HTML, accessible roles/labels, no inline style sprawl,
   CSS specificity and `!important` abuse, component size and reuse, avoidable re-renders,
   layout shift, bundle weight from large imports, cross-browser concerns.
9. **Polish:** pixel-level misalignment, inconsistent radii and shadows, placeholder or lorem
   text, broken or missing assets, console errors.

## Output rules
- Each finding: severity (Blocker = broken or unusable rendering, contrast or focus failure;
  Major = clear inconsistency or responsive break; Minor; Nit), `file:line` or screen and
  viewport, what is wrong, the expected value (token/component/spec), fix, confidence.
- Cite the token or component to use when one exists. Do not give subjective taste opinions
  without a consistency or accessibility rationale.
- Use the findings table from `templates/review-report.md`.
