# R3: Unity Catalog Iceberg REST and vended credentials for Comet

Status: findings complete from public sources. Nothing run end-to-end against a UC workspace.
Tracked by cchalc/comet-explore#7 (map: cchalc/comet-explore#4).

Tags: **verified** = read in the source text (code, doc, or spec). **inferred** = my reasoning from
verified sources. Source reads of Databricks pages went through a summarizing fetch, so their
quotes are the fetch tool's wording, not raw HTML. Comet 1.2 source was read at tag `1.2.0`
(commit `ab46419`, published 2026-11-03). iceberg-rust was read at `main` (Comet pins rev
`1f3bc34058e3f3e45336bc5428f37b92649a608b`, not inspected).

## Question

Can Comet 1.2's native Iceberg reader read a Unity Catalog table through the Databricks Iceberg
REST catalog endpoint using vended credentials?

## Short answers

| # | Sub-question | Answer | Confidence | Key source |
|---|---|---|---|---|
| 1 | Native scan reads a UC table via REST with vended creds? | **Probably yes for reads shorter than the credential lifetime (about 1 h on UC). Not yet tested. Long scans fail with `ExpiredToken`: Comet 1.2 does not refresh.** | med | apache/datafusion-comet#7387 (open, reported on 1.1.0); CometScanRule.scala at 1.2.0 |
| 2 | Which clients accept UC vended creds? | Iceberg-Java clients (Spark, Flink, Trino named by Databricks; PyIceberg and Snowflake have examples) take `config` and refresh. iceberg-rust's REST catalog passes `config` and `storage-credentials` into FileIO. Comet's native reader takes `config` s3.* keys once, with no refresh. | high for Spark/Iceberg-Java; med for others | Databricks external-access/iceberg page; apache/iceberg `RESTSessionCatalog.java`; apache/iceberg-rust `catalog.rs` |
| 3 | Are v3 deletion vectors served and readable through REST for external clients? | Databricks confirms DVs for managed v3 row-level changes and says external clients can write them as DVs. It does **not** state that external engines can read DVs through REST. Comet 1.2 lists "Deletion vectors (v3)" as supported and reads Puffin deletes. | low-med (not end-to-end verified) | Databricks iceberg-v3 page; Comet 1.2 iceberg.md; iceberg_scan.rs at 1.2.0 |
| 4 | Does Comet's native scan take storage creds from REST `config` / `storage-credentials`? | **`config`: yes, by code path (inferred). `storage-credentials`: no, by code path (inferred).** Comet forwards `table.io().properties()`, which carries REST `config`. Iceberg-Java puts `storage-credentials` on FileIO through `SupportsStorageCredentials`, not in `properties()`. Comet 1.2 docs say the native reader "does not consume them automatically" and that this needs a bridge. The code and the docs disagree, so this needs an empirical check. | med | CometScanRule.scala (1.2.0); IcebergReflection.getFileIOProperties; iceberg_common.rs (1.2.0); S3FileIO.java |
| 5 | Config to disable native Iceberg reads (JVM Iceberg reader fallback)? | `spark.comet.scan.icebergNative.enabled`, default **`true`**. Set `false` for the JVM reader. | high | configs.md at 1.2.0; CometConf.scala at 1.2.0 |

## Findings

### Q1: Native scan through the REST path with vended credentials

- **verified** Comet 1.2 supports REST catalogs for the native scan: "The native reader has been
  tested with Hadoop, Hive, and REST catalogs." (`docs/source/user-guide/latest/iceberg.md`,
  tag 1.2.0, https://github.com/apache/datafusion-comet/blob/1.2.0/docs/source/user-guide/latest/iceberg.md)
- **verified** The REST section of that doc says: "If your REST catalog vends temporary credentials,
  the native reader does not consume them automatically, and wiring that requires the credential
  provider bridge." Same file, storage section.
