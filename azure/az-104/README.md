[← Azure exams](../README.md) · [All exams](../../README.md)

# Azure AZ-104: Administrator Associate — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [20 more free questions and the full practice exam](<https://nex-arc-learning.com/azure/az-104>)

## <a id="q-4c541ff9"></a>Question 1 · ID 4c541ff9

*Domain: Deploy and manage Azure compute resources*

You create an app named Web5 in Azure Container Apps with external ingress. You don't define any scale rules or replica limits. Web5 starts receiving steady web traffic. Which condition causes the default scale rule to add a replica to the active revision of Web5?

- **A.** CPU usage above 80 percent
- **B.** Over 10 concurrent HTTP requests
- **C.** Over 100 requests per second
- **D.** Every new HTTP request

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** CPU-based scaling uses a custom rule; the default scale rule is an HTTP rule. Reference: <https://learn.microsoft.com/en-us/azure/container-apps/scale-app>
- **B.** If you don't create a scale rule, the default HTTP rule applies with 0 to 10 replicas. The default concurrentRequests value is 10, calculated every 15 seconds as the requests in the past 15 seconds divided by 15. References: <https://learn.microsoft.com/en-us/azure/container-apps/scale-app> and <https://learn.microsoft.com/en-us/azure/templates/microsoft.app/containerapps>
- **C.** A value of 100 is used in the documentation's examples; the default concurrentRequests value is 10. Reference: <https://learn.microsoft.com/en-us/azure/container-apps/scale-app>
- **D.** The default HTTP concurrency is 10, not 1; adding a replica per concurrent request needs a concurrency of 1, as set explicitly in the scaling tutorial. References: <https://learn.microsoft.com/en-us/azure/container-apps/scale-app> and <https://learn.microsoft.com/en-us/azure/container-apps/tutorial-scaling>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAZ-104%204c541ff9%5D%20You%20create%20an%20app%20named%20Web5%20in%20Azure%20Container%20Apps%20with%20ex&exam=AZ-104&question=4c541ff9>)

</details>

## <a id="q-ef4b3e2d"></a>Question 2 · ID ef4b3e2d

*Domain: Manage Azure identities and governance*

You have a storage account named storage1 that contains containers named logs and audit. Shared Key authorization is disallowed for storage1. User1 is assigned a custom role on storage1 that has DataActions set to Microsoft.Storage/storageAccounts/blobServices/containers/blobs/\* and NotDataActions set to Microsoft.Storage/storageAccounts/blobServices/containers/blobs/delete. User1 is also assigned Storage Blob Data Contributor on logs. User1 tries to delete one blob in each container by using Microsoft Entra credentials. Where does the delete succeed?

- **A.** logs only
- **B.** Neither container
- **C.** Both containers
- **D.** audit only

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** NotDataActions only subtracts delete from the custom role's own grant. Storage Blob Data Contributor on logs grants blob delete there, and a second role that grants an excluded action allows it. References: <https://learn.microsoft.com/en-us/azure/role-based-access-control/role-definitions> and <https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/storage#storage-blob-data-contributor> and <https://learn.microsoft.com/en-us/azure/storage/blobs/authorize-access-azure-active-directory>
- **B.** NotDataActions isn't a deny rule. The Storage Blob Data Contributor assignment on logs still grants the delete action in that container. References: <https://learn.microsoft.com/en-us/azure/role-based-access-control/role-definitions> and <https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/storage#storage-blob-data-contributor>
- **C.** The custom role doesn't grant delete anywhere, and the Storage Blob Data Contributor assignment is scoped to logs, so it doesn't apply to audit. References: <https://learn.microsoft.com/en-us/azure/role-based-access-control/role-definitions> and <https://learn.microsoft.com/en-us/azure/role-based-access-control/scope-overview> and <https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/storage#storage-blob-data-contributor>
- **D.** At audit, only the custom role applies, and its effective data permissions are DataActions minus NotDataActions, which excludes delete. References: <https://learn.microsoft.com/en-us/azure/role-based-access-control/role-definitions> and <https://learn.microsoft.com/en-us/azure/storage/blobs/authorize-access-azure-active-directory>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAZ-104%20ef4b3e2d%5D%20You%20have%20a%20storage%20account%20named%20storage1%20that%20contains%20cont&exam=AZ-104&question=ef4b3e2d>)

</details>

## <a id="q-d20c976e"></a>Question 3 · ID d20c976e

*Domain: Monitor and maintain Azure resources*

You have an Azure subscription that contains a GRS Recovery Services vault named Vault1 in East US 2 with Cross Region Restore enabled. The paired region is Central US. You start a secondary region restore of a VM by using Restore disks. You need to select the staging location. What should you select?

