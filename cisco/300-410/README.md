[← Cisco exams](../README.md) · [All exams](../../README.md)

# Cisco 300-410: ENARSI – Adv Routing &amp; Services — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [10 more free questions and the full practice exam](<https://nex-arc-learning.com/cisco/300-410>)

## <a id="q-10ec715d"></a>Question 1 · ID 10ec715d

*Domain: Infrastructure Security*

An engineer configures EIGRP named-mode authentication using a key chain with HMAC-SHA-256 on R1, but R2 is running classic EIGRP with ip authentication mode eigrp 100 md5 and ip authentication key-chain eigrp 100 KC1. Neighbors do not form. Which action resolves the adjacency failure?

- **A.** Configure both routers with ip authentication key-chain eigrp 100 KC1 while keeping MD5 on R1 and HMAC-SHA-256 on R2
- **B.** Reconfigure R2 to use EIGRP named mode and apply HMAC-SHA-256 authentication with a matching key chain
- **C.** Add the key chain to R2 under the EIGRP classic process using the authentication mode md5 hmac-sha-256 command
- **D.** Change R1 to classic mode and configure HMAC-SHA-256 under the interface using ip authentication mode eigrp 100 hmac-sha-256

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Applying the same key chain name does not help if the cryptographic algorithms differ. EIGRP neighbors must use matching authentication algorithms; MD5 and HMAC-SHA-256 produce different digests and the packet validation will still fail. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/iproute_eigrp/configuration/xe-17/ire-xe-17-book.html>
- **B.** HMAC-SHA-256 authentication is only available in EIGRP named mode under the af-interface configuration. Because R2 is in classic mode, it can only use MD5. The two neighbors must use the same authentication algorithm, so R2 must be migrated to named mode and configured with the identical HMAC-SHA-256 key string to match R1. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/iproute_eigrp/configuration/xe-17/ire-xe-17-book/ire-sha-256.html>
- **C.** This is not a valid IOS command syntax. Authentication mode is configured on the interface (classic) or under af-interface (named), and the keywords md5 and hmac-sha-256 are mutually exclusive — they cannot be combined in a single statement. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/iproute_eigrp/command/ire-cr-book.html>
- **D.** Classic EIGRP mode does not support HMAC-SHA-256 authentication. The hmac-sha-256 keyword is only accepted under the af-interface stanza of EIGRP named mode, so this command is rejected in classic mode. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/iproute_eigrp/configuration/15-mt/ire-15-mt-book/ire-sha-256.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-410%2010ec715d%5D%20An%20engineer%20configures%20EIGRP%20named-mode%20authentication%20using&exam=300-410&question=10ec715d>)

</details>

## <a id="q-17d979f0"></a>Question 2 · ID 17d979f0

*Domain: Infrastructure Security*

An engineer configures CoPP on a CSR 1000v with the following class-maps in a policy-map named COPP-IN: class MGMT (matches SSH and SNMP) with police 32000, class ROUTING (matches OSPF and BGP) with police 500000, and class-default with drop as the only action. After applying the policy, EIGRP neighbors immediately drop. What is the most likely cause?

- **A.** EIGRP requires the policy-map to be applied in the output direction to permit Hellos
- **B.** CoPP policies applied on CSR 1000v do not support multicast routing protocol traffic
- **C.** The police rate of 500000 bps in the ROUTING class is too low for EIGRP Hellos
- **D.** EIGRP traffic is not matched by any user-defined class and is being dropped by class-default

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** EIGRP Hellos received from neighbors are ingress control-plane traffic and are policed by an input service-policy. Output CoPP governs locally generated packets and would not allow inbound Hellos regardless of direction. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/qos_plcshp/configuration/15-mt/qos-plcshp-15-mt-book/qos-plcshp-ctrl-pln-plc.html>
- **B.** CoPP on CSR 1000v fully supports multicast control-plane protocols including EIGRP and OSPF. There is no platform limitation that excludes multicast routing protocols from CoPP classification. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/csr1000/software/configuration/b_CSR1000v_Configuration_Guide.html>
- **C.** EIGRP Hello traffic consumes only a few hundred bps per neighbor, well below a 500 kbps CIR. Rate sizing is not the issue because EIGRP never reaches the ROUTING class in the first place due to missing match criteria. Reference: <https://www.cisco.com/c/en/us/support/docs/ip-routing/enhanced-interior-gateway-routing-protocol-eigrp/13673-14.html>
- **D.** Class-map matching is evaluated sequentially, and any traffic that does not match an explicitly defined class falls into class-default. Because the ROUTING class matches only OSPF and BGP, EIGRP multicast Hellos (IP protocol 88 to 224.0.0.10) are caught by class-default with its drop action, immediately tearing down EIGRP adjacencies. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/qos_plcshp/configuration/15-mt/qos-plcshp-15-mt-book/qos-plcshp-ctrl-pln-plc.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-410%2017d979f0%5D%20An%20engineer%20configures%20CoPP%20on%20a%20CSR%201000v%20with%20the%20followin&exam=300-410&question=17d979f0>)