- **verified** Comet 1.2 reads the table's own FileIO properties for the scan. `CometScanRule.scala`
  builds `catalogProperties = hadoopDerivedProperties ++ fileIOProperties ++ ...`, where
  `fileIOProperties = tableOpt.flatMap(IcebergReflection.getFileIOProperties)`. The comment says it
  forwards "the full FileIO property bag (including credentials.uri, OAuth tokens, tenant-id, etc.)
  so a CometS3CredentialProvider can see everything LoadTableResponse returned."
  (https://github.com/apache/datafusion-comet/blob/1.2.0/spark/src/main/scala/org/apache/comet/rules/CometScanRule.scala)
- **verified** Native side: `load_file_io` keeps only keys with prefixes
  `["s3.", "gcs.", "adls.", "client.", "opendal."]` before building iceberg-rust's FileIO
  (`native/core/src/execution/operators/iceberg_common.rs`, 1.2.0).
- **verified** Reported in the tracker: with a REST catalog that vends S3 credentials, the native
  scan "signs every S3 request with the `s3.*` credentials vended when the driver loaded the table.
  Comet never refreshes them. A scan that is still reading after they expire fails with
  `ExpiredToken`." The reporter names Unity Catalog (about one hour). Filed against Comet 1.1.0.
  (https://github.com/apache/datafusion-comet/issues/7387, open)
- **verified** No refresh in 1.2. The only vended-credential provider in the 1.2.0 tree is a
  test-scope example, `IcebergRESTVendedS3Provider`, and the doc points to it. apache/datafusion-comet#7388
  says it never refreshes against a real REST catalog because it reads `credentials.uri`, which REST
  catalogs don't send. Its test covers only the static path. apache/datafusion-comet#7389 says no
  refreshing provider ships on Spark 3.x. The fix, apache/datafusion-comet#7363, is still **open**
  and is not in 1.2.0 (checked the tag tree).
- **inferred** A UC read finishing inside the vended lifetime (about 1 h) should work natively. A
  longer read, or a driver that loads the table long before executors read it, can fail with
  `ExpiredToken`.

### Q2: Which clients accept UC vended credentials

- **verified** Databricks names the endpoint `https://<workspace-url>/api/2.1/unity-catalog/iceberg-rest`
  and says Apache Spark, Apache Flink and Trino are supported. Config examples are given for Spark,
  PyIceberg and Snowflake. Auth is OAuth (`rest.auth.type=oauth2`) or a PAT. Source:
  https://docs.databricks.com/aws/en/external-access/iceberg/
- **verified** Databricks: "Databricks recommends using credential vending to control access to cloud
  storage locations for supported systems." Vended creds sit in the REST response `config` block, for
  example `s3.access-key-id` and `s3.session-token`. "The `expires-at-ms` field indicates when the
  credentials expire," with a default lifetime of one hour. Credential vending is not supported on
  Foreign Iceberg tables. Same page.
- **verified** Databricks credential-vending page: external access needs `EXTERNAL USE SCHEMA` granted
  to the principal. It also says "Credential refresh is not supported on Iceberg 1.9.0. Use the latest
  Iceberg release for credential refresh." It does not list the Iceberg REST response shape.
  https://docs.databricks.com/aws/en/external-access/credential-vending
- **verified** Iceberg REST spec: `LoadTableResult` has `config` ("table-specific configuration ... including
  its HTTP client and FileIO") and `storage-credentials`. Clients "must first check whether the
  respective credentials exist in the `storage-credentials` field before checking the `config` for
  credentials." (`open-api/rest-catalog-open-api.yaml`, apache/iceberg)
- **verified** Iceberg-Java `RESTSessionCatalog.tableFileIO` merges `response.config()` into the FileIO
  properties. `storage-credentials` go to `SupportsStorageCredentials.setCredentials` (`newFileIO`).
  `S3FileIO` refreshes via `client.refresh-credentials-endpoint` (`AwsClientProperties`). So
  Spark/Flink/Trino on Iceberg-Java can use vended creds, with refresh. (apache/iceberg
  `core/.../RESTSessionCatalog.java`, `aws/.../S3FileIO.java`, `aws/.../AwsClientProperties.java`)
- **verified** iceberg-rust's REST catalog passes `response.config` and `response.storage_credentials`
  into `StorageConfig` and `FileIOBuilder` (`crates/catalog/rest/src/catalog.rs`, main). It skips the
  table cache for loads that vend `s3.session-token`, GCS or ADLS tokens. I found no
  `refresh-credentials-endpoint` handling in those files, so iceberg-rust REST does not appear to refresh
  (inferred from absence; main branch, not the Comet pin).
- **inferred** PyIceberg and Trino use the Iceberg-Java / Python FileIO path and should take vended creds
  the same way. Not checked in source.
- **inferred** Comet 1.2 is Spark-only. Its native reader takes the Iceberg FileIO properties above.
  It does not refresh them.

### Q3: Deletion vectors through REST for external clients

- **verified** Databricks iceberg-v3 page lists "Deletion vectors" as a v3 feature and needs DBR 18 LTS
  or later. For row-level changes, the client "must either use copy-on-write mode or record deleted
  rows as deletion vectors." External clients "can't commit equality delete files to managed Iceberg
  tables through the Iceberg REST catalog." (https://docs.databricks.com/aws/en/iceberg/iceberg-v3)
- **verified** The same page does not say external engines can read Databricks DVs through the REST
  catalog. It says nothing on v3 read support for external clients. The external-access page lists
  equality-delete rejection (`[ErrorCode: 2015]`) and says "External Iceberg clients can't run table
  maintenance operations."
- **verified** Comet 1.2 lists "Deletion vectors (v3)" under supported delete types. Puffin deletes are
  accepted, and a V3 DV is read from its Puffin blob (`iceberg_scan.rs` and `CometIcebergNativeScan.scala`,
  1.2.0, "PUFFIN" for "a V3 deletion vector"). Comet's reader limitations say delete files that are not
  Parquet or Puffin fall back.
- **inferred** Likely readable, because the DV format is the Iceberg v3 spec's `deletion-vector-v1` Puffin
  blob (`format/spec.md`, apache/iceberg). The Databricks side is unconfirmed. Treat as unverified until a
  UC table with DVs is read by Comet and matched to the JVM reader.

### Q4: Where Comet's native scan gets storage credentials

- **verified** Storage config comes from three sources: catalog `s3.*`, `spark.hadoop.fs.s3a.*`, or
  `fs.<scheme>.<authority>.*` for opted-in schemes (1.2 doc, storage section).
- **verified** Comet also forwards the table FileIO property bag (see Q1). That bag is
  `table.io().properties()`, read through `IcebergReflection.getFileIOProperties`. On `S3FileIO`,
  `properties()` returns the map passed to `initialize` (`S3FileIO.java`, `properties` field, line 190).
  REST `config` is merged into that map (`tableFileIO`, `fullConf`).
- **inferred** So REST `config` s3.* keys (`s3.access-key-id`, `s3.secret-access-key`, `s3.session-token`)
  reach the native FileIO. This matches the report in apache/datafusion-comet#7387.
- **inferred** `storage-credentials` do not reach the native FileIO. Iceberg-Java keeps them in a separate
  `StorageCredential` list (`SupportsStorageCredentials`), not in `properties()`. Comet does not read that
  list. UC's documented shape is `config`, so this matters only if UC also sends `storage-credentials`.
- **verified** Vended-credential refresh is not implemented on the native path (Q1). The 1.2 doc and the
  code disagree on whether `config` vended creds are used automatically. The issue report and the
  code say yes. Resolve by test.
- **verified** Region. The 1.2 doc says the native reader uses **us-east-1** unless `client.region`,
  `s3.region`, `AWS_REGION` or `AWS_DEFAULT_REGION` is set. Databricks' external-access page says that on
  AWS you must "set `AWS_REGION` or `spark.hadoop.fs.s3a.region`, or scans fail." Set `AWS_REGION` for the
  Comet run.

### Q5: Config that disables native Iceberg reads

- **verified** `spark.comet.scan.icebergNative.enabled`, default `true`
  (`docs/source/user-guide/latest/configs.md` and `CometConf.scala`, both at 1.2.0). Doc text: "Whether
  to enable native Iceberg table scan using iceberg-rust." Set `false` to read through the JVM Iceberg
  reader, which handles REST vending and refresh.
- **verified** Comet 1.2 falls back to the JVM reader for listed cases (Avro/ORC data, HDFS, v4,
  some v3 types, multi-bucket scans, and others; see iceberg.md "Reader limitations").
- **verified** `spark.comet.explain.fallback.enabled` is in the 1.2 doc's example. Use it to see the plan
  and fallback reasons.

## Config reference (Comet 1.2.0)

| Key | Default | Relevance |
|---|---|---|
| `spark.comet.scan.icebergNative.enabled` | `true` | Master switch for the native Iceberg scan. `false` = JVM reader. |
| `spark.comet.scan.icebergNative.dataFileConcurrencyLimit` | `2` | Concurrent data files per task. |
| `spark.comet.iceberg.ioTimeout` | `30000` ms | Passed as `opendal.io-timeout-ms`. |
| `spark.comet.write.iceberg.enabled` | `false` | Native writer. Not needed for E6 reads. |
| `spark.comet.explain.fallback.enabled` | (see doc) | Prints fallback reasons. Use in E6 checks. |
| `spark.sql.catalog.<c>.s3.comet.credential.provider.class` | unset | Bridge activation. 1.2 only ships a test-scope example. |
| `spark.sql.catalog.<c>.s3.comet.credential.webIdentity.enabled` | `true` | IRSA path, not UC. |
| `AWS_REGION` / `AWS_DEFAULT_REGION` / `s3.region` / `client.region` | unset (Comet uses `us-east-1`) | Set for the UC bucket's region. |
| Iceberg REST: `uri`, `warehouse`, `rest.auth.type=oauth2`, `oauth2-server-uri`, `credential`, `scope=all-apis` | (Databricks page) | Spark catalog config for UC. |

Comet 1.2 tested Iceberg versions: 1.5, 1.8, 1.9, 1.10, 1.11 (iceberg.md). Databricks says Iceberg 1.9.0
cannot refresh credentials.

## Gaps and what could not be verified

- **No end-to-end run.** Nothing was executed against UC, Comet, or MinIO. All Comet and iceberg claims are
  from source reads.
- **Comet doc vs code** on whether REST `config` vended creds are used without the bridge (Q4). Test it.
- **`storage-credentials` path** on UC: not confirmed that UC uses it. Also not confirmed that Comet ignores it
  at runtime.
- **UC `config` key list.** Only `s3.access-key-id`, `s3.session-token`, and `expires-at-ms` were quoted. The
  full list, and whether a refresh endpoint is returned (`client.refresh-credentials-endpoint`), was not
  seen. If UC returns it, Iceberg-Java refreshes and Comet does not.
- **DV external read on Databricks** not verified (Q3).
- **iceberg-rust pin.** Read at `main`, not at Comet's rev `1f3bc340`.
- **PyIceberg, Trino, DataFusion** vended-credential handling not checked in source.
- **Comet fix PR apache/datafusion-comet#7363** is open and not in 1.2.0. apache/datafusion-comet#7388 and
  apache/datafusion-comet#7389 are open. The bridge is still test-scope for Spark 4.x.
- **Databricks pages** read through the fetch summarizer, not raw HTML. Quotes may be lightly reworded.

## Recommendation for E6

Use the **real UC REST path** for E6. Run two arms on the same UC table and snapshot:

1. **JVM control arm:** `spark.comet.scan.icebergNative.enabled=false`. Iceberg-Java handles vending and refresh.
   This shows the UC vended path itself works.
2. **Comet arm:** `spark.comet.scan.icebergNative.enabled=true`, `AWS_REGION` set to the bucket's region,
   `spark.comet.explain.fallback.enabled=true`.

Checks, in order:

- **C0 (preflight):** the principal has `EXTERNAL USE SCHEMA`. A `loadTable` call through the UC endpoint
  returns a `config` with `s3.*` keys. Record key names only, never values.
- **C1 (plan):** the Comet arm's plan shows `CometIcebergNativeScan` for the table, not a fallback. A fallback
  reason that mentions credentials or 403 means the native path is blocked.
- **C2 (correctness):** row count and a checksum over a column match the JVM arm for the same snapshot. For a
  DV table, do this check first.
- **C3 (expiry):** a read that outlives the vended lifetime (about 1 h). `ExpiredToken` on the Comet arm is
  expected per apache/datafusion-comet#7387 and becomes a finding, not a blocker.

**Bail-out decisions:**

- C1 fails for credential or region reasons: set `AWS_REGION`, rerun once. Still failing, run E6's Comet
  measurements on the JVM arm and mark the native path blocked.
- C2 mismatches on a DV table: exclude DV tables from the Comet arm and report DV reads as unverified.
- C3 fails: keep each Comet query under the lifetime, or report it as a known gap. Do not switch sources for it.
- Only switch to **local MinIO + REST catalog** if UC will not vend for the principal (no `EXTERNAL USE SCHEMA`,
  or a foreign table, which cannot vend). That is the only case where the UC path is not usable.

## Sources

- Comet 1.2 Iceberg user guide (tag 1.2.0): https://github.com/apache/datafusion-comet/blob/1.2.0/docs/source/user-guide/latest/iceberg.md
  (also https://datafusion.apache.org/comet/user-guide/1.2/iceberg.html)
- Comet 1.2 configs: https://github.com/apache/datafusion-comet/blob/1.2.0/docs/source/user-guide/latest/configs.md
- Comet 1.2 S3 credential providers: https://github.com/apache/datafusion-comet/blob/1.2.0/docs/source/user-guide/latest/s3-credential-providers.md
- Comet 1.2 `CometConf.scala`: https://github.com/apache/datafusion-comet/blob/1.2.0/spark/src/main/scala/org/apache/comet/CometConf.scala
- Comet 1.2 `CometScanRule.scala`: https://github.com/apache/datafusion-comet/blob/1.2.0/spark/src/main/scala/org/apache/comet/rules/CometScanRule.scala
- Comet 1.2 `IcebergReflection.scala`: https://github.com/apache/datafusion-comet/blob/1.2.0/spark/src/main/scala/org/apache/comet/iceberg/IcebergReflection.scala
- Comet 1.2 `iceberg_common.rs`: https://github.com/apache/datafusion-comet/blob/1.2.0/native/core/src/execution/operators/iceberg_common.rs
- Comet 1.2 `iceberg_scan.rs`: https://github.com/apache/datafusion-comet/blob/1.2.0/native/core/src/execution/operators/iceberg_scan.rs
- Comet 1.2 test-scope vended provider: https://github.com/apache/datafusion-comet/blob/1.2.0/spark/src/test/spark-4.x/java/org/apache/comet/cloud/s3/IcebergRESTVendedS3Provider.java
- apache/datafusion-comet#7387 (native scan ExpiredToken with REST-vended creds, open): https://github.com/apache/datafusion-comet/issues/7387
- apache/datafusion-comet#7388 (reference provider never refreshes, open): https://github.com/apache/datafusion-comet/issues/7388
- apache/datafusion-comet#7389 (no refreshing provider on Spark 3.x, open): https://github.com/apache/datafusion-comet/issues/7389
- apache/datafusion-comet#7363 (PR, open, refreshing provider): https://github.com/apache/datafusion-comet/pull/7363
- apache/datafusion-comet#3522 (closed, credential vending request, historical): https://github.com/apache/datafusion-comet/issues/3522
- Databricks, Iceberg REST endpoint and external clients: https://docs.databricks.com/aws/en/external-access/iceberg/
- Databricks, credential vending (UC generic): https://docs.databricks.com/aws/en/external-access/credential-vending
- Databricks, Iceberg v3: https://docs.databricks.com/aws/en/iceberg/iceberg-v3
- Iceberg REST OpenAPI (`LoadTableResult`, `StorageCredential`): https://github.com/apache/iceberg/blob/main/open-api/rest-catalog-open-api.yaml
- Iceberg `RESTSessionCatalog.java`: https://github.com/apache/iceberg/blob/main/core/src/main/java/org/apache/iceberg/rest/RESTSessionCatalog.java
- Iceberg `S3FileIO.java`: https://github.com/apache/iceberg/blob/main/aws/src/main/java/org/apache/iceberg/aws/s3/S3FileIO.java
- Iceberg `AwsClientProperties.java`: https://github.com/apache/iceberg/blob/main/aws/src/main/java/org/apache/iceberg/aws/AwsClientProperties.java
- Iceberg spec (v3 deletion vectors): https://github.com/apache/iceberg/blob/main/format/spec.md
- iceberg-rust REST catalog (main): https://github.com/apache/iceberg-rust/blob/main/crates/catalog/rest/src/catalog.rs
