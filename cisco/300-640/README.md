[← Cisco exams](../README.md) · [All exams](../../README.md)

# Cisco 300-640: DCAI – AI Infrastructure — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [10 more free questions and the full practice exam](<https://nex-arc-learning.com/cisco/300-640>)

## <a id="q-9c07c809"></a>Question 1 · ID 9c07c809

*Domain: AI Infrastructure Components and Architecture*

Traffic from a tenant GPU inference EPG crosses the ACI spine-leaf fabric toward a leaf hosting another endpoint in the same EPG. How does ACI maintain per-tenant and per-EPG isolation as the frame traverses the underlay?

- **A.** The ingress leaf VTEP encapsulates the frame in iVXLAN with a 24-bit VNID identifying the EPG/BD
- **B.** A GRE key inserted by the ingress leaf identifies the tenant VRF on the spine
- **C.** A pushed MPLS label stack is used on the spine uplinks for tenant separation
- **D.** The original 802.1Q VLAN tag is preserved end-to-end across the spine-leaf fabric

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** ACI leaves act as VTEPs and encapsulate tenant traffic in an internal VXLAN (iVXLAN) header; the 24-bit VNID identifies the source EPG (or BD) so the egress leaf can apply the correct policy and forwarding context. Reference: <https://www.cisco.com/c/en/us/solutions/collateral/data-center-virtualization/application-centric-infrastructure/white-paper-c11-737909.html>
- **B.** ACI does not use GRE as the overlay encapsulation; the overlay is VXLAN with a 24-bit VNID, not a GRE key. Reference: <https://www.cisco.com/c/en/us/solutions/collateral/data-center-virtualization/application-centric-infrastructure/white-paper-c11-737909.html>
- **C.** ACI does not use MPLS labels for intra-fabric tenant separation; separation is achieved through the VXLAN VNID within the iVXLAN overlay. Reference: <https://www.cisco.com/c/en/us/solutions/collateral/data-center-virtualization/application-centric-infrastructure/white-paper-c11-737909.html>
- **D.** Access VLANs are locally significant on each leaf; they are stripped at ingress and mapped into a fabric VNID. The VLAN ID is not carried end-to-end across the spine. Reference: <https://www.cisco.com/c/en/us/solutions/collateral/data-center-virtualization/application-centric-infrastructure/white-paper-c11-737909.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-640%209c07c809%5D%20Traffic%20from%20a%20tenant%20GPU%20inference%20EPG%20crosses%20the%20ACI%20spin&exam=300-640&question=9c07c809>)

</details>

## <a id="q-4c52fddb"></a>Question 2 · ID 4c52fddb

*Domain: AI Infrastructure Components and Architecture*

A Cisco AI infrastructure design uses Cisco UCS X-Series compute nodes as BeeGFS clients and Cisco UCS S3260 nodes as BeeGFS storage servers. Which statement correctly describes the role of the BeeGFS management service (MGMTD) in this architecture?

- **A.** It stores file metadata such as directory entries and file attributes for the namespace
- **B.** It maintains the registry of all BeeGFS components and is not on the data path, so it is not performance-critical
- **C.** It serves all file data I/O for the cluster and must be deployed on the highest-performance S3260 node
- **D.** It performs synchronous replication of storage chunks between buddy mirror group members

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Directory entries and file attributes are stored by the metadata service on the metadata targets; the management service does not hold per-file metadata. Reference: <https://doc.beegfs.io/latest/system_design/metadata_service.html>
- **B.** The BeeGFS management service maintains a registry of all file system components (clients, metadata, storage, and targets) and coordinates membership; it is not part of the data I/O path, so it has modest CPU and storage requirements and can run on a small UCS server. Reference: <https://doc.beegfs.io/latest/system_design/management_service.html>
- **C.** Data I/O is served by the storage service on the storage targets, not by the management service; placing data I/O on MGMTD would misrepresent the architecture. Reference: <https://doc.beegfs.io/latest/system_design/architecture.html>
- **D.** Buddy mirror replication is performed by the storage service between paired storage targets; the management service is not involved in chunk replication. Reference: <https://doc.beegfs.io/latest/advanced_topics/mirroring.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-640%204c52fddb%5D%20A%20Cisco%20AI%20infrastructure%20design%20uses%20Cisco%20UCS%20X-Series%20com&exam=300-640&question=4c52fddb>)

