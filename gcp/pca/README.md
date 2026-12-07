[← GCP exams](../README.md) · [All exams](../../README.md)

# GCP PCA: Professional Cloud Architect — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [20 more free questions and the full practice exam](<https://nex-arc-learning.com/gcp/pca>)

## <a id="q-7c4ff3cd"></a>Question 1 · ID 7c4ff3cd

*Domain: Analyzing and optimizing technical and business processes*

Cymbal Retail operates 50 Google Cloud projects across development, staging, and production environments. The operations team wants to view metrics from all projects in a single unified dashboard without duplicating alerting policies. They need to see CPU utilization, memory usage, and custom application metrics from Compute Engine VMs across all environments. What should you do?

- **A.** Install the Ops Agent on all VMs and configure each agent to send metrics directly to a central project using cross-project service accounts.
- **B.** Create a Cloud Monitoring dashboard in each project and use Monitoring query language to join metrics across all projects.
- **C.** Create a dedicated scoping project, add all 50 projects to its metrics scope, and create dashboards and alerting policies in the scoping project.
- **D.** Export all metrics from the 50 projects to BigQuery, then create Looker Studio dashboards to visualize the aggregated metrics data.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Incorrect because the Ops Agent sends metrics to the project where the VM resides. Metrics scopes are the proper mechanism for cross-project visibility rather than reconfiguring agents. Reference: <https://cloud.google.com/monitoring/agent/ops-agent/troubleshooting>
- **B.** Incorrect because Cloud Monitoring dashboards within a project can only access metrics within their metrics scope. You cannot query metrics from other projects without first adding them to the metrics scope. Reference: <https://cloud.google.com/monitoring/settings>
- **C.** Correct because a scoping project hosts a metrics scope that defines the set of resource containers whose time-series data the project can chart and monitor. By adding all 50 projects to the metrics scope of a dedicated scoping project, you can view metrics from all projects in a single view and centrally manage alerting policies and dashboards. Reference: <https://cloud.google.com/monitoring/settings>
- **D.** Incorrect because while BigQuery can store metrics data, this approach adds complexity, increases costs, and doesn't provide real-time monitoring capabilities. It also doesn't allow centralized alerting policy management. Reference: <https://cloud.google.com/monitoring/settings>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPCA%207c4ff3cd%5D%20Cymbal%20Retail%20operates%2050%20Google%20Cloud%20projects%20across%20devel&exam=PCA&question=7c4ff3cd>)

</details>

## <a id="q-9d8e38cc"></a>Question 2 · ID 9d8e38cc

*Domain: Managing and provisioning a cloud solution infrastructure*

Your financial services company requires that all sensitive financial documents stored in Cloud Storage cannot be deleted or modified for at least 7 years to comply with regulatory requirements. The compliance team needs assurance that these retention periods cannot be changed once set. You need to configure the Cloud Storage bucket to meet these requirements. What should you do?

- **A.** Set a retention policy on the bucket with a 7-year retention period and enable Object Versioning to preserve all versions.
- **B.** Configure an organization policy constraint to require 7-year retention periods on all buckets in the project.
- **C.** Enable Object Retention Lock on the bucket and set individual 7-year retention configurations on each object uploaded.
- **D.** Set a retention policy on the bucket with a 7-year retention period, then lock the retention policy using Bucket Lock.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Incorrect because while Object Versioning preserves historical versions of objects, it does not prevent deletion of those versions. Without locking the retention policy, the policy can still be modified or removed, failing to meet the compliance requirement for immutable retention. Reference: <https://cloud.google.com/storage/docs/bucket-lock>
- **B.** Incorrect because organization policy constraints can require retention policies but do not lock them. Without locking the retention policy, it can still be modified or removed by users with appropriate permissions, failing to meet the compliance requirement. Reference: <https://cloud.google.com/storage/docs/bucket-lock>
- **C.** Incorrect because setting retention configurations on individual objects is operationally complex and does not provide bucket-level enforcement. Additionally, without locking the bucket retention policy, administrators could still remove or shorten object retention unless each is individually locked. Reference: <https://cloud.google.com/storage/docs/object-lock>
- **D.** Correct because locking a retention policy with Bucket Lock permanently prevents the retention period from being shortened or removed. A locked retention policy ensures objects cannot be deleted or overwritten until they reach the specified age, meeting regulatory compliance requirements for immutable storage. Reference: <https://cloud.google.com/storage/docs/bucket-lock>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPCA%209d8e38cc%5D%20Your%20financial%20services%20company%20requires%20that%20all%20sensitive%20&exam=PCA&question=9d8e38cc>)