</details>

## <a id="q-64521cf1"></a>Question 3 · ID 64521cf1

*Domain: Layer 3 Technologies*

A hub-and-spoke DMVPN deployment uses EIGRP over an mGRE tunnel on the hub. Spoke routers form adjacencies with the hub but cannot learn routes advertised by other spokes. Which action resolves this issue?

- **A.** Enable poison reverse on the hub's tunnel interface facing the spokes
- **B.** Disable split horizon for the EIGRP process on the hub's tunnel interface
- **C.** Change the EIGRP network type to point-to-point on the hub tunnel interface
- **D.** Configure the hub as an EIGRP stub router with connected and summary routes

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Poison reverse is a loop-prevention mechanism that advertises unreachable routes with infinite metric back toward the source of the update. Enabling it would not allow the hub to advertise spoke routes to other spokes and is unrelated to the split horizon suppression causing this issue. Reference: <https://datatracker.ietf.org/doc/html/rfc7868>
- **B.** EIGRP split horizon is enabled by default on tunnel interfaces, preventing the hub from re-advertising routes learned from one spoke back out the same multipoint interface to other spokes. Applying 'no ip split-horizon eigrp ' on the hub's mGRE tunnel interface allows routes learned from one spoke to be advertised to other spokes through the hub. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/iproute_eigrp/configuration/15-mt/ire-15-mt-book.html>
- **C.** EIGRP does not use OSPF-like network types on tunnel interfaces, so this command does not exist for EIGRP. The split horizon behavior on multipoint interfaces must be explicitly disabled under the EIGRP configuration rather than by changing an interface network-type attribute. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/iproute_eigrp/configuration/15-mt/ire-15-mt-book.html>
- **D.** Stub configuration restricts the types of routes a router advertises and limits query scope; it does not control split horizon behavior. Applying stub on the hub would actually worsen the problem by preventing the hub from advertising learned spoke routes to other spokes. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/iproute_eigrp/configuration/15-mt/ire-15-mt-book.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-410%2064521cf1%5D%20A%20hub-and-spoke%20DMVPN%20deployment%20uses%20EIGRP%20over%20an%20mGRE%20tun&exam=300-410&question=64521cf1>)

</details>

## <a id="q-8e76759a"></a>Question 4 · ID 8e76759a

*Domain: Infrastructure Services*

An engineer must obtain accurate one-way source-to-destination and destination-to-source delay measurements from an IP SLA UDP Jitter operation used to diagnose voice quality issues over an enterprise WAN. Which prerequisite must be met for the one-way delay values to be valid?

- **A.** The operation must be configured with the control disable option
- **B.** An IPsec tunnel must protect the probe traffic between endpoints
- **C.** The source and responder clocks must be synchronized using NTP
- **D.** Cisco Express Forwarding must be disabled on the responder

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Disabling the control protocol ('control disable') is used when the responder port is preconfigured as a permanent port, but this does not provide the clock alignment needed for one-way delay calculation. It affects session establishment only, not timestamp accuracy. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipsla/configuration/xe-17/sla-xe-17-book/sla-udp-jitter.html>
- **B.** IPsec is unrelated to timestamp accuracy and is not required for jitter or delay measurement. Wrapping probes in IPsec would actually add jitter and delay, skewing rather than improving measurement validity. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipsla/configuration/xe-17/sla-xe-17-book/sla-udp-jitter.html>
- **C.** One-way delay is calculated by comparing timestamps placed into the probe by the sender with timestamps written by the responder when the packet arrives. If the two devices' clocks are not synchronized via NTP, the calculated SD and DS values are meaningless (often negative or extremely large). Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipsla/configuration/xe-17/sla-xe-17-book/sla-udp-jitter.html>
- **D.** CEF is a packet forwarding mechanism that does not affect IP SLA probe timestamps. IP SLA operates normally with CEF enabled, which is the default and recommended state on Cisco routers. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipsla/configuration/xe-17/sla-xe-17-book/sla-udp-jitter.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-410%208e76759a%5D%20An%20engineer%20must%20obtain%20accurate%20one-way%20source-to-destinati&exam=300-410&question=8e76759a>)