</details>

## <a id="q-928b4b21"></a>Question 3 · ID 928b4b21

*Domain: AI Fundamentals and Applications*

An administrator writes a pod manifest that requests one NVIDIA GPU to run an inference workload on a Kubernetes cluster. According to the Kubernetes GPU scheduling rules, which statement about the resource specification is correct?

- **A.** GPU counts can be expressed as fractional values like 0.5 in requests to time-share a physical GPU by default
- **B.** Requesting nvidia.com/gpu automatically installs the NVIDIA driver on the node at pod start
- **C.** GPUs must be specified in the limits section; if both requests and limits are set, the values must be equal
- **D.** GPUs can be specified only in the requests section; the limits section is ignored for nvidia.com/gpu

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Default Kubernetes extended-resource scheduling treats GPUs as integer counts; fractional sharing requires additional features such as MIG, time-slicing, or NVIDIA MPS configured through the GPU Operator, not fractional values in the manifest. Reference: <https://kubernetes.io/docs/tasks/manage-gpus/scheduling-gpus/>
- **B.** Drivers must be pre-installed by the administrator or by the NVIDIA GPU Operator; the scheduler only places the pod on a node that already advertises the GPU resource. Reference: <https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/overview.html>
- **C.** Kubernetes treats GPUs as extended resources and requires them to be specified in limits; if both requests and limits are given they must match, and specifying only requests without limits is not allowed, because GPUs are not compressible resources. Reference: <https://kubernetes.io/docs/tasks/manage-gpus/scheduling-gpus/>
- **D.** This is inverted from the actual rule; Kubernetes requires GPUs to be declared in limits (requests without limits is explicitly not allowed). Reference: <https://kubernetes.io/docs/tasks/manage-gpus/scheduling-gpus/>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-640%20928b4b21%5D%20An%20administrator%20writes%20a%20pod%20manifest%20that%20requests%20one%20NVI&exam=300-640&question=928b4b21>)

</details>

## <a id="q-d4fc793a"></a>Question 4 · ID d4fc793a

*Domain: AI Infrastructure Operations and Troubleshooting*

An operations team is building cross-fabric topology visibility for two AI training pods located in different buildings. Each pod is a VXLAN EVPN fabric of Nexus 9000 leaves and spines, and the team wants a single NDFC topology view, consistent overlay VNIs, and cross-site BGW provisioning. Which NDFC construct must the engineer create to group the two VXLAN EVPN fabrics for multi-site monitoring and operations?

- **A.** A SAN fabric group that links the two AI pods through NPV uplinks
- **B.** A VXLAN EVPN Multi-Site Domain (MSD) fabric that contains the two member fabrics
- **C.** A Classic LAN fabric with external fabric peering enabled between the pods
- **D.** An IP Fabric for Media (IPFM) fabric with PIM-SSM enabled across pods

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** SAN fabric groups manage Fibre Channel/FCoE topologies on MDS and Nexus; they have no VXLAN EVPN or AI Ethernet underlay awareness.
- **B.** In NDFC, a VXLAN EVPN Multi-Site Domain (MSD) is the parent container that groups individual VXLAN EVPN member fabrics so that Border Gateways, overlay VNIs, and multi-site underlay are provisioned and monitored consistently, and the topology view renders both AI pods as a single federated fabric. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/ndfc/1213/configuration/fabric/cisco-ndfc-fabric-configuration-guide-1213.html>
- **C.** Classic LAN is for non-VXLAN, brownfield Ethernet deployments; it cannot host VXLAN EVPN member fabrics or provide the multi-site BGW provisioning needed to stitch the AI pods. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/ndfc/1213/configuration/fabric/cisco-ndfc-fabric-configuration-guide-1213.html>
- **D.** IPFM is for non-blocking broadcast media flows using PTP and multicast; it does not build VXLAN EVPN multi-site and is not used to federate AI training pods. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/ndfc/1213/configuration/ip-fabric-for-media/cisco-ndfc-ip-fabric-for-media-configuration-guide-1213.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-640%20d4fc793a%5D%20An%20operations%20team%20is%20building%20cross-fabric%20topology%20visibil&exam=300-640&question=d4fc793a>)

</details>

## <a id="q-8a7dcfbb"></a>Question 5 · ID 8a7dcfbb

