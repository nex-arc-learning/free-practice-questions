[← Microsoft exams](../README.md) · [All exams](../../README.md)

# Microsoft SC-100: Cybersecurity Architect Expert — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [20 more free questions and the full practice exam](<https://nex-arc-learning.com/microsoft/sc-100>)

## <a id="q-50420264"></a>Question 1 · ID 50420264

*Domain: Design solutions that align with security best practices and priorities*

You have Azure virtual machines replicated to a secondary region using Azure Site Recovery. You need to run a disaster recovery drill using test failover to validate your replication strategy. The drill must not cause any data loss, downtime, or impact to ongoing replication or the production environment. What should you include in the design for the test failover?

- **A.** Shut down the primary virtual machines before initiating the test failover operation
- **B.** Perform a planned failover to the secondary region and then fail back after the drill is complete
- **C.** Use the production recovery virtual network to ensure the test accurately simulates a real failover
- **D.** Select an isolated non-production Azure virtual network for the test failover VMs

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** A test failover in Azure Site Recovery does not require shutting down the primary VMs. The primary site continues to run normally during a test failover. Shutting down primary VMs would cause unnecessary downtime and defeat the purpose of a non-disruptive DR drill. Reference: <https://learn.microsoft.com/en-us/azure/site-recovery/site-recovery-test-failover-to-azure>
- **B.** A planned failover is an actual failover operation that transfers workloads to the secondary region, which involves downtime and changes to the production environment. A test failover is the correct mechanism for non-disruptive disaster recovery drills. Reference: <https://learn.microsoft.com/en-us/azure/site-recovery/azure-to-azure-tutorial-dr-drill>
- **C.** Using the production recovery network for test failover risks having two VMs with the same identity running in the same network simultaneously. Microsoft recommends using an isolated test network to avoid conflicts with production resources. Reference: <https://learn.microsoft.com/en-us/azure/site-recovery/site-recovery-test-failover-to-azure>
- **D.** A test failover does not impact ongoing replication or the production environment. Microsoft recommends using a non-production network so that IP addresses and networking components remain available in production networks for a real disaster. The test network should mimic the production network structure. Reference: <https://learn.microsoft.com/en-us/azure/site-recovery/site-recovery-test-failover-to-azure>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSC-100%2050420264%5D%20You%20have%20Azure%20virtual%20machines%20replicated%20to%20a%20secondary%20re&exam=SC-100&question=50420264>)

</details>

## <a id="q-09626316"></a>Question 2 · ID 09626316

*Domain: Design security solutions for infrastructure*

You have an Azure subscription that contains an Azure Container Registry (ACR) configured with a private endpoint. Public network access is disabled. You enable Microsoft Defender for Containers to perform vulnerability scanning on registry images. You discover that vulnerability assessment results are not being generated. You need to ensure that Microsoft Defender for Cloud can scan images in the network-restricted registry. What should you do?

- **A.** Create an additional private endpoint for the container registry in a subnet dedicated to Microsoft Defender for Cloud
- **B.** Deploy the Defender sensor as a DaemonSet on a virtual machine connected to the private endpoint virtual network to perform registry scanning
- **C.** Enable the trusted Azure services network bypass setting on the container registry
- **D.** Re-enable public network access on the registry and add IP firewall rules for the Microsoft Defender scanning service address ranges

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Microsoft Defender for Cloud is a multitenant Azure service that operates from shared Microsoft-managed networks, not from a customer-managed virtual network. Creating an additional private endpoint in a dedicated subnet does not provide Defender for Cloud with the network access required for scanning operations. Reference: <https://learn.microsoft.com/en-us/azure/container-registry/container-registry-private-link>
- **B.** The Defender sensor is a Kubernetes-specific component deployed as a DaemonSet on cluster nodes for runtime threat protection. It cannot be deployed on a standalone virtual machine and is not used for registry-level container image vulnerability scanning. Reference: <https://learn.microsoft.com/en-us/azure/defender-for-cloud/defender-for-containers-introduction>
- **C.** When public network access is disabled on a registry, Microsoft Defender for Cloud can access the registry only if the trusted services bypass is enabled. This setting allows trusted Azure services, including Defender for Cloud, to securely bypass the registry network rules and perform operations such as image vulnerability scanning. Reference: <https://learn.microsoft.com/en-us/azure/container-registry/allow-access-trusted-services>
- **D.** Re-enabling public network access contradicts the security design of keeping the registry accessible only through private endpoints. The trusted services bypass is the recommended approach to allow Defender for Cloud scanning without exposing the registry endpoint publicly. Reference: <https://learn.microsoft.com/en-us/azure/container-registry/scan-images-defender>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSC-100%2009626316%5D%20You%20have%20an%20Azure%20subscription%20that%20contains%20an%20Azure%20Contai&exam=SC-100&question=09626316>)

