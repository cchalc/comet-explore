# R2: Comet on Databricks, public record and config keys

Ticket: cchalc/comet-explore#6. Parent map: cchalc/comet-explore#4.

Method: primary sources only (Databricks docs, Comet docs and GitHub, NVIDIA and Apache Gluten docs).
Each claim cites its URL. Quotes are verbatim from the page text retrieved on 2026-12-03. Where a
fetch returned a summary instead of raw text, that is noted. Where a search turned up nothing, it is
listed under "Searched, not found" and is not evidence of absence.

## Answers

| Sub-question | Answer | Confidence |
| :--- | :--- | :--- |
| Public record of Comet on DBR since `apache/datafusion-comet#190` | One DBR 13.3 report, a `makeCopy` patch that was merged, and no recorded post-patch DBR result. No later DBR report, blog, talk, or Stack Overflow answer found. | High (what exists); low (that it works) |
| `spark.plugins` allowed in standard mode? | Not named in any Databricks page I read. The full DBR 19+ restricted table could not be read verbatim. Standard mode blocks third-party Spark JARs, so the plugin class cannot be shipped the documented way. | Medium that the key is not listed; high that the JAR route is blocked |
| `spark.shuffle.manager` allowed in standard mode? | Not named in any Databricks page I read. Same JAR caveat applies to Comet's shuffle class. | Same as above |
| Any path to load a Spark plugin on serverless? | None documented. Serverless allows only six Spark properties, `spark.plugins` is not among them, and compute-scoped Spark extensions are unsupported. | High |
| Custom `spark.shuffle.manager` on classic dedicated compute? | Not documented either way. Dedicated compute is the only mode where third-party Spark JARs are documented as installable, and Comet on Spark 3.x requires the application to set the shuffle manager itself. | Low |

## Upstream record (apache/datafusion-comet)

