[← Cisco exams](../README.md) · [All exams](../../README.md)

# Cisco 300-120: WLSI – Wireless Implementation — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [10 more free questions and the full practice exam](<https://nex-arc-learning.com/cisco/300-120>)

## <a id="q-93b638b4"></a>Question 1 · ID 93b638b4

*Domain: Multicast*

An engineer configures an mDNS service policy on a Cisco Catalyst 9300 service-peer but notices that the mDNS-SD cache shows entries that never refresh and remain stale for long periods even though the service providers are still online. Which feature should be tuned so the gateway periodically re-queries advertised service instances to keep the cache current?

- **A.** Service-instance rate limit
- **B.** Trust mode on the access port
- **C.** mDNS query response suppression
- **D.** mDNS active-query timer

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** The service-instance rate limit caps the number of service instances accepted per service type to prevent flooding; it does not refresh existing cache entries. Reference: <https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9300/software/release/17-3/configuration_guide/bonjour/b_173_bonjour_9300_cg/configuring_local_area_bonjour_in_multicast_mode.html>
- **B.** Trust mode controls whether mDNS packets received on an interface are processed by the gateway; it does not influence cache refresh behavior. Reference: <https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9300/software/release/17-3/configuration_guide/bonjour/b_173_bonjour_9300_cg/configuring_local_area_bonjour_in_multicast_mode.html>
- **C.** Query suppression limits how often duplicate query responses are sent to clients; it does not cause the gateway to actively re-query providers. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/ip-addressing/b-ip-addressing/m_dns-serv-disc-gtw.html>
- **D.** The active-query timer makes the mDNS gateway periodically send out unsolicited mDNS queries for the configured service types, so cached entries are refreshed and aged out promptly when providers go offline; the default is 30 minutes and is tunable per service-list. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/ip-addressing/b-ip-addressing/m_dns-serv-disc-gtw.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-120%2093b638b4%5D%20An%20engineer%20configures%20an%20mDNS%20service%20policy%20on%20a%20Cisco%20Cat&exam=300-120&question=93b638b4>)

</details>

## <a id="q-632a6557"></a>Question 2 · ID 632a6557

*Domain: Location Services*

During design review, a stakeholder asks the engineer to clarify the practical difference between Cisco FastLocate and Cisco Hyperlocation, since both are presented as improvements over basic RSSI location for a retail analytics use case that needs about one-meter accuracy. Which statement most accurately distinguishes the two technologies?

- **A.** Both FastLocate and Hyperlocation rely solely on Angle-of-Arrival hardware, and they differ only in how often the controller polls the antenna module for phase data
- **B.** FastLocate boosts the location refresh rate using RSSI from data packets but does not improve accuracy, whereas Hyperlocation adds Angle-of-Arrival hardware to reach about one meter
- **C.** FastLocate provides one-meter accuracy without extra hardware, while Hyperlocation only adds a faster refresh rate on top of the same RSSI calculation used by FastLocate and offers no accuracy benefit in a retail aisle
- **D.** Hyperlocation works only with BLE beacons while FastLocate works only with Wi-Fi clients, so the two cannot be combined in one deployment

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** FastLocate is RSSI-based and does not use Angle-of-Arrival hardware, so this distinction is incorrect. Reference: <https://www.cisco.com/c/en/us/td/docs/wireless/mse/10-6/cmx_config/b_cg_cmx106/the_cisco_cmx_detect_and_locate_service.html>
- **B.** FastLocate increases data-point frequency from RSSI while keeping roughly ten-meter accuracy; Hyperlocation adds the Angle-of-Arrival antenna module to achieve approximately one meter. Reference: <https://www.cisco.com/c/en/us/td/docs/wireless/spaces/detect-and-locate/b-cisco-cle/m_fastlocate.html>
- **C.** FastLocate stays at RSSI-level accuracy and Hyperlocation is the technology that improves accuracy to one meter via Angle-of-Arrival, so this reverses the roles. Reference: <https://www.cisco.com/c/en/us/td/docs/wireless/controller/technotes/8-0/CMX_FastLocate_DG/b_CMX-FastLocate-DG.html>
- **D.** Hyperlocation tracks Wi-Fi clients via Angle-of-Arrival and can also integrate BLE, so this distinction is inaccurate. Reference: <https://www.cisco.com/c/en/us/td/docs/wireless/controller/technotes/8-1/Halo-DG/b_hyperlocation-deployment-guide.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-120%20632a6557%5D%20During%20design%20review%2C%20a%20stakeholder%20asks%20the%20engineer%20to%20cla&exam=300-120&question=632a6557>)

