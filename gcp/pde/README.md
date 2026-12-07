[← GCP exams](../README.md) · [All exams](../../README.md)

# GCP PDE: Professional Data Engineer — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [20 more free questions and the full practice exam](<https://nex-arc-learning.com/gcp/pde>)

## <a id="q-e7678601"></a>Question 1 · ID e7678601

*Domain: Designing data processing systems*

Your organization runs batch analytics jobs daily at 6 AM that require data from Azure Blob Storage. You need to configure Storage Transfer Service to transfer new and updated files from Azure to Cloud Storage before the analytics jobs start. The transfer should run automatically every day and only transfer files modified in the last 24 hours to minimize data transfer. What should you do?

- **A.** Create a scheduled transfer job with a daily recurring schedule starting at 4 AM, and configure a 'modified after' filter with a relative time of 24 hours.
- **B.** Configure a transfer job to run every hour to ensure the freshest data is available, and let Cloud Storage lifecycle policies manage duplicate objects.
- **C.** Create a one-time transfer job and use Cloud Scheduler to create a new job every day at 4 AM with the appropriate time filters.
- **D.** Create an event-driven transfer from Azure Blob Storage that continuously monitors for changes and transfers files immediately.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct because Storage Transfer Service supports recurring schedules with daily frequency, and you can use time-based object conditions to filter objects by their last modified time. Setting the job to run at 4 AM with a relative 'modified after' filter ensures new data is available before the 6 AM analytics jobs and only transfers files changed in the specified window. Reference: <https://cloud.google.com/storage-transfer/docs/create-transfers>
- **B.** Incorrect because running transfers every hour is excessive for daily analytics workloads and increases operational costs. Additionally, lifecycle policies don't manage duplicate objects from repeated transfers - they manage storage classes and object deletion. Reference: <https://cloud.google.com/storage-transfer/docs/create-transfers>
- **C.** Incorrect because Storage Transfer Service natively supports recurring schedules without needing Cloud Scheduler. Creating new jobs daily adds unnecessary complexity and doesn't maintain transfer history in a single job. Reference: <https://cloud.google.com/storage-transfer/docs/schedule-transfer-jobs>
- **D.** Incorrect because while event-driven transfers provide near-real-time replication, the question specifically asks for a batch transfer pattern that runs daily before analytics jobs. Event-driven transfers also require additional Azure Event Grid and Storage Queue configuration. Reference: <https://cloud.google.com/storage-transfer/docs/event-driven-azure>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPDE%20e7678601%5D%20Your%20organization%20runs%20batch%20analytics%20jobs%20daily%20at%206%20AM%20th&exam=PDE&question=e7678601>)

</details>

## <a id="q-d14d3141"></a>Question 2 · ID d14d3141

*Domain: Storing the data*

A retail company is migrating their on-premises PostgreSQL database to Google Cloud. The database handles 200 transactions per second during peak hours, stores 500 GB of data, and serves users in a single geographic region. The company wants to minimize costs while maintaining PostgreSQL compatibility and achieving 99.99% availability. Which database service should you recommend?

