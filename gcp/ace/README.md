[← GCP exams](../README.md) · [All exams](../../README.md)

# GCP ACE: Associate Cloud Engineer — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [20 more free questions and the full practice exam](<https://nex-arc-learning.com/gcp/ace>)

## <a id="q-790fbb38"></a>Question 1 · ID 790fbb38

*Domain: Planning and implementing a cloud solution*

Your team is deploying multiple GKE applications that each require small amounts of shared NFS storage between 10 GiB and 100 GiB per application. You want to optimize costs while ensuring high availability. What is the most cost-effective approach?

- **A.** Deploy a Filestore Regional instance and use NFS exports to control access per application.
- **B.** Deploy a single Filestore Zonal instance and create directories for each application on the share.
- **C.** Deploy a separate Filestore Basic HDD instance for each application to minimize per-application costs.
- **D.** Deploy a Filestore Enterprise instance with multishares enabled using the Filestore CSI driver.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Incorrect. Regional tier cannot be combined with the GKE Filestore CSI driver for multishares functionality. For GKE workloads requiring small shares with regional availability, the Enterprise tier with multishares is the recommended approach. Reference: <https://cloud.google.com/filestore/docs/service-tiers>
- **B.** Incorrect. While using directories on a single share is possible, Zonal tier instances have minimum capacity of 1 TiB and cannot be split into separately managed shares. This approach also lacks the isolation and management capabilities that multishares provides for GKE workloads. Reference: <https://cloud.google.com/filestore/docs/service-tiers>
- **C.** Incorrect. Creating separate Basic HDD instances for each application would be more expensive than using a single Enterprise multishare instance. Basic tier also has minimum capacity requirements starting at 1 TiB, which would waste resources for applications needing only 10-100 GiB. Reference: <https://cloud.google.com/filestore/docs/service-tiers>
- **D.** Correct. Filestore multishares for GKE supports multiple shares with smaller, more flexible sizing for improved utilization and cost efficiency. Enterprise tier with multishares can allocate up to 80 shares across a single instance, with share sizes as small as 10 GiB, providing regional availability while optimizing costs through efficient instance utilization. Reference: <https://cloud.google.com/filestore/docs/multishares>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BACE%20790fbb38%5D%20Your%20team%20is%20deploying%20multiple%20GKE%20applications%20that%20each%20r&exam=ACE&question=790fbb38>)

</details>

## <a id="q-ba32703b"></a>Question 2 · ID ba32703b

*Domain: Ensuring successful operation of a cloud solution*

You need to configure autohealing for a managed instance group (MIG) that serves web traffic. The MIG is also behind a load balancer that uses a separate health check. You want to follow Google-recommended practices for configuring the autohealing health check. What should you do?

- **A.** Create a separate health check for autohealing that is more aggressive than the load balancer health check with a lower unhealthy threshold.
- **B.** Create a separate health check for autohealing that is more conservative than the load balancer health check, with a higher unhealthy threshold.
- **C.** Use the same health check for both the load balancer and the MIG autohealing to ensure consistent health status reporting.
- **D.** Configure a health check with unhealthy-threshold set to 1 to quickly detect and replace failing instances.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Incorrect because when an autohealer health check is too aggressive, the autohealer might mistake busy instances for failed instances and unnecessarily restart them, reducing availability. Google recommends that autohealing health checks be more conservative than load balancing health checks. Reference: <https://cloud.google.com/compute/docs/tutorials/high-availability-autohealing>
- **B.** Correct because health checking for autohealing causes MIGs to proactively replace failing instances, so this health check should be more conservative than a load balancing health check. An aggressive autohealing health check might mistake busy instances for failed instances and unnecessarily restart them, reducing availability. Google recommends setting unhealthy-threshold to 3 or more. Reference: <https://cloud.google.com/compute/docs/instance-groups/#health_checking>
- **C.** Incorrect because load balancing health checks help direct traffic away from non-responsive instances and should be more aggressive. Autohealing health checks cause instance recreation and should be more conservative. Using the same aggressive health check for autohealing could cause unnecessary instance restarts. Reference: <https://cloud.google.com/compute/docs/instance-groups/#health_checking>
- **D.** Incorrect because setting unhealthy-threshold to 1 makes the health check too aggressive. Google recommends setting this value to 3 or more to protect against rare failures like network packet loss. A threshold of 1 could cause unnecessary instance restarts. Reference: <https://cloud.google.com/compute/docs/tutorials/high-availability-autohealing>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BACE%20ba32703b%5D%20You%20need%20to%20configure%20autohealing%20for%20a%20managed%20instance%20gro&exam=ACE&question=ba32703b>)

