[← Azure exams](../README.md) · [All exams](../../README.md)

# Azure AZ-900: Azure Fundamentals — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [20 more free questions and the full practice exam](<https://nex-arc-learning.com/azure/az-900>)

## <a id="q-f5b18acc"></a>Question 1 · ID f5b18acc

*Domain: Describe Azure architecture and services*

What is the maximum number of levels of depth that a management group tree can support, not including the tenant root level or the subscription level?

- **A.** ten levels
- **B.** three levels
- **C.** unlimited levels
- **D.** six levels

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Ten levels is incorrect. The maximum depth for management groups is six levels, not including the tenant root or subscription level. This provides adequate hierarchy for most enterprise organizations. Reference: <https://learn.microsoft.com/en-us/azure/governance/management-groups/overview>
- **B.** Three levels is incorrect. Azure management groups can support up to six levels of depth, not including the root level or subscription level, providing more flexibility for enterprise-scale organization. Reference: <https://learn.microsoft.com/en-us/azure/governance/management-groups/overview>
- **C.** Unlimited levels is incorrect. Management groups have a maximum depth of six levels within a single directory, not including the tenant root level or subscription level. This ensures manageable hierarchies. Reference: <https://learn.microsoft.com/en-us/azure/governance/management-groups/overview>
- **D.** A management group tree can support up to six levels of depth. This limit does not include the tenant root level or the subscription level, allowing for hierarchical organization of subscriptions. Reference: <https://learn.microsoft.com/en-us/azure/governance/management-groups/overview>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAZ-900%20f5b18acc%5D%20What%20is%20the%20maximum%20number%20of%20levels%20of%20depth%20that%20a%20managem&exam=AZ-900&question=f5b18acc>)

</details>

## <a id="q-0280102a"></a>Question 2 · ID 0280102a

*Domain: Describe Azure management and governance*

A company creates an Azure Budget with a <span>$</span>10,000 monthly limit and sets an alert at 100% threshold. What happens when the spending reaches <span>$</span>10,000?

- **A.** New resource deployments are automatically blocked
- **B.** An alert notification is sent but spending continues
- **C.** All Azure resources in the scope are immediately stopped
- **D.** The subscription is suspended until the next billing cycle

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Azure Budgets do not block resource deployments or prevent new resources from being created. They notify stakeholders about spending but do not enforce spending limits. Reference: <https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/tutorial-acm-create-budgets>
- **B.** Azure Budgets generate notifications when the budget alert conditions are met. A budget is not a hard limit that prevents spending more than the set amount. Azure services continue to run and spending continues even after the budget threshold is reached. Reference: <https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/tutorial-acm-create-budgets>
- **C.** Azure Budgets only send notifications and do not automatically stop or disable resources. To stop resources, you must configure action groups to trigger automation such as runbooks or Logic Apps. Reference: <https://learn.microsoft.com/en-us/azure/cost-management-billing/manage/cost-management-budget-scenario>
- **D.** Azure Budgets do not have the capability to suspend subscriptions. They are monitoring and notification tools, not enforcement mechanisms that can halt services. Reference: <https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/cost-mgt-alerts-monitor-usage-spending>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAZ-900%200280102a%5D%20A%20company%20creates%20an%20Azure%20Budget%20with%20a%20%2410%2C000%20monthly%20lim&exam=AZ-900&question=0280102a>)

</details>

## <a id="q-1e543896"></a>Question 3 · ID 1e543896

*Domain: Describe Azure management and governance*

Which tool in Microsoft Cost Management allows you to view, filter, and group costs by various dimensions such as service, resource group, or tags?

- **A.** Azure Advisor
- **B.** Cost analysis
- **C.** Azure Migrate
- **D.** Azure Service Health

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Azure Advisor provides recommendations to optimize Azure resources but does not provide interactive cost analysis with filtering and grouping capabilities. It focuses on best practices, not cost breakdowns. Reference: <https://learn.microsoft.com/en-us/azure/advisor/advisor-overview>
- **B.** Cost analysis in the Azure portal is the primary tool for performing quick analysis of your costs, enabling you to group and filter costs by multiple cost attributes such as tags, resource groups, locations, and service names. Reference: <https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/overview-cost-management>
- **C.** Azure Migrate is a tool for assessing and migrating on-premises workloads to Azure. While it helps estimate costs for migration scenarios, it is not used to analyze current Azure spending. Reference: <https://learn.microsoft.com/en-us/azure/migrate/migrate-services-overview>
- **D.** Azure Service Health provides information about Azure service outages and planned maintenance events. It does not provide cost tracking or spending analysis functionality. Reference: <https://learn.microsoft.com/en-us/azure/service-health/overview>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAZ-900%201e543896%5D%20Which%20tool%20in%20Microsoft%20Cost%20Management%20allows%20you%20to%20view%2C%20&exam=AZ-900&question=1e543896>)

