# AGENTS.md

pnpm workspace: `apps/roundup` (the app), `apps/catalog` (the component catalog) and `shared/*` (`api`, `core`, `i18n`, `ui`). Run commands from the root through the Makefile.

## Format, lint, test (all must pass; CI and .githooks/pre-commit enforce them)

- `make check` runs everything CI runs except the web export and the Docker build: `make lint` · `make fmt-check` (fix with `make fmt`) · `make knip` · `make syncpack` · `make files` · `make typecheck` · `make test` · `make doctor`.
- Never edit `shared/api/src/generated`; regenerate it from the sibling roundup-monorepo spec with `make api`.
- After any dependency change, run `make doctor`. Versions are exact pins in the pnpm catalog.
- Lint traps: blank line between statements (padding-line-between-statements); no nested ternaries; no inline functions in JSX props (react/jsx-no-bind); interfaces start with `I` and type aliases with `T`; no extension on relative imports; hooks in the `roundup/hook-order` order.

## Clean code

- Replaced code is deleted, never deprecated. Unused files and exports are deleted too, and knip checks for them.
- New code copies its nearest sibling's shape and naming. For example, helpers in the app and `shared/ui` are static-method classes named by a bare noun (`Paths`, `Ballot`, `Countdown`), while `shared/core` helpers are instances built by `Deps.create` and reached through `useDeps().helpers`. Tests go in each package's `tests/` folder.
- JSDoc on every exported name; comments say why.
- TypeScript only, except the shims in `.js-allowlist`. American spelling.
- User-facing text comes from `@roundup/i18n`, with keys written out in full. Navigation goes through `Paths`. Interactive elements use `Pressable` and carry their accessibility role, label and state.
- Keep README.md in sync with the code.

## Agents (new features and cleanup)

- First 2-3 Sonnet 5.6 (`claude-sonnet-5-6`) subagents, effort medium, in parallel: they read and write the code, tests, i18n copy and docs. Give each its own files, so no two edit the same one.
- Then 1 Opus 5.6 (`claude-opus-5-6`) subagent, effort high: a read-only reviewer for correctness, security and simplification.

For a screen, download its boards (including the loading and in-flight states) from the "Roundup UI draft" design artifact and give every agent the local paths: they cannot open the artifact themselves.

Then apply the reviewer's findings and rerun `make check`.
