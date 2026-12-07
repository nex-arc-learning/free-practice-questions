[← Cisco exams](../README.md) · [All exams](../../README.md)

# Cisco 300-615: DCIT – Data Center Troubleshooting — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [10 more free questions and the full practice exam](<https://nex-arc-learning.com/cisco/300-615>)

## <a id="q-571efb5d"></a>Question 1 · ID 571efb5d

*Domain: Compute Platforms*

An engineer notices that ESXi running from a Cisco FlexFlash mirrored pair on a Cisco UCS C240 M5 has become read-only, and CIMC raises a major fault that the secondary SD card has failed and the pair is operating in degraded state. Which action in CIMC restores redundancy after a replacement card is installed?

- **A.** Use Power Policies &gt; Restore Last State to force a re-enumeration of the FlexFlash devices at next boot.
- **B.** Use Storage &gt; Cisco FlexFlash &gt; Configure Operational Profile and select Synchronize Card to mirror the primary onto the new card.
- **C.** Use Storage &gt; Cisco FlexFlash &gt; Format SD Card on the primary card so that the secondary can rebuild from it.
- **D.** Use Storage &gt; Cisco FlexFlash &gt; Reset FlexFlash Controller to clear the fault and bring both cards online.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Power restore policies only control how the server responds to AC loss; they do not influence FlexFlash mirror state and will not re-mirror the new SD card. Reference: <https://www.cisco.com/c/en/us/td/docs/unified_computing/ucs/c/sw/gui/config/guide/4_1/b_Cisco_UCS_C-series_GUI_Configuration_Guide_41/b_Cisco_UCS_C-series_GUI_Configuration_Guide_41_chapter_0110.html>
- **B.** On Cisco UCS C-Series with FlexFlash, replacing a failed SD card requires that the new card be re-mirrored from the surviving primary. CIMC exposes this under Storage &gt; Cisco FlexFlash &gt; Configure Operational Profile, where the Synchronize Card action copies the contents of the healthy card to the new one and returns the pair to Healthy. Without this step the new card remains Unhealthy and the mirror stays degraded. Reference: <https://www.cisco.com/c/en/us/td/docs/unified_computing/ucs/c/sw/cli/config/guide/4_1/b_Cisco_UCS_C-Series_CLI_Configuration_Guide_41/b_Cisco_UCS_C-Series_CLI_Configuration_Guide_41_chapter_01010.html>
- **C.** Formatting the primary card erases the running hypervisor partitions, which would destroy the only good copy of ESXi rather than recover the mirror; CIMC provides Synchronize Card precisely to avoid this. Reference: <https://www.cisco.com/c/en/us/td/docs/unified_computing/ucs/c/sw/gui/config/guide/4_3/b_cisco_ucs_c-series_gui_configuration_guide_43/b_Cisco_UCS_C-series_GUI_Configuration_Guide_41_chapter_01100.html>
- **D.** Resetting the FlexFlash controller only restarts the controller microcode; it does not copy data from the healthy card to the replacement, so the mirror remains degraded and the host continues to run read-only. Reference: <https://www.cisco.com/c/en/us/td/docs/unified_computing/ucs/c/sw/gui/config/guide/4_1/b_Cisco_UCS_C-series_GUI_Configuration_Guide_41/b_Cisco_UCS_C-series_GUI_Configuration_Guide_41_chapter_01001.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-615%20571efb5d%5D%20An%20engineer%20notices%20that%20ESXi%20running%20from%20a%20Cisco%20FlexFlash&exam=300-615&question=571efb5d>)

</details>

## <a id="q-b43a70d4"></a>Question 2 · ID b43a70d4

*Domain: Network*

In a Cisco NX-OS data center fabric, two Nexus 9000 vPC peers, N9K-1 and N9K-2, run OSPFv2 with a downstream Layer 3 device over an SVI that is allowed across the vPC peer-link. After enabling vPC, the OSPF adjacency to the downstream device flaps, and traffic that crosses the peer-link toward the SVI is dropped due to the vPC loop-avoidance rule. Which action resolves the issue?

