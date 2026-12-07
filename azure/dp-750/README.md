[← Azure exams](../README.md) · [All exams](../../README.md)

# Azure DP-750: Databricks Data Engineer Associate — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [10 more free questions and the full practice exam](<https://nex-arc-learning.com/azure/dp-750>)

## <a id="q-80816d48"></a>Question 1 · ID 80816d48

*Domain: Secure and govern Unity Catalog objects*

You need an automation identity for a scheduled job that must authenticate to Azure Databricks to run and must also authenticate directly to an Azure Data Lake Storage Gen2 account and an Azure Key Vault outside Databricks. Requirements: use a single non-human identity for both Azure Databricks and the other Azure resources; and follow Databricks guidance for this scenario. You need to choose the identity type. What should you use?

- **A.** Use an Azure Databricks personal access token as the automation identity for both Azure Databricks and the Azure resources.
- **B.** Use a Databricks-managed service principal as the automation identity for both Azure Databricks and the Azure resources.
- **C.** Use a Databricks-managed service principal for Azure Databricks and register a separate Microsoft Entra ID application for the other Azure resources.
- **D.** Use a Microsoft Entra ID managed service principal as the automation identity for both Azure Databricks and the Azure resources.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Incorrect. A personal access token authenticates to resources and APIs at the Azure Databricks workspace level and is valid for only one workspace; it cannot authenticate to external Azure resources such as ADLS Gen2 or Key Vault. Reference: <https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/pat>
- **B.** Incorrect. A Databricks-managed service principal authenticates only to Azure Databricks, so it cannot by itself authenticate to external Azure resources such as ADLS Gen2 and Key Vault, failing the single-identity requirement. Reference: <https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/service-principals>
- **C.** Incorrect. This creates two separate identities rather than the single one required and adds management overhead; the split is needed only because a Databricks-managed service principal authenticates to Azure Databricks alone. Reference: <https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/service-principals>
- **D.** Correct. Databricks guidance is to use a Microsoft Entra ID managed service principal specifically when you must authenticate with Azure Databricks and other Azure resources at the same time, because it is managed in Microsoft Entra ID and can reach Azure resources such as ADLS Gen2 and Key Vault as well as Azure Databricks. Reference: <https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/azure-sp>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDP-750%2080816d48%5D%20You%20need%20an%20automation%20identity%20for%20a%20scheduled%20job%20that%20mus&exam=DP-750&question=80816d48>)

</details>

## <a id="q-ba3a7147"></a>Question 2 · ID ba3a7147

*Domain: Prepare and process data*

You have an Azure Databricks workspace enabled for Unity Catalog that contains a managed Delta table named Reporting.DailySummary with existing grants, row filters, and column masks. Each night you must completely replace both the schema and the data of the table from a source query, the swap must be atomic with no window in which the table is missing, and the table's history, granted privileges, row filters, and column masks must be preserved. Which SQL statement should you use?

- **A.** INSERT OVERWRITE Reporting.DailySummary SELECT ..., which truncates the table and reloads all rows from the source query on every nightly run.
- **B.** CREATE OR REPLACE TABLE Reporting.DailySummary AS SELECT ..., which atomically overwrites the schema and data while preserving the table's history, grants, row filters, and masks.
- **C.** DROP TABLE Reporting.DailySummary and then CREATE TABLE ... AS SELECT ..., recreating the table from the source query each night so that its new schema and data completely replace the previous table.
- **D.** CREATE OR REPLACE TABLE Reporting.DailySummary IF NOT EXISTS AS SELECT ..., which rebuilds the table only when it is safe to do so.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Incorrect. INSERT OVERWRITE truncates the existing rows and inserts new rows, but it writes into the current schema and cannot redefine the table's columns, so it fails the requirement to replace the schema as well as the data. Reference: <https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-dml-insert-into>
- **B.** Correct. REPLACE replaces the table and its content when it already exists and preserves the table history, granted privileges, row filters, and column masks, and Databricks recommends REPLACE instead of dropping and re-creating a table, so a single CREATE OR REPLACE TABLE AS SELECT rebuilds schema and data atomically. Reference: <https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-create-table-using>
- **C.** Incorrect. DROP TABLE deletes the table and its directory, so dropping and recreating loses the history, grants, row filters, and masks and leaves a window with no table; Databricks explicitly recommends REPLACE instead of dropping and re-creating. Reference: <https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-drop-table>
- **D.** Incorrect. IF NOT EXISTS cannot coexist with REPLACE, so CREATE OR REPLACE TABLE IF NOT EXISTS is not allowed and would not parse; even conceptually, IF NOT EXISTS would skip the rebuild whenever the table already exists. Reference: <https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-create-table-using>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDP-750%20ba3a7147%5D%20You%20have%20an%20Azure%20Databricks%20workspace%20enabled%20for%20Unity%20Cat&exam=DP-750&question=ba3a7147>)

