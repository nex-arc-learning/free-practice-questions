[← GCP exams](../README.md) · [All exams](../../README.md)

# GCP PCDE: Professional Database Engineer — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [20 more free questions and the full practice exam](<https://nex-arc-learning.com/gcp/pcde>)

## <a id="q-57e16c51"></a>Question 1 · ID 57e16c51

*Domain: Migrate data solutions*

Your company uses Cloud SQL Enterprise Plus edition for PostgreSQL with a primary instance in us-east1 and a designated DR replica in us-west2. After testing your disaster recovery procedures, you want to return the deployment to its original state with the original primary back in us-east1 without any data loss. What operation should you perform?

- **A.** Promote the replica in us-east1 to a standalone instance, which automatically re-establishes the replication relationship with the current primary in us-west2.
- **B.** Delete the DR replica in us-east1 and create a new DR replica from the current primary, which will restore the original topology with proper replication configuration.
- **C.** Perform a switchover operation, which reverses the roles of the primary instance and DR replica with zero data loss by waiting for the replica to catch up before completing the role reversal.
- **D.** Perform a replica failover operation, which promotes the DR replica while maintaining the replication relationship and automatically reconfigures the old primary as a replica.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Incorrect. Standard replica promotion creates a standalone instance and breaks the replication relationship permanently. It does not maintain any connection with the former primary. Advanced DR switchover is required to reverse roles while preserving the DR topology. Reference: <https://cloud.google.com/sql/docs/postgres/replication/cross-region-replicas>
- **B.** Incorrect. This approach would not restore the original topology because it would create a new replica from the current primary (us-west2), keeping us-west2 as primary. Additionally, deleting and recreating involves downtime and data synchronization overhead. Switchover preserves the topology and ensures zero data loss. Reference: <https://cloud.google.com/sql/docs/postgres/use-advanced-disaster-recovery>
- **C.** Correct. Switchover lets you reverse the roles of the primary instance and DR replica with zero data loss. The primary remains in read-only mode until the DR replica catches up with all replication updates. After synchronization, the DR replica becomes the primary and the previous primary becomes the new DR replica. This is ideal for returning to the original state after DR testing. Reference: <https://cloud.google.com/sql/docs/postgres/use-advanced-disaster-recovery>
- **D.** Incorrect. While replica failover does promote the DR replica and convert the old primary to a replica, it can result in data loss if the DR replica experiences replication lag at the time of failover. Switchover is the correct choice when zero data loss is required and the primary region is available. Reference: <https://cloud.google.com/sql/docs/postgres/use-advanced-disaster-recovery>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPCDE%2057e16c51%5D%20Your%20company%20uses%20Cloud%20SQL%20Enterprise%20Plus%20edition%20for%20Post&exam=PCDE&question=57e16c51>)

</details>

## <a id="q-995148d7"></a>Question 2 · ID 995148d7

*Domain: Design innovative, scalable, and highly available cloud database solutions*

Your company runs mixed analytical workloads in BigQuery with varying demand throughout the day. Critical ETL jobs run overnight with predictable slot requirements, while ad-hoc BI queries occur during business hours with unpredictable demand. You want to optimize costs while ensuring reliable ETL performance. How should you configure your reservations?

