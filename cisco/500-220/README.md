[← Cisco exams](../README.md) · [All exams](../../README.md)

# Cisco 500-220: ECMS – Meraki Solutions — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [10 more free questions and the full practice exam](<https://nex-arc-learning.com/cisco/500-220>)

## <a id="q-f4a2deeb"></a>Question 1 · ID f4a2deeb

*Domain: Monitoring and Troubleshooting*

The change board requires that all stakeholders receive advance written warning before the scheduled maintenance-night firmware upgrade touches the warm-spare MX pair, the MS stack, and the MR access points, so that the reboots surprise no one. The engineer prefers to rely on the Meraki Dashboard's built-in behavior rather than send manual calendar invitations to every team. Which Dashboard capability satisfies this advance-warning requirement for an upcoming scheduled firmware upgrade?

- **A.** The Dashboard requires each administrator to subscribe to a per-device syslog stream and a NetFlow collector, which together emit a pre-upgrade record to every stakeholder a fixed number of hours before the scheduled reboot begins.
- **B.** The Dashboard posts a webhook only after the upgrade completes, which stakeholders must poll to learn that the change occurred.
- **C.** The Dashboard automatically sends administrators email notifications in advance of an upcoming scheduled firmware upgrade.
- **D.** The Dashboard relies on SNMPv3 traps generated the moment each device begins its reboot during the window.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Syslog and NetFlow export traffic and event data but are not the mechanism for advance firmware-upgrade warnings; the Dashboard handles that with built-in email notifications. Reference: <https://documentation.meraki.com/General_Administration/Firmware_Upgrades/Managing_Firmware_Upgrades>
- **B.** A post-completion webhook would not provide advance warning, and the Dashboard already issues advance email notice for scheduled upgrades. Reference: <https://documentation.meraki.com/General_Administration/Firmware_Upgrades/Managing_Firmware_Upgrades>
- **C.** When a firmware upgrade is scheduled, the Dashboard notifies administrators by email ahead of the change so they are aware of the planned reboot window before it executes. Reference: <https://documentation.meraki.com/General_Administration/Firmware_Upgrades/Managing_Firmware_Upgrades>
- **D.** A trap at reboot time is not advance notice, and SNMP is used for monitoring rather than firmware-change announcements. Reference: <https://documentation.meraki.com/General_Administration/Firmware_Upgrades/Managing_Firmware_Upgrades>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B500-220%20f4a2deeb%5D%20The%20change%20board%20requires%20that%20all%20stakeholders%20receive%20adva&exam=500-220&question=f4a2deeb>)

</details>

## <a id="q-2d9ed110"></a>Question 2 · ID 2d9ed110

*Domain: Cisco Meraki Cloud Management*

Why can a Cisco Meraki administrator manage MX, MS, and MR devices at a remote branch from anywhere on the internet without a site-to-site or admin VPN into that branch?

- **A.** Each device exposes its management interface on a public IP that the Dashboard reverse-proxies for administrators
- **B.** Administrators must first connect to a regional Meraki point-of-presence over SSL VPN before the Dashboard exposes the devices
- **C.** Devices automatically join the customer's corporate IPsec VPN so administrators reach them through that overlay
- **D.** Each device maintains an outbound encrypted tunnel to the cloud controller, so administrators reach devices indirectly through the Dashboard

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Meraki devices do not require or expose a public management interface; the cloud controller model relies on outbound connectivity from the device, not inbound access. Reference: <https://documentation.meraki.com/Architectures_and_Best_Practices/Cisco_Meraki_Best_Practice_Design/Meraki_Cloud_Architecture>
- **B.** No customer-side SSL VPN to a Meraki POP is required; Dashboard is reached as a normal HTTPS web application and proxies management actions to the device through its outbound tunnel. Reference: <https://documentation.meraki.com/Architectures_and_Best_Practices/Cisco_Meraki_Best_Practice_Design/Meraki_Cloud_Architecture>
- **C.** Administrative reachability does not depend on the customer's IPsec or Auto VPN overlay; even before any VPN is configured, a claimed device is manageable via Dashboard through its cloud tunnel. Reference: <https://documentation.meraki.com/Architectures_and_Best_Practices/Cisco_Meraki_Best_Practice_Design/Meraki_Cloud_Architecture>
- **D.** Because every Meraki device initiates an outbound, AES-encrypted management tunnel to the cloud, administrative changes flow from Dashboard down through that tunnel to the device, eliminating the need for inbound reachability or a separate admin VPN. Reference: <https://documentation.meraki.com/Architectures_and_Best_Practices/Cisco_Meraki_Best_Practice_Design/Meraki_Cloud_Architecture>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B500-220%202d9ed110%5D%20Why%20can%20a%20Cisco%20Meraki%20administrator%20manage%20MX%2C%20MS%2C%20and%20MR%20d&exam=500-220&question=2d9ed110>)

