[← GCP exams](../README.md) · [All exams](../../README.md)

# GCP DP: Associate Data Practitioner — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [20 more free questions and the full practice exam](<https://nex-arc-learning.com/gcp/dp>)

## <a id="q-7f9aed62"></a>Question 1 · ID 7f9aed62

*Domain: Data Preparation and Ingestion*

Your team needs to perform frequent row-level updates to a large BigQuery table that receives data from multiple applications. You want to follow BigQuery best practices for data manipulation. What should you do?

- **A.** Use individual UPDATE statements for each row to maintain data consistency.
- **B.** Migrate the workload to Cloud SQL if frequent single-row updates are required.
- **C.** Batch multiple updates into a single UPDATE statement to minimize the number of DML operations.
- **D.** Use the streaming insertAll API to update rows immediately as changes occur.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Incorrect because BigQuery best practices explicitly recommend avoiding DML statements that update or insert single rows. Using point-specific DML statements is an attempt to treat BigQuery like an OLTP system, which impacts performance and may exceed quotas. Reference: <https://cloud.google.com/bigquery/docs/best-practices-performance-compute>
- **B.** Incorrect in this context because the question asks for BigQuery best practices, not migrating away from BigQuery. However, if the workload truly requires OLTP-like behavior with frequent single-row mutations, Cloud SQL would be a valid alternative consideration. Reference: <https://cloud.google.com/bigquery/docs/best-practices-performance-compute>
- **C.** Correct because BigQuery DML statements are intended for bulk updates. Batching updates and inserts is a best practice since BigQuery focuses on OLAP workloads using table scans rather than point lookups. Single-row updates treat BigQuery like an OLTP system, which is not its intended use case. Reference: <https://cloud.google.com/bigquery/docs/best-practices-performance-compute>
- **D.** Incorrect because streaming inserts are designed for appending new data, not updating existing rows. Additionally, rows recently written via streaming cannot be modified with UPDATE, DELETE, or MERGE statements for 30 minutes. Reference: <https://cloud.google.com/bigquery/docs/reference/standard-sql/dml-syntax>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDP%207f9aed62%5D%20Your%20team%20needs%20to%20perform%20frequent%20row-level%20updates%20to%20a%20l&exam=DP&question=7f9aed62>)

</details>

## <a id="q-989bbfe5"></a>Question 2 · ID 989bbfe5

*Domain: Data Preparation and Ingestion*

Each night, a partner uploads structured CSV files to a Cloud Storage bucket. You need these files loaded into an existing BigQuery table on a recurring schedule, with no transformation required and minimal operational overhead. What should you do?

- **A.** Set up a Cloud Storage transfer using the BigQuery Data Transfer Service to load the files into BigQuery on a schedule.
- **B.** Create a Cloud Composer environment with a DAG that runs a Python script to load the files into BigQuery each night.
- **C.** Develop and deploy a Dataflow batch pipeline that reads the CSV files from Cloud Storage and writes them into BigQuery nightly.
- **D.** Use Storage Transfer Service to move the CSV files into BigQuery on a recurring nightly schedule.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct because the BigQuery Data Transfer Service supports scheduled, recurring loads of files from Cloud Storage directly into BigQuery tables, which is the lowest-overhead managed option for this straightforward load. Reference: <https://cloud.google.com/bigquery/docs/cloud-storage-transfer-overview>
- **B.** Incorrect because orchestrating a custom DAG adds operational overhead that is not justified for a simple, repeatable file load into BigQuery. Reference: <https://cloud.google.com/composer/docs/composer-3/composer-overview>
- **C.** Incorrect because building a Dataflow pipeline is unnecessary effort when no transformation is needed and a managed scheduled load is available. Reference: <https://cloud.google.com/dataflow/docs/overview>
- **D.** Incorrect because Storage Transfer Service transfers objects into Cloud Storage and cannot load data into BigQuery tables. Reference: <https://cloud.google.com/storage-transfer/docs/overview>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDP%20989bbfe5%5D%20Each%20night%2C%20a%20partner%20uploads%20structured%20CSV%20files%20to%20a%20Clou&exam=DP&question=989bbfe5>)