- **A.** Create a single reservation with zero baseline slots and rely entirely on autoscaling to handle both ETL and BI workloads throughout the day.
- **B.** Create two separate reservations with baseline slots only - one sized for peak ETL demand and another sized for maximum expected BI query demand.
- **C.** Create a reservation with baseline slots sufficient for overnight ETL workloads and configure autoscaling slots for business hours burst capacity.
- **D.** Create a reservation sized for maximum expected demand and enable idle slot sharing between projects to utilize unused capacity efficiently.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Incorrect because a zero baseline configuration provides no performance guarantee for critical ETL workloads. Autoscaling depends on capacity availability and could result in unpredictable or degraded query speeds for time-sensitive jobs. Reference: <https://cloud.google.com/bigquery/docs/reservations-workload-management>
- **B.** Incorrect because using only baseline slots for variable workloads results in over-provisioning during low-demand periods. You would pay for baseline slots whether used or not, increasing costs during periods of low BI query activity. Reference: <https://cloud.google.com/bigquery/docs/reservations-workload-management>
- **C.** Correct because baseline slots are guaranteed and always available, which is ideal for predictable ETL workloads. Autoscaling slots provide elasticity for variable BI query demand during business hours without paying for idle capacity. Baseline slots must be fully utilized before autoscaling activates, ensuring cost efficiency. Reference: <https://docs.cloud.google.com/bigquery/docs/slots#slot-autoscaling>
- **D.** Incorrect because sizing for maximum demand results in significant over-provisioning during normal operations. While idle slot sharing helps within an organization, it does not reduce costs of over-provisioned baseline slots. Reference: <https://docs.cloud.google.com/bigquery/docs/slots#slot-autoscaling>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPCDE%20995148d7%5D%20Your%20company%20runs%20mixed%20analytical%20workloads%20in%20BigQuery%20wit&exam=PCDE&question=995148d7>)

</details>

## <a id="q-55e5b5df"></a>Question 3 · ID 55e5b5df

*Domain: Design innovative, scalable, and highly available cloud database solutions*

Your application occasionally shows sessions being deleted by Cloud Spanner with NOT\_FOUND errors. The application has variable traffic patterns with periods of low activity. What is the most likely cause and recommended solution?

- **A.** The Spanner database service deleted sessions that were idle for more than 1 hour. Configure the keep-alive interval to send periodic requests to keep sessions active.
- **B.** The application has session leaks preventing new sessions from being created. Enable stack trace tracking to identify the leaking code.
- **C.** The session pool MaxSessions limit was exceeded causing the oldest sessions to be evicted. Increase the MaxSessions configuration value.
- **D.** The sessions exceeded the 7-day rotation period for multiplexed sessions. Disable multiplexed sessions to use regular session pooling.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct. The Spanner database service can delete a session when it is idle for more than 1 hour. Sessions should be kept alive by sending periodic requests, such as a dummy query 'Select 1'. The keep-alive interval should be less than 60 minutes; the default is 30 minutes. Reference: <https://cloud.google.com/spanner/docs/sessions>
- **B.** Incorrect. Session leaks would cause requests to wait indefinitely or fail with RESOURCE\_EXHAUSTED, not NOT\_FOUND errors. NOT\_FOUND errors specifically indicate sessions were deleted server-side, typically due to inactivity. Reference: <https://cloud.google.com/spanner/docs/sessions>
- **C.** Incorrect. NOT\_FOUND errors indicate sessions were deleted by Spanner, not evicted by the client pool. The Spanner service deletes idle sessions after 1 hour, which is the likely cause during low activity periods. Reference: <https://cloud.google.com/spanner/docs/sessions>
- **D.** Incorrect. The 7-day rotation is automatic and handled by client libraries for multiplexed sessions. NOT\_FOUND errors during low activity periods indicate sessions idle for more than 1 hour being deleted by Spanner. Reference: <https://cloud.google.com/spanner/docs/sessions>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPCDE%2055e5b5df%5D%20Your%20application%20occasionally%20shows%20sessions%20being%20deleted%20b&exam=PCDE&question=55e5b5df>)

</details>

## <a id="q-f76a2a78"></a>Question 4 · ID f76a2a78

*Domain: Migrate data solutions*

You are designing a Bigtable deployment for a financial services application that requires the highest possible availability SLA. The application can tolerate eventual consistency. You need to configure the instance and app profiles to maximize the availability SLA. What should you do?