*Domain: AI Infrastructure Operations and Troubleshooting*

A data center team is decommissioning a UCS X-Series AI compute node that is fully managed from Intersight. Which server lifecycle action in Intersight cleanly releases the server's identity and allows the Server Profile to be reassigned to another blade?

- **A.** Reset the server BMC to factory defaults via KVM
- **B.** Delete the Device Connector certificate on the CIMC
- **C.** Unassign the Server Profile from the server
- **D.** Remove the server from the HCL compliance scope

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Resetting the BMC to factory defaults clears local settings on the CIMC but does not release the Server Profile object inside Intersight. Reference: <https://www.cisco.com/c/en/us/support/servers-unified-computing/ucs-c-series-integrated-management-controller>
- **B.** Deleting the Device Connector certificate breaks the target's claim to Intersight but does not release the Server Profile; the profile would remain assigned and block reuse. Reference: <https://intersight.com/help/saas/getting_started/device_connector>
- **C.** Unassigning the Server Profile in Intersight detaches the logical identity (UUID, MAC, WWN, boot, firmware, BIOS policies) from the physical server so the profile can be reassigned to another blade and the original server can be repurposed or removed cleanly. Reference: <https://intersight.com/help/saas/resources/server_profiles#_unassign_server_profile>
- **D.** HCL compliance scope is a reporting filter; it has no effect on Server Profile assignment or the lifecycle state of the physical server. Reference: <https://intersight.com/help/saas/resources/cisco_intersight_managed_mode_configuration#hcl>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-640%208a7dcfbb%5D%20A%20data%20center%20team%20is%20decommissioning%20a%20UCS%20X-Series%20AI%20comp&exam=300-640&question=8a7dcfbb>)

</details>

## <a id="q-b65ba0f4"></a>Question 6 · ID b65ba0f4

*Domain: AI Fundamentals and Applications*

An operations team runs AI inference VMs on Cisco UCS X-Series on-premises and additional GPU-backed workloads in AWS and Azure. They want continuous right-sizing, automated placement, and cost-versus-performance recommendations across all three environments from one SaaS portal. Which Cisco Intersight capability is purpose-built for this?

- **A.** Cisco UCS Central
- **B.** Cisco Intersight Kubernetes Service (IKS)
- **C.** Cisco Intersight Assist
- **D.** Cisco Intersight Workload Optimizer (IWO)

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** UCS Central is a legacy on-premises multi-domain manager for UCS Manager domains; it does not manage AWS or Azure workloads and has no workload optimization engine. Reference: <https://www.cisco.com/c/en/us/products/servers-unified-computing/ucs-central-software/index.html>
- **B.** IKS provisions and lifecycle-manages Kubernetes clusters; it is not a cross-cloud workload right-sizing or cost-optimization engine for VMs and cloud instances.
- **C.** Intersight Assist is a connector appliance that lets Intersight reach on-premises third-party targets (for example vCenter, Pure, NetApp); it does not itself provide workload right-sizing or cross-cloud placement analytics. Reference: <https://www.cisco.com/c/en/us/td/docs/unified_computing/Intersight/b_Cisco_Intersight_Appliance_Getting_Started_Guide/b_Cisco_Intersight_Appliance_Getting_Started_Guide_chapter_0111.html>
- **D.** IWO is a real-time decision engine that continuously analyzes workload consumption, infrastructure cost, and policy constraints across on-premises, hybrid, and public cloud environments to automatically scale and place workloads for performance and cost. Reference: <https://www.cisco.com/c/en/us/products/cloud-systems-management/intersight-workload-optimizer/index.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-640%20b65ba0f4%5D%20An%20operations%20team%20runs%20AI%20inference%20VMs%20on%20Cisco%20UCS%20X-Seri&exam=300-640&question=b65ba0f4>)

</details>

## <a id="q-99429786"></a>Question 7 · ID 99429786

*Domain: AI Infrastructure Components and Architecture*

During an AI training run, a slow FC-NVMe target causes credit starvation that begins propagating congestion across a Cisco MDS 9710 fabric. Which MDS feature automatically throttles the specific offending initiator by reacting to fabric notifications before the congestion spreads?

