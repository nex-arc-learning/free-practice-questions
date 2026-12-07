[← Azure exams](../README.md) · [All exams](../../README.md)

# Azure SC-500: Cloud and AI Security Controls on Azure — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [20 more free questions and the full practice exam](<https://nex-arc-learning.com/azure/sc-500>)

## <a id="q-91621965"></a>Question 1 · ID 91621965

*Domain: Secure storage, databases, and networking*

You have an Azure subscription that contains a storage account named storage1 and a virtual network named VNet1 that hosts an application on virtual machines. You create a private endpoint for the blob service of storage1 in a subnet of VNet1, and you set public network access on storage1 to Disabled. The virtual machines use the Azure-provided DNS service, and they still resolve the blob host name of storage1 to a public address, so every application request now fails. You need to make the application reach storage1 through the private endpoint. What should you do?

- **A.** Configure the application to address storage1 by its privatelink.blob.core.windows.net subdomain URL.
- **B.** Create the privatelink.blob.core.windows.net private DNS zone, link it to VNet1, and add an A record for storage1.
- **C.** Add a virtual network rule for the private endpoint's subnet to the storage1 firewall.
- **D.** Change the application's connection string to address storage1 by the private endpoint's IP address instead of its host name.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** The privatelink subdomain is an intermediate CNAME target inside Azure, and Microsoft says explicitly not to connect to the storage account using its privatelink subdomain URL. Without the private DNS zone in place that name has no address record to resolve to in VNet1, so the request fails for the same reason as before. Reference: <https://learn.microsoft.com/en-us/azure/storage/common/storage-private-endpoints>
- **B.** Microsoft states that the FQDN of the service automatically resolves to a public IP address and that you must change your DNS configuration to resolve to the private endpoint's address, and that private endpoint zone configurations generate automatically only when the recommended naming scheme is used, which for the blob subresource is privatelink.blob.core.windows.net. A private DNS zone overrides resolution only for the virtual networks linked to it, so creating the zone with the account's A record and linking it to VNet1 makes the existing host name resolve to the endpoint while connection URLs stay unchanged. Reference: <https://learn.microsoft.com/en-us/azure/private-link/private-endpoint-dns>
- **C.** Storage firewall rules, virtual network rules included, control only what may reach the account's public endpoint, and Microsoft notes that network rules have no effect unless the default action is Deny. Blocking traffic from all networks already allows traffic only through a private endpoint, so it is name resolution, not a firewall rule, that must send the virtual machines to that endpoint. Reference: <https://learn.microsoft.com/en-us/azure/storage/common/storage-network-security-set-default-access>
- **D.** Microsoft's instruction is to use the same connection string over a private endpoint as you would otherwise, because DNS resolution is what routes the connection over the private link. Abandoning the account host name discards the name that the service certificate and the storage authorization flow are issued for, and the literal address then has to be tracked in every application and rewritten whenever an endpoint is replaced. Reference: <https://learn.microsoft.com/en-us/azure/storage/common/storage-private-endpoints>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSC-500%2091621965%5D%20You%20have%20an%20Azure%20subscription%20that%20contains%20a%20storage%20accou&exam=SC-500&question=91621965>)

</details>

## <a id="q-5957f96f"></a>Question 2 · ID 5957f96f

*Domain: Manage and monitor security posture*

You have a Log Analytics workspace named Workspace1 that has Microsoft Sentinel enabled and that contains a custom table named GatewayAudit\_CL with columns for TimeGenerated, SourceIp, and Action. A gateway appliance sends records to the table through the Logs Ingestion API, but its payload uses different field names, nests the action inside a JSON property, and includes verbose debug records that must not be stored. The appliance vendor cannot change the payload, and the table schema must stay as it is. What should you configure?

