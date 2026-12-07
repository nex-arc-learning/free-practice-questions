[← Cisco exams](../README.md) · [All exams](../../README.md)

# Cisco 300-620: DCACI – ACI Implementation — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [10 more free questions and the full practice exam](<https://nex-arc-learning.com/cisco/300-620>)

## <a id="q-bf6a7c27"></a>Question 1 · ID bf6a7c27

*Domain: ACI Management*

During a staged Multi-Pod upgrade, an engineer must upgrade APIC controllers that are distributed across two pods. What is the recommended approach to preserve cluster availability and policy distribution during the APIC upgrade?

- **A.** Decommission the APICs in one pod, upgrade just the remaining controllers, and re-commission the decommissioned APICs post-upgrade.
- **B.** Trigger the APIC cluster upgrade as a single operation; APIC upgrades the controllers sequentially while maintaining quorum across the pods.
- **C.** Manually power off the APICs in Pod2, upgrade the APICs in Pod1 first, then power on and upgrade Pod2's APICs.
- **D.** Upgrade each APIC independently from the CLI of each controller at the same time to reduce the total change window.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Decommissioning APICs to upgrade them is disruptive to cluster sharding and is not part of the supported upgrade workflow. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/aci/apic/6x/system-management/cisco-apic-system-management-configuration-guide-60x/m-cluster-management.html>
- **B.** A Multi-Pod APIC cluster is upgraded as one logical cluster: APIC serializes the controller reloads, keeping quorum so policy distribution continues across pods during the upgrade. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/aci/apic/6x/upgrade/cisco-apic-installation-upgrade-downgrade-guide/m-upgrading-the-cisco-aci-fabric.html>
- **C.** Powering off APICs in one pod collapses cluster quorum and can move shards into read-only mode, which the automated cluster upgrade avoids. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/aci/apic/6x/system-management/cisco-apic-system-management-configuration-guide-60x/m-cluster-management.html>
- **D.** Concurrent independent upgrades of all APICs break cluster quorum and the fabric loses the policy-distribution control plane until the cluster reconverges. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/aci/apic/6x/upgrade/cisco-apic-installation-upgrade-downgrade-guide/m-upgrading-the-cisco-aci-fabric.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-620%20bf6a7c27%5D%20During%20a%20staged%20Multi-Pod%20upgrade%2C%20an%20engineer%20must%20upgrade%20&exam=300-620&question=bf6a7c27>)

</details>

## <a id="q-d22c0748"></a>Question 2 · ID d22c0748

*Domain: ACI Management*

An engineer must grant a new local APIC user full administrative control over Tenant-HR only, while preventing any visibility into other tenants or fabric infrastructure. Which configuration correctly enforces this tenant-scoped access?

- **A.** Assign the user the fabric-admin role in a custom security domain mapped to Tenant-HR
- **B.** Assign the user the tenant-ext-admin role in the common security domain
- **C.** Assign the user the admin role in the built-in all security domain and rely on contracts to block cross-tenant visibility
- **D.** Create a security domain associated with Tenant-HR, then assign the user the tenant-admin role with Write privilege in that security domain

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** fabric-admin provides privileges over fabric infrastructure objects such as pod and access policies, not tenant-level application policy; it is the wrong role for administering a tenant. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/aci/apic/6x/security-configuration/cisco-apic-security-configuration-guide-60x.html>
- **B.** tenant-ext-admin is scoped to external network connectivity objects and the common domain is pre-defined for shared objects, so this neither delivers full tenant administration nor isolates access to Tenant-HR. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/aci/apic/6x/security-configuration/cisco-apic-security-configuration-guide-60x.html>
- **C.** The admin role in the all domain grants full read/write access to every managed object in the MIT, which defeats the tenant-scoping requirement; contracts control traffic, not administrative visibility. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/aci/apic/6x/security-configuration/cisco-apic-security-configuration-guide-60x.html>
- **D.** A security domain is a logical grouping of managed objects; associating it with Tenant-HR and binding the tenant-admin role with Write privilege to that domain limits the user's full administrative control to that tenant only. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/aci/apic/6x/security-configuration/cisco-apic-security-configuration-guide-60x.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-620%20d22c0748%5D%20An%20engineer%20must%20grant%20a%20new%20local%20APIC%20user%20full%20administra&exam=300-620&question=d22c0748>)

