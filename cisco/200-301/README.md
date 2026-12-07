[← Cisco exams](../README.md) · [All exams](../../README.md)

# Cisco 200-301: CCNA — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [10 more free questions and the full practice exam](<https://nex-arc-learning.com/cisco/200-301>)

## <a id="q-2f078349"></a>Question 1 · ID 2f078349

*Domain: IP Connectivity*

A network engineer configures the following on a Cisco ISR 4000 router: router ospf 1 ; network 10.10.10.0 0.0.0.255 area 0 ; passive-interface GigabitEthernet0/1. Interface GigabitEthernet0/1 has IP address 10.10.10.1/24. What is the effect of the passive-interface command on this OSPF-enabled interface?

- **A.** OSPF advertises the 10.10.10.0/24 subnet in LSAs but suppresses Hello packets on GigabitEthernet0/1, preventing neighbor formation.
- **B.** OSPF advertises the 10.10.10.0/24 subnet and forms neighbor adjacencies normally but blocks LSA flooding through that interface.
- **C.** OSPF continues sending Hello packets on GigabitEthernet0/1 but filters all incoming OSPF protocol packets from neighboring routers.
- **D.** OSPF removes GigabitEthernet0/1 from the OSPF process entirely, and the 10.10.10.0/24 subnet is no longer advertised in any LSA.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** The passive-interface command stops OSPF Hello packet transmission on the specified interface while still including the interface subnet in the router LSA advertisements. Because no Hellos are sent, no neighbor adjacency can form on that interface, making it appropriate for networks connected to end hosts or other non-OSPF segments. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/iproute_ospf/configuration/xe-16/iro-xe-16-book/iro-cfg.html>
- **B.** This describes route filtering behavior, not passive-interface functionality. A passive interface prevents adjacency formation entirely by suppressing Hello packets. It does not allow adjacencies to form while restricting LSA exchange through the link. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/iproute_ospf/configuration/xe-16/iro-xe-16-book/iro-cfg.html>
- **C.** A passive interface completely suppresses outgoing Hello packet transmission rather than selectively filtering incoming packets. There is no one-directional filtering behavior with the passive-interface command; it fully prevents the Hello exchange needed for neighbor discovery on that interface. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/iproute_ospf/configuration/xe-16/iro-xe-16-book/iro-cfg.html>
- **D.** The passive-interface command does not remove the interface from the OSPF process or stop prefix advertisement. The network statement still matches the interface and its subnet continues to appear as a stub network in the router type 1 LSA. Only the Hello protocol operation is suppressed on that interface. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/iproute_ospf/configuration/xe-16/iro-xe-16-book/iro-cfg.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B200-301%202f078349%5D%20A%20network%20engineer%20configures%20the%20following%20on%20a%20Cisco%20ISR%204&exam=200-301&question=2f078349>)

</details>

## <a id="q-a438f69d"></a>Question 2 · ID a438f69d

*Domain: Network Fundamentals*

In the show interfaces command output on a Cisco Catalyst switch, what does the 'runts' counter represent?

- **A.** Frames dropped because the interface input hardware buffer was full when they arrived at the port
- **B.** Received frames with a valid length between 64 and 1518 bytes but with a failed Frame Check Sequence
- **C.** Received frames smaller than the IEEE 802.3 minimum of 64 bytes
- **D.** Received frames exceeding the maximum 1518-byte standard Ethernet frame size

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Frames dropped due to input buffer exhaustion are tracked by the 'overrun' and 'no buffer' counters, not the runts counter. Overruns occur when the interface receives frames faster than the hardware can process them, while no buffer indicates system-level buffer exhaustion, both independent of frame size. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/interface/command/ir-cr-book/ir-s2.html>
- **B.** Frames that are correctly sized but fail the FCS/CRC check are counted by the 'CRC' counter, not the 'runts' counter. The CRC counter specifically tracks frames that pass size validation but have corrupted data detected through the cyclic redundancy check calculation. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/interface/command/ir-cr-book/ir-s2.html>
- **C.** In Cisco IOS, the runts counter counts received frames that are smaller than the minimum Ethernet frame size of 64 bytes. Common causes include collision fragments from half-duplex links, a duplex mismatch where the full-duplex side receives truncated frames, or a malfunctioning NIC on the sending device. The runts counter is included in the total input errors sum. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/interface/command/ir-cr-book/ir-s2.html>
- **D.** Frames exceeding the maximum Ethernet frame size of 1518 bytes (or 1522 with an 802.1Q tag) are counted by the 'giants' counter, not the 'runts' counter. Runts and giants represent opposite size violations: runts are undersized frames below 64 bytes, while giants are oversized frames above the maximum allowed size. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/interface/command/ir-cr-book/ir-s2.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B200-301%20a438f69d%5D%20In%20the%20show%20interfaces%20command%20output%20on%20a%20Cisco%20Catalyst%20sw&exam=200-301&question=a438f69d>)

