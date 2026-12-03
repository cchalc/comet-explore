# Exploration plan: Comet 1.2 next to Databricks execution

Status: seed plan, proposed. Last updated 2026-12-02. This is the input to `/mattpocock-skills:to-spec`
(the spec issue) and `/mattpocock-skills:wayfinder` (the map of workstreams and tickets). Nothing in
this document is a GitHub issue yet.

The author works at Databricks. Every published artifact from this repo carries that disclosure.
Every source cited here is public. No non-public material was used to write this plan.

## Summary

- The question is how Apache DataFusion Comet 1.2 compares with Databricks execution (Photon on
  classic compute, DBR without Photon, serverless) for UDF paths, Iceberg, fallback, deployment
  constraints, correctness, and time and cost per run.
- The comparison is a **platform-bundle** comparison first. Apache Spark plus Comet on
  self-managed infrastructure is set against Databricks with Photon. It becomes a same-platform
  engine swap only on classic compute, and only if experiment E2 shows Comet can load there.
  Serverless is excluded by documented policy.
- The pin is Spark 4.1.3, Scala 2.13, Comet `comet-spark-spark4.1_2.13-1.2.0`, Java 17. Spark 4.0.4
  is the fallback if no Iceberg runtime exists for Spark 4.1 (open question R1). Details are in
  [ADR-0001](../decisions/0001-spark-pin.md).
- Ten experiments (E1 to E10). E2 is the hinge: whether Comet runs on Databricks at all. E5 is the
  only timing run, it runs last, and it is gated on publication terms (R4) and on correctness (E4).
- Four research tickets (R1 to R4) block the parts of the build that depend on version and
  platform facts. Everything else follows from them.

## Question and scope

- **Question:** how does Comet 1.2 compare with Databricks execution across UDF execution paths,
  Iceberg read and write, shuffle, fallback and ANSI compatibility, deployment constraints, and
  measured time and cost?
- **In scope:** Comet 1.2.x on Apache Spark 4.1 (and an optional 4.2.0 leg); Databricks Runtime 18
  LTS (Spark 4.1.0) on classic compute; Databricks serverless; Photon.
- **Out of scope:** Velox, Gluten and GPU engines, except where a source compares them directly
  with Comet; production recommendations; any claim about a workload we did not run.
- **Not claimed:** that Comet is supported on Databricks. The Comet project says it is built and
  tested against open-source Apache Spark only. Every Databricks-side Comet run is labelled
  "unsupported experiment" in its output.

## Research findings that drive the design

Each finding names the design consequence it sets. Sources are public URLs.