</details>

## <a id="q-bdc351d2"></a>Question 3 · ID bdc351d2

*Domain: Setting up a cloud solution environment*

You are configuring Cloud Billing budgets for your organization to prevent unexpected charges. You set a budget of <span>$</span>10,000 with threshold alerts at 50%, 90%, and 100%. When spending reaches 100% of the budget, what happens automatically?

- **A.** New resource provisioning is blocked, but existing resources continue to run and incur charges until manually stopped.
- **B.** Cloud Billing automatically disables billing on all projects linked to the budget to prevent overspending.
- **C.** An email alert is sent to the configured recipients, but spending continues unless you take manual action or have programmatic controls in place.
- **D.** All Google Cloud services in the projects covered by the budget are automatically suspended until the next billing period.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Incorrect because budgets don't block resource provisioning or control resource usage in any way. They only send alert notifications when thresholds are met. Reference: <https://cloud.google.com/billing/docs/how-to/budgets>
- **B.** Incorrect because budgets do not automatically cap spending or disable billing. To automatically disable billing when a budget threshold is met, you must configure programmatic notifications with Pub/Sub and a Cloud Run function. Reference: <https://cloud.google.com/billing/docs/how-to/budgets>
- **C.** Correct because setting a budget does not automatically cap Google Cloud usage or spending. Budgets only trigger alerts to inform you of spending trends; they don't prevent services from being used or billed when thresholds are met. Reference: <https://cloud.google.com/billing/docs/how-to/budgets>
- **D.** Incorrect because budgets only send alerts and don't automatically suspend or terminate services. If you want to stop services when a budget is exceeded, you must implement programmatic controls using Pub/Sub and Cloud Run functions. Reference: <https://cloud.google.com/billing/docs/how-to/budgets>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BACE%20bdc351d2%5D%20You%20are%20configuring%20Cloud%20Billing%20budgets%20for%20your%20organizat&exam=ACE&question=bdc351d2>)

</details>

## <a id="q-8401d79e"></a>Question 4 · ID 8401d79e

*Domain: Setting up a cloud solution environment*

A new project manager needs to view which projects are linked to a specific Cloud Billing account in the Google Cloud console. They have been granted the Billing Account Viewer role. Where should they navigate to see this information?

- **A.** Go to the Account management page for the Cloud Billing account, where linked projects are listed.
- **B.** Go to the IAM &amp; Admin page and filter by billing permissions to see associated projects.
- **C.** Go to the Budgets &amp; alerts page and review the projects with active budget configurations.
- **D.** Go to Resource Manager and filter projects by billing account metadata attribute.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct because the Account management page displays all projects linked to the selected billing account under 'Projects linked to this billing account'. The Billing Account Viewer role includes the billing.resourceAssociations.list permission needed to view project associations for the billing account. Reference: <https://cloud.google.com/billing/docs/how-to/view-linked>
- **B.** Incorrect because the IAM &amp; Admin page shows IAM policies and permissions, not the payment linkages between projects and billing accounts. Billing account project associations are viewed in the Billing section of the console, specifically on the Account management page. Reference: <https://cloud.google.com/billing/docs/how-to/view-linked>
- **C.** Incorrect because the Budgets &amp; alerts page shows budget configurations, not a comprehensive list of all projects linked to the billing account. Projects without budgets would not appear there. The Account management page provides the complete list of linked projects. Reference: <https://cloud.google.com/billing/docs/how-to/view-linked>
- **D.** Incorrect because Resource Manager displays the organizational hierarchy of projects, folders, and organizations, not billing account associations. The correct location to view projects linked to a billing account is the Account management page in the Billing section. Reference: <https://cloud.google.com/billing/docs/how-to/view-linked>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BACE%208401d79e%5D%20A%20new%20project%20manager%20needs%20to%20view%20which%20projects%20are%20linke&exam=ACE&question=8401d79e>)

