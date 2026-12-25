[← Azure exams](../README.md) · [All exams](../../README.md)

# Azure AZ-900: Azure Fundamentals — Free Practice Questions

10 sample questions from our full practice exam, with answers and explanations. [20 more free questions and the full practice exam](<https://nex-arc-learning.com/azure/az-900>)

## <a id="q-75c4f316"></a>Question 1

*Domain: Describe cloud concepts*

Which of these cloud services leaves the customer with the fewest security tasks according to the shared responsibility model?

- **A.** Azure Functions
- **B.** Azure Virtual Machines
- **C.** Microsoft 365
- **D.** Azure App Service

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Azure Functions is platform as a service (PaaS). You remain responsible for your own code, which is more than with ready-made software. Reference: <https://learn.microsoft.com/en-us/azure/security/fundamentals/shared-responsibility>
- **B.** Azure Virtual Machines is infrastructure as a service (IaaS). It leaves you with the most tasks, including the operating system. Reference: <https://learn.microsoft.com/en-us/azure/security/fundamentals/shared-responsibility>
- **C.** Microsoft 365 is software as a service (SaaS). This service type leaves the customer with the fewest tasks, for example data and accounts. Reference: <https://learn.microsoft.com/en-us/azure/security/fundamentals/shared-responsibility>
- **D.** Azure App Service is platform as a service (PaaS). You remain responsible for the application that you deploy. Reference: <https://learn.microsoft.com/en-us/azure/security/fundamentals/shared-responsibility>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAZ-900%2075c4f316%5D%20Which%20of%20these%20cloud%20services%20leaves%20the%20customer%20with%20the%20f&exam=AZ-900&question=75c4f316>)

</details>

## <a id="q-06b7e165"></a>Question 2

*Domain: Describe cloud concepts*

Which scaling action fits a single virtual machine with far more CPU and memory than its application needs?

- **A.** scaling in
- **B.** scaling out
- **C.** scaling down
- **D.** scaling up

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Scaling in removes instances. The application runs on a single virtual machine, so removing it would leave no instance. Reference: <https://learn.microsoft.com/en-us/azure/azure-monitor/autoscale/autoscale-overview>
- **B.** Scaling out adds instances. It would add more unused capacity instead of reducing the size of the virtual machine. Reference: <https://learn.microsoft.com/en-us/azure/azure-monitor/autoscale/autoscale-overview>
- **C.** Scaling down lowers the CPU or memory of a virtual machine. It fits when the needs were over-specified. Reference: <https://learn.microsoft.com/en-us/training/modules/describe-benefits-use-cloud-services/2-high-availability-scalability-cloud>
- **D.** Scaling up adds CPU or memory to a virtual machine. This one already has far more than its application needs. Reference: <https://learn.microsoft.com/en-us/training/modules/describe-benefits-use-cloud-services/2-high-availability-scalability-cloud>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAZ-900%2006b7e165%5D%20Which%20scaling%20action%20fits%20a%20single%20virtual%20machine%20with%20far%20&exam=AZ-900&question=06b7e165>)

</details>

## <a id="q-d067fb4c"></a>Question 3

*Domain: Describe cloud concepts*

What should you use in Azure to install your own analysis software and control the operating system and computing power yourself?

- **A.** Azure SQL Database
- **B.** Azure App Service
- **C.** Microsoft Fabric
- **D.** Azure Virtual Machines

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Azure SQL Database is a managed database service. Microsoft handles the operating system, and you cannot install your own analysis software on it. Reference: <https://learn.microsoft.com/en-us/azure/azure-sql/database/sql-database-paas-overview>
- **B.** App Service is a platform service for web applications and APIs. The platform manages the underlying infrastructure, so you do not control the operating system as you do on a virtual machine. Reference: <https://learn.microsoft.com/en-us/azure/app-service/overview>
- **C.** Microsoft Fabric is an analytics platform that is delivered as SaaS. You use its built-in tools and do not control an operating system. Reference: <https://learn.microsoft.com/en-us/fabric/fundamentals/microsoft-fabric-overview>
- **D.** Virtual machines are IaaS. You choose the size, control the guest operating system and install the analysis software that you want to run. Reference: <https://learn.microsoft.com/en-us/azure/virtual-machines/overview>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAZ-900%20d067fb4c%5D%20What%20should%20you%20use%20in%20Azure%20to%20install%20your%20own%20analysis%20so&exam=AZ-900&question=d067fb4c>)

</details>

## <a id="q-1f3295d2"></a>Question 4

*Domain: Describe Azure architecture and services*

In which Azure region can a virtual machine run when you add it to a resource group whose location is West Europe?

- **A.** in West Europe only
- **B.** in any region available to you
- **C.** only in West Europe or its pair
- **D.** in European regions only

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** West Europe is where the metadata of the group is stored. The virtual machine in the group can be located in a different region. Reference: <https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/overview>
- **B.** The resources in a resource group can be located in different regions than the group. The location of the group does not restrict where the virtual machine runs. Reference: <https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/overview>
- **C.** Region pairs support replication for some services. They do not limit where the resources of a resource group can be located. Reference: <https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/overview>
- **D.** The location of the resource group does not limit its resources to one part of the world. They can be in different regions than the group. Reference: <https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/overview>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAZ-900%201f3295d2%5D%20In%20which%20Azure%20region%20can%20a%20virtual%20machine%20run%20when%20you%20add&exam=AZ-900&question=1f3295d2>)

