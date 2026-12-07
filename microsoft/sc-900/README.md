[← Microsoft exams](../README.md) · [All exams](../../README.md)

# Microsoft SC-900: Security, Compliance &amp; Identity — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [20 more free questions and the full practice exam](<https://nex-arc-learning.com/microsoft/sc-900>)

## <a id="q-a3c99e50"></a>Question 1 · ID a3c99e50

*Domain: Describe the concepts of security, compliance, and identity*

Vendors and contractors need a few specific internal resources but shouldn't join the internal network. Which approach fits identity-centered security?

- **A.** open firewall ports for the vendors' IP addresses
- **B.** add the vendors to the trusted internal subnet
- **C.** give the vendors a shared VPN account
- **D.** authorize each verified identity for those resources

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Incorrect. Opening ports for IP addresses still relies on network location. Microsoft recommends treating identity as the primary security perimeter and explicitly verifying every access request. Reference: <https://learn.microsoft.com/en-us/azure/security/fundamentals/identity-management-best-practices>
- **B.** Incorrect. Placing external users on the trusted network extends perimeter trust, which is the model that no longer works. When users connect from outside the boundary, the perimeter alone isn't a reliable control. Reference: <https://learn.microsoft.com/en-us/training/modules/describe-identity-principles-concepts/3-define-identity-primary-security-perimeter>
- **C.** Incorrect. A VPN account still grants network-level access. An attacker who compromises a VPN credential can bypass perimeter defenses entirely. Reference: <https://learn.microsoft.com/en-us/training/modules/describe-identity-principles-concepts/3-define-identity-primary-security-perimeter>
- **D.** Correct. Partners and customers need access to specific resources without becoming part of the internal network. With identity as the perimeter, each identity is verified and controlled for what it's authorized to do, so the right people access the right resources. References: <https://learn.microsoft.com/en-us/training/modules/describe-identity-principles-concepts/3-define-identity-primary-security-perimeter> and <https://learn.microsoft.com/en-us/entra/fundamentals/identity-fundamental-concepts>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSC-900%20a3c99e50%5D%20Vendors%20and%20contractors%20need%20a%20few%20specific%20internal%20resourc&exam=SC-900&question=a3c99e50>)

</details>

## <a id="q-87eed57b"></a>Question 2 · ID 87eed57b

*Domain: Describe the capabilities of Microsoft security solutions*

After onboarding Microsoft Sentinel to the Defender portal, how are related Sentinel and Defender alerts combined into incidents?

- **A.** by separate correlation per product
- **B.** by analysts merging them by hand
- **C.** by automatic cross-domain correlation
- **D.** by Sentinel incident rules

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Incorrect. Separate correlation for Sentinel and Defender incidents describes Sentinel in the Azure portal; the Defender portal correlates across domains. Reference: <https://learn.microsoft.com/en-us/azure/sentinel/microsoft-sentinel-defender-portal>
- **B.** Incorrect. After onboarding to the Defender portal, adding or removing alerts from incidents isn't supported; the portal correlates alerts automatically. References: <https://learn.microsoft.com/en-us/azure/sentinel/automation/automation> and <https://learn.microsoft.com/en-us/azure/sentinel/microsoft-sentinel-defender-portal>
- **C.** Correct. In the Defender portal, Sentinel and Defender alerts get automatic cross-domain correlation with AI and machine learning, using the portal's own correlation engine, so the full attack story appears in one incident. References: <https://learn.microsoft.com/en-us/azure/sentinel/microsoft-sentinel-defender-portal> and <https://learn.microsoft.com/en-us/azure/sentinel/automation/automation>
- **D.** Incorrect. After onboarding, Sentinel's incident creation rules must be disabled because all incident creation happens in the Defender portal. Reference: <https://learn.microsoft.com/en-us/azure/sentinel/automate-incident-handling-with-automation-rules>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSC-900%2087eed57b%5D%20After%20onboarding%20Microsoft%20Sentinel%20to%20the%20Defender%20portal%2C%20&exam=SC-900&question=87eed57b>)

</details>

## <a id="q-18f1011e"></a>Question 3 · ID 18f1011e

