# Checkpoint

**Last session:** 2026-12-02. Wrote the seed exploration plan (`docs/plan/exploration-plan.md`),
ADR-0001 (Spark pin, proposed, pending R1), and the plan index. Work is on the stacked branch
`cchalc/exploration-plan`, based on `cchalc/project-setup` (PR #1, unmerged).

**Current state:** the plan has the research findings with public sources, the pin, the layout,
E1 to E10, the results schema, WS0 to WS7 with proposed tickets and blocking edges, risks, and open
questions. No GitHub issues exist yet for the plan. `just check` was green before the docs commit.

**Next action (resume point):** the user runs `/mattpocock-skills:to-spec` on the seed plan, then
`/mattpocock-skills:wayfinder` to chart WS0 to WS7. After that the frontier is R1 to R4 and
WS0.2.

**Blockers and flags:**

- R1 is open. The authoring environment could not reach Maven Central, so the Comet 1.2.0 Spark
  4.1 coordinates and an Iceberg Spark 4.1 runtime are unverified.
- ADR location conflict. `docs/agents/domain.md` says ADRs live in `docs/adr/`, but the plan puts
  ADR-0001 in `docs/decisions/` as requested. The domain-doc skills read `docs/adr/`, so one of the
  two must change before those skills can find this ADR.
- CI workflow deferred. The cchalc token lacks the `workflow` scope.
- No license chosen yet.