- **A.** Create a Bigtable instance with clusters in two zones within a single region, and configure app profiles to use multi-cluster routing with row-affinity enabled.
- **B.** Create a Bigtable instance with clusters in three different zones within the same region, and configure app profiles to use single-cluster routing with manual failover.
- **C.** Create a Bigtable instance with clusters in two different regions, and configure app profiles to use cluster group routing to restrict traffic to the nearest cluster.
- **D.** Create a Bigtable instance with clusters in three or more different regions, and configure app profiles to use multi-cluster routing to all clusters.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Incorrect. While this configuration provides automatic failover and a 99.99% SLA for instances with multi-cluster routing in fewer than three regions, it does not provide the highest possible availability SLA. For the maximum 99.999% SLA, you need clusters in three or more regions with multi-cluster routing. Reference: <https://cloud.google.com/bigtable/sla>
- **B.** Incorrect. Single-cluster routing provides only a 99.9% SLA regardless of how many clusters are in the instance because automatic failover is not enabled. To achieve higher availability SLAs, you must use multi-cluster routing, which enables automatic failover between clusters. Reference: <https://cloud.google.com/bigtable/sla>
- **C.** Incorrect. While cluster group routing is a form of multi-cluster routing that provides automatic failover, having clusters in only two regions limits the SLA to 99.99%. For the maximum 99.999% SLA, you need clusters in three or more different regions with multi-cluster routing enabled. Reference: <https://cloud.google.com/bigtable/sla>
- **D.** Correct. Bigtable instances with multi-cluster routing across three or more regions provide a 99.999% availability SLA. This is the highest availability tier offered by Bigtable. Multi-cluster routing enables automatic failover between clusters, and having clusters in multiple regions ensures continued availability even during a regional outage. Reference: <https://cloud.google.com/bigtable/sla>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPCDE%20f76a2a78%5D%20You%20are%20designing%20a%20Bigtable%20deployment%20for%20a%20financial%20serv&exam=PCDE&question=f76a2a78>)

</details>

## <a id="q-7f6e9548"></a>Question 5 · ID 7f6e9548

*Domain: Manage a solution that can span multiple database technologies*

You need to create an automated backup for a Cloud Spanner database using gcloud CLI and retain the backup for 30 days. The backup must complete asynchronously so the command returns immediately. Which gcloud command syntax is correct?

- **A.** gcloud spanner databases backup DATABASE\_ID --instance=INSTANCE\_ID --backup-name=BACKUP\_NAME --expiration-days=30 --async
- **B.** gcloud spanner backups create --name=BACKUP\_NAME --instance=INSTANCE\_ID --database=DATABASE\_ID --expire-time=30d --async
- **C.** gcloud spanner backups create BACKUP\_NAME --instance=INSTANCE\_ID --database=DATABASE\_ID --retention-days=30 --background
- **D.** gcloud spanner backups create BACKUP\_NAME --instance=INSTANCE\_ID --database=DATABASE\_ID --retention-period=2592000s --async

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Incorrect. There is no gcloud spanner databases backup command. The correct command is gcloud spanner backups create. Additionally, --expiration-days is not a valid flag; use --retention-period with seconds or --expiration-date with a timestamp. Reference: <https://cloud.google.com/spanner/docs/backup/gcloud>
- **B.** Incorrect. The backup name is a positional argument, not specified with --name flag. Additionally, --expire-time does not accept relative durations like 30d. You must use --retention-period with seconds or --expiration-date with an RFC 3339 timestamp. Reference: <https://cloud.google.com/spanner/docs/backup/gcloud>
- **C.** Incorrect. The flag --retention-days does not exist; you must use --retention-period with a duration in seconds (e.g., 2592000s for 30 days). Also, the flag for asynchronous execution is --async, not --background. Reference: <https://cloud.google.com/spanner/docs/backup/gcloud>
- **D.** Correct. This command creates a Spanner backup with the correct syntax. The --retention-period flag accepts duration in seconds (2592000s equals 30 days), and the --async flag ensures the command returns immediately without waiting for the backup operation to complete. The backup name must be unique within the instance. Reference: <https://cloud.google.com/spanner/docs/backup/gcloud>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPCDE%207f6e9548%5D%20You%20need%20to%20create%20an%20automated%20backup%20for%20a%20Cloud%20Spanner%20d&exam=PCDE&question=7f6e9548>)

