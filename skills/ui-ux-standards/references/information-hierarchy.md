# Information hierarchy — worked example

## Bad: metric dump

A dashboard that shows every available number (total users, total users last week, total users last month, signups today, signups yesterday, average session length, ...) in identically-styled cards with no grouping. The operator has to read all of them to figure out if anything needs attention.

## Good: question-driven layout

1. **Health band (top, always visible)**: 3–5 numbers that answer "is it healthy right now" — e.g. error rate, active incidents, queue depth. Status color only here, and only when something is outside its normal range.
2. **What changed section**: a short list or sparkline trend for the metrics that moved meaningfully since the last time this was checked (not every metric — only the ones that moved).
3. **Drill-down / detail section**: the dense table or chart a person opens when the health band flags something, or when they need to investigate. This can be as data-dense as needed, since it is opened intentionally rather than scanned passively.
4. **Action row**: if the tool supports operator actions (retry, acknowledge, escalate), put them near the data that motivates the action, not on a separate unrelated screen.

## Applying this

For each panel considered, ask: which of "is it healthy / what changed / what needs action / where is the bottleneck" does this answer? If the honest answer is "none, it's just interesting," either cut it or move it to a secondary/detail view rather than the primary glance-view.
