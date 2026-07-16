# AGENTS.md

This repo is the **Open SaaS** monorepo (a [Wasp](https://wasp.sh) template). The primary product is the full-stack SaaS app in `template/app` (React client + Node/Express server + Prisma + Postgres). Secondary pieces: `template/blog` (Astro docs/blog) and `template/e2e-tests` (Playwright).

For product/framework docs and standard commands see `README.md`, `CONTRIBUTING.md`, `template/app/README.md`, `template/app/AGENTS.md`, and `template/e2e-tests/README.md`.

## Cursor Cloud specific instructions

The VM startup update script already refreshes dependencies (root `npm ci`, `wasp install`, blog + e2e installs) and recreates the gitignored env files. The notes below are the non-obvious caveats for running things here.

### Node version

- Node **24.14.1** (pinned in `.nvmrc`) is required. The sandbox has a `/exec-daemon/node` (v22) that shadows nvm on `PATH`; `~/.bashrc` already prepends the nvm 24.14.1 bin so `node` resolves to v24 in interactive/login shells. If a script gets v22, run it through a login shell or `export PATH="$HOME/.nvm/versions/node/v24.14.1/bin:$PATH"`.

### Wasp CLI (important — version is pinned to a specific dev build)

- The template requires Wasp `^0.25.0`, which is **not published on npm** (npm's latest is 0.24.0), so a `pkg.pr.new` in-development build must be used.
- The committed `template/app/package.json` matches a Wasp `main` snapshot from ~2026-07-02 (react-router 7, vite 7, vitest 4.0, TypeScript 6). The current `pkg.pr.new/@wasp.sh/wasp-cli@main` has since drifted (react-router 8, vite 8) and **fails to compile this template**.
- Use the pinned build commit that matches the template: `npm i -g https://pkg.pr.new/@wasp.sh/wasp-cli@e978cb8a2` (last wasp commit before the React Router v8 / Vite 8 upgrades). `wasp version` should report `0.25.0`. Do **not** use `@main` or `./tools/wasp` (which points at `@main`) unless the template's package.json has been updated to match.

### Database (native PostgreSQL, not Docker)

- Docker is not installed, so the documented `wasp start db` flow is not used. Instead a native **PostgreSQL 16** cluster is used: database `opensaas`, user/password `postgres`/`postgres` on `localhost:5432`.
- Postgres is not auto-started on boot. Start it each session: `sudo pg_ctlcluster 16 main start` (check with `sudo pg_lsclusters`).
- `template/app/.env.server` sets `DATABASE_URL=postgresql://postgres:postgres@localhost:5432/opensaas`.

### Env files

- `template/app/.env.server` and `.env.client` are gitignored and created from the committed `*.example` files. Besides `DATABASE_URL`, `.env.server` sets `ADMIN_EMAILS` (includes `admin@test.com`) and `SKIP_EMAIL_VERIFICATION_IN_DEV=true` so sign-up/login flows don't require clicking an emailed verification link (with the default Dummy email provider the link is only logged to the server console).

### TTY caveat for `wasp db` commands

- `wasp db migrate-dev` (and other db commands) internally run `prisma db execute --stdin`, which **hangs indefinitely when run in a non-TTY / backgrounded shell** (prisma blocks reading stdin). Always run `wasp db ...` inside a **tmux session** (real TTY). `wasp start` itself is fine, but tmux is recommended for all long-running wasp commands.

### Running the services

- App (client `:3000` + server `:3001`): `cd template/app && wasp start` (run in tmux; first compile is slow). Requires Postgres running + migrations applied (`wasp db migrate-dev`).
- Blog docs (`:4321`): `cd template/blog && npm run dev`.
- Lint/format (root): `npm run lint`, `npm run prettier:check`.
- E2e tests: `playwright.config.ts` uses `reuseExistingServer` (non-CI), so with the app already running you can run the tests that need no external services, e.g. `cd template/e2e-tests && npx playwright test landingPageTests.spec.ts`. The full suite (demo-app AI + pricing/payment tests) additionally needs `OPENAI_API_KEY`, Stripe test keys, and the Stripe CLI webhook listener (see `template/e2e-tests/README.md`).