</details>

## <a id="q-bba8c6c7"></a>Question 5 · ID bba8c6c7

*Domain: Ensuring successful operation of a cloud solution*

A critical Cloud SQL for PostgreSQL instance with high availability configured experienced a primary zone outage. After the zone recovered, you need to move the primary instance back to its original zone for operational consistency. What should you do?

- **A.** Restore the instance from a backup in the original zone and update DNS records to point to the restored instance.
- **B.** Delete the current primary instance and recreate it in the original zone with the same configuration.
- **C.** Initiate a manual failover using gcloud sql instances failover to switch the primary back to the original zone.
- **D.** Disable high availability on the instance and re-enable it with the preferred primary zone specified.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Incorrect because restoring from backup is unnecessary when the HA standby instance is healthy. A manual failover is the proper way to switch the primary role back to the original zone without data loss and with minimal downtime. Reference: <https://cloud.google.com/sql/docs/postgres/configure-ha>
- **B.** Incorrect because deleting an instance would cause data loss and extended downtime. The proper method for returning the primary to the original zone is to initiate a manual failover to the standby instance. Reference: <https://cloud.google.com/sql/docs/postgres/configure-ha>
- **C.** Correct because after a failover, the original zone's instance becomes the standby. To return the primary to the original zone, you perform another failover (failback) using the same failover procedure. This switches traffic back to the original zone. Reference: <https://cloud.google.com/sql/docs/postgres/configure-ha>
- **D.** Incorrect because disabling HA removes the redundancy configuration and would require rebuilding the standby. Using manual failover preserves the HA configuration and switches the primary role without losing the high availability setup. Reference: <https://cloud.google.com/sql/docs/postgres/configure-ha>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BACE%20bba8c6c7%5D%20A%20critical%20Cloud%20SQL%20for%20PostgreSQL%20instance%20with%20high%20avail&exam=ACE&question=bba8c6c7>)

</details>

## <a id="q-2a00d98d"></a>Question 6 · ID 2a00d98d

*Domain: Ensuring successful operation of a cloud solution*

Your team needs to apply a lifecycle configuration to a Cloud Storage bucket using the command line. The configuration is stored in a file named lifecycle-rules.json. Which gcloud command should you use?

- **A.** gsutil lifecycle set lifecycle-rules.json gs://my-bucket
- **B.** gcloud storage buckets update gs://my-bucket --lifecycle-file=lifecycle-rules.json
- **C.** gcloud storage buckets update gs://my-bucket --lifecycle-config=lifecycle-rules.json
- **D.** gcloud storage buckets create gs://my-bucket --lifecycle-file=lifecycle-rules.json

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Incorrect because gsutil is a legacy CLI tool and gcloud storage commands are the recommended approach. While gsutil would work, it is not the recommended practice. Reference: <https://cloud.google.com/storage/docs/gsutil>
- **B.** Correct because the gcloud storage buckets update command with the --lifecycle-file flag applies a lifecycle configuration from a JSON file to the specified bucket. Reference: <https://cloud.google.com/storage/docs/managing-lifecycles>
- **C.** Incorrect because the correct flag is --lifecycle-file, not --lifecycle-config. Using an incorrect flag would result in an error. Reference: <https://cloud.google.com/storage/docs/managing-lifecycles>
- **D.** Incorrect because the create command is for creating new buckets, not updating existing bucket configurations. The update command should be used for existing buckets. Reference: <https://cloud.google.com/storage/docs/managing-lifecycles>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BACE%202a00d98d%5D%20Your%20team%20needs%20to%20apply%20a%20lifecycle%20configuration%20to%20a%20Clou&exam=ACE&question=2a00d98d>)

</details>

## <a id="q-de9e001b"></a>Question 7 · ID de9e001b

*Domain: Planning and implementing a cloud solution*