</details>

## <a id="q-edbd1c0d"></a>Question 3 · ID edbd1c0d

*Domain: Network Access*

A network engineer enables LAG on a Cisco WLC connecting to a Catalyst 9300 switch using four Gigabit Ethernet links. What must be configured on the Catalyst switch to support this connection?

- **A.** A port-channel configured as an 802.1Q trunk with the four interfaces as members
- **B.** Four separate trunk ports operating independently without any port-channel bundling configuration
- **C.** A port-channel bundle using PAgP desirable mode for automatic negotiation with the WLC LAG interface
- **D.** Four independent access ports each assigned to the WLC management VLAN

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** When LAG is enabled on the WLC, the connecting switch must have a corresponding port-channel bundle configured with matching member ports. The port-channel interface must also be set as an 802.1Q trunk to carry tagged VLAN traffic for the WLC management and WLAN dynamic interfaces. Reference: <https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9300/software/release/17.6/configuration_guide/lag/b_176_lag_9300_cg.html>
- **B.** Although individual trunks can carry multiple VLANs, four independent trunks without a port-channel bundle do not match the LAG on the WLC side. Both the switch and WLC must agree on port-channel membership for the aggregation to form and operate correctly. Reference: <https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9300/software/release/17.6/configuration_guide/lag/b_176_lag_9300_cg.html>
- **C.** PAgP is a Cisco-proprietary EtherChannel negotiation protocol designed for switch-to-switch links. Cisco WLCs do not support PAgP; the Catalyst 9800 uses standard LACP for negotiation, while AireOS WLCs require static on mode on the switch side. Reference: <https://www.cisco.com/c/en/us/td/docs/wireless/controller/9800/17-6/config-guide/b_wl_17_6_cg/m-lag.html>
- **D.** Individual access ports do not form a logical aggregate channel and each carries only a single VLAN. This configuration fails to match the LAG bundle on the WLC, causes port-channel negotiation failures, and prevents multi-VLAN traffic from reaching the controller. Reference: <https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9300/software/release/17.6/configuration_guide/lag/b_176_lag_9300_cg.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B200-301%20edbd1c0d%5D%20A%20network%20engineer%20enables%20LAG%20on%20a%20Cisco%20WLC%20connecting%20to%20&exam=200-301&question=edbd1c0d>)

</details>

## <a id="q-68456afe"></a>Question 4 · ID 68456afe

*Domain: Network Access*

Which statement correctly describes the Cisco Meraki cloud-managed wireless architecture?

- **A.** Meraki APs are configured and monitored through a cloud-hosted Dashboard without requiring an on-premises wireless LAN controller.
- **B.** Meraki APs use CAPWAP tunnels to forward both management and client data traffic to the cloud Dashboard for centralized processing and switching.
- **C.** Meraki APs require a locally installed Cisco Catalyst 9800 WLC to translate cloud Dashboard policies into device-specific wireless configurations.
- **D.** Meraki APs function as autonomous access points that independently manage their own configuration without any centralized management platform or external connectivity.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** In the Cisco Meraki architecture, all devices are managed through a cloud-hosted software platform known as the Meraki Dashboard, which provides centralized configuration, monitoring, and troubleshooting through a single pane of glass. No on-premises WLC is needed because the cloud Dashboard serves as the management platform. Reference: <https://documentation.meraki.com/Wireless>
- **B.** Meraki APs do not use CAPWAP; that protocol is specific to lightweight APs communicating with WLCs. Additionally, Meraki client data traffic is switched locally by the AP rather than being tunneled to the cloud. Only management plane traffic communicates with the Meraki cloud Dashboard. Reference: <https://documentation.meraki.com/Wireless>
- **C.** Meraki APs communicate directly with the Meraki cloud Dashboard and do not require any on-premises wireless LAN controller for policy translation. The Cisco Catalyst 9800 WLC is part of a separate controller-based architecture that uses CAPWAP with lightweight APs, not Meraki devices. Reference: <https://www.cisco.com/c/en/us/products/wireless/catalyst-9800-series-wireless-controllers/index.html>
- **D.** This describes the autonomous AP model, not Meraki. Autonomous APs are self-contained with locally managed configurations. Meraki APs specifically rely on the cloud-hosted Meraki Dashboard for centralized configuration delivery and ongoing management, requiring internet connectivity for management functions. Reference: <https://documentation.meraki.com/Wireless>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B200-301%2068456afe%5D%20Which%20statement%20correctly%20describes%20the%20Cisco%20Meraki%20cloud-m&exam=200-301&question=68456afe>)