</details>

## <a id="q-9b9ccf8f"></a>Question 3 · ID 9b9ccf8f

*Domain: Data Pipeline Orchestration*

A data engineer must refresh an aggregated reporting table in BigQuery every 15 minutes by running a recurring GoogleSQL statement. There are no upstream or downstream dependencies on other services, and the team wants to avoid provisioning or maintaining any additional infrastructure. Which approach should you choose?

- **A.** Set up a Cloud Scheduler job that triggers a Cloud Run function executing the SQL every 15 minutes.
- **B.** Set up a Cloud Composer DAG with a 15-minute schedule interval to run the GoogleSQL statement.
- **C.** Set up a BigQuery scheduled query that runs the GoogleSQL statement on a recurring 15-minute interval.
- **D.** Set up a Dataproc Workflow Template that executes the GoogleSQL statement on a 15-minute recurring basis.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Incorrect because combining Cloud Scheduler with a Cloud Run function adds services to provision and maintain when BigQuery can natively run the recurring query on its own. Reference: <https://cloud.google.com/scheduler/docs/schedule-run-cron-job>
- **B.** Incorrect because Cloud Composer requires an environment to provision and manage and is better suited to multi-step, dependency-driven workflows than a single independent query. Reference: <https://cloud.google.com/composer/docs/composer-3/write-dags>
- **C.** Correct because scheduled queries can run on a recurring basis as frequently as every 15 minutes and require no extra infrastructure, making them ideal for an independent, SQL-only refresh. Reference: <https://cloud.google.com/bigquery/docs/scheduling-queries>
- **D.** Incorrect because Dataproc Workflow Templates orchestrate Hadoop and Spark jobs on clusters, which is not the appropriate mechanism for a recurring native BigQuery SQL statement. Reference: <https://cloud.google.com/dataproc/docs/concepts/workflows/overview>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDP%209b9ccf8f%5D%20A%20data%20engineer%20must%20refresh%20an%20aggregated%20reporting%20table%20i&exam=DP&question=9b9ccf8f>)

</details>

## <a id="q-3ca359be"></a>Question 4 · ID 3ca359be

*Domain: Data Preparation and Ingestion*

You are running a Dataflow streaming pipeline that reads from Pub/Sub and writes to BigQuery. Some messages contain malformed JSON that causes write failures. You need to handle these failures without losing messages and enable investigation of the problematic records. What should you do?

- **A.** Configure the Pub/Sub to BigQuery Dataflow template with a dead-letter BigQuery table parameter to capture failed records for later analysis.
- **B.** Configure a dead-letter topic on the Pub/Sub subscription so failed messages are automatically forwarded to a separate topic for reprocessing.
- **C.** Use Cloud Logging to capture the failed messages and create an alert when JSON parsing errors occur in the Dataflow job.
- **D.** Set the BigQuery write disposition to WRITE\_TRUNCATE to ignore failed records and continue processing valid messages.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct because the Pub/Sub to BigQuery template automatically creates and writes to a dead-letter table when records fail to process. This captures the failed records along with error information for investigation without losing data. Reference: <https://cloud.google.com/dataflow/docs/tutorials/dataflow-stream-to-bigquery>
- **B.** Incorrect because dead-letter topics in Pub/Sub handle message delivery failures to subscribers, not transformation or write failures that occur within the Dataflow pipeline itself. The malformed JSON issue happens after Dataflow receives the messages. Reference: <https://cloud.google.com/pubsub/docs/dead-letter-topics>
- **C.** Incorrect because Cloud Logging captures error messages but does not retain the actual message content for later investigation or reprocessing. The dead-letter table approach provides both error capture and data retention. Reference: <https://cloud.google.com/dataflow/docs/concepts/streaming-pipelines>
- **D.** Incorrect because WRITE\_TRUNCATE replaces the contents of the destination table and does not address error handling. This would cause data loss and does not capture failed records for investigation. Reference: <https://cloud.google.com/bigquery/docs/loading-data>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDP%203ca359be%5D%20You%20are%20running%20a%20Dataflow%20streaming%20pipeline%20that%20reads%20fro&exam=DP&question=3ca359be>)

