[← Azure exams](../README.md) · [All exams](../../README.md)

# Azure AZ-305: Solutions Architect Expert — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [20 more free questions and the full practice exam](<https://nex-arc-learning.com/azure/az-305>)

## <a id="q-3318dbc5"></a>Question 1 · ID 3318dbc5

*Domain: Design data storage solutions*

You are designing a globally distributed application that uses Azure Cosmos DB for NoSQL. The application requires the highest level of data consistency to ensure users always read the most recent committed version of data.You plan to configure multiple write regions for near-zero downtime.What should you consider when implementing this solution?

- **A.** Strong consistency works with multiple write regions when regions are within 2000 miles
- **B.** Strong consistency with multiple write regions requires premium pricing tier
- **C.** Strong consistency is not supported with multiple write regions
- **D.** Strong consistency requires configuring zone redundancy in each write region

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** The 2000-mile distance applies to single-region write configurations only. Strong consistency is architecturally not supported with multiple write regions regardless of geographic proximity. Reference: <https://learn.microsoft.com/en-us/azure/cosmos-db/cassandra/consistency-mapping>
- **B.** There is no premium pricing tier that enables strong consistency with multiple write regions. This limitation is architectural and cannot be bypassed through pricing options. Reference: <https://learn.microsoft.com/en-us/azure/cosmos-db/consistency-levels>
- **C.** Azure Cosmos DB accounts with multiple write regions cannot use strong consistency because a distributed system with multi-region writes cannot provide both RPO of zero and RTO of zero. You must use single-region writes to achieve strong consistency. Reference: <https://learn.microsoft.com/en-us/azure/cosmos-db/consistency-levels>
- **D.** Zone redundancy enhances availability but does not enable strong consistency with multiple write regions. Strong consistency fundamentally requires synchronous replication which is incompatible with multi-region writes. Reference: <https://learn.microsoft.com/en-us/azure/cosmos-db/high-availability>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAZ-305%203318dbc5%5D%20You%20are%20designing%20a%20globally%20distributed%20application%20that%20us&exam=AZ-305&question=3318dbc5>)

</details>

## <a id="q-eba061f3"></a>Question 2 · ID eba061f3

*Domain: Design infrastructure solutions*

You are designing an Azure Front Door solution for a global e-commerce application. The application has backend servers in East US and West Europe regions. You need to ensure that user requests are routed to the backend with the lowest network latency while allowing failover to other backends if the primary becomes unavailable.Which traffic routing method should you configure for the origin group?

- **A.** Weighted routing method
- **B.** Latency routing method
- **C.** Priority routing method
- **D.** Geographic routing method

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Weighted routing distributes traffic based on specified weight ratios but does not consider network latency when routing requests. Reference: <https://learn.microsoft.com/en-us/azure/frontdoor/routing-methods>
- **B.** Latency routing is the default method that routes requests to origins within the latency measurement sensitivity range, ensuring users connect to the nearest origin while supporting failover. Reference: <https://learn.microsoft.com/en-us/azure/frontdoor/routing-methods>
- **C.** Priority routing designates primary and secondary origins for failover scenarios but does not optimize for lowest latency to the user's location. Reference: <https://learn.microsoft.com/en-us/azure/frontdoor/routing-methods>
- **D.** Geographic routing is not a supported traffic routing method in Azure Front Door origin groups; the available methods are latency, priority, and weighted. Reference: <https://learn.microsoft.com/en-us/azure/frontdoor/routing-methods>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAZ-305%20eba061f3%5D%20You%20are%20designing%20an%20Azure%20Front%20Door%20solution%20for%20a%20global%20&exam=AZ-305&question=eba061f3>)

</details>

## <a id="q-139ea6d6"></a>Question 3 · ID 139ea6d6

*Domain: Design identity, governance, and monitoring solutions*

A company uses Microsoft Entra ID and wants to implement Conditional Access policies that use sign-in risk detection. The security team requires that users be prompted for multifactor authentication when medium or high sign-in risk is detected. Which license is required to include sign-in risk as a condition in Conditional Access policies?