</details>

## <a id="q-24877267"></a>Question 3 · ID 24877267

*Domain: Ensuring solution and operations excellence*

Your company aggregates logs from multiple Google Cloud projects into a centralized log bucket using log sinks. You need to create a log-based metric that tracks error rates per source project. Which approach should you use?

- **A.** Create a single project-scoped log-based metric in the destination project and configure it to read logs from all source projects.
- **B.** Create project-scoped log-based metrics in each source project and aggregate the results using a Cloud Monitoring dashboard with cross-project queries.
- **C.** Create a bucket-scoped log-based metric in the project containing the centralized log bucket and use the source\_resource\_container label to identify the originating project.
- **D.** Create log-based metrics at the organization level to capture logs from all projects in the organization hierarchy.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Incorrect because project-scoped log-based metrics only evaluate log entries in the project where they are defined. They cannot access log entries in the centralized bucket that were routed from other projects. Reference: <https://cloud.google.com/logging/docs/logs-based-metrics/troubleshooting>
- **B.** Incorrect because this approach requires creating and maintaining separate metrics in each project, which does not scale well. Bucket-scoped metrics provide a centralized solution for logs aggregated from multiple projects. Reference: <https://cloud.google.com/logging/docs/logs-based-metrics>
- **C.** Correct because bucket-scoped log-based metrics evaluate all log entries routed to the bucket regardless of source project. The logging\_bucket monitored resource type includes the source\_resource\_container label that identifies the project, folder, or organization from which log entries originated. Reference: <https://cloud.google.com/logging/docs/logs-based-metrics/bucket-lbm>
- **D.** Incorrect because log-based metrics cannot be created at the organization or folder level. They can only be created at the project level (project-scoped) or for a specific log bucket (bucket-scoped). Reference: <https://cloud.google.com/logging/docs/logs-based-metrics/troubleshooting>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPCA%2024877267%5D%20Your%20company%20aggregates%20logs%20from%20multiple%20Google%20Cloud%20proj&exam=PCA&question=24877267>)

</details>

## <a id="q-0c0c0f99"></a>Question 4 · ID 0c0c0f99

*Domain: Designing and planning a cloud solution architecture*

You are designing a VPC network architecture for Altostrat Media's production workloads. The security team requires precise control over IP address allocation, needs to prevent automatic subnet creation in new regions, and plans to implement IPv6 addressing for select subnets. What type of VPC network should you create?

- **A.** Create a legacy network and manually configure subnets with the required IPv6 address ranges for the production workloads.
- **B.** Create an auto mode VPC network and convert it to custom mode after deployment, then add IPv6 ranges to the existing subnets.
- **C.** Create a custom mode VPC network and define subnets manually with specific IP ranges for each required region.
- **D.** Create an auto mode VPC network and modify the automatically created subnets to use custom IP address ranges.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Incorrect. Legacy networks are not recommended and cannot be created anymore. They do not support VPC features like IPv6, custom subnet ranges, or VPC Network Peering. Custom mode VPC networks are the appropriate choice for production workloads. Reference: <https://cloud.google.com/vpc/docs/vpc#legacy-networks>
- **B.** Incorrect. While you can convert auto mode to custom mode, this introduces unnecessary complexity. You should directly create a custom mode VPC for production environments requiring fine-grained control. Auto mode subnets also use predefined ranges that may conflict with existing on-premises IP schemes. Reference: <https://cloud.google.com/vpc/docs/create-modify-vpc-networks>
- **C.** Correct. Custom mode VPC networks provide full control over subnet creation and IP address ranges. They do not automatically create subnets when new regions are introduced, and they support IPv6 address ranges on subnets, unlike auto mode networks. This is the recommended approach for production workloads requiring precise IP address management. Reference: <https://cloud.google.com/vpc/docs/vpc#subnet-ranges>
- **D.** Incorrect. Auto mode VPC networks use predetermined IP address ranges from 10.128.0.0/9 that cannot be customized. Additionally, auto mode networks do not support IPv6 address ranges on subnets, and they automatically create new subnets when Google Cloud adds new regions. Reference: <https://cloud.google.com/vpc/docs/vpc#auto-mode-considerations>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPCA%200c0c0f99%5D%20You%20are%20designing%20a%20VPC%20network%20architecture%20for%20Altostrat%20M&exam=PCA&question=0c0c0f99>)

</details>

## <a id="q-9f7fe123"></a>Question 5 · ID 9f7fe123