- **A.** Cloud SQL for PostgreSQL Enterprise Plus edition with high availability enabled.
- **B.** Cloud SQL for PostgreSQL Enterprise edition with a cross-region read replica for disaster recovery.
- **C.** Cloud Spanner with PostgreSQL interface in a regional configuration.
- **D.** Cloud Spanner with GoogleSQL dialect in a regional configuration.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct because Cloud SQL for PostgreSQL provides full PostgreSQL compatibility, supports the required transaction volume, and offers 99.99% SLA with Enterprise Plus edition and high availability. For single-region workloads with moderate transaction rates, Cloud SQL is more cost-effective than Spanner while meeting all requirements. Reference: <https://cloud.google.com/sql/docs/postgres/availability>
- **B.** Incorrect because Cloud SQL Enterprise edition with HA offers 99.95% SLA excluding maintenance, not 99.99%. A cross-region read replica does not improve the availability SLA of the primary instance. Enterprise Plus edition is required for 99.99% availability. Reference: <https://cloud.google.com/sql/sla>
- **C.** Incorrect because although Spanner offers a PostgreSQL interface, it is not fully PostgreSQL compatible. Spanner's PostgreSQL interface provides familiarity and portability but does not support all PostgreSQL features. For a single-region workload requiring full PostgreSQL compatibility, Cloud SQL is the recommended choice. Reference: <https://cloud.google.com/blog/topics/developers-practitioners/postgresql-interface-adds-familiarity-and-portability-cloud-spanner>
- **D.** Incorrect because while Spanner regional configurations offer 99.99% availability, Spanner uses GoogleSQL or PostgreSQL dialect that is not fully compatible with PostgreSQL. Additionally, for a 200 TPS workload in a single region, Spanner would be significantly more expensive than Cloud SQL without providing additional benefits. Reference: <https://cloud.google.com/spanner/docs/instance-configurations>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPDE%20d14d3141%5D%20A%20retail%20company%20is%20migrating%20their%20on-premises%20PostgreSQL%20d&exam=PDE&question=d14d3141>)

</details>

## <a id="q-7f4f7c74"></a>Question 3 · ID 7f4f7c74

*Domain: Storing the data*

Your financial services company runs a Dataflow batch pipeline that reads large uncompressed text files from Cloud Storage, processes them, and writes results to BigQuery. The pipeline is taking longer than expected to complete. You need to optimize the read performance while maintaining data integrity. What should you do?

- **A.** Convert all files to JSON format with one record per file to ensure maximum parallelism across workers.
- **B.** Increase the number of workers in the Dataflow job without changing the file format to achieve better parallelism.
- **C.** Compress all files using GZIP before processing to reduce the amount of data that needs to be read from Cloud Storage.
- **D.** Ensure files remain uncompressed and use the TextIO connector, which can read sub-ranges of each file in parallel across multiple workers.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Incorrect because creating one record per file would generate an excessive number of small files, which increases overhead and degrades performance. JSON also does not support sub-range splitting like uncompressed text files do, so this would not improve parallelism. Reference: <https://cloud.google.com/dataflow/docs/guides/read-from-cloud-storage>
- **B.** Incorrect because simply adding more workers will not improve parallelism if the files are compressed or if there are very few input files. The number of files and their compressibility directly impact how work can be distributed. Workers may remain idle if work cannot be split. Reference: <https://cloud.google.com/dataflow/docs/guides/read-from-cloud-storage>
- **C.** Incorrect because while compression reduces storage costs and network transfer, compressed files cannot be split for parallel reading by Dataflow. Each compressed file must be read by a single worker from start to finish, which limits parallelism and can create bottlenecks. Reference: <https://cloud.google.com/dataflow/docs/guides/read-from-cloud-storage>
- **D.** Correct because the TextIO and AvroIO connectors support two levels of parallelism: individual files are keyed separately so multiple workers can read them, and if files are uncompressed, the connector can read sub-ranges of each file separately, leading to very high parallelism. This splitting is only possible for uncompressed files where each line is a meaningful record. Reference: <https://cloud.google.com/dataflow/docs/guides/read-from-cloud-storage>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPDE%207f4f7c74%5D%20Your%20financial%20services%20company%20runs%20a%20Dataflow%20batch%20pipeli&exam=PDE&question=7f4f7c74>)

</details>

## <a id="q-ed092036"></a>Question 4 · ID ed092036

*Domain: Ingesting and processing the data*

Your company has two data pipelines orchestrated in Cloud Composer. Pipeline A processes raw data and stores results in Cloud Storage. Pipeline B must only start after Pipeline A completes successfully. You want to implement this dependency using Google-recommended practices while minimizing operational overhead. What should you do?