Your organization runs a Cloud SQL Enterprise edition instance for PostgreSQL. You need to configure point-in-time recovery (PITR) to recover from accidental data deletion. What is the maximum number of days you can retain transaction logs for PITR on Cloud SQL Enterprise edition?

- **A.** 35 days for Cloud SQL Enterprise edition.
- **B.** 14 days for Cloud SQL Enterprise edition.
- **C.** 7 days for Cloud SQL Enterprise edition.
- **D.** 30 days for Cloud SQL Enterprise edition.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Incorrect because 35 days is the maximum transaction log retention period for Cloud SQL Enterprise Plus edition, not Enterprise edition. Enterprise edition is limited to 1 to 7 days of log retention. Reference: <https://cloud.google.com/sql/docs/postgres/backup-recovery/configure-pitr>
- **B.** Incorrect because 14 days is not the maximum for Enterprise edition. Cloud SQL Enterprise edition supports only up to 7 days of transaction log retention. The 14-day default applies to Enterprise Plus edition. Reference: <https://cloud.google.com/sql/docs/postgres/backup-recovery/configure-pitr>
- **C.** Correct because Cloud SQL Enterprise edition supports a transaction log retention period of 1 to 7 days for point-in-time recovery. If you need longer retention up to 35 days, you must upgrade to Cloud SQL Enterprise Plus edition. Reference: <https://cloud.google.com/sql/docs/postgres/backup-recovery/configure-pitr>
- **D.** Incorrect because 30 days exceeds the maximum transaction log retention period for Cloud SQL Enterprise edition. Enterprise edition only supports 1 to 7 days, while Enterprise Plus edition supports up to 35 days. Reference: <https://cloud.google.com/sql/docs/postgres/backup-recovery/configure-pitr>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BACE%20de9e001b%5D%20Your%20organization%20runs%20a%20Cloud%20SQL%20Enterprise%20edition%20instan&exam=ACE&question=de9e001b>)

</details>

## <a id="q-ab0f3d13"></a>Question 8 · ID ab0f3d13

*Domain: Configuring access and security*

You accidentally deleted a service account 15 days ago and need to restore it. The service account was created in the project my-project with the name data-processor. What command should you run?

- **A.** gcloud iam service-accounts undelete UNIQUE\_ID
- **B.** gcloud iam service-accounts enable data-processor@<!-- -->my-project.iam.gserviceaccount.com
- **C.** gcloud iam service-accounts create data-processor --project=my-project
- **D.** gcloud iam service-accounts restore data-processor@<!-- -->my-project.iam.gserviceaccount.com

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct. To undelete a service account, you use the gcloud iam service-accounts undelete command with the service account's unique numeric ID. The service account can be undeleted if it was deleted less than 30 days ago and meets specific criteria. Reference: <https://cloud.google.com/iam/docs/service-accounts-delete-undelete>
- **B.** Incorrect. The enable command is used to re-enable a disabled service account, not to restore a deleted service account. The undelete command must be used for deleted accounts. Reference: <https://cloud.google.com/iam/docs/service-accounts-disable-enable>
- **C.** Incorrect. Creating a new service account with the same name does not restore the original account. The new service account would have a different unique ID and would not inherit the previous account's role bindings. Reference: <https://cloud.google.com/iam/docs/service-account-overview>
- **D.** Incorrect. There is no restore command for service accounts. The correct command to recover a deleted service account is undelete, and it requires the service account's unique numeric ID. Reference: <https://cloud.google.com/iam/docs/service-accounts-delete-undelete>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BACE%20ab0f3d13%5D%20You%20accidentally%20deleted%20a%20service%20account%2015%20days%20ago%20and%20n&exam=ACE&question=ab0f3d13>)

</details>

## <a id="q-4b32e348"></a>Question 9 · ID 4b32e348

*Domain: Configuring access and security*

Your organization has enabled Workload Identity Federation for GKE on an Autopilot cluster. An application pod needs to write logs to BigQuery. Using the simplified IAM policy syntax without service account impersonation, which principal identifier format should you use in the IAM allow policy to grant the BigQuery Data Editor role to the Kubernetes ServiceAccount named 'log-writer' in the 'logging' namespace?

