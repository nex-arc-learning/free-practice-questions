[← Cisco exams](../README.md) · [All exams](../../README.md)

# Cisco 300-610: DCID – Data Center Design — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [10 more free questions and the full practice exam](<https://nex-arc-learning.com/cisco/300-610>)

## <a id="q-3250845c"></a>Question 1 · ID 3250845c

*Domain: Automation Design*

After an NX-OS upgrade window on a VXLAN EVPN fabric, an operations team must compare the assurance state of the fabric immediately before and immediately after the change to confirm no new anomalies were introduced. Which Nexus Dashboard Insights capability natively delivers this post-change comparison?

- **A.** Pre-Change Analysis run a second time against the post-change fabric
- **B.** Conformance Report based on hardware end-of-life data
- **C.** Flow Telemetry path summary for a single endpoint group
- **D.** Delta Analysis between two snapshots (epochs) of the fabric

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Pre-Change Analysis simulates a proposed configuration on top of the current live snapshot; it does not compare two historical epochs and therefore cannot be used to confirm what actually changed after the maintenance window. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/ndi/6x/user-guide/cisco-ndi-user-guide-release-651/ndi-analyze-651/ndi-pre-change-analysis-651.html>
- **B.** Conformance reports list hardware/software lifecycle status (EoL, EoS, field notices) for inventory planning; they do not compare anomaly state before and after a change. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/ndi/6x/user-guide/cisco-ndi-user-guide-release-651/ndi-analyze-651/ndi-conformance-reports-651.html>
- **C.** Flow Telemetry shows per-flow path, latency, and drops for traffic between endpoints; it is useful for data-plane troubleshooting but it is not the mechanism for comparing fabric assurance state across two points in time.
- **D.** NDI Delta Analysis lets the operator pick two epochs (snapshots), typically one captured before the change and one after, and produces a structured report of added, removed, and changed anomalies, policy objects, and endpoint state, which is the supported way to validate a completed change. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/ndi/6x/user-guide/cisco-ndi-user-guide-release-651/ndi-analyze-651/ndi-delta-analysis-651.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-610%203250845c%5D%20After%20an%20NX-OS%20upgrade%20window%20on%20a%20VXLAN%20EVPN%20fabric%2C%20an%20ope&exam=300-610&question=3250845c>)

</details>

## <a id="q-abf1f2fc"></a>Question 2 · ID abf1f2fc

*Domain: Compute Design*

A network engineer is reviewing spanning-tree behavior on a Cisco UCS Fabric Interconnect that is integrated with vCenter for VM-FEX. The engineer must explain how Vethernet interfaces representing VM vNICs participate in STP and how BPDUs from a misconfigured guest are handled. Which statement correctly describes the design?

- **A.** Vethernet interfaces tunnel BPDUs transparently across the UCS fabric using L2PT so guest virtual switches can build a single STP domain with the upstream Nexus
- **B.** Vethernet interfaces run Rapid PVST+ by default and forward BPDUs from the VM into the fabric so the upstream Nexus root bridge can compute a loop-free topology
- **C.** Vethernet interfaces participate in MST instance 0 and rely on BPDU guard to err-disable any Vethernet that receives a BPDU from a guest
- **D.** Vethernet interfaces do not participate in STP; the Fabric Interconnect, operating in end-host mode, drops BPDUs received on Vethernets and prevents Layer 2 loops through pinning rather than STP

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** UCS does not provide L2 protocol tunneling for guest STP; this would defeat end-host mode and create the very loop conditions that pinning is designed to avoid.
- **B.** The FI in end-host mode does not run or forward STP toward VMs; running PVST+ on Vethernets is not the UCS forwarding model and would expose the fabric to guest-originated topology changes. Reference: <https://www.cisco.com/c/en/us/td/docs/unified_computing/Intersight/b_Intersight_Managed_Mode_Configuration_Guide/b_intersight_managed_mode_guide_chapter_010.html>
- **C.** UCS Vethernets do not participate in MST, and BPDU guard is not the mechanism used; BPDUs received on a Vethernet are silently discarded by the FI rather than triggering err-disable. Reference: <https://www.cisco.com/c/en/us/td/docs/unified_computing/ucs/ucs-manager/GUI-User-Guides/Network-Mgmt/4-3/b_UCSM_Network_Mgmt_Guide_4_3/b_UCSM_Network_Mgmt_Guide_chapter_01010.html>
- **D.** UCS FIs operate in Ethernet end-host mode by default and do not run STP toward servers or upstream; Vethernet interfaces are treated as host-facing edge ports that drop received BPDUs, while loop prevention upstream is provided by deterministic pinning of vNICs to uplinks. Reference: <https://www.cisco.com/c/en/us/td/docs/unified_computing/Intersight/b_Intersight_Managed_Mode_Configuration_Guide/m_server_profiles.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-610%20abf1f2fc%5D%20A%20network%20engineer%20is%20reviewing%20spanning-tree%20behavior%20on%20a%20&exam=300-610&question=abf1f2fc>)