</details>

## <a id="q-c02bb0d4"></a>Question 3 · ID c02bb0d4

*Domain: FlexConnect*

On a Catalyst 9800, an engineer enables OfficeExtend in a Flex Profile and applies a split-tunnel ACL so a teleworker's home devices remain reachable. After the ACL is matched, which outcome does split tunneling produce for the OEAP client traffic?

- **A.** All client traffic is tunneled to the controller and the ACL only filters which VLANs are advertised
- **B.** Traffic matching the permit entries is tunneled to the controller, while all unmatched traffic is dropped at the OEAP before it can reach the home network or the corporate data center over the CAPWAP path
- **C.** All client traffic is switched locally regardless of the ACL once OfficeExtend is enabled
- **D.** Traffic matching the permit entries is switched locally at the OEAP, while all other traffic is tunneled to the controller over CAPWAP

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Split tunneling forwards ACL-matched traffic locally rather than tunneling everything, and it is not a VLAN advertisement filter. Reference: <https://www.cisco.com/c/en/us/td/docs/wireless/controller/9800/17-9/config-guide/b_wl_17_9_cg/m_vewlc_flex_connect.html>
- **B.** Split tunneling does not drop unmatched traffic; permitted traffic is switched locally and the rest is tunneled, not the reverse. Reference: <https://www.cisco.com/c/en/us/td/docs/wireless/controller/9800/17-9/config-guide/b_wl_17_9_cg/m_vewlc_flex_connect.html>
- **C.** Enabling OfficeExtend does not blanket-switch all traffic locally; the split-tunnel ACL selectively determines local versus tunneled flows.
- **D.** Split tunneling locally switches ACL-permitted local-LAN/printer flows at the OEAP and tunnels everything else, such as corporate SSID traffic, back to the 9800. Reference: <https://www.cisco.com/c/en/us/support/wireless/catalyst-9800-series-wireless-controllers/products-installation-and-configuration-guides-list.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-120%20c02bb0d4%5D%20On%20a%20Catalyst%209800%2C%20an%20engineer%20enables%20OfficeExtend%20in%20a%20Fl&exam=300-120&question=c02bb0d4>)

</details>

## <a id="q-20fc2794"></a>Question 4 · ID 20fc2794

*Domain: QoS on a Wireless Network*

With the default WMM EDCA parameters loaded on a Cisco AP radio for 802.11a/g, which Access Category is allocated the largest TXOP limit, allowing the AP or a client to burst multiple frames within a single transmission opportunity?

- **A.** AC\_VO (Voice)
- **B.** AC\_BE (Best Effort)
- **C.** AC\_BK (Background)
- **D.** AC\_VI (Video)

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** AC\_VO is given the smallest CWmin/AIFSN for fastest channel access, but its default TXOP (1.504 ms) is shorter than AC\_VI's. Reference: <https://www.cisco.com/c/en/us/td/docs/wireless/controller/8-10/config-guide/b_cg810/wireless_quality_of_service.html>
- **B.** Best Effort uses a default TXOP limit of 0, meaning a single-frame transmission opportunity per win. Reference: <https://www.cisco.com/c/en/us/td/docs/wireless/controller/8-10/config-guide/b_cg810/wireless_quality_of_service.html>
- **C.** Background also uses a default TXOP limit of 0 and the largest contention window, the opposite of bursting. Reference: <https://www.cisco.com/c/en/us/td/docs/wireless/controller/8-10/config-guide/b_cg810/wireless_quality_of_service.html>
- **D.** Default WMM TXOP limits set AC\_VI to 3.008 ms (the largest non-zero value) so that video bursts can carry multiple aggregated frames per TXOP, while AC\_VO uses a shorter TXOP of 1.504 ms and AC\_BE/AC\_BK use 0 (single-frame).

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-120%2020fc2794%5D%20With%20the%20default%20WMM%20EDCA%20parameters%20loaded%20on%20a%20Cisco%20AP%20ra&exam=300-120&question=20fc2794>)

</details>

## <a id="q-a9516e6b"></a>Question 5 · ID a9516e6b

*Domain: Monitoring*

