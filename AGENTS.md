# Agent guide

Hands-on exploration of Apache DataFusion Comet 1.2 vs Databricks execution: UDFs, Iceberg, fallback, benchmarks.

This file is canonical. `CLAUDE.md` only imports it. Standards come from the dev-standards
plugins (ai-kitchen `core` and `bespoke`), enabled for this repo in `.claude/settings.json`.

Run `just` for the recipes, and use them rather than the underlying tools, because CI calls the
same recipes. `just check` must pass before work is reported finished.

## Layout

| Path | Holds |
| :---- | :---- |
| `src/cometx/` | Package code |
| `tests/` | Offline tests. No credentials, no network |
| `scripts/` | Helpers, including `fizzy_sync.py` |
| `docs/agents/` | Tracker, triage-label and domain-doc conventions for the agent skills |
| `.agents/behaviors/` | Project-specific behavior specs (see its README) |
| root `*.md` | Living docs: `checkpoint.md`, `tasks.md`, `lessons.md`, `architecture.md` |

## Living docs

Read in order at session start: `checkpoint.md`, `tasks.md`, `lessons.md`, `architecture.md`.
At session end, overwrite `checkpoint.md`, move finished items to Done in `tasks.md`, and append
surprises to `lessons.md` (newest on top).

## Working workflow

- **Always commit early and often, and always use jj and Worktrunk.** Commit each coherent step
  as soon as `just check` passes, rather than batching a session into one commit. Use jj in the
  primary worktree (`jj describe`, `jj commit`, `jj git push`) and Worktrunk for every other
  branch. jj does not run Git hooks, so check the subject against the format below before each
  jj commit. jj signs with the same SSH key as Git through repo-local `signing.*` config.
- Worktrunk owns child worktrees and integration: `wt switch --create <branch>`, `wt list`,
  `wt merge`. The pre-merge hook in `.config/wt.toml` runs `just check`.
- Jujutsu is colocated only in the primary worktree (`jj git init --colocate` there). Child
  worktrees use Worktrunk and Git. Never add a second `.jj` store inside a worktree.
- Commits follow the committing-work skill: `type(scope): imperative` subject, header 50
  characters or fewer, type one of feat|fix|docs|style|refactor|perf|test|chore. The repo's
  commit-msg hook enforces this. Issue work puts `Refs: #N` as the first body line. Problem/
  Solution body, signed. Never `--no-verify`.
- Python lives in the out-of-source venv `~/.virtualenvs/comet-explore`, which `.envrc` sets. Use
  `uv add` for dependencies and `uv run` to run things. Never `pip install` outside the venv.
- Never use Homebrew on this machine. Install tools with nix, uv, npm, pipx, or a reviewed
  official installer.

## Constraints

- **If the repo is public:** no hosts, workspace or account IDs, emails, tokens, or keys in
  tracked files. Secrets and per-developer settings go in `.env.local` and `.envrc.local`, which
  are gitignored. `.env.example` lists names only.
- `.envrc` is committed. Do not add a `.env*` glob to `.gitignore`, because it would also ignore
  `.envrc` and `.env.example`. Ignore `.env.local` and `.envrc.local` by name.
- Tests run with no credentials. Anything that reaches a service goes behind a seam a test can
  replace.
- Line length 100, enforced by ruff. Run `just fmt` rather than reformatting by hand.

## Agent skills

### Issue tracker

GitHub Issues on `cchalc/comet-explore` is canonical. An optional one-way Fizzy board mirrors
issues as cards. See `docs/agents/issue-tracker.md`.

### Triage labels

The five canonical triage roles map to same-named labels, plus the `wayfinder:*` labels.
See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: one `CONTEXT.md` and `docs/adr/` at the root, created lazily. See
`docs/agents/domain.md`.

Skills from the `mattpocock-skills` plugin read these files. The user types `/to-spec` and
`/wayfinder` (namespaced as `mattpocock-skills:`), because the agent cannot invoke them.
Research is `/mattpocock-skills:research`, because the bare name collides with `deep-research`.