*Domain: Designing for security and compliance*

Your company is planning to implement VPC Service Controls to protect sensitive data in BigQuery and Cloud Storage. Before enforcing the perimeter, you want to evaluate the potential impact on existing applications without disrupting production workloads. What should you do?

- **A.** Enable VPC Service Controls audit logging and create alerts for policy violations before creating any perimeter configurations.
- **B.** Deploy a duplicate set of BigQuery and Cloud Storage resources in a test project and apply an enforced perimeter to the test environment only.
- **C.** Create a service perimeter in dry run mode to log violations without blocking access, then analyze the logs before enforcement.
- **D.** Apply an enforced perimeter during off-peak hours and immediately remove it after collecting violation data from audit logs.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Incorrect because audit logging alone without a perimeter configuration does not simulate what would be blocked. Dry run mode specifically logs what would be blocked if the perimeter were enforced. Reference: <https://cloud.google.com/vpc-service-controls/docs/dry-run-mode>
- **B.** Incorrect because this approach requires duplicating data and resources, which adds complexity and cost. Dry run mode provides a simpler way to test perimeter impact on actual production resources without blocking access. Reference: <https://cloud.google.com/vpc-service-controls/docs/dry-run-mode>
- **C.** Correct because dry run mode logs violations as if the perimeter were enforced but does not prevent access to restricted services. This allows you to understand the impact before actual enforcement. Reference: <https://cloud.google.com/vpc-service-controls/docs/dry-run-mode>
- **D.** Incorrect because enforcing a perimeter in production, even temporarily, can disrupt legitimate workloads. Dry run mode allows continuous monitoring without any risk of blocking legitimate traffic. Reference: <https://cloud.google.com/vpc-service-controls/docs/dry-run-mode>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPCA%209f7fe123%5D%20Your%20company%20is%20planning%20to%20implement%20VPC%20Service%20Controls%20t&exam=PCA&question=9f7fe123>)

</details>

## <a id="q-6ce485f2"></a>Question 6 · ID 6ce485f2

*Domain: Managing implementation*

A DevOps engineer is setting up a CI/CD pipeline using GitHub Actions to deploy infrastructure to Google Cloud. The pipeline needs to authenticate to Google Cloud using a service account to run gcloud and Terraform commands. Following Google Cloud security best practices, what authentication method should the engineer implement?

- **A.** Store the service account credentials in the repository's environment variables and reference them directly in gcloud commands.
- **B.** Configure Workload Identity Federation to allow GitHub Actions to impersonate a Google Cloud service account, eliminating the need for service account keys.
- **C.** Create a service account key, store it as a GitHub Actions secret, and use 'gcloud auth activate-service-account' with the key file in the pipeline.
- **D.** Use the default Compute Engine service account attached to GitHub-hosted runners for automatic authentication.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Incorrect because storing credentials in environment variables or repository configurations is insecure and violates security best practices. Credentials could be exposed in logs or to unauthorized users. Google explicitly recommends against this approach. Reference: <https://cloud.google.com/iam/docs/workload-identity-federation-with-deployment-pipelines>
- **B.** Correct because Workload Identity Federation allows deployment pipelines to obtain OpenID Connect-compliant tokens that can be exchanged for Google Cloud credentials. This approach eliminates the maintenance and security burden associated with service account keys. Reference: <https://cloud.google.com/iam/docs/workload-identity-federation-with-deployment-pipelines>
- **C.** Incorrect because service account keys are a security risk and Google recommends avoiding them whenever possible. Keys can be leaked through logs, compromised repositories, or mishandled secrets, and they don't expire by default. Reference: <https://cloud.google.com/iam/docs/workload-identity-federation-with-deployment-pipelines>
- **D.** Incorrect because GitHub Actions runners are not Google Cloud resources and do not have access to Compute Engine metadata servers or attached service accounts. This approach only works for workloads running on Google Cloud compute resources. Reference: <https://cloud.google.com/iam/docs/workload-identity-federation-with-deployment-pipelines>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPCA%206ce485f2%5D%20A%20DevOps%20engineer%20is%20setting%20up%20a%20CI%2FCD%20pipeline%20using%20GitHu&exam=PCA&question=6ce485f2>)

</details>

## <a id="q-1894383a"></a>Question 7 · ID 1894383a

*Domain: Designing for security and compliance*

Your organization uses Cloud KMS to manage encryption keys for multiple applications. After completing a key rotation, you want to reduce costs by destroying old key versions that are no longer needed. However, you need to ensure there is adequate time to restore key versions if they are accidentally scheduled for destruction. What organization policy constraint should you configure to enforce a minimum delay before key versions are permanently destroyed?