</details>

## <a id="q-45ef1b00"></a>Question 3 · ID 45ef1b00

*Domain: Design security solutions for infrastructure*

Your organization has a hybrid environment with Microsoft Entra joined and Active Directory domain-joined Windows devices. The security team wants to assess which devices are not protected by Windows LAPS to reduce the risk of Pass-the-Hash and lateral movement attacks that exploit shared local administrator credentials. You need to recommend a solution for evaluating LAPS deployment coverage across the environment. What should you recommend?

- **A.** Configure Microsoft Defender for Cloud regulatory compliance dashboard to evaluate Windows LAPS deployment coverage against the Microsoft cloud security benchmark security controls.
- **B.** Enable Microsoft Entra ID Protection user risk policies to automatically detect sign-ins from devices that have unmanaged local administrator accounts lacking LAPS password rotation.
- **C.** Deploy Azure Policy guest configuration definitions across Azure subscriptions to audit Windows LAPS configuration compliance on all Azure-hosted virtual machines and domain-joined workstations.
- **D.** Review the Microsoft LAPS usage security assessment from Microsoft Defender for Identity in Microsoft Secure Score to identify unprotected devices.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Incorrect. Microsoft Defender for Cloud evaluates cloud resource security posture and regulatory compliance for Azure workloads but does not provide a specific security assessment for Windows LAPS deployment on domain-joined physical workstations. Reference: <https://learn.microsoft.com/en-us/azure/defender-for-cloud/regulatory-compliance-dashboard>
- **B.** Incorrect. Microsoft Entra ID Protection evaluates user and sign-in risk for cloud identities. It does not assess LAPS deployment status or the security posture of local administrator accounts on domain-joined devices across the environment. Reference: <https://learn.microsoft.com/en-us/entra/id-protection/overview-identity-protection>
- **C.** Incorrect. Azure Policy guest configuration can audit VM configurations within Azure but cannot assess LAPS deployment on domain-joined physical devices. It does not provide the integrated identity security posture assessment delivered by Defender for Identity. Reference: <https://learn.microsoft.com/en-us/azure/governance/machine-configuration/overview>
- **D.** Correct. Microsoft Defender for Identity provides a LAPS usage security assessment that identifies compatible Windows devices not protected by LAPS or that have not had their managed password changed in the last 60 days. Results are surfaced through Microsoft Secure Score. Reference: <https://learn.microsoft.com/en-us/defender-for-identity/security-assessment-laps>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSC-100%2045ef1b00%5D%20Your%20organization%20has%20a%20hybrid%20environment%20with%20Microsoft%20En&exam=SC-100&question=45ef1b00>)

</details>

## <a id="q-5320c0c6"></a>Question 4 · ID 5320c0c6

*Domain: Design security solutions for applications and data*

You have an Azure subscription. Your organization uses Azure DevOps for source code management and CI/CD pipelines. You need to design a solution to protect the software supply chain by identifying vulnerable open-source dependencies in code repositories. The findings must be surfaced in Microsoft Defender for Cloud with remediation guidance for developers. What should you include in the solution?