- **A.** Move the OSPF adjacency from the SVI to a dedicated routed link between N9K-1 and N9K-2.
- **B.** Set the OSPF network type to point-to-multipoint on the SVI for both vPC peers.
- **C.** Disable 'peer-gateway' under the vPC domain so that OSPF Hellos can traverse the peer-link.
- **D.** Configure 'layer3 peer-router' under the vPC domain on both peers.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** A direct routed link between vPC peers does not provide adjacency to the downstream Layer 3 device that is the actual peer; it also does not address the requirement to route over the vPC, which is what 'layer3 peer-router' is designed to support.
- **B.** point-to-multipoint changes neighbor discovery and DR behavior but does not alter vPC's Layer 3 peer-link loop-avoidance rule, which is the cause of the flap and the dropped routed traffic. Reference: <https://www.cisco.com/c/en/us/td/docs/switches/datacenter/nexus9000/sw/93x/unicast/configuration/guide/b-cisco-nexus-9000-series-nx-os-unicast-routing-configuration-guide-93x/b-cisco-nexus-9000-series-nx-os-unicast-routing-configuration-guide-93x_chapter_0101.html>
- **C.** Peer-gateway allows a vPC peer to act as the active gateway for packets destined to the partner peer's MAC and is unrelated to the loop-avoidance rule that blocks routed protocol packets across the peer-link; disabling it does not restore OSPF and may impact gateway functions. Reference: <https://www.cisco.com/c/en/us/td/docs/switches/datacenter/nexus9000/sw/93x/interfaces/configuration/guide/b-cisco-nexus-9000-nx-os-interfaces-configuration-guide-93x/b-cisco-nexus-9000-nx-os-interfaces-configuration-guide-93x_chapter_01000.html>
- **D.** By default, vPC drops traffic that ingresses the peer-link and egresses a vPC-attached interface to prevent loops, which also blocks routed traffic between vPC peers and breaks routing protocol peering across the peer-link SVI. The 'layer3 peer-router' command (NX-OS 7.0(3)I5(1) and later) explicitly disables the loop-avoidance check for routed traffic on the peer-link and is the supported method for running OSPF/EIGRP/BGP over a vPC SVI. Reference: <https://www.cisco.com/c/en/us/td/docs/switches/datacenter/nexus9000/sw/93x/interfaces/configuration/guide/b-cisco-nexus-9000-nx-os-interfaces-configuration-guide-93x/b-cisco-nexus-9000-nx-os-interfaces-configuration-guide-93x_chapter_01000.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-615%20b43a70d4%5D%20In%20a%20Cisco%20NX-OS%20data%20center%20fabric%2C%20two%20Nexus%209000%20vPC%20peer&exam=300-615&question=b43a70d4>)

</details>

## <a id="q-dce6d346"></a>Question 3 · ID dce6d346

*Domain: Automation*

An engineer imports an existing Cisco ACI tenant into Terraform using terraform import aci\_tenant.prod uni/tn-Production. The import succeeds, but every subsequent terraform plan proposes an in-place update on the annotation attribute, repeatedly trying to set it to 'orchestrator:terraform'. Which action stops the recurring drift?

- **A.** Delete the imported tenant from APIC and recreate it from Terraform without the import step.
- **B.** Set annotation = 'orchestrator:terraform' on the aci\_tenant resource and apply once.
- **C.** Add lifecycle { ignore\_changes = \[name\] } to the imported tenant.
- **D.** Run terraform refresh after each apply to clear the planned diff.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Deleting and recreating a production tenant is destructive and is not the documented remedy for annotation drift; the ACI provider's annotations guide explicitly handles imported objects without requiring deletion.
- **B.** The Cisco ACI provider stamps every object it creates with annotation = 'orchestrator:terraform' so the APIC can identify Terraform-owned objects. Imported objects that were originally created outside Terraform lack this annotation, so the provider keeps trying to write it on every plan. Declaring the same annotation explicitly in the resource and applying it once writes the value into APIC and clears the drift. Reference: <https://registry.terraform.io/providers/CiscoDevNet/aci/latest/docs/guides/annotations_guide>
- **C.** Adding name to ignore\_changes does not address the annotation attribute that Terraform is repeatedly trying to write; ignoring the wrong attribute leaves the drift exactly as observed and can mask legitimate name changes. Reference: <https://developer.hashicorp.com/terraform/language/meta-arguments/lifecycle>
- **D.** terraform refresh updates state with values read from APIC, but on the next plan the provider still computes the desired annotation as 'orchestrator:terraform' and proposes the same in-place update because the APIC value remains empty. Reference: <https://developer.hashicorp.com/terraform/cli/commands/refresh>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-615%20dce6d346%5D%20An%20engineer%20imports%20an%20existing%20Cisco%20ACI%20tenant%20into%20Terraf&exam=300-615&question=dce6d346>)