A scheduled Client experience report in Cisco Catalyst Center 2.3.x repeatedly flags users who keep their association with one AP even when a stronger neighbor AP is available, which manifests as poor throughput rather than as a roaming-time SLA breach. Which Assurance issue type identifies this specific behavior so the engineer can act on it?

- **A.** Sticky Client wireless issue
- **B.** Excessive Time to Onboard Wireless Clients issue
- **C.** AAA Server Unreachable issue
- **D.** Rogue on Wire classification

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Assurance raises a dedicated Sticky Client issue when a client remains associated to an AP at low RSSI while a significantly stronger neighbor is available, distinguishing it from roaming-time anomalies and onboarding failures. Reference: <https://www.cisco.com/c/en/us/td/docs/cloud-systems-management/network-automation-and-management/catalyst-center-assurance/2-3-7/b_cisco_catalyst_assurance_2_3_7_ug/b_cisco_catalyst_assurance_2_3_6_ug_chapter_01001.html>
- **B.** This issue tracks association-to-DHCP-completion time; it does not describe a client refusing to roam from a weak AP. Reference: <https://www.cisco.com/c/en/us/td/docs/cloud-systems-management/network-automation-and-management/catalyst-center-assurance/2-3-7/b_cisco_catalyst_assurance_2_3_7_ug/b_cisco_catalyst_assurance_2_3_6_ug_chapter_01001.html>
- **C.** AAA Server Unreachable indicates RADIUS reachability failure at authentication time; it has no relationship to post-association sticky behavior. Reference: <https://www.cisco.com/c/en/us/td/docs/cloud-systems-management/network-automation-and-management/catalyst-center-assurance/2-3-7/b_cisco_catalyst_assurance_2_3_7_ug/b_cisco_catalyst_assurance_2_3_6_ug_chapter_01001.html>
- **D.** Rogue on Wire is a rogue-AP classification, unrelated to legitimate-client roaming behavior.

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-120%20a9516e6b%5D%20A%20scheduled%20Client%20experience%20report%20in%20Cisco%20Catalyst%20Cente&exam=300-120&question=a9516e6b>)

</details>

## <a id="q-c0b8890a"></a>Question 6 · ID c0b8890a

*Domain: Monitoring*

A wireless engineer must visualize coverage-gap trends, including areas of low RSSI and high client SNR drop, on the actual building floor plans inside Cisco Catalyst Center 2.3.7. Which feature should be used to overlay this RF data on the imported maps?

- **A.** Topology view in the Provision workflow
- **B.** Wireless Heatmap on the Network Hierarchy floor map
- **C.** Command Runner for show ap dot11 5ghz summary
- **D.** Application Health dashboard in Assurance

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Topology view shows logical Layer 2/3 connectivity between devices; it does not render RF coverage on floor maps. Reference: <https://www.cisco.com/c/en/us/td/docs/cloud-systems-management/network-automation-and-management/catalyst-center/2-3-7/user_guide/b_cisco_catalyst_center_user_guide_237/m_design-the-network-hierarchy.html>
- **B.** Catalyst Center renders an RF heatmap on the imported floor map using AP location and radio data, allowing the engineer to visualize coverage holes and signal-strength distribution per band. Reference: <https://www.cisco.com/c/en/us/td/docs/cloud-systems-management/network-automation-and-management/catalyst-center/2-3-7/user_guide/b_cisco_catalyst_center_user_guide_237/m_design-the-network-hierarchy.html>
- **C.** Command Runner returns CLI output text from devices; it cannot overlay RF metrics on a floor plan. Reference: <https://www.cisco.com/c/en/us/td/docs/cloud-systems-management/network-automation-and-management/catalyst-center/2-3-7/user_guide/b_cisco_catalyst_center_user_guide_237/b_cisco_dna_center_ug_2_3_7_chapter_0111.html>
- **D.** Application Health visualizes application performance metrics; it has no spatial RF visualization. Reference: <https://www.cisco.com/c/en/us/td/docs/cloud-systems-management/network-automation-and-management/catalyst-center-assurance/2-3-7/b_cisco_catalyst_assurance_2_3_7_ug.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-120%20c0b8890a%5D%20A%20wireless%20engineer%20must%20visualize%20coverage-gap%20trends%2C%20incl&exam=300-120&question=c0b8890a>)

</details>

## <a id="q-a7ad3ce7"></a>Question 7 · ID a7ad3ce7

*Domain: Advanced Location Services*