</details>

## <a id="q-32dab97c"></a>Question 3 · ID 32dab97c

*Domain: External Network Connectivity*

An engineer must allow a leaf port to host two EPGs simultaneously: one that delivers untagged traffic to a PXE-booting bare-metal server, and another that delivers 802.1Q-tagged VLAN 30 traffic for production. Which combination of Port Encap modes must be configured on the two static path bindings to the same interface?

- **A.** Access (Untagged) for the PXE EPG and Trunk for the production EPG
- **B.** Access (Untagged) for the PXE EPG and Access (802.1P) for the production EPG
- **C.** Trunk for the PXE EPG and Trunk for the production EPG
- **D.** Access (802.1P) for the PXE EPG and Trunk for the production EPG

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Access (Untagged) cannot coexist with any other EPG binding on the same interface; APIC rejects the second binding because Access (Untagged) consumes the port exclusively for that EPG. Reference: <https://www.cisco.com/c/en/us/td/docs/switches/datacenter/aci/apic/sw/kb/b_KB_Cisco_ACI_EPG_Static_Binding.html>
- **B.** Access (802.1P) transmits only priority-tagged frames with no VLAN ID, so it cannot carry the VLAN 30 encapsulation required for the production EPG. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/aci/apic/6x/l2-configuration/cisco-apic-layer-2-networking-configuration-guide-60x.html>
- **C.** Trunk mode forces 802.1Q-tagged frames to be sent toward the server, which a PXE firmware expecting untagged traffic cannot process during the boot sequence. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/aci/apic/6x/l2-configuration/cisco-apic-layer-2-networking-configuration-guide-60x.html>
- **D.** When multiple EPGs share a leaf port, only one of them can send frames with no 802.1Q tag; that EPG must use Access (802.1P), which transmits frames with a priority tag but no VLAN ID, while additional EPGs on the same port must use Trunk encapsulation. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/aci/apic/6x/l2-configuration/cisco-apic-layer-2-networking-configuration-guide-60x.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-620%2032dab97c%5D%20An%20engineer%20must%20allow%20a%20leaf%20port%20to%20host%20two%20EPGs%20simultan&exam=300-620&question=32dab97c>)

</details>

## <a id="q-691a53a9"></a>Question 4 · ID 691a53a9

*Domain: External Network Connectivity*

An engineer configures an OSPF L3Out with a routed sub-interface on a border leaf. Which additional parameter must be specified on the logical interface profile for the sub-interface to come up?

- **A.** A secondary IP address on the sub-interface
- **B.** An encap VLAN used to tag traffic on the sub-interface
- **C.** An external EPG subnet scope set to Shared Route Control
- **D.** A bridge domain reference for the sub-interface

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** A secondary IP is optional for redundancy scenarios; it is not required to bring up a routed sub-interface for OSPF. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/aci/apic/all/l3-configuration/cisco-apic-layer-3-networking-configuration-guide.html>
- **B.** Routed sub-interfaces on an ACI L3Out are 802.1Q-tagged; the logical interface profile must include an encap VLAN so that the sub-interface can tag egress and match ingress frames on the physical parent port. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/aci/apic/all/l3-configuration/cisco-apic-layer-3-networking-configuration-guide.html>
- **C.** External EPG subnet scopes control route leaking and classification but do not affect whether the sub-interface physically comes up. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/aci/apic/all/l3-configuration/cisco-apic-layer-3-networking-configuration-guide.html>
- **D.** Bridge domains are internal L2 constructs for EPGs and are not referenced by routed sub-interfaces on an L3Out. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/aci/apic/all/l3-configuration/cisco-apic-layer-3-networking-configuration-guide.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-620%20691a53a9%5D%20An%20engineer%20configures%20an%20OSPF%20L3Out%20with%20a%20routed%20sub-inter&exam=300-620&question=691a53a9>)