</details>

## <a id="q-c7fce060"></a>Question 6 · ID c7fce060

*Domain: Manage a solution that can span multiple database technologies*

A development team needs to copy Firestore data from a production project to a test project located in a different region. The production Firestore database is in us-central1 and the test database is in europe-west1. What steps must be completed to successfully import the exported data?

- **A.** Export the data directly to a Cloud Storage bucket in the destination project's region and use cross-project replication for automatic data synchronization.
- **B.** Import the data directly from the us-central1 bucket after granting the test project's Firestore service agent the Storage Admin role on the source bucket.
- **C.** Configure a dual-region Cloud Storage bucket spanning both us-central1 and europe-west1 to enable seamless import operations across regions.
- **D.** Move the export files to a Cloud Storage bucket in the same location as the destination Firestore database and grant the destination project's Firestore service agent access to that bucket.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Incorrect. Firestore does not support cross-project replication. You must manually export data to Cloud Storage and then import it to the destination project, ensuring the bucket is in the same location as the destination database. Reference: <https://cloud.google.com/firestore/docs/manage-data/move-data>
- **B.** Incorrect. Granting permissions alone is not sufficient. If the source bucket location differs from the Firestore location of the destination project, you must move the data files to a bucket in the same location as the destination project before importing. Reference: <https://cloud.google.com/firestore/docs/manage-data/move-data>
- **C.** Incorrect. For import operations, the Cloud Storage bucket containing the export files must be in the same location as the destination Firestore database. A dual-region bucket does not satisfy this requirement for the import operation. Reference: <https://cloud.google.com/firestore/docs/manage-data/move-data>
- **D.** Correct. If the source bucket location is different from the Firestore location of the destination project, you must move the data files to a Cloud Storage bucket in the same location as the destination project. The destination project's Firestore service agent also needs access to the bucket. Reference: <https://cloud.google.com/firestore/docs/manage-data/move-data>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPCDE%20c7fce060%5D%20A%20development%20team%20needs%20to%20copy%20Firestore%20data%20from%20a%20produ&exam=PCDE&question=c7fce060>)

</details>

## <a id="q-d5c4615a"></a>Question 7 · ID d5c4615a

*Domain: Migrate data solutions*

Your company is migrating a high-traffic IoT application to Bigtable with clusters in us-central1 and europe-west1. The application requires automatic failover with minimal downtime but can tolerate eventual consistency. Which app profile routing configuration should you use?

- **A.** Configure an app profile with multi-cluster routing and enable single-row transactions for data consistency.
- **B.** Configure an app profile with multi-cluster routing to route requests to any cluster in the instance.
- **C.** Configure an app profile with single-cluster routing pointing to the us-central1 cluster for primary traffic.
- **D.** Configure separate app profiles with single-cluster routing for each region and implement application-level failover logic.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Incorrect. You cannot enable single-row transactions with multi-cluster routing because single-row transactions can cause data conflicts when using multi-cluster routing. Bigtable prevents this configuration. Reference: <https://cloud.google.com/bigtable/docs/routing>
- **B.** Correct. Multi-cluster routing routes requests to the nearest region with a cluster and provides automatic failover. When the nearest cluster becomes unhealthy, Bigtable automatically fails over to the nearest healthy cluster without any manual intervention. This configuration provides eventual consistency, which meets the requirement. Reference: <https://cloud.google.com/bigtable/docs/routing>
- **C.** Incorrect. Single-cluster routing requires manual failover when the cluster becomes unavailable, which does not meet the requirement for automatic failover with minimal downtime. Reference: <https://cloud.google.com/bigtable/docs/routing>
- **D.** Incorrect. While this provides failover capability, it requires manual intervention at the application level rather than providing the automatic failover that Bigtable offers natively with multi-cluster routing. Reference: <https://cloud.google.com/bigtable/docs/managing-failovers>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPCDE%20d5c4615a%5D%20Your%20company%20is%20migrating%20a%20high-traffic%20IoT%20application%20to%20&exam=PCDE&question=d5c4615a>)

