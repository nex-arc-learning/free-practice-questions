[← Cisco exams](../README.md) · [All exams](../../README.md)

# Cisco 350-601: DCCOR – Data Center Core — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [10 more free questions and the full practice exam](<https://nex-arc-learning.com/cisco/350-601>)

## <a id="q-cf401152"></a>Question 1 · ID cf401152

*Domain: Storage Network*

An administrator creates a new VSAN 50 on a Cisco MDS 9710 switch using 'vsan database' and 'vsan 50 name Production'. Interface fc1/1, which was previously carrying traffic, is still listed under VSAN 1 when 'show vsan membership' is displayed. What is required to move fc1/1 into VSAN 50?

- **A.** Issue 'switchport vsan 50' under interface fc1/1
- **B.** Run 'vsan 50 interface fc1/1' under the vsan database configuration mode
- **C.** Delete and re-create interface fc1/1 so it inherits the newly created VSAN
- **D.** Reload the switch so the new VSAN takes effect on all previously configured interfaces

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** MDS NX-OS does not use 'switchport vsan' to assign a port to a VSAN. VSAN membership is configured under the vsan database using 'vsan &lt;id&gt; interface &lt;if&gt;', not at the interface level. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/mds9000/sw/9x/configuration/fabric/cisco-mds-9000-nx-os-fabric-configuration-guide-9x/configuring_and_managing_vsans.html>
- **B.** Port-to-VSAN assignment on MDS NX-OS is performed with 'vsan &lt;id&gt; interface &lt;if&gt;' inside 'vsan database'. Creating a VSAN does not automatically move any interfaces; existing ports remain in their current VSAN (default VSAN 1) until explicitly reassigned. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/mds9000/sw/9x/configuration/fabric/cisco-mds-9000-nx-os-fabric-configuration-guide-9x/configuring_and_managing_vsans.html>
- **C.** Physical FC interfaces cannot be deleted and re-created to change VSAN membership. VSAN assignment is a logical configuration performed via 'vsan &lt;id&gt; interface &lt;if&gt;' under 'vsan database'. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/mds9000/sw/9x/configuration/fabric/cisco-mds-9000-nx-os-fabric-configuration-guide-9x/configuring_and_managing_vsans.html>
- **D.** VSAN creation is non-disruptive and takes effect immediately; a reload is not required. Ports remain in their existing VSAN until explicitly reassigned. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/mds9000/sw/9x/configuration/fabric/cisco-mds-9000-nx-os-fabric-configuration-guide-9x/configuring_and_managing_vsans.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B350-601%20cf401152%5D%20An%20administrator%20creates%20a%20new%20VSAN%2050%20on%20a%20Cisco%20MDS%209710%20s&exam=350-601&question=cf401152>)

</details>

## <a id="q-86305850"></a>Question 2 · ID 86305850

*Domain: Storage Network*

An administrator uses Nexus Dashboard Fabric Controller to upgrade four MDS 9148T fabric switches during a single maintenance window. The pre-install check reports that two switches will be 'non-disruptive' and two will be 'disruptive - reload required' because of FC module state. The administrator wants NDFC to proceed automatically on the nondisruptive switches but hold the disruptive ones for manual approval. Which NDFC capability supports this behavior?

- **A.** Use a single install job with 'Force Non-Disruptive' so NDFC converts disruptive upgrades automatically
- **B.** Configure a POAP template that installs the new image only on nondisruptive switches at next boot
- **C.** Enable the 'Skip Version Compatibility' flag on the install job to bypass the disruptive switches
- **D.** Create separate Image Management groups and schedule each group with its own install policy

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** There is no NDFC option that converts a reload-required upgrade into a nondisruptive one. If the hardware or module state mandates a reload, the install must reload the switch. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/ndfc/121x/configuration/san/cisco-ndfc-san-controller-configuration-guide-121x.html>
- **B.** POAP is for day-0 provisioning of factory-reset switches, not for controlled upgrades of live production MDS fabrics managed by NDFC.
- **C.** Skipping version compatibility disables pre-checks entirely; it does not selectively bypass specific switches and creates risk of a failed upgrade. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/ndfc/121x/configuration/san/cisco-ndfc-san-controller-configuration-guide-121x.html>
- **D.** NDFC allows switches to be placed into Image Management (switch) groups and each group can be scheduled independently with distinct install options. The administrator can put the two nondisruptive switches in one group for automatic install and the disruptive switches in a second group held for manual activation during a later window. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/ndfc/121x/configuration/san/cisco-ndfc-san-controller-configuration-guide-121x.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B350-601%2086305850%5D%20An%20administrator%20uses%20Nexus%20Dashboard%20Fabric%20Controller%20to%20u&exam=350-601&question=86305850>)

