# R3: Unity Catalog Iceberg REST and vended credentials for Comet

Status: skeleton. Findings pending. Tracked by #7 (map: #4).

## Question

Can Comet 1.2's native Iceberg reader read a Unity Catalog table through the Databricks
Iceberg REST catalog endpoint using vended credentials?

Sub-questions:

1. Can Comet 1.2 native Iceberg scan read a UC table via the Iceberg REST catalog with vended credentials?
2. Which Iceberg clients and configs accept UC vended credentials?
3. Are Iceberg v3 deletion vectors served and readable through the REST path for external clients?
4. Does Comet's native Iceberg scan take storage credentials from the REST catalog's vended
   `config` / `storage-credentials`, or only from Hadoop/S3 conf?
5. Is there a Comet config to disable native Iceberg reads (fall back to the JVM Iceberg reader)?

## Sources to read

- https://datafusion.apache.org/comet/user-guide/1.2/iceberg.html
- https://docs.databricks.com/aws/en/external-access/iceberg/
- https://docs.databricks.com/aws/en/external-access/credential-vending
- https://docs.databricks.com/aws/en/iceberg/iceberg-v3
- Iceberg REST catalog spec (apache/iceberg `open-api/rest-catalog-open-api.yaml`)
- apache/datafusion-comet source and issues
- iceberg-rust source (native scan credential handling)

## Findings

_Pending._

## Recommendation for E6

_Pending._

## Sources

_Pending._