- **A.** Use TriggerDagRunOperator at the end of DAG A to trigger DAG B, and set the child DAG schedule\_interval to None.
- **B.** Use SubDAGOperator in DAG A to run DAG B as a nested workflow within the same DAG run.
- **C.** Use the BranchPythonOperator to conditionally execute DAG B tasks based on the completion status of DAG A.
- **D.** Create a single DAG that contains all tasks from both pipelines connected with direct task dependencies.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct because TriggerDagRunOperator is the recommended approach for DAG-to-DAG dependencies when you want DAG B to trigger after DAG A completes. Setting schedule\_interval to None ensures the child DAG only runs when explicitly triggered. Reference: <https://cloud.google.com/composer/docs/composer-2/group-tasks-inside-dags>
- **B.** Incorrect because SubDAGs were deprecated in Airflow 2.0 due to performance and functional issues. Google recommends avoiding SubDAGs and using TaskGroups or TriggerDagRunOperator instead. Reference: <https://cloud.google.com/blog/products/data-analytics/optimize-cloud-composer-via-better-airflow-dags>
- **C.** Incorrect because BranchPythonOperator is used for conditional branching within a single DAG, not for cross-DAG dependencies. TriggerDagRunOperator is the appropriate operator for triggering another DAG after completion. Reference: <https://docs.cloud.google.com/composer/docs/composer-3/write-dags>
- **D.** Incorrect because merging unrelated pipelines into a single large DAG reduces maintainability and makes it harder to manage scheduling and retries. TriggerDagRunOperator provides better modularity while maintaining the dependency. Reference: <https://cloud.google.com/composer/docs/composer-2/group-tasks-inside-dags>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPDE%20ed092036%5D%20Your%20company%20has%20two%20data%20pipelines%20orchestrated%20in%20Cloud%20Co&exam=PDE&question=ed092036>)

</details>

## <a id="q-556a8ae4"></a>Question 5 · ID 556a8ae4

*Domain: Preparing and using data for analysis*

Your data governance team requires that all BigQuery tables used for executive dashboards pass data quality checks across multiple quality dimensions before consumption. The team wants to monitor quality trends and receive alerts when quality scores fall below acceptable levels. You need to implement this using Dataplex. What should you do?

- **A.** Create data quality scans without dimension mapping to simplify rule management, run scans on-demand before each dashboard update, and review results manually in the Console.
- **B.** Use Cloud Monitoring to create custom metrics for each data quality check, build alerting policies based on metric thresholds, and use Looker Studio to track trends.
- **C.** Export all BigQuery data to Cloud Storage, run Dataflow pipelines to compute quality metrics, store results in Bigtable for real-time access, and configure Pub/Sub for alerting.
- **D.** Create data quality scans with rules mapped to dimensions like Completeness and Validity, configure scheduled runs, export results to BigQuery for trend analysis, and set up email notifications for low quality scores.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Incorrect because without dimension mapping, you lose the ability to aggregate results by quality dimensions for monitoring and reporting. On-demand scanning and manual review do not meet the requirements for automated monitoring and alerting. Reference: <https://cloud.google.com/dataplex/docs/auto-data-quality-overview>
- **B.** Incorrect because while Cloud Monitoring can be used for alerting, Dataplex provides built-in data quality dimensions, scoring, and email notification capabilities specifically designed for data quality monitoring. Creating custom metrics bypasses these integrated features. Reference: <https://cloud.google.com/dataplex/docs/auto-data-quality-overview>
- **C.** Incorrect because this approach is overly complex and does not leverage Dataplex built-in data quality features. Dataplex provides serverless data quality scanning, dimension-based scoring, trend analysis, and alerting without requiring data movement or additional infrastructure. Reference: <https://cloud.google.com/dataplex/docs/auto-data-quality-overview>
- **D.** Correct because Dataplex requires every data quality rule to be associated with a dimension for aggregated monitoring and alerting. Data quality scores are reported at overall, column, and dimension levels. Results can be exported to BigQuery for dashboards, and email notifications alert stakeholders when quality scores fall below thresholds. Reference: <https://cloud.google.com/dataplex/docs/auto-data-quality-overview>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPDE%20556a8ae4%5D%20Your%20data%20governance%20team%20requires%20that%20all%20BigQuery%20tables%20&exam=PDE&question=556a8ae4>)

