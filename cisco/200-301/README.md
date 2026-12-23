[← Cisco exams](../README.md) · [All exams](../../README.md)

# Cisco 200-301: CCNA — Free Practice Questions

10 sample questions from our full practice exam, with answers and explanations. [20 more free questions and the full practice exam](<https://nex-arc-learning.com/cisco/200-301>)

## <a id="q-2495cd8b"></a>Question 1

*Domain: Network Infrastructure and Connectivity*

On the serial link between R1 and R2, Serial0/1/0 of R1 is configured with "ip address 10.1.12.10 255.255.255.254". R1 must not be changed. Which command must be entered on the serial interface of R2?

- **A.** ip address 10.1.12.11 255.255.255.254
- **B.** ip address 10.1.12.9 255.255.255.252
- **C.** ip address 10.1.12.9 255.255.255.254
- **D.** ip address 10.1.12.11 255.255.255.252

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** A /31 pair starts with an even number, so 10.1.12.10 and 10.1.12.11 form one subnet. On a point-to-point link, both are host addresses. References: <https://www.rfc-editor.org/rfc/rfc3021.txt> and <https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/ip-addressing/b-ip-addressing/m_config-ipv4-addr-0.html>
- **B.** This would suit a /30 link, 10.1.12.8/30. R1 uses a /31 with the addresses 10.1.12.10 and 10.1.12.11, so 10.1.12.9 is outside the subnet of R1. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/ip-addressing/b-ip-addressing/m_config-ipv4-addr-0.html>
- **C.** With a /31 mask, 10.1.12.9 belongs to the pair 10.1.12.8 and 10.1.12.9. R1 is in the next pair, so the two ends would be in different subnets. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/ip-addressing/b-ip-addressing/m_config-ipv4-addr-0.html>
- **D.** The address is right, but the mask is wrong. In 10.1.12.8/30, 10.1.12.11 is the all-ones broadcast address and not a host address. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/ip-addressing/b-ip-addressing/m_config-ipv4-addr-0.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B200-301%202495cd8b%5D%20On%20the%20serial%20link%20between%20R1%20and%20R2%2C%20Serial0%2F1%2F0%20of%20R1%20is%20c&exam=200-301&question=2495cd8b>)

</details>

## <a id="q-a313a269"></a>Question 2

*Domain: Network Infrastructure and Connectivity*

An inventory tool accepts IPv6 addresses only with all eight fields written. A router shows the interface address 2001:DB8:A::5, which must be added to the inventory. Which value must be entered in the tool?

- **A.** 2001:db8:a:0:0:0:0:0:5
- **B.** 2001:db8:a000:0:0:0:0:5
- **C.** 2001:db8:a:0:0:0:0:5
- **D.** 2001:db8:a:0:0:0:5

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** This value has nine fields, one more than an IPv6 address contains. Reference: <https://www.rfc-editor.org/rfc/rfc4291.txt>
- **B.** The field a means 000a, because only leading zeros may be left out. The value a000 is different. Reference: <https://www.rfc-editor.org/rfc/rfc4291.txt>
- **C.** Four fields are written, so the double colon stands for four zero fields. The complete address then has eight 16-bit fields. Reference: <https://www.rfc-editor.org/rfc/rfc4291.txt>
- **D.** This value has only seven fields. An IPv6 address consists of eight 16-bit fields. Reference: <https://www.rfc-editor.org/rfc/rfc4291.txt>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B200-301%20a313a269%5D%20An%20inventory%20tool%20accepts%20IPv6%20addresses%20only%20with%20all%20eight&exam=200-301&question=a313a269>)

</details>

## <a id="q-be885589"></a>Question 3

*Domain: Network Infrastructure and Connectivity*

A WPA2 WLAN with AES serves new laptops that support 802.11w and older scanners that do not. The laptops should use PMF, and the scanners must stay connected. Which setting is correct?