- **A.** Configure the constraints/cloudkms.disableBeforeDestroy organization policy to require keys be disabled before destruction scheduling.
- **B.** Configure the constraints/cloudkms.minimumDestroyScheduledDuration organization policy to set a minimum length for the scheduled for destruction duration.
- **C.** Configure a key retention policy at the key ring level to specify the minimum destruction delay for all keys in the ring.
- **D.** Configure the constraints/iam.allowedPolicyMemberDomains organization policy to restrict who can schedule key destruction.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Incorrect because while this constraint adds a safety check by requiring keys to be disabled first, it does not configure the minimum duration for the scheduled for destruction period. It addresses a different aspect of key destruction control. Reference: <https://cloud.google.com/kms/docs/control-key-destruction>
- **B.** Correct because this organization policy constraint sets a minimum length for the scheduled for destruction duration for new keys within the organization. By default, keys spend 30 days in the scheduled for destruction state, and this policy allows you to enforce longer periods to allow time for recovery if needed. Reference: <https://cloud.google.com/kms/docs/control-key-destruction>
- **C.** Incorrect because Cloud KMS does not have a key retention policy at the key ring level. The scheduled for destruction duration is configured per key or enforced through organization policies at the organization, folder, or project level. Reference: <https://cloud.google.com/kms/docs/destroy-restore>
- **D.** Incorrect because this organization policy constraint is used to restrict the set of identities allowed in IAM policies, not to control the destruction delay period for Cloud KMS keys. Reference: <https://docs.cloud.google.com/organization-policy/restrict-domains>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPCA%201894383a%5D%20Your%20organization%20uses%20Cloud%20KMS%20to%20manage%20encryption%20keys%20f&exam=PCA&question=1894383a>)

</details>

## <a id="q-db2a0623"></a>Question 8 · ID db2a0623

*Domain: Designing and planning a cloud solution architecture*

EHR Healthcare operates a mission-critical medical records system that must remain available even during a complete regional outage. They currently use regional Persistent Disk for high availability within a single region. To meet new regulatory requirements for cross-region disaster recovery with sub-1-minute RPO, they need to extend their data protection strategy. What should you recommend?

- **A.** Replace the regional Persistent Disk with a zonal disk and configure database-level replication to another region.
- **B.** Create a multi-regional snapshot schedule that stores snapshots in two regions simultaneously for disaster recovery.
- **C.** Configure Persistent Disk Asynchronous Replication from the regional Persistent Disk in the primary region to a secondary disk in a different region.
- **D.** Deploy additional regional Persistent Disks in another region and use application-level synchronous writes to both regions.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Incorrect because replacing regional Persistent Disk with zonal disk would remove the existing zonal high availability. Database-level replication adds application complexity and may not achieve the same sub-1-minute RPO that infrastructure-level async replication provides. Reference: <https://cloud.google.com/compute/docs/disks/high-availability-regional-persistent-disk>
- **B.** Incorrect because snapshots are point-in-time backups with RPO limited by snapshot frequency (minimum of hourly recommended). Multi-regional snapshot storage improves durability but does not reduce RPO to sub-1-minute as required. Reference: <https://cloud.google.com/compute/docs/disks/snapshot-best-practices>
- **C.** Correct because Asynchronous Replication provides cross-region block storage replication with sub-1-minute RPO for disaster recovery. Regional Persistent Disks can be used as primary disks, and replication continues even if one zone in the primary region fails. This meets the cross-region DR requirement while maintaining existing HA within the region. Reference: <https://cloud.google.com/compute/docs/disks/async-pd/about>
- **D.** Incorrect because regional Persistent Disk only provides synchronous replication within a single region between two zones. Application-level synchronous cross-region writes would introduce significant latency and complexity. Asynchronous Replication is the appropriate solution for cross-region DR. Reference: <https://cloud.google.com/compute/docs/disks/regional-persistent-disk>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPCA%20db2a0623%5D%20EHR%20Healthcare%20operates%20a%20mission-critical%20medical%20records%20s&exam=PCA&question=db2a0623>)

</details>

## <a id="q-4802de72"></a>Question 9 · ID 4802de72

*Domain: Designing and planning a cloud solution architecture*

A data analytics company needs to select the appropriate Persistent Disk type for their Compute Engine workloads. They have two use cases: a Hadoop cluster processing large sequential datasets with cost as the primary concern, and an OLTP database requiring low latency and high random IOPS. Which disk types should they use for each workload?