</details>

## <a id="q-816acc3f"></a>Question 8 · ID 816acc3f

*Domain: Deploy scalable and highly available databases in Google Cloud*

Your organization runs BigQuery workloads that have variable demand throughout the day. You configured an Enterprise edition reservation with autoscaling enabled. A query runs for 10 seconds and scales up to 100 autoscaling slots. After the query completes, you notice the slots remain allocated. What is the expected behavior and billing impact?

- **A.** The slots scale down immediately after the query completes, and you are billed only for the 10 seconds of actual slot usage at capacity compute pricing.
- **B.** The slots remain allocated indefinitely until manually released, and you are billed at the on-demand per-TiB rate for the query.
- **C.** The autoscaled slots are retained for at least 60 seconds before scaling down, and you are billed for the full 60 seconds of slot usage even though the query only ran for 10 seconds.
- **D.** The slots scale down in 50-slot increments every 15 seconds, and you are billed proportionally for each increment.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Incorrect because BigQuery autoscaling has a minimum 60-second scale-down window. Autoscaled capacity is retained for at least 60 seconds before BigQuery can scale down, regardless of actual query duration. Reference: <https://docs.cloud.google.com/bigquery/docs/slots#slot-autoscaling>
- **B.** Incorrect because autoscaled slots automatically scale down after the 60-second minimum retention period when no longer needed. Additionally, capacity-based pricing charges per slot-hour, not per-TiB which is the on-demand model. Reference: <https://docs.cloud.google.com/bigquery/docs/slots#slot-autoscaling>
- **C.** Correct because BigQuery autoscaling has a 60-second scale-down window. Any autoscaled capacity is retained for at least 60 seconds to prevent rapid scaling oscillation. You are charged for the number of scaled slots (not slots used) during this period at capacity compute pricing for your edition. Reference: <https://docs.cloud.google.com/bigquery/docs/slots#slot-autoscaling>
- **D.** Incorrect because while BigQuery scales in 50-slot increments, the scale-down occurs only after the 60-second minimum retention window. After the window expires, BigQuery can scale down multiple times consecutively without requiring new windows. Reference: <https://docs.cloud.google.com/bigquery/docs/slots#slot-autoscaling>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPCDE%20816acc3f%5D%20Your%20organization%20runs%20BigQuery%20workloads%20that%20have%20variable&exam=PCDE&question=816acc3f>)

</details>

## <a id="q-f4d5351c"></a>Question 9 · ID f4d5351c

*Domain: Deploy scalable and highly available databases in Google Cloud*

Your data engineering team has configured a BigQuery reservation with Enterprise edition and autoscaling enabled. The reservation has 100 baseline slots and a max reservation size of 600 slots. During a load test, queries cause the reservation to scale up to 500 slots. After the queries complete, you observe that the scaled slots remain allocated for a period before scaling down. What explains this behavior and how should you account for it in capacity planning?