</details>

## <a id="q-886a8c2e"></a>Question 5 · ID 886a8c2e

*Domain: ACI Anywhere*

An engineer is planning the TEP addressing for a new Remote Leaf pair that will be anchored to Pod1 in an existing ACI fabric. What addressing requirement applies to the Remote Leaf TEP pool?

- **A.** It must be carved from the same TEP pool as the anchor pod so that the spines can reuse their existing loopback range
- **B.** It must be a routable subnet that does not overlap with the internal TEP pool of any existing pod in the fabric
- **C.** It must be a non-routable /30 subnet shared with the IPN point-to-point links used by the spines
- **D.** It must be taken from the Multi-Site dataplane TEP pool defined in the Nexus Dashboard Orchestrator

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Remote leaves must use a separate TEP pool from the anchor pod; reusing the anchor-pod TEP range would create addressing conflicts once the remote TEPs are routed across the IPN. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/aci/apic/6x/getting-started/cisco-apic-getting-started-guide-60x/m_provisioning_60x.html>
- **B.** Each remote leaf location uses its own dedicated, routable TEP subnet configured under the fabric external connectivity/remote pool policy; this subnet must be unique and must not overlap with any existing pod's internal TEP pool so that traffic can be routed across the IPN. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/aci/apic/6x/getting-started/cisco-apic-getting-started-guide-60x/m_provisioning_60x.html>
- **C.** The remote TEP pool is a routable subnet (typically /24) dedicated to loopback TEPs, not a /30 reused from IPN point-to-point links. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/aci/apic/6x/getting-started/cisco-apic-getting-started-guide-60x/m_provisioning_60x.html>
- **D.** The MSO/NDO dataplane TEP is used for Multi-Site intersite VXLAN encapsulation, not for Remote Leaf TEP addressing, which is configured locally in APIC. Reference: <https://www.cisco.com/c/en/us/td/docs/switches/datacenter/aci/apic/sw/kb/Cisco-ACI-Remote-Leaf-Architecture-White-Paper.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-620%20886a8c2e%5D%20An%20engineer%20is%20planning%20the%20TEP%20addressing%20for%20a%20new%20Remote%20&exam=300-620&question=886a8c2e>)

</details>

## <a id="q-db45d0a6"></a>Question 6 · ID db45d0a6

*Domain: ACI Packet Forwarding*

An ACI tenant has a bridge domain subnet 10.10.10.1/24 that must be announced to an external OSPF neighbor through an L3Out in the same VRF. Which subnet scope must be set on the BD subnet?

- **A.** Advertised Externally
- **B.** No Default SVI Gateway
- **C.** Private to VRF
- **D.** Shared Between VRFs

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** The Advertised Externally (public) scope marks the BD subnet as eligible for redistribution into an L3Out protocol such as OSPF, BGP, or EIGRP; without it the prefix remains internal to the fabric. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/aci/apic/6x/l3-configuration/cisco-apic-layer-3-networking-configuration-guide-60x.html>
- **B.** No Default SVI Gateway removes the subnet's role as a host gateway and has no effect on external route advertisement. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/aci/apic/6x/l3-configuration/cisco-apic-layer-3-networking-configuration-guide-60x.html>
- **C.** Private to VRF keeps the subnet reachable only inside the VRF and explicitly prevents it from being advertised out of any L3Out. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/aci/apic/6x/l3-configuration/cisco-apic-layer-3-networking-configuration-guide-60x.html>
- **D.** Shared Between VRFs leaks the route between VRFs inside the fabric; it does not, by itself, cause the subnet to be announced out of an L3Out to an external neighbor. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/aci/apic/6x/l3-configuration/cisco-apic-layer-3-networking-configuration-guide-60x.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-620%20db45d0a6%5D%20An%20ACI%20tenant%20has%20a%20bridge%20domain%20subnet%2010.10.10.1%2F24%20that%20&exam=300-620&question=db45d0a6>)