| # | Finding | Design consequence | Source |
| :-- | :-- | :-- | :-- |
| F1 | Comet 1.2.0 lists Spark 3.4.3, 3.5.9, 4.0.4, 4.1.3 (Java 17 or 21, Scala 2.13) and 4.2.0 (Java 17, Scala 2.13). The install example is `comet-spark-spark4.1_2.13-1.2.0.jar`. | The pin is a 4.1 line. Java 17 is listed for every 1.2.0 line. | [Comet 1.2 installation](https://datafusion.apache.org/comet/user-guide/1.2/installation.html), [1.2.0 release post](https://datafusion.apache.org/blog/output/2026/11/02/datafusion-comet-1.2.0/) |
| F2 | Comet is built and tested only against open-source Apache Spark. Closed forks can change internal APIs and cause errors such as `NoSuchMethodError`. | The local OSS baseline is the reference. Databricks legs are labelled as outside the project's support statement. | [Comet FAQ](https://datafusion.apache.org/comet/about/faq.html), [issue #414](https://github.com/apache/datafusion-comet/issues/414) |
| F3 | The only public attempt to run Comet on Databricks found is issue #190 (2024). A Spark 3.4 build on DBR 13.3 failed with `NoSuchMethodError` on `FileSourceScanExec.copy`. The fix (PR #207) was an open-source change. A keyword search found no later Databricks attempt. | E2 is a real test, not a formality. The absence of later attempts is a search result, not evidence. | [issue #190](https://github.com/apache/datafusion-comet/issues/190), [PR #207](https://github.com/apache/datafusion-comet/pull/207) |
| F4 | Databricks Runtime 18 LTS is Spark 4.1.0 with Java 21 (Zulu) and Scala 2.13.16. DBR 19 is Spark 4.3.0, outside Comet 1.2's range. The 18.1 notes say support has ended, which conflicts with the runtime index. | The pin is the nearest in-range OSS line (4.1.3). The DBR leg is a different patch level and a different JDK, and both go in the results record. The support-ended conflict is R1. | [Runtime release notes index](https://docs.databricks.com/aws/en/release-notes/runtime/), [DBR 18.0](https://docs.databricks.com/aws/en/release-notes/runtime/18.0), [DBR 18.1](https://docs.databricks.com/aws/en/release-notes/runtime/18.1), [DBR 19](https://docs.databricks.com/aws/en/release-notes/runtime/19) |
| F5 | Serverless does not allow Spark extensions, compute-scoped libraries or init scripts, and most Spark configurations. ANSI mode is on by default. | Comet cannot be loaded on serverless. Serverless is a Photon-only leg, measured as a product configuration and not hardware-matched. | [Serverless compute limitations](https://docs.databricks.com/aws/en/compute/serverless/limitations), [Spark configuration properties](https://docs.databricks.com/aws/en/spark/conf) |
| F6 | Standard access mode on DBR 19 and later blocks `spark.jars`, `spark.driver.extraClassPath`, `spark.executor.extraClassPath` and similar keys. `spark.plugins` and `spark.shuffle.manager` do not appear in the restricted text that was read. | Standard-mode E2 cannot be designed until R2 settles whether the plugin and shuffle keys are allowed. | [Standard compute limitations](https://docs.databricks.com/aws/en/compute/standard-limitations) |
| F7 | Photon runs on classic compute (opt-in), serverless and SQL warehouses. It falls back to Spark per operation and does not run UDFs. | UDF experiments measure the Spark-side UDF cost under both engines, so the UDF is not a Photon-versus-Comet contest. | [Photon acceleration](https://docs.databricks.com/aws/en/compute/photon) |
| F8 | Comet UDF paths differ by type. Scala and Java scalar UDFs run through codegen dispatch inside Comet operators. Python `mapInArrow` and `mapInPandas` are experimental (Spark 4.0 or later). Scalar Arrow UDFs need Spark 4.1 or later and a source build with a Cargo feature. The Rust UDF SDK is documented as not part of the supported API. | E7 to E9 are labelled by path. E9 requires the 4.1 pin. | [PyArrow UDFs](https://datafusion.apache.org/comet/user-guide/1.2/pyarrow-udfs.html), [Rust UDFs](https://datafusion.apache.org/comet/user-guide/1.2/rust_udfs.html), [Scala and Java UDFs](https://datafusion.apache.org/comet/user-guide/1.2/scala_java_udfs.html) |
| F9 | Comet reads Iceberg v1 to v3 natively, and native reads are on by default. v3 deletion vectors are read. Merge-on-read writes fall back. Tested catalogs are Hadoop, Hive and REST. Unity Catalog is not named on any Comet page read. | E6 tests reads of v3 deletion vectors. Writes are measured as fallback behaviour, not as a capability. | [Comet Iceberg](https://datafusion.apache.org/comet/user-guide/1.2/iceberg.html) |
| F10 | Databricks exposes Unity Catalog tables to external engines through an Iceberg REST endpoint with credential vending. Managed Iceberg v3 tables use deletion vectors by default. Client support for credential vending varies. | R3 decides whether Comet's Iceberg reader can take vended credentials. If not, E6 uses a local MinIO and REST catalog fallback. | [Access Databricks tables from Iceberg clients](https://docs.databricks.com/aws/en/external-access/iceberg/), [credential vending](https://docs.databricks.com/aws/en/external-access/credential-vending), [managed Iceberg v3](https://docs.databricks.com/aws/en/iceberg/iceberg-v3) |
| F11 | No public benchmark was found that runs Comet and Photon on the same hardware, with the same versions and documented configuration. The only Comet-versus-Photon figures come from a competitor-run suite. That suite ran Photon on a different Spark version and does not list the Comet configuration. The project's own TPC-DS page does not say who ran it. | E5 is designed as the matched run. No published ratio is taken into this plan. | [Quanton benchmarks](https://quanton.dev/benchmarks/), [Comet TPC-DS results](https://datafusion.apache.org/comet/contributor-guide/benchmark-results/tpc-ds.html), [DataFlint analysis of the Quanton run](https://medium.com/@menishmueli/onehouse-quanton-vs-spark-4-1-the-10-tb-tpc-ds-benchmark-analyzed-with-dataflint-f087e7864bdf) |
| F12 | Published Comet jars bundle native libraries for Linux amd64 and arm64 only. Apple Silicon macOS is build-from-source only. | The engine runs in a podman container. Timings from an arm64 Linux VM on a Mac are not representative of x86 cloud hardware, and E5 says so. | [Comet 1.2 installation](https://datafusion.apache.org/comet/user-guide/1.2/installation.html) |
| F13 | Open and recent correctness records include #6779 (broadcast hash join with sliced Arrow batches), #6290 (`mapInArrow` reads Python output at declared types without checking) and #6224 (`fair_unified` on a parked native acquire). The 1.2.0 release notes list ANSI arithmetic-overflow differences that are not matched. | E4 probes these classes. E5 times only queries that pass E4. | [#6779](https://github.com/apache/datafusion-comet/issues/6779), [#6290](https://github.com/apache/datafusion-comet/issues/6290), [#6224](https://github.com/apache/datafusion-comet/issues/6224), [1.2.0 release post](https://datafusion.apache.org/blog/output/2026/11/02/datafusion-comet-1.2.0/) |
| F14 | The 1.2 docs revise four claims from earlier Comet write-ups. Native Iceberg reads are on by default. "Full ANSI" needs qualifying. The UDF SDK is internal and may change, so there is no semver promise. The Hive UDF fallback claim needs its own citation. | The article and report use the 1.2 wording and cite each claim to the page that states it. | [Comet 1.2 user guide](https://datafusion.apache.org/comet/user-guide/1.2/index.html), [1.0.0 release post](https://datafusion.apache.org/blog/2026/08/07/datafusion-comet-1.0.0/), [versioning policy](https://datafusion.apache.org/comet/about/versioning_policy.html) |
| F15 | Comet's own coverage gaps on 1.2.0 include `FILTER` on window aggregates and merged subqueries in `UNION`, both of which fall back. | E3 uses these as expected fallbacks. A coverage result that shows them native would be a finding. | [1.2.0 release post](https://datafusion.apache.org/blog/output/2026/11/02/datafusion-comet-1.2.0/) |

## Version pin

| Component | Pin | Basis | Status |
| :-- | :-- | :-- | :-- |
| Apache Spark | 4.1.3 | Comet 1.2.0 supported line (F1). The scalar Arrow UDF path needs Spark 4.1 or later (F8). | Proposed |
| Scala | 2.13 | Matches the Comet artifact suffix `_2.13`. DBR 18 ships Scala 2.13.16. | Proposed |
| Comet | `org.apache.datafusion:comet-spark-spark4.1_2.13:1.2.0` | The 1.2 install page (F1). Coordinates not checked against Maven Central. | **Open: R1** |
| JDK | 17 | Listed for every 1.2.0 line, including 4.1.3 and 4.2.0 (F1). DBR 18 ships Java 21, so JDK is a recorded variable on the Databricks legs. | Proposed |
| Iceberg Spark runtime | Spark 4.1 / Scala 2.13, at a version Comet 1.2 tests (the page lists 1.5, 1.8, 1.9, 1.10, 1.11) | Examples use 1.8.1; the nested TPC-H run used 1.11.0 (F9). | **Open: R1** |
| Optional matrix leg | Spark 4.2.0, Java 17, Scala 2.13 | Comet lists 4.2.0 with documented gaps (F15). | Optional |
| Fallback | Spark 4.0.4, Java 17, Scala 2.13 | Use only if R1 finds no Iceberg runtime for 4.1. Costs E9 (Arrow UDF needs 4.1). E7 still runs (mapInArrow needs 4.0). | Fallback |

**Open question R1.** Does a public Apache Iceberg Spark runtime exist for Spark 4.1 and Scala 2.13
at a version Comet 1.2 tests? Does `comet-spark-spark4.1_2.13:1.2.0` exist on Maven Central? The
authoring environment could not reach Maven Central, so neither is verified. R1 also resolves the
DBR 18.1 support-ended conflict (F4).

## Planned repo layout

```text
engine/                 Containerfile for podman (Linux, JDK 17, Spark 4.1.3, Comet 1.2.0,
                        pinned by digest); baseline and Comet confs; compose.yaml with MinIO
                        and an Iceberg REST catalog (E6 fallback)
queries/tpch/           TPC-H-derived queries. Labelled "TPC-H-derived" in every file header
queries/tpcds/          TPC-DS-derived queries. Labelled "TPC-DS-derived"; no "TPC-DS result"
probes/correctness/     Expression, ANSI and edge-case probes with expected checksums (E4)
src/cometx/             Harness, already a package: run, plan_parse, record, checksum
udfs/rust/              Rust UDF crates (E8, OSS only). Not scaffolded yet (see tasks.md)
udfs/python/            Python UDFs for mapInArrow, pandas and UC forms (E7, E8)
databricks/             Declarative bundle. Targets: photon, classic, serverless, comet_attempt.
                        Profile comes from PROFILE, passed explicitly, no default. No host in repo.
results/                JSONL run records (schema below). Raw runs are local; summaries commit
report/                 Hand-written SVG emitters, no plotting library. Reads results/ only
snippets/               Article code. Each file is executed by `just snippets` before publication
                        and kept to 70 columns or fewer
docs/decisions/         ADRs (ADR-0001 is the Spark pin)
docs/plan/              This plan and its index
```

Rules that follow from the layout:

- No hostnames, workspace IDs, profile names or tokens in tracked files. Per-run settings go in
  `.env.local` or the shell environment.
- `queries/` carries the TPC derivation label in every file. Publication naming waits for R4.
- `results/` holds committed summaries and gitignored raw logs, so a reader can check the numbers
  without a cluster.
- The Databricks bundle is the only place that touches a workspace. The offline gate (`just check`)
  never does.

## Experiments

| ID | Question | Setup | Measured | Article snippet | Value | Cost and risk |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- |
| E1 | Does the pinned jar load, and what do Comet explain markers look like? | Podman container, OSS Spark 4.1.3, Comet 1.2.0, a 1M-row Parquet table | Plan node counts, Comet markers in `explain`, row count | `snippets/e1_hello.py` | High | Low. Marker text may change between versions |
| E2 | Can Comet load and run on DBR classic dedicated, DBR standard and serverless? **Labelled unsupported experiment.** | `comet_attempt` target. Same jar and confs as E1. Short auto-termination. Standard mode waits on R2. Serverless expected to refuse the plugin (F5) | Load outcome, first-query result, exception class and message | Error text only, captured from the run in `results/E2/` | High. The hinge | Medium. Cluster minutes. Unsupported library on Databricks may conflict with terms or policy |
| E3 | What share of plan nodes runs natively, per query? | SF1, every query in `queries/`, Comet local. Photon explain output where readable | Native and total node counts per query; fallback reasons | `snippets/e3_coverage.py` | High | Photon explain labels not established, so coverage is not node-comparable across engines |
| E4 | Where do results differ from Spark JVM? | `probes/correctness`, ANSI on and off. Decimal, overflow, nulls, timestamps, sliced batches, `mapInArrow` types | Checksum match per probe; error class | `snippets/e4_probes.py` | High. Gates E5 | Low. Some probes reproduce open issues on purpose |
| E5 | Wall time and cost per run: Comet on Linux x86 VMs versus Photon on DBR classic, same instance type | Same instance type both sides. Fixed confs published for both. SF set at the E5 go/no-go ticket (SF10 floor). One warm-up, three timed runs. Only queries that pass E4 | Median and range of `wall_ms`; `$/run` from list price times hours | Table and one chart in Part 2 | High | High. Publication terms (R4). Serverless is not hardware-matched. Budget cap (see Risks) |
| E6 | Can Comet read a v3 table with deletion vectors written by another engine? | Table written by Databricks managed Iceberg v3 (REST catalog, vended credentials) with DV deletes, read by Comet through the REST catalog. Fallback: MinIO plus a REST fixture, with the table written by Spark 4.1 and the Iceberg writer | Row count and checksum against expected; fallback reasons in plan | `snippets/e6_iceberg.py` | Medium | Medium. Vending client support varies (R3). Comet MoR writes fall back (F9) |
| E7 | What does a Python UDF cost on each path? | Same function and data. Comet `mapInArrow` (experimental flag) on OSS. Arrow-optimized and pandas UDFs on DBR classic and serverless | `wall_ms`, rows, fallback for the UDF operator, checksum | `snippets/e7_python.py` | Medium | Experimental flag. #6290 type-check risk. UDF runs in Spark on both engines (F7) |
| E8 | Per-row cost of one expression across UDF forms | One expression (a string parse). Rust on OSS only. UC Python, Scala and built-in on DBR | ns per row; fallback per form | `snippets/e8_udf_forms.py` | Medium | Rust SDK is not a supported API and cannot run on Databricks (F2, F8). Internal SDK may change |
| E9 | Does a native scalar `@arrow_udf` run after a source build? | Spark 4.1 Linux container, Cargo feature, one function | Build pass or fail; result check; build time | Only if it runs | Nice to have | Needs 4.1. Drops out under the 4.0.4 fallback |
| E10 | How far do memory, shuffle, batch and concurrency confs move E5 results? | Grid of three or four confs on two or three E5 queries, OSS only, same VM | `wall_ms` per conf | `snippets/e10_tuning.py` | Nice to have | Budget. Only after the E5 baseline exists |

### Results record schema

Each run appends one JSON line to `results/<experiment>/runs.jsonl`.

| Field | Type | Notes |
| :-- | :-- | :-- |
| `run_id` | string | UUID for one invocation |
| `ts` | string | ISO 8601, UTC |
| `git_rev` | string | Commit of this repo when the run started |
| `experiment` | string | `E1` to `E10` |
| `engine` | string | `spark-jvm`, `spark-comet`, `photon`, `comet-on-dbr` |
| `spark_version` | string | Exact Spark version reported at runtime |
| `comet_version` | string or null | Null when Comet is not loaded |
| `dbr_version` | string or null | Set on Databricks legs only |
| `config_hash` | string | Hash of the sorted, non-secret confs |
| `confs_json` | object | Non-secret confs only. Keys matching secret patterns are dropped and counted |
| `host` | object | Instance type, vCPU, memory, OS, arch, JDK. Never a hostname or IP |
| `suite` | string | `tpch`, `tpcds`, `probes`, `udf`, `iceberg` |
| `sf` | number or null | Scale factor |
| `query_id` | string | Query or probe name |
| `iteration` | integer | 0 for warm-up |
| `warm` | boolean | True after warm-up |
| `wall_ms` | number or null | Null on error |
| `rows` | integer or null | Row count returned |
| `result_checksum` | string or null | Order-independent checksum of the result |
| `plan_nodes_total` | integer or null | From plan parse |
| `plan_nodes_native` | integer or null | Comet-native nodes; null for Photon until labels are known |
| `fallback_reasons` | array of strings | Verbatim from explain, trimmed |
| `error_class` | string or null | Exception class |
| `error_msg` | string or null | Truncated to 500 characters, with secrets filtered |
| `price_usd_per_h` | number or null | List price used for `$/run`, with its source URL in `notes` |
| `notes` | string | Free text. Labels such as "unsupported experiment" go here |

## Workstreams and tickets

Tickets are proposed here. They become GitHub issues when the user runs `/mattpocock-skills:to-spec`
and `/mattpocock-skills:wayfinder`. Each ticket carries its wayfinder label: `research`,
`prototype`, `grilling` or `task`.

| WS | Ticket | Label | Summary | Blocked by |
| :-- | :-- | :-- | :-- | :-- |
| WS0 | WS0.1 Seed plan and ADR-0001 | task | This document, the ADR, the index and the checkpoint | none |
| WS0 | WS0.2 Directory skeleton and recipes | task | Empty layout from the plan. `just` recipes for `snippets`, `report` and `db-run`, with no pins beyond the ADR | WS0.1 |
| WS1 | R1 Version pin | research | Comet coordinates on Maven Central. Iceberg Spark 4.1 runtime. DBR 18.1 support-ended conflict | none |
| WS1 | R2 Comet on DBR | research | Public record since #190. Standard-mode status of `spark.plugins` and `spark.shuffle.manager`. Serverless plugin path | none |
| WS1 | R3 Unity Catalog Iceberg REST | research | Credential vending. Which clients accept vended credentials. Whether Comet's Iceberg reader can take them. v3 deletion vectors through the REST path | none |
| WS1 | R4 Publication terms | research | TPC fair-use naming for "TPC-DS-derived". Terms that govern publishing measured results on a Databricks product. Disclosure wording | none |
| WS2 | WS2.1 Engine image | prototype | Containerfile: Linux, JDK 17, Spark 4.1.3, Comet 1.2.0, digest-pinned | R1 |
| WS2 | WS2.2 E1 hello Comet | prototype | Runs E1 and reads the explain markers | WS2.1 |
| WS2 | WS2.3 Iceberg fallback stack | task | `engine/compose.yaml` with MinIO and a REST catalog | R3 |
| WS3 | WS3.1 Vendored queries | task | `queries/tpch` and `queries/tpcds` with derivation labels and licence notes | R4 |
| WS3 | WS3.2 Data and harness | task | SF1 data generation. `cometx` run, plan_parse, record, checksum | WS2.1 |
| WS3 | WS3.3 Record schema | task | JSONL writer and checksum, with offline tests | WS0.2 |
| WS4 | WS4.1 Bundle | task | `databricks/` targets `photon`, `classic`, `serverless`, `comet_attempt`. `PROFILE` required, no default | R2 for `comet_attempt` only |
| WS4 | WS4.2 Run wrapper | task | `just db-run TARGET` requires `PROFILE=` explicitly | WS4.1 |
| WS5 | E2 hinge attempt | prototype | Runs E2 on each Databricks compute mode, unsupported and labelled | R2, WS4.2 |
| WS5 | E3 coverage audit | task | SF1 native-node audit | WS3.2, WS2.2 |
| WS5 | E4 correctness probes | task | Probe suite, ANSI on and off | WS3.2 |
| WS5 | E6 Iceberg v3 | prototype | DV read across engines | R3, WS2.3, WS4.2 |
| WS5 | E7 and E8 UDF paths | prototype | Python, Rust, Scala and UC forms | WS2.2, WS4.2 |
| WS5 | E9 Arrow scalar build | task | Nice to have | R1 |
| WS5 | E5 go or no-go | grilling | Decides scale factor, publication terms and which comparison E5 reports | R4, E3, E4, E2 |
| WS5 | E5 matched timing | task | Timed run, last | E5 go or no-go, E4 |
| WS5 | E10 tuning | task | Nice to have | E5 matched timing |
| WS6 | WS6.1 Report | task | SVG emitters that read `results/` only | E5 matched timing, E6, E7, E8 |
| WS6 | WS6.2 Snippet execution | task | `just snippets` runs every snippet, at most 70 columns | E3, E4 |
| WS7 | WS7.1 Part 2 draft | task | Draft from results rows. Each claim maps to a result row and a public source | WS6.1, WS6.2 |
| WS7 | WS7.2 Claim review | grilling | Stress-tests wording and the disclosure before publication | WS7.1 |

WS7 publication needs approval at the time. It is not a ticket that closes on its own.

The first frontier is R1, R2, R3 and R4, plus WS0.1 and WS0.2. R1 and R2 are the two that block
builds.

## Risks

| Risk | Effect | Mitigation |
| :-- | :-- | :-- |
| Publication terms (R4) | A result could be unpublishable, or need a naming change | E5 is gated on R4. TPC-derived naming until R4 clears. Publish only after the E5 go or no-go |
| Affiliation | Readers may read the comparison as a vendor's claim | Disclosure in every artifact. Databricks figures carry platform and runtime version. Sources are public |
| Arm64-in-VM timing | Local timings from a Mac VM mislead | Local runs are correctness and coverage only. Timings come from x86 cloud VMs in E5 |
| Serverless not hardware-matched | Serverless timings cannot match Comet's hardware | Serverless is reported as a product configuration, labelled as such, with no hardware-matched claim |
| ABI churn | Comet's UDF SDK is internal. Spark patch levels move. A new DBR changes the plugin surface | Pin by digest. Record `spark_version` and `dbr_version` on every row. Label Rust results as SDK-dependent |
| Iceberg interop | Vended credentials may not work with Comet. Writes fall back | R3 first. Local MinIO and REST fallback. Report reads and writes separately |
| Patch-level mismatch | DBR 18 is Spark 4.1.0 and JDK 21. The pin is 4.1.3 and JDK 17 | Recorded as variables. Stated in the article. No claim that the two legs are identical runtimes |
| Cost budget | Overspend on clusters | Target total of about $100 to $150, with auto-termination on every cluster, a per-experiment cap, and a stop if a cap is hit |
| Fairness | Competitor-run suites tune in favour of their publisher. Comet can be under-tuned | Both sides' confs are published. E10 measures sensitivity. Same queries, same SF, same instance type. Only queries that pass E4 are timed |
| Secrets and hosts | Leaking a workspace host or profile into a public repo | `PROFILE` passed explicitly with no default. No host in tracked files. Settings in `.env.local` and `.envrc.local`, both gitignored. The results schema drops secret-like confs and hostnames |
| Unsupported on Databricks | E2 may be read as "Comet works on Databricks" | Every Databricks-side Comet output is labelled "unsupported experiment". The article says so in the first paragraph |

## Open questions

- **R1.** Iceberg Spark 4.1 runtime and Comet coordinates on Maven Central. DBR 18.1 support status.
- **R2.** Are `spark.plugins` and `spark.shuffle.manager` allowed in standard access mode on DBR 19
  and later? The restricted-key text read so far does not name them. The custom shuffle manager on
  DBR is unsearched (G4 in the ground-condition probe).
- **R3.** Can Comet's Iceberg reader take Unity Catalog vended credentials? Comet's pages name
  Hadoop, Hive and REST catalogs and do not name Unity Catalog.
- **R4.** Which terms govern publishing measured results on a Databricks product? What naming does
  TPC's fair-use policy require for a derived workload?
- **Plan ownership.** If Photon and Comet are both enabled, which engine owns the plan? This is
  unmeasured and has no public source (G5).
- **Photon explain labels.** Not established publicly. Without them, E3 cannot compare coverage
  node for node.
- **Serverless Python per environment version.** Not extracted from the docs read.
- **Photon ANSI divergences.** No public list was found, so E4 cannot compare Photon to Spark on
  ANSI edge cases from documentation alone.
- **Comet 1.3 drift.** The latest docs describe 1.3.0-SNAPSHOT. Any claim taken from them is
  labelled as drift.
