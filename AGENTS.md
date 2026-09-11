# Repository Guidelines

## Project Structure & Module Organization

SubsTracker is a JavaScript subscription manager running on Cloudflare Workers with Hono and KV storage.

- `src/index.js` exposes HTTP and scheduled handlers; `src/app.js` assembles the application.
- `src/api/` contains routing and request handlers; `src/data/` contains KV repositories and migrations.
- `src/core/` holds authentication, currency, calendar, and timezone utilities.
- `src/services/` handles scheduling; `src/services/notify/` contains reminder logic and notification channels.
- `src/views/` holds HTML templates; `public/` serves browser assets.
- `tests/` mirrors backend modules and includes smoke and subscription lifecycle tests.
- Wrangler configuration lives at the repository root; `scripts/setup-kv.cjs` supports legacy manual KV setup.

## Build, Test, and Development Commands

- `npm ci`: install dependencies from the committed lockfile.
- `npx wrangler dev --config wrangler.dev.toml`: run locally with simulated KV and static assets.
- `npm run lint`: run TypeScript checks on JavaScript using `jsconfig.json`.
- `npm test`: run the Vitest suite once.
- `npm run test:watch`: rerun tests during development.
- `npm run build`: print a message; no compilation step is required.
- `npm run deploy:safe`: alias for deployment with Wrangler's automatic KV provisioning. This changes remote resources and may update `wrangler.toml`.

## Coding Style & Naming Conventions

Follow nearby code: two-space indentation, single quotes, semicolons, and ES module imports with explicit `.js` extensions. Use camelCase for functions and variables, uppercase snake case for constants, and descriptive filenames such as `reminder-engine.js` and `subscriptions.repo.js`. Preserve JSDoc types and existing `// @ts-check` directives. No dedicated formatter or ESLint configuration is present.

## Testing Guidelines

Use Vitest with `@cloudflare/vitest-pool-workers`, which runs tests in workerd with a `SUBSCRIPTIONS_KV` binding. Name files `tests/**/*.test.js`. Add regression tests for changed behavior, especially timezone boundaries, renewal rules, notification deduplication, and API compatibility. Mock outbound notifications and restore mocks/timers after tests. Run `npm test` and `npm run lint` before submitting; no numeric coverage threshold is configured.

## Commit & Pull Request Guidelines

History uses Conventional Commit prefixes such as `fix:`, `feat:`, `docs:`, and `chore:`, with optional scopes such as `fix(ci):`. Keep subjects short and specific; Chinese descriptions are common. PRs should describe the behavior change, link relevant issues, report validation results, and include screenshots for UI changes. Explain any KV migration or deployment impact.

## Security & Configuration

Keep tokens, credentials, `.env*`, and `.dev.vars` out of Git. Use the local Wrangler configuration for development. Change the default administrator credentials before exposing a deployment publicly.