</details>

## <a id="q-8a6a1272"></a>Question 6 · ID 8a6a1272

*Domain: Maintaining and automating data workloads*

Your data engineering team needs to create a log-based metric to track the count of Dataproc job failures across all clusters in your project. The metric should enable alerting when failures exceed a threshold. The team wants to count jobs that fail due to memory pressure. Which log-based metric filter should you configure?

- **A.** resource.type='cloud\_dataproc\_job' severity&gt;=ERROR
- **B.** logName:'logs/google.dataproc.oom-killer' jsonPayload.message:'memory pressure'
- **C.** resource.type='cloud\_dataproc\_cluster' jsonPayload.message:'A process is killed due to memory pressure'
- **D.** metric.type='dataproc.googleapis.com/cluster/job/failed\_count' resource.type='cloud\_dataproc\_cluster'

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Incorrect because while this filter captures job logs with ERROR severity, it does not specifically filter for memory pressure failures and would include all error types, making alerting less precise. Reference: <https://cloud.google.com/dataproc/docs/guides/logging>
- **B.** Incorrect because while google.dataproc.oom-killer logs exist, the correct filter uses resource.type for the log-based metric and the specific message pattern from cluster logs rather than filtering solely on logName. Reference: <https://cloud.google.com/dataproc/docs/support/troubleshoot-oom-errors>
- **C.** Correct because this filter matches Dataproc cluster logs and the specific message pattern written when Dataproc Memory Protection terminates a job due to memory pressure. Log-based counter metrics using this filter will count these occurrences for alerting. Reference: <https://cloud.google.com/dataproc/docs/support/troubleshoot-oom-errors>
- **D.** Incorrect because this is a Cloud Monitoring metric filter used for metric-based alerting, not a log-based metric filter. Log-based metrics use the Logging query language on log entries. Reference: <https://cloud.google.com/logging/docs/logs-based-metrics>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPDE%208a6a1272%5D%20Your%20data%20engineering%20team%20needs%20to%20create%20a%20log-based%20metri&exam=PDE&question=8a6a1272>)

</details>

## <a id="q-addc55df"></a>Question 7 · ID addc55df

*Domain: Maintaining and automating data workloads*

You have configured multiple Object Lifecycle Management rules on a Cloud Storage bucket. One rule transitions objects to Nearline storage after 30 days, and another rule transitions objects to Coldline storage after 30 days. Both rules have identical conditions. You need to understand which action will be applied to objects that match both rules. What happens to objects that satisfy both lifecycle rules simultaneously?