- **A.** Configure the Microsoft Security DevOps extension with CredScan in each build pipeline to detect and report vulnerable open-source package dependencies
- **B.** Configure Microsoft Sentinel to ingest Azure DevOps audit logs and create custom analytics rules for identifying open-source dependency vulnerabilities
- **C.** Enable GitHub Advanced Security for Azure DevOps with dependency scanning and connect Azure DevOps repositories to Defender for Cloud
- **D.** Deploy Microsoft Defender for Endpoint agents on all Azure DevOps build agents to detect vulnerable open-source components during pipeline execution

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** The CredScan tool was designed for scanning secrets in code, not for identifying vulnerable open-source dependencies. Additionally, CredScan within the Microsoft Security DevOps extension was deprecated in September 2023 and replaced by GitHub Advanced Security for Azure DevOps for secret scanning capabilities. Reference: <https://learn.microsoft.com/en-us/azure/defender-for-cloud/configure-azure-devops-extension>
- **B.** Microsoft Sentinel is a SIEM and SOAR solution for security event monitoring and does not provide dependency vulnerability scanning for code repositories. Audit log analysis cannot identify vulnerable open-source components within application code or provide the developer remediation guidance available through GitHub Advanced Security. Reference: <https://learn.microsoft.com/en-us/azure/defender-for-cloud/concept-devops-environment-posture-management-overview>
- **C.** GitHub Advanced Security for Azure DevOps includes dependency scanning that searches for known vulnerabilities in open-source dependencies, both direct and transitive. When Azure DevOps is connected to Defender for Cloud, dependency vulnerability findings are surfaced centrally with recommendations and remediation guidance for developers. Reference: <https://learn.microsoft.com/en-us/azure/devops/repos/security/configure-github-advanced-security-features>
- **D.** Microsoft Defender for Endpoint provides endpoint protection and threat detection for devices and operating systems, not for analyzing open-source dependencies in code repositories. It does not integrate with CI/CD pipelines to provide dependency vulnerability analysis or developer remediation guidance in Defender for Cloud. Reference: <https://learn.microsoft.com/en-us/azure/defender-for-cloud/defender-for-devops-introduction>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSC-100%205320c0c6%5D%20You%20have%20an%20Azure%20subscription.%20Your%20organization%20uses%20Azure&exam=SC-100&question=5320c0c6>)

</details>

## <a id="q-b26515ab"></a>Question 5 · ID b26515ab

*Domain: Design security operations identity and compliance capabilities*

You have GCP projects connected to Microsoft Defender for Cloud with Defender CSPM enabled. You recently enabled the Permissions Management (CIEM) extension for GCP. You need to ensure that GCP identities are fully evaluated for permission risks including detection of unused permissions and dormant identities. What additional step should you perform?

- **A.** Enable Defender for Servers plan on the GCP connector
- **B.** Deploy Azure Arc agents on all GCP Compute Engine instances
- **C.** Enable GCP Cloud Logging ingestion using a Pub/Sub subscription
- **D.** Configure GCP Security Command Center export to Defender for Cloud

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Defender for Servers provides workload protection for GCP Compute Engine instances including vulnerability assessment and endpoint detection. It does not enhance CIEM capabilities or provide identity permission risk evaluation for GCP identities. Reference: <https://learn.microsoft.com/en-us/azure/defender-for-cloud/enable-permissions-management>
- **B.** Azure Arc agents connect GCP virtual machines to Azure for management and workload protection with Defender for Servers. They do not provide identity-level activity signals needed for CIEM permission risk evaluation and dormant identity detection. Reference: <https://learn.microsoft.com/en-us/azure/defender-for-cloud/logging-ingestion>
- **C.** GCP Cloud Logging ingestion improves CIEM insights and permission-usage visibility across Google Cloud environments. You must enable Cloud Logging ingestion to ensure GCP identities are evaluated for permission risks. Without it, CIEM recommendations lack the activity context needed to identify unused permissions and dormant identities. Reference: <https://learn.microsoft.com/en-us/azure/defender-for-cloud/logging-ingestion>
- **D.** GCP Security Command Center provides GCP-native security findings but does not integrate with Defender for Cloud CIEM to provide the identity activity signals required for evaluating permission risks, unused permissions, and dormant identities. Reference: <https://learn.microsoft.com/en-us/azure/defender-for-cloud/logging-ingestion>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSC-100%20b26515ab%5D%20You%20have%20GCP%20projects%20connected%20to%20Microsoft%20Defender%20for%20Cl&exam=SC-100&question=b26515ab>)