</details>

## <a id="q-78dc528f"></a>Question 3 · ID 78dc528f

*Domain: Compute*

An organization migrating a UCSM B-Series domain to UCS-X in Intersight Managed Mode must deploy 16 identical stateless blades that share the same LAN, SAN, BIOS, and boot policies while drawing UUID, MAC, and WWPN identifiers from pools. The team wants to minimize per-server configuration drift and reproduce the consistency that UCSM Service Profile Templates provided. Which IMM approach best meets this requirement?

- **A.** Reuse the existing UCSM Service Profile Templates by importing them directly into Intersight, since IMM consumes UCSM templates natively
- **B.** Create a Server Profile Template that references the required pools and policies, then derive Server Profiles from it for each blade
- **C.** Manually build one Server Profile with all LAN, SAN, boot, BIOS, and management policies, export it to XML, and import that file once per blade while editing the embedded pool references for each individual server
- **D.** Clone the first Server Profile individually for each blade and reassign pooled identifiers manually after cloning

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** IMM uses its own Server Profile Templates and policy model; UCSM Service Profile Templates are not imported and consumed natively, so configuration must be rebuilt as IMM constructs. Reference: <https://www.cisco.com/c/en/us/td/docs/unified_computing/Intersight/b_Intersight_Managed_Mode_Configuration_Guide/b_intersight_managed_mode_guide/m_server_profiles.html>
- **B.** In IMM, a Server Profile Template binds the pools (UUID, MAC, WWPN) and policies (BIOS, boot, LAN/SAN connectivity) once; derived Server Profiles inherit them, ensuring consistent stateless configuration at scale and preventing drift. Reference: <https://www.cisco.com/c/en/us/td/docs/unified_computing/Intersight/b_Intersight_Managed_Mode_Configuration_Guide/b_intersight_managed_mode_guide/m_server_profiles.html>
- **C.** IMM does not provision blades through manual XML import-and-edit workflows, and hand-editing pool references per server reintroduces exactly the drift the template model eliminates. Reference: <https://www.cisco.com/c/en/us/td/docs/unified_computing/Intersight/b_Intersight_Managed_Mode_Configuration_Guide/b_intersight_managed_mode_guide/m_server_profiles.html>
- **D.** Cloning individual profiles and manually reassigning identifiers is error-prone and does not maintain a single source of truth; a template with derived profiles is the supported scalable method. Reference: <https://www.cisco.com/c/en/us/td/docs/unified_computing/Intersight/b_Intersight_Managed_Mode_Configuration_Guide/b_intersight_managed_mode_guide/m_server_profiles.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B350-601%2078dc528f%5D%20An%20organization%20migrating%20a%20UCSM%20B-Series%20domain%20to%20UCS-X%20in&exam=350-601&question=78dc528f>)

</details>

## <a id="q-b58aab5e"></a>Question 4 · ID b58aab5e

*Domain: Compute*

A Cisco UCS C-Series server managed by UCS Manager boots from SAN over FCoE and presents two data vNICs to ESXi. The SAN boot policy lists boot devices for vHBAs named 'fc0' (primary) and 'fc1' (secondary), and the 'Enforce vNIC/vHBA Name' option is checked. The associated service profile defines vHBAs named 'vHBA-A' (Fabric A, VSAN 10) and 'vHBA-B' (Fabric B, VSAN 20) with correct target WWPNs and active zoning. After association the profile reports a configuration error and the host never reaches the boot LUN. Which change produces a profile that boots successfully?