</details>

## <a id="q-597debdb"></a>Question 5

*Domain: Describe Azure architecture and services*

Within which scope can virtual machines reach each other by host name through Azure's built-in name resolution, without any DNS setup?

- **A.** one virtual network
- **B.** one resource group
- **C.** one Azure region
- **D.** one Azure subscription

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Azure-provided name resolution needs no configuration and resolves the host names of virtual machines in the same virtual network. Its DNS lookup is scoped to that network. Reference: <https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-name-resolution-for-vms-and-role-instances>
- **B.** A resource group can hold several virtual networks, and the built-in resolution does not resolve names from another virtual network. Reference: <https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-name-resolution-for-vms-and-role-instances>
- **C.** Virtual machines in the same region can be in different virtual networks, and the built-in resolution does not resolve names from another virtual network. Reference: <https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-name-resolution-for-vms-and-role-instances>
- **D.** A subscription can hold several virtual networks, and the built-in resolution does not resolve names from another virtual network. Reference: <https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-name-resolution-for-vms-and-role-instances>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAZ-900%20597debdb%5D%20Within%20which%20scope%20can%20virtual%20machines%20reach%20each%20other%20by%20&exam=AZ-900&question=597debdb>)

</details>

## <a id="q-66cc916d"></a>Question 6

*Domain: Describe Azure architecture and services*

What does Microsoft do with the disks of an Azure Data Box after an import order has been uploaded?

- **A.** It ships them to you for manual erasure.
- **B.** It wipes them according to NIST standards.
- **C.** It leaves the data on them for your next order.
- **D.** It keeps them as an offline backup copy.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** You do not erase the disks yourself. They are wiped in the Azure datacenter after the data has been uploaded. Reference: <https://learn.microsoft.com/en-us/azure/databox/data-box-overview>
- **B.** After the data of an import order has been uploaded, the disks on the device are wiped clean in accordance with NIST standards. Reference: <https://learn.microsoft.com/en-us/azure/databox/data-box-overview>
- **C.** The data does not stay on the device for a later order. The disks are wiped clean once the upload of the import order is done. Reference: <https://learn.microsoft.com/en-us/azure/databox/data-box-overview>
- **D.** The device is not a backup of your data. Its disks are wiped after the upload, and the uploaded data is in your storage account. Reference: <https://learn.microsoft.com/en-us/azure/databox/data-box-overview>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAZ-900%2066cc916d%5D%20What%20does%20Microsoft%20do%20with%20the%20disks%20of%20an%20Azure%20Data%20Box%20a&exam=AZ-900&question=66cc916d>)

</details>

## <a id="q-b42bd57e"></a>Question 7

*Domain: Describe Azure architecture and services*

Select the answer that correctly completes the sentence. The groups and service principals that receive Azure roles are created and managed in \[answer choice\].

- **A.** Microsoft Purview
- **B.** Azure Resource Manager
- **C.** Microsoft Entra ID
- **D.** Azure Policy

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Microsoft Purview helps to govern, protect, and manage data. It isn't the directory for groups and service principals. Reference: <https://learn.microsoft.com/en-us/purview/purview>
- **B.** Azure Resource Manager deploys and manages Azure resources and enforces Azure RBAC. The groups and service principals are kept in Microsoft Entra ID. Reference: <https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/overview>
- **C.** Security principals such as groups and service principals are created and managed in the Microsoft Entra tenant of the organization. Reference: <https://learn.microsoft.com/en-us/azure/role-based-access-control/role-assignments>
- **D.** Azure Policy evaluates whether resources comply with business rules. The directory for groups and service principals is Microsoft Entra ID. Reference: <https://learn.microsoft.com/en-us/azure/governance/policy/overview>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAZ-900%20b42bd57e%5D%20Select%20the%20answer%20that%20correctly%20completes%20the%20sentence.%20The&exam=AZ-900&question=b42bd57e>)

