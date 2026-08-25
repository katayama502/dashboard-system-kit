---
name: ui-ux-standards
description: Design standards for dashboards, internal tools, and admin systems covering visual hierarchy, typography, color, motion, and accessibility. Use when designing or reviewing any dashboard, admin panel, form-heavy tool, or data-dense screen, or when a UI reads as generic, flat, or hard to scan. Loaded automatically by dashboard-system-builder's Step 2, but usable standalone for any UI work.
---

# UI/UX Standards for Dashboards and Systems

Use this for any UI work on operational tools, not just marketing pages — dashboards have different priorities than landing pages: density, scannability, and repeated-use comfort matter more than a big first impression.

## Start from the operator's questions, not the visual layout

Before choosing colors or components, write down what the person using this screen needs to answer every time they open it: is it healthy, what changed, what needs my action, where is the bottleneck. Every panel, card, or section should answer one of these. Cut anything that does not — a "vanity" metric or decorative panel is a maintenance cost with no operational value. See `references/information-hierarchy.md` for a worked example.

## Visual direction

Pick a specific, intentional direction instead of a generic template. For a daily-use operational tool this usually means dense, quiet, and scannable — not the animated, gradient-heavy, oversized-hero style suited to a landing page. State the direction in one line (e.g. "utilitarian, high information density, minimal chrome") before writing UI code, and stay consistent with it.

Typography: set a real type scale (not just larger/bold for headings) with intentional weights and spacing. Numbers in a dashboard should be legible at a glance — use tabular/monospaced figures for numeric columns so digits align.

Color: use a small, deliberate palette. Reserve saturated color for meaning (status: healthy/warning/error) rather than decoration — if everything is colorful, nothing stands out when something actually needs attention. Verify contrast ratios (see accessibility section below) rather than eyeballing them.

Structure: numbered steps, badges, and dividers should encode something true about the content (an actual sequence, an actual count) — do not add "01 / 02 / 03" markers just for visual rhythm when the content isn't actually ordered.

## Motion

Use motion only when it guides attention, communicates a state change, or preserves spatial continuity (e.g. a panel expanding in place). Prefer `transform`/`opacity` for performance. Always respect `prefers-reduced-motion`. Keep interaction feedback (hover, tap, toggle) fast — roughly 150–250ms — since anything slower reads as sluggish in a tool used dozens of times a day. Full patterns and code examples: `references/motion-patterns.md`.

## Accessibility (non-negotiable, not a later pass)

- Every form input has a programmatically associated label (`<label for>`/`htmlFor`, not a placeholder used as a label).
- Every interactive element is reachable and operable by keyboard alone, with a visible focus indicator.
- Color is never the only signal for status — pair it with an icon, label, or pattern (colorblind users and grayscale printouts both need this).
- Text meets WCAG AA contrast (4.5:1 for normal text, 3:1 for large text/UI components).
- Touch targets are at least 44x44px on any touch-capable surface.
- Dynamic content updates (toasts, live counters, async errors) are announced via `aria-live`, not silently changed on screen.

Full component-level patterns (forms, modals, dropdowns, focus management): `references/accessibility-patterns.md`.

## Responsive behavior

Design explicit constraints for grids, toolbars, and tables — dimensions should not shift unexpectedly when labels are long or a hover state appears. Decide up front whether a dense data table degrades to a card list on small screens or stays scrollable; do not leave this undecided until it breaks in review.

## Review checklist before calling UI work done

- The first viewport communicates the tool's purpose and current status at a glance.
- Hierarchy supports scanning: the most operationally important information is the most visually prominent.
- Every interactive control is keyboard-operable with visible focus.
- Contrast passes AA on all text and status indicators.
- Empty, loading, and error states are designed, not blank.
- Motion (if any) is purposeful and respects reduced-motion preference.
- Layout holds up at the narrowest and widest screen sizes the tool needs to support.