- **A.** Keep the names 'vHBA-A' and 'vHBA-B', recreate the boot policy targets under each VSAN, and swap the primary and secondary designations so the enforced names resolve dynamically at association time
- **B.** Change the boot mode from UEFI to Legacy so UCS Manager ignores the vHBA name mismatch during association
- **C.** Rename the service-profile vHBAs to 'fc0' and 'fc1' so they exactly match the names referenced in the boot policy boot order
- **D.** Disable the FCoE VLAN on Fabric B so only the primary 'fc0' name must be matched by the enforce check

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Recreating targets and swapping primary/secondary does not satisfy the enforce check, which compares vHBA names literally against the service-profile vHBAs. The names still differ, so the configuration error persists and no boot order is applied. Reference: <https://www.cisco.com/c/en/us/support/docs/servers-unified-computing/unified-computing-system/222553-configure-boot-from-san-in-ucs-manager.html>
- **B.** Boot mode (UEFI versus Legacy) does not affect the 'Enforce vNIC/vHBA Name' validation. The name mismatch still produces a configuration error regardless of boot mode. Reference: <https://www.cisco.com/c/en/us/support/docs/servers-unified-computing/unified-computing-system/222553-configure-boot-from-san-in-ucs-manager.html>
- **C.** With 'Enforce vNIC/vHBA Name' checked, UCS Manager raises a configuration error unless the vHBA names in the boot order exactly match the vHBAs defined in the service profile. Renaming the service-profile vHBAs to 'fc0' and 'fc1' resolves the mismatch and the boot order is programmed. Reference: <https://www.cisco.com/c/en/us/support/docs/servers-unified-computing/unified-computing-system/222553-configure-boot-from-san-in-ucs-manager.html>
- **D.** The enforce check validates every vHBA listed in the boot order, not just the primary, and disabling an FCoE VLAN removes a redundant path rather than fixing a name mismatch. The error remains for the unmatched names. Reference: <https://www.cisco.com/c/en/us/support/docs/servers-unified-computing/unified-computing-system/222553-configure-boot-from-san-in-ucs-manager.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B350-601%20b58aab5e%5D%20A%20Cisco%20UCS%20C-Series%20server%20managed%20by%20UCS%20Manager%20boots%20fro&exam=350-601&question=b58aab5e>)

</details>

## <a id="q-e7c12347"></a>Question 5 · ID e7c12347

*Domain: Security*

A VXLAN EVPN leaf has Dynamic ARP Inspection and DHCP snooping enabled for untrusted server VLAN 30. Captures show that some malicious ARP frames still pass inspection because the Ethernet header source MAC does not match the sender hardware address carried inside the ARP body, a mismatch DAI does not check by default. The engineer wants to add validation so the leaf drops these crafted ARP packets. Which additional DAI validation should be enabled?

- **A.** Source MAC validation, which compares the Ethernet header source MAC against the sender MAC in the ARP body and drops mismatches
- **B.** Destination MAC validation, which checks the target MAC in ARP responses against the Ethernet destination
- **C.** IP address validation, which verifies the sender and target IP fields fall outside invalid ranges
- **D.** Disable DAI and instead deploy a permit-by-binding ARP access control list referencing the DHCP snooping table together with port security so that only learned MAC addresses can transmit any ARP frame on the untrusted VLAN

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** DAI optional validations are off by default. Enabling source-MAC validation makes the leaf compare the Layer 2 header source MAC with the sender hardware address inside the ARP payload, dropping the crafted frames described. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/nx-os/nexus9000/103x/configuration/security/cisco-nexus-9000-nx-os-security-configuration-guide-103x/m-configuring-dai.html>
- **B.** Destination-MAC validation inspects only ARP responses against the Ethernet destination field; it does not address a mismatch between the Ethernet source MAC and the sender MAC in the ARP body. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/nx-os/nexus9000/103x/configuration/security/cisco-nexus-9000-nx-os-security-configuration-guide-103x/m-configuring-dai.html>
- **C.** IP validation checks the ARP body's IP fields for invalid or unexpected addresses; it does not compare the Ethernet source MAC against the sender hardware address and so will not catch this attack. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/nx-os/nexus9000/103x/configuration/security/cisco-nexus-9000-nx-os-security-configuration-guide-103x/m-configuring-dai.html>
- **D.** ARP ACLs are intended for hosts with static addressing rather than DHCP clients, and port security limits MACs without inspecting ARP body fields; disabling DAI removes the very inspection needed, making this approach both excessive and ineffective for the described mismatch. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/nx-os/nexus9000/103x/configuration/security/cisco-nexus-9000-nx-os-security-configuration-guide-103x/m-configuring-dai.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B350-601%20e7c12347%5D%20A%20VXLAN%20EVPN%20leaf%20has%20Dynamic%20ARP%20Inspection%20and%20DHCP%20snoopi&exam=350-601&question=e7c12347>)