- **A.** serviceAccount:PROJECT\_ID.svc.id.goog\[logging/log-writer\]
- **B.** user:log-writer@<!-- -->PROJECT\_ID.svc.id.goog
- **C.** principal://iam.googleapis.com/projects/PROJECT\_ID/locations/global/workloadIdentityPools/PROJECT\_ID.svc.id.goog/subject/logging/log-writer
- **D.** principal://iam.googleapis.com/projects/PROJECT\_NUMBER/locations/global/workloadIdentityPools/PROJECT\_ID.svc.id.goog/subject/ns/logging/sa/log-writer

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Incorrect because this is the legacy member format used when configuring Kubernetes ServiceAccounts to impersonate IAM service accounts using the roles/iam.workloadIdentityUser role. The question specifies using the simplified IAM policy syntax without impersonation. Reference: <https://cloud.google.com/kubernetes-engine/docs/how-to/workload-identity>
- **B.** Incorrect because this is not a valid principal identifier format for Kubernetes ServiceAccounts. Workload Identity Federation for GKE uses principal:// syntax to reference GKE workloads in IAM policies. Reference: <https://cloud.google.com/kubernetes-engine/docs/how-to/workload-identity>
- **C.** Incorrect because this format is incorrect. You must use the project number (not project ID) in the principal identifier path and include the ns/ and sa/ prefixes to specify namespace and service account. Reference: <https://cloud.google.com/kubernetes-engine/docs/how-to/workload-identity>
- **D.** Correct because this is the IAM principal identifier format that directly references a Kubernetes ServiceAccount without requiring service account impersonation. The principal in IAM policies corresponds to the workloads, namespaces, or Kubernetes ServiceAccounts, and this format specifies the ServiceAccount using the ns/NAMESPACE/sa/KSA\_NAME pattern. Reference: <https://cloud.google.com/kubernetes-engine/docs/how-to/workload-identity>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BACE%204b32e348%5D%20Your%20organization%20has%20enabled%20Workload%20Identity%20Federation%20f&exam=ACE&question=4b32e348>)

</details>

## <a id="q-0fd949d7"></a>Question 10 · ID 0fd949d7

*Domain: Planning and implementing a cloud solution*

Your company is deploying a production Cloud SQL for MySQL instance that requires protection against zonal outages with automatic failover capability. You need to configure the instance with minimal downtime in the event of a zone failure. What should you do?

- **A.** Create a Cloud SQL instance with availability-type set to REGIONAL and specify primary and secondary zones in the same region.
- **B.** Create two separate Cloud SQL instances in different zones and configure application-level replication between them.
- **C.** Create a Cloud SQL instance with availability-type set to ZONAL and manually create a cross-region read replica for disaster recovery.
- **D.** Create a Cloud SQL instance and configure asynchronous replication to a standby instance in a different zone within the same region.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct because a Cloud SQL instance configured for high availability uses the REGIONAL availability type, which creates a primary instance and a standby instance in different zones within the same region. Through synchronous replication to each zone's persistent disk, all writes are replicated before transactions are committed, and automatic failover occurs during zone outages. Reference: <https://cloud.google.com/sql/docs/mysql/high-availability>
- **B.** Incorrect because this approach requires custom implementation and does not use Cloud SQL's built-in high availability features. The REGIONAL availability type provides automatic failover without application-level changes. Reference: <https://cloud.google.com/sql/docs/mysql/configure-ha>
- **C.** Incorrect because ZONAL availability type creates a standalone instance without automatic failover capability. A cross-region read replica provides disaster recovery but requires manual promotion and is not automatic failover. Reference: <https://cloud.google.com/sql/docs/mysql/high-availability>
- **D.** Incorrect because Cloud SQL high availability uses synchronous replication, not asynchronous replication, to ensure data consistency between the primary and standby instances. Asynchronous replication is used for read replicas. Reference: <https://cloud.google.com/sql/docs/mysql/high-availability>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BACE%200fd949d7%5D%20Your%20company%20is%20deploying%20a%20production%20Cloud%20SQL%20for%20MySQL%20i&exam=ACE&question=0fd949d7>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Google. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← GCP exams](../README.md) · [All exams](../../README.md)
