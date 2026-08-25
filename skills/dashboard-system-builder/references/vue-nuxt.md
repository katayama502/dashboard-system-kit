# Vue / Nuxt implementation notes

## Architecture

- Default to Nuxt 3 (Vue 3 + Composition API) for anything with routing, server data, or more than a couple of views. Use plain Vue + Vite only for a single-page tool with no routing needs.
- Use `<script setup>` and the Composition API for new components; avoid mixing Options API and Composition API in the same codebase.
- Use Nuxt server routes (`server/api/`) for anything that needs to run server-side (secrets, database access) rather than calling external APIs directly from the client.

## Data layer

- Validate all external input (form data, API payloads, route params) with a schema library (zod, valibot) at the server boundary, not just via client-side form rules.
- Use parameterized queries / an ORM for database access — never string-concatenate SQL.
- Paginate or virtualize (e.g. `vue-virtual-scroller`) any list/table that can grow unbounded.

## Auth

- Use a maintained module (`@sidebase/nuxt-auth`, Supabase Auth, etc.) rather than hand-rolling session logic.
- Enforce authorization in server routes / middleware, not only by conditionally rendering UI on the client.

## Secrets

- Use Nuxt's runtime config (`runtimeConfig`) to separate server-only secrets from `public` values exposed to the client. Never put a real secret under `runtimeConfig.public`.
- Load values from environment variables in development (`.env`, gitignored) and the hosting platform's secret manager in production.

## UI

- Use the `ui-ux-standards` skill's guidance for visual direction and accessibility rather than defaulting to unstyled UI-library defaults.
- For motion, prefer Vue's built-in `<Transition>`/`<TransitionGroup>` with `transform`/`opacity`, and respect `prefers-reduced-motion`.

## Testing & quality

- Cover the core user tasks with component tests (Vitest + Vue Test Utils) or end-to-end tests (Playwright), not type-checking alone.
- Run the linter and type-checker before considering a feature done.