</details>

## <a id="q-42cf1dbd"></a>Question 7 · ID 42cf1dbd

*Domain: ACI Fabric Infrastructure*

An ACI administrator correlates a fabric policy deployment failure with an administrator action by cross-referencing the APIC Event Manager records. Which combination of record types provides both the user who triggered the change and the resulting system-generated notification?

- **A.** Audit logs for the user action and events for the resulting state transition
- **B.** Faults for the user action and audit logs for the resulting state transition
- **C.** Health scores for the user action and audit logs for the resulting state transition
- **D.** Session logs for the user action and faults for the resulting state transition

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Audit logs identify the user and changed DN at a specific timestamp, while events record the system's reaction to that change (policy deploy, link transition), so correlating them provides the full cause-and-effect trail. Reference: <https://www.cisco.com/c/en/us/td/docs/switches/datacenter/aci/apic/sw/all/system-management/cisco-apic-system-management-configuration-guide.html>
- **B.** Faults never record who made a change, and audit logs are the source of user attribution rather than the resulting system transition, so this mapping is reversed. Reference: <https://www.cisco.com/c/en/us/td/docs/switches/datacenter/aci/apic/sw/all/faults-events-system-messages/cisco-apic-faults-events-system-messages-management-guide.html>
- **C.** Health scores are aggregated scoring values and do not track user actions; audit logs track the user, not the system's resulting transition. Reference: <https://www.cisco.com/c/en/us/td/docs/switches/datacenter/aci/apic/sw/all/system-management/cisco-apic-system-management-configuration-guide.html>
- **D.** Session logs only show login and logout activity and do not record the actual configuration change, so correlation would be incomplete. Reference: <https://www.cisco.com/c/en/us/td/docs/switches/datacenter/aci/apic/sw/all/system-management/cisco-apic-system-management-configuration-guide.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-620%2042cf1dbd%5D%20An%20ACI%20administrator%20correlates%20a%20fabric%20policy%20deployment%20f&exam=300-620&question=42cf1dbd>)

</details>

## <a id="q-adb07465"></a>Question 8 · ID adb07465

*Domain: ACI Fabric Infrastructure*

An ACI administrator has created a Syslog Monitoring Destination Group pointing to an external collector, but no messages are received. Which additional construct must be configured under a Monitoring Policy and linked to the destination group so that APIC begins forwarding messages?

- **A.** Export policy
- **B.** Syslog source
- **C.** Callhome source
- **D.** SNMP trap source

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Export policies are used for configuration snapshot import/export and tech-support bundles; they do not drive syslog message generation. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/aci/apic/all/apic-system-management-configuration/cisco-apic-system-management-configuration-guide/m-configuration-file-encryption.html>
- **B.** A Syslog source configured under a Monitoring Policy selects which categories (Audit Logs, Events, Faults, Session Logs) and severities are exported and binds that selection to the destination group; without it no messages are sent. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/aci/apic/all/apic-system-management-configuration/cisco-apic-system-management-configuration-guide/m-syslog.html>
- **C.** A Callhome source sends events to Cisco Smart Call Home via e-mail or HTTP, not to a generic syslog collector, so it will not populate a syslog destination group. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/aci/apic/all/apic-system-management-configuration/cisco-apic-system-management-configuration-guide/m-callhome.html>
- **D.** An SNMP trap source forwards traps to SNMP trap receivers and has no effect on syslog message generation to a syslog destination. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/aci/apic/all/apic-basic-configuration/cisco-apic-basic-configuration-guide/m-snmp.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-620%20adb07465%5D%20An%20ACI%20administrator%20has%20created%20a%20Syslog%20Monitoring%20Destina&exam=300-620&question=adb07465>)