- **A.** The SetStorageClass action that transitions objects to Nearline storage is applied because Nearline is a warmer storage class with faster access.
- **B.** The SetStorageClass action that transitions objects to Coldline storage is applied because it has the lowest at-rest storage pricing.
- **C.** Both SetStorageClass actions are applied in the order they appear in the lifecycle configuration.
- **D.** Neither action is applied because conflicting lifecycle rules are invalid and cause an error when the lifecycle configuration is saved.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Incorrect because when multiple SetStorageClass actions match, Cloud Storage prioritizes the transition to the storage class with the lowest at-rest storage cost, not the one with fastest access or warmest tier. Coldline has lower at-rest pricing than Nearline. Reference: <https://cloud.google.com/storage/docs/lifecycle>
- **B.** Correct because when multiple lifecycle rules have their conditions satisfied simultaneously for a single object, Cloud Storage performs only one action. For SetStorageClass actions, the action that switches the object to the storage class with the lowest at-rest storage pricing takes precedence. Coldline has lower at-rest storage costs than Nearline, so the Coldline transition is applied. Reference: <https://cloud.google.com/storage/docs/lifecycle>
- **C.** Incorrect because Cloud Storage does not apply multiple actions sequentially when conditions are met simultaneously. Only one action is performed based on precedence rules. The order of rules in the configuration does not determine which action is applied. Reference: <https://cloud.google.com/storage/docs/lifecycle>
- **D.** Incorrect because having multiple rules with the same conditions is not invalid. Cloud Storage handles this situation by applying the action associated with only one rule based on defined precedence rules. The configuration is accepted without error. Reference: <https://cloud.google.com/storage/docs/lifecycle>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPDE%20addc55df%5D%20You%20have%20configured%20multiple%20Object%20Lifecycle%20Management%20rul&exam=PDE&question=addc55df>)

</details>

## <a id="q-5f31f88f"></a>Question 8 · ID 5f31f88f

*Domain: Preparing and using data for analysis*

Your organization wants to implement IAM Conditions on a Cloud Storage bucket to restrict data analyst access to specific object prefixes based on department codes. When you attempt to add conditional bindings to the bucket's IAM policy, the operation fails. What is the most likely cause of this issue?

- **A.** Uniform bucket-level access is not enabled on the bucket, which is required before adding IAM Conditions at the bucket level.
- **B.** The IAM policy version is set to 1 instead of version 3, which prevents conditional bindings from being saved.
- **C.** The service account creating the conditional binding lacks the iam.serviceAccountTokenCreator role.
- **D.** The bucket is using the Archive storage class, which does not support IAM Conditions.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct because IAM Conditions at the bucket level require uniform bucket-level access to be enabled. When uniform bucket-level access is disabled, ACLs are active and can conflict with IAM Conditions. You must enable uniform bucket-level access before adding conditional bindings. Reference: <https://cloud.google.com/storage/docs/uniform-bucket-level-access>
- **B.** Incorrect because while policy version 3 is required for IAM Conditions, attempting to add a condition with the wrong version would result in a different error. The prerequisite of enabling uniform bucket-level access must be met first. Reference: <https://cloud.google.com/storage/docs/access-control/iam>
- **C.** Incorrect because the iam.serviceAccountTokenCreator role is required for creating signed URLs, not for managing IAM Conditions on buckets. Managing bucket IAM policies requires the storage.admin role or equivalent permissions. Reference: <https://cloud.google.com/storage/docs/access-control/using-iam-permissions>
- **D.** Incorrect because IAM Conditions are supported on buckets regardless of storage class. Storage class affects storage costs and retrieval times but does not impact IAM functionality. Reference: <https://cloud.google.com/storage/docs/access-control/iam>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPDE%205f31f88f%5D%20Your%20organization%20wants%20to%20implement%20IAM%20Conditions%20on%20a%20Clo&exam=PDE&question=5f31f88f>)

</details>

## <a id="q-095bb738"></a>Question 9 · ID 095bb738

*Domain: Designing data processing systems*

A data engineering team is using Datastream to replicate data from a MySQL database to BigQuery. They need to maintain a complete audit trail of all changes including inserts, updates, and deletes for compliance purposes, while also having access to the current state of data for operational reporting. Which approach should the team implement?

