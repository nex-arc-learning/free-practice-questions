[← Microsoft exams](../README.md) · [All exams](../../README.md)

# Microsoft SC-100: Cybersecurity Architect Expert — Free Practice Questions

10 sample questions from our full practice exam, with answers and explanations. [20 more free questions and the full practice exam](<https://nex-arc-learning.com/microsoft/sc-100>)

## <a id="q-61e6b70d"></a>Question 1

*Domain: Design solutions that align with security best practices and priorities*

Fabrikam protects its Recovery Services vaults with MUA. A security admin team owns the Resource Guard in another subscription, and the guard still protects the Modify policy operation. A backup admin who already holds Backup Contributor on the vault needs to reduce retention on one backup policy during an approved change window. The access granted on the Resource Guard must allow only the operations that the Resource Guard protects, must not allow deletion of the Resource Guard, and must expire automatically. What should the security admin do?

- **A.** Grant Reader on the Resource Guard via PIM
- **B.** Grant Contributor just in time via PIM
- **C.** Grant Backup MUA Operator just in time via PIM
- **D.** Grant Backup MUA Admin just in time via PIM

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Reader on the Resource Guard is the role the backup admin needs to enable MUA on a vault; it doesn't authorize the critical operations that the Resource Guard protects, so the retention change would still fail. Reference: <https://learn.microsoft.com/en-us/azure/backup/multi-user-authorization-concept>
- **B.** Contributor on the Resource Guard also provides delete permissions on it, which overrides the intent of MUA; Microsoft recommends granting Backup MUA Operator only. Reference: <https://learn.microsoft.com/en-us/azure/backup/multi-user-authorization-concept>
- **C.** The vault permission lets the backup admin edit the policy, but the protected change also needs permission on the Resource Guard. Backup MUA Operator on that Resource Guard allows only the critical operations it protects and doesn't allow deleting it. Microsoft recommends assigning only this role, just in time through Microsoft Entra Privileged Identity Management with start and end dates. References: <https://learn.microsoft.com/en-us/azure/backup/multi-user-authorization-concept> and <https://learn.microsoft.com/en-us/azure/backup/azure-backup-data-protection-best-practices>
- **D.** Granting Backup MUA Admin on the Resource Guard, even temporarily, also provides delete permissions on the Resource Guard; Microsoft recommends Backup MUA Operator only. Reference: <https://learn.microsoft.com/en-us/azure/backup/multi-user-authorization-concept>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSC-100%2061e6b70d%5D%20Fabrikam%20protects%20its%20Recovery%20Services%20vaults%20with%20MUA.%20A%20s&exam=SC-100&question=61e6b70d>)

</details>

## <a id="q-6972774d"></a>Question 2

*Domain: Design solutions that align with security best practices and priorities*

Your company uses Microsoft Defender for Cloud to monitor its Azure resources against the Microsoft cloud security benchmark (MCSB) v2. Auditors require evidence that the company meets control BR-4 (Regularly test backup). Unlike BR-1 and BR-2, the BR-4 control has no Azure Policy link. You need to recommend how to verify that the company meets BR-4. What should you recommend?

- **A.** Wait for a built-in BR-4 policy definition
- **B.** Document and review recovery test results
- **C.** Rely on BR-1 backup policy compliance
- **D.** Mark BR-4 as not applicable to Azure

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Controls without an Azure Policy link provide guidance for scenarios that Azure Policy automation can't enforce, so they must be validated in another way. Reference: <https://learn.microsoft.com/en-us/security/benchmark/azure/overview>
- **B.** Not every MCSB control includes an Azure Policy link, because some cover scenarios that Azure Policy automation can't enforce. BR-4 is met through structured recovery testing whose outcomes, such as success status, actual recovery time and data validation results, are documented. References: <https://learn.microsoft.com/en-us/security/benchmark/azure/overview> and <https://learn.microsoft.com/en-us/security/benchmark/azure/mcsb-v2-backup-recovery>
- **C.** BR-1 covers regular automated backups. Backup jobs can complete successfully yet capture incomplete or corrupted data, which is why BR-4 requires recovery testing. Reference: <https://learn.microsoft.com/en-us/security/benchmark/azure/mcsb-v2-backup-recovery>
- **D.** BR-4 includes Azure-specific implementation guidance and an Azure example that uses Azure Backup and Azure Site Recovery, so it applies to Azure workloads. Reference: <https://learn.microsoft.com/en-us/security/benchmark/azure/mcsb-v2-backup-recovery>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSC-100%206972774d%5D%20Your%20company%20uses%20Microsoft%20Defender%20for%20Cloud%20to%20monitor%20it&exam=SC-100&question=6972774d>)

</details>

## <a id="q-1f5b439a"></a>Question 3

*Domain: Design solutions that align with security best practices and priorities*

Contoso's new workload design verifies every request through Microsoft Entra ID, inspects all egress traffic with Azure Firewall, and validates client certificates against a certificate revocation list. The reliability team asks how this security design affects the workload's reliability according to the Well-Architected Framework. What should you tell the reliability team?

- **A.** It adds critical dependencies that can fail
- **B.** It makes disaster recovery simpler
- **C.** It can only improve the reliability
- **D.** It changes the cost but leaves reliability unchanged

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** WAF lists increased critical dependencies as a security tradeoff with Reliability: identity providers such as Entra ID, ingress and egress firewalls and certificate revocation lists can become single points of failure that leave the workload degraded. Reference: <https://learn.microsoft.com/en-us/azure/well-architected/security/tradeoffs>
- **B.** WAF lists increased complexity of disaster recovery as a security tradeoff, because security controls can extend recovery time. Reference: <https://learn.microsoft.com/en-us/azure/well-architected/security/tradeoffs>
- **C.** WAF notes that security controls add critical dependencies and misconfiguration risk that can disrupt the service. Reference: <https://learn.microsoft.com/en-us/azure/well-architected/security/tradeoffs>
- **D.** WAF lists reliability tradeoffs of security, including increased complexity and critical dependencies such as identity providers and firewalls. Reference: <https://learn.microsoft.com/en-us/azure/well-architected/security/tradeoffs>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSC-100%201f5b439a%5D%20Contoso's%20new%20workload%20design%20verifies%20every%20request%20through&exam=SC-100&question=1f5b439a>)

</details>

## <a id="q-607acd8b"></a>Question 4

*Domain: Design security operations, identity, and compliance capabilities*

Contoso uses Microsoft Entra External ID in a tenant with an external configuration for its customer ordering portal. Contoso now wants 300 purchasing staff from business customers to also use Contoso's Microsoft Teams teams and SharePoint Online sites by signing in once with their existing portal accounts. You need to identify which capability the existing external tenant can't provide for this plan. Which capability should you identify?

- **A.** Multifactor authentication for customer sign-ins
- **B.** SSO to Microsoft Teams and SharePoint Online
- **C.** Self-service sign-up for business customers
- **D.** Company branding on the customer sign-in pages

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** External tenants can enforce MFA for customers through a Conditional Access policy, with methods such as email one-time passcode, SMS, TOTP, and passkeys. Reference: <https://learn.microsoft.com/en-us/entra/external-id/external-identities-overview>
- **B.** In an external tenant, SSO is supported to apps registered in that tenant, but SSO to Microsoft 365 or other Microsoft SaaS apps isn't supported. A workforce tenant with B2B collaboration provides SSO to Microsoft 365. Reference: <https://learn.microsoft.com/en-us/entra/external-id/external-identities-overview>
- **C.** Self-service sign-up flows are a core capability of external tenants, which serve both consumers and business customers. Reference: <https://learn.microsoft.com/en-us/entra/external-id/external-identities-overview>
- **D.** For Microsoft-hosted authentication, administrators can customize the branding of an external tenant for the organization or per application. Reference: <https://learn.microsoft.com/en-us/entra/external-id/external-identities-overview>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSC-100%20607acd8b%5D%20Contoso%20uses%20Microsoft%20Entra%20External%20ID%20in%20a%20tenant%20with%20an&exam=SC-100&question=607acd8b>)

</details>

## <a id="q-1d4b8374"></a>Question 5

*Domain: Design security operations, identity, and compliance capabilities*

Litware, Inc. grants access to a confidential research application through a Microsoft 365 group that the research team also uses for Microsoft Teams. Litware wants to use a restricted management administrative unit so that only two named research IT administrators can change who has access to the application. Tenant-scoped Groups Administrators must not be able to change that access. You need to recommend which group should grant access to the application. What should you recommend?

- **A.** A new distribution group
- **B.** The existing Microsoft 365 group
- **C.** A new mail-enabled security group
- **D.** A new security group

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Distribution groups can be members of regular administrative units but not of restricted management administrative units. Reference: <https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/admin-units-restricted-management>
- **B.** Microsoft 365 groups can be members of regular administrative units but not of restricted management administrative units, so the existing group can't be protected this way. Reference: <https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/admin-units-restricted-management>
- **C.** Mail-enabled security groups can be members of regular administrative units but not of restricted management administrative units. Reference: <https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/admin-units-restricted-management>
- **D.** Restricted management administrative units accept users, devices and security groups as members. If the application is assigned to a new security group that is placed in the unit, only administrators assigned at the unit's scope can change its members, and tenant-scoped Groups Administrators are blocked. Reference: <https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/admin-units-restricted-management>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSC-100%201d4b8374%5D%20Litware%2C%20Inc.%20grants%20access%20to%20a%20confidential%20research%20appli&exam=SC-100&question=1d4b8374>)

</details>

## <a id="q-80d7538f"></a>Question 6

*Domain: Design security solutions for infrastructure*

Your company has an Azure subscription named Sub1 that currently contains only Azure SQL databases and Azure Cosmos DB accounts. An administrator signs in to Microsoft Defender for Cloud, opens Environment settings for Sub1, and switches the Databases plan to On without changing any other setting. A compliance auditor asks you which Defender plans this action turned on for Sub1. What should you report?

- **A.** All four Defender for Databases plans
- **B.** Only the Azure SQL and Cosmos DB plans
- **C.** Only Defender for Azure SQL Databases
- **D.** All four database plans and Defender for Storage

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Turning on the Databases plan activates all four Defender for Databases plans: Azure SQL Databases, SQL Servers on Machines, open-source relational databases and Azure Cosmos DB. They protect all supported databases in the subscription, whether or not each database type exists in it today. Reference: <https://learn.microsoft.com/en-us/azure/defender-for-cloud/tutorial-enable-databases-plan>
- **B.** The Databases plan isn't scoped to the database types already deployed. Enabling it activates all four Defender plans, including SQL Servers on Machines and open-source relational databases. Reference: <https://learn.microsoft.com/en-us/azure/defender-for-cloud/tutorial-enable-databases-plan>
- **C.** Defender for Azure SQL Databases is one of four plans that the Databases plan turns on. The other three, including Defender for Azure Cosmos DB, are enabled at the same time. Reference: <https://learn.microsoft.com/en-us/azure/defender-for-cloud/tutorial-enable-databases-plan>
- **D.** Defender for Storage is a separate Defender for Cloud plan for storage accounts, and switching the Databases plan to On doesn't activate it. The Databases plan toggle activates only the four database protection plans. References: <https://learn.microsoft.com/en-us/azure/defender-for-cloud/tutorial-enable-databases-plan> and <https://learn.microsoft.com/en-us/azure/defender-for-cloud/defender-for-storage-introduction>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSC-100%2080d7538f%5D%20Your%20company%20has%20an%20Azure%20subscription%20named%20Sub1%20that%20curre&exam=SC-100&question=80d7538f>)

</details>

## <a id="q-991dc20e"></a>Question 7

*Domain: Design security solutions for infrastructure*

Tailspin Toys has 250 servers in a private cloud and in Oracle Cloud Infrastructure. All the servers run the Microsoft Defender for Endpoint sensor and report healthy telemetry. None of the servers is registered with Azure Arc. Tailspin wants the servers covered by Microsoft Defender for Servers Plan 1, including endpoint detection and response. No Arc-dependent capabilities are required, and the operations team won't deploy any additional agent to the servers. You need to recommend how to bring the servers into Defender for Servers. What should you recommend?

- **A.** Enable Direct onboarding with a designated subscription
- **B.** Create a multicloud connector for each environment
- **C.** Enable agentless machine scanning for the servers
- **D.** Enable Plan 1 per machine by using the pricing API

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Direct onboarding brings servers already protected by Defender for Endpoint, including on-premises servers and servers in other clouds, into Defender for Servers Plan 1 with endpoint detection and response. It uses the existing agent and bills Plan 1 per server-hour through the designated subscription. Reference: <https://learn.microsoft.com/en-us/azure/defender-for-cloud/onboard-machines-with-defender-for-endpoint>
- **B.** Defender for Servers can be enabled for an Azure subscription, an AWS account, or a GCP project. A private cloud and Oracle Cloud Infrastructure aren't environments that these connectors onboard. Reference: <https://learn.microsoft.com/en-us/azure/defender-for-cloud/tutorial-enable-servers-plan>
- **C.** Agentless scanning is a Plan 2 capability listed for Azure, AWS, and GCP machines. It doesn't bring servers in a private cloud or Oracle Cloud Infrastructure into Plan 1 coverage. Reference: <https://learn.microsoft.com/en-us/azure/defender-for-cloud/defender-for-servers-overview>
- **D.** Resource-level enablement applies to eligible Azure resources: Azure VMs, Azure Arc-enabled servers, and Virtual Machine Scale Sets. These servers aren't Azure VMs and aren't registered with Azure Arc, so there's no eligible resource to configure. Reference: <https://learn.microsoft.com/en-us/azure/defender-for-cloud/tutorial-enable-servers-plan>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSC-100%20991dc20e%5D%20Tailspin%20Toys%20has%20250%20servers%20in%20a%20private%20cloud%20and%20in%20Orac&exam=SC-100&question=991dc20e>)

</details>

## <a id="q-8a3adf70"></a>Question 8

*Domain: Design security solutions for infrastructure*

Fabrikam runs two applications in separate namespaces of one AKS cluster that uses Microsoft Entra Workload ID. Each app runs under its own Kubernetes service account. The payments app must read only Key Vault A, and the reporting app must read only Key Vault B. An audit requires least privilege between the apps. You need to recommend an identity design. What should you recommend?

- **A.** The kubelet identity with read access to both vaults
- **B.** A pod-managed identity in each app's namespace
- **C.** One shared identity federated to both service accounts
- **D.** Separate identities federated to each app's service account

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** The kubelet identity is a cluster identity used by the kubelet for services such as Azure Container Registry, not a per-application identity. Granting it both vaults wouldn't separate the apps. Reference: <https://learn.microsoft.com/en-us/azure/aks/concepts-identity>
- **B.** Pod-managed identity is deprecated and archived, and its AKS add-on support ended in September 2025. Reference: <https://learn.microsoft.com/en-us/azure/aks/use-azure-ad-pod-identity>
- **C.** If both service accounts federate to the same identity, both apps receive the union of its permissions, so each could read the other app's vault. Reference: <https://learn.microsoft.com/en-us/azure/aks/workload-identity-overview>
- **D.** Workload ID assigns identities to workloads through annotated service accounts federated with a Microsoft Entra application or user-assigned managed identity. Giving each app's service account its own identity, with a role only on its own vault, keeps each app to the minimum privileges it needs. References: <https://learn.microsoft.com/en-us/azure/aks/workload-identity-overview> and <https://learn.microsoft.com/en-us/azure/aks/developer-best-practices-pod-security>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSC-100%208a3adf70%5D%20Fabrikam%20runs%20two%20applications%20in%20separate%20namespaces%20of%20one&exam=SC-100&question=8a3adf70>)

</details>

## <a id="q-0870b3c2"></a>Question 9

*Domain: Design security solutions for applications and data*

Tailspin Toys' Application Gateway WAF\_v2 policy runs in prevention mode with the Default Rule Set 2.2. An administrator added a custom rule with the Allow action that matches all requests from a partner's IP address range. A request from that IP address range contains a SQL injection payload that matches a Critical managed rule. What happens to the request?

- **A.** It's blocked by the managed SQL injection rule
- **B.** It's allowed and forwarded to the back end
- **C.** It gets a 403 from the custom rule
- **D.** It's blocked once the anomaly score reaches 5

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** After a custom rule triggers an allow action, managed rules aren't enforced for the request; any managed-rule log events for it can be safely ignored. Reference: <https://learn.microsoft.com/en-us/azure/web-application-firewall/ag/custom-waf-rules-overview>
- **B.** Custom rules are processed before managed rule sets. If a custom rule triggers an allow action, the WAF doesn't take any further action from custom or managed rules, so the request reaches the back end even though it matches a managed rule. References: <https://learn.microsoft.com/en-us/azure/web-application-firewall/ag/ag-overview> and <https://learn.microsoft.com/en-us/azure/web-application-firewall/ag/custom-waf-rules-overview>
- **C.** The matching custom rule's action is Allow, which passes the request through to the back end, so the WAF doesn't generate a block response for this request. Reference: <https://learn.microsoft.com/en-us/azure/web-application-firewall/ag/custom-waf-rules-overview>
- **D.** Only matches on rules configured with the Anomaly score action add to the anomaly score. The custom Allow rule is processed first and prevents any further action from custom or managed rules, so managed anomaly scoring can't block this request. References: <https://learn.microsoft.com/en-us/azure/web-application-firewall/ag/ag-overview> and <https://learn.microsoft.com/en-us/azure/web-application-firewall/ag/custom-waf-rules-overview>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSC-100%200870b3c2%5D%20Tailspin%20Toys'%20Application%20Gateway%20WAF_v2%20policy%20runs%20in%20pre&exam=SC-100&question=0870b3c2>)