</details>

## <a id="q-61bed931"></a>Question 3 · ID 61bed931

*Domain: Monitoring and Troubleshooting*

After staged testing, the engineer establishes that rolling back MR firmware on one affected access point did not restore DHCP, while correcting the bridge-mode SSID's client VLAN tag immediately restored leases; the organization Change log shows that VLAN tag value changed at the moment the network was rebound to the per-network template, hours before the firmware upgrade ran. Which root-cause conclusion is best supported by this evidence?

- **A.** Both the firmware upgrade and the template rebind independently broke DHCP and each requires a separate fix
- **B.** The template rebind introduced VLAN drift that broke the bridged DHCP path, and the firmware upgrade was coincidental
- **C.** A rogue DHCP server appeared on the client VLAN at the same time as the upgrade
- **D.** The MR firmware upgrade regressed the access point's DHCP handling and the VLAN change merely masked the underlying defect that should still be escalated to TAC for a code-level fix and a fleet-wide downgrade scheduled during the next maintenance window

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Only the VLAN correction restored service and firmware rollback did nothing, so the firmware did not independently break DHCP and a dual root cause is unsupported. Reference: <https://documentation.meraki.com/Platform_Management/Dashboard_Administration/Design_and_Configure/Organizations_and_Networks/Managing_Multiple_Networks_with_Configuration_Templates>
- **B.** The single-variable tests show firmware rollback had no effect while the VLAN correction fixed it, and the Change log ties the VLAN change to the rebind preceding the upgrade, so template-induced VLAN drift is the cause and the firmware timing was coincidental. Reference: <https://documentation.meraki.com/Platform_Management/Dashboard_Administration/Design_and_Configure/Organizations_and_Networks/Managing_Multiple_Networks_with_Configuration_Templates>
- **C.** The fix was correcting the SSID's own VLAN tag, and the adjacent SSID on the same VLAN never failed, which is inconsistent with a rogue server poisoning that VLAN. Reference: <https://documentation.meraki.com/Wireless/Design_and_Configure/Configuration_Guides/Client_Addressing_and_Bridging/SSID_Modes_for_Client_IP_Assignment>
- **D.** Firmware rollback on an affected access point produced no change, which directly contradicts a firmware regression, so attributing the outage to a code defect is not supported by the evidence.

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B500-220%2061bed931%5D%20After%20staged%20testing%2C%20the%20engineer%20establishes%20that%20rolling%20&exam=500-220&question=61bed931>)

</details>

## <a id="q-0fa495f8"></a>Question 4 · ID 0fa495f8

*Domain: Monitoring and Troubleshooting*

The connection log shows a poorly roaming client associating with healthy signal strength on all three MR access points and 802.1X always succeeding, yet throughput collapses whenever the client roams into the zone served by the middle access point. Because the signal is reported as healthy, the specialist suspects RF but must separate a true low-signal coverage gap from heavy co-channel interference saturating that zone. Which Dashboard metric best makes this distinction?