</details>

## <a id="q-268a92df"></a>Question 4 · ID 268a92df

*Domain: Management and Operations*

A user is mapped to security domain SD-LAB with the tenant-admin role and can fully manage Tenant-LAB. The user must additionally be granted read-only visibility of every tenant in the fabric for audit, without expanding write privileges in SD-LAB. Which action satisfies the requirement?

- **A.** Replace the existing SD-LAB tenant-admin mapping with a single mapping to security domain 'all' using tenant-admin.
- **B.** Add a second domain-role mapping that associates the user with security domain 'all' and the read-all role.
- **C.** Add an additional aaaUserDomain for SD-LAB with the read-all role to extend that domain's visibility globally.
- **D.** Configure a TACACS+ AV pair of the form shell:domains=SD-LAB/tenant-admin/read-all to layer the privileges.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** This change grants tenant-admin write privileges across every tenant in the fabric, far exceeding the requested read-only audit scope and violating least-privilege principles. Reference: <https://www.cisco.com/c/en/us/support/cloud-systems-management/application-policy-infrastructure-controller-apic/products-installation-and-configuration-guides-list.html>
- **B.** Cisco ACI evaluates a user's privileges as the union of all domain-role mappings. Adding a second mapping to the predefined 'all' security domain with read-all grants read access across every managed object in the fabric, while the original SD-LAB tenant-admin mapping continues to provide write privileges only inside Tenant-LAB. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/aci/apic/6x/security-configuration/cisco-apic-security-configuration-guide-60x.html>
- **C.** Security domains do not extend visibility outside their member objects; adding read-all inside SD-LAB only adds a redundant read privilege within Tenant-LAB and does not provide fabric-wide visibility. Reference: <https://www.cisco.com/c/en/us/support/cloud-systems-management/application-policy-infrastructure-controller-apic/products-troubleshooting-guides-list.html>
- **D.** The third field of the AV pair lists roles whose privileges are reduced to read-only within the same domain (SD-LAB), not across the fabric; this does not deliver read access to other tenants.

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-615%20268a92df%5D%20A%20user%20is%20mapped%20to%20security%20domain%20SD-LAB%20with%20the%20tenant-a&exam=300-615&question=268a92df>)

</details>

## <a id="q-415c4d51"></a>Question 5 · ID 415c4d51

*Domain: Network*

In a VXLAN EVPN fabric, an engineer enables 'passive-interface default' under the OSPF process on a new leaf to reduce hello traffic on host-facing SVIs. After saving the configuration, OSPF adjacencies to both spines drop and the VTEP loopback is no longer reachable from remote leaves. Which action resolves the issue?

- **A.** Redistribute connected into OSPF so the spines learn the leaf loopback without an adjacency.
- **B.** Apply 'no ip ospf passive-interface' on each fabric uplink toward the spines.
- **C.** Change the OSPF network type on the uplinks to broadcast so passive mode is bypassed.
- **D.** Remove 'ip router ospf' from the loopback so it stops being treated as passive.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Redistribution injects routes as external Type-5 LSAs and bypasses standard OSPF neighbor formation, but ECMP behavior, route preference, and EVPN underlay design all rely on intra-area /32 advertisement; redistribution does not restore adjacencies. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/nx-os/nexus9000/104x/configuration/unicast-routing/cisco-nexus-9000-series-nx-os-unicast-routing-configuration-guide-release-104x/m-configuring-ospfv2.html>
- **B.** 'passive-interface default' marks every OSPF-enabled interface as passive, which suppresses hello transmission and prevents adjacency formation on the spine-facing links. The supported pattern in a VXLAN EVPN underlay is to keep the default passive behavior but explicitly override it on the fabric uplinks (and the loopback remains passive by default), restoring leaf-to-spine adjacencies and re-advertising the VTEP /32. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/nx-os/nexus9000/104x/configuration/unicast-routing/cisco-nexus-9000-series-nx-os-unicast-routing-configuration-guide-release-104x/m-configuring-ospfv2.html>
- **C.** Network type does not override the passive setting; passive interfaces neither send nor process hellos regardless of broadcast or point-to-point configuration. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/nx-os/nexus9000/104x/configuration/unicast-routing/cisco-nexus-9000-series-nx-os-unicast-routing-configuration-guide-release-104x/m-configuring-ospfv2.html>
- **D.** Removing OSPF from the loopback withdraws the VTEP /32 from the underlay and breaks NVE peering across the fabric; the loopback being passive is normal and required for the source interface. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/nx-os/nexus9000/104x/configuration/vxlan/cisco-nexus-9000-series-nx-os-vxlan-configuration-guide-release-104x/m_configuring_vxlan_bgp_evpn.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-615%20415c4d51%5D%20In%20a%20VXLAN%20EVPN%20fabric%2C%20an%20engineer%20enables%20'passive-interfa&exam=300-615&question=415c4d51>)