</details>

## <a id="q-fd738cee"></a>Question 5 · ID fd738cee

*Domain: Infrastructure Services*

An engineer configures an IP SLA UDP jitter operation between two branch routers to measure one-way delay for a voice application traversing the MPLS WAN. The operation reports valid round-trip delay but all one-way delay statistics show as zero. What is the most likely cause?

- **A.** The sender and responder clocks are not synchronized with NTP
- **B.** The IP SLA responder is not configured on the destination router
- **C.** The codec-type of g711alaw is unsupported on the responder platform
- **D.** Control protocol is disabled on the sender with ip sla responder disable

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** The IP SLA UDP jitter operation reports one-way delay only when both the source and responder devices have their clocks precisely synchronized (typically within a few milliseconds) using NTP. Without NTP synchronization, one-way delay cannot be calculated accurately, so the router reports zeros for SD (source-to-destination) and DS (destination-to-source) delay even though round-trip statistics remain valid. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipsla/configuration/15-mt/sla-15-mt-book/sla_udp_jitter.html>
- **B.** If the responder were missing, the operation itself would fail and return a timeout return code rather than valid round-trip data. Because round-trip metrics are being reported successfully, the responder is clearly active and processing probe packets. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipsla/configuration/15-mt/sla-15-mt-book/sla_udp_jitter.html>
- **C.** Codec simulation affects the packet size and interval used for the synthetic stream but does not influence the ability to calculate one-way delay. All supported codecs rely on the same timestamp exchange mechanism that depends on synchronized clocks. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipsla/configuration/15-mt/sla-15-mt-book/sla_udp_jitter_voip.html>
- **D.** Disabling the IP SLA control protocol prevents dynamic port negotiation, causing the entire UDP jitter operation to fail rather than returning valid round-trip measurements with zero one-way delay. The symptom described is inconsistent with a control protocol failure. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipsla/configuration/15-mt/sla-15-mt-book/sla_responder_cplane.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-410%20fd738cee%5D%20An%20engineer%20configures%20an%20IP%20SLA%20UDP%20jitter%20operation%20betwee&exam=300-410&question=fd738cee>)

</details>

## <a id="q-b5f412b8"></a>Question 6 · ID b5f412b8

*Domain: VPN Technologies*

A spoke router in a single-hub DMVPN Phase 3 network runs EIGRP over the tunnel and the hub has 'no ip next-hop-self eigrp 100' and 'no ip split-horizon eigrp 100' configured. Which command on the spoke verifies that prefixes advertised by other spokes are installed with the originating spoke's tunnel IP as the next hop?

- **A.** show ip eigrp topology summary
- **B.** show ip nhrp traffic
- **C.** show ip eigrp neighbors detail
- **D.** show ip route eigrp

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** The topology summary command provides counters for EIGRP topology-table entries (total prefixes, active routes, SIA counts) but does not display per-route next-hop information. It is used for high-level topology health rather than next-hop verification. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/iproute_eigrp/command/ire-cr-book/ire-s1.html>
- **B.** This command shows NHRP packet statistics such as resolution requests and replies sent and received on the tunnel. It does not display EIGRP routing information or verify next-hop preservation in the IP routing table. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/sec_conn_dmvpn/configuration/xe-16/sec-conn-dmvpn-xe-16-book/sec-conn-dmvpn-dmvpn.html>
- **C.** This command displays neighbor adjacency information including hold timers, queue counts, and version details. It confirms EIGRP sessions are up but does not show routing-table next-hop values for learned prefixes. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/iproute_eigrp/command/ire-cr-book/ire-s1.html>
- **D.** The 'show ip route eigrp' command on the spoke displays EIGRP-learned routes in the routing table along with their next-hop addresses. In a properly configured Phase 3 DMVPN with next-hop-self disabled on the hub, remote spoke prefixes appear with the originating spoke's tunnel IP as the next-hop, confirming correct EIGRP behavior. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/iproute_eigrp/configuration/15-mt/ire-15-mt-book/ire-enhanced-igrp.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-410%20b5f412b8%5D%20A%20spoke%20router%20in%20a%20single-hub%20DMVPN%20Phase%203%20network%20runs%20EI&exam=300-410&question=b5f412b8>)