</details>

## <a id="q-5d7eb401"></a>Question 3 · ID 5d7eb401

*Domain: Prepare and process data*

Woodgrove Bank has an Azure Databricks workspace enabled for Unity Catalog and a Delta table named Telemetry with a column named payload of type VARIANT. A new dashboard must group daily counts by the payload's region field, and the table must be clustered on region so the dashboard's filters skip files. The remaining payload keys still change without notice and must keep landing untouched. You need to redesign the table. What should you do?

- **A.** Replace the variant column with a fully declared STRUCT that covers every key the source sends.
- **B.** Add a generated VARIANT column that projects region out of the payload, cluster the table on that generated column, and group the dashboard queries on it.
- **C.** Extract region into its own typed STRING column, cluster the table on that column, and keep the rest of the payload in variant.
- **D.** Group and cluster directly on payload:region, because the colon accessor returns a scalar value.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Incorrect. A fully declared STRUCT would satisfy the grouping and clustering requirement but breaks the requirement that changing keys keep landing untouched, because the declared type must be revised for every new key the source sends. Reference: <https://learn.microsoft.com/en-us/azure/databricks/semi-structured/variant-json-diff>
- **B.** Incorrect. This fails twice over: you cannot use column generation to create a variant column, and a variant column cannot be a clustering key, so neither the generated column definition nor the CLUSTER BY clause would be accepted. References: <https://learn.microsoft.com/en-us/azure/databricks/tables/features/generated-columns> and <https://learn.microsoft.com/en-us/azure/databricks/tables/features/variant>
- **C.** Correct. A variant column cannot be a clustering key and cannot be used with a GROUP BY clause, so the one field the dashboard groups and lays the table out on has to exist as an ordinary typed column; clustering keys must be columns of a supported type such as String, with statistics collected. Extracting only region leaves every other key in the variant column, so unknown keys keep landing untouched. References: <https://learn.microsoft.com/en-us/azure/databricks/tables/features/variant> and <https://learn.microsoft.com/en-us/azure/databricks/tables/clustering>
- **D.** Incorrect. The colon accessor returns a VARIANT value rather than a scalar, and the variant type cannot be used for comparisons, grouping, ordering, or set operations, so GROUP BY on payload:region is rejected. Clustering also requires a real column of a supported type, never a path expression. Reference: <https://learn.microsoft.com/en-us/azure/databricks/semi-structured/variant>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDP-750%205d7eb401%5D%20Woodgrove%20Bank%20has%20an%20Azure%20Databricks%20workspace%20enabled%20for&exam=DP-750&question=5d7eb401>)

</details>

## <a id="q-9deec4bb"></a>Question 4 · ID 9deec4bb

*Domain: Secure and govern Unity Catalog objects*

You have an Azure Databricks workspace enabled for Unity Catalog that contains a managed Delta table named Transactions with a total column. Requirement: members of the account-level managers group must see every row of Transactions, while all other users must see only the rows where total is 1000000 or less. The behavior must be delivered through one view that adapts to the caller, without maintaining a separate object per audience. You need to implement this. What should you do?