- **A.** A client-side transformation on the data source of the data collection rule
- **B.** A Logic Apps workflow that renames the payload fields and reposts each record to the API
- **C.** An ingestion-time transformation in the data flow of the data collection rule
- **D.** A stream declaration in the data collection rule that mirrors the columns of GatewayAudit\_CL

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Client-side transformations are assigned to a dataSources entry and run locally on Azure Monitor Agent on a virtual machine before data leaves the resource, which is why they reduce network cost. The gateway appliance posts through a REST client rather than through the agent, so there is no agent-side stage in which such a transformation could run. Reference: <https://learn.microsoft.com/en-us/azure/azure-monitor/data-collection/data-collection-rule-overview>
- **B.** Reshaping in an external workflow duplicates functionality the ingestion pipeline already provides, adds a billed Logic Apps run for every record, and leaves the schema mismatch in place if the appliance ever posts directly. Microsoft's documented answer for a payload that doesn't match the target table is a transformation in the data collection rule. Reference: <https://learn.microsoft.com/en-us/azure/azure-monitor/logs/logs-ingestion-api-overview>
- **C.** Data sent to the Logs Ingestion API must match the structure the rule expects but not the structure of the target table, because the rule can include a transformation that converts the data to match the table. The transformation is a KQL statement in the rule's data flow that runs against each incoming record after Azure Monitor receives it and before it is stored, so it can rename and project fields, flatten a nested property, and drop the debug records in one place without touching the table schema or the sender. Reference: <https://learn.microsoft.com/en-us/azure/azure-monitor/data-collection/data-collection-transformations>
- **D.** The stream declaration must list the columns of the incoming data, not the columns of the destination table; Microsoft's guidance for the sample rule is to change the column list to the columns in your incoming data. Declaring the table's columns instead would misdescribe the payload, and a declaration performs no filtering, so the debug records would still be stored. Reference: <https://learn.microsoft.com/en-us/azure/azure-monitor/logs/logs-ingestion-api-overview>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSC-500%205957f96f%5D%20You%20have%20a%20Log%20Analytics%20workspace%20named%20Workspace1%20that%20has&exam=SC-500&question=5957f96f>)

</details>

## <a id="q-ef0e6190"></a>Question 3 · ID ef0e6190

*Domain: Manage identity, access, and governance*

Your company uses two Microsoft Entra tenants: a production tenant that contains a Recovery Services vault named Vault1, and a security tenant in which a security administrator created a Resource Guard named Guard1 in the same Azure region as Vault1. A backup administrator named Backup1, who owns Vault1, must now enable multi-user authorization on Vault1 and select Guard1. Backup1 must not be able to perform any operation that Guard1 protects. You need to assign Backup1 the access required on Guard1. What should you do?

- **A.** Assign Backup1 the Contributor role on the resource group that contains Guard1.
- **B.** Assign Backup1 the Backup MUA Admin role on the Guard1 subscription.
- **C.** Assign Backup1 the Backup MUA Operator role on Guard1.
- **D.** Assign Backup1 the Reader role on Guard1 in the security tenant.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Contributor on the Resource Guard or its containing scope overrides multi-user authorization on the associated vault and additionally allows deleting the guard itself. That is the exact permission combination the documented usage scenarios warn against for the backup admin. Reference: <https://learn.microsoft.com/en-us/azure/backup/multi-user-authorization-concept>
- **B.** Backup MUA Admin belongs to the security admin who acts as gatekeeper of the guard, and granting it to the backup admin also confers delete permissions on the Resource Guard. Microsoft's best practice is to grant only Backup MUA Operator, temporarily, so that no delete permission on the guard ever reaches the vault owner. References: <https://learn.microsoft.com/en-us/azure/backup/multi-user-authorization-concept> and <https://learn.microsoft.com/en-us/azure/backup/azure-backup-data-protection-best-practices>
- **C.** Backup MUA Operator is the role that lets a holder perform the critical operations the Resource Guard protects, so a standing assignment defeats the control. Microsoft states the backup admin must not hold Contributor, Backup MUA Admin, or Backup MUA Operator on the guard, and that this role should be granted only just in time for an approved operation. Reference: <https://learn.microsoft.com/en-us/azure/backup/multi-user-authorization-concept>
- **D.** To enable multi-user authorization on a vault, the vault admin must have the Reader role on the Resource Guard or on the subscription that contains it, and the guard must be in the same region as the vault. Because Backup1 lives in the production tenant, the assignment adds Backup1 as a guest in the security tenant. Reader permits selecting and associating Guard1 but authorizes none of the protected critical operations. Reference: <https://learn.microsoft.com/en-us/azure/backup/multi-user-authorization>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSC-500%20ef0e6190%5D%20Your%20company%20uses%20two%20Microsoft%20Entra%20tenants%3A%20a%20production%20&exam=SC-500&question=ef0e6190>)

</details>

## <a id="q-df4480aa"></a>Question 4 · ID df4480aa

*Domain: Secure storage, databases, and networking*

