# Checkpoint

**Last session:** 2026-12-03. Published the spec issue "Spec: Comet 1.2 vs Databricks execution
exploration" (#3, `ready-for-agent`) and charted the wayfinder map "Map: Comet 1.2 vs Databricks
exploration" (#4) with 20 child tickets (#5 to #24), wired as GitHub sub-issues with native
blocking edges. Added `CONTEXT.md`, moved ADR-0001 to `docs/adr/`, and added the "commit early
and often with jj and Worktrunk" rule to AGENTS.md. Research tickets R1 to R4 were started in
Worktrunk worktrees on `research/*` branches.

**Current state:** work is on `cchalc/exploration-plan` (PR #2, stacked on PR #1). The map is an
execution map: the destination is a Part 2 draft ready for the owner's publication decision.
The frontier is R1 to R4 (claimed, research running) and WS0.2. Cloud tickets are HITL with an
explicit `PROFILE`.

**Next action (resume point):** read the R1 to R4 resolution comments. Run the R1 `curl` checks
(Maven Central is blocked from the agent sandbox). Then append the four gists to the map's
Decisions so far and take WS0.2 with `/mattpocock-skills:wayfinder` on the map.

**Blockers and flags:**

- R1 cannot close from the agent sandbox. The owner runs the `curl` lines posted on the ticket.
- jj runs no Git hooks. Check commit subjects by hand (`python3 .git/hooks/commit-msg.py <file>`).
  jj signs through repo-local `signing.*` config (SSH, same key as Git).
- CI workflow deferred. The cchalc token lacks the `workflow` scope.
- No license chosen yet.
- `.isaac/` is untracked and is never committed.