*Domain: Describe the capabilities of Microsoft security solutions*

A company's datacenter will connect privately to Azure by using ExpressRoute. Through what is this private connection established?

- **A.** A connectivity provider
- **B.** A point-to-site VPN client
- **C.** An on-site VPN device
- **D.** A peered virtual network

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct. ExpressRoute extends on-premises networks into the Microsoft cloud over a private connection with the help of a connectivity provider, and its connections don't go over the public internet. References: <https://learn.microsoft.com/en-us/azure/expressroute/expressroute-introduction> and <https://learn.microsoft.com/en-us/azure/expressroute/expressroute-connectivity-models>
- **B.** Incorrect. A point-to-site VPN connects an individual client computer to a virtual network and is started from that computer, not a private datacenter connection. Reference: <https://learn.microsoft.com/en-us/azure/vpn-gateway/point-to-site-about>
- **C.** Incorrect. An on-premises VPN device connects to an Azure VPN gateway for a site-to-site VPN, whose traffic travels through an encrypted tunnel over the internet rather than a private ExpressRoute connection. Reference: <https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-overview>
- **D.** Incorrect. Virtual network peering connects two or more virtual networks in Azure, while an on-premises network connects through options such as a site-to-site VPN or ExpressRoute. References: <https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-peering-overview> and <https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-overview>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSC-900%2018f1011e%5D%20A%20company's%20datacenter%20will%20connect%20privately%20to%20Azure%20by%20us&exam=SC-900&question=18f1011e>)

</details>

## <a id="q-9b6a08be"></a>Question 4 · ID 9b6a08be

*Domain: Describe the capabilities of Microsoft compliance solutions*

Reviewers apply the same set of filters to a premium eDiscovery review set every day. How can they quickly reapply those filters?

- **A.** Create a new hold on the sources
- **B.** Save the filters as a query
- **C.** Apply a retention label to items
- **D.** Rerun the search on the sources

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Incorrect. A hold preserves content in its original content locations from inadvertent or intentional deletion; it doesn't filter items that are already in a review set. Reference: <https://learn.microsoft.com/en-us/purview/edisc-hold-create>
- **B.** Correct. After content is added to a review set, you can apply filters to display only the items that match your criteria, and then save the filter sets as a query so you can quickly reapply them. References: <https://learn.microsoft.com/en-us/purview/edisc> and <https://learn.microsoft.com/en-us/purview/edisc-review-set-search>
- **C.** Incorrect. Retention labels assign retain or delete settings to individual items for data lifecycle management; they aren't used to filter a review set. Reference: <https://learn.microsoft.com/en-us/purview/retention>
- **D.** Incorrect. Searches aren't immutable in eDiscovery, so rerunning one updates its results from the live data sources; it doesn't reapply filters to the static content in a review set. Reference: <https://learn.microsoft.com/en-us/purview/edisc>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSC-900%209b6a08be%5D%20Reviewers%20apply%20the%20same%20set%20of%20filters%20to%20a%20premium%20eDiscov&exam=SC-900&question=9b6a08be>)

</details>

## <a id="q-7cff073a"></a>Question 5 · ID 7cff073a

*Domain: Describe the capabilities of Microsoft Entra*

Your organization uses Microsoft Entra ID. Managers must confirm every quarter that members of a project group still need membership. What should you use?

- **A.** Microsoft Entra access reviews
- **B.** Conditional Access policies
- **C.** Microsoft Entra Privileged Identity Management
- **D.** Microsoft Entra ID Protection

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Access reviews let organizations review group memberships, enterprise application access, and role assignments regularly so that only the right people keep continued access, and reviews can recur quarterly. Reference: <https://learn.microsoft.com/en-us/entra/id-governance/access-reviews-overview>
- **B.** Conditional Access brings signals together to make access decisions and enforce organizational policies when users sign in; it does not periodically recertify whether existing members still need a group. Reference: <https://learn.microsoft.com/en-us/entra/identity/conditional-access/overview>
- **C.** PIM provides just-in-time, time-based, and approval-based activation of privileged roles; a review of an ordinary security group's members is created in access reviews or Microsoft Entra groups, not in PIM. References: <https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-configure> and <https://learn.microsoft.com/en-us/entra/id-governance/access-reviews-overview>
- **D.** ID Protection helps organizations detect, investigate, and remediate identity-based risks such as leaked credentials; it does not ask managers to confirm continued group membership. Reference: <https://learn.microsoft.com/en-us/entra/id-protection/overview-identity-protection>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSC-900%207cff073a%5D%20Your%20organization%20uses%20Microsoft%20Entra%20ID.%20Managers%20must%20con&exam=SC-900&question=7cff073a>)