- **A.** Set PMF to Disabled
- **B.** Set PMF to Optional
- **C.** Replace AES with TKIP
- **D.** Set PMF to Required

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** With PMF disabled, the scanners stay connected, but the laptops cannot use the protection for their management frames. Reference: <https://www.cisco.com/c/en/us/td/docs/wireless/controller/9800/17-16/config-guide/b_wl_17_16_cg/m_vewlc_802_11w.html>
- **B.** With Optional, clients that support 802.11w can negotiate PMF, and clients without this support are still allowed to connect. Reference: <https://www.cisco.com/c/en/us/support/docs/wireless-mobility/wireless-lan-wlan/212576-configure-802-11w-management-frame-prote.html>
- **C.** 802\.11w cannot be used with TKIP-encrypted WLANs, so the laptops could not use PMF. Reference: <https://www.cisco.com/c/en/us/td/docs/wireless/controller/9800/17-16/config-guide/b_wl_17_16_cg/m_vewlc_802_11w.html>
- **D.** With Required, a client that does not support 802.11w is not allowed to connect. The scanners would lose access. Reference: <https://www.cisco.com/c/en/us/support/docs/wireless-mobility/wireless-lan-wlan/212576-configure-802-11w-management-frame-prote.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B200-301%20be885589%5D%20A%20WPA2%20WLAN%20with%20AES%20serves%20new%20laptops%20that%20support%20802.11w&exam=200-301&question=be885589>)

</details>

## <a id="q-f5b7109e"></a>Question 4

*Domain: Switching and Network Access*

GigabitEthernet1/0/1 on a Catalyst 9300 switch still has its default configuration. The port itself must hold 10.1.1.1/30 for a link to a router. Which commands must an engineer enter under the interface, in this order?

- **A.** no switchport, then ip address 10.1.1.1 255.255.255.252
- **B.** no switchport, then ip address 10.1.1.1 255.255.255.0
- **C.** ip address 10.1.1.1 255.255.255.252, then no switchport
- **D.** switchport mode access, then ip address 10.1.1.1 255.255.255.252

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** The port starts in Layer 2 mode, so no switchport has to make it a routed port before the address is assigned. The mask 255.255.255.252 is a /30. Reference: <https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9300/software/release/17-15/command_reference/b_1715_9300_cr/layer_2_3_commands.html>
- **B.** The order is right, but 255.255.255.0 is a /24 mask, not the required /30. The ip address command sets the subnet of the routed port through this mask. Reference: <https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9300/software/release/17-15/configuration_guide/int_hw/b_1715_int_and_hw_9300_cg/configuring_interface_characteristics.html>
- **C.** The order is wrong. While the port is still in Layer 2 mode it is not a routed port, and no switchport must be entered before the IP address is assigned. Reference: <https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9300/software/release/17-15/command_reference/b_1715_9300_cr/layer_2_3_commands.html>
- **D.** Access mode keeps the port a Layer 2 interface. An address on the port itself requires Layer 3 mode, which no switchport sets. Reference: <https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9300/software/release/17-15/command_reference/b_1715_9300_cr/layer_2_3_commands.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B200-301%20f5b7109e%5D%20GigabitEthernet1%2F0%2F1%20on%20a%20Catalyst%209300%20switch%20still%20has%20its&exam=200-301&question=f5b7109e>)

</details>

## <a id="q-8cec2a58"></a>Question 5

*Domain: Switching and Network Access*

All data interfaces of an ASA Active/Standby pair are connected to switch SW1. Which connection for the failover link prevents both units from becoming active when SW1 fails?

- **A.** A dedicated VLAN for the link on SW1
- **B.** A port channel for the link on SW1
- **C.** A subinterface on the inside interface of each unit
- **D.** A direct cable between the two ASA units

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** The link would fail together with the data interfaces when SW1 fails. With no path left between them, both units become active. Reference: <https://www.cisco.com/c/en/us/td/docs/security/asa/asa924/configuration/general/asa-924-general-config/ha-failover.html>
- **B.** Several member links help against a cable fault, but all of them fail when SW1 fails, and both units become active. Reference: <https://www.cisco.com/c/en/us/td/docs/security/asa/asa924/configuration/general/asa-924-general-config/ha-failover.html>
- **C.** The ASA does not support sharing an interface between user data and the failover link. This path would also depend on SW1. Reference: <https://www.cisco.com/c/en/us/td/docs/security/asa/asa924/configuration/general/asa-924-general-config/ha-failover.html>
- **D.** The failover link then does not depend on SW1. Cisco recommends a different switch or a direct cable instead of the switch for the data interfaces. Reference: <https://www.cisco.com/c/en/us/td/docs/security/asa/asa924/configuration/general/asa-924-general-config/ha-failover.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B200-301%208cec2a58%5D%20All%20data%20interfaces%20of%20an%20ASA%20Active%2FStandby%20pair%20are%20connec&exam=200-301&question=8cec2a58>)

</details>