</details>

## <a id="q-70f2a617"></a>Question 5 · ID 70f2a617

*Domain: Network Fundamentals*

An engineer uses the command 'copy tftp: flash:' to download an IOS image to a Cisco Catalyst 9200 switch over a WAN link. Although TFTP uses connectionless UDP as its transport, the file transfers completely. How does TFTP ensure reliable delivery?

- **A.** TFTP relies solely on the UDP checksum field to detect errors and provides no retransmission capability for lost datagrams
- **B.** TFTP uses a lock-step acknowledgment where each data block must be acknowledged before the next is sent
- **C.** TFTP transparently switches from UDP to TCP after the initial connection is established on UDP port 69 to guarantee delivery
- **D.** TFTP implements a sliding window protocol at the application layer that allows multiple unacknowledged blocks to be in transit simultaneously

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** While UDP checksums detect corruption within individual datagrams, TFTP also implements its own acknowledgment and retransmission mechanism at the application layer. Without this stop-and-wait scheme, any lost datagrams during an IOS image transfer would result in an incomplete or corrupted file on the switch. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/sys-image-mgmt/configuration/xe-17/sysimgmgmt-xe-17-book.html>
- **B.** Although TFTP uses connectionless UDP, it implements its own application-layer reliability through a stop-and-wait (lock-step) mechanism defined in RFC 1350. Each 512-byte data block requires an acknowledgment before the next block is transmitted, and unacknowledged blocks are retransmitted after a timeout. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/sys-image-mgmt/configuration/xe-17/sysimgmgmt-xe-17-book.html>
- **C.** TFTP does not switch to TCP at any point during the file transfer. The entire transfer process, from the initial request on UDP port 69 through all subsequent data and acknowledgment exchanges on dynamically assigned UDP ports, remains exclusively over UDP throughout. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/sys-image-mgmt/configuration/xe-17/sysimgmgmt-xe-17-book.html>
- **D.** TFTP does not use a sliding window mechanism. Its stop-and-wait (lock-step) design permits only one outstanding unacknowledged data block at a time. While this makes TFTP slower than protocols using sliding windows, it greatly simplifies the implementation since no packet reordering is required. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/sys-image-mgmt/configuration/xe-17/sysimgmgmt-xe-17-book.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B200-301%2070f2a617%5D%20An%20engineer%20uses%20the%20command%20'copy%20tftp%3A%20flash%3A'%20to%20download&exam=200-301&question=70f2a617>)

</details>

## <a id="q-f1781a21"></a>Question 6 · ID f1781a21

*Domain: Security Fundamentals*

Which statement correctly describes the role of a crypto map in a Cisco IOS site-to-site IPsec VPN configuration?

- **A.** It configures the ESP encapsulation mode as either tunnel or transport and defines the outer IP header addressing
- **B.** It associates the IPsec peer, transform set, and traffic-matching ACL, and is applied to an interface
- **C.** It generates the Diffie-Hellman public and private key pair required for the IKE key exchange process
- **D.** It defines the IKE Phase 1 encryption, hash, DH group, and authentication method for ISAKMP negotiation

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** The ESP encapsulation mode defaults to tunnel and can be changed within the transform set configuration using the 'mode' subcommand, not within the crypto map itself. The crypto map does not directly configure ESP encapsulation modes or outer header addressing. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/sec_conn_vpnips/configuration/xe-16/sec-sec-for-vpns-w-ipsec-xe-16-book.html>
- **B.** A crypto map entry combines the remote peer address (set peer), the Phase 2 algorithms (set transform-set), and the ACL identifying interesting traffic (match address). The completed crypto map is applied to the outgoing physical interface to activate IPsec processing for matching traffic flows. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/sec_conn_vpnips/configuration/xe-16/sec-sec-for-vpns-w-ipsec-xe-16-book.html>
- **C.** Diffie-Hellman key pairs are generated dynamically during the IKE negotiation process based on the DH group specified in the ISAKMP policy. The crypto map does not generate cryptographic keys; it links configuration elements needed for IPsec tunnel establishment. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/sec_conn_ikevpn/configuration/xe-16/sec-ike-for-ipsec-vpns-xe-16-book.html>
- **D.** Phase 1 ISAKMP parameters such as encryption, hash, DH group, and authentication method are configured under the 'crypto isakmp policy' command, not the crypto map. The crypto map is responsible for Phase 2 associations including peer, transform set, and traffic selectors. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/sec_conn_ikevpn/configuration/xe-16/sec-ike-for-ipsec-vpns-xe-16-book.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B200-301%20f1781a21%5D%20Which%20statement%20correctly%20describes%20the%20role%20of%20a%20crypto%20map&exam=200-301&question=f1781a21>)