On a Cisco Catalyst Center 2.3.x deployment, an engineer enabled aWIPS but the Rogue and aWIPS dashboard shows zero off-channel attack detections at a specific building, even though APs at that site are healthy. Which AP mode change at that site enables full off-channel scanning so that aWIPS can detect attacks across all channels?

- **A.** Convert selected APs at the site to bridge mode
- **B.** Convert selected APs at the site to sniffer mode
- **C.** Convert selected APs at the site to monitor mode
- **D.** Convert selected APs at the site to FlexConnect mode

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Bridge (mesh) mode is for mesh AP backhaul links and does not perform aWIPS signature scanning. Reference: <https://www.cisco.com/c/en/us/td/docs/wireless/controller/9800/17-12/config-guide/b_wl_17_12_cg/m_mesh_ewlc.html>
- **B.** Sniffer mode forwards captured 802.11 frames to a remote analyzer for packet capture; it does not feed aWIPS signature detection on the WLC/Catalyst Center. Reference: <https://www.cisco.com/c/en/us/td/docs/wireless/controller/9800/17-12/config-guide/b_wl_17_12_cg/m-sniffer-cg.html>
- **C.** Monitor-mode APs do not serve clients and continuously scan all channels in both 2.4 GHz and 5 GHz bands, providing the off-channel coverage aWIPS needs to detect attacks beyond the AP's serving channel. Reference: <https://www.cisco.com/c/en/us/td/docs/cloud-systems-management/network-automation-and-management/catalyst-center-rogue-management-application/2-3-7/quick-start-guide/b_rogue_management_qsg_2_3_7/m_rogue_management_and_awips_workflow.html>
- **D.** FlexConnect mode controls local/central switching at branches; it does not enable dedicated off-channel aWIPS scanning.

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-120%20a7ad3ce7%5D%20On%20a%20Cisco%20Catalyst%20Center%202.3.x%20deployment%2C%20an%20engineer%20ena&exam=300-120&question=a7ad3ce7>)

</details>

## <a id="q-3e101c72"></a>Question 8 · ID 3e101c72

*Domain: Device Hardening*

An administrator wants ISE 3.x to grant read-write access to senior operators and read-only access to junior operators when they log in to a Cisco AireOS 5520 WLC via RADIUS. Which RADIUS attribute and values must the ISE authorization profile return to the WLC?

- **A.** Tunnel-Private-Group-ID with values ADMIN and READONLY for the two roles
- **B.** Service-Type = Administrative (6) for read-write and Service-Type = NAS-Prompt (7) for read-only
- **C.** cisco-av-pair = 'shell:priv-lvl=15' for read-write and 'shell:priv-lvl=1' for read-only
- **D.** Airespace-ACL-Name attribute mapping read-write and read-only profiles

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Tunnel-Private-Group-ID is used for dynamic VLAN assignment to wireless clients, not to convey administrative access levels. Reference: <https://www.cisco.com/c/en/us/td/docs/wireless/controller/8-10/config-guide/b_cg810/aaa_administration.html>
- **B.** AireOS maps the standard RADIUS Service-Type attribute to GUI/CLI privileges: a value of Administrative grants read-write management, while NAS-Prompt restricts the session to read-only/monitor access. Reference: <https://www.cisco.com/c/en/us/support/docs/wireless-mobility/wlan-security/71989-manage-wlc-users-radius.html>
- **C.** The shell:priv-lvl AV-pair is honored on IOS XE platforms (Catalyst 9800) for privilege levels, but AireOS does not interpret it for management user roles. Reference: <https://www.cisco.com/c/en/us/support/docs/wireless/catalyst-9800-series-wireless-controllers/214490-configure-radius-and-tacacs-for-gui-and.html>
- **D.** Airespace-ACL-Name applies a named WLC ACL to a wireless client session; it does not assign management user roles. Reference: <https://www.cisco.com/c/en/us/td/docs/wireless/controller/8-10/config-guide/b_cg810/aaa_administration.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-120%203e101c72%5D%20An%20administrator%20wants%20ISE%203.x%20to%20grant%20read-write%20access%20to&exam=300-120&question=3e101c72>)

</details>

## <a id="q-5e5840b4"></a>Question 9 · ID 5e5840b4

*Domain: Security for Wireless Client Connectivity*