- **A.** Microsoft Entra ID Free
- **B.** Microsoft Entra ID P2
- **C.** Microsoft Entra ID P1
- **D.** Microsoft 365 Business Basic

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Microsoft Entra ID Free tier does not include Conditional Access capabilities and cannot be used to create risk-based access policies. Reference: <https://learn.microsoft.com/en-us/entra/identity/conditional-access/plan-conditional-access>
- **B.** Microsoft Entra ID P2 is required to include Microsoft Entra ID Protection risk conditions, including sign-in risk and user risk, in Conditional Access policies. This license enables risk-based policy creation. Reference: <https://learn.microsoft.com/en-us/entra/identity/conditional-access/plan-conditional-access>
- **C.** Microsoft Entra ID P1 supports basic Conditional Access policies but does not include the Microsoft Entra ID Protection risk signals required for risk-based Conditional Access policies. Reference: <https://learn.microsoft.com/en-us/entra/identity/conditional-access/plan-conditional-access>
- **D.** Microsoft 365 Business Basic does not include Microsoft Entra ID P1 or P2 licensing required for Conditional Access features and cannot use risk-based policies. Reference: <https://learn.microsoft.com/en-us/entra/identity/conditional-access/plan-conditional-access>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAZ-305%20139ea6d6%5D%20A%20company%20uses%20Microsoft%20Entra%20ID%20and%20wants%20to%20implement%20Con&exam=AZ-305&question=139ea6d6>)

</details>

## <a id="q-5e5d98d0"></a>Question 4 · ID 5e5d98d0

*Domain: Design identity, governance, and monitoring solutions*

You are a security administrator for a large enterprise with multiple Azure subscriptions. A team lead named UserA needs the ability to assign specific roles to team members within a resource group named RG-Project1. UserA should only be able to assign the Virtual Machine Contributor and Storage Blob Data Contributor roles, not any other roles. The solution must follow the principle of least privilege. Which role should you assign to UserA, and how should you configure it?

- **A.** Create a custom role with only Microsoft.Authorization/roleAssignments/write permission without any conditions.
- **B.** Assign the User Access Administrator role with conditions that constrain role assignments to only Virtual Machine Contributor and Storage Blob Data Contributor.
- **C.** Assign the Owner role at the resource group scope with conditions limiting role assignments.
- **D.** Assign the Role Based Access Control Administrator role with conditions that constrain role assignments to only Virtual Machine Contributor and Storage Blob Data Contributor.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Creating a custom role with roleAssignments/write permission without conditions would allow the user to assign any role, not just the two specified roles. This does not follow the principle of least privilege for the stated requirement. Reference: <https://learn.microsoft.com/en-us/azure/role-based-access-control/delegate-role-assignments-portal>
- **B.** While User Access Administrator can assign roles and supports conditions, it has more permissions than Role Based Access Control Administrator. Using User Access Administrator when Role Based Access Control Administrator would suffice violates the principle of least privilege. Reference: <https://learn.microsoft.com/en-us/azure/role-based-access-control/delegate-role-assignments-overview>
- **C.** The Owner role grants full access to all resources in the scope, including the ability to manage access, which far exceeds the requirement. This would not follow the principle of least privilege even with conditions applied. Reference: <https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/privileged>
- **D.** The Role Based Access Control Administrator role is designed specifically for delegating role assignment management to others with fewer permissions than User Access Administrator. By adding conditions that constrain which roles can be assigned, you limit UserA to only assign the specified roles, following least privilege best practices. Reference: <https://learn.microsoft.com/en-us/azure/role-based-access-control/delegate-role-assignments-overview>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAZ-305%205e5d98d0%5D%20You%20are%20a%20security%20administrator%20for%20a%20large%20enterprise%20with&exam=AZ-305&question=5e5d98d0>)

</details>