</details>

## <a id="q-4a3bd0e8"></a>Question 7 · ID 4a3bd0e8

*Domain: Security Fundamentals*

Which statement best describes why network switches and routers in an enterprise should be installed in locked wiring closets with restricted badge access?

- **A.** Badge access to wiring closets is required only to prevent theft of the physical equipment for its resale value
- **B.** Physical security of network devices is only necessary in data centers and not in branch office wiring closets
- **C.** Locked wiring closets primarily prevent electromagnetic interference from degrading network performance
- **D.** Physical access to devices enables console port connections that can bypass logical security controls such as passwords

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** While equipment theft is a concern, the greater risk from unsecured wiring closets is unauthorized network access. An attacker can connect rogue devices to switch ports, access console ports for password recovery, or capture traffic, all without removing any equipment from the facility. Reference: <https://www.cisco.com/c/en/us/support/docs/routers/2800-series-integrated-services-routers/112033-c2900-password-recovery-00.html>
- **B.** All locations housing network infrastructure equipment require physical access controls regardless of size. Branch office wiring closets contain switches and routers that provide network access and could be exploited by an attacker who gains physical access, just as in a data center environment. Reference: <https://www.cisco.com/c/en/us/td/docs/solutions/Enterprise/Security/Baseline_Security/securitytopology.html>
- **C.** While proper environmental controls in wiring closets can reduce interference, the primary security purpose of locking wiring closets and restricting badge access is to prevent unauthorized personnel from physically interacting with network infrastructure devices, not to mitigate EMI. Reference: <https://www.cisco.com/c/en/us/td/docs/solutions/Enterprise/Security/Baseline_Security/securitytopology.html>
- **D.** An attacker with physical access to a network device can connect to the console port and initiate password recovery procedures to gain full administrative control, completely bypassing enable secrets, SSH authentication, and AAA configurations. Locked wiring closets with badge access prevent this by restricting who can physically reach the equipment. Reference: <https://www.cisco.com/c/en/us/support/docs/routers/2800-series-integrated-services-routers/112033-c2900-password-recovery-00.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B200-301%204a3bd0e8%5D%20Which%20statement%20best%20describes%20why%20network%20switches%20and%20rout&exam=200-301&question=4a3bd0e8>)

</details>

## <a id="q-e2883f64"></a>Question 8 · ID e2883f64

*Domain: IP Connectivity*

What is the primary purpose of the HSRP virtual IP address configured on a standby group?

- **A.** It is used as the source IP address in HSRP hello messages between group members
- **B.** It identifies the HSRP group number within the VLAN for multicast communication
- **C.** It replaces the physical IP addresses on both the active and standby routers
- **D.** It serves as the default gateway address for hosts on the LAN segment

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** HSRP routers use their real physical interface IP addresses as the source address for hello messages, not the virtual IP address. Using real addresses allows HSRP peers to uniquely identify each other and compare priorities during the election process. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipapp_fhrp/configuration/xe-17/fhp-xe-17-book/fhp-hsrp.html>
- **B.** The HSRP group number is a separate numeric identifier configured in the standby command and encoded in the hello message header. The virtual IP address identifies the logical gateway, not the group membership or multicast communication channel. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipapp_fhrp/configuration/xe-17/fhp-xe-17-book/fhp-hsrp.html>
- **C.** The virtual IP address does not replace the physical interface IP addresses. Each HSRP router retains its own unique interface IP address for routing and management purposes while sharing the virtual IP that only the active router responds to for gateway traffic. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipapp_fhrp/configuration/xe-17/fhp-xe-17-book/fhp-hsrp.html>
- **D.** Hosts configure the HSRP virtual IP address as their default gateway. This address is shared between the active and standby routers, allowing transparent failover because hosts do not need to change their gateway configuration when the active router fails. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipapp_fhrp/configuration/xe-17/fhp-xe-17-book/fhp-hsrp.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B200-301%20e2883f64%5D%20What%20is%20the%20primary%20purpose%20of%20the%20HSRP%20virtual%20IP%20address%20c&exam=200-301&question=e2883f64>)

