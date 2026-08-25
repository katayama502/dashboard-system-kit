# Accessibility patterns for dashboards and forms

Framework-agnostic patterns; adapt syntax to the chosen stack (React/Vue/plain HTML/GAS HtmlService all support the same underlying HTML/ARIA).

## Forms

- Pair every input with a label via `for`/`id` (HTML) or `htmlFor`/`id` (JSX). A placeholder is not a label — it disappears once the user types and is not reliably announced by all screen readers.
- Mark required fields with the native `required` attribute plus `aria-required="true"`, not just a visual asterisk.
- Link error messages to their field with `aria-describedby`, mark the field `aria-invalid`, and give the error text `role="alert"` so it is announced when it appears.

## Custom interactive components

- Anything clickable that isn't a native `<button>`/`<a>` needs `role`, `tabindex="0"`, and keyboard handlers for Enter/Space (or the arrow keys for composite widgets like listboxes/menus).
- Dropdowns/comboboxes: `role="combobox"`, `aria-expanded`, `aria-controls` pointing at the listbox, `role="option"` + `aria-selected` on each item, and arrow-key navigation.
- Toggles/accordions: `aria-expanded` on the trigger, `aria-controls` pointing at the content region.

## Modals

- Move focus into the modal when it opens and restore focus to the triggering element when it closes.
- Trap Tab/Shift+Tab cycling within the modal while it's open (use a focus-trap library rather than hand-rolling this for anything beyond a trivial case).
- `role="dialog"` + `aria-modal="true"` + `aria-labelledby` pointing at the modal's heading.
- Close on Escape.

## Dynamic content

- Status messages, toasts, and live-updating counters: wrap in `aria-live="polite"` (most updates) or `aria-live="assertive"` (urgent errors only — overuse makes screen reader output noisy and unhelpful).
- Loading states: convey via both a visible spinner/skeleton and an accessible label (`aria-busy="true"` or a visually-hidden "Loading" text), not color/animation alone.

## Images and icons

- Decorative icons: `aria-hidden="true"` and no redundant `alt` text.
- Icon-only buttons: `aria-label` describing the action ("Delete item", not "Icon").
- Meaningful images/charts: descriptive `alt` text that conveys the actual information (e.g. "Revenue increased 23% from January to March"), not just "chart".

## Quick self-check

- Can every action be completed using only a keyboard, in a sensible tab order?
- Does every non-text status (color, icon-only) have a text equivalent somewhere?
- Does zooming to 200% or a narrow viewport still leave everything usable?