- **A.** Create two separate standard views, one that selects all of the rows for the managers and one that selects only the rows of 1000000 or less, then grant each audience the SELECT privilege on its own view.
- **B.** Create a dynamic view over Transactions whose WHERE clause uses CASE WHEN is\_account\_group\_member('managers') THEN TRUE ELSE total &lt;= 1000000 END, so managers match every row and all others are filtered to 1000000 or less.
- **C.** Apply a column mask to the total column so that non-managers see a redacted value whenever a row's total exceeds 1000000, while the members of the managers group continue to see the real amount there.
- **D.** Grant the managers group the SELECT privilege on Transactions, and then give all of the other users a separate, physically filtered copy of the data that excludes every row whose total is over 1000000.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Incorrect. This abandons the single caller-aware view the requirement demands, adds a second object to maintain, and relies on static views that never evaluate the caller's identity. Reference: <https://learn.microsoft.com/en-us/azure/databricks/views/dynamic>
- **B.** Correct. Embedding is\_account\_group\_member('managers') inside a CASE expression in the view's WHERE clause is the documented dynamic-view pattern for a privileged-bypass rule: the predicate evaluates to TRUE for managers (returning all rows) and falls through to total &lt;= 1000000 for everyone else, all from one caller-aware view. Reference: <https://learn.microsoft.com/en-us/azure/databricks/views/dynamic>
- **C.** Incorrect. A column mask changes only how the total value is displayed and still returns the row itself, so large-value rows would remain visible to non-managers instead of being filtered out. Reference: <https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/filters-and-masks/>
- **D.** Incorrect. Maintaining a separate filtered copy duplicates the data and its upkeep, and a plain grant cannot branch behavior by caller within one object as the requirement specifies. Reference: <https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/is_account_group_member>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDP-750%209deec4bb%5D%20You%20have%20an%20Azure%20Databricks%20workspace%20enabled%20for%20Unity%20Cat&exam=DP-750&question=9deec4bb>)

</details>

## <a id="q-79ed6b08"></a>Question 5 · ID 79ed6b08

*Domain: Prepare and process data*

You have an Azure Databricks workspace that is enabled for Unity Catalog. Your data-retention policy requires that when a dataset named catalog1.staging.raw\_events reaches end of life and an engineer runs DROP TABLE, the underlying data files are removed from cloud storage automatically within the retention window, with no manual cleanup of the storage account and no orphaned files left accruing cost. You need to choose how to create raw\_events so that a DROP satisfies this policy. What should you do?

- **A.** Create raw\_events as an external table and rely on Unity Catalog's UNDROP recovery window to purge the external table's files automatically 7 days after the drop.
- **B.** Create raw\_events as an external table, expecting that dropping it will also clear the table's files from the external location automatically with no manual cleanup.
- **C.** Create raw\_events as an external table and configure an Azure Storage lifecycle-management rule on the container so that some time after the DROP the blobs at the table's path are expired and deleted by the storage account.
- **D.** Create raw\_events as a Unity Catalog managed table, because Databricks owns a managed table's files and automatically deletes them from cloud storage after the recovery period once the table is dropped.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Incorrect. UNDROP and the timed deletion of files after the recovery period apply to managed tables; dropping an external table never schedules any file deletion, so its files persist until you remove them yourself. Reference: <https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-drop-table>
- **B.** Incorrect. When you drop an external table, Unity Catalog removes only the metadata and does not delete the underlying data files; you would have to delete them from the storage account manually, leaving orphaned files that keep accruing cost. Reference: <https://learn.microsoft.com/en-us/azure/databricks/tables/external>
- **C.** Incorrect. This offloads deletion to a storage rule that is decoupled from the DROP, so cleanup is not driven by the table's lifecycle and risks deleting files that are still referenced or leaving them until the rule happens to run; a managed table deletes its own files automatically on drop. Reference: <https://learn.microsoft.com/en-us/azure/databricks/tables/managed>
- **D.** Correct. For a managed table, DROP TABLE removes the directory associated with the table, and Azure Databricks deletes the underlying data files from cloud storage after the recovery period (default 7 days) expires, so no orphaned files remain and no manual storage cleanup is needed. Reference: <https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-drop-table>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDP-750%2079ed6b08%5D%20You%20have%20an%20Azure%20Databricks%20workspace%20that%20is%20enabled%20for%20U&exam=DP-750&question=79ed6b08>)