- **A.** The location heatmap of estimated client positions in that coverage zone.
- **B.** Received signal strength (RSSI) reported on its own for the client on the client details page.
- **C.** The Security Center threat timeline, which correlates intrusion events, blocked URLs, and malware detections against the moments the client lost throughput in that part of the floor.
- **D.** Channel utilization on the middle access point's radio, which shows how much airtime is consumed by Wi-Fi traffic and non-Wi-Fi interference.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** The heatmap estimates where clients are, not how busy or noisy the channel is, so it cannot tell heavy interference apart from a low-signal gap. Reference: <https://documentation.meraki.com/General_Administration/Cross-Platform_Content/Meraki_Health_Overview/Meraki_Health_-_MR_Access_Point_Details>
- **B.** RSSI is already reported as healthy, so signal strength alone cannot explain the throughput loss; interference consumes airtime even when RSSI is strong, which RSSI does not capture. Reference: <https://documentation.meraki.com/Wireless/Design_and_Configure/Architecture_and_Best_Practices/Signal-to-Noise_Ratio_(SNR)_and_Wireless_Signal_Strength>
- **C.** Security Center analyzes security threats such as IPS hits and malware, none of which explains airtime contention or signal coverage, so it is the wrong tool for separating interference from a coverage gap. Reference: <https://documentation.meraki.com/General_Administration/Cross-Platform_Content/Meraki_Health_Overview/Meraki_Health_-_MR_Access_Point_Details>
- **D.** Because signal strength is already healthy, a coverage gap is unlikely; high channel utilization driven by Wi-Fi and non-Wi-Fi sources reveals airtime saturation and interference, which is the metric that distinguishes a congested cell from a weak-signal dead zone. Reference: <https://documentation.meraki.com/General_Administration/Cross-Platform_Content/Meraki_Health_Overview/Meraki_Health_-_MR_Access_Point_Details>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B500-220%200fa495f8%5D%20The%20connection%20log%20shows%20a%20poorly%20roaming%20client%20associating&exam=500-220&question=0fa495f8>)

</details>

## <a id="q-87094920"></a>Question 5 · ID 87094920

*Domain: Design*

The corporate SSID design specifies that every individual user must be capped at a fixed download and upload rate regardless of how many users are associated, rather than sharing a single aggregate ceiling spread across the whole SSID. Which traffic-shaping setting on the SSID meets this per-user requirement?

- **A.** A global per-network bandwidth limit set in the organization-wide shaping policy
- **B.** A custom traffic-shaping rule that matches all Layer 7 application categories and assigns them to a shared priority queue with DSCP tagging applied uniformly across every client on the SSID
- **C.** A per-SSID bandwidth limit configured under the SSID's traffic shaping
- **D.** A per-client bandwidth limit applied to the SSID or through its group policy

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** A network-wide limit constrains total usage across the network and is not a per-user cap, so individual users would still contend for a shared ceiling. Reference: <https://documentation.meraki.com/Platform_Management/Dashboard_Administration/Design_and_Configure/Architectures_and_Best_Practices/Cisco_Meraki_Best_Practice_Design/Global_Bandwidth_Limit_Considerations>
- **B.** Per-application shaping with shared queuing and DSCP marking prioritizes traffic types but does not impose a fixed bandwidth ceiling on each individual user. Reference: <https://documentation.meraki.com/Wireless/Operate_and_Maintain/How_Tos/Firewall_and_Traffic_Shaping/Traffic_and_Bandwidth_Shaping>
- **C.** A per-SSID limit caps the aggregate throughput of all clients combined, so each user's share falls as more clients associate - the opposite of a fixed per-user cap. Reference: <https://documentation.meraki.com/Platform_Management/Dashboard_Administration/Design_and_Configure/Architectures_and_Best_Practices/Cisco_Meraki_Best_Practice_Design/Global_Bandwidth_Limit_Considerations>
- **D.** A per-client bandwidth limit enforces the same fixed rate cap on each associated user independently, so the limit does not shrink as more users join - exactly the per-user behavior the design requires. Reference: <https://documentation.meraki.com/Wireless/Operate_and_Maintain/How_Tos/Firewall_and_Traffic_Shaping/Traffic_and_Bandwidth_Shaping>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B500-220%2087094920%5D%20The%20corporate%20SSID%20design%20specifies%20that%20every%20individual%20us&exam=500-220&question=87094920>)

