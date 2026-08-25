# React / Next.js implementation notes

## Architecture

- Default to Next.js App Router for anything with more than a couple of views or that needs server-side data fetching/auth.
- Keep data-fetching server-side (Server Components / Route Handlers) where possible; only push fetching to the client when the data is genuinely interactive or user-specific and can't be resolved at request time.
- Co-locate a feature's components, hooks, and types rather than splitting by generic type (`components/`, `hooks/`, `types/`) once the project grows past a handful of files.

## Data layer

- Validate every external input (form submission, API route body, query param) with a schema library (e.g. zod) at the boundary — never trust a TypeScript type alone, since it disappears at runtime.
- Use parameterized queries / an ORM (Prisma, Drizzle) for any database access — never string-concatenate SQL.
- Paginate or virtualize any list/table that can grow unbounded; do not fetch "all rows" into a client-side table by default.

## Auth

- Use a maintained auth library (NextAuth/Auth.js, Clerk, Supabase Auth, etc.) rather than hand-rolling session/token logic.
- Enforce authorization on the server (Route Handlers / middleware / server actions), not only by hiding UI elements on the client — a hidden button is not access control.

## Secrets

- Server-only secrets go in environment variables without the `NEXT_PUBLIC_` prefix; anything prefixed `NEXT_PUBLIC_` is shipped to the browser and must never contain a secret.
- Load env vars via `.env.local` (gitignored) in development; use the hosting platform's secret manager in production, never commit real values to a `.env` file in the repo.

## UI

- Use the `ui-ux-standards` skill's guidance for visual direction, type scale, and accessibility rather than defaulting to unstyled component-library defaults.
- Use the project's existing component library/design tokens if one exists before introducing a new one.
- For motion: prefer `transform`/`opacity` animations, respect `prefers-reduced-motion`, and keep interaction feedback (hover/tap) fast (~150–200ms).

## Testing & quality

- Cover the core user tasks defined in Step 1 with at least basic integration tests (React Testing Library / Playwright), not just type-checking.
- Run the linter and type-checker before considering a feature done; do not leave `any` types or suppressed lint errors on new code without a stated reason.
