# Agent guide

`@openphenology/api` is a TypeScript client for OpenPhenology's published
data. [CONTRIBUTING.md](CONTRIBUTING.md) is the full guide; this is the short
version.

## Set up

```sh
corepack enable
pnpm install
```

In a Claude Code cloud session, `.claude/setup.sh` does this for you and sets
`CHROMIUM_PATH`.

## Check your work

- `pnpm check` runs everything CI runs. It needs Chromium, Firefox and WebKit.
- Without those browsers, run `pnpm check:node`, then, if `CHROMIUM_PATH` is
  set, `pnpm exec vitest run --project 'browser (chromium)'`. Say which checks
  you could not run.

## Don't edit by hand

- `schemas/*.json` and `schemas/examples/*.json`: run `pnpm schemas`.
- `dist/` and `docs/`: built by `pnpm build` and `pnpm docs:build`.

## Rules

- `src` uses only web-standard APIs and has no runtime dependencies. The built
  code stays within the gzipped budgets in `scripts/size.mjs` (`pnpm size`):
  5.5 KB, and 4.8 KB for the search entry. Both rules cover only the client:
  `packages/mcp`, the MCP server, may depend on the MCP SDK.
- Every export has a doc comment with `@param`, `@returns` and `@throws`.
- Field docs live in `src/types.ts`; the schemas copy them.
- Tests use the made-up release in `test/fixture.ts` and never touch the
  network.
- Keep `README.md` and `llms.txt` in step with the API, and add user-visible
  changes under Unreleased in `CHANGELOG.md`.
- One change per pull request.
- Keep all work on local machines up to date on GitHub: commit to a branch
  and push as you go, and before you stop work on a machine, so nothing
  exists only locally. Unfinished work goes on a branch, not in uncommitted
  changes or a local stash. Never push secrets or compiled artifacts to meet
  this rule. This applies to every repository in the `Shackelford-Creative`
  organization.
- Clean up disk space proactively: when you finish a step, remove what it no
  longer needs (build output, installed dependencies, caches, temporary files,
  test artifacts, and unused clones or worktrees). Do this only after the work
  is pushed, and remove only what the work created or what can be rebuilt.
  Never delete uncommitted work or files someone else created. This applies to
  every repository in the `Shackelford-Creative` organization.
- Testing follows the Shackelford Creative testing standard in
  [TESTING-STANDARD.md](TESTING-STANDARD.md): coverage, unit tests first, CI
  runners and bug handling.