</details>

## <a id="q-29fc7ac7"></a>Question 6 · ID 29fc7ac7

*Domain: Network*

In a VXLAN EVPN fabric, hosts can ping their default gateway from any leaf, but after a VM is vMotioned between leaves it loses connectivity to other subnets for several minutes until its ARP cache ages out. The fabric uses distributed anycast gateway, and the leaves were configured at different times by different engineers. Which action resolves the issue?

- **A.** Use a unique 'fabric forwarding anycast-gateway-mac' per leaf to prevent MAC collisions.
- **B.** Configure the same 'fabric forwarding anycast-gateway-mac' value on every leaf.
- **C.** Configure an HSRP group on each SVI so the gateway MAC is consistent across leaves.
- **D.** Decrease the ARP aging timer on every SVI to force faster relearning after a host move.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Anycast gateway is intentionally a shared MAC across all participating leaves; making each leaf unique destroys distributed gateway behavior and causes exactly the kind of post-move ARP resolution failure described. Reference: <https://datatracker.ietf.org/doc/html/rfc8365>
- **B.** Distributed anycast gateway requires all leaves to share an identical anycast gateway MAC so that a moved host's existing ARP entry for the default gateway still resolves to a local SVI. If leaves use different anycast gateway MAC values, the moved host keeps an ARP entry pointing at the old MAC, which is not owned by any local SVI, until the cache ages out and ARP is re-learned. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/nx-os/nexus9000/106x/configuration/vxlan/cisco-nexus-9000-series-nx-os-vxlan-configuration-guide-release-106x/m_configuring_vxlan_bgp_evpn.html> Reference: <https://www.cisco.com/c/en/us/td/docs/switches/datacenter/nexus9000/sw/93x/vxlan/configuration/guide/b-cisco-nexus-9000-series-nx-os-vxlan-configuration-guide-93x.html>
- **C.** HSRP is not used with EVPN distributed anycast gateway; the fabric uses a shared anycast MAC and SVIs are not in an FHRP group. Adding HSRP introduces a different gateway model and does not address the inconsistent anycast MAC.
- **D.** Tuning ARP aging only shortens the duration of the symptom and does not correct the underlying inconsistency among anycast gateway MACs across the leaves.

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-615%2029fc7ac7%5D%20In%20a%20VXLAN%20EVPN%20fabric%2C%20hosts%20can%20ping%20their%20default%20gateway&exam=300-615&question=29fc7ac7>)

</details>

## <a id="q-05c953c7"></a>Question 7 · ID 05c953c7

*Domain: Compute Platforms*

An ESXi host installed on a Cisco UCS C240 M6 rack server with a VIC 1467, integrated with UCS 6454 Fabric Interconnects, exhibits high CPU usage on a single vmnic and inconsistent throughput on a 25-Gb vNIC. The vNIC is currently using the default Ethernet Adapter Policy. Which action resolves the performance problem?