- **A.** Disabling BB\_Credits on the E-ports between directors
- **B.** Dynamic Ingress Rate Limiting (DIRL) driven by FPIN
- **C.** Priority-based Flow Control (PFC) on the MDS F-ports
- **D.** TCP window scaling adjustments on the initiator HBAs

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Disabling BB\_Credits would remove Fibre Channel flow control entirely and cause massive frame loss; it does not throttle a specific initiator and is never a Cisco best practice. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/mds9000/sw/9x/configuration/fundamentals/cisco-mds-9000-nx-os-fundamentals-configuration-guide-9x.html>
- **B.** DIRL on Cisco MDS NX-OS responds to Fabric Performance Impact Notifications (FPINs) and Port Monitor events by automatically rate-limiting the ingress port of the offending initiator, containing slow-drain congestion before it reaches other flows. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/mds9000/sw/9x/configuration/interfaces/cisco-mds-9000-nx-os-interfaces-configuration-guide-9x.html> Reference: <https://www.cisco.com/c/en/us/td/docs/switches/datacenter/sw/nx-os/qos/configuration/guide/b_Cisco_Nexus_9000_Series_NX-OS_Quality_of_Service_Configuration_Guide.html>
- **C.** PFC is an IEEE 802.1Qbb Ethernet/DCB mechanism used on Nexus switches for lossless RoCEv2; Fibre Channel is inherently lossless via BB\_Credits and does not run PFC on MDS 9000 F-ports.
- **D.** FC-NVMe runs over Fibre Channel, not TCP; there is no TCP window to adjust on FC HBAs, so this mechanism cannot mitigate FC credit starvation.

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-640%2099429786%5D%20During%20an%20AI%20training%20run%2C%20a%20slow%20FC-NVMe%20target%20causes%20cred&exam=300-640&question=99429786>)

</details>

## <a id="q-23d08e67"></a>Question 8 · ID 23d08e67

*Domain: AI Infrastructure Deployment and Data Management*

An engineer is tuning ECN/WRED thresholds on Cisco Nexus 9000 switches that carry RoCEv2 GPU collectives so that DCQCN reacts before PFC pauses are generated. Which statement best describes the recommended relationship between the ECN minimum threshold (Kmin) and the PFC xoff threshold?

- **A.** Kmin should be set well above the PFC xoff threshold so that PFC pauses drain the queue before any ECN marks are sent
- **B.** Kmin must be set lower than the PFC xoff threshold so ECN marks and CNPs slow the senders before buffers fill to the PFC trigger point
- **C.** Kmin and the PFC xoff threshold must be set to the exact same value so that ECN and PFC always trigger simultaneously on the same queue
- **D.** Kmin is irrelevant because the Nexus 9000 derives the ECN marking threshold automatically from the interface speed and buffer size

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Marking ECN after PFC fires inverts the DCQCN design: senders never reduce rate before the fabric pauses, so head-of-line blocking and victim flows dominate and AI training throughput collapses. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/nx-os/nexus9000/104x/configuration/qos/cisco-nexus-9000-nx-os-quality-of-service-configuration-guide-release-104x.html>
- **B.** Cisco AI validated designs and the DCQCN model require ECN to mark packets well before the buffer reaches the PFC xoff level, so sending rate is reduced via CNPs and PFC is used only as a last-resort backstop; setting Kmin below xoff preserves end-to-end congestion signalling. Reference: <https://www.cisco.com/c/dam/en/us/solutions/collateral/data-center/silicon-one/data-center-networking-blueprint-for-ai-ml-applications.pdf>
- **C.** Triggering PFC at the same instant as ECN marking provides no early-reaction window for DCQCN; RoCEv2 will frequently drive the lossless class into PAUSE, causing head-of-line blocking instead of the intended rate adjustment. Reference: <https://www.cisco.com/c/dam/en/us/solutions/collateral/data-center/silicon-one/data-center-networking-blueprint-for-ai-ml-applications.pdf>
- **D.** NX-OS requires explicit WRED/ECN thresholds (random-detect minimum-threshold / maximum-threshold with the 'ecn' keyword) in the queuing policy; the switch does not auto-calculate Kmin for RoCEv2 lossless classes. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/nx-os/nexus9000/104x/configuration/qos/cisco-nexus-9000-nx-os-quality-of-service-configuration-guide-release-104x.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-640%2023d08e67%5D%20An%20engineer%20is%20tuning%20ECN%2FWRED%20thresholds%20on%20Cisco%20Nexus%20900&exam=300-640&question=23d08e67>)