</details>

## <a id="q-dccf86ac"></a>Question 6 · ID dccf86ac

*Domain: Design security operations identity and compliance capabilities*

Your company manages 50 Azure Key Vault instances across multiple subscriptions. You plan to migrate from the access policy model to Azure RBAC. Currently, security administrators must maintain individual access policies on each key vault to manage permissions for operators. What is a key advantage of using Azure RBAC for managing key vault permissions at this scale?

- **A.** RBAC enables automatic synchronization of access policies between key vaults across subscriptions by using Azure Policy compliance checks.
- **B.** RBAC automatically converts existing per-vault access policies into equivalent role definitions that are applied across all key vaults in the tenant.
- **C.** RBAC provides a centralized dashboard that consolidates and replicates access policies across all key vaults in a subscription.
- **D.** RBAC role assignments at subscription or resource group scope automatically apply to all key vaults within that scope.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Azure RBAC does not synchronize access policies between key vaults using Azure Policy. RBAC replaces the access policy model entirely with role assignments. Azure Policy can enforce that key vaults use the RBAC authorization model but does not manage or synchronize permissions. Reference: <https://learn.microsoft.com/en-us/azure/key-vault/general/rbac-migration>
- **B.** Azure RBAC does not automatically convert existing access policies into role definitions. Migrating from access policies to Azure RBAC requires manually mapping existing policies to equivalent RBAC role assignments using a documented migration process before switching the permission model. Reference: <https://learn.microsoft.com/en-us/azure/key-vault/general/rbac-migration>
- **C.** Azure RBAC does not provide a centralized dashboard for replicating access policies. RBAC replaces access policies with role assignments that are managed through standard Azure portal, CLI, or PowerShell interfaces rather than through a specialized consolidation dashboard. Reference: <https://learn.microsoft.com/en-us/azure/key-vault/general/rbac-migration>
- **D.** Azure RBAC allows creating role assignments at management group, subscription, or resource group scope. These assignments automatically apply to all key vaults created under that scope, eliminating the need to maintain individual policies for each key vault and simplifying access management at scale. Reference: <https://learn.microsoft.com/en-us/azure/key-vault/general/rbac-migration>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSC-100%20dccf86ac%5D%20Your%20company%20manages%2050%20Azure%20Key%20Vault%20instances%20across%20mul&exam=SC-100&question=dccf86ac>)

</details>

## <a id="q-9e0e82ef"></a>Question 7 · ID 9e0e82ef

*Domain: Design security solutions for applications and data*

You have an Azure subscription with Microsoft Defender for Cloud enabled using only foundational CSPM features. After completing threat modeling for a business-critical application, you need Defender for Cloud recommendations to be prioritized by risk level based on environmental context such as internet exposure, data sensitivity, and lateral movement potential. Currently, risk levels for your resources show as 'Not evaluated'. What should you do?

- **A.** Enable all Microsoft Defender for Cloud workload protection plans
- **B.** Enable the Defender CSPM plan
- **C.** Enable Microsoft Defender for Servers Plan 2 on the subscription
- **D.** Configure Azure Policy to evaluate resource configurations against security baselines

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Enabling all workload protection plans provides threat detection and additional recommendations for protected resource types such as servers, containers, and storage. However, workload protection plans do not activate the context-aware risk-prioritization engine, which specifically requires the Defender CSPM plan. Reference: <https://learn.microsoft.com/en-us/azure/defender-for-cloud/defender-for-cloud-introduction>
- **B.** Risk prioritization in Defender for Cloud requires the Defender CSPM plan. The Not evaluated status indicates Defender CSPM is not enabled. Defender CSPM provides a context-aware risk-prioritization engine that considers internet exposure, data sensitivity, lateral movement potential, and exploitability. Reference: <https://learn.microsoft.com/en-us/azure/defender-for-cloud/concept-cloud-security-posture-management>
- **C.** Defender for Servers Plan 2 provides advanced workload protection including vulnerability assessment and just-in-time VM access for server resources. However, it does not enable the context-aware risk-prioritization engine that considers environmental factors for all recommendation types. Reference: <https://learn.microsoft.com/en-us/azure/defender-for-cloud/plan-defender-for-servers>
- **D.** Azure Policy evaluates resource configurations against defined rules and can enforce compliance standards on Azure resources. However, it does not provide risk-based prioritization of Defender for Cloud recommendations considering environmental context such as internet exposure and lateral movement. Reference: <https://learn.microsoft.com/en-us/azure/governance/policy/overview>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSC-100%209e0e82ef%5D%20You%20have%20an%20Azure%20subscription%20with%20Microsoft%20Defender%20for%20C&exam=SC-100&question=9e0e82ef>)