</details>

## <a id="q-b613f32c"></a>Question 5 · ID b613f32c

*Domain: Data Analysis and Presentation*

You are a data analyst using a BigQuery Colab Enterprise notebook to study 24 months of monthly subscription revenue. The product team wants to understand how revenue has changed over the full period and whether growth is accelerating or slowing. Which chart type should you choose in your visualization cell to best answer this question?

- **A.** A scatter plot that plots monthly revenue against the number of active users.
- **B.** A pie chart that shows each month's revenue as a slice of the 24-month total.
- **C.** A grouped bar chart that places one bar for every individual customer per month.
- **D.** A line chart with the month on the x-axis and revenue on the y-axis.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Incorrect because a scatter plot reveals the relationship between two numeric variables, not how a single metric trends across a continuous time period. Reference: <https://docs.cloud.google.com/colab/docs/visualization-cells>
- **B.** Incorrect because a pie chart communicates each part's share of a whole at a single point and cannot show how a value changes or trends over time. Reference: <https://docs.cloud.google.com/colab/docs/visualization-cells>
- **C.** Incorrect because plotting each customer individually creates excessive detail and obscures the overall revenue trend the product team needs to see. Reference: <https://docs.cloud.google.com/colab/docs/visualization-cells>
- **D.** Correct because a line chart connects sequential values over time, making it the clearest way to reveal trends, acceleration, or slowdown across the 24-month period. Reference: <https://docs.cloud.google.com/colab/docs/visualization-cells>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDP%20b613f32c%5D%20You%20are%20a%20data%20analyst%20using%20a%20BigQuery%20Colab%20Enterprise%20not&exam=DP&question=b613f32c>)

</details>

## <a id="q-e7784241"></a>Question 6 · ID e7784241

*Domain: Data Analysis and Presentation*

You have created a Looker dashboard and want to enable your team to schedule deliveries of the dashboard to external partners whose email domain is different from your company's domain. What does the Looker admin need to configure?

- **A.** Configure a webhook destination and send the dashboard data to an external endpoint.
- **B.** Create Looker user accounts for each external partner with limited view-only access.
- **C.** Add the external partners' email domain to the Email Domain Allowlist for Scheduled Content.
- **D.** Grant the see\_schedules permission to all users who need to send external deliveries.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Incorrect because webhooks are an alternative delivery destination, not a method for enabling email delivery to external domains. The Email Domain Allowlist is the correct configuration for enabling email deliveries to external domains. Reference: <https://cloud.google.com/looker/docs/scheduling-and-sending-dashboards>
- **B.** Incorrect because this approach would make the partners internal Looker users, not external recipients. Creating accounts for external partners adds administrative overhead and may grant more access than necessary for simply receiving scheduled reports. Reference: <https://cloud.google.com/looker/docs/configuring-deliveries>
- **C.** Correct because the Email Domain Allowlist for Scheduled Content allows Looker admins to define which external email domains users can deliver content to. By adding the partners' domain to this allowlist, users can schedule deliveries to those external email addresses. Reference: <https://cloud.google.com/looker/docs/admin-panel-general-settings>
- **D.** Incorrect because the see\_schedules permission allows users to view all schedules on the Looker instance from the Admin panel, but it does not control the ability to send content to external email domains. Reference: <https://cloud.google.com/looker/docs/configuring-deliveries>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDP%20e7784241%5D%20You%20have%20created%20a%20Looker%20dashboard%20and%20want%20to%20enable%20your%20&exam=DP&question=e7784241>)

