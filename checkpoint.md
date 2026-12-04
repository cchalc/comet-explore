# Checkpoint

**Last session:** 2026-12-03. Published the spec issue "Spec: Comet 1.2 vs Databricks execution
exploration" (#3, `ready-for-agent`) and charted the wayfinder map "Map: Comet 1.2 vs Databricks
exploration" (#4) with 20 child tickets (#5 to #24), wired as GitHub sub-issues with native
blocking edges. Added `CONTEXT.md`, moved ADR-0001 to `docs/adr/`, and added the "commit early
and often with jj and Worktrunk" rule to AGENTS.md. R2, R3 and R4 were resolved and closed, with
findings under `docs/research/` on their `research/*` branches. R1 posted findings and stays open
until the owner runs its Maven Central checks. A new grilling ticket, WS3.0 (#25), came out of R4.

**Current state:** work is on `cchalc/exploration-plan` (PR #2, stacked on PR #1). The map is an
execution map: the destination is a Part 2 draft ready for the owner's publication decision.
The frontier is WS0.2 (AFK) and WS3.0 (HITL grilling). R1 waits on the owner. Cloud tickets are HITL with an
explicit `PROFILE`.

**Next action (resume point):** the owner runs the R1 `curl` lines (on the R1 ticket). If they
pass, move ADR-0001 to Accepted with Iceberg 1.11.0, close R1 and add its gist to the map. Then
run `/mattpocock-skills:wayfinder` on the map to take WS0.2, or WS3.0 with the owner.

**Blockers and flags:**

- R1 cannot close from the agent sandbox. The owner runs the `curl` lines posted on the ticket.
- jj runs no Git hooks. Check commit subjects by hand (`python3 .git/hooks/commit-msg.py <file>`).
  jj signs through repo-local `signing.*` config (SSH, same key as Git).
- CI workflow deferred. The cchalc token lacks the `workflow` scope.
- No license chosen yet.
- `.isaac/` is untracked and is never committed.
- Local research worktrees (`comet-explore.research-*`) still exist. Their branches are pushed,
  and ticket comments link to them, so keep the remote branches.