</details>

## <a id="q-90af0869"></a>Question 6 · ID 90af0869

*Domain: Deploy and maintain data pipelines and workloads*

You have an Azure Databricks workspace named EdwWS that runs a scheduled (cron) Lakeflow Job named WarehouseLoad containing several notebook tasks on classic job compute, not serverless compute. One task writes to an external system over the network and intermittently fails with a brief, self-clearing timeout. The job must remain a scheduled batch job, the failing task must be re-attempted automatically a few times before the run is marked as failed, and you want to achieve this with the least configuration effort. What should you do?

- **A.** Configure a retry policy on the failing task, setting both a maximum retry count and a retry interval, so that this non-continuous job automatically re-attempts the task the specified number of times before the run is marked failed, the built-in mechanism for a triggered job.
- **B.** Add a Lakeflow Spark Declarative Pipelines expectation with an expect\_or\_fail rule to the task so that each failed attempt is caught and then retried, again and again, until the transient network timeout finally clears.
- **C.** Change the job's trigger type to Continuous so that the job stays always running and the entire run automatically restarts with an exponential backoff whenever the failing task hits the transient network timeout during processing.
- **D.** Leave the job unchanged, because a scheduled Lakeflow Job automatically recovers from transient task failures on its own, in the same way that a continuous Lakeflow declarative pipeline retries the recoverable failures it hits during an update.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct. For this non-serverless, non-continuous job configuration, the task retry policy determines how many times and at what interval the failed task is retried. Adding that policy to the failing task provides the requested bounded automatic retries with the least configuration effort. Reference: <https://learn.microsoft.com/en-us/azure/databricks/jobs/configure-task>
- **B.** Incorrect. Expectations validate record-level data quality inside a declarative pipeline and are not a task retry mechanism; expect\_or\_fail stops the update when a record violates a rule, so it does nothing to re-attempt a task that fails on a network timeout. Reference: <https://learn.microsoft.com/en-us/azure/databricks/ldp/expectations#action-on-invalid-record>
- **C.** Incorrect. Continuous mode keeps the job always running rather than on its batch schedule and restarts the whole run instead of re-attempting the single failing task, so it changes the job's scheduling model and cannot use the per-task retry the requirement calls for. Reference: <https://learn.microsoft.com/en-us/azure/databricks/jobs/continuous>
- **D.** Incorrect. Automatic retry and restart of recoverable failures is behavior of Lakeflow pipeline updates and continuous jobs, not of this triggered job; for this non-serverless configuration, the scheduled job re-attempts a failed task only through a configured task retry policy. Reference: <https://learn.microsoft.com/en-us/azure/databricks/ldp/updates>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDP-750%2090af0869%5D%20You%20have%20an%20Azure%20Databricks%20workspace%20named%20EdwWS%20that%20runs&exam=DP-750&question=90af0869>)

</details>

## <a id="q-1ef949b0"></a>Question 7 · ID 1ef949b0

*Domain: Deploy and maintain data pipelines and workloads*

You have an Azure Databricks job that performs a large join every night. The job intermittently fails with executor out-of-memory errors, and the Spark UI shows heavy spill during the join. Each worker currently has 4 cores and 16 GB of memory. You confirm the failure is a memory issue and must make the job complete reliably while adding as little extra cost as possible. Which change should you make?