- `apache/datafusion-comet#190` (closed 2024-06-03). Reporter built Comet for Spark 3.4 and ran it on
  DBR 13.3 LTS. The error was `NoSuchMethodError` on `FileSourceScanExec.copy$default$9()`. Source:
  https://github.com/apache/datafusion-comet/issues/190
  - Reporter, on DBR 12.2: "I was able to run Comet on DBR 12.2 LTS (Spark 3.3.2) and got another,
    GLIBC/Native related problem." (https://github.com/apache/datafusion-comet/issues/190#issuecomment-1996789247)
  - Reporter, on Databricks support: "Databricks support told me that DBR 13.3 should be fully
    compatible with all the public API of OSS Spark, but I guess that they backported some patches
    from 3.5." (https://github.com/apache/datafusion-comet/issues/190#issuecomment-1996928958). This is
    second-hand, not a public Databricks statement.
  - Maintainer: "I think they definitely change the constructor signature of `FileSourceScanExec`."
    Also: "these APIs (`FileSourceScanExec`, `DataSourceScanExec` etc.) are not counted as public APIs
    of OSS Spark, although they are actually 'public'."
    (https://github.com/apache/datafusion-comet/issues/190#issuecomment-1997906384 and
    https://github.com/apache/datafusion-comet/issues/190#issuecomment-1997920778)
  - Open hypothesis in the thread: Scala patch-version mismatch. Reporter: "DBR 13.3 [uses] 2.12.15;
    Comet uses 2.12.17... May the problem be here?"
    (https://github.com/apache/datafusion-comet/issues/190#issuecomment-1997948206). Not resolved in the thread.
  - Last comment is 2024-03-14. The issue closed on 2024-06-03 with no closing comment.
- Fix: `apache/datafusion-comet#207`, "fix: Use `makeCopy` to change relation in `FileSourceScanExec`",
  merged 2024-03-14. Its body says it *relates to* apache/datafusion-comet#190 and does not say it closes it
  (https://github.com/apache/datafusion-comet/pull/207). Merge commit `4b66a78`.
  - Maintainer, same day as the patch: "as the proposed patch can fix the original error"
    (https://github.com/apache/datafusion-comet/issues/190#issuecomment-1997906384). The thread contains
    no DBR run after the patch, so this is a maintainer's reading, not a verified DBR result.
- `apache/datafusion-comet#7393` (open, 2026). Same method, now on Amazon EMR Serverless with Comet 1.1.0.
  https://github.com/apache/datafusion-comet/issues/7393
  - Maintainer: "If I understand correctly, emr-spark-8.1.0 is closed source. We cannot support such Spark."
  - Later maintainer reply to a `makeCopy` proposal: "Sure please feel free to open a PR"
    (https://github.com/apache/datafusion-comet/issues/7393#issuecomment-6612115143).
  - A comment reports the same `NoSuchMethodError` on EMR 7.13 with Comet 1.2.0. I did not verify this.
  - Relevance: same failure class on a vendor fork. Not Databricks.
- Comet's own support statement, from the FAQ: "Comet is built and tested against open-source Apache Spark
  only. Spark distributions from cloud providers and other vendors can change the internal Spark APIs that
  Comet calls and add operators that Comet does not recognize, so Comet may fail with errors such as
  `NoSuchMethodError`, or leave much of the work to Spark."
  (https://github.com/apache/datafusion-comet/blob/main/docs/source/about/faq.md#does-comet-work-with-vendor-distributions-of-spark)

### Comet configuration that matters for any DBR test

From https://datafusion.apache.org/comet/contributor-guide/plugin_overview.html:

- "The entry point to Comet is the `org.apache.spark.CometPlugin` class", set as
  `--conf spark.plugins=org.apache.spark.CometPlugin`.
- "CometDriverPlugin runs once, when the `SparkContext` starts and before any `SparkSession` exists", so it
  "can set static configuration that cannot be changed once a session has been created". The key must be in
  cluster Spark config, not a notebook.
- "Before Spark 4.0 the plugin cannot do this, because Spark has created the shuffle manager by the time
  plugins run." On Spark 4.0+, the plugin sets `spark.shuffle.manager` itself. On earlier versions "the
  application must set it." DBR 13.3 is Spark 3.4 (per apache/datafusion-comet#190), so `spark.shuffle.manager` must be set in the
  cluster config.
- Off-heap is a precondition. The page says "If neither `spark.memory.offHeap.enabled` nor
  `spark.comet.exec.onHeap.enabled` is `true`". I captured only the opening of the sentence, so read the full
  text before the test.

The Comet installation page was not retrievable (fetch returned empty), so it is not checked.

## Databricks restrictions (primary sources)

### Standard access mode

- Restricted list (DBR 19+): "On Databricks Runtime 19 and above, you can't set the following Spark
  configuration properties in standard access mode." Failure: "Creating or editing a cluster that sets a
  restricted property fails with an error." (https://docs.databricks.com/aws/en/compute/standard-limitations)
- Named in that page: `spark.jars`, `spark.jars.packages`, `spark.jars.ivy`, `spark.jars.ivySettings`,
  `spark.jars.repositories`; and `spark.driver.extraClassPath`, `spark.executor.extraClassPath`,
  `spark.driver.extraLibraryPath`. Source: same URL.
- Neither `spark.plugins` nor `spark.shuffle.manager` is named in the page text I read. **Caveat:** the fetch
  tool summarised the full ~100-row table and did not return it verbatim. Its category summary (JVM options,
  classpaths, JARs, environment injection, Hive, Python/R paths, Kubernetes, isolation) does not mention
  plugins or shuffle. Open the table and search it before relying on this.
- The JAR route is blocked. https://docs.databricks.com/aws/en/connect/spark-data-sources says:
  "Custom third-party Spark JARs are not supported on Databricks SQL, serverless, or standard access mode
  compute." and "Custom third-party Spark JARs can only be installed on dedicated compute."
- Conflicting statement: https://docs.databricks.com/aws/en/compute/configure says, for DBR 13.3 LTS and
  above, "init scripts and libraries are supported by all access modes", followed by "Requirements and levels
  of support vary." This page speaks of init scripts and libraries generally, not third-party Spark JARs. I
  read this as unresolved, not as permission to ship a plugin JAR through an init script in standard mode.
- Databricks also says: "Unsupported Spark properties are either ignored by Databricks or may cause conflicts
  and failures" (https://docs.databricks.com/aws/en/spark/conf). A key can be accepted and silently ignored.
  Any test must read back the effective value and check the plan, not just the cluster save.

### Serverless

- https://docs.databricks.com/aws/en/compute/serverless/limitations lists under "The following compute-specific
  features are not supported": "Compute-scoped libraries, including custom data sources and Spark extensions.
  Use notebook-scoped libraries instead." Also: "Only Spark Connect APIs are supported. Spark RDD APIs are not
  supported." and "Most Apache Spark compute configurations" are unsupported, except those on the linked page.
- Also on that page: "JAR tasks in jobs are supported." This gives a classpath, not a way to set `spark.plugins`.
- https://docs.databricks.com/aws/en/spark/conf: "Serverless compute does not support setting most Spark
  properties for notebooks or jobs." The supported list is `spark.databricks.execution.timeout`,
  `spark.sql.legacy.timeParserPolicy`, `spark.sql.session.timeZone`, `spark.sql.shuffle.partitions`,
  `spark.sql.ansi.enabled`, `spark.sql.files.maxPartitionBytes`. `spark.plugins` and `spark.shuffle.manager`
  are not on it. Its unsupported list includes `spark.jars`.
- No serverless path found. Comet's entry is config (`spark.plugins`), and its alternative
  (`spark.sql.extensions`) is also a Spark config key. Neither is supported on serverless as far as I can
  find. I did not test an in-code `SparkSession.builder.withExtensions` route; the docs do not cover it.

### Classic dedicated compute

- https://docs.databricks.com/aws/en/connect/spark-data-sources: "On dedicated (classic) compute, you can install
  third-party Spark data source connectors", and "Custom third-party Spark JARs can only be installed on dedicated
  compute."
- https://docs.databricks.com/aws/en/compute/configure: "To fine-tune Spark jobs, you can provide custom Spark
  configuration properties." Access-mode default: "Auto defaults to Standard unless a machine learning runtime, a
  GPU instance type" selects Dedicated instead. Dedicated: "Can be assigned to and used by a single user or group."
- No public statement on whether a custom `spark.shuffle.manager` is permitted on dedicated compute. The only
  documented restriction is the standard-mode list above.

## Precedent for `spark.plugins` on DBR (non-Comet)

- NVIDIA RAPIDS: https://docs.nvidia.com/spark-rapids/user-guide/latest/getting-started/databricks.html documents
  `spark.plugins com.nvidia.spark.SQLPlugin` in the Spark Config section, with an init script that downloads the
  JAR into `/databricks/jars/`. The page does not name an access mode or DBR version. Its Spark config examples do
  not include a shuffle manager.
- Databricks Community thread (DBR 14.3, access mode not stated): "Spark Driver was down due to misconfiguration,
  please check your config." with `java.lang.ClassNotFoundException: com.nvidia.spark.SQLPlugin not found in`. The
  accepted answer: "Since cluster initialization happens before the "libraries" section installs Maven artifacts,"
  the plugin is unavailable when the driver starts.
  https://community.databricks.com/t5/data-governance/cannot-set-spark-plugins-com-nvidia-spark-sqlplugin-config/m-p/125570
  The thread says nothing about standard access. Its only "Standard" is a node type name, so do not read it as a
  standard-mode result.
- Apache Gluten: https://apache.github.io/gluten/getting-started/ documents `spark.plugins=org.apache.gluten.GlutenPlugin`
  and `spark.shuffle.manager=org.apache.spark.shuffle.sort.ColumnarShuffleManager`. The page does not mention Databricks.

## Searched, not found

- Databricks pages read (standard limitations, serverless limitations, Spark conf, compute configure, spark-data-sources,
  access-mode limitations): none names `spark.plugins` or `spark.shuffle.manager`. The standard table is the exception
  (see caveat above).
- Upstream GitHub search `databricks` in apache/datafusion-comet returned 19 issues and 11 PRs. I opened the relevant
  ones (apache/datafusion-comet#190, apache/datafusion-comet#207, apache/datafusion-comet#7393). I did not open each hit. No other issue reports a DBR run. A search for `OR DBR` returned
  nothing. A search for `shuffle.manager` returned nothing; GitHub search may not index dotted terms, so this is weak.
- Comet's plugin overview page does not mention Databricks, EMR, or vendor distributions beyond the FAQ link above.
- Web search for Comet plus Databricks, `spark.plugins` plus Comet, and `CometShuffleManager` surfaced no blog,
  talk, or Stack Overflow answer about Comet running on DBR. This is one small search, not an exhaustive one.
- Community search for `spark.shuffle.manager` on Databricks surfaced nothing applicable.

## Implications for E2 legs

| Leg | Decision | Expected failure | Why |
| :--- | :--- | :--- | :--- |
| Classic dedicated | Attempt. Primary leg. | (1) `NoSuchMethodError` on Spark internals, as in apache/datafusion-comet#190. (2) Scala patch mismatch (2.12.15 vs 2.12.17) as hypothesised in apache/datafusion-comet#190. (3) `ClassNotFoundException` for `org.apache.spark.CometPlugin` if the JAR loads after Spark starts (community thread ordering). (4) GLIBC/native load failure, as in apache/datafusion-comet#190 on DBR 12.2 (Comet FAQ: jars need "glibc 2.31 or newer"). | Only mode where a third-party JAR is documented as installable. Set `spark.plugins` and `spark.shuffle.manager` in cluster Spark config, not notebook. Read back effective values. Check the physical plan for Comet operators. |
| Standard | Probe only, about 5 minutes. Full leg skipped unless the probe passes. | Cluster save rejects a restricted key (if the table lists it; unverified). Otherwise `ClassNotFoundException` at driver start, or "Custom third-party Spark JARs" unsupported. | JAR route blocked. Keys not named, so the probe tells us whether the save is accepted and whether the JAR loads through an init script. |
| Serverless | Skip. | Spark config for `spark.plugins` not supported or ignored. No way to add the JAR as compute-scoped. | Docs exclude every route to a JVM plugin. |

## Open questions for follow-up tickets

1. Does the standard-mode restricted table (DBR 19+) list `spark.plugins` or `spark.shuffle.manager`? The fetch tool did not return it verbatim. Test via cluster save, or read the table in a browser.
2. Does an init-script-installed JAR load on standard compute despite the third-party JAR restriction? The docs conflict (configure page vs spark-data-sources page).
3. Which DBR versions and Spark versions does Comet 1.2 target, and does the `makeCopy` fix (apache/datafusion-comet#207) cover every `FileSourceScanExec.copy` call site? apache/datafusion-comet#7393 suggests not, on EMR.
4. Is there any Databricks-published statement on custom shuffle managers for classic compute? Not found.