</details>

## <a id="q-c1a46dbe"></a>Question 6 · ID c1a46dbe

*Domain: Network*

In an NDFC-managed Data Center VXLAN EVPN fabric, a network engineer logs into a leaf switch via SSH and manually adds a loopback interface. Shortly afterwards, NDFC marks the switch as 'Out-of-Sync'. What does the NDFC configuration compliance engine do when the engineer clicks 'Recalculate and Deploy' in the fabric?

- **A.** It only reports the drift in the Pending Config view and requires the engineer to resolve the difference manually via CLI on the switch
- **B.** It compares the switch running-configuration to the NDFC intended configuration and pushes CLI to remove the manually added loopback, restoring the switch to In-Sync
- **C.** It imports the manually added loopback into the NDFC intended configuration and marks the switch as In-Sync
- **D.** It reboots the switch so that the startup-config (intended) overwrites any running-config drift introduced by the CLI change

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** NDFC provides a Pending Config preview, but Deploy actually pushes the corrective commands automatically. The engineer does not need to log in to the switch to resolve the drift.
- **B.** NDFC's configuration compliance continuously compares the switch running-config against the intended configuration stored in NDFC. On Recalculate and Deploy, it generates a diff and pushes CLI (including 'no' commands) to make the switch match intent, which will remove the out-of-band loopback. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/ndfc/1222/configuration/fabric-controller/cisco-ndfc-fabric-controller-configuration-guide-1222.html>
- **C.** NDFC does not automatically absorb out-of-band CLI changes into intent. Doing so would defeat the purpose of a single source of truth; manual changes appear as drift until the intent is updated through NDFC policies. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/ndfc/1222/configuration/fabric-controller/cisco-ndfc-fabric-controller-configuration-guide-1222.html>
- **D.** Configuration compliance does not reload switches to resolve drift. It computes an incremental CLI diff and applies it in a non-disruptive manner during Deploy. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/ndfc/1222/configuration/fabric-controller/cisco-ndfc-fabric-controller-configuration-guide-1222.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B350-601%20c1a46dbe%5D%20In%20an%20NDFC-managed%20Data%20Center%20VXLAN%20EVPN%20fabric%2C%20a%20network%20&exam=350-601&question=c1a46dbe>)

</details>

## <a id="q-49782547"></a>Question 7 · ID 49782547

*Domain: Network*

A Nexus 9000 data center border leaf receives the same external prefix 203.0.113.0/24 from two eBGP peers. Path A has AS-Path length 3, LOCAL\_PREF 100, MED 50, and originated via IGP. Path B has AS-Path length 4, LOCAL\_PREF 200, MED 10, and originated via IGP. Both next-hops are reachable with equal IGP cost. Which path does NX-OS install as the BGP best path and why?