- **A.** Leave the 4-core, 16-GB workers in place, autoscale to many more of the same nodes, and enable disk caching so repeated join inputs come from cache.
- **B.** Switch to a worker type with 8 cores and 32 GB, keeping the same 4 GB of memory per core as today.
- **C.** Add several more of the existing 4-core, 16-GB workers to spread the join across a larger number of executors.
- **D.** Switch to a worker type that keeps 4 cores but provides 32 GB of memory, doubling the memory available to each task.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Incorrect. Spill during the join is a low-memory condition; autoscaling out to more of the same nodes and caching inputs neither raise the memory per task nor stop the spill, and this approach adds the most cost while leaving the root memory shortage unaddressed. Reference: <https://learn.microsoft.com/en-us/azure/databricks/optimizations/spark-ui-guide/long-spark-stage-page>
- **B.** Incorrect. Doubling both cores and memory preserves the 4 GB-per-core ratio, so per-task memory is unchanged and the memory-bound join keeps spilling and failing. Because it is the memory-to-core ratio that matters, adding cores alongside the extra memory does not solve the problem. Reference: <https://learn.microsoft.com/en-us/azure/databricks/optimizations/spark-ui-guide/spark-memory-issues>
- **C.** Incorrect. Extra same-size workers add parallelism but keep the memory per core at 4 GB, so they do not directly address the confirmed per-task memory pressure. They also add compute cost, making a higher-memory worker shape the more targeted change for this requirement. Reference: <https://learn.microsoft.com/en-us/azure/databricks/compute/cluster-config-best-practices>
- **D.** Correct. To confirm and fix a memory issue, Databricks recommends doubling the memory per core, because it is the ratio of cores to memory that matters. Moving from 4 GB per core to 8 GB per core gives each join task twice the memory, which relieves the spill and out-of-memory failures with the smallest change to the instance. Reference: <https://learn.microsoft.com/en-us/azure/databricks/optimizations/spark-ui-guide/spark-memory-issues>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDP-750%201ef949b0%5D%20You%20have%20an%20Azure%20Databricks%20job%20that%20performs%20a%20large%20join%20&exam=DP-750&question=1ef949b0>)

</details>

## <a id="q-ab85d676"></a>Question 8 · ID ab85d676

*Domain: Deploy and maintain data pipelines and workloads*

You have an Azure Databricks workspace and you are starting a brand-new data engineering project. You want to create a Declarative Automation Bundle (formerly Databricks Asset Bundles) from a Databricks-provided starting point that scaffolds a databricks.yml with a sample job and pre-configured development and production targets, instead of writing all of the YAML by hand. You need the fastest way to generate this standardized starter bundle for the new project. What should you do?

- **A.** Use the Databricks CLI to run the bundle init command and choose a Databricks-provided default template, which scaffolds a starter project with a databricks.yml, a sample job, and dev and prod targets.
- **B.** Use a Git folder to clone another team's existing repository into your workspace and reuse their databricks.yml and resource files as the starting point for the new project.
- **C.** Create an empty databricks.yml by hand and write every resource definition and each deployment target from scratch, without ever starting from any Databricks-provided bundle template.
- **D.** Run the bundle generate command against a Lakeflow Job or pipeline that already exists in the workspace to produce bundle configuration for that single already-created resource.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct. The fastest way to start local bundle development is a bundle project template: databricks bundle init presents Databricks-provided default templates and asks a series of questions to initialize a starter bundle with a databricks.yml, sample resources, and deployment targets. Reference: <https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/work-tasks>
- **B.** Incorrect. Git folders only sync source files from a repository into the workspace; cloning another team's repo does not initialize a new, parameterized bundle project and could carry their environment-specific settings into yours. Reference: <https://learn.microsoft.com/en-us/azure/databricks/repos/>
- **C.** Incorrect. Creating databricks.yml manually is supported but provides no standardized scaffolding and requires you to author every resource and target yourself, so it is not the fastest way to produce a Databricks-provided starter bundle. Reference: <https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/settings>
- **D.** Incorrect. databricks bundle generate autogenerates configuration for a resource that already exists in the workspace; it does not scaffold a brand-new template-based project, so it does not fit starting a new project from a provided template. Reference: <https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/bundle-commands>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDP-750%20ab85d676%5D%20You%20have%20an%20Azure%20Databricks%20workspace%20and%20you%20are%20starting%20&exam=DP-750&question=ab85d676>)

</details>

## <a id="q-7221d8f2"></a>Question 9 · ID 7221d8f2

*Domain: Set up and configure an Azure Databricks environment*

You have an Azure Databricks workspace enabled for Unity Catalog. A nightly ETL job creates dozens of intermediate tables and drops them again at the end of each run. You need the underlying data files of these intermediate tables to be reclaimed from cloud storage automatically when the tables are dropped, with the least ongoing maintenance, so storage costs do not grow over time. Which table type should you use for the intermediate tables?