</details>

## <a id="q-04f936d2"></a>Question 10

*Domain: Design security solutions for applications and data*

Contoso, a health insurer, has a Microsoft 365 E5 subscription. You plan to create an exact data match (EDM) sensitive information type that detects member IDs from an on-premises member database. A privacy requirement states that member values must never be readable by Microsoft or stored unprotected in the cloud. You need to recommend how the sensitive information source table is provided to Microsoft Purview. What should you recommend?

- **A.** Grant Purview read access to the live database
- **B.** Upload the table to a restricted SharePoint site
- **C.** Hash the table locally and upload only hashes
- **D.** Encrypt it with a customer-managed key

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** EDM matches content against values in a sensitive information source table that is hashed and uploaded, by comparing one-way hashes. It doesn't use a connection to a live database. Reference: <https://learn.microsoft.com/en-us/purview/sit-learn-about-exact-data-match-based-sits>
- **B.** EDM compares content against a sensitive information source table whose values are hashed with a salt before upload, so only hashed values reach the service. Storing the plaintext table in SharePoint would place readable member values in the cloud. Reference: <https://learn.microsoft.com/en-us/purview/sit-learn-about-exact-data-match-based-sits>
- **C.** The EDM schema is created separately and holds only field definitions. The EDM Upload Agent hashes the sensitive information source table's values with a salt and uploads the hashed data, so the values are never uploaded in plaintext; matching compares one-way cryptographic hashes. References: <https://learn.microsoft.com/en-us/purview/sit-get-started-exact-data-match-hash-upload> and <https://learn.microsoft.com/en-us/purview/sit-learn-about-exact-data-match-based-sits>
- **D.** EDM's documented process uses the EDM Upload Agent to hash the source table's values with a salt and upload the hashed data, and custom hashing isn't supported. Encrypting and uploading the table isn't part of that process. References: <https://learn.microsoft.com/en-us/purview/sit-get-started-exact-data-match-hash-upload> and <https://learn.microsoft.com/en-us/purview/sit-learn-about-exact-data-match-based-sits>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSC-100%2004f936d2%5D%20Contoso%2C%20a%20health%20insurer%2C%20has%20a%20Microsoft%20365%20E5%20subscripti&exam=SC-100&question=04f936d2>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Microsoft. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← Microsoft exams](../README.md) · [All exams](../../README.md)