</details>

## <a id="q-2a168058"></a>Question 9 · ID 2a168058

*Domain: Integrations*

Two active/active firewalls are configured as PBR destinations under the same L4-L7 Policy-Based Redirect policy. The firewalls are stateful, so the return traffic for a TCP flow must traverse the same firewall that processed the forward direction. Which ACI capability guarantees this forwarding behavior?

- **A.** Placing both firewalls in the same Redirect Health Group
- **B.** Deploying a two-node service graph with a separate PBR policy per direction
- **C.** Enabling resilient hashing on the service bridge domain
- **D.** Symmetric PBR hashing based on source IP, destination IP, and protocol

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Redirect Health Groups coordinate failure detection across nodes; they do not influence which node a forward or return packet hashes to. Reference: <https://www.cisco.com/c/en/us/solutions/collateral/data-center-virtualization/application-centric-infrastructure/white-paper-c11-739971.html>
- **B.** Splitting the graph into two PBR policies increases complexity and still does not tie the forward and reverse hash decisions together for the same flow. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/aci/apic/kb/Cisco-APIC-Layer-4-to-Layer-7-Services-Deployment-Guide.html>
- **C.** Resilient hashing only limits re-hashing when a node is added or removed; it does not by itself make forward and reverse traffic land on the same node. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/aci/apic/kb/Cisco-APIC-Layer-4-to-Layer-7-Services-Deployment-Guide.html>
- **D.** Symmetric PBR uses a hash of source IP, destination IP, and IP protocol so that forward and reverse directions of the same 5-tuple flow select the identical PBR destination, maintaining stateful session affinity. Reference: <https://www.cisco.com/c/en/us/solutions/collateral/data-center-virtualization/application-centric-infrastructure/white-paper-c11-739971.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-620%202a168058%5D%20Two%20active%2Factive%20firewalls%20are%20configured%20as%20PBR%20destinatio&exam=300-620&question=2a168058>)

</details>

## <a id="q-9ce14c02"></a>Question 10 · ID 9ce14c02

*Domain: Integrations*

An engineer is defining a Layer 3 PBR destination for a third-party virtual firewall attached to a service bridge domain. Which combination of parameters must be configured on each PBR destination entry for traffic to be redirected correctly to the appliance?

- **A.** The service node interface IP address and its MAC address
- **B.** The BGP peer address and autonomous system number of the service node
- **C.** Only the service node IP address, because MAC is learned via COOP from the spine
- **D.** The VLAN encapsulation and EPG binding of the service node

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** A Layer 3 PBR destination is identified by the next-hop IP of the appliance's interface in the service BD plus its MAC address, which the leaf uses to rewrite the destination MAC when redirecting matched traffic. Reference: <https://www.cisco.com/c/en/us/solutions/collateral/data-center-virtualization/application-centric-infrastructure/white-paper-c11-739971.html>
- **B.** PBR does not use routing-protocol peering with the service node; it performs an L2 rewrite toward the next-hop IP/MAC of the appliance. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/aci/apic/kb/Cisco-APIC-Layer-4-to-Layer-7-Services-Deployment-Guide.html>
- **C.** COOP synchronizes endpoint learning between spines for the data plane but is not used to supply the rewrite MAC to a PBR destination entry. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/aci/apic/kb/Cisco-APIC-Layer-4-to-Layer-7-Services-Deployment-Guide.html>
- **D.** PBR destinations are defined by IP and MAC of the appliance interface; the VLAN/EPG binding is configured on the logical interface of the device selection policy, not on the PBR destination. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/aci/apic/kb/Cisco-APIC-Layer-4-to-Layer-7-Services-Deployment-Guide.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-620%209ce14c02%5D%20An%20engineer%20is%20defining%20a%20Layer%203%20PBR%20destination%20for%20a%20thir&exam=300-620&question=9ce14c02>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Cisco. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← Cisco exams](../README.md) · [All exams](../../README.md)