## <a id="q-89f85dbf"></a>Question 5 · ID 89f85dbf

*Domain: Design identity, governance, and monitoring solutions*

You are creating a custom role that includes data plane actions for Azure Storage blobs. The role includes the DataActions permission Microsoft.Storage/storageAccounts/blobServices/containers/blobs/read. You need the custom role to be available for assignment across multiple subscriptions that belong to a single management group named Finance-MG. Where can this custom role be assigned?

- **A.** At the Finance-MG management group scope and all child scopes including subscriptions and resource groups
- **B.** Only at the individual storage account resource scope where blob data access is required
- **C.** At the subscription, resource group, and resource scopes within Finance-MG, but not at the Finance-MG management group scope itself
- **D.** The custom role cannot be created because DataActions are not supported when a management group is in AssignableScopes

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Custom roles containing DataActions cannot be assigned at the management group scope. The role can only be assigned at subscription scope or below, even though Finance-MG is in AssignableScopes. Reference: <https://learn.microsoft.com/en-us/azure/role-based-access-control/custom-roles>
- **B.** While the role can be assigned at the resource scope, it is not limited to only that scope. The role can be assigned at any scope from subscription level down to resource level within the management group. Reference: <https://learn.microsoft.com/en-us/azure/role-based-access-control/custom-roles>
- **C.** Custom roles with DataActions cannot be assigned at the management group scope. However, you can create a custom role with DataActions and include a management group in AssignableScopes, which allows the role to be assigned at subscription and lower scopes within that management group. Reference: <https://learn.microsoft.com/en-us/azure/role-based-access-control/custom-roles>
- **D.** This is incorrect. You can create a custom role with DataActions and include a management group in AssignableScopes. The limitation is only that the role cannot be assigned at the management group scope itself. Reference: <https://learn.microsoft.com/en-us/azure/role-based-access-control/custom-roles>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAZ-305%2089f85dbf%5D%20You%20are%20creating%20a%20custom%20role%20that%20includes%20data%20plane%20acti&exam=AZ-305&question=89f85dbf>)

</details>

## <a id="q-535ff009"></a>Question 6 · ID 535ff009

*Domain: Design data storage solutions*

Your company has file servers at five branch offices with a total of 2 TB of data. Files are frequently accessed during the first two weeks after creation but rarely accessed afterward. You are designing an Azure File Sync deployment to centralize data while minimizing local storage costs at each branch. Which cloud tiering configuration should you recommend?

- **A.** Enable cloud tiering with only the volume free space policy set to 80 percent without configuring the date policy.
- **B.** Enable cloud tiering with a date policy set to 60 days and disable the volume free space policy completely.
- **C.** Enable cloud tiering with a date policy set to 14 days and a volume free space policy of 20 percent.
- **D.** Disable cloud tiering and configure Azure Backup to archive files older than two weeks to minimize local storage consumption.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** While this would free up space, it does not consider the access pattern. Files may be tiered even if recently accessed, potentially causing unnecessary recall operations and egress costs. Reference: <https://learn.microsoft.com/en-us/azure/storage/file-sync/file-sync-cloud-tiering-policy>
- **B.** A 60-day date policy does not align with the two-week access pattern, keeping cold files local longer than necessary. Additionally, disabling volume free space policy could lead to disk space issues on local servers. Reference: <https://learn.microsoft.com/en-us/azure/storage/file-sync/file-sync-cloud-tiering-policy>
- **C.** The date policy tiers files not accessed within the specified days, which aligns with the two-week frequent access pattern. The volume free space policy ensures adequate local capacity for hot files and new file operations. Both policies work together optimally. Reference: <https://learn.microsoft.com/en-us/azure/storage/file-sync/file-sync-cloud-tiering-policy>
- **D.** Disabling cloud tiering means all data remains on the local servers, which does not minimize local storage costs. Azure Backup is for data protection, not for reducing local storage footprint. Reference: <https://learn.microsoft.com/en-us/azure/storage/file-sync/file-sync-cloud-tiering-overview>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAZ-305%20535ff009%5D%20Your%20company%20has%20file%20servers%20at%20five%20branch%20offices%20with%20a%20&exam=AZ-305&question=535ff009>)