</details>

## <a id="q-43352aa7"></a>Question 6 · ID 43352aa7

*Domain: Describe the capabilities of Microsoft compliance solutions*

An eDiscovery case was closed without errors after a matter settled, but the matter has now resumed. What can the legal team do?

- **A.** Rebuild it from audit logs
- **B.** Restore it from an export
- **C.** Reopen the closed case
- **D.** Ask Microsoft to restore it

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Incorrect. Audit logs record user and admin activities, while the case itself is what contains its searches, holds, and review sets. References: <https://learn.microsoft.com/en-us/purview/audit-solutions-overview> and <https://learn.microsoft.com/en-us/purview/edisc>
- **B.** Incorrect. An export package holds copies of search results, and search export packages are deleted 14 days after creation; it doesn't restore a case. Reference: <https://learn.microsoft.com/en-us/purview/edisc-search-export>
- **C.** Correct. On the Cases dashboard, the Closed status means the case was closed without errors and the case can be reopened. Reference: <https://learn.microsoft.com/en-us/purview/edisc-cases-manage>
- **D.** Incorrect. A case that shows the Closed status can be reopened by the organization, so no restore by Microsoft is involved. Reference: <https://learn.microsoft.com/en-us/purview/edisc-cases-manage>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSC-900%2043352aa7%5D%20An%20eDiscovery%20case%20was%20closed%20without%20errors%20after%20a%20matter%20&exam=SC-900&question=43352aa7>)

</details>

## <a id="q-c1deb774"></a>Question 7 · ID c1deb774

*Domain: Describe the capabilities of Microsoft security solutions*

Which activity is an example of AD domain dominance that Microsoft Defender for Identity is designed to highlight?

- **A.** enumerating group members
- **B.** password spray
- **C.** phishing email delivery
- **D.** Golden Ticket activity

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Incorrect. Enumerating user names and group membership is suspicious discovery activity in the reconnaissance stage. Reference: <https://learn.microsoft.com/en-us/defender-for-identity/what-is>
- **B.** Incorrect. Password spray is listed among the risky behaviors that Microsoft Entra ID Protection detects, not as a domain dominance behavior. Reference: <https://learn.microsoft.com/en-us/entra/id-protection/overview-identity-protection>
- **C.** Incorrect. Protection against malicious email messages is provided by Defender for Office 365 within Defender XDR. Reference: <https://learn.microsoft.com/en-us/defender-xdr/microsoft-365-defender>
- **D.** Correct. AD domain dominance detections highlight behavior associated with full domain compromise, such as remote code execution on domain controllers, DCShadow, malicious domain controller replication, and Golden Ticket activity. Reference: <https://learn.microsoft.com/en-us/defender-for-identity/what-is>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSC-900%20c1deb774%5D%20Which%20activity%20is%20an%20example%20of%20AD%20domain%20dominance%20that%20Mic&exam=SC-900&question=c1deb774>)

</details>

## <a id="q-e83bdb86"></a>Question 8 · ID e83bdb86

*Domain: Describe the capabilities of Microsoft security solutions*

A Microsoft Sentinel scheduled analytics rule runs its query at the configured interval. When does the rule produce an alert?

