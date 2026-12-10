# Repository Guidelines

prq summarizes the host's own GitHub pull requests and answers follow-up questions. A Cloudflare Worker
(`packages/server`) holds the conversations; a local CLI connects local agents. Design: `docs/design.md`; library and
platform decisions: `docs/decisions.md`; the UI design: `design/README.md`; hosting it: `docs/operations.md`.

## Commands

- `mise trust` once, then `mise install` installs the pinned Node.js, pnpm and check tools (`mise.toml`, `mise.lock`);
  `pnpm install` installs the workspace and the Git hooks. The hooks go into the repository's shared `.git/hooks`, so
  they also run in other worktrees, and a branch from before this toolchain cannot commit through them.
- `pnpm run lint`, `pnpm run lint:css`, `pnpm run fmt` (`pnpm run fmt:fix` formats), `pnpm run knip`, `pnpm run
  typecheck` and `pnpm run test` are the checks CI runs (`.github/workflows/ci.yml`).
- A test runs git only through the named operations of `FixtureGit` and `FixtureRepo` (`packages/cli/src/test/git.ts`),
  never with arguments of its own; a test that needs another git call adds an operation. Nothing a test runs reaches
  the network: the tests run the Worker through wrangler's test harness behind a stand-in for Access, and the scripts
  against stand-ins for the commands and APIs they call.
- The owner's checks (`check:*` in `packages/cli` and `packages/server`, such as `check:workspace` and `check:skills`)
  run against real GitHub, a model or Docker; each script's header comment says what it needs and checks. Their
  settings file, `packages/server/.dev.vars`, is written only by `pnpm run dev-vars write [--window <tokens>]` in
  `packages/cli`, from the owner's secrets directory, and deleted only by `pnpm run dev-vars remove`; `pnpm run
  dev-vars status` names the variables it sets. No command prints a value but the window `write` reports
  (`packages/cli/src/test/dev-vars.ts`). `check:skills` with a pull request runs its smoke at the window `.dev.vars`
  sets, so write it without `--window` for that check.
- These reach the real deployment or accounts and are the host's to run (`docs/operations.md`): `pnpm run
  check:deployed` in `packages/cli`, which checks the real deployment that `PRQ_URL` names, and `pnpm run secrets
  status|put`, `pnpm run deploy`, `pnpm run first-deploy` and `pnpm run setup` in `packages/server`. `setup
  repository|rehearsal` runs the publisher's steps, only when named (`docs/operations.md`, First deploy, step 1).
- Repository settings live in `.github/infra.yaml`: `mise exec -- gh-infra plan .github/infra.yaml` shows what would
  change, and `mise exec -- gh-infra apply .github/infra.yaml` applies it once the owner approves.

## Packages

- A package extends `tsconfig.base.json` and takes its versions from the pnpm catalog (`catalog:`).
- Worker bindings are declared by hand in `packages/server/src/env.d.ts` as `wrangler.jsonc` gains them, in place of
  `wrangler types` output.
- A dependency build script runs only once reviewed into `allowBuilds` (`pnpm-workspace.yaml`).

## Rules

- UI design and UI code start from the `modern-web-guidance` skill: retrieve the guides a component relies on (recorded
  in `design/components.md`) and search for anything new, then follow them.
- UI code uses only the design tokens (the CSS custom properties generated from `design/tokens.json`) and the
  components in `design/components.md`. Anything missing is added to the design and the inventory first
  (`design/README.md`).
- The web UI supports the latest stable Chrome only: it uses the platform's newest features natively, without polyfills
  or fallbacks (`docs/decisions.md`).
- `design/prq.pen` is written only by the Pencil app. Commit it as Pencil saved it, minus its top-level `fileToken`,
  which the pre-commit hook rejects (`design/README.md`).
- Commits, pull requests, docs and issues are public and in English. They describe the change and its reasons with
  repository-relative paths, and leave out absolute local paths, private account or infrastructure identifiers,
  internal domains, and how the work was done (sessions, agents, reviews).

## Commits and pull requests

- Commit subjects use Conventional Commits (the mise-update bot's "Update mise tools" is the exception). A commit
  message has no footer: commitlint fails a body line it parses as a footer token, such as a wrapped line starting with
  `word:` or a `Closes #5` (pull request bodies close issues), and a breaking change uses `!` in the subject. Commits
  are signed.