You have an Azure subscription named Sub1 that contains an Azure Database for MySQL flexible server named mysql1. The Defender for open-source relational databases plan is enabled for Sub1. During an audit, you discover that a reporting tool connects to mysql1 without encrypting its network traffic. You need to ensure that mysql1 rejects any client connection that is not encrypted and that clients negotiate at least TLS 1.2. The enforcement must apply to every client, including clients that are configured later. What should you do?

- **A.** Configure data encryption on mysql1 with a customer-managed key stored in Azure Key Vault.
- **B.** In the server parameters of mysql1, set require\_secure\_transport to ON and set tls\_version to TLS 1.2.
- **C.** Create a private endpoint for mysql1, and then set public network access to Disabled.
- **D.** Update the connection string of the reporting tool to require an encrypted connection and to validate the server certificate.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Data encryption with a customer-managed key is bring your own key protection for data at rest: the server's user-assigned managed identity wraps and unwraps the data encryption key in the vault. It changes who controls the key that protects stored data and has no bearing on how a client session is transported, so an unencrypted connection is still accepted. Reference: <https://learn.microsoft.com/en-us/azure/mysql/security/security-customer-managed-key>
- **B.** require\_secure\_transport decides whether unencrypted sessions are accepted: Microsoft documents that with the parameter OFF the server accepts unencrypted connections in addition to encrypted ones, and that a client attempting an unencrypted session against a server with it ON receives the error 'Connections using insecure transport are prohibited'. The tls\_version parameter then pins the accepted protocol, with TLS 1.2 as the default configuration. Both are server-side parameters, so the rule holds for every current and future client. The Defender plan alerts on anomalous access patterns and enforces no transport policy of its own. References: <https://learn.microsoft.com/en-us/azure/mysql/security/security-tls-how-to-connect> and <https://learn.microsoft.com/en-us/azure/defender-for-cloud/defender-for-databases-introduction>
- **C.** Restricting mysql1 to private connectivity changes which networks can reach the server, not how the sessions that do reach it are protected. A reporting tool inside the permitted network would keep connecting without TLS, because the server parameter that prohibits insecure transport would still be off. Reference: <https://learn.microsoft.com/en-us/azure/mysql/security/security-tls-how-to-connect>
- **D.** Client-side settings such as ssl-mode=REQUIRED only force that one client to negotiate TLS, and Microsoft notes that a server with require\_secure\_transport set to OFF still accepts an encrypted connection - the server never demands one. Any other tool, and any client added later, could continue to connect in the clear, so the requirement is not enforced centrally. Reference: <https://learn.microsoft.com/en-us/azure/mysql/security/security-tls-how-to-connect>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSC-500%20df4480aa%5D%20You%20have%20an%20Azure%20subscription%20named%20Sub1%20that%20contains%20an%20A&exam=SC-500&question=df4480aa>)

</details>

## <a id="q-60729ea1"></a>Question 5 · ID 60729ea1

*Domain: Secure storage, databases, and networking*

You have a general-purpose v2 storage account named opsdata4 that was created three months ago. Blob versioning, change feed, blob soft delete, and point-in-time restore are all enabled on opsdata4 for operational recovery. The finance team now needs each invoice blob in a new container to carry its own retention period, because different invoice types must stay immutable for different lengths of time. You need to support the per-object retention requirement on opsdata4. What should you do?

- **A.** Increase the blob soft delete retention period that is configured for the opsdata4 account.
- **B.** Create a container with version-level immutability support enabled, and disable point-in-time restore.
- **C.** Configure a locked container-level time-based retention policy on the new invoice container.
- **D.** Enable version-level immutability support for opsdata4 from the account's Data protection page.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** The soft delete retention period only controls how long a deleted or overwritten object stays recoverable through Undelete Blob. It applies uniformly to the whole account, grants no write or delete protection, and cannot express a per-object retention requirement. Reference: <https://learn.microsoft.com/en-us/azure/storage/blobs/soft-delete-blob-overview>
- **B.** Only version-level WORM lets an individual object carry its own time-based retention policy, and although account-level support exists solely at account creation, version-level immutability support can be enabled on a new container in an existing account. Point-in-time restore isn't supported when version-level immutability is enabled on a storage account or on a container in the account, so it has to be turned off first; blob versioning, which version-level policies depend on, is already enabled. References: <https://learn.microsoft.com/en-us/azure/storage/blobs/point-in-time-restore-overview> and <https://learn.microsoft.com/en-us/azure/storage/blobs/immutable-version-level-worm-policies>
- **C.** A time-based retention policy configured at container scope applies the same interval to every blob in that container, and individual blobs can't be configured with their own immutability policies under container-level WORM. Invoice types that need different retention lengths therefore can't be distinguished. Reference: <https://learn.microsoft.com/en-us/azure/storage/blobs/immutable-storage-overview>
- **D.** Support for version-level immutability can be enabled at the account level only when the storage account is created, and there is no option to enable it for a pre-existing account. Because opsdata4 already exists, the account-scoped switch is unavailable and the per-object requirement has to be met at container scope. Reference: <https://learn.microsoft.com/en-us/azure/storage/blobs/immutable-policy-configure-version-scope>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSC-500%2060729ea1%5D%20You%20have%20a%20general-purpose%20v2%20storage%20account%20named%20opsdata4&exam=SC-500&question=60729ea1>)