## <a id="q-412c6480"></a>Question 6

*Domain: IP Routing*

The IP SLA operation 1 of a branch router sometimes returns OverThreshold because the provider is slow. The tracked primary route must stay installed in this case, but it must be removed when the probe target stops answering. Which command creates the suitable object?

- **A.** track 1 interface Gi0/0/1 ip routing
- **B.** track 1 interface Gi0/0/1 line-protocol
- **C.** track 1 ip sla 1 state
- **D.** track 1 ip sla 1 reachability

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** This object follows the IP routing state of an interface. It does not use the result of the IP SLA operation. Reference: <https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9600/software/release/17-17/configuration_guide/ip/b_1717_ip_9600_cg/configuring_enhanced___object_tracking.html>
- **B.** This object follows the line protocol of an interface, which can stay up when a remote target stops answering. References: <https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9600/software/release/17-17/configuration_guide/ip/b_1717_ip_9600_cg/configuring_enhanced___object_tracking.html> and <https://www.cisco.com/c/en/us/support/docs/ip/ip-routing/200785-ISP-Failover-with-default-routes-using-I.html>
- **C.** With state, the object is up only for the return code OK. OverThreshold would take the object down and remove the route. Reference: <https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9600/software/release/17-17/configuration_guide/ip/b_1717_ip_9600_cg/configuring_enhanced___object_tracking.html>
- **D.** With reachability, the object is up for the return codes OK and OverThreshold. It goes down when the target cannot be reached. Reference: <https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9600/software/release/17-17/configuration_guide/ip/b_1717_ip_9600_cg/configuring_enhanced___object_tracking.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B200-301%20412c6480%5D%20The%20IP%20SLA%20operation%201%20of%20a%20branch%20router%20sometimes%20returns%20&exam=200-301&question=412c6480>)

</details>

## <a id="q-627ff22f"></a>Question 7

*Domain: IP Routing*

R1 runs OSPFv2 with network statements. An engineer now needs OSPFv3 process 1 for IPv6 in area 0 on GigabitEthernet0/0/1. IPv6 routing is on, and the interface has an IPv6 address. Which configuration is correct?

- **A.** "interface GigabitEthernet0/0/1" then "ipv6 ospf 1 area 0"
- **B.** "interface GigabitEthernet0/0/1" then "ip ospf 1 area 0"
- **C.** "ipv6 router ospf 1" then "network 2001:db8:1::/64 area 0"
- **D.** "router ospfv3 1" then "network GigabitEthernet0/0/1 area 0"

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** OSPFv3 is enabled with commands in interface configuration mode. This command assigns the interface to process 1 and area 0. References: <https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/ip-routing/b-ip-routing/m_ip6-route-ospfv3-xe.html> and <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipv6/command/ipv6-cr-book/ipv6-i3.html>
- **B.** This command is valid on the interface, but it enables OSPFv2. IPv6 prefixes need OSPFv3. References: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/iproute_ospf/command/iro-cr-book/m_ospf-a1.html> and <https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/ip-routing/b-ip-routing/m_ip6-route-ospfv3-xe.html>
- **C.** OSPFv3 does not select interfaces by prefix in router configuration mode. Each interface is enabled directly. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/ip-routing/b-ip-routing/m_ip6-route-ospfv3-xe.html>
- **D.** Interfaces are not listed under the OSPFv3 process. They are enabled in interface configuration mode. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/ip-routing/b-ip-routing/m_ip6-route-ospfv3-xe.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B200-301%20627ff22f%5D%20R1%20runs%20OSPFv2%20with%20network%20statements.%20An%20engineer%20now%20need&exam=200-301&question=627ff22f>)

</details>

## <a id="q-418b3061"></a>Question 8

*Domain: Network Services and Security*

A router has "aaa authentication login default group tacacs+" and "aaa authorization exec default group tacacs+". SSH users get the privilege level from their server profile, but the same users do not get it on the console. What is the reason?

