# Tasks

Rolling work list. Updated each session.

## In Progress

- [ ] R1 version pin: findings posted; waiting on the owner's Maven Central `curl` checks (Maven Central coordinates; Iceberg Spark 4.1 runtime)
- [ ] Stacked PR for the seed plan and ADR-0001 (`cchalc/exploration-plan` on `cchalc/project-setup`)

## Next

Work comes from the map "Map: Comet 1.2 vs Databricks exploration" (#4). This list mirrors it.

- [ ] Run the R1 Maven Central `curl` checks posted on the ticket, then accept ADR-0001 with Iceberg 1.11.0
- [ ] WS3.0 grilling: TPC query text in a public repo, naming and disclaimer (blocks WS3.1)
- [ ] WS0.2 directory skeleton and recipes (`snippets`, `report`, `db-run`)
- [ ] WS2.1 engine Containerfile, digest-pinned (after R1)
- [ ] WS3.2 SF1 data generation and harness skeleton (`cometx` run, plan_parse, record, checksum)
- [ ] WS4.1 Databricks bundle with targets photon, classic, serverless, comet_attempt (`PROFILE` required)
- [ ] WS5 experiments E1 to E10, in the order the plan sets (E5 last, gated on R4 and E4)
- [ ] WS6 report (SVG emitters from `results/`) and snippet execution
- [ ] WS7 Part 2 draft (publication needs separate approval)
- [ ] Choose a license (SETUP: none chosen yet)
- [ ] Add CI workflow after `gh auth refresh -s workflow --user cchalc`

## Backlog

- [ ] Rust UDF crates under `udfs/rust` (not scaffolded yet)
- [ ] Spark 4.2.0 optional matrix leg
- [ ] E9 scalar Arrow UDF source build (nice to have)
- [ ] E10 tuning sensitivity (nice to have)

## Done (recent)

- [x] R2, R3, R4 research resolved and closed; gists on the map (2026-12-03)
- [x] Map "Map: Comet 1.2 vs Databricks exploration" (#4) with 20 tickets and blocking edges (2026-12-03)
- [x] Spec issue (#3, `ready-for-agent`) (2026-12-03)
- [x] `CONTEXT.md` glossary; ADR-0001 moved to `docs/adr/`; AGENTS.md commit rule (2026-12-03)
- [x] Seed exploration plan, ADR-0001 (Spark pin, proposed), plan index (2026-12-02)
- [x] Bootstrap repo: dev standards, uv env, python-uv layout, GitHub tracker contract (2026-12-02)