</details>

## <a id="q-be52ad93"></a>Question 8 · ID be52ad93

*Domain: Design security solutions for infrastructure*

You have Amazon Web Services (AWS) EC2 instances and Google Cloud Platform (GCP) Compute Engine virtual machines. You plan to enable Defender for Servers Plan 2 and need all features including file integrity monitoring and OS configuration assessment. You need to recommend an approach for onboarding the multicloud machines to Microsoft Defender for Cloud. What should you recommend?

- **A.** Directly install the Microsoft Defender for Endpoint agent on each multicloud server using direct onboarding without Azure Arc.
- **B.** Use the Defender for Cloud multicloud connectors to automatically provision the Azure Arc agent on the AWS and GCP servers.
- **C.** Onboard each multicloud server using the Log Analytics agent connected to a Log Analytics workspace with Defender for Servers enabled.
- **D.** Configure AWS Security Hub and GCP Security Command Center to forward security findings to Microsoft Defender for Cloud.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Direct onboarding via the Defender for Endpoint agent provides access to all Plan 1 features but only the premium Defender Vulnerability Management features from Plan 2. Features like file integrity monitoring and OS configuration assessment require Azure Arc for non-Azure machines. Reference: <https://learn.microsoft.com/en-us/azure/defender-for-cloud/onboard-machines-with-defender-for-endpoint>
- **B.** Using Defender for Cloud multicloud connectors automatically provisions the Azure Arc agent on AWS EC2 and GCP compute instances. Onboarding machines as Azure Arc-enabled VMs ensures they can use all Defender for Servers features including file integrity monitoring and OS configuration assessment. Reference: <https://learn.microsoft.com/en-us/azure/defender-for-cloud/plan-defender-for-servers-select-plan>
- **C.** The legacy method for onboarding servers to Defender for Servers using the Log Analytics agent is no longer supported or available in the portal. Defender for Servers features now rely on the Defender for Endpoint integration or agentless scanning capabilities. Reference: <https://learn.microsoft.com/en-us/azure/defender-for-cloud/faq-defender-for-servers>
- **D.** AWS Security Hub and GCP Security Command Center are separate cloud-native security services. They do not onboard EC2 instances or GCP VMs to Defender for Servers and cannot provide Plan 2 features such as file integrity monitoring or OS configuration assessment. Reference: <https://learn.microsoft.com/en-us/azure/defender-for-cloud/quickstart-onboard-aws>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSC-100%20be52ad93%5D%20You%20have%20Amazon%20Web%20Services%20(AWS)%20EC2%20instances%20and%20Google%20&exam=SC-100&question=be52ad93>)

</details>

## <a id="q-dae02532"></a>Question 9 · ID dae02532

*Domain: Design security operations identity and compliance capabilities*

Your company has 50 Azure Key Vaults that use the legacy access policy permission model. During a security review, you discover that users with the Contributor role at the resource group level are able to grant themselves data plane access to key vault secrets by modifying access policies. You need to recommend a solution that prevents users with control plane Contributor permissions from self-granting data plane access. What should you recommend?