- **A.** Console logins cannot be sent to a TACACS+ server
- **B.** EXEC authorization needs an encrypted SSH session
- **C.** AAA authorization is disabled on the console by default
- **D.** Default method lists do not apply to the console line

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Login authentication with the TACACS+ group can be used on the console as well. The missing part is authorization, which is off on the console by default. References: <https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9300/software/release/17-17/configuration_guide/sec/b_1717_sec_9300_cg/configuring_authentication.html> and <https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/sec-vpn/b-security-vpn/m_sec-cfg-authorizatn-0.html>
- **B.** EXEC authorization applies to the attributes of a user's EXEC terminal session. SSH is not a condition, and the console can use it after aaa authorization console. References: <https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9200/software/release/17-12/configuration_guide/sec/b_1712_sec_9200_cg/configuring_authorization.html> and <https://www.cisco.com/c/en/us/td/docs/routers/sdwan/command/iosxe/qualified-cli-command-reference-guide/m-aaa-commands.html>
- **C.** The console does not use AAA authorization until it is turned on with the global command aaa authorization console. After that, the EXEC authorization list also applies to console logins. References: <https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/sec-vpn/b-security-vpn/m_sec-cfg-authorizatn-0.html> and <https://www.cisco.com/c/en/us/td/docs/routers/sdwan/command/iosxe/qualified-cli-command-reference-guide/m-aaa-commands.html>
- **D.** A default list applies automatically to all lines without a named list. The console login already uses the default authentication list; only authorization is off there. References: <https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9300/software/release/17-17/configuration_guide/sec/b_1717_sec_9300_cg/configuring_authentication.html> and <https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/sec-vpn/b-security-vpn/m_sec-cfg-authorizatn-0.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B200-301%20418b3061%5D%20A%20router%20has%20%22aaa%20authentication%20login%20default%20group%20tacacs%2B&exam=200-301&question=418b3061>)

</details>

## <a id="q-29fd8159"></a>Question 9

*Domain: Network Services and Security*

Secure port Gi1/0/15 has already learned the MAC address 0000.0200.0004 dynamically. An engineer now enters 'switchport port-security mac-address sticky' on this port. What happens to the address that is already learned?

- **A.** It is deleted and must be learned a second time as a sticky address
- **B.** It is written to the startup configuration as a static secure address
- **C.** It is converted to a sticky address in the running configuration
- **D.** It stays dynamic, and only new addresses become sticky

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** The existing dynamic address is converted, so the port does not have to learn it again. Reference: <https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9300/software/release/17-17/configuration_guide/sec/b_1717_sec_9300_cg/port_security.html>
- **B.** Sticky addresses are added to the running configuration. They do not automatically become part of the startup configuration. Reference: <https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9300/software/release/17-17/configuration_guide/sec/b_1717_sec_9300_cg/port_security.html>
- **C.** The interface converts all dynamic secure addresses to sticky ones, including those learned before sticky learning was enabled, and adds them to the running configuration. Reference: <https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9300/software/release/17-17/configuration_guide/sec/b_1717_sec_9300_cg/port_security.html>
- **D.** The conversion includes addresses that were learned dynamically before sticky learning was enabled. Reference: <https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9300/software/release/17-17/configuration_guide/sec/b_1717_sec_9300_cg/port_security.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B200-301%2029fd8159%5D%20Secure%20port%20Gi1%2F0%2F15%20has%20already%20learned%20the%20MAC%20address%20000&exam=200-301&question=29fd8159>)

</details>

## <a id="q-bcfba4c0"></a>Question 10

*Domain: AI, and Network Operations and Management*

A ticketing application asks a network controller for the list of access points that are offline. Which statement describes the interface that the application uses for this request?

- **A.** A southbound API, which connects applications with access points
- **B.** A southbound API, which connects applications with the controller
- **C.** A northbound API, which connects core routers with the controller
- **D.** A northbound API, which connects applications with the controller

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** A southbound API connects the controller with devices such as access points. The application talks to the controller. Reference: <https://www.cisco.com/c/en/us/solutions/software-defined-networking/overview.html>
- **B.** The path is right, but the name is wrong. Southbound APIs connect the controller with the network devices. Reference: <https://www.cisco.com/c/en/us/solutions/software-defined-networking/overview.html>
- **C.** The direction does not refer to the network hierarchy. Routers are network devices and are reached through southbound APIs. Reference: <https://www.cisco.com/c/en/us/solutions/software-defined-networking/overview.html>
- **D.** Northbound APIs carry information between the controller and applications. A ticketing system is such an application. Reference: <https://www.cisco.com/c/en/us/solutions/software-defined-networking/overview.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B200-301%20bcfba4c0%5D%20A%20ticketing%20application%20asks%20a%20network%20controller%20for%20the%20li&exam=200-301&question=bcfba4c0>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Cisco. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← Cisco exams](../README.md) · [All exams](../../README.md)