</details>

## <a id="q-c32eb87a"></a>Question 7 · ID c32eb87a

*Domain: VPN Technologies*

An engineer uses the modern multiprotocol VRF syntax ('vrf definition CUSTOMER-A') on a Cisco IOS-XE PE router. Which interface-level command binds a Layer 3 interface to that VRF so that its IPv4 traffic is forwarded in the CUSTOMER-A context?

- **A.** vrf definition CUSTOMER-A
- **B.** vrf forwarding CUSTOMER-A
- **C.** ip vrf CUSTOMER-A
- **D.** ip vrf forwarding CUSTOMER-A

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** 'vrf definition CUSTOMER-A' is a global configuration command used to create the VRF and enter VRF configuration mode. It does not bind an interface; interface membership must be set at the interface level. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/mp_l3_vpns/configuration/xe-17/mp-l3-vpns-xe-17-book.html>
- **B.** Under the multiprotocol 'vrf definition' syntax, the interface is placed into the VRF by entering 'vrf forwarding CUSTOMER-A' at the interface configuration level. Applying this command before assigning the IP address is required; otherwise the IPv4 address will be removed when the VRF is later attached. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/iproute_pi/configuration/xe-17/iri-xe-17-book.html>
- **C.** The command 'ip vrf CUSTOMER-A' is used in global configuration mode to create a legacy IPv4-only VRF, not to bind an interface. It is also incompatible with the newer 'vrf definition' syntax used for multiprotocol VRFs. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/mp_l3_vpns/configuration/xe-17/mp-l3-vpns-xe-17-book.html>
- **D.** 'ip vrf forwarding' is the legacy interface command used with the older 'ip vrf' definition syntax. When the VRF is created with 'vrf definition', the correct binding command is 'vrf forwarding' without the 'ip' keyword. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/iproute_pi/configuration/xe-17/iri-xe-17-book.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-410%20c32eb87a%5D%20An%20engineer%20uses%20the%20modern%20multiprotocol%20VRF%20syntax%20('vrf%20d&exam=300-410&question=c32eb87a>)

</details>

## <a id="q-08d468a7"></a>Question 8 · ID 08d468a7

*Domain: Infrastructure Services*

A network engineer configures SNMPv3 informs from a Cisco router to a remote NMS. Polls work correctly, but informs are never received by the NMS. Which action must the engineer take to enable successful SNMPv3 inform delivery?

- **A.** Change the security level of the inform user from authPriv to noAuthNoPriv because informs cannot be encrypted
- **B.** Configure the remote NMS engineID on the router using the 'snmp-server engineID remote' command before creating the remote user
- **C.** Enable 'snmp-server trap-source Loopback0' on the router to force the inform to originate from a routable interface
- **D.** Increase the inform retry count and timeout using 'snmp-server host informs retries 10 timeout 30'

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** SNMPv3 informs fully support all three security levels, including authPriv with encryption. Downgrading security is not required and would weaken the deployment. The delivery issue with informs is caused by engineID localization requirements, not by encryption limitations. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/snmp/configuration/xe-16/snmp-xe-16-book/nm-snmp-snmpv3.html>
- **B.** Unlike traps and polls where the agent is authoritative, SNMPv3 informs require the router to know the authoritative engineID of the remote NMS so it can localize the authentication and privacy keys to match the receiver. The remote engineID must be configured first, and the remote user must then be tied to that engineID. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/snmp/configuration/xe-16/snmp-xe-16-book/nm-snmp-snmpv3.html>
- **C.** Specifying a trap-source interface only changes the source IP of outgoing notifications. It does not resolve the USM key localization requirement that causes informs to be discarded at the receiver due to engineID mismatch. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/snmp/configuration/xe-16/snmp-xe-16-book/nm-snmp-snmpv3.html>
- **D.** Retries and timeout only affect retransmission attempts when acknowledgements are not received. If the informs are being silently dropped due to engineID mismatch at the NMS, additional retries will not cause acceptance. The root cause is authoritative engineID localization, not transport timing. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/snmp/configuration/xe-16/snmp-xe-16-book/nm-snmp-snmpv3.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-410%2008d468a7%5D%20A%20network%20engineer%20configures%20SNMPv3%20informs%20from%20a%20Cisco%20ro&exam=300-410&question=08d468a7>)