</details>

## <a id="q-26d59a09"></a>Question 9 · ID 26d59a09

*Domain: AI Infrastructure Deployment and Data Management*

An engineer is initializing the Cisco Intersight Terraform provider to onboard UCS X-Series nodes for an AI POD. Which two values must be supplied in the provider block to authenticate against the Intersight SaaS endpoint?

- **A.** API Key ID and the matching Secret Key (private key) file
- **B.** An OAuth2 bearer token issued by Cisco DNA Center
- **C.** A device claim code and the Intersight Assist FQDN
- **D.** Cisco.com CCO username and password used to log in to intersight.com

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** The CiscoDevNet/intersight Terraform provider authenticates each REST call using HTTP Signature with an API Key ID and the corresponding RSA or ECDSA Secret Key generated in Intersight under Settings &gt; API Keys; both fields (apikey and secretkey/secretkeyfile) are mandatory in the provider block. Reference: <https://registry.terraform.io/providers/CiscoDevNet/intersight/latest/docs>
- **B.** Cisco DNA Center is a campus controller and does not issue tokens that Intersight will accept; the Intersight provider does not use OAuth2 bearer tokens. Reference: <https://www.cisco.com/c/en/us/td/docs/cloud-systems-management/network-automation-and-management/dna-center/api/api.html>
- **C.** A claim code is used in the GUI to add a target/device to an Intersight account; it does not authenticate the Terraform provider, which signs API calls with an RSA key pair. Reference: <https://www.cisco.com/c/en/us/td/docs/unified_computing/Intersight/b_Intersight_Managed_Mode_Configuration_Guide/b_intersight_managed_mode_guide_chapter_010.html>
- **D.** Intersight does not accept Cisco.com username/password for API access; the Terraform provider expects an API Key ID and a private key file because the request body is signed and cannot be authenticated with interactive credentials. Reference: <https://developer.cisco.com/docs/intersight/authentication/>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-640%2026d59a09%5D%20An%20engineer%20is%20initializing%20the%20Cisco%20Intersight%20Terraform%20p&exam=300-640&question=26d59a09>)

</details>

## <a id="q-d0af4373"></a>Question 10 · ID d0af4373

*Domain: AI Infrastructure Deployment and Data Management*

After stretching an EPG called 'AI-Training-EPG' from Site-A to Site-B using a Cisco NDO schema template, an engineer logs into the Site-B APIC and finds an EPG with the same name that was never configured locally. Which statement correctly describes this object?

- **A.** A shadow EPG instantiated by NDO at Site-B to enforce the stretched policy locally
- **B.** An orphan object left over from a previous fabric that has no effect on traffic
- **C.** A rogue EPG that must be deleted before redeploying the template from NDO
- **D.** A local-only EPG that has no relationship to the NDO-managed stretched policy

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** When NDO deploys a stretched template, it creates shadow (remote) MOs such as EPGs, BDs, and VRFs in every associated APIC so that the local fabric can program contracts, class IDs, and VNIs; the object at Site-B is a shadow EPG and must not be edited locally. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/whitepapers/cisco-multi-site-deployment-guide-for-aci-fabrics.html>
- **B.** Shadow objects do affect traffic: the remote APIC uses them to allocate a class ID and to program the contract rules for endpoints arriving from the stretched EPG, so they are not orphans. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/whitepapers/cisco-multi-site-deployment-guide-for-aci-fabrics.html>
- **C.** Shadow objects are intentionally created by NDO and are required for intersite policy enforcement; deleting them locally breaks the stretched template and triggers NDO to recreate them on the next deploy. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/ndo/4x/configuration/cisco-nexus-dashboard-orchestrator-configuration-guide-aci-421.html>
- **D.** Local-only EPGs are configured directly on the APIC and appear as user-created; shadow EPGs are flagged as managed by NDO and cannot be modified in the local APIC GUI, so the two are clearly distinguishable. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/ndo/4x/configuration/cisco-nexus-dashboard-orchestrator-configuration-guide-aci-421.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-640%20d0af4373%5D%20After%20stretching%20an%20EPG%20called%20'AI-Training-EPG'%20from%20Site-A&exam=300-640&question=d0af4373>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Cisco. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← Cisco exams](../README.md) · [All exams](../../README.md)
