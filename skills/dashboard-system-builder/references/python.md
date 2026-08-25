# Python implementation notes (Streamlit / Flask / Django)

Pick the sub-approach based on scope: Streamlit for a fast internal data dashboard with light interactivity; Flask for a small custom app or API; Django for a larger system needing built-in admin, auth, and ORM out of the box.

## Streamlit

- Cache expensive data loads with `@st.cache_data` / `@st.cache_resource` instead of recomputing on every rerun.
- Keep secrets in `.streamlit/secrets.toml` (gitignored locally) or the hosting platform's secrets manager — never hardcode API keys or DB credentials in the script.
- Use `st.session_state` deliberately for anything that must persist across reruns (filters, selected rows); do not rely on implicit rerun order.
- For anything beyond read-only viewing (edits, deletes), add an explicit confirmation step — Streamlit reruns the whole script on every interaction, which makes accidental double-submits easy.

## Flask

- Use an application factory pattern and blueprints once the app has more than a couple of routes.
- Validate all request input with a schema library (Pydantic, Marshmallow) rather than reading `request.form`/`request.json` directly into business logic.
- Use an ORM (SQLAlchemy) with parameterized queries — never format raw SQL strings with request data.
- Load configuration/secrets via environment variables (`python-dotenv` in development), never commit a `.env` with real values.

## Django

- Use Django's built-in auth, ORM, and admin rather than reimplementing them — that is most of Django's value for an internal system.
- Keep `SECRET_KEY`, database credentials, and any API keys in environment variables, loaded via `django-environ` or similar — never in `settings.py` as literals in version control.
- Use Django's forms/serializers (or DRF serializers for an API) for input validation at the boundary.
- Turn `DEBUG = False` and configure `ALLOWED_HOSTS` before anything resembling a real deployment — a debug-mode Django app leaks stack traces and settings to anyone who can trigger an error.

## Shared across all three

- Paginate or limit any query that could return an unbounded number of rows.
- Log errors server-side; show the user a plain-language message, never a raw traceback.
- Cover the core user tasks from Step 1 with at least basic tests (pytest) before calling a feature done.