- **A.** Path A, because its lower MED (50 vs 10 on Path B) makes it preferred for the exit point
- **B.** Path B, because LOCAL\_PREF is evaluated before AS-Path length in the BGP best-path algorithm
- **C.** Path A, because shorter AS-Path length always wins over LOCAL\_PREF for externally learned routes
- **D.** Path B, because the higher MED value always indicates a more preferred exit point in BGP

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** The MED comparison in this scenario would actually favor Path B (lower MED 10 is preferred), but MED is evaluated only after LOCAL\_PREF and AS-Path. The best-path decision stops at LOCAL\_PREF where Path B wins. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/nx-os/nexus9000/104x/configuration/unicast-routing/cisco-nexus-9000-series-nx-os-unicast-routing-configuration-guide-release-104x.html>
- **B.** NX-OS follows the standard BGP best-path order: Weight, LOCAL\_PREF, locally originated, AS-Path length, Origin, MED, eBGP over iBGP, IGP cost, router ID. LOCAL\_PREF (higher is better) is compared before AS-Path length, so Path B with LOCAL\_PREF 200 wins regardless of its longer AS-Path. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/nx-os/nexus9000/104x/configuration/unicast-routing/cisco-nexus-9000-series-nx-os-unicast-routing-configuration-guide-release-104x.html>
- **C.** AS-Path length is evaluated only after LOCAL\_PREF in the best-path algorithm. Since Path B has the higher LOCAL\_PREF (200 vs 100), the algorithm selects Path B and never reaches the AS-Path comparison step. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/nx-os/nexus9000/104x/configuration/unicast-routing/cisco-nexus-9000-series-nx-os-unicast-routing-configuration-guide-release-104x.html>
- **D.** Lower MED is preferred, not higher. Additionally, MED is not the deciding factor here because LOCAL\_PREF is compared first and already resolves the decision in favor of Path B.

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B350-601%2049782547%5D%20A%20Nexus%209000%20data%20center%20border%20leaf%20receives%20the%20same%20exter&exam=350-601&question=49782547>)

</details>

## <a id="q-8eef94e6"></a>Question 8 · ID 8eef94e6

*Domain: Compute*

An administrator needs to perform disaster recovery of Cisco UCS Central after a catastrophic VM failure destroyed the appliance. A new UCS Central VM has been deployed at the same software version, and the administrator must restore all identities, logical configuration, and runtime state. Which backup type must be used for this restore?

- **A.** Full State
- **B.** Logical Configuration
- **C.** All Configuration
- **D.** System Configuration

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Full State is a binary snapshot of the entire UCS Central database, including logical configuration, identity pools, and runtime state. It is the only backup type that can rebuild a freshly deployed UCS Central VM to its previous operational state, and it must be restored to the same UCS Central software version. Reference: <https://www.cisco.com/c/en/us/td/docs/unified_computing/ucs/ucs-central/GUI-User-Guides/Administration/2-0/b_CiscoUCSCentral_AdministrationGuide-2-0.html>
- **B.** Logical Configuration exports only service profiles, templates, pools, and policies in XML. It omits system settings and runtime state, so it cannot fully restore a UCS Central appliance to production operation on its own. Reference: <https://www.cisco.com/c/en/us/td/docs/unified_computing/ucs/ucs-central/GUI-User-Guides/Administration/2-0/b_CiscoUCSCentral_AdministrationGuide-2-0.html>
- **C.** All Configuration is an XML export containing logical and system configuration but excludes runtime state, assigned identities from pools, and historical data. It is suitable for configuration migration or import, not for rebuilding a failed UCS Central VM. Reference: <https://www.cisco.com/c/en/us/td/docs/unified_computing/ucs/ucs-central/GUI-User-Guides/Administration/2-0/b_CiscoUCSCentral_AdministrationGuide-2-0.html>
- **D.** System Configuration exports only system-level settings such as users, roles, locales, and authentication. It does not contain logical configuration such as service profiles, pools, or domain group policies needed for full recovery. Reference: <https://www.cisco.com/c/en/us/td/docs/unified_computing/ucs/ucs-central/GUI-User-Guides/Administration/2-0/b_CiscoUCSCentral_AdministrationGuide-2-0.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B350-601%208eef94e6%5D%20An%20administrator%20needs%20to%20perform%20disaster%20recovery%20of%20Cisco&exam=350-601&question=8eef94e6>)

</details>

## <a id="q-deb482b2"></a>Question 9 · ID deb482b2

*Domain: Automation and Artificial Intelligence*