</details>

## <a id="q-a8c73076"></a>Question 4 · ID a8c73076

*Domain: Describe Azure architecture and services*

In the unlikely event of a geography-wide outage affecting an Azure region pair, how does Microsoft prioritize recovery?

- **A.** Recovery priority is determined randomly at the time of the outage.
- **B.** Both regions in a pair are recovered simultaneously with equal priority.
- **C.** One region from each pair is prioritized for recovery over the other.
- **D.** Customers can select which region in the pair receives recovery priority.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Region recovery prioritization is predetermined by Microsoft, not random. This planned approach ensures consistent and predictable recovery procedures during major outage events. Reference: <https://learn.microsoft.com/en-us/azure/reliability/regions-paired>
- **B.** Microsoft prioritizes the recovery of one region over the other in each pair. This approach ensures that at least one region becomes available as quickly as possible during a major outage. Reference: <https://learn.microsoft.com/en-us/azure/reliability/regions-paired>
- **C.** In the unlikely event of a geography-wide outage, the recovery of one region is prioritized out of every region pair. Components that are deployed across paired regions have one of the regions prioritized for recovery. Reference: <https://learn.microsoft.com/en-us/azure/reliability/regions-paired>
- **D.** Microsoft determines the recovery priority for regions in a pair. Customers cannot select which region receives priority during a geography-wide outage scenario. Reference: <https://learn.microsoft.com/en-us/azure/reliability/regions-paired>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAZ-900%20a8c73076%5D%20In%20the%20unlikely%20event%20of%20a%20geography-wide%20outage%20affecting%20a&exam=AZ-900&question=a8c73076>)

</details>

## <a id="q-5adb0c61"></a>Question 5 · ID 5adb0c61

*Domain: Describe cloud concepts*

A company uses Azure App Service with autoscaling configured to add instances during peak periods and remove them during low-demand periods. App Service Plans are billed on a per-second basis. Which cloud pricing benefit does this configuration demonstrate?

- **A.** fixed pricing model
- **B.** reserved capacity model
- **C.** consumption-based model
- **D.** capital expenditure model

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** A fixed pricing model charges the same amount regardless of actual usage. Autoscaling with per-second billing is not fixed pricing because costs vary based on the number of instances running at any given time. Reference: <https://learn.microsoft.com/en-us/azure/app-service/overview-hosting-plans>
- **B.** Reserved capacity requires a commitment to a specific amount of resources for one or three years in exchange for discounts. Autoscaling that dynamically adjusts instances based on demand operates differently than reserved capacity commitments. Reference: <https://learn.microsoft.com/en-us/azure/cost-management-billing/reservations/save-compute-costs-reservations>
- **C.** The consumption-based model means you pay only for the resources you use. When Azure App Service autoscaling adds instances during peak periods and removes them during low-demand periods with per-second billing, you only pay for the actual compute time used, demonstrating the consumption-based pricing benefit. Reference: <https://learn.microsoft.com/en-us/azure/app-service/overview-hosting-plans>
- **D.** Capital expenditure (CapEx) involves upfront investment in physical infrastructure. Cloud autoscaling with per-second billing is the opposite of CapEx, as there is no upfront infrastructure investment and you pay only for what you consume. Reference: <https://learn.microsoft.com/en-us/training/modules/describe-cloud-compute/>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAZ-900%205adb0c61%5D%20A%20company%20uses%20Azure%20App%20Service%20with%20autoscaling%20configured&exam=AZ-900&question=5adb0c61>)

</details>

## <a id="q-d240e314"></a>Question 6 · ID d240e314

*Domain: Describe cloud concepts*

A company uses an Azure App Service Standard tier plan for their web application. They want to configure automatic scaling based on CPU utilization. What is the maximum number of instances available for scale-out in the Standard tier?