</details>

## <a id="q-c0036f6c"></a>Question 3 · ID c0036f6c

*Domain: Storage Network Design*

During a Cisco MDS 9000 design review for an NVMe-oF fabric, a storage architect must document the default DWRR scheduler weights applied to the high, medium, and low data-traffic queues on a congested egress E-port if no operator changes are made. Which set of weight values represents the platform defaults?

- **A.** high 60, medium 30, low 10
- **B.** high 70, medium 20, low 10
- **C.** high 40, medium 40, low 20
- **D.** high 50, medium 30, low 20

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** These weights satisfy the decreasing-order constraint but are not the documented platform default; the MDS DWRR scheduler ships with 50/30/20. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/mds9000/sw/9x/command/cisco-mds-9000-nx-os-command-reference-guide-9x/q_commands.html>
- **B.** Although 70:20:10 is a valid administrator-configurable ratio that maintains decreasing order, it is not the factory default for the DWRR weights on MDS 9000 platforms. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/mds9000/sw/9x/configuration/qos/cisco-mds-9000-nx-os-qos-configuration-guide-9x/configuring_qos.html>
- **C.** Equal weighting of the high and medium queues violates the MDS rule that DWRR weights must be in strictly decreasing order from high to low and is not the default configuration. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/mds9000/sw/9x/configuration/qos/cisco-mds-9000-nx-os-qos-configuration-guide-9x/configuring_qos.html>
- **D.** On Cisco MDS 9000 switches, the DWRR data-traffic scheduler defaults to weights of 50 for the high queue, 30 for the medium queue, and 20 for the low queue, which preserves the mandated decreasing-order rule. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/mds9000/sw/9x/configuration/qos/cisco-mds-9000-nx-os-qos-configuration-guide-9x/configuring_qos.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-610%20c0036f6c%5D%20During%20a%20Cisco%20MDS%209000%20design%20review%20for%20an%20NVMe-oF%20fabric%2C&exam=300-610&question=c0036f6c>)

</details>

## <a id="q-a02a87a6"></a>Question 4 · ID a02a87a6

*Domain: Storage Network Design*

A storage architect must interconnect two Cisco MDS 9000 SAN fabrics located in geographically separated data centers to enable synchronous array-based replication of Fibre Channel block traffic. Only an existing routed IP WAN is available between the sites; dark fiber and DWDM are not options. Which MDS DCI technology meets the requirement?

- **A.** native FC ISL extension using long-distance buffer-to-buffer credits
- **B.** FCoE Inter-Switch Link over the routed IP WAN
- **C.** FCIP tunneling between MDS 9000 IP Storage Services modules
- **D.** VXLAN EVPN overlay between the two MDS fabrics

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Long-distance B2B credit tuning on a native FC ISL still requires a Layer 1 wavelength or dark fiber between sites; it cannot run across a routed IP WAN. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/mds9000/sw/9x/configuration/interfaces/cisco-mds-9000-nx-os-interfaces-configuration-guide-9x/configuring_npv.html>
- **B.** FCoE requires a Layer 2 lossless Ethernet path with PFC and does not route across an IP WAN; the MDS 9000 also does not provide FCoE ISLs for site-to-site DCI.
- **C.** FCIP encapsulates Fibre Channel frames in TCP/IP so a routed IP WAN can transparently extend an FC fabric or carry replication traffic between two MDS 9000 fabrics; it is the supported MDS DCI for IP-only interconnects. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/mds9000/sw/9x/configuration/fabric/cisco-mds-9000-nx-os-fabric-configuration-guide-9x/configuring_and_managing_zones.html>
- **D.** VXLAN EVPN is an Ethernet/IP overlay for Nexus 9000 data-center fabrics; the MDS 9000 platform does not act as a VXLAN tunnel endpoint and VXLAN does not carry native FC frames. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/mds9000/sw/9x/configuration/interfaces/cisco-mds-9000-nx-os-interfaces-configuration-guide-9x/configuring_fibre_channel_interfaces.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-610%20a02a87a6%5D%20A%20storage%20architect%20must%20interconnect%20two%20Cisco%20MDS%209000%20SAN&exam=300-610&question=a02a87a6>)

