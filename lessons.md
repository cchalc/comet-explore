# Lessons

Append-only, newest on top. Format: `### YYYY-MM-DD — title`, then What / Why it matters / Tags.

### 2026-12-03 — jj skips Git hooks and had no signing backend

What: in the colocated primary worktree, jj had `signing.backend = none` while Git signs with an
SSH key, and jj never runs `core.hooksPath` hooks (commit-msg, gitleaks pre-commit). Maven Central
is also blocked for WebFetch, not only for curl.
Why it matters: jj commits would be unsigned and unchecked. Repo-local jj config now signs with
the Git SSH key, and subjects are checked by hand with `.git/hooks/commit-msg.py`. Artifact checks
go to the owner.
Tags: jj, signing, hooks, network, R1

### 2026-12-02 — ADR path conflicts with domain doc; Maven Central unreachable

What: the seed plan asked for `docs/decisions/0001-spark-pin.md`, but `docs/agents/domain.md`
says ADRs live in `docs/adr/`. The authoring sandbox also could not reach Maven Central, so the
Comet and Iceberg coordinates stayed unverified.
Why it matters: domain-doc skills read `docs/adr/` and will miss the ADR until the path is
reconciled. R1 cannot close from this sandbox, so verify coordinates from a machine with network.
Tags: docs, adr, network, R1