- **A.** 3 instances
- **B.** 100 instances
- **C.** 30 instances
- **D.** 10 instances

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Basic service plans can scale out to a maximum of 3 instances, not the Standard tier. The Standard tier supports more instances to handle higher workloads and traffic patterns. Reference: <https://learn.microsoft.com/en-us/azure/app-service/manage-scale-up>
- **B.** App Service Environments in the Isolated tier can scale out to 100 instances. Standard tier App Service plans are limited to 10 instances for scale-out operations. Reference: <https://learn.microsoft.com/en-us/azure/app-service/manage-scale-up>
- **C.** Premium service plans can scale out to 30 instances. Standard tier is limited to 10 instances, which is sufficient for many production workloads but not the maximum offered by Premium tiers. Reference: <https://learn.microsoft.com/en-us/azure/app-service/manage-scale-up>
- **D.** Standard service plans in Azure App Service can scale out to as many as 10 instances. This allows applications to handle increased load by distributing traffic across multiple VM instances automatically. Reference: <https://learn.microsoft.com/en-us/azure/app-service/manage-scale-up>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAZ-900%20d240e314%5D%20A%20company%20uses%20an%20Azure%20App%20Service%20Standard%20tier%20plan%20for%20t&exam=AZ-900&question=d240e314>)

</details>

## <a id="q-ed0c018b"></a>Question 7 · ID ed0c018b

*Domain: Describe Azure architecture and services*

Which feature of Azure File Sync stores frequently accessed files locally on the server while tiering infrequently accessed files to Azure Files?

- **A.** Data deduplication
- **B.** Cloud tiering
- **C.** Storage tiering
- **D.** Geo-redundant storage

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Data deduplication is a Windows Server feature that reduces storage consumption by identifying duplicate data. While it can work with Azure File Sync, it is not the feature that tiers files between local storage and the cloud. Reference: <https://learn.microsoft.com/en-us/azure/storage/file-sync/file-sync-cloud-tiering-overview>
- **B.** Cloud tiering is an optional feature of Azure File Sync that decreases the amount of local storage required while keeping the performance of an on-premises file server. When enabled, this feature stores only frequently accessed hot files on your local server while infrequently accessed cool files are tiered to the cloud. Reference: <https://learn.microsoft.com/en-us/azure/storage/file-sync/file-sync-cloud-tiering-overview>
- **C.** Storage tiering is a general term and not a specific Azure File Sync feature. The correct feature name in Azure File Sync that manages hot and cool file placement between local storage and cloud is cloud tiering. Reference: <https://learn.microsoft.com/en-us/azure/storage/file-sync/file-sync-cloud-tiering-overview>
- **D.** Geo-redundant storage is an Azure Storage redundancy option that replicates data to a secondary region. It is not related to managing which files are stored locally versus in the cloud based on access patterns. Reference: <https://learn.microsoft.com/en-us/azure/storage/file-sync/file-sync-cloud-tiering-overview>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAZ-900%20ed0c018b%5D%20Which%20feature%20of%20Azure%20File%20Sync%20stores%20frequently%20accessed%20&exam=AZ-900&question=ed0c018b>)

</details>

## <a id="q-7fb1e566"></a>Question 8 · ID 7fb1e566

*Domain: Describe cloud concepts*

Which characteristic of Azure Resource Manager templates directly supports agile development practices by enabling fast iteration?

- **A.** Templates can be stored in source control and versioned alongside application code
- **B.** Templates can only be executed once per Azure subscription
- **C.** Templates require specialized infrastructure engineers to make any changes
- **D.** Templates must be submitted to Microsoft for approval before deployment

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** ARM templates can be stored in source repositories and versioned just like application code. This enables teams to track changes, collaborate effectively, and iterate quickly on infrastructure changes while maintaining a complete history of modifications. Reference: <https://learn.microsoft.com/en-us/azure/azure-resource-manager/templates/overview>
- **B.** ARM templates can be deployed multiple times to the same subscription. Templates are idempotent, allowing repeated deployments that produce consistent results. Reference: <https://learn.microsoft.com/en-us/azure/azure-resource-manager/templates/overview>
- **C.** ARM templates do not require specialized infrastructure engineers. The declarative JSON syntax allows anyone on the team with proper access to run the code and deploy similar environments, enabling broader team participation. Reference: <https://learn.microsoft.com/en-us/azure/azure-resource-manager/templates/overview>
- **D.** ARM templates do not require Microsoft approval. Users deploy templates directly using Azure CLI, PowerShell, the Azure portal, or CI/CD tools without submitting them to Microsoft for review. Reference: <https://learn.microsoft.com/en-us/azure/azure-resource-manager/templates/overview>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAZ-900%207fb1e566%5D%20Which%20characteristic%20of%20Azure%20Resource%20Manager%20templates%20dir&exam=AZ-900&question=7fb1e566>)

