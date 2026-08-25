# Motion patterns for operational UIs

## Principles

Motion in a dashboard or internal tool should do one of three things: guide attention to a change, communicate a state transition (loading → loaded, closed → open), or preserve spatial continuity when layout changes. If a proposed animation does none of these, cut it — decorative motion in a tool used many times a day reads as slow, not polished.

## Timing

- Micro-interactions (hover, tap, toggle): 100–200ms.
- Panel/modal enter-exit: 200–350ms.
- Avoid anything slower than ~400ms for UI chrome; save longer durations for genuinely large content transitions, and even then, prefer cutting the duration over adding delay.

## Performance

- Animate `transform` and `opacity` only where possible; animating `width`/`height`/`top`/`left` forces layout recalculation and causes visible jank, especially on data-dense screens with many elements.
- For large tables/lists, avoid animating on every row simultaneously (staggered entrance on 100+ rows reads as slow); animate only what changed.

## Accessibility

- Always respect `prefers-reduced-motion` — reduce or remove non-essential motion when the user has this set at the OS level.
- Never rely on motion alone to communicate a state change that's operationally important (e.g. "saved" or "error") — pair it with a persistent visual/text indicator, since a user who blinked or has reduced motion enabled will miss an animation-only cue.

## Common good uses in dashboards

- A skeleton/pulse loading state instead of a blank screen while data fetches.
- A brief highlight flash on a table row that just updated via live data, so the operator notices what changed without re-scanning the whole table.
- A smooth expand/collapse on a detail panel or accordion, so the user doesn't lose their place in the layout.

## Common misuses to avoid

- Animating every card on page load "for polish" — this adds perceived latency with no informational value.
- Infinite decorative animations (pulsing logos, moving gradients) with no state meaning — these are also a common accessibility complaint (they cannot be turned off and can trigger vestibular discomfort).
- Layout-shifting animations on interactive controls (buttons that grow, causing neighboring elements to reflow).
