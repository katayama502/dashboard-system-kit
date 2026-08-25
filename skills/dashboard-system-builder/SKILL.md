---
name: dashboard-system-builder
description: Guided end-to-end workflow for building a dashboard, internal tool, admin panel, or small system reliably. Use when the user asks to build, create, or design a dashboard, monitoring panel, internal tool, admin system, management system, or any application with data views and user-facing screens. Triggers include "ダッシュボードを作って", "管理システムを作りたい", "build a dashboard", "create an internal tool", "make an admin panel", "システムを構築して". Always run this skill's stack-selection step before writing any code.
---

# Dashboard / System Builder

Follow this workflow every time a dashboard, internal tool, admin panel, or small system is requested. Do not skip Step 0 and do not skip Step 4 (security review) even if the user does not mention security — both are mandatory gates, not optional suggestions.

## Step 0 — Mandatory stack selection (ALWAYS FIRST, no exceptions)

Before writing a single line of code, plan, or file, ask the user which technical stack to build on. Never assume a default stack silently, even if the request sounds generic ("何かダッシュボードを作って"). Use the question tool (or plain text if unavailable) with these choices:

1. **React / Next.js** — for web apps, customer-facing or larger internal tools, when hosting on Vercel/Netlify/similar is expected.
2. **Vue / Nuxt** — same use cases as above when the user's team already works in Vue.
3. **Python (Streamlit / Flask / Django)** — for data-heavy internal dashboards, analytics tools, or when the user's team is more comfortable with Python than JS.
4. **Google Apps Script (GAS)** — for lightweight internal tools tied to Google Sheets/Forms/Gmail/Calendar, small teams without dedicated hosting, or when the user says "スプレッドシート" / "GAS" / "Google Workspace" anywhere in the request.
5. **Something else** — let the user name it (e.g. static HTML/JS artifact, Swift/Flutter mobile, etc.) and adapt the later steps by the same principles even without a dedicated reference file.

Also ask, in the same round, anything else load-bearing that isn't already clear from the request: who will use this (internal team vs. external customers — changes the security posture) and roughly how many screens/views it needs (changes scope, not principles).

Read the matching reference file now, before designing anything:

- React/Next.js → `references/react-next.md`
- Vue/Nuxt → `references/vue-nuxt.md`
- Python → `references/python.md`
- GAS → `references/gas.md`
- Something else → apply Steps 1–4 below directly; there is no stack-specific file, so lean more heavily on `ui-ux-standards` and `security-review-gate`.

## Step 1 — Define what "done" means before building

Write a short plan (a few lines, not a formal document unless asked) covering:

- The 2–4 core user tasks the tool must support (not a feature wishlist — the smallest set that makes the tool actually useful).
- Who uses it and how often (daily operator tool vs. occasional lookup — this drives density and information hierarchy).
- What data it reads or writes, and where that data lives (spreadsheet, database, API, manual entry).

Confirm this plan with the user only if the request was ambiguous about scope; otherwise state the plan in one line and proceed.

## Step 2 — UI/UX pass

Load the `ui-ux-standards` skill's guidance before writing UI code. At minimum:

- Choose a specific visual direction (not a generic template) appropriate to the audience — an internal ops tool should be dense and scannable, not a marketing-style landing page.
- Design the information hierarchy around the operator questions from Step 1: is it healthy, what changed, what needs action — not "show every field that exists."
- Build in accessibility from the start: labeled form fields, keyboard operability, visible focus states, adequate color contrast, and `prefers-reduced-motion` support for any animation. Do not treat this as a later pass.
- Keep responsive behavior in mind if the tool will be used on more than one screen size.

## Step 3 — Feature implementation

Implement the core tasks from Step 1 using the stack-specific reference file loaded in Step 0. For every feature, before considering it complete, verify:

- Empty states (no data yet) and error states (request failed, invalid input) are designed, not left blank or showing a raw stack trace.
- Loading states exist for anything that takes more than an instant.
- Input validation exists on every field that accepts user input, both in the UI and wherever the data is actually written (never trust client-side validation alone).
- Destructive actions (delete, overwrite, bulk edit) require confirmation and are hard or impossible to trigger by accident.

## Step 4 — Mandatory security review (never skip)

Before telling the user the build is finished, run the `security-review-gate` skill's checklist against everything built in Steps 2–3. This applies even for "just an internal tool" or "just a quick dashboard" — internal tools that touch real data or credentials are a common source of real incidents. Report the review results to the user; do not silently fix and hide what was found — say what was checked and what, if anything, was changed.

## Step 5 — Handoff

Summarize for the user: what stack was used and why, what the tool does, any manual setup steps left for them (API keys, deployment, sharing permissions), and one sentence confirming the security review ran. Do not bury this in a wall of text — a few lines is enough.