</details>

## <a id="q-7d972148"></a>Question 9 · ID 7d972148

*Domain: Describe cloud concepts*

Which statement accurately describes Azure SQL Database?

- **A.** A Software as a Service (SaaS) offering that provides ready-to-use database applications with no configuration options available.
- **B.** A relational database service that falls into the Infrastructure as a Service (IaaS) category and requires manual failover configuration.
- **C.** A virtual machine-based database service that requires customers to install and configure SQL Server software manually.
- **D.** A relational database-as-a-service that falls into the Platform as a Service (PaaS) category and automatically handles high availability.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Azure SQL Database is PaaS, not SaaS. While it provides managed services, customers still configure database schemas, queries, security settings, and other database-specific options. Reference: <https://learn.microsoft.com/en-us/azure/azure-sql/azure-sql-iaas-vs-paas-what-is-overview>
- **B.** Azure SQL Database is a PaaS offering, not IaaS. The service automatically manages high availability and does not require customers to configure failover manually. Reference: <https://learn.microsoft.com/en-us/azure/azure-sql/azure-sql-iaas-vs-paas-what-is-overview>
- **C.** Azure SQL Database is a fully managed PaaS service. Customers do not install or configure SQL Server software. For VM-based SQL deployments, SQL Server on Azure VMs (IaaS) would be appropriate. Reference: <https://learn.microsoft.com/en-us/azure/azure-sql/azure-sql-iaas-vs-paas-what-is-overview>
- **D.** Azure SQL Database is classified as PaaS (database-as-a-service) with built-in high availability, automated backups, and maintenance operations. Microsoft handles all patching and updating of SQL and operating system code. Reference: <https://learn.microsoft.com/en-us/azure/azure-sql/database/sql-database-paas-overview>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAZ-900%207d972148%5D%20Which%20statement%20accurately%20describes%20Azure%20SQL%20Database%3F&exam=AZ-900&question=7d972148>)

</details>

## <a id="q-d0949bde"></a>Question 10 · ID d0949bde

*Domain: Describe Azure management and governance*

Which three components are included in the Azure Service Health suite?

- **A.** Azure Status, Service Alerts, and Health Monitoring
- **B.** Azure Status, Service Health, and Resource Health
- **C.** Azure Advisor, Service Health, and Resource Health
- **D.** Azure Monitor, Service Health, and Activity Log

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** While Azure Status is a component of Azure Service Health, 'Service Alerts' and 'Health Monitoring' are not the names of the three separate components. The actual components are Azure Status, Service Health, and Resource Health. Reference: <https://learn.microsoft.com/en-us/azure/service-health/overview>
- **B.** Azure Service Health is a combination of three separate services: Azure Status provides a global view of all Azure services across all regions, Service Health offers a personalized view of the services and regions you use, and Resource Health provides information about individual cloud resources. Reference: <https://learn.microsoft.com/en-us/azure/service-health/overview>
- **C.** Azure Advisor provides recommendations for best practices but is not part of the Azure Service Health suite. The three components are Azure Status, Service Health, and Resource Health. Reference: <https://learn.microsoft.com/en-us/azure/service-health/overview>
- **D.** Azure Monitor and Activity Log are related services that work with Azure Service Health but are not the three components that make up Azure Service Health itself. The components are Azure Status, Service Health, and Resource Health. Reference: <https://learn.microsoft.com/en-us/azure/service-health/overview>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAZ-900%20d0949bde%5D%20Which%20three%20components%20are%20included%20in%20the%20Azure%20Service%20Hea&exam=AZ-900&question=d0949bde>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Microsoft. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← Azure exams](../README.md) · [All exams](../../README.md)