</details>

## <a id="q-a156f964"></a>Question 6 · ID a156f964

*Domain: Design*

A network architect coming from a Cisco IOS background wants to design a 'floating static' on a branch MX where a backup static route to 10.90.0.0/16 stays inactive until the primary route fails, using a higher administrative distance on the backup. What is the correct design approach on the MX?

- **A.** Set the backup static route's administrative distance to 250 in the Dashboard under Security &amp; SD-WAN &gt; Addressing &amp; VLANs so that it is preferred only when the primary AD-1 route is withdrawn.
- **B.** Configure both routes with the same next hop and rely on the MX to automatically prefer the route with the lowest configured metric value, which defaults to 1 for the primary and 100 for backup routes.
- **C.** Mark the backup route as 'Advertised via VPN' so it is hidden from the local RIB until Auto VPN signals that the primary path is down across the overlay.
- **D.** The MX has no configurable administrative distance or metric on static routes; the architect must instead enable next-hop tracking on the primary route so it is removed from the routing table when the next hop stops responding.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** The Dashboard does not provide a per-route administrative distance setting on the MX; this control simply does not exist in the MX configuration model. Reference: <https://documentation.meraki.com/MX/Networks_and_Routing/MX_Addressing_and_VLANs>
- **B.** Static routes on the MX have no user-visible metric field, and there is no automatic primary-versus-backup metric assignment based on route order. Reference: <https://documentation.meraki.com/MX/Networks_and_Routing/MX_Addressing_and_VLANs>
- **C.** The 'Advertised via VPN' (VPN mode) toggle controls whether a prefix is shared into Auto VPN; it does not hide a route from the local RIB or implement a floating-static failover. Reference: <https://documentation.meraki.com/MX/Networks_and_Routing/MX_Addressing_and_VLANs>
- **D.** Meraki MX static routes do not expose a configurable AD or metric, so classic IOS-style floating static behavior is not available; failover between paths to the same destination is achieved by enabling 'Active as long as a device on the other side responds to ping' on the primary, which withdraws the route from the RIB on failure and lets the alternate path forward traffic. Reference: <https://documentation.meraki.com/MX/Networks_and_Routing/MX_Addressing_and_VLANs>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B500-220%20a156f964%5D%20A%20network%20architect%20coming%20from%20a%20Cisco%20IOS%20background%20wants&exam=500-220&question=a156f964>)

</details>

## <a id="q-2bbc4f78"></a>Question 7 · ID 2bbc4f78

*Domain: Implementation*

An administrator builds a group policy with a custom 50 Mbps per-client limit and manually applies it from the Clients list to one executive laptop on a WPA2-Enterprise SSID that already enforces a 20 Mbps per-client limit under Wireless &gt; Firewall &amp; Traffic Shaping. The administrator needs to confirm the rate the Dashboard will actually enforce for that single client and how the two configured per-client limits interact once the policy takes effect. Which outcome correctly describes the result for the executive's laptop on that SSID?