- **A.** A premium account in the vault's region
- **B.** A storage account in Central US
- **C.** A storage account in East US 2
- **D.** A storage account in any paired region

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** The vault's own region is the primary region; Cross Region Restore stages data in the secondary region. References: <https://learn.microsoft.com/en-us/azure/backup/backup-azure-arm-restore-vms> and <https://learn.microsoft.com/en-us/azure/backup/backup-azure-backup-faq>
- **B.** For Cross Region Restores, the staging location (storage account) must be in the region that the vault treats as its secondary region. References: <https://learn.microsoft.com/en-us/azure/backup/backup-azure-arm-restore-vms> and <https://learn.microsoft.com/en-us/azure/backup/backup-create-recovery-services-vault>
- **C.** East US 2 is the vault's primary region; the staging account for Cross Region Restore must be in the secondary region. Reference: <https://learn.microsoft.com/en-us/azure/backup/backup-azure-arm-restore-vms>
- **D.** The staging account must be in the specific secondary region of the vault, Central US. Reference: <https://learn.microsoft.com/en-us/azure/backup/backup-azure-arm-restore-vms>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAZ-104%20d20c976e%5D%20You%20have%20an%20Azure%20subscription%20that%20contains%20a%20GRS%20Recovery%20&exam=AZ-104&question=d20c976e>)

</details>

## <a id="q-b51d0625"></a>Question 4 · ID b51d0625

*Domain: Implement and manage virtual networking*

You have an Azure subscription that contains a Standard public load balancer named LB1 with one frontend IP address. LB1 provides default outbound SNAT for a virtual machine scale set that autoscaled from 45 to 120 instances during a sales event. New outbound connections from the instances began failing intermittently after the scale-out. Which change caused the failures?

- **A.** a shorter outbound idle timeout
- **B.** exhaustion of the frontend's 64,000 ports
- **C.** a smaller per-instance SNAT allocation
- **D.** probe failures on the new instances

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Idle timeout releases SNAT ports from idle connections; the default timeout is 4 minutes for all rule types, so scaling out didn't change it. References: <https://learn.microsoft.com/en-us/azure/load-balancer/load-balancer-tcp-reset> and <https://learn.microsoft.com/en-us/azure/load-balancer/load-balancer-outbound-connections>
- **B.** SNAT exhaustion occurs when a backend instance runs out of its given SNAT ports, and the load balancer can still have unused SNAT ports; the per-instance allocation, not the frontend total, shrank. Reference: <https://learn.microsoft.com/en-us/azure/load-balancer/load-balancer-outbound-connections>
- **C.** Default port allocation assigns SNAT ports based on the backend pool size: 1,024 ports per instance for 1 to 50 instances, but 256 ports for 101 to 200 instances with a single frontend IP. Outbound connections fail when an instance runs out of its given SNAT ports, and default allocation is a conservative method that isn't recommended for production outbound connectivity. References: <https://learn.microsoft.com/en-us/azure/load-balancer/load-balancer-outbound-connections> and <https://learn.microsoft.com/en-us/troubleshoot/azure/load-balancer/troubleshoot-outbound-connection>
- **D.** A health probe failure stops new inbound connections to an instance; outbound connectivity isn't affected by health probe failures, only inbound. Reference: <https://learn.microsoft.com/en-us/azure/load-balancer/load-balancer-custom-probe-overview>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAZ-104%20b51d0625%5D%20You%20have%20an%20Azure%20subscription%20that%20contains%20a%20Standard%20publ&exam=AZ-104&question=b51d0625>)

</details>

## <a id="q-eeee5ba9"></a>Question 5 · ID eeee5ba9

*Domain: Manage Azure identities and governance*

You have a pay-as-you-go Azure subscription named Sub1, and you are a Contributor on Sub1. A deployment of virtual machines in West Europe fails because it would exceed an adjustable compute quota for that region. The deployment must succeed without changing the VM sizes or the region. What should you do?

- **A.** Create an Azure Advisor alert.
- **B.** Request more in My quotas.
- **C.** Move the VMs to a new resource group.
- **D.** Raise Sub1's budget.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Advisor analyzes resource configuration and usage to provide recommendations; an alert on those recommendations doesn't raise a quota. Reference: <https://learn.microsoft.com/en-us/azure/advisor/advisor-overview>
- **B.** Paid subscriptions can request quota increases, and an account with the Contributor role can submit a request for an adjustable quota directly from My quotas in Azure Quotas. References: <https://learn.microsoft.com/en-us/azure/quotas/quickstart-increase-quota-portal> and <https://learn.microsoft.com/en-us/azure/quotas/quotas-overview>
- **C.** Each subscription has a default value for each quota, so another resource group in Sub1 doesn't add capacity beyond the subscription's quota. Reference: <https://learn.microsoft.com/en-us/azure/quotas/quotas-overview>
- **D.** Budget thresholds only trigger notifications. Resources aren't affected and consumption isn't stopped, so a budget doesn't change a quota. Reference: <https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/tutorial-acm-create-budgets>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAZ-104%20eeee5ba9%5D%20You%20have%20a%20pay-as-you-go%20Azure%20subscription%20named%20Sub1%2C%20and%20&exam=AZ-104&question=eeee5ba9>)

