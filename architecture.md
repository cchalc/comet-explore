# Architecture

Records why the repo is shaped this way, one section per decision.

## Python harness first; Rust UDF crates later

The benchmark and comparison harness is Python 3.12 managed by uv, with an out-of-source venv
(`~/.virtualenvs/comet-explore`). Rust UDF crates will live under `udfs/rust` when that work
starts. They are not scaffolded now.
