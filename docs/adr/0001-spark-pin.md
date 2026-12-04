# 0001. Spark, Scala, Comet and JDK pin for the harness

- **Status:** Proposed, pending research ticket R1 (see [the exploration plan](../plan/exploration-plan.md))
- **Date:** 2026-12-02
- **Deciders:** repo owner

## Context

The harness compares Apache DataFusion Comet 1.2 with Databricks execution. Three facts decide
the pin.

- Comet 1.2.0 lists Spark 4.1.3 as supported on Java 17 or 21 with Scala 2.13. Its install example
  is `comet-spark-spark4.1_2.13-1.2.0.jar`. Spark 4.2.0 is listed with documented gaps, and
  Spark 3.4 is deprecated.
- Databricks Runtime 18 LTS is Spark 4.1.0 on Java 21 and Scala 2.13. DBR 19 is Spark 4.3.0,
  which is outside Comet's range. A pin on 4.1 is the nearest in-range OSS line to the Databricks
  leg, but it is not the same patch level.
- Comet's scalar Arrow UDF path (`@arrow_udf`) needs Spark 4.1 or later and a source build.
  `mapInArrow` and `mapInPandas` need 4.0 or later.

Two facts are not yet verified, so the decision is conditional. The Comet 1.2.0 coordinates are
not confirmed on Maven Central, and no public Iceberg Spark runtime for 4.1 has been confirmed.
The authoring environment could not reach Maven Central.

## Decision

Pin the local engine and the Comet legs to:

- Apache Spark **4.1.3**
- Scala **2.13**
- Comet artifact **`org.apache.datafusion:comet-spark-spark4.1_2.13:1.2.0`**
- JDK **17**
- An Iceberg Spark runtime for Spark 4.1 and Scala 2.13 at a version Comet 1.2 tests, chosen
  when R1 closes

Spark 4.2.0 is an optional matrix leg, not the pin. Spark 4.0.4 is the fallback. It applies only
if R1 finds no Iceberg runtime for Spark 4.1. The fallback is recorded as a change to this ADR,
not as a silent swap.

Each Databricks leg records its real `spark_version`, `dbr_version` and JDK in the results
record. The harness never assumes they match the pin.

## Consequences

- **Good:** the scalar Arrow UDF path (E9) and `mapInArrow` (E7) are both reachable from one pin.
  Local and Comet legs share one Spark line, so the comparison has one OSS baseline.
- **Good:** JDK 17 is in Comet's matrix for every 1.2.0 line, so one JDK serves the local engine.
- **Cost:** DBR 18 runs Spark 4.1.0 on JDK 21, and the pin runs 4.1.3 on JDK 17. The article must
  say so, and E5 cannot claim the two legs are identical runtimes.
- **Cost:** if R1 fails and the fallback applies, E9 drops out and any Arrow UDF result is labelled
  as a 4.0 result.
- **Cost:** the pin is tied to Comet's artifact naming. A future Comet release may change the
  coordinates, so the Containerfile pins by digest.
- **Risk:** Comet's own project statement is that it is built and tested only against open-source
  Spark. Every Databricks-side Comet run is labelled an unsupported experiment (E2).

## Open

- R1: confirm the Comet coordinates on Maven Central, confirm an Iceberg Spark 4.1 runtime, and
  record the Iceberg version. Then move this ADR to Accepted, or to Superseded if the fallback
  applies.