- **A.** Balanced Persistent Disk for both the Hadoop cluster and the OLTP database.
- **B.** Local SSD for the Hadoop cluster and balanced Persistent Disk for the OLTP database.
- **C.** Standard Persistent Disk for the Hadoop cluster and SSD Persistent Disk for the OLTP database.
- **D.** SSD Persistent Disk for the Hadoop cluster and Extreme Persistent Disk for the OLTP database.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Incorrect because while balanced Persistent Disk offers good price-performance for general workloads, it is not the most cost-effective option for sequential I/O workloads like Hadoop. Standard Persistent Disk provides lower cost for such use cases while meeting sequential throughput needs. Reference: <https://cloud.google.com/compute/docs/disks/persistent-disks>
- **B.** Incorrect because Local SSD is ephemeral storage that loses data when the VM stops, making it unsuitable for Hadoop data processing requiring data persistence. Balanced Persistent Disk has lower IOPS per GiB than SSD Persistent Disk, making SSD a better choice for the OLTP database requiring maximum IOPS. Reference: <https://cloud.google.com/compute/docs/disks/local-ssd>
- **C.** Correct because standard Persistent Disk (pd-standard) uses HDD and is designed for large data processing workloads with sequential I/O at the lowest cost. SSD Persistent Disk (pd-ssd) uses solid-state drives and is suitable for enterprise applications and databases requiring low latency and high random IOPS performance. Reference: <https://cloud.google.com/compute/docs/disks/performance>
- **D.** Incorrect because SSD Persistent Disk is unnecessarily expensive for sequential data processing workloads where standard Persistent Disk performs adequately. Extreme Persistent Disk is designed for high-end database workloads requiring more than standard SSD performance, which may exceed the OLTP requirements and increase costs unnecessarily. Reference: <https://cloud.google.com/compute/docs/disks/performance>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPCA%204802de72%5D%20A%20data%20analytics%20company%20needs%20to%20select%20the%20appropriate%20Per&exam=PCA&question=4802de72>)

</details>

## <a id="q-9ba52c44"></a>Question 10 · ID 9ba52c44

*Domain: Managing and provisioning a cloud solution infrastructure*

Your organization wants to configure an active-passive HA VPN deployment where traffic prefers the primary tunnel but fails over to a secondary tunnel if the primary becomes unavailable. You have two VPN tunnels with BGP sessions configured. How should you configure the advertised route priority to achieve this active-passive behavior?

- **A.** Use different ASN values on each Cloud Router to control which tunnel is preferred based on AS path length.
- **B.** Set the advertised route priority to 0 on the primary tunnel and disable route advertisements entirely on the secondary tunnel.
- **C.** Configure the primary tunnel with a higher advertised route priority value and the secondary tunnel with a lower value for proper failover.
- **D.** Set a lower advertised route priority (MED) value on the primary tunnel BGP session and a higher value on the secondary tunnel BGP session.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Incorrect because each Cloud Router uses the same ASN for all its BGP sessions, and you cannot change the ASN after creating the router. Additionally, AS path length would not change between two tunnels from the same Cloud Router. The correct approach is to use MED values to influence route preference. Reference: <https://cloud.google.com/network-connectivity/docs/vpn/how-to/creating-ha-vpn>
- **B.** Incorrect because disabling route advertisements on the secondary tunnel would prevent failover from working. Both tunnels must advertise routes for failover to function properly. The secondary tunnel should have a higher MED value, not have advertisements disabled. Reference: <https://cloud.google.com/network-connectivity/docs/router/how-to/updating-priority>
- **C.** Incorrect because this is backwards. In BGP, a lower MED value indicates higher preference. Setting a higher advertised route priority on the primary would make it less preferred than the secondary, creating the opposite of the desired active-passive behavior. Reference: <https://cloud.google.com/network-connectivity/docs/router/how-to/updating-priority>
- **D.** Correct because the advertised route priority is implemented as the MED (multi-exit discriminator) value. A lower MED value indicates higher priority, so routes advertised with a lower MED will be preferred by the on-premises router. Setting a higher MED on the secondary tunnel ensures it is only used when the primary is unavailable. Reference: <https://cloud.google.com/network-connectivity/docs/router/how-to/updating-priority>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPCA%209ba52c44%5D%20Your%20organization%20wants%20to%20configure%20an%20active-passive%20HA%20VP&exam=PCA&question=9ba52c44>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Google. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← GCP exams](../README.md) · [All exams](../../README.md)