- **A.** The client is limited to 20 Mbps because when several per-client limits apply to the same client the Dashboard always enforces the lowest configured value as the most restrictive ceiling.
- **B.** The client is limited to 70 Mbps because the SSID limit and the group-policy limit are summed together.
- **C.** The client is limited to 20 Mbps because the SSID-wide limit applies to every associated client regardless of policy.
- **D.** The client is limited to 50 Mbps because the manually applied group policy overrides the SSID per-client limit.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** The Dashboard resolves conflicting per-client limits by specificity, not by selecting the numerically lowest value, so the more specific group policy wins even when its value is higher.
- **B.** Per-client bandwidth limits are not additive; only one effective limit applies to a client, determined by the most specific policy rather than by summation. Reference: <https://documentation.meraki.com/General_Administration/Cross-Platform_Content/Creating_and_Applying_Group_Policies>
- **C.** The SSID per-client limit is only the default applied when no more specific policy exists; a manually applied group policy supersedes it for the matched client. Reference: <https://documentation.meraki.com/MR/Encryption_and_Authentication>
- **D.** A manually applied group policy is the most specific layer in the Meraki bandwidth hierarchy and fully replaces the SSID/network per-client limit for matched clients, so the custom 50 Mbps value is enforced regardless of whether it is higher or lower than the SSID value. Reference: <https://documentation.meraki.com/MR>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B500-220%202bbc4f78%5D%20An%20administrator%20builds%20a%20group%20policy%20with%20a%20custom%2050%20Mbps&exam=500-220&question=2bbc4f78>)

</details>

## <a id="q-b9f56d58"></a>Question 8 · ID b9f56d58

*Domain: Cisco Meraki Cloud Management*

A company is provisioning 500 new corporate-owned iPads with supervised Systems Manager enrollment using Apple Automated Device Enrollment (ADE). Which sequence of steps describes the correct onboarding workflow?

- **A.** The administrator tethers each iPad to a Mac running Apple Configurator and pushes the Meraki enrollment profile and supervision identity individually to every device.
- **B.** Each user downloads the Systems Manager app from the App Store, signs in with corporate credentials, and accepts the supervision payload that appears in Settings.
- **C.** The administrator manually claims each iPad serial in the Systems Manager dashboard, emails an enrollment link, and the user installs the supervision profile through Safari.
- **D.** Device serials are added to Apple Business Manager, assigned to the Meraki MDM server token, and the user completes supervised enrollment via the Setup Assistant on first power-on.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Apple Configurator is a valid supervision path but it is the manual alternative to ADE; the scenario explicitly specifies ADE, which uses ABM assignment and Setup Assistant rather than per-device tethering. Reference: <https://documentation.meraki.com/Platform_Management/SM_-_Endpoint_Management/Install_and_Get_Started/Device_Enrollment/Enrolling_and_Supervising_iOS_Devices_using_Apple_Configurator_2.5_or_Later>
- **B.** iOS does not permit elevating an unsupervised, App-Store-enrolled device to supervised mode after the fact; supervision must be applied during initial setup via ADE or Apple Configurator. Reference: <https://documentation.meraki.com/Platform_Management/SM_-_Endpoint_Management/Install_and_Get_Started/Device_Enrollment/iOS_Enrollment>
- **C.** Email/URL enrollment cannot mark a device as supervised; supervision through ADE requires the ABM-to-MDM assignment plus Setup Assistant flow, not a Safari-installed profile.
- **D.** Apple ADE relies on serial numbers being registered to the organization in Apple Business Manager and assigned to a specific MDM server token; on first boot the iPad contacts Apple, downloads the assigned MDM enrollment URL, and is supervised through the built-in Setup Assistant. Reference: <https://documentation.meraki.com/SM>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B500-220%20b9f56d58%5D%20A%20company%20is%20provisioning%20500%20new%20corporate-owned%20iPads%20with&exam=500-220&question=b9f56d58>)

</details>

## <a id="q-821649fe"></a>Question 9 · ID 821649fe

*Domain: Implementation*

To move the overloaded auditorium MR off a congested channel during events, an engineer opens that single access point's radio settings and manually assigns a specific 5 GHz channel, while the rest of the campus continues to share one RF profile configured for automatic channel assignment. What is the effect of this per-AP manual channel override?