On a Cisco Catalyst 9800 WLC, an 802.1X WLAN points to Cisco ISE 3.x for authentication, but ISE shows no profiling data for connected wireless clients and posture cannot be enforced. Which configuration on the WLC must be added so ISE receives the data needed for profiling and session tracking?

- **A.** Enable AVC with NetFlow export on the WLAN pointing to the ISE PSN
- **B.** Enable HTTP profiling probe on the WLC and disable RADIUS accounting
- **C.** Configure mDNS gateway on the WLAN to forward Bonjour traffic to ISE
- **D.** Enable RADIUS accounting on the Policy Profile pointing to the same ISE server group

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** AVC and NetFlow export application-visibility data to a collector; ISE profiling depends on RADIUS accounting and probes, not on NetFlow streams from the WLC. Reference: <https://www.cisco.com/c/en/us/td/docs/wireless/controller/9800/17-10/config-guide/b_wl_17_10_cg/m_avc_ewlc.html>
- **B.** Disabling RADIUS accounting removes the very session context ISE needs; the HTTP probe runs on ISE itself, not on the WLC. Reference: <https://www.cisco.com/c/en/us/td/docs/security/ise/3-3/admin_guide/b_ise_admin_3_3/b_ISE_admin_33_asset_visibility.html>
- **C.** mDNS gateway forwards service-discovery traffic between VLANs for client services such as AirPlay; it has no role in ISE profiling.
- **D.** ISE relies on RADIUS accounting Start/Interim/Stop records (with Framed-IP-Address and other attributes) to build the endpoint session and feed the profiler; without accounting enabled on the Policy Profile, ISE has no live session for profiling or posture. Reference: <https://www.cisco.com/c/en/us/td/docs/wireless/controller/9800/17-10/config-guide/b_wl_17_10_cg/m_radius_accounting.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-120%205e5840b4%5D%20On%20a%20Cisco%20Catalyst%209800%20WLC%2C%20an%20802.1X%20WLAN%20points%20to%20Cisco&exam=300-120&question=5e5840b4>)

</details>

## <a id="q-ea7c4e1b"></a>Question 10 · ID ea7c4e1b

*Domain: Security for Wireless Client Connectivity*

On a Cisco Catalyst 9800 running IOS XE 17.12, the policy profile attached to the corporate WLAN has a default IPv4 ACL named CORP\_DEFAULT. After 802.1X authentication, Cisco ISE 3.x returns a per-user dACL named ENG\_DACL, and AAA override is enabled on the policy profile. Which ACL is enforced for the authenticated wireless client?

- **A.** Both CORP\_DEFAULT and ENG\_DACL are concatenated and traffic must match both
- **B.** CORP\_DEFAULT is enforced because locally configured ACLs always win over RADIUS attributes
- **C.** ENG\_DACL replaces CORP\_DEFAULT for that client session because AAA override takes precedence
- **D.** All client traffic is denied because a session cannot have two ACLs assigned simultaneously

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** The Catalyst 9800 does not concatenate AAA-pushed and policy-profile ACLs; only one ACL per direction is bound to the client session at a time. Reference: <https://www.cisco.com/c/en/us/td/docs/wireless/controller/9800/17-12/config-guide/b_wl_17_12_cg/m_conf_ipv4_acl_ewlc.html>
- **B.** Locally configured defaults do not override AAA attributes when AAA override is enabled; the override flag is exactly what allows ISE values to take precedence. Reference: <https://www.cisco.com/c/en/us/td/docs/wireless/controller/9800/17-12/config-guide/b_wl_17_12_cg/m_dACL.html>
- **C.** With AAA override enabled, attributes returned by ISE for an individual session override the policy-profile defaults, so the per-user dACL ENG\_DACL is bound to the client and CORP\_DEFAULT is not evaluated for that client. Reference: <https://www.cisco.com/c/en/us/td/docs/wireless/controller/9800/17-12/config-guide/b_wl_17_12_cg/m_dACL.html>
- **D.** The session is not denied; the controller resolves the conflict by applying the AAA-pushed dACL when override is permitted. Reference: <https://www.cisco.com/c/en/us/td/docs/wireless/controller/9800/17-12/config-guide/b_wl_17_12_cg/m_dACL.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-120%20ea7c4e1b%5D%20On%20a%20Cisco%20Catalyst%209800%20running%20IOS%20XE%2017.12%2C%20the%20policy%20pr&exam=300-120&question=ea7c4e1b>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Cisco. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← Cisco exams](../README.md) · [All exams](../../README.md)