- **A.** only after a playbook approves it
- **B.** whenever a workbook is refreshed
- **C.** when results pass its threshold
- **D.** each time an analyst reruns it manually

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Incorrect. Playbooks run response and remediation actions on incidents and alerts; they don't approve whether a rule creates an alert. Reference: <https://learn.microsoft.com/en-us/azure/sentinel/automation/automate-responses-with-playbooks>
- **B.** Incorrect. Workbooks visualize and monitor connected data; refreshing a visualization doesn't act as a configured detection rule. Reference: <https://learn.microsoft.com/en-us/azure/sentinel/monitor-your-data>
- **C.** Correct. If the number of results captured by a scheduled rule's query passes the threshold configured in the rule, the rule produces an alert. Reference: <https://learn.microsoft.com/en-us/azure/sentinel/threat-detection>
- **D.** Incorrect. Manually rerunning queries is how hunting works; to surface a query's insights as alerts, you create a detection rule based on it. Reference: <https://learn.microsoft.com/en-us/azure/sentinel/hunting>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSC-900%20e83bdb86%5D%20A%20Microsoft%20Sentinel%20scheduled%20analytics%20rule%20runs%20its%20query&exam=SC-900&question=e83bdb86>)

</details>

## <a id="q-e526b01e"></a>Question 9 · ID e526b01e

*Domain: Describe the capabilities of Microsoft Entra*

When the grant section of one Conditional Access policy selects several controls, which combination option applies by default?

- **A.** Require one of the selected controls
- **B.** Require all the selected controls
- **C.** Require the strongest selected control
- **D.** Require only the first listed control

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Incorrect. Require one of the selected controls is an option the admin must choose; with it, prompts appear in the defined order until one requirement is met. It is not the default. Reference: <https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-conditional-access-policies>
- **B.** Correct. Admins can require all the selected controls or one of the selected controls, and by default Conditional Access requires all selected controls. References: <https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-conditional-access-grant> and <https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-conditional-access-policies>
- **C.** Incorrect. No such combination option exists; restricting which method combinations are acceptable is done with the separate Require authentication strength control. References: <https://learn.microsoft.com/en-us/entra/identity/authentication/concept-authentication-strengths> and <https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-conditional-access-grant>
- **D.** Incorrect. There's no first-control-only option; the two documented choices are all selected controls (the default) or one of the selected controls. Reference: <https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-conditional-access-grant>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSC-900%20e526b01e%5D%20When%20the%20grant%20section%20of%20one%20Conditional%20Access%20policy%20sele&exam=SC-900&question=e526b01e>)

</details>

## <a id="q-ac0fee4c"></a>Question 10 · ID ac0fee4c

*Domain: Describe the capabilities of Microsoft Entra*

With Microsoft Entra Cloud Sync, where does provisioning orchestration take place for synchronization between Active Directory and Microsoft Entra ID?

- **A.** on each domain controller
- **B.** in the on-premises AD FS farm
- **C.** on the Connect Sync server
- **D.** in Microsoft Online Services

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Incorrect. Cloud Sync agents can be deployed on domain controllers or dedicated servers, but the synchronization configuration and scheduling are managed by the cloud service. Reference: <https://learn.microsoft.com/en-us/entra/identity/hybrid/cloud-sync/what-is-cloud-sync>
- **B.** Incorrect. An AD FS farm handles federated sign-ins, where authentication occurs on-premises; it doesn't orchestrate provisioning agents. References: <https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/whatis-fed> and <https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/choose-ad-authn>
- **C.** Incorrect. Microsoft Entra Connect is an on-premises application, so its synchronization runs on-premises, unlike Cloud Sync. References: <https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/whatis-azure-ad-connect> and <https://learn.microsoft.com/en-us/entra/identity/hybrid/cloud-sync/what-is-cloud-sync>
- **D.** Correct. With Cloud Sync, provisioning orchestration occurs entirely in Microsoft Online Services rather than on-premises infrastructure, while lightweight agents act as secure bridges. Reference: <https://learn.microsoft.com/en-us/entra/identity/hybrid/cloud-sync/what-is-cloud-sync>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSC-900%20ac0fee4c%5D%20With%20Microsoft%20Entra%20Cloud%20Sync%2C%20where%20does%20provisioning%20orc&exam=SC-900&question=ac0fee4c>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Microsoft. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← Microsoft exams](../README.md) · [All exams](../../README.md)