An engineer wants to automate firmware upgrades of UCS C-Series standalone rack servers claimed in Cisco Intersight using REST API calls. After the target firmware bundle is already present as a firmware/Distributable, which object must be created to initiate the upgrade workflow?

- **A.** POST a firmware/Eulas acceptance object; once the EULA is accepted, Intersight automatically upgrades any server with stale firmware
- **B.** POST a firmware/Upgrades object referencing the target compute/RackUnit and the firmware/Distributable image Moid
- **C.** POST a firmware/Distributables object with the Action property set to 'Install' to push the existing image to the server
- **D.** PATCH the compute/RackUnits object with an Action of 'Upgrade' and a FirmwareVersion attribute set to the target release

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** firmware/Eulas only records acceptance of the end-user license for firmware downloads and does not in itself trigger any upgrade. An explicit firmware/Upgrades MO is still required. Reference: <https://intersight.com/apidocs/apirefs/firmware/Eulas/model/>
- **B.** firmware/Upgrades is the MO that represents a firmware upgrade operation in Intersight. Creating it via POST with references to the target server and the Distributable image Moid schedules and triggers the upgrade workflow. Reference: <https://intersight.com/apidocs/apirefs/firmware/Upgrades/model/>
- **C.** firmware/Distributables represents the firmware image catalog entry; it does not have an Install action property that drives deployment. A separate firmware/Upgrades object is required to start an upgrade. Reference: <https://intersight.com/apidocs/apirefs/firmware/Distributables/model/>
- **D.** compute/RackUnits is the inventory MO for rack servers and does not expose an Upgrade action or a writable FirmwareVersion attribute. Firmware workflows are modeled separately under the firmware/ namespace. Reference: <https://intersight.com/apidocs/apirefs/compute/RackUnits/model/>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B350-601%20deb482b2%5D%20An%20engineer%20wants%20to%20automate%20firmware%20upgrades%20of%20UCS%20C-Ser&exam=350-601&question=deb482b2>)

</details>

## <a id="q-6747f22b"></a>Question 10 · ID 6747f22b

*Domain: Automation and Artificial Intelligence*

A PowerShell script must make several related Cisco UCS Manager configuration changes (VLAN create, vNIC template update, and service profile association) as a single atomic operation so that either all changes commit or none of them apply. Which UCS PowerTool construct must wrap the configuration cmdlets?

- **A.** Start-UcsTransaction before the changes, followed by Complete-UcsTransaction after them
- **B.** Set-UcsTransactional -Enable <span>$</span>true at the top of the script
- **C.** Invoke-UcsTransaction -ScriptBlock { ... } passing the cmdlets as a block
- **D.** Begin-UcsCommit at the start of the script and End-UcsCommit at the end

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** UCS PowerTool provides transaction support through Start-UcsTransaction and Complete-UcsTransaction. Changes queued between these cmdlets are sent to UCSM as one XML transaction; if any fail, UCSM rolls back the entire set. Reference: <https://developer.cisco.com/docs/ucs-dev-center-manager/cisco-ucs-powertool-suite-for-ucs-manager-cmdlet-reference/> Reference: <https://www.cisco.com/c/en/us/support/servers-unified-computing/ucs-manager/series.html>
- **B.** Set-UcsTransactional is not a valid PowerTool cmdlet. Transaction boundaries must be explicitly marked with Start-UcsTransaction and Complete-UcsTransaction. Reference: <https://www.cisco.com/c/en/us/support/servers-unified-computing/ucs-c-series-rack-servers/series.html>
- **C.** PowerTool does not expose an Invoke-UcsTransaction wrapper cmdlet. The canonical pattern uses paired Start-UcsTransaction and Complete-UcsTransaction calls.
- **D.** No such cmdlets exist in UCS PowerTool. Using them would throw 'command not found' errors and provide no atomicity.

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B350-601%206747f22b%5D%20A%20PowerShell%20script%20must%20make%20several%20related%20Cisco%20UCS%20Mana&exam=350-601&question=6747f22b>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Cisco. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← Cisco exams](../README.md) · [All exams](../../README.md)