</details>

## <a id="q-61d81897"></a>Question 9 · ID 61d81897

*Domain: IP Services*

A Cisco IOS router is configured with 'logging facility local6'. When the router generates a Warning-level syslog message, what decimal priority value is included in the syslog packet header sent to the remote server?

- **A.** 52
- **B.** 188
- **C.** 180
- **D.** 176

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** A value of 52 results from incorrectly using the digit 6 from the name 'local6' as the facility code: (6 x 8) + 4 = 52. The actual syslog facility code for local6 is 22, as local use facilities range from 16 (local0) through 23 (local7) per RFC 5424. Reference: <https://datatracker.ietf.org/doc/html/rfc5424>
- **B.** A value of 188 results from using facility code 23 (local7) instead of 22 (local6) in the calculation: (23 x 8) + 4 = 188. While local7 is the default Cisco IOS facility, the question states the facility was explicitly changed to local6 (code 22). Reference: <https://datatracker.ietf.org/doc/html/rfc5424>
- **C.** The syslog priority value is calculated as (facility code x 8) + severity per RFC 5424. Local6 has facility code 22, and Warning is severity 4. Therefore the priority value is (22 x 8) + 4 = 176 + 4 = 180, which appears in the PRI field of the syslog packet. Reference: <https://datatracker.ietf.org/doc/html/rfc5424>
- **D.** A value of 176 results from computing only the facility portion (22 x 8 = 176) without adding the severity value. The complete syslog priority calculation requires multiplying the facility code by 8 and then adding the numerical severity: (22 x 8) + 4 = 180. Reference: <https://datatracker.ietf.org/doc/html/rfc5424>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B200-301%2061d81897%5D%20A%20Cisco%20IOS%20router%20is%20configured%20with%20'logging%20facility%20loca&exam=200-301&question=61d81897>)

</details>

## <a id="q-c2f5defd"></a>Question 10 · ID c2f5defd

*Domain: Automation and Programmability*

A network engineer receives the following JSON response from a RESTCONF GET request to an IOS XE router: {"ietf-interfaces:interface": {"name": "GigabitEthernet1", "enabled": true, "mtu": 1500}}. Which statement correctly identifies the JSON data types of the 'enabled' and 'mtu' values?

- **A.** The 'enabled' value is a JSON boolean and 'mtu' is a JSON string
- **B.** The 'enabled' value is a JSON string and 'mtu' is a JSON string
- **C.** The 'enabled' value is a JSON boolean and 'mtu' is a JSON number
- **D.** The 'enabled' value is a JSON string and 'mtu' is a JSON number

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** The value 1500 appears without quotes, identifying it as a JSON number. If mtu were a JSON string, it would appear as "1500" with enclosing quotes. YANG integer types such as uint16 and uint32 are encoded as unquoted JSON numbers per RFC 7951 encoding rules. Reference: <https://www.rfc-editor.org/rfc/rfc7951>
- **B.** Neither value uses enclosing quotes in the response. Without quotes, true is a JSON boolean literal and 1500 is a JSON number. JSON string values always require enclosing double quotes, which are absent for both of these values in the RESTCONF response. Reference: <https://www.rfc-editor.org/rfc/rfc7951>
- **C.** In YANG-modeled JSON per RFC 7951, a YANG boolean type maps to the unquoted JSON literals true or false, and YANG numeric types such as uint16 map to unquoted JSON numbers. The value true without quotes is a boolean literal, and 1500 without quotes is a number, both correctly identified by their lack of enclosing quotes. Reference: <https://www.rfc-editor.org/rfc/rfc7951>
- **D.** A JSON string value must be enclosed in double quotes. The value true appears without quotes in the response, making it a JSON boolean literal, not a string. Per RFC 7951, a YANG boolean type always maps to the JSON boolean literal true or false without quotes. Reference: <https://www.rfc-editor.org/rfc/rfc7951>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B200-301%20c2f5defd%5D%20A%20network%20engineer%20receives%20the%20following%20JSON%20response%20from&exam=200-301&question=c2f5defd>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Cisco. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← Cisco exams](../README.md) · [All exams](../../README.md)