</details>

## <a id="q-6c7f988b"></a>Question 5 · ID 6c7f988b

*Domain: Network Design*

A tenant in a Cisco Nexus 9000 VXLAN BGP EVPN fabric must support IP multicast between sources and receivers that reside in different subnets of the same VRF, while keeping the underlay multicast (or unicast ingress replication) independent of tenant multicast state. Which feature meets this requirement?

- **A.** Tenant Routed Multicast (TRM) with MVPN-style signaling in BGP EVPN
- **B.** PIM Bidir in the underlay only, with no overlay multicast signaling
- **C.** IGMP snooping enabled per L2 VNI on each leaf switch
- **D.** ARP suppression with EVPN Route Type 2 host learning

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** TRM extends BGP EVPN with MVPN-style route types so that tenant (S,G)/(\*,G) multicast state is signaled in the overlay and routed inside the tenant VRF using the L3 VNI, while the underlay handles only VTEP-to-VTEP multicast (or ingress replication) independently.
- **B.** Underlay PIM Bidir builds the VTEP-to-VTEP transport tree for BUM traffic but provides no tenant Layer 3 multicast routing between subnets inside a VRF. Reference: <https://www.rfc-editor.org/rfc/rfc5015>
- **C.** IGMP snooping only prunes multicast within a single VLAN/L2 VNI and cannot route multicast between different subnets of the same tenant VRF. Reference: <https://www.rfc-editor.org/rfc/rfc4541>
- **D.** ARP suppression reduces unicast ARP flooding using control-plane MAC/IP learning; it has no relation to Layer 3 multicast forwarding inside a tenant VRF. Reference: <https://www.cisco.com/c/en/us/td/docs/switches/datacenter/nexus9000/sw/93x/vxlan/configuration/guide/b-cisco-nexus-9000-series-nx-os-vxlan-configuration-guide-93x/b-cisco-nexus-9000-series-nx-os-vxlan-configuration-guide-93x_chapter_0100010.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-610%206c7f988b%5D%20A%20tenant%20in%20a%20Cisco%20Nexus%209000%20VXLAN%20BGP%20EVPN%20fabric%20must%20su&exam=300-610&question=6c7f988b>)

</details>

## <a id="q-f3377110"></a>Question 6 · ID f3377110

*Domain: Compute Design*

An ACI administrator is creating an Attachable Access Entity Profile (AAEP) for a set of leaf ports that will host servers running the Cisco AVS or ACI Virtual Edge agent. The agent must reach APIC over the fabric infrastructure VLAN to receive OpFlex policy. Which AAEP option must be enabled?

- **A.** Reverse Filter Ports on the AAEP
- **B.** Promiscuous Mode on the associated VMM domain
- **C.** CDP enabled in the interface policy group
- **D.** Enable Infrastructure VLAN

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** 'Reverse Filter Ports' is not an AAEP option; reverse filtering is a contract subject setting and has no effect on infra VLAN delivery to a host.
- **B.** Promiscuous mode is a vSwitch port-group security setting used for certain L4-L7 service insertions; it does not extend the infra VLAN to a host. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/whitepapers/cisco-application-centric-infrastructure-design-guide.html>
- **C.** CDP is a neighbor-discovery protocol used for topology and VMM host discovery; it does not trunk the infrastructure VLAN to the attached host. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/whitepapers/cisco-multi-site-deployment-guide-for-aci-fabrics.html>
- **D.** Selecting 'Enable Infrastructure VLAN' on the AAEP causes the leaf ports associated with that AAEP to trunk the infra VLAN to the attached host, so the OpFlex agent (AVS, ACI Virtual Edge, or OpenStack OpFlex agent) can register with APIC and receive policy. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/aci/apic/6x/basic-configuration/cisco-apic-basic-configuration-guide-60x/provisioning-core-aci-fabric-services-60x.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-610%20f3377110%5D%20An%20ACI%20administrator%20is%20creating%20an%20Attachable%20Access%20Entity&exam=300-610&question=f3377110>)

