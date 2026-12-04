# R2: Comet on Databricks, public record and config keys

Ticket: cchalc/comet-explore#6. Parent map: cchalc/comet-explore#4.

Status: skeleton. Findings follow in the next commit.

## Question

What does the public record say about running Apache DataFusion Comet on Databricks since
apache/datafusion-comet#190? In Databricks standard access mode, are `spark.plugins` and
`spark.shuffle.manager` allowed? Is there any path to load a Spark plugin on serverless? Does DBR
allow a custom `spark.shuffle.manager` on classic dedicated compute?

## Sources (to be cited)

- Databricks standard-mode limitations: https://docs.databricks.com/aws/en/compute/standard-limitations
- Databricks serverless limitations: https://docs.databricks.com/aws/en/compute/serverless/limitations
- Databricks Spark configuration: https://docs.databricks.com/aws/en/spark/conf
- Databricks compute configuration: https://docs.databricks.com/aws/en/compute/configure
- Databricks third-party Spark JARs: https://docs.databricks.com/aws/en/connect/spark-data-sources
- Databricks access-mode limitations: https://docs.databricks.com/aws/en/compute/access-mode-limitations
- Comet plugin overview: https://datafusion.apache.org/comet/contributor-guide/plugin_overview.html
- Comet FAQ (vendor distributions): https://github.com/apache/datafusion-comet/blob/main/docs/source/about/faq.md
- apache/datafusion-comet#190, #207, #7393
- NVIDIA RAPIDS on Databricks: https://docs.nvidia.com/spark-rapids/user-guide/latest/getting-started/databricks.html
- Apache Gluten getting started: https://apache.github.io/gluten/getting-started/
- Databricks Community thread on spark.plugins for RAPIDS: https://community.databricks.com/t5/data-governance/cannot-set-spark-plugins-com-nvidia-spark-sqlplugin-config/m-p/125570