</details>

## <a id="q-ed6a9049"></a>Question 6 · ID ed6a9049

*Domain: Secure compute*

You have an Azure API Management instance named APIM1 that publishes an API named PaymentsAPI to a backend web app. Client apps are registered in your Microsoft Entra tenant and already obtain access tokens from Microsoft Entra ID. Your security standard states that a request whose bearer token was issued for a different API in the tenant must be rejected by the gateway with HTTP 401 and must never reach the backend web app. What should you add to the inbound policy definition of PaymentsAPI?

- **A.** An authentication-managed-identity policy that targets the backend web app.
- **B.** A validate-client-certificate policy that checks the caller's certificate.
- **C.** A validate-azure-ad-token policy that lists PaymentsAPI as the accepted audience.
- **D.** An ip-filter policy that allows only the address ranges used by the registered client apps.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Managed identity authentication is a service-side mechanism: API Management obtains a token from Microsoft Entra ID for its own identity so it can authenticate to the backend. It secures the onward hop and performs no validation of the token that the client presented to the gateway. Reference: <https://learn.microsoft.com/en-us/azure/api-management/authentication-authorization-overview>
- **B.** This policy validates a certificate presented by the client against rules and claims managed in API Management, which is the mutual TLS client-side option. It authenticates the transport-level identity of the caller and inspects no audience or issuer claim inside the OAuth 2.0 access token. Reference: <https://learn.microsoft.com/en-us/azure/api-management/authentication-authorization-overview>
- **C.** The validate-azure-ad-token policy enforces the existence and validity of a JWT provided by the Microsoft Entra service, and its audiences element holds the list of acceptable audience claims that may be present on the token; if none of them matches, validation fails. Validation runs in the inbound section, so a token minted for another API is rejected at the gateway before the request is forwarded, and the policy returns HTTP 401 by default. Reference: <https://learn.microsoft.com/en-us/azure/api-management/validate-azure-ad-token-policy>
- **D.** The ip-filter policy allows or denies calls by source IP address and is documented as a way to reduce the attack surface, not as an authorization check. It never parses the bearer token, so a token issued for a different API would pass as long as the caller came from an allowed address. Reference: <https://learn.microsoft.com/en-us/azure/api-management/mitigate-owasp-api-threats>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSC-500%20ed6a9049%5D%20You%20have%20an%20Azure%20API%20Management%20instance%20named%20APIM1%20that%20p&exam=SC-500&question=ed6a9049>)

</details>

## <a id="q-5c38e65e"></a>Question 7 · ID 5c38e65e

*Domain: Manage identity, access, and governance*

Your company has an Azure subscription named Sub1 in which project teams create their own key vaults for short-lived projects. A new data-retention standard states that after a vault is deleted, its contents must remain recoverable for exactly 30 days and that no administrator may destroy them sooner. A policy assignment already requires purge protection on every new key vault in Sub1. You need to ensure that the key vaults created for future projects meet the standard. What should you do?

