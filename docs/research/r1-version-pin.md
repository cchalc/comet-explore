# R1: Verify the version pin artifacts

Ticket: [#5](https://github.com/cchalc/comet-explore/issues/5). Decision record: [ADR-0001](../adr/0001-spark-pin.md).
Research date: 2026-12-03. Sandbox: Maven Central (repo1.maven.org) is unreachable, so Maven
existence is inferred from public docs and search snippets, not from a direct fetch.

## Answers

| # | Question | Answer | Evidence grade |
| :-- | :-- | :-- | :-- |
| 1 | `comet-spark-spark4.1_2.13:1.2.0` on Maven Central? | Published as documented. Maven Central presence **inferred**, not fetched. | Docs verified; Central inferred; curl needed |
| 2 | Iceberg Spark 4.1 / Scala 2.13 runtime at a Comet-tested version? | **Only 1.11.0** (and 1.12.0, outside the tested list). 1.5, 1.8, 1.9 and 1.10 have no 4.1 runtime. | Iceberg docs verified; Central presence inferred; curl needed |
| 3 | Is DBR 18 LTS still supported? | **Yes.** 18 LTS support runs to June 10, 2029. The 18.1 "ended" notice applies to the 18.1 point release, not the 18 LTS line. | Verified (Databricks docs) |

Recommendation for ADR-0001: the evidence supports pinning Iceberg **1.11.0**. The Spark 4.0.4
fallback is **not** triggered, provided the owner's curl checks in the last section pass. The ADR
should not move to Accepted until those checks succeed.

## 1. Comet 1.2.0 artifact

Verified (docs):

- Comet 1.2.0 lists the Spark 4.1 line as `Spark 4.1.3 | 17/21 | 2.13`. Source:
  [Comet 1.2 installation guide](https://datafusion.apache.org/comet/user-guide/1.2/installation.html),
  table "Supported Spark versions".
- The same page lists the jar filename `comet-spark-spark4.1_2.13-1.2.0.jar` under "Using a Published
  JAR File" and the `COMET_JAR` example `spark/target/comet-spark-spark4.1_2.13-1.2.0.jar`.
- Release announcement: `Posted on: Mon 02 November 2026 by pmc` and "Spark 4.1.3 with Java 17/21
  and Scala 2.13". Source:
  [Comet 1.2.0 blog](https://datafusion.apache.org/blog/2026/11/02/datafusion-comet-1.2.0/).
- GitHub release 1.2.0 (author andygrove, "03 Nov 00:54") lists the build change
  "build: stop publishing comet-common, the parent pom and comet-spark-integration" (#6888), which
  implies the Spark-specific artifacts are still published. Source:
  [Comet 1.2.0 release](https://github.com/apache/datafusion-comet/releases/tag/1.2.0).

Inferred:

- Maven Central presence. A search result gave the Maven coordinate
  `org.apache.datafusion:comet-spark-spark4.1_2.13:1.2.0` and pointed to
  `central.sonatype.com/artifact/org.apache.datafusion/comet-spark-spark4.1_2.13`. Fetching that
  page returned no version list. mvnrepository.com and search.maven.org returned HTTP 403. The Google
  Maven mirror failed. No page I could render showed the version.

Unverified: whether the `.pom` and `.jar` are actually downloadable from Central. Only the owner's
curl can confirm this.

## 2. Iceberg Spark 4.1 runtime and the tested versions

Comet's tested versions (verified, two independent fetches):

- [Comet 1.2.0 Iceberg guide (source)](https://raw.githubusercontent.com/apache/datafusion-comet/1.2.0/docs/source/user-guide/latest/iceberg.md):
  "...but Comet has been tested with Iceberg 1.5, 1.8, 1.9, 1.10, and 1.11."
- The published guide at [datafusion.apache.org/comet/user-guide/1.2/iceberg.html](https://datafusion.apache.org/comet/user-guide/1.2/iceberg.html)
  says the same. Its `--packages` example uses `iceberg-spark-runtime-3.5_2.12:1.8.1`, which is a 3.5
  example, not the 4.1 pin.
- Comet's `dev/diffs` at tag 1.2.0 contains `3.4.3.diff`, `3.5.9.diff`, `4.0.4.diff`, `4.1.3.diff`,
  `4.2.0.diff`, and an `iceberg/` directory. The listing did not show its contents.
  Source: [dev/diffs at 1.2.0](https://github.com/apache/datafusion-comet/tree/1.2.0/dev/diffs).

Iceberg Spark 4.1 availability (verified, primary source):

- Iceberg's multi-engine table, `site/docs/multi-engine-support.md` on `main`, gives the row
  `| 4.1 | Maintained | 1.11.0 | {{ icebergVersion }} |` with the jar
  `iceberg-spark-runtime-4.1_2.13`. The 4.0 row reads `| 4.0 | Maintained | 1.10.0 |`. Source:
  [raw multi-engine-support.md](https://raw.githubusercontent.com/apache/iceberg/main/site/docs/multi-engine-support.md).
- Iceberg 1.11.0 release, dated May 19, 2026: "Support Spark 4.1 ([#14155](https://github.com/apache/iceberg/pull/14155))"
  and "Added Spark 4.1 support". Source:
  [Iceberg releases](https://iceberg.apache.org/releases/). The release blog says "New support added
  for Spark 4.1 (4.1.1) and Flink 2.1 (2.1.0)" and "Java 17 is now the minimum required version".
  Source: [Iceberg 1.11.0 blog](https://iceberg.apache.org/blog/apache-iceberg-1.11.0-release/).
- Iceberg 1.10.0 (released September 11, 2025) lists only Spark 4.0 support, with no Spark 4.1 entry.
  Source: [Iceberg releases](https://iceberg.apache.org/releases/).
- Iceberg 1.12.0 (released September 29, 2026) ships a "1.12.0 Spark 4.1_with Scala 2.13 runtime
  Jar" in its downloads list. Source: [Iceberg releases](https://iceberg.apache.org/releases/).

Mapping to Comet's tested list:

| Iceberg | Spark 4.1 / 2.13 runtime | Comet 1.2 tests it |
| :-- | :-- | :-- |
| 1.5 | No (4.1 starts at 1.11.0) | Yes |
| 1.8 | No | Yes |
| 1.9 | No | Yes |
| 1.10 | No (4.0 only) | Yes |
| **1.11** | **Yes, initial 4.1 support** | **Yes** |

So the only in-range match is `org.apache.iceberg:iceberg-spark-runtime-4.1_2.13:1.11.0`. The
Spark 4.0.4 fallback applies only if this artifact is missing from Central. It is not missing per
the sources above.

Inferred: Maven Central presence of `iceberg-spark-runtime-4.1_2.13:1.11.0`. A search snippet
pointed to `central.sonatype.com/artifact/org.apache.iceberg/iceberg-spark-runtime-4.1_2.13/versions`,
but that page did not render a version list in the sandbox. Iceberg's own release page is the
primary evidence for the artifact's existence.

Caveat: the Iceberg 1.11.0 runtime targets Spark 4.1.1, while the pin is Spark 4.1.3. Both are
4.1.x, but this patch-level gap is not tested in any source I read. Record it as a risk in the
ADR, the same way the DBR 4.1.0 gap is recorded.

## 3. DBR 18 LTS support

Verified (Databricks docs):

- DBR runtime index, supported-versions table: `18 LTS | Databricks Runtime 18 LTS | 4.1.0 | June 10, 2026 | June 10, 2029`.
  `17.3 LTS | ... | 4.0.0 | Oct 22, 2025 | Oct 22, 2028`. `19 | Databricks Runtime 19 | 4.3.0 | July 23, 2026 | Determined at LTS transition`.
  Source: [DBR runtime index](https://docs.databricks.com/aws/en/release-notes/runtime/).
- DBR 18 LTS notes: "This page contains unified release notes for Databricks Runtime 18 LTS, powered
  by Apache Spark 4.1.0." Also "Java: Zulu21.42+19-CA" and "Scala: 2.13.16". The page states the
  release transitioned "from GA to LTS on July 23, 2026, when Databricks Runtime 19 became generally
  available" and defines LTS as "long-term support, three years of stability and security fixes."
  Source: [DBR 18 LTS notes](https://docs.databricks.com/aws/en/release-notes/runtime/18).
- DBR 18.1 notes: "Support for this Databricks Runtime version has ended." and "Databricks Runtime 18.1
  includes Apache Spark 4.1.0." and "Databricks released this version in March 2026."
  Source: [DBR 18.1 notes](https://docs.databricks.com/aws/en/release-notes/runtime/18.1).
- DBR 18.0 notes: "Support for this Databricks Runtime version has ended." and "Databricks released
  this version in January 2026." Source: [DBR 18.0 notes](https://docs.databricks.com/aws/en/release-notes/runtime/18.0).
- End-of-support table: `| 18.1 | 4.1.0 | Mar 11, 2026 | Sep 11, 2026 | Not yet announced |` and
  `| 18.0 | 4.1.0 | Jan 15, 2026 | Jul 15, 2026 | Not yet announced |`. Source:
  [DBR end of support](https://docs.databricks.com/aws/en/release-notes/runtime/eos).

Resolution of the "index disagrees" concern: the two statements are about different releases.
The 18.1 point release (March 2026) reached end of support on September 11, 2026. The 18 LTS line
(GA June 10, 2026, LTS from July 23, 2026) has end of support June 10, 2029. As of 2026-12-03, DBR 18
LTS is supported. DBR 18.1 is not. The Spark 4.1.0 and Java 21 facts in the ADR match the 18 LTS
page.

Open naming question (inferred): the 18 LTS page and the 18.1 page have different release dates.
Databricks does not state in the pages I read whether 18 LTS is the same build train as 18.1. The
harness should record the exact DBR version string from each run, as ADR-0001 already requires.

## Sub-question status

| Item | Status |
| :-- | :-- |
| Comet 1.2.0 coordinates are documented and the Spark 4.1 line is supported | Verified |
| Comet 1.2.0 `spark4.1_2.13` is on Maven Central | Inferred. Curl needed |
| Iceberg 4.1 runtime first appears at 1.11.0 | Verified (Iceberg primary docs) |
| `iceberg-spark-runtime-4.1_2.13:1.11.0` is on Maven Central | Inferred. Curl needed |
| Comet tests Iceberg 1.11 | Verified (Comet 1.2 docs) |
| DBR 18 LTS supported until June 10, 2029 | Verified (Databricks docs) |
| DBR 18.1 support ended September 11, 2026 | Verified (Databricks docs) |

## Owner checks (curl)

Run these from a machine that can reach Maven Central. Each should print `HTTP/2 200` or `HTTP/1.1 200 OK`.

```sh
curl -sI https://repo1.maven.org/maven2/org/apache/datafusion/comet-spark-spark4.1_2.13/1.2.0/comet-spark-spark4.1_2.13-1.2.0.pom | head -1
curl -sI https://repo1.maven.org/maven2/org/apache/datafusion/comet-spark-spark4.1_2.13/1.2.0/comet-spark-spark4.1_2.13-1.2.0.jar | head -1
curl -sI https://repo1.maven.org/maven2/org/apache/iceberg/iceberg-spark-runtime-4.1_2.13/1.11.0/iceberg-spark-runtime-4.1_2.13-1.11.0.pom | head -1
curl -sI https://repo1.maven.org/maven2/org/apache/iceberg/iceberg-spark-runtime-4.1_2.13/1.11.0/iceberg-spark-runtime-4.1_2.13-1.11.0.jar | head -1
```

Negative check: Iceberg 1.10.0 should have no 4.1 runtime. Expect `HTTP/2 404`.

```sh
curl -sI https://repo1.maven.org/maven2/org/apache/iceberg/iceberg-spark-runtime-4.1_2.13/1.10.0/iceberg-spark-runtime-4.1_2.13-1.10.0.pom | head -1
```

The 1.11.0 runtime and the Comet 1.2.0 artifact are the two that must return 200 before ADR-0001
moves to Accepted. If the Iceberg line returns 404, apply the Spark 4.0.4 fallback as a recorded ADR
change.