</details>

## <a id="q-6230b7b1"></a>Question 9 · ID 6230b7b1

*Domain: Layer 3 Technologies*

An engineer configures two equal-cost static default routes, each tracked by an IP SLA object, to provide failover between two ISPs. After the primary ISP link fails, both routes remain in the routing table and traffic is load-balanced, sometimes creating asymmetric forwarding loops. What change ensures only one default route is active at a time?

- **A.** Apply a route-map with set ip next-hop recursive on one of the static routes to deactivate it when the other is active
- **B.** Replace the IP SLA icmp-echo probes with tcp-connect probes to the default gateways to force a single active path
- **C.** Assign a higher administrative distance to the secondary static route so it becomes a floating static backed by its own tracking object
- **D.** Configure both static routes with the same administrative distance and rely on CEF per-destination load balancing to choose one path

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Route-maps are not applied directly to static route definitions to control activation state. Tracking and administrative distance are the supported mechanisms for controlling which static route is active, not route-map next-hop manipulation. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/iproute_pi/configuration/15-mt/iri-15-mt-book/iri-rte-map.html>
- **B.** Changing the probe type affects how reachability is measured but not how the RIB selects between two equal-AD static routes. Both routes will still install as equal-cost paths when their tracks are up. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipsla/configuration/15-mt/sla-15-mt-book/sla_tcp_conn.html>
- **C.** Making the secondary static default a floating static route (for example, AD 10 on primary, AD 20 on secondary) ensures only the primary installs when its tracked object is up; the secondary is installed only when the primary is withdrawn by track failure. This removes asymmetric forwarding that occurs with equal-cost paths. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/iproute_pi/configuration/15-mt/iri-15-mt-book/iri-static-route.html>
- **D.** Equal AD static routes continue to load-balance when both tracked objects are up, which is the root cause of the problem. CEF per-destination hashing still uses both paths and does not enforce active/standby behavior. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipswitch/cef/configuration/15-mt/isw-cef-15-mt-book.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-410%206230b7b1%5D%20An%20engineer%20configures%20two%20equal-cost%20static%20default%20routes%2C&exam=300-410&question=6230b7b1>)

</details>

## <a id="q-f1136b7a"></a>Question 10 · ID f1136b7a

*Domain: Layer 3 Technologies*

Which command verifies that policy-based routing has been applied to a specific interface and displays the route-map name currently in use for PBR?

- **A.** show ip policy
- **B.** show route-map
- **C.** show ip interface brief
- **D.** show ip cef policy

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** The 'show ip policy' command lists all interfaces that have PBR applied along with the corresponding route-map name. It is the primary verification command for confirming that 'ip policy route-map' has been configured and associated with the correct interface. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/iproute_pi/configuration/15-mt/iri-15-mt-book/iri-pbr.html>
- **B.** The 'show route-map' command displays the content and match/set clauses of configured route-maps along with policy match counters, but it does not indicate on which interfaces the route-map has been applied for PBR purposes. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/iproute_pi/command/iri-cr-book/iri-s1.html>
- **C.** The 'show ip interface brief' command lists interfaces with their IP addresses and operational status. It does not show PBR configuration, route-map names, or policy application details. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/interface/command/ir-cr-book.html>
- **D.** This is not a valid Cisco IOS command for verifying PBR interface application. CEF show commands display FIB entries and adjacencies but do not list PBR-enabled interfaces with their route-map names. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipswitch_cef/command/isw-cef-cr-book.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-410%20f1136b7a%5D%20Which%20command%20verifies%20that%20policy-based%20routing%20has%20been%20ap&exam=300-410&question=f1136b7a>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Cisco. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← Cisco exams](../README.md) · [All exams](../../README.md)