</details>

## <a id="q-4c610365"></a>Question 7 · ID 4c610365

*Domain: Network Design*

An architect is designing storage connectivity for an AI training cluster where GPU servers must ingest large datasets from an all-flash array with the lowest possible latency, kernel bypass, and parallel queue semantics over the existing Cisco MDS 9000 Fibre Channel fabric. Which transport protocol best meets these requirements?

- **A.** SCSI FCP (traditional Fibre Channel block I/O)
- **B.** NFSv3 over UDP from a NAS gateway
- **C.** FC-NVMe (NVMe over Fibre Channel)
- **D.** iSCSI over the IP management network

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** FCP carries SCSI commands over FC with a single command queue per LUN and higher per-I/O overhead than NVMe; it works on MDS but does not deliver the kernel-bypass, multi-queue parallelism that NVMe-oF provides for AI workloads. Reference: <https://www.cisco.com/c/en/us/products/collateral/servers-unified-computing/ucs-c-series-rack-servers/solution-overview-c22-740196.html>
- **B.** NFSv3/UDP is a file-level protocol that runs over Ethernet, not the MDS 9000 FC fabric, and does not provide NVMe semantics or the deterministic low latency required for parallel GPU dataset reads.
- **C.** FC-NVMe maps the NVMe command set onto FC-4 frames, preserving NVMe's 64K parallel queues and kernel-bypass semantics while reusing the existing MDS 9000 lossless Fibre Channel fabric, delivering significantly lower latency than SCSI-based FCP for AI dataset ingest. Reference: <https://www.cisco.com/c/dam/en/us/products/collateral/servers-unified-computing/nvme-and-nvme-over-fibre-channel.pdf>
- **D.** iSCSI runs a full TCP stack in the host kernel, lacks RDMA and NVMe parallel-queue semantics, and would not use the MDS 9000 FC fabric at all, so it cannot meet the low-latency, kernel-bypass requirement for AI dataset ingest. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/mds9000/sw/9x/configuration/fundamentals/cisco-mds-9000-nx-os-fundamentals-configuration-guide-9x.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-610%204c610365%5D%20An%20architect%20is%20designing%20storage%20connectivity%20for%20an%20AI%20tra&exam=300-610&question=4c610365>)

</details>

## <a id="q-799b5dfd"></a>Question 8 · ID 799b5dfd

*Domain: Compute Design*

A team is connecting eight 25G SFP28 GPU storage NICs in the same rack to a Cisco Nexus 93180YC-FX3 leaf positioned at the top of the rack, with cable runs under 3 meters. The design prioritizes the lowest possible cost and power consumption per port while meeting 25GBASE-CR signal integrity. Which intra-rack cabling option best meets the requirement?

- **A.** 25G SFP28 Long Reach optics (SFP-25G-LR-S) on single-mode fiber
- **B.** 100G QSFP28-to-4x25G SFP28 Active Optical Cable (AOC) breakout
- **C.** 25G SFP28 passive Direct Attach Copper (DAC) Twinax cables
- **D.** 25G SFP28 Short Reach optics (SFP-25G-SR-S) on OM4 multimode fiber

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** LR optics are designed for 10 km single-mode reach and are the most expensive and highest-power 25G option; deploying them inside a rack wastes both budget and power. Reference: <https://www.cisco.com/c/en/us/products/collateral/interfaces-modules/transceiver-modules/datasheet-c78-736950.html>
- **B.** An active optical breakout assembly is intended to fan out a 100G QSFP28 port to four 25G hosts; it requires a 100G parent port and is more costly and higher-power than passive DAC for individual 25G server links.
- **C.** 25G SFP28 passive DAC twinax assemblies are specified for 25GBASE-CR up to \~3 m, consume essentially zero optical power, and cost a fraction of optical transceivers, making them the standard intra-rack choice for short ToR-to-server runs. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/whitepapers/roce-storage-implementation-over-nxos-vxlan-fabrics.html>
- **D.** SR optics support 70-100 m over multimode fiber and add transceiver cost plus per-port optical power consumption; using them for sub-3 m intra-rack runs is supported but does not meet the lowest-cost/lowest-power objective. Reference: <https://www.cisco.com/c/en/us/products/collateral/interfaces-modules/transceiver-modules/datasheet-c78-736950.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-610%20799b5dfd%5D%20A%20team%20is%20connecting%20eight%2025G%20SFP28%20GPU%20storage%20NICs%20in%20the&exam=300-610&question=799b5dfd>)