- **A.** Foreign tables through Lakehouse Federation, because the connected source system manages and releases their storage when they are dropped.
- **B.** External tables written to a dedicated abfss path, plus a nightly maintenance job that lists the directories left behind by dropped tables and deletes them from the storage account.
- **C.** Managed tables, because Unity Catalog stores their files in managed storage and automatically deletes those files after a dropped table's recovery period.
- **D.** External tables, because Unity Catalog reclaims the files at their LOCATION automatically as soon as each external table is dropped.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Incorrect. Foreign tables reference data that lives in an external database system through federation and store no files in your cloud storage, so they are not a way to produce and reclaim intermediate ETL outputs. Reference: <https://learn.microsoft.com/en-us/azure/databricks/tables/foreign>
- **B.** Incorrect. Because dropping an external table leaves its files in place, reclaiming storage requires building and maintaining a custom cleanup job, which is exactly the ongoing maintenance the requirement rules out. Reference: <https://learn.microsoft.com/en-us/azure/databricks/tables/external>
- **C.** Correct. Managed tables let Unity Catalog own the data lifecycle: when an intermediate table is dropped, Databricks deletes its data files from cloud storage after the recovery period, reclaiming the space automatically with no extra cleanup code, which is exactly what a create-and-drop ETL pattern needs to control storage cost. Reference: <https://learn.microsoft.com/en-us/azure/databricks/tables/managed>
- **D.** Incorrect. Unity Catalog does not delete an external table's files when it is dropped; only the metadata is removed and the files remain in cloud storage until you delete them yourself, so external tables would let storage grow with every run. Reference: <https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-drop-table>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDP-750%207221d8f2%5D%20You%20have%20an%20Azure%20Databricks%20workspace%20enabled%20for%20Unity%20Cat&exam=DP-750&question=7221d8f2>)

</details>

## <a id="q-154f3379"></a>Question 10 · ID 154f3379

*Domain: Set up and configure an Azure Databricks environment*

You have an Azure Databricks workspace. A team needs to interactively develop and debug PySpark transformations in notebooks, running arbitrary Python and Scala code and inspecting intermediate DataFrames. A colleague suggests reusing the workspace's existing SQL warehouse to save money. You need to choose compute that can run this interactive development. What should you use?

- **A.** A pro SQL warehouse with a notebook attached, sized larger to run the PySpark transformations and cache the DataFrames.
- **B.** Job compute launched per developer to run the notebooks non-interactively.
- **C.** All-purpose compute, which runs interactive Python, Scala, and SQL notebook code for development.
- **D.** The existing SQL warehouse, because it is already running and seems cheaper to reuse right now.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Incorrect. Even a larger pro SQL warehouse is SQL-optimized compute that cannot execute general PySpark or Scala transformations in a notebook; warehouse types differ in performance, not in the ability to run notebook code, so this adds cost without meeting the need. Reference: <https://learn.microsoft.com/en-us/azure/databricks/compute/sql-warehouse/warehouse-types>
- **B.** Incorrect. Job compute is provisioned per run and terminates when the run ends, making it non-interactive, so it cannot support iterative development where the team inspects results between commands. Reference: <https://learn.microsoft.com/en-us/azure/databricks/jobs/compute>
- **C.** Correct. All-purpose compute is interactive compute that runs Python, Scala, and SQL notebook code, so it can execute and debug the PySpark transformations and let the team inspect intermediate DataFrames during development. Reference: <https://learn.microsoft.com/en-us/azure/databricks/compute/use-compute>
- **D.** Incorrect. A SQL warehouse is optimized for SQL queries and BI tools; it does not run arbitrary PySpark or Scala notebook code, so reusing it cannot support this interactive development regardless of cost. Reference: <https://learn.microsoft.com/en-us/azure/databricks/compute/sql-warehouse/>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDP-750%20154f3379%5D%20You%20have%20an%20Azure%20Databricks%20workspace.%20A%20team%20needs%20to%20inte&exam=DP-750&question=154f3379>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Microsoft. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← Azure exams](../README.md) · [All exams](../../README.md)