</details>

## <a id="q-3cc2328b"></a>Question 8

*Domain: Describe Azure management and governance*

What can apply an assigned Modify policy, which adds a missing tag, to taggable resources that already exist?

- **A.** a policy exemption
- **B.** a remediation task
- **C.** a compliance scan
- **D.** a policy initiative

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** An exemption excludes resources from the evaluation of a policy. It does not add the missing tag. Reference: <https://learn.microsoft.com/en-us/azure/governance/policy/concepts/exemption-structure>
- **B.** A remediation task applies the modify operations of the assigned policy to existing resources, so the missing tag can be added to them. Reference: <https://learn.microsoft.com/en-us/azure/governance/policy/how-to/remediate-resources>
- **C.** A compliance scan evaluates resources and shows which ones do not comply. It does not add the missing tag to them. Reference: <https://learn.microsoft.com/en-us/azure/governance/policy/how-to/get-compliance-data>
- **D.** An initiative groups several policy definitions so that they can be assigned together. It does not correct existing resources by itself. Reference: <https://learn.microsoft.com/en-us/azure/governance/policy/concepts/initiative-definition-structure>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAZ-900%203cc2328b%5D%20What%20can%20apply%20an%20assigned%20Modify%20policy%2C%20which%20adds%20a%20missi&exam=AZ-900&question=3cc2328b>)

</details>

## <a id="q-0bdcab12"></a>Question 9

*Domain: Describe Azure management and governance*

A new contractor must only view a virtual machine, while the rest of the team must still be able to change it. What should you use for the contractor?

- **A.** a Read-only lock
- **B.** a resource tag
- **C.** an Azure RBAC role
- **D.** a Delete lock

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** A Read-only lock applies to all users and roles, so the rest of the team could no longer change the virtual machine. Reference: <https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/lock-resources>
- **B.** A tag stores descriptive information about the virtual machine. It does not control what a user can do with it. Reference: <https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/tag-resources>
- **C.** Azure RBAC gives different users different permissions. The contractor can receive a role with read access while the team keeps its own roles. Reference: <https://learn.microsoft.com/en-us/azure/role-based-access-control/overview>
- **D.** A Delete lock also applies to everyone, and it blocks deletion while changes remain possible. It gives the contractor no access. Reference: <https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/lock-resources>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAZ-900%200bdcab12%5D%20A%20new%20contractor%20must%20only%20view%20a%20virtual%20machine%2C%20while%20the&exam=AZ-900&question=0bdcab12>)

</details>

## <a id="q-d95b9994"></a>Question 10

*Domain: Describe Azure management and governance*

How should an ARM template receive the administrator password for a virtual machine that the template creates in Azure?

- **A.** as a template output
- **B.** as a resource tag
- **C.** as a fixed default value
- **D.** as a secure parameter

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Outputs return values after a deployment, whereas the password has to be supplied to the deployment. Ordinary outputs should not contain secrets. Reference: <https://learn.microsoft.com/en-us/azure/azure-resource-manager/templates/parameters>
- **B.** Tags are descriptive metadata for organizing resources. Microsoft advises against placing secrets in tags. Reference: <https://learn.microsoft.com/en-us/azure/azure-resource-manager/templates/parameters>
- **C.** A fixed default value writes the password into the template itself. Microsoft advises against default values for passwords. Reference: <https://learn.microsoft.com/en-us/azure/azure-resource-manager/templates/best-practices>
- **D.** Correct. Passwords are passed as parameters of a secure type at deployment. Ordinary deployment history omits the value of a secure parameter, although debug logging of the deployment can record it. Reference: <https://learn.microsoft.com/en-us/azure/azure-resource-manager/templates/parameters>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAZ-900%20d95b9994%5D%20How%20should%20an%20ARM%20template%20receive%20the%20administrator%20passwor&exam=AZ-900&question=d95b9994>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Microsoft. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← Azure exams](../README.md) · [All exams](../../README.md)