</details>

## <a id="q-374571dc"></a>Question 7 · ID 374571dc

*Domain: Data Pipeline Orchestration*

A data engineer is designing a basic pipeline in which large volumes of already-structured event data must be aggregated and enriched. The team wants the transformations to run on the same engine that stores the data so they do not have to move data to a separate processing cluster. Which approach and reasoning is correct?

- **A.** Apply an ETL approach, because BigQuery's SQL engine cannot perform aggregations or enrichment on data that has already been loaded.
- **B.** Apply an ETL approach, because transformations must always run on a dedicated cluster such as Dataproc before the data is loaded into BigQuery.
- **C.** Apply an ELT approach, because BigQuery cannot load any raw data until it has first been transformed by Dataflow.
- **D.** Apply an ELT approach, because the data can be loaded into BigQuery and transformed in place with its SQL engine, avoiding a separate processing cluster.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Incorrect because BigQuery's SQL engine is fully capable of aggregating and enriching loaded data, so the stated reasoning is false. Reference: <https://cloud.google.com/bigquery/docs/scheduling-queries>
- **B.** Incorrect because transformations do not always require a dedicated cluster; BigQuery can transform structured data after loading, which is exactly what the team wants. Reference: <https://cloud.google.com/dataflow/docs/concepts/dataflow-templates>
- **C.** Incorrect because the reasoning is wrong and contradicts ELT; BigQuery can load raw data directly without a prior Dataflow transformation. Reference: <https://cloud.google.com/bigquery/docs/batch-loading-data>
- **D.** Correct because ELT loads the structured data into BigQuery and uses BigQuery's SQL engine to aggregate and enrich it, keeping transformation and storage on the same engine as the team requires. Reference: <https://cloud.google.com/architecture/dw2bq/dw-bq-data-pipelines>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDP%20374571dc%5D%20A%20data%20engineer%20is%20designing%20a%20basic%20pipeline%20in%20which%20large&exam=DP&question=374571dc>)

</details>

## <a id="q-f966b164"></a>Question 8 · ID f966b164

*Domain: Data Management*

Your team runs a Dataproc cluster in the us-central1 region that processes intermediate analytics data stored in Cloud Storage. The data can be easily regenerated if it is lost, and your priority is to minimize both storage cost and read latency between the cluster and the bucket. Which Cloud Storage location type should you choose for the bucket?

- **A.** Create a dual-region bucket that spans us-central1 and us-east1 to add geo-redundancy.
- **B.** Create a multi-region bucket in the US to maximize availability for the cluster.
- **C.** Create a regional bucket in us-east1, a different region from the Dataproc cluster.
- **D.** Create a regional bucket in us-central1, the same region where the Dataproc cluster runs.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Incorrect because dual-region storage costs more and is intended for resilience against a regional outage, which is unnecessary for data that can be regenerated. Reference: <https://cloud.google.com/storage/docs/locations>
- **B.** Incorrect because multi-region storage is designed for serving content to widely distributed users at a higher cost, and it does not minimize latency to a cluster in one specific region. Reference: <https://cloud.google.com/storage/docs/availability-durability>
- **C.** Incorrect because placing the bucket in a different region than the cluster adds cross-region read latency and potential egress, which conflicts with the low-latency, low-cost goal. Reference: <https://cloud.google.com/storage/docs/locations>
- **D.** Correct because a regional bucket stores data in a single region, offers the lowest storage cost, and co-locating it with the cluster in us-central1 minimizes read latency. Because the data can be regenerated, cross-region resilience is unnecessary. Reference: <https://cloud.google.com/storage/docs/locations>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDP%20f966b164%5D%20Your%20team%20runs%20a%20Dataproc%20cluster%20in%20the%20us-central1%20region%20&exam=DP&question=f966b164>)

</details>