</details>

## <a id="q-84422bc6"></a>Question 7 · ID 84422bc6

*Domain: Design infrastructure solutions*

You are configuring an Azure Batch pool for a video transcoding application. The application binaries and supporting libraries total 500 MB and must be deployed to all compute nodes when they join the pool. You need to ensure that the application is automatically deployed without manually managing Azure Storage SAS URLs. What should you configure?

- **A.** Custom images with pre-installed applications
- **B.** Application packages at the pool level
- **C.** Resource files in the start task with SAS URLs
- **D.** Task application packages only

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** While custom images can include pre-installed applications, they require more maintenance effort when applications need updates and do not leverage the automatic deployment capabilities of application packages. Reference: <https://learn.microsoft.com/en-us/azure/batch/batch-application-packages>
- **B.** Pool application packages are automatically deployed to all nodes when they join the pool and when nodes are rebooted or reimaged. Azure Batch handles storage integration automatically without requiring manual SAS URL management. Reference: <https://learn.microsoft.com/en-us/azure/batch/batch-application-packages>
- **C.** Resource files with SAS URLs require manual management of storage access tokens and their expiration, which does not meet the requirement to avoid manual SAS URL management. Reference: <https://learn.microsoft.com/en-us/azure/batch/batch-application-packages>
- **D.** Task application packages are deployed only to nodes running specific tasks, not to all nodes in the pool. This would not ensure the application is available on all compute nodes. Reference: <https://learn.microsoft.com/en-us/azure/batch/batch-application-packages>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAZ-305%2084422bc6%5D%20You%20are%20configuring%20an%20Azure%20Batch%20pool%20for%20a%20video%20transcod&exam=AZ-305&question=84422bc6>)

</details>

## <a id="q-784285b0"></a>Question 8 · ID 784285b0

*Domain: Design business continuity solutions*

You are configuring Azure Traffic Manager to minimize RTO during a regional failover. The application requires the fastest possible detection of endpoint failures. What configuration should you recommend?

- **A.** Set the DNS TTL to 300 seconds and use TCP health probes
- **B.** Configure the Always serve traffic option for endpoints
- **C.** Set the probing interval to 30 seconds and increase the tolerated number of failures
- **D.** Set the probing interval to 10 seconds and reduce the tolerated number of failures

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Increasing DNS TTL to 300 seconds causes clients to cache DNS responses longer, which delays failover since clients continue using stale DNS records pointing to the failed endpoint. Reference: <https://learn.microsoft.com/en-us/azure/traffic-manager/traffic-manager-faqs>
- **B.** Always serve traffic disables health monitoring entirely, which prevents automatic failover and causes traffic to continue flowing to unhealthy endpoints during failures. Reference: <https://learn.microsoft.com/en-us/azure/traffic-manager/traffic-manager-monitoring>
- **C.** Increasing the probing interval to 30 seconds and higher failure tolerance slows down failure detection, extending the time before Traffic Manager redirects traffic away from an unhealthy endpoint. Reference: <https://learn.microsoft.com/en-us/azure/traffic-manager/traffic-manager-monitoring>
- **D.** Fast probing with a 10-second interval and reduced tolerated failures enables the quickest detection of endpoint degradation. This allows Traffic Manager to mark an endpoint as unhealthy faster and redirect traffic to healthy endpoints more quickly. Reference: <https://learn.microsoft.com/en-us/azure/traffic-manager/traffic-manager-monitoring>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAZ-305%20784285b0%5D%20You%20are%20configuring%20Azure%20Traffic%20Manager%20to%20minimize%20RTO%20du&exam=AZ-305&question=784285b0>)

</details>

## <a id="q-48371303"></a>Question 9 · ID 48371303

