# R1: Verify the version pin artifacts

Ticket: [#5](https://github.com/cchalc/comet-explore/issues/5). Decision record: [ADR-0001](../adr/0001-spark-pin.md).
Status: skeleton. Findings follow in the next commit.

## Questions

1. Does `org.apache.datafusion:comet-spark-spark4.1_2.13:1.2.0` exist on Maven Central?
2. Does an Apache Iceberg Spark 4.1 / Scala 2.13 runtime exist at a version Comet 1.2 tests (1.5, 1.8, 1.9, 1.10, 1.11)?
3. Is DBR 18 LTS still supported, given that the 18.1 notes say support has ended?

## Sources consulted

- Comet 1.2 installation guide: https://datafusion.apache.org/comet/user-guide/1.2/installation.html
- Comet 1.2.0 release announcement: https://datafusion.apache.org/blog/2026/11/02/datafusion-comet-1.2.0/
- Comet 1.2.0 GitHub release: https://github.com/apache/datafusion-comet/releases/tag/1.2.0
- Comet 1.2 Iceberg guide: https://datafusion.apache.org/comet/user-guide/1.2/iceberg.html
- Comet 1.2.0 Iceberg guide (source): https://raw.githubusercontent.com/apache/datafusion-comet/1.2.0/docs/source/user-guide/latest/iceberg.md
- Comet 1.2.0 `dev/diffs`: https://github.com/apache/datafusion-comet/tree/1.2.0/dev/diffs
- Iceberg multi-engine support (source): https://raw.githubusercontent.com/apache/iceberg/main/site/docs/multi-engine-support.md
- Iceberg releases: https://iceberg.apache.org/releases/
- Iceberg 1.11.0 release blog: https://iceberg.apache.org/blog/apache-iceberg-1.11.0-release/
- Sonatype Iceberg runtime page (not rendered in sandbox): https://central.sonatype.com/artifact/org.apache.iceberg/iceberg-spark-runtime-4.1_2.13/versions
- DBR runtime index: https://docs.databricks.com/aws/en/release-notes/runtime/
- DBR 18 LTS notes: https://docs.databricks.com/aws/en/release-notes/runtime/18
- DBR 18.1 notes: https://docs.databricks.com/aws/en/release-notes/runtime/18.1
- DBR 18.0 notes: https://docs.databricks.com/aws/en/release-notes/runtime/18.0
- DBR end-of-support table: https://docs.databricks.com/aws/en/release-notes/runtime/eos

Blocked in the sandbox: repo1.maven.org, search.maven.org (403), mvnrepository.com (403 for the Iceberg
artifact), and the Google Maven mirror. Sonatype's Comet page rendered without a version list.
