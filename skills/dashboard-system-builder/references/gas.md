# Google Apps Script (GAS) implementation notes

Use when the user chose GAS in Step 0, or the request centers on Google Sheets, Forms, Gmail, or Calendar automation with a UI layer.

## Architecture

- Serve the UI with `HtmlService` (`doGet(e)` returning `HtmlService.createTemplateFromFile('index').evaluate()`), not by writing HTML into a Sheet.
- Keep server-side logic (`.gs`/`.ts` via clasp) separate from client-side HTML/JS. Client code calls server functions through `google.script.run`, never direct Sheet access from the browser.
- For anything beyond a single-page tool, split server code into multiple files by responsibility (data access, business logic, triggers) rather than one giant `Code.gs`.
- Prefer `clasp` + local TypeScript/JS source under version control over editing directly in the Apps Script web editor for anything non-trivial.

## Data layer

- Treat the Spreadsheet as a database only for small-to-medium data volumes. If rows will run into the tens of thousands or need concurrent writes, say so and suggest a real database behind a small API instead.
- Read/write ranges in batches (`getValues()` / `setValues()`), never cell-by-cell in a loop — this is the most common GAS performance mistake.
- Use named ranges or a header-row lookup instead of hardcoded column letters/indices, so the sheet can change shape without breaking the script.

## Auth & permissions

- Use the minimum OAuth scopes the manifest (`appsscript.json`) actually needs — do not request broad Drive/Gmail scopes for a tool that only touches one Sheet.
- Decide and state explicitly whether the web app runs as "Me" (script owner's identity) or "User accessing the web app" — this changes who can see/edit what, and is a common source of accidental over-sharing.
- For internal-only tools, restrict deployment access to the organization's domain rather than "Anyone with the link."

## Secrets

- Never hardcode API keys, tokens, or webhook URLs in the script source. Use `PropertiesService.getScriptProperties()` (shared secrets) or `getUserProperties()` (per-user), set once via a setup function or the Apps Script UI — not committed to source.
- If the project is under version control (clasp), keep secrets out of the repo entirely; document which script properties need to be set instead.

## UI

- `HtmlService` pages are regular HTML/CSS/JS — apply the same `ui-ux-standards` guidance as any other web UI (real layout, real type scale, real states), not the default unstyled look of a GAS web app.
- Keep client-server calls (`google.script.run`) asynchronous-aware: show loading state while waiting, and handle `.withFailureHandler()` for every call, not just `.withSuccessHandler()`.

## Known limits to design around

- 6-minute execution limit per script run (30 min for Workspace accounts on some triggers) — batch or paginate long operations instead of one giant synchronous run.
- Quotas on `UrlFetchApp` calls and triggers — check current Google Workspace quotas before designing anything with high call volume, since these limits change over time.
