# Comet exploration

A hands-on comparison of Apache DataFusion Comet 1.2 with Databricks execution. This file holds
the terms that issues, tickets, results and the article use.

## Comparison

**Platform bundle**:
An engine together with the platform it runs on, compared as one unit. Examples are OSS Spark
plus Comet on self-managed Linux, and Databricks with Photon.
_Avoid_: stack, setup

**Engine**:
What executes a query plan. There are exactly four: `spark-jvm`, `spark-comet`, `photon` and
`comet-on-dbr`.
_Avoid_: runtime (that means DBR), accelerator

**Leg**:
One engine on one compute mode, as one side of an experiment. Examples are Comet in the local
container, Photon on classic compute, and Photon on serverless.
_Avoid_: target (that means a bundle target), arm, variant

**Experiment**:
One numbered question (E1 to E10) that runs on one or more legs.
_Avoid_: test, benchmark (only E5 is a timing run)

**Unsupported experiment**:
The label on every leg that runs Comet on Databricks. Comet is built and tested only against
open-source Spark.
_Avoid_: "Comet on Databricks works", "beta"

## Results

**Run record**:
One JSON line describing one execution of one query or probe on one leg. It is the only source
for any number that gets reported.
_Avoid_: result row (except in prose about the article), log line

**Probe**:
A small query with an expected checksum that targets one correctness risk.
_Avoid_: unit test

**Native coverage**:
The share of a query's plan nodes that Comet executes natively, read from the explain output.
_Avoid_: acceleration rate, offload ratio

**Fallback**:
A plan node or operation that a native engine hands back to Spark JVM, together with the reason
the explain output gives.
_Avoid_: unsupported (reserved for the label above), failure

**Derived workload**:
Queries adapted from TPC-H or TPC-DS. They are always labelled "TPC-H-derived" or
"TPC-DS-derived" and never reported as TPC results.
_Avoid_: TPC-DS benchmark, TPC-DS result