- **A.** Apply the predefined VMware Ethernet Adapter Policy to the vNIC and reboot the host.
- **B.** Disable Receive Side Scaling in the default policy so a single CPU handles all interrupts deterministically.
- **C.** Lower the vNIC MTU from 9000 to 1500 to reduce per-packet processing cost.
- **D.** Change the vNIC's interrupt mode from MSI-X to INTx in the adapter policy.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** The default Ethernet Adapter Policy is tuned for a generic OS and provides only a small number of Tx/Rx queues and interrupts. The VMware policy increases queue counts, ring sizes, and interrupt resources to values that match the ESXi enic driver, enabling NetQueue/RSS to spread traffic across multiple CPUs. Cisco documents using the OS-specific predefined policy when performance scaling is required. (Reference: <https://www.cisco.com/c/en/us/td/docs/unified_computing/ucs/ucs-manager/GUI-User-Guides/Network-Mgmt/4-3/b_UCSM_Network_Mgmt_Guide_4_3/b_UCSM_Network_Mgmt_Guide_chapter_01010.html>)
- **B.** Disabling RSS forces all receive traffic onto one CPU, which is exactly the behavior the engineer is trying to eliminate; this would worsen the bottleneck rather than resolve it. (Reference: <https://www.cisco.com/c/en/us/td/docs/unified_computing/ucs/ucs-manager/GUI-User-Guides/Network-Mgmt/4-3/b_UCSM_Network_Mgmt_Guide_4_3/b_UCSM_Network_Mgmt_Guide_chapter_01010.html>)
- **C.** MTU does not control queue or interrupt allocation, and lowering MTU on a 25-Gb link increases packet rate and CPU load; this does not address the single-vmnic bottleneck. (Reference: <https://www.cisco.com/c/en/us/td/docs/unified_computing/ucs/ucs-manager/GUI-User-Guides/Network-Mgmt/4-3/b_UCSM_Network_Mgmt_Guide_4_3/b_UCSM_Network_Mgmt_Guide_chapter_01010.html>)
- **D.** INTx is a legacy single-vector interrupt mode that funnels all events through one line and one CPU; MSI-X is required to deliver interrupts across multiple cores for RSS to work. (Reference: <https://www.cisco.com/c/en/us/td/docs/unified_computing/ucs/ucs-manager/GUI-User-Guides/Network-Mgmt/4-3/b_UCSM_Network_Mgmt_Guide_4_3/b_UCSM_Network_Mgmt_Guide_chapter_01010.html>)

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-615%2005c953c7%5D%20An%20ESXi%20host%20installed%20on%20a%20Cisco%20UCS%20C240%20M6%20rack%20server%20wi&exam=300-615&question=05c953c7>)

</details>

## <a id="q-2c010158"></a>Question 8 · ID 2c010158

*Domain: Management and Operations*

Two Cisco MDS 9000 switches are connected by an EISL that suddenly isolates VSAN 50 with the reason "fabric binding mismatch" after a maintenance window in which the peer switch was replaced. The new peer has the same domain ID as the previous unit. Which action restores the VSAN across the ISL?

- **A.** Convert the fabric-binding database in VSAN 50 from FICON to open-fabric mode on the new peer.
- **B.** Set the new peer's domain ID to a different value so the binding database is rebuilt automatically.
- **C.** Disable fabric binding in VSAN 50 on the surviving switch only.
- **D.** Add the new peer's sWWN to the fabric-binding database and activate it on both switches.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** FICON vs open-fabric mode of fabric binding has stricter requirements (sWWN plus domain) for FICON, but neither mode authorizes an unknown sWWN; the database itself must still be updated with the new peer. Reference: <https://www.cisco.com/c/en/us/td/docs/switches/datacenter/mds9000/sw/8_x/config/security/cisco_mds9000_security_config_guide_8x/configuring_fabric_binding.html>
- **B.** Fabric binding does not auto-rebuild on a domain change, and forcing a different domain ID will instead trigger a domain conflict (RCF) without resolving the missing sWWN entry. Reference: <https://www.cisco.com/c/en/us/td/docs/switches/datacenter/mds9000/sw/8_x/config/security/cisco_mds9000_security_config_guide_8x/configuring_fabric_binding.html>
- **C.** Fabric binding is symmetric across the ISL; disabling it on one peer leaves the other side enforcing the policy and the link continues to isolate the VSAN.
- **D.** Fabric binding authorizes peer switches based on sWWN (and optionally domain ID); replacing the chassis introduces a new sWWN that is not present in the active fabric-binding database, so the ISL is isolated for the protected VSAN even though the domain ID matches. Adding the new sWWN, copying the configured database to the active database, and activating it on both peers clears the mismatch and brings VSAN 50 back online. Reference: <https://www.cisco.com/c/en/us/td/docs/switches/datacenter/mds9000/sw/8_x/config/security/cisco_mds9000_security_config_guide_8x/configuring_fabric_binding.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-615%202c010158%5D%20Two%20Cisco%20MDS%209000%20switches%20are%20connected%20by%20an%20EISL%20that%20su&exam=300-615&question=2c010158>)

</details>

## <a id="q-e89fe47c"></a>Question 9 · ID e89fe47c

*Domain: Compute Platforms*

A UCS domain is configured with a 4-link Chassis Discovery Policy in discrete mode and Link Grouping Preference set to None. Servers in chassis slot 3 lose all Fabric A connectivity while blades in the other slots remain reachable through Fabric A. The IOM-A backplane ports for slot 3 show as up, but one of the IOM-A fabric uplinks to FI-A is down. Which action restores Fabric A connectivity to the slot 3 blade?

- **A.** Disable LACP suspend-individual on the IOM-A fabric port channel toward FI-A.
- **B.** Replace the IOM in slot A with a 2208XP to provide additional backplane lanes to slot 3.
- **C.** Decommission and re-acknowledge the slot 3 blade in UCS Manager.
- **D.** Restore the failed IOM-A fabric uplink that is statically pinned to chassis slot 3.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Disabling suspend-individual applies only when the IOM uplinks are configured as a port channel; in discrete pinning mode there is no LACP port channel between FI and IOM whose behavior could be changed.
- **B.** Backplane lanes per slot are not the issue; the slot 3 blade has working backplane ports. Replacing the IOM does not change the static slot-to-fabric-uplink pinning that has failed because of a down uplink. Reference: <https://www.cisco.com/c/en/us/products/collateral/servers-unified-computing/ucs-6300-series-fabric-interconnects/datasheet-c78-675243.html> Reference: <https://www.cisco.com/c/en/us/support/servers-unified-computing/ucs-manager/products-installation-and-configuration-guides-list.html>
- **C.** Re-acknowledging a server does not bring a downed IOM-to-FI uplink back up; the slot 3 blade still has no path on Fabric A because its pinned uplink remains failed.
- **D.** With discrete pinning and Link Grouping Preference None, each blade slot is statically pinned to a specific IOM fabric uplink based on the slot-to-port pinning algorithm. If the uplink to which a slot is pinned fails, only the blades on that pinned slot lose fabric connectivity. Repairing the failed uplink (or changing Link Grouping Preference to Port Channel so all uplinks are bundled) restores access. Reference: <https://www.cisco.com/c/en/us/support/servers-unified-computing/ucs-manager/products-troubleshooting-guides-list.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-615%20e89fe47c%5D%20A%20UCS%20domain%20is%20configured%20with%20a%204-link%20Chassis%20Discovery%20P&exam=300-615&question=e89fe47c>)

</details>

## <a id="q-ffd364d1"></a>Question 10 · ID ffd364d1

*Domain: Storage Network*

An administrator using Cisco DCNM accidentally clears the full zone database in VSAN 95 on a Cisco MDS 9700 by issuing 'clear zone database vsan 95' through the CLI. Traffic continues to flow because the active zoneset remains enforced from the running configuration, but DCNM shows the full zone database as empty, preventing further zone edits. Which action restores the full zone database without disrupting production traffic?

- **A.** Run 'zone copy active-zoneset full-zoneset vsan 95' on the switch.
- **B.** Reload the supervisor so the startup configuration repopulates the full database in VSAN 95.
- **C.** Issue 'zoneset distribute full vsan 95' from the peer switch to push its full database into the affected switch.
- **D.** Re-activate the previously active zoneset name from DCNM to repopulate the full database.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** The active zoneset persists in running configuration even after the full zone database is cleared, but new zone edits require a populated full database. The 'zone copy active-zoneset full-zoneset vsan 95' command rebuilds the full database from the currently active zoneset without re-activating it, so traffic enforcement is not interrupted and DCNM can resume editing. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/mds9000/sw/9x/configuration/fabric/cisco-mds-9000-nx-os-fabric-configuration-guide-9x/configuring_and_managing_zones.html>
- **B.** The startup configuration contains only the active zoneset and the persisted full database at the time of the last save; if the running configuration was saved after the clear, a reload will not restore the data and may cause an outage.
- **C.** The 'zoneset distribute full' command requests propagation of the full database during the next activation, but it does not perform an out-of-band push of the database to a switch that has cleared its own copy. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/mds9000/sw/9x/configuration/fabric/cisco-mds-9000-nx-os-fabric-configuration-guide-9x/configuring_and_managing_zones.html>
- **D.** Re-activating a zoneset reads from the full database and pushes it as the new active zoneset; with the full database empty, the activation would clear the active zoneset and disrupt traffic rather than restore the configuration. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/mds9000/sw/9x/configuration/fabric/cisco-mds-9000-nx-os-fabric-configuration-guide-9x/configuring_and_managing_zones.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-615%20ffd364d1%5D%20An%20administrator%20using%20Cisco%20DCNM%20accidentally%20clears%20the%20fu&exam=300-615&question=ffd364d1>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Cisco. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← Cisco exams](../README.md) · [All exams](../../README.md)