- **A.** The override is rejected unless the access point is first removed from the network-wide RF profile and placed into its own RF profile
- **B.** Only that radio stops participating in automatic channel selection; all other access points keep receiving automatic channel assignments from the RF profile
- **C.** Every access point sharing the RF profile switches to manual channel assignment and stops using automatic channel selection
- **D.** The manual channel is treated only as a preferred hint that automatic channel selection may replace at the next optimization run if it computes a lower-interference channel for that radio, so persistence is not guaranteed

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Per-AP channel overrides can be set directly on the radio without first creating or reassigning an RF profile. Reference: <https://documentation.meraki.com/Wireless/Operate_and_Maintain/User_Guides/Radio_Settings/RF_Profiles>
- **B.** A manual per-AP channel assignment pins that one radio and removes it from automatic channel selection, but it does not change behavior on any other AP, which continue to be optimized automatically under the shared RF profile. Reference: <https://documentation.meraki.com/Wireless/Design_and_Configure/Architecture_and_Best_Practices/Channel_Planning_Best_Practices>
- **C.** A per-AP override is scoped to that single radio and does not flip the entire profile or other APs into manual mode. Reference: <https://documentation.meraki.com/Wireless/Design_and_Configure/Architecture_and_Best_Practices/Channel_Planning_Best_Practices>
- **D.** A manual channel assignment is authoritative for that radio and is not overridden by automatic optimization; it persists until an administrator removes it. Reference: <https://documentation.meraki.com/Wireless/Design_and_Configure/Architecture_and_Best_Practices/Channel_Planning_Best_Practices>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B500-220%20821649fe%5D%20To%20move%20the%20overloaded%20auditorium%20MR%20off%20a%20congested%20channel&exam=500-220&question=821649fe>)

</details>

## <a id="q-5c17dfbe"></a>Question 10 · ID 5c17dfbe

*Domain: Design*

After pinning the outbound Direct Internet Access video traffic to the higher-capacity WAN1 with a flow preference, a designer is concerned that the inbound return packets could arrive on WAN2 and create asymmetric routing. Which statement correctly describes the return-path behavior for this internet flow?

- **A.** Return traffic arrives on WAN1 automatically, because the outbound flow is source-NATed to WAN1's public IP and the remote server replies to that address.
- **B.** Return traffic is chosen by the upstream ISP and cannot be made symmetric on the MX.
- **C.** The designer must create a mirrored inbound flow preference and a matching 1:1 NAT mapping on WAN2 so that return packets are explicitly redirected back to WAN1, otherwise the MX will accept the asymmetric reply and break the stateful session.
- **D.** Return traffic can arrive on either uplink, so a static route on WAN1 is required to force the replies back symmetrically.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** For Direct Internet Access, each uplink applies source NAT using its own public address, so a session that egresses WAN1 is seen by the server as originating from WAN1 and the reply returns on WAN1, preserving symmetry without extra configuration. Reference: <https://documentation.meraki.com/MX/Site-to-site_VPN/Meraki_Auto_VPN_-_Configuration_and_Troubleshooting>
- **B.** Symmetry is determined by which public IP the flow is NATed to, which the MX controls through the egress uplink, not by the ISP. Reference: <https://documentation.meraki.com/SASE_and_SD-WAN/MX/Design_and_Configure/Configuration_Guides/Firewall_and_Traffic_Shaping/MX_Load_Balancing_and_Flow_Preferences>
- **C.** Inbound return symmetry is handled by source NAT, not by mirrored preferences or 1:1 NAT mappings, so this elaborate configuration is unnecessary and does not reflect how the MX steers DIA return traffic. Reference: <https://documentation.meraki.com/MX/Site-to-site_VPN>
- **D.** Static routes do not control inbound internet replies; the source NAT address on the egress uplink already dictates the return path.

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B500-220%205c17dfbe%5D%20After%20pinning%20the%20outbound%20Direct%20Internet%20Access%20video%20traf&exam=500-220&question=5c17dfbe>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Cisco. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← Cisco exams](../README.md) · [All exams](../../README.md)