## <a id="q-e6dc2a4c"></a>Question 9 · ID e6dc2a4c

*Domain: Data Analysis and Presentation*

Your finance department needs a monthly revenue report that captures the state of a large BigQuery transactions table on the first day of each month. The report must be stored as a static, point-in-time table so prior months remain unchanged for auditing, even as the source table continues to receive late corrections. What should you do?

- **A.** Create a materialized view on the aggregation so BigQuery automatically maintains a monthly snapshot in the destination table.
- **B.** Create a materialized view on the transactions table and query it on the first day of each month to read the monthly totals.
- **C.** Configure a scheduled query that overwrites a single destination table with the latest aggregated results on the first day of each month.
- **D.** Configure a scheduled query that runs on the first day of each month and writes the aggregated results to a dated destination table.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Incorrect because a materialized view stays consistent with the base table and incrementally reflects later changes, so it cannot freeze an immutable monthly snapshot; late corrections would alter the reported results. Reference: <https://cloud.google.com/bigquery/docs/materialized-views-intro>
- **B.** Incorrect because querying a materialized view always returns results consistent with the latest base-table state, so the audited historical values would change whenever corrections are applied to the source data. Reference: <https://cloud.google.com/bigquery/docs/materialized-views-use>
- **C.** Incorrect because overwriting one table each month discards the prior months' immutable records that the audit requirement depends on, leaving only the most recent snapshot available. Reference: <https://cloud.google.com/bigquery/docs/scheduling-queries>
- **D.** Correct because scheduled queries run on a recurring basis at a defined time and write results to a destination table that you can parameterize by run date, producing immutable point-in-time snapshots that remain unchanged for auditing even as the source is later corrected. Reference: <https://cloud.google.com/bigquery/docs/scheduling-queries>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDP%20e6dc2a4c%5D%20Your%20finance%20department%20needs%20a%20monthly%20revenue%20report%20that%20&exam=DP&question=e6dc2a4c>)

</details>

## <a id="q-37c71c9c"></a>Question 10 · ID 37c71c9c

*Domain: Data Management*

Your organization is implementing a data lake on Cloud Storage for multiple business units. You need to ensure that access control is simplified and consistent, while also enabling the use of IAM Conditions to restrict access based on object attributes. You want to use the Google-recommended approach. What should you do?

- **A.** Use the project-level basic Viewer role to grant read access to all business units.
- **B.** Create signed URLs for all objects and share them with the business units.
- **C.** Use fine-grained access control and set ACLs on individual objects to control access.
- **D.** Enable uniform bucket-level access on the bucket and use IAM policies to manage permissions.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Incorrect because basic roles grant broad permissions across all Google Cloud services, not just Cloud Storage. Google recommends minimizing the use of basic roles and using predefined roles for more granular access control. Reference: <https://cloud.google.com/storage/docs/access-control/iam-roles>
- **B.** Incorrect because signed URLs provide time-limited access to specific objects and are not designed for ongoing access control management across a data lake. They do not support IAM Conditions for attribute-based restrictions. Reference: <https://cloud.google.com/storage/docs/access-control>
- **C.** Incorrect because fine-grained access control with ACLs does not support IAM Conditions. ACLs are a legacy access control system that adds complexity and increases the risk of unintended data exposure. Reference: <https://cloud.google.com/storage/docs/uniform-bucket-level-access>
- **D.** Correct because uniform bucket-level access allows you to use IAM alone to manage permissions consistently across all objects. IAM Conditions can only be used when uniform bucket-level access is enabled, and this approach simplifies access control by disabling ACLs. Reference: <https://cloud.google.com/storage/docs/uniform-bucket-level-access>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDP%2037c71c9c%5D%20Your%20organization%20is%20implementing%20a%20data%20lake%20on%20Cloud%20Stora&exam=DP&question=37c71c9c>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Google. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← GCP exams](../README.md) · [All exams](../../README.md)