*Domain: Design business continuity solutions*

You have an Azure App Service web app in the Standard tier. You need to configure the application for continuous deployment where code is automatically deployed to a staging environment and then automatically swapped to production after warming up. Auto swap must be used. What should you verify before implementing this solution?

- **A.** The web app is running on Windows, as auto swap is not supported on Linux
- **B.** The web app has at least 20 deployment slots available
- **C.** The web app is deployed across multiple regions with Traffic Manager
- **D.** The web app uses a custom health check endpoint configured in Traffic Manager

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Auto swap streamlines continuous deployment scenarios with zero cold starts and zero downtime. However, auto swap is not supported in web apps on Linux and Web App for Containers. You must verify the web app runs on Windows before implementing auto swap. Reference: <https://learn.microsoft.com/en-us/azure/app-service/deploy-staging-slots>
- **B.** The Standard tier supports up to 5 deployment slots, and auto swap only requires one staging slot and one production slot. Having 20 slots is not a prerequisite and would require Premium tier. Reference: <https://learn.microsoft.com/en-us/azure/app-service/deploy-staging-slots>
- **C.** Auto swap functionality is independent of multi-region deployment and Traffic Manager configuration. Auto swap operates between deployment slots within a single App Service app and does not require multi-region setup. Reference: <https://learn.microsoft.com/en-us/azure/app-service/deploy-staging-slots>
- **D.** Auto swap is configured at the App Service level between deployment slots and does not depend on Traffic Manager health checks. The warm-up process uses Application Initialization or custom warm-up, not Traffic Manager monitoring. Reference: <https://learn.microsoft.com/en-us/azure/app-service/deploy-staging-slots>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAZ-305%2048371303%5D%20You%20have%20an%20Azure%20App%20Service%20web%20app%20in%20the%20Standard%20tier.%20&exam=AZ-305&question=48371303>)

</details>

## <a id="q-2b08f126"></a>Question 10 · ID 2b08f126

*Domain: Design infrastructure solutions*

Your organization is planning to migrate 12,000 servers from a VMware environment to Azure. You plan to use Azure Migrate for discovery and assessment. You need to recommend an appliance deployment strategy that meets the discovery requirements for all servers. What should you recommend?

- **A.** Deploy the Azure Migrate appliance on a physical server to increase discovery capacity
- **B.** Deploy multiple Azure Migrate appliances, ensuring no overlap in discovered servers between appliances
- **C.** Deploy a single Azure Migrate appliance connected to multiple vCenter Servers
- **D.** Deploy the Azure Migrate appliance with the Premium SKU to support additional servers

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Deploying the appliance as a physical server does not increase the discovery capacity. The same 10,000 server limit applies regardless of whether the appliance runs on a VM or physical server. Reference: <https://learn.microsoft.com/en-us/azure/migrate/common-questions-appliance>
- **B.** A single Azure Migrate appliance can discover up to 10,000 servers in a VMware environment. For 12,000 servers, multiple appliances are required, and overlap must be avoided to prevent duplicate discoveries that could cause replication issues. Reference: <https://learn.microsoft.com/en-us/azure/migrate/common-questions-appliance>
- **C.** A single appliance has a maximum limit of 10,000 VMware servers, which is insufficient for 12,000 servers. While an appliance can connect to multiple vCenter Servers, the total server limit still applies. Reference: <https://learn.microsoft.com/en-us/azure/migrate/common-questions-appliance>
- **D.** Azure Migrate appliances do not have SKU tiers. The appliance has fixed discovery limits regardless of configuration, and the limit for VMware environments is 10,000 servers per appliance. Reference: <https://learn.microsoft.com/en-us/azure/migrate/common-questions-appliance>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAZ-305%202b08f126%5D%20Your%20organization%20is%20planning%20to%20migrate%2012%2C000%20servers%20from&exam=AZ-305&question=2b08f126>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Microsoft. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← Azure exams](../README.md) · [All exams](../../README.md)