- **A.** Create the vaults with the default retention period, and add a decommissioning runbook that purges each deleted vault on the thirtieth day.
- **B.** Set the soft-delete retention period of each new key vault to 30 days at the time the vault is created.
- **C.** Grant the platform team the purge permission on the new vaults, and have them purge each vault 30 days after deletion.
- **D.** Change the soft-delete retention period of each new vault to 30 days after it is deployed.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** The default interval is 90 days, and purge protection blocks the runbook: a deleted vault cannot be purged until the retention period elapses, and no administrator role or permission can override, disable, or circumvent that protection. The runbook's purge call fails on day 30. Reference: <https://learn.microsoft.com/en-us/azure/key-vault/general/key-vault-recovery>
- **B.** The retention interval is fixed for the life of a vault: Microsoft documents that it is configured during vault creation, accepts a value from 7 to 90 days, and cannot be changed afterwards, and that the same interval governs both soft delete and the purge protection retention policy. Choosing 30 days at creation therefore keeps a deleted vault's contents recoverable for exactly 30 days, while the required purge protection stops anyone from destroying them earlier and Key Vault purges them when the interval ends. Reference: <https://learn.microsoft.com/en-us/azure/key-vault/general/soft-delete-overview>
- **C.** Holding the purge permission is not enough on a vault that has purge protection: the protection is designed so that no role or permission lets a caller purge a deleted vault before the retention period passes, which is the entire difference between soft delete alone and purge protection. Reference: <https://learn.microsoft.com/en-us/azure/key-vault/general/soft-delete-overview>
- **D.** Once the retention interval is set and saved for a vault, it cannot be changed for that vault, so a post-deployment edit is not a supported operation and the vault keeps whatever interval it was created with. Reference: <https://learn.microsoft.com/en-us/azure/templates/microsoft.keyvault/vaults>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSC-500%205c38e65e%5D%20Your%20company%20has%20an%20Azure%20subscription%20named%20Sub1%20in%20which%20p&exam=SC-500&question=5c38e65e>)

</details>

## <a id="q-d2ce59f4"></a>Question 8 · ID d2ce59f4

*Domain: Manage and monitor security posture*

Your company uses Microsoft Security Copilot with three workspaces and three capacity resources. The finance department asks which users are consuming the Security Compute Units that are billed to the capacity associated with the tenant's default workspace, and how much of that consumption comes from the embedded Security Copilot experiences rather than from the standalone portal. You must produce the breakdown for the last 30 days with the least administrative effort. What should you use?

- **A.** A Microsoft Purview Audit search of the Security Copilot activity records
- **B.** The Security Copilot Cost Estimator, sized for the number of Copilot users
- **C.** Cost analysis in Microsoft Cost Management for the resource group that holds the capacity
- **D.** The usage monitoring dashboard in Owner settings, filtered by Copilot experience

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Purview audit logging records administrator actions, user actions, and system responses so that Copilot activity can be investigated for compliance. It is not a capacity report and totals no provisioned or overage unit consumption per capacity or workspace. Reference: <https://learn.microsoft.com/en-us/copilot/security/owner-settings>
- **B.** The Cost Estimator projects how many Security Compute Units an organization may need based on its number of Security Copilot users. It is a forward-looking sizing calculator with no view of historical consumption by user, workspace, or experience. Reference: <https://learn.microsoft.com/en-us/copilot/security/owner-settings>
- **C.** Azure billing views, which the usage dashboard itself links to, report what the capacity resource costs. They attribute charges to the resource rather than to the sessions, users, or Copilot experiences that consumed the units, so the requested split cannot be derived. Reference: <https://learn.microsoft.com/en-us/training/modules/configure-security-copilot-workspaces/6-monitor-manage-workspace-capacity>
- **D.** The usage monitoring dashboard holds up to 90 days of data, shows capacities on tabs at the top along with the workspace that is using each capacity, and reports provisioned and overage units used per session with the initiating user. Its Copilot experience dimension separates the standalone portal from the embedded experiences in Microsoft products and from Azure Logic Apps, and the results can be filtered and exported. Reference: <https://learn.microsoft.com/en-us/copilot/security/manage-usage>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSC-500%20d2ce59f4%5D%20Your%20company%20uses%20Microsoft%20Security%20Copilot%20with%20three%20work&exam=SC-500&question=d2ce59f4>)

</details>

## <a id="q-59a21a35"></a>Question 9 · ID 59a21a35

*Domain: Secure compute*

You have an Azure subscription that contains a production Azure Kubernetes Service (AKS) cluster named cluster1. Cluster1 uses Azure CNI networking, has three node pools, and currently has no network policy engine installed. You must add pod-level segmentation to the running cluster without creating a replacement cluster, and you must tell the application owners what disruption to expect while the change is applied. Which approach should you take?