</details>

## <a id="q-98f88827"></a>Question 6 · ID 98f88827

*Domain: Deploy and manage Azure compute resources*

You deploy a Bicep file in a Bash shell by using az deployment group create. The value for an array parameter named exampleArray is stored by itself in arrayContent.json, and exampleString is passed inline. The file contains only the JSON array, not a parameters file. Which value should you add to --parameters?

- **A.** exampleArray=arrayContent.json
- **B.** exampleArray=@<!-- -->arrayContent.json
- **C.** @<!-- -->arrayContent.json
- **D.** \--template-file arrayContent.json

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Without the @ prefix, the value is passed inline as the text arrayContent.json. Prefacing the file name with @ reads the file's content. Reference: <https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/deploy-cli>
- **B.** You can get the contents of a file to provide that content as an inline parameter by prefacing the file name with @, as in exampleArray=@<!-- -->arrayContent.json, where the file contains only the array. Reference: <https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/deploy-cli>
- **C.** Without a parameter name, the file is treated as a parameters file. This file contains only one parameter's value, so it must be assigned to exampleArray with @. References: <https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/deploy-cli> and <https://learn.microsoft.com/en-us/azure/azure-resource-manager/templates/parameter-files>
- **D.** \--template-file specifies the Bicep file or template that defines resources. A file with one parameter value isn't a template. Reference: <https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/deploy-cli>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAZ-104%2098f88827%5D%20You%20deploy%20a%20Bicep%20file%20in%20a%20Bash%20shell%20by%20using%20az%20deployme&exam=AZ-104&question=98f88827>)

</details>

## <a id="q-8c78d302"></a>Question 7 · ID 8c78d302

*Domain: Monitor and maintain Azure resources*

You have an Azure subscription that contains a virtual machine named VM1 that you failed over to West US by using Site Recovery. VM1 is running and validated in West US, but its status isn't yet Failover committed. You need to start replicating VM1 back to East US. What should you do first?

- **A.** Fail back to primary
- **B.** Commit the failover
- **C.** Clean up the failover
- **D.** Disable the replication

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Failback requires reverse replication that is healthy and synchronized after reprotection. Reference: <https://learn.microsoft.com/en-us/azure/site-recovery/azure-to-azure-tutorial-failback>
- **B.** Before you start Re-protect, the VM status must be Failover committed, and the primary region must be available. References: <https://learn.microsoft.com/en-us/azure/site-recovery/azure-to-azure-how-to-reprotect> and <https://learn.microsoft.com/en-us/azure/site-recovery/azure-to-azure-tutorial-failover-failback>
- **C.** Cleanup test failover removes VMs created by a test failover; it doesn't apply to a production failover. Reference: <https://learn.microsoft.com/en-us/azure/site-recovery/azure-to-azure-tutorial-dr-drill>
- **D.** Disabling replication removes protection; reprotection requires a committed failover. Reference: <https://learn.microsoft.com/en-us/azure/site-recovery/azure-to-azure-how-to-reprotect>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAZ-104%208c78d302%5D%20You%20have%20an%20Azure%20subscription%20that%20contains%20a%20virtual%20machi&exam=AZ-104&question=8c78d302>)

</details>

## <a id="q-bdff3c87"></a>Question 8 · ID bdff3c87

*Domain: Implement and manage virtual networking*

You have NSG1 with rules that use application security groups named ASG-Web and ASG-Mon. A new VM named VM5 hosts a web workload and must also receive monitoring traffic allowed by the ASG-Mon rule. The solution must not change any NSG1 rules. What should you do?