- **A.** Configure private endpoint connections for all key vaults
- **B.** Enable Azure RBAC authorization on all key vaults
- **C.** Remove all Contributor role assignments from the resource group
- **D.** Enable purge protection on all existing key vaults

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Private endpoints restrict network access to key vaults by routing traffic through a private IP address on a virtual network. While private endpoints improve network security posture, they do not address the authorization model issue where Contributor users can configure access policies to self-grant data plane access. Reference: <https://learn.microsoft.com/en-us/azure/key-vault/general/network-security>
- **B.** With the access policy model, users with Contributor or any role that includes Microsoft.KeyVault/vaults/write permissions can self-grant data plane access. Azure RBAC restricts data plane permission management to only the Owner and User Access Administrator roles, preventing this escalation path and ensuring clear separation of duties. Reference: <https://learn.microsoft.com/en-us/azure/key-vault/general/rbac-access-policy>
- **C.** Removing all Contributor role assignments is overly disruptive and prevents legitimate management operations on resources in the resource group. The underlying issue is the access policy authorization model, which should be addressed by migrating to Azure RBAC rather than removing necessary management roles. Reference: <https://learn.microsoft.com/en-us/azure/key-vault/general/rbac-access-policy>
- **D.** Purge protection prevents permanent deletion of key vault objects during a configurable retention period. While purge protection is an important security feature for data protection, it does not address the access control issue of Contributor users self-granting data plane access through access policies. Reference: <https://learn.microsoft.com/en-us/azure/key-vault/general/soft-delete-overview>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSC-100%20dae02532%5D%20Your%20company%20has%2050%20Azure%20Key%20Vaults%20that%20use%20the%20legacy%20acc&exam=SC-100&question=dae02532>)

</details>

## <a id="q-a8c0b986"></a>Question 10 · ID a8c0b986

*Domain: Design solutions that align with security best practices and priorities*

Your company has an Azure Policy initiative assigned at the Landing Zones management group that requires storage accounts to use encryption in transit. A specific storage account in an application landing zone subscription uses a third-party encryption proxy that satisfies the same security intent, but Azure Policy cannot detect the third-party solution. You need to exempt this resource from the policy while maintaining compliance tracking. Which exemption category should you use?

- **A.** Waiver, because the resource should be temporarily exempted from policy evaluation
- **B.** Mitigated, because the policy intent is met through an alternative method
- **C.** DoNotEnforce, to continue compliance reporting without enforcing the effect on this resource
- **D.** Disabled, to prevent the policy from evaluating this specific storage account resource

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Incorrect. The Waiver category is used when the non-compliance state of a resource is temporarily accepted and the risk is acknowledged but unmitigated. Since the compliance intent is already met through the third-party encryption proxy, the resource is not truly non-compliant in spirit, making Waiver an incorrect characterization of the exemption reason. Reference: <https://learn.microsoft.com/en-us/azure/governance/policy/concepts/exemption-structure>
- **B.** Correct. The Mitigated exemption category is used when the policy intent is met through another method that Azure Policy cannot evaluate. Because the third-party encryption proxy satisfies the same security requirement as the policy, Mitigated is the appropriate category. The resource is shown as Exempted in compliance reports, allowing tracking while acknowledging that the compliance objective has been addressed. Reference: <https://learn.microsoft.com/en-us/azure/governance/policy/concepts/exemption-structure>
- **C.** Incorrect. DoNotEnforce is an enforcement mode set on a policy assignment, not an exemption category. It applies to the entire assignment scope and cannot be targeted at a specific resource. To exempt individual resources while maintaining compliance tracking, a policy exemption with the appropriate category must be used. Reference: <https://learn.microsoft.com/en-us/azure/governance/policy/concepts/assignment-structure>
- **D.** Incorrect. Disabled is a policy effect applied to an entire policy definition to prevent evaluation, not an exemption category that can be applied to individual resources. Additionally, setting the effect to Disabled would prevent evaluation for all resources, not just the specific storage account, and would not provide exemption-level compliance tracking. Reference: <https://learn.microsoft.com/en-us/azure/governance/policy/concepts/effect-basics>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSC-100%20a8c0b986%5D%20Your%20company%20has%20an%20Azure%20Policy%20initiative%20assigned%20at%20the%20&exam=SC-100&question=a8c0b986>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Microsoft. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← Microsoft exams](../README.md) · [All exams](../../README.md)