- **A.** Set the network policy option of cluster1 to none first, and tell the owners that no node image change is needed.
- **B.** Run a cluster update to install the network policy engine during a maintenance window, and tell the owners that all node pools are reimaged together.
- **C.** Add a new node pool that has the network policy engine enabled, and tell the owners to redeploy their workloads to that pool.
- **D.** Install the network policy engine on one node pool at a time, and tell the owners that only one pool is unavailable at a time.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** The value none is the uninstall setting: it leaves the cluster with no controller enforcing policy, and creating NetworkPolicy resources without a controller that implements them has no effect. It adds no segmentation and is not a prerequisite for installing an engine on a cluster that has none. Reference: <https://kubernetes.io/docs/concepts/services-networking/network-policies/>
- **B.** You install Azure Network Policy Manager or Calico on an existing cluster with a cluster update that sets the network policy parameter, so no replacement cluster is needed. Microsoft warns that the upgrade process triggers each node pool to be reimaged simultaneously, and that within each node pool nodes follow the same reimaging process as a Kubernetes version upgrade, with buffer nodes temporarily added to minimize disruption to running applications. A maintenance window is therefore the right expectation to set with the application owners. Reference: <https://learn.microsoft.com/en-us/azure/aks/use-network-policies>
- **C.** The policy engine is selected once for the whole cluster in its network profile, not per node pool, so a new node pool cannot carry a different setting. This also forces every team to redeploy while the existing pools stay unsegmented. Reference: <https://learn.microsoft.com/en-us/azure/aks/use-network-policies>
- **D.** Microsoft states plainly that upgrading each node pool separately isn't supported when you install a policy engine on an existing cluster. The network policy engine is a cluster-level property of the network profile, so there is no per-node-pool rollout to stage. Reference: <https://learn.microsoft.com/en-us/azure/aks/use-network-policies>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSC-500%2059a21a35%5D%20You%20have%20an%20Azure%20subscription%20that%20contains%20a%20production%20Az&exam=SC-500&question=59a21a35>)

</details>

## <a id="q-b164a558"></a>Question 10 · ID b164a558

*Domain: Secure compute*

Your Microsoft Entra tenant contains 25 agents that authenticate with Microsoft Entra agent identities and 15 older agents that still authenticate with service principals. You create an access package named AP-Fleet whose only assignment policy has Who can get access set to For users, service principals, and agent identities in your directory, with the All agents scope. The service-principal agents cannot request AP-Fleet. You need every agent in the fleet to be able to request it, without duplicating the access package. What should you do?

- **A.** Change the existing policy's scope to For users and groups in your directory, and add the principals to a group.
- **B.** Select the 15 service principals inside the existing policy's All agents scope.
- **C.** Grant the 15 service principals the EntitlementManagement.ReadWrite.All application permission.
- **D.** Add a second assignment policy to AP-Fleet that uses the All Service principals scope option.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** That scope makes human users and group members the eligible requestors, which drops the agent identities that already work and still does not enable service principals. Entitlement management expects the directory scope that explicitly covers users, service principals, and agent identities, then a scope option per identity type. Reference: <https://learn.microsoft.com/en-us/entra/id-governance/agent-id-governance-overview>
- **B.** All agents is a scope option, not a picker of individual principals, so there is nothing to select inside it and the service principals remain ineligible. Eligibility for a different identity type is expressed by adding a policy with the matching scope option, not by enumerating objects inside an existing one. Reference: <https://learn.microsoft.com/en-us/entra/agent-id/agent-access-packages>
- **C.** That permission lets a caller administer catalogs, access packages, and policies; it does not make a principal an eligible requestor, which is decided by the assignment policy scope. Granting it also hands an automated identity tenant-wide write control over governance objects, contrary to the least-privilege model Microsoft prescribes for agent authorization. Reference: <https://learn.microsoft.com/en-us/entra/agent-id/authorization-agent-id>
- **D.** The All agents scope makes only Microsoft Entra agent identities eligible requestors. Microsoft documents that when agents use service principals rather than agent identities, you also create an access package assignment policy with the All Service principals option so those service principals in your directory can request the same access package. A second policy on AP-Fleet therefore covers both halves of the fleet from one package, with each policy carrying its own approval and lifecycle settings. Reference: <https://learn.microsoft.com/en-us/entra/agent-id/agent-access-packages>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSC-500%20b164a558%5D%20Your%20Microsoft%20Entra%20tenant%20contains%2025%20agents%20that%20authenti&exam=SC-500&question=b164a558>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Microsoft. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← Azure exams](../README.md) · [All exams](../../README.md)