- **A.** BigQuery scales down in increments of 50 slots every 60 seconds until reaching the baseline, and you are only charged for slots that are actively processing queries.
- **B.** BigQuery always scales down immediately when queries complete, and the observed delay is due to Cloud Monitoring metric collection latency rather than actual slot retention.
- **C.** BigQuery retains autoscaled slots indefinitely until a manual scale-down operation is performed through the Reservations API or Console.
- **D.** BigQuery retains autoscaled capacity for at least 60 seconds (the scale-down window) before scaling down, and you are charged for the scaled slots during this period regardless of actual usage.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Incorrect. While BigQuery does scale in multiples of 50 slots, you are charged for the number of scaled slots, not the number of slots used. After the initial 60-second window, BigQuery can scale down multiple times consecutively without waiting additional 60-second periods. Reference: <https://docs.cloud.google.com/bigquery/docs/slots#slot-autoscaling>
- **B.** Incorrect. BigQuery does not scale down immediately when queries complete. The autoscaled capacity is retained for at least 60 seconds (the scale-down window) before BigQuery begins scaling down. This is actual slot retention, not monitoring latency. Reference: <https://docs.cloud.google.com/bigquery/docs/slots#slot-autoscaling>
- **C.** Incorrect. BigQuery automatically scales down autoscaled slots when they are no longer needed, subject to the 60-second minimum retention period. No manual intervention is required for scale-down operations. Reference: <https://docs.cloud.google.com/bigquery/docs/slots#slot-autoscaling>
- **D.** Correct. Any autoscaled capacity is retained for at least 60 seconds, called the scale-down window. You are charged for the number of scaled slots, not the number of slots actually used by queries. After the 60-second window ends, BigQuery can scale down multiple times consecutively without requiring a new scale-down window. Reference: <https://docs.cloud.google.com/bigquery/docs/slots#slot-autoscaling>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPCDE%20f4d5351c%5D%20Your%20data%20engineering%20team%20has%20configured%20a%20BigQuery%20reserva&exam=PCDE&question=f4d5351c>)

</details>

## <a id="q-cac6d6d5"></a>Question 10 · ID cac6d6d5

*Domain: Design innovative, scalable, and highly available cloud database solutions*

Your organization wants to connect applications running in a VPC network to Cloud SQL instances using private IP addresses. The Cloud SQL instances will be created in a separate Google-managed VPC. What must be configured to enable private IP connectivity between your VPC and Cloud SQL?

- **A.** Create a Cloud VPN tunnel between your VPC and Cloud SQL, specifying the instance connection name as the destination target.
- **B.** Configure private services access by allocating an IP address range and creating a VPC peering connection to the service producer network.
- **C.** Configure firewall rules to allow traffic from your VPC subnets to the Cloud SQL instance IP addresses over the standard database ports.
- **D.** Enable VPC Network Peering directly between your VPC and the Cloud SQL instance VPC using the instance IP address as the peering target.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Incorrect. Cloud VPN is used for connecting on-premises networks to Google Cloud, not for connecting a VPC to Cloud SQL. Private services access through VPC peering is the required mechanism for Cloud SQL private IP connectivity. Reference: <https://cloud.google.com/sql/docs/mysql/private-ip>
- **B.** Correct. Private services access is required for Cloud SQL private IP connectivity. It is implemented as a VPC peering connection between your VPC network and the underlying Google Cloud VPC network where Cloud SQL instances reside, enabling communication using internal IP addresses. Reference: <https://cloud.google.com/sql/docs/mysql/configure-private-services-access>
- **C.** Incorrect. While firewall rules manage traffic flow, they do not establish connectivity between VPCs. Private services access must be configured to create the underlying VPC peering connection that enables private IP communication. Reference: <https://cloud.google.com/sql/docs/mysql/configure-private-services-access>
- **D.** Incorrect. You cannot directly peer with the Cloud SQL instance VPC. Private services access abstracts this by allocating an IP range and creating a managed peering connection with the service producer network through the servicenetworking.googleapis.com API. Reference: <https://cloud.google.com/sql/docs/mysql/configure-private-services-access>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPCDE%20cac6d6d5%5D%20Your%20organization%20wants%20to%20connect%20applications%20running%20in%20a&exam=PCDE&question=cac6d6d5>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Google. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← GCP exams](../README.md) · [All exams](../../README.md)