</details>

## <a id="q-66ac09ac"></a>Question 9 · ID 66ac09ac

*Domain: Automation Design*

An NDO administrator is about to push a large change set to two ACI fabrics that includes new EPGs, contract updates, and a modified BD subnet. Before committing, the administrator must review the exact APIC objects that will be created, modified, or deleted in each site so that a peer reviewer can approve the change. Which Cisco Nexus Dashboard Orchestrator feature provides this pre-deployment visibility?

- **A.** the Nexus Dashboard Insights Compliance dashboard
- **B.** the APIC Config Zones feature on each site
- **C.** exporting the schema to JSON and diffing it against the running configuration
- **D.** the template Deployment Plan preview

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Nexus Dashboard Insights Compliance audits a running fabric against rules after deployment; it does not preview pending NDO template changes before they are pushed to APIC. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/whitepapers/cisco-multi-site-deployment-guide-for-aci-fabrics.html>
- **B.** APIC Config Zones controls which leaf switches receive pushed policy changes within a single fabric; it is local to each APIC and is not the cross-site change-preview mechanism in NDO. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/aci/apic/6x/basic-configuration/cisco-apic-basic-configuration-guide-60x/provisioning-core-aci-fabric-services-60x.html>
- **C.** Exporting schema JSON shows the intended NDO model but does not render the APIC-side adds/modifies/deletes per site that the Deployment Plan generates, so it cannot serve as the official change-review artifact.
- **D.** When an NDO template is deployed, the Deployment Plan view shows the per-site list of APIC MOs that will be added, modified, or removed, allowing operators to review and obtain peer approval before pushing the change to the fabrics. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/whitepapers/cisco-application-centric-infrastructure-design-guide.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-610%2066ac09ac%5D%20An%20NDO%20administrator%20is%20about%20to%20push%20a%20large%20change%20set%20to%20&exam=300-610&question=66ac09ac>)

</details>

## <a id="q-8089e04e"></a>Question 10 · ID 8089e04e

*Domain: Network Design*

An ACI tenant must allow several AI inference EPGs to communicate freely while still applying a single deny rule for an administrative protocol between all of them, without provisioning a full mesh of contracts. Which ACI construct provides this any-to-any policy enforcement most efficiently?

- **A.** a vzAny contract applied to the VRF
- **B.** a preferred-group membership for every EPG in the VRF
- **C.** a taboo contract attached to each individual EPG
- **D.** an unenforced VRF with EPG-level contracts

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** vzAny represents all EPGs in a VRF as a single object; a contract attached to vzAny is enforced once between any pair of EPGs in that VRF, eliminating N\*(N-1) contracts while still allowing specific filters such as a protocol deny. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/aci/apic/6x/basic-configuration/cisco-apic-basic-configuration-guide-60x/provisioning-core-aci-fabric-services-60x.html>
- **B.** Preferred Group lets EPGs in the group communicate without contracts, but it cannot apply a specific filter such as a protocol deny across those EPGs; it is permit-all between members. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/aci/apic/6x/security-configuration/cisco-apic-security-configuration-guide-61x/endpoint-security-groups-61x.html>
- **C.** Taboo contracts must still be associated to each EPG pair and scale poorly; vzAny achieves the same outcome with a single attachment point and is the Cisco-recommended approach. Reference: <https://www.cisco.com/c/en/us/td/docs/switches/datacenter/aci/apic/sw/kb/b_KB_Use_vzAny_to_AutomaticallyApplyCommunicationRules_toEPGs.html>
- **D.** Setting the VRF to unenforced disables all contract enforcement in the VRF, so the required protocol deny cannot be applied.

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-610%208089e04e%5D%20An%20ACI%20tenant%20must%20allow%20several%20AI%20inference%20EPGs%20to%20commun&exam=300-610&question=8089e04e>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Cisco. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← Cisco exams](../README.md) · [All exams](../../README.md)
