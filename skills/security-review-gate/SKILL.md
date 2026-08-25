---
name: security-review-gate
description: Mandatory security checklist run before any dashboard, internal tool, or system built with this plugin is considered finished — covers OWASP Top 10 risk classes, authentication/authorization, input validation, and secrets management. Use at the end of any build or code-generation task, and whenever the user asks for a security check, security review, or audit of a dashboard/system/tool.
---

# Security Review Gate

Run this checklist before telling the user a build is finished — even for "just an internal tool" or "just a quick dashboard." Internal tools that touch real data, spreadsheets, or credentials are a common source of real incidents, not a lower-stakes category. Report results to the user explicitly: what was checked, what was found, and what was changed. Never silently skip this step because the user didn't ask for it — `dashboard-system-builder` invokes this skill unconditionally at its Step 4.

## 1. Authentication & authorization

- Every screen and API endpoint that shows or changes non-public data checks who the caller is (authentication) and whether they're allowed to do this specific thing (authorization) — not just whether they're logged in at all.
- Authorization is enforced server-side. A hidden button or client-side route guard is not access control — verify the check exists where the data is actually read or written.
- Sessions/tokens expire and can be revoked; nothing (API keys, session tokens) is valid forever by default.
- Default to least privilege: a new user/role starts with the minimum access needed, not admin-by-default.

## 2. Input validation

- Every value coming from outside the trust boundary (form fields, URL params, API request bodies, uploaded files, spreadsheet cells fed into a script) is validated before use — type, format, and range, not just "not empty."
- Validation happens on the server/script side, not only in the UI — client-side checks are a UX convenience, never the actual defense.
- File uploads (if any) are validated by content, not just filename/extension, and are size-limited.
- Any value that reaches a database query, shell command, or dynamically-constructed URL is parameterized/escaped — never string-concatenated. This is the direct defense against SQL injection and command injection.
- Any value rendered back into HTML is escaped by the framework's default templating (React/Vue/Django templates all auto-escape) — flag and double-check any place that bypasses this (`dangerouslySetInnerHTML`, `v-html`, `|safe`, GAS `HtmlOutput` built from raw string concatenation), since that's the direct path to stored/reflected XSS.

## 3. Secrets management

- No API key, database password, OAuth client secret, or webhook URL appears as a literal string in source code, in a client-bundle-visible variable (e.g. `NEXT_PUBLIC_*` holding a secret), or in a spreadsheet cell read by client-side code.
- Secrets live in environment variables, a platform secret manager, or (for GAS) `PropertiesService` — loaded at runtime, not committed to version control.
- If a `.env`-style file with real values was created during the build, confirm it's covered by `.gitignore` before finishing.
- Any secret that was pasted into the conversation or a file during development is flagged to the user as one that should be rotated, since it's no longer confidential once shared this way.

## 4. Data exposure

- API responses and admin views return only the fields the current user is authorized to see — check for accidental over-fetching (e.g. returning a full user object including password hash or other users' data).
- Error messages shown to users are plain-language, not raw stack traces, SQL errors, or internal file paths (which can leak implementation details useful to an attacker).
- Anything shared via a public link (a deployed GAS web app, a public Vercel preview, a shared spreadsheet) is checked for who can actually access it — "Anyone with the link" is frequently broader than intended for an internal tool.

## 5. Dependencies & platform config

- No known-vulnerable dependency versions are pinned deliberately; if a dependency audit tool is available for the stack, mention running it.
- Production configuration disables debug/verbose-error modes (e.g. Django `DEBUG=False`, no stack traces in a deployed Next.js API route).
- CORS/API access is scoped to the origins that actually need it, not left wide open (`*`) for anything that isn't a genuinely public API.

## Reporting the result

After running the checklist, tell the user, briefly:

- What was checked (reference this list, don't restate every line).
- What was found and fixed automatically.
- What needs a decision or action from the user (e.g. "rotate this key since it was shared in chat", "confirm this spreadsheet's sharing setting").

A clean pass is still worth one sentence of confirmation — do not let the review happen silently with no visible output.