- **A.** Configure a single Datastream stream using append-only write mode and create materialized views in BigQuery to show the current state for operational reporting.
- **B.** Configure a single Datastream stream using merge write mode and enable BigQuery time-travel queries to access historical data for audit purposes.
- **C.** Enable Change Data Capture logging in MySQL and configure a single Datastream stream using merge mode, then query the MySQL binary logs directly for audit purposes.
- **D.** Create two Datastream streams from the same MySQL source: one stream using append-only write mode for the audit trail, and another stream using merge write mode for operational reporting.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Incorrect because while append-only mode preserves change history, creating materialized views to reconstruct current state from append-only data would be complex and require custom logic to handle UPDATE and DELETE operations. Using merge mode directly provides the current state more efficiently. Reference: <https://cloud.google.com/datastream/docs/configure-bigquery-destination>
- **B.** Incorrect because BigQuery time-travel only provides access to data up to 7 days in the past by default (configurable to a maximum of 7 days), which is insufficient for compliance audit trails that typically require longer retention. Append-only mode is specifically designed to retain historical changes. Reference: <https://cloud.google.com/datastream/docs/configure-bigquery-destination>
- **C.** Incorrect because querying MySQL binary logs directly for audit purposes requires managing log retention, is operationally complex, and doesn't leverage BigQuery's analytics capabilities. The append-only mode in Datastream is specifically designed to maintain change history in BigQuery. Reference: <https://cloud.google.com/datastream/docs/configure-bigquery-destination>
- **D.** Correct because append-only mode records all changes as new rows in BigQuery, preserving the complete history of INSERT, UPDATE-INSERT, UPDATE-DELETE, and DELETE events for audit purposes. The merge mode maintains an up-to-date replica of the source tables by applying changes, which is ideal for operational reporting. Running two streams from the same source allows both requirements to be met. Reference: <https://cloud.google.com/datastream/docs/configure-bigquery-destination>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPDE%20095bb738%5D%20A%20data%20engineering%20team%20is%20using%20Datastream%20to%20replicate%20dat&exam=PDE&question=095bb738>)

</details>

## <a id="q-a6e7fb3f"></a>Question 10 · ID a6e7fb3f

*Domain: Ingesting and processing the data*

Your data engineering team manages a streaming Dataflow pipeline that processes financial transactions. You need to be alerted immediately when specific security-related events occur in the pipeline logs, such as unauthorized access attempts. These events are rare but critical, and you need the alert to include information extracted from the log entry, such as the source IP address. What should you do?

- **A.** Create a log-based alerting policy with a query filter matching the security events and use the Monitoring API to configure label extraction from matching log entries.
- **B.** Create a user-defined counter log-based metric to count security events and configure an alerting policy to trigger when the count exceeds zero.
- **C.** Configure a logging exclusion filter to route security events to a separate log bucket and enable email notifications on that bucket.
- **D.** Create a SQL-based alerting policy that queries the log bucket for security events and aggregates them by source IP address.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct because log-based alerting policies are designed for monitoring individual log entries that are rare and important. When configured through the Monitoring API, log-based alerting policies can extract labels from the log entry that triggers the alert, which is useful for including contextual information like IP addresses in notifications. Reference: <https://cloud.google.com/logging/docs/alerting/log-based-alerts>
- **B.** Incorrect because alerting policies that monitor log-based metrics cannot extract data from log entries. While this approach would alert on the occurrence of events, it cannot include extracted fields like IP addresses in the notification. Reference: <https://cloud.google.com/logging/docs/logs-based-metrics/charts-and-alerts>
- **C.** Incorrect because log buckets do not have built-in notification capabilities based on log contents. Exclusion filters are used to prevent logs from being stored, not for alerting purposes. Reference: <https://cloud.google.com/logging/docs/routing/overview>
- **D.** Incorrect because while SQL-based alerting policies can query logs and perform aggregations, they require log buckets to be upgraded to use Log Analytics and linked to BigQuery. This approach is better suited for complex pattern analysis rather than immediate alerting on individual log entries. Reference: <https://cloud.google.com/logging/docs/alerting/monitoring-logs>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPDE%20a6e7fb3f%5D%20Your%20data%20engineering%20team%20manages%20a%20streaming%20Dataflow%20pipe&exam=PDE&question=a6e7fb3f>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Google. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← GCP exams](../README.md) · [All exams](../../README.md)