- **A.** Move VM5 into a separate subnet
- **B.** Create a third ASG named ASG-WebMon
- **C.** Add VM5's NIC to ASG-Web and ASG-Mon
- **D.** Add VM5's IP to an IP group in NSG1

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Subnet placement doesn't add VM5 to the groups that the existing ASG rules target. References: <https://learn.microsoft.com/en-us/azure/virtual-network/application-security-groups> and <https://learn.microsoft.com/en-us/azure/virtual-network/network-security-group-how-it-works>
- **B.** A new ASG wouldn't be referenced by the existing rules, so NSG1 would need changes. Reference: <https://learn.microsoft.com/en-us/azure/virtual-network/application-security-groups>
- **C.** A network interface can be a member of multiple application security groups, and ASG-targeted rules apply to their members, so VM5 gets both sets of rules. References: <https://learn.microsoft.com/en-us/azure/virtual-network/application-security-groups> and <https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview>
- **D.** IP groups belong to Azure Firewall; NSG rules reference application security groups for membership. References: <https://learn.microsoft.com/en-us/azure/firewall/ip-groups> and <https://learn.microsoft.com/en-us/azure/virtual-network/application-security-groups>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAZ-104%20bdff3c87%5D%20You%20have%20NSG1%20with%20rules%20that%20use%20application%20security%20group&exam=AZ-104&question=bdff3c87>)

</details>

## <a id="q-c9ae167b"></a>Question 9 · ID c9ae167b

*Domain: Implement and manage storage*

Storage1 uses on-premises AD DS authentication, and users are hybrid identities. An administrator plans to use icacls from a Windows computer to configure directory permissions on a file share in storage1 after mounting the share with admin-level access. Which requirement must the administrator's computer meet?

- **A.** The Owner role on the storage account scope
- **B.** Line of sight to the domain controllers
- **C.** Microsoft Entra joined only
- **D.** A share-level SAS token in the mount command

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Owner is a management role. To configure ACLs with identity-based authentication, the administrator needs Storage File Data SMB Admin or equivalent share access, plus connectivity to the domain controllers. References: <https://learn.microsoft.com/en-us/azure/storage/files/storage-files-identity-configure-file-level-permissions> and <https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/storage>
- **B.** To configure ACLs by using File Explorer or icacls, you need a Windows client that mounts the share with admin-level access. If the identity source is AD DS or Microsoft Entra Kerberos, the machine must have unimpeded network connectivity to an on-premises Active Directory. References: <https://learn.microsoft.com/en-us/azure/storage/files/storage-files-identity-configure-file-level-permissions> and <https://learn.microsoft.com/en-us/azure/storage/files/storage-files-active-directory-overview>
- **C.** Microsoft Entra join is a client requirement for Microsoft Entra Kerberos authentication, not for icacls with AD DS. icacls with AD DS requires unimpeded connectivity to the on-premises Active Directory. References: <https://learn.microsoft.com/en-us/azure/storage/files/storage-files-identity-auth-hybrid-identities-enable> and <https://learn.microsoft.com/en-us/azure/storage/files/storage-files-identity-configure-file-level-permissions>
- **D.** Shared access signature tokens aren't supported for mounting Azure file shares. icacls requires a mounted share and connectivity to Active Directory. References: <https://learn.microsoft.com/en-us/azure/storage/files/storage-how-to-use-files-windows> and <https://learn.microsoft.com/en-us/azure/storage/files/storage-files-identity-configure-file-level-permissions>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAZ-104%20c9ae167b%5D%20Storage1%20uses%20on-premises%20AD%20DS%20authentication%2C%20and%20users%20ar&exam=AZ-104&question=c9ae167b>)

</details>

## <a id="q-c7a05eda"></a>Question 10 · ID c7a05eda

*Domain: Implement and manage storage*

You have an Azure subscription that contains a key vault named kv1. You plan to create a storage account named storage1 and configure encryption with a customer-managed key from kv1 during account creation. kv1 and storage1 are in the same Microsoft Entra tenant. Which identity should you use to access kv1?

- **A.** a service principal secret
- **B.** a user-assigned identity
- **C.** a system-assigned identity
- **D.** the key vault's own identity

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** You must specify a managed identity to authorize access to the key vault, and when you configure customer-managed keys at account creation it must be a user-assigned managed identity. Reference: <https://learn.microsoft.com/en-us/azure/storage/common/customer-managed-keys-overview>
- **B.** When you configure customer-managed keys at the time that you create a storage account with a key vault in the same tenant, you must use a user-assigned managed identity. Reference: <https://learn.microsoft.com/en-us/azure/storage/common/customer-managed-keys-overview>
- **C.** A system-assigned managed identity can be used only when you configure customer-managed keys on an existing storage account. Reference: <https://learn.microsoft.com/en-us/azure/storage/common/customer-managed-keys-overview>
- **D.** Azure Storage authenticates to the key vault by using a managed identity associated with the storage account that a Key Vault admin grants permissions to, not an identity of the key vault. Reference: <https://learn.microsoft.com/en-us/azure/storage/common/customer-managed-keys-overview>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAZ-104%20c7a05eda%5D%20You%20have%20an%20Azure%20subscription%20that%20contains%20a%20key%20vault%20nam&exam=AZ-104&question=c7a05eda>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Microsoft. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← Azure exams](../README.md) · [All exams](../../README.md)
