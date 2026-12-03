# Lessons

Append-only, newest on top. Format: `### YYYY-MM-DD — title`, then What / Why it matters / Tags.

### 2026-12-02 — ADR path conflicts with domain doc; Maven Central unreachable

What: the seed plan asked for `docs/decisions/0001-spark-pin.md`, but `docs/agents/domain.md`
says ADRs live in `docs/adr/`. The authoring sandbox also could not reach Maven Central, so the
Comet and Iceberg coordinates stayed unverified.
Why it matters: domain-doc skills read `docs/adr/` and will miss the ADR until the path is
reconciled. R1 cannot close from this sandbox, so verify coordinates from a machine with network.
Tags: docs, adr, network, R1