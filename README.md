# comet-explore

Hands-on exploration of Apache DataFusion Comet 1.2 vs Databricks execution: UDFs, Iceberg, fallback, benchmarks.

## Install

```sh
direnv allow && just setup
```

## Usage

Run `just --list` for the recipes. `just check` runs the full gate: formatting, lint, types,
the public-lock guard, and the offline tests.

The seed exploration plan and its index are in `docs/plan/`. The harness is still a skeleton.

## Contributing

Read [AGENTS.md](AGENTS.md) first. It is the canonical guide for people and agents. Work is
tracked as GitHub issues, see [docs/agents/issue-tracker.md](docs/agents/issue-tracker.md).

## License

TBD. No license has been chosen yet.
