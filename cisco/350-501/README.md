[← Cisco exams](../README.md) · [All exams](../../README.md)

# Cisco 350-501: SPCOR – Service Provider Core — Free Practice Questions

10 sample questions from our full practice exam, with answers and explanations. [20 more free questions and the full practice exam](<https://nex-arc-learning.com/cisco/350-501>)

## <a id="q-01bc802c"></a>Question 1

*Domain: Architecture*

Unfragmented UDP packets from source port 123 of many changing hosts flood random destination ports of the server 203.0.113.10. Its TCP service and its UDP services must keep working, and their clients do not send from port 123. The border routers install flowspec rules and can match the UDP header of these packets, and no other rule or QoS policy conflicts. Which measure do you distribute through BGP?

- **A.** A flowspec rule for the server address, UDP and destination port 123, with traffic-rate 0
- **B.** A blackhole route for the server address, with a next hop that the border routers discard
- **C.** A flowspec rule for the server address and UDP without a port, with traffic-rate 0
- **D.** A flowspec rule for the server address, UDP and source port 123, with traffic-rate 0

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** The destination ports of the flood are random, so a rule for destination port 123 would match only a small part of the flood. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/asr9000/software/26xx/routing/configuration/guide/b-routing-cg-asr9000-26xx/implementing-bgp-flowspec.html>
- **B.** The participating border routers would discard the traffic that they receive for 203.0.113.10, whatever its protocol and port are. The clients that reach the server through them would lose its TCP and UDP services. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/asr9000/software/26xx/routing/configuration/guide/b-routing-cg-asr9000-26xx/implementing-bgp-flowspec.html>
- **C.** This rule stops the flood, but it discards all UDP traffic to the server, whatever its ports are. The UDP services of the server must keep working. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/asr9000/software/26xx/routing/configuration/guide/b-routing-cg-asr9000-26xx/implementing-bgp-flowspec.html>
- **D.** The rule matches the packets that have all three properties, and a traffic-rate of 0 discards them at the border. TCP traffic and UDP traffic from other source ports do not match this rule. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/asr9000/software/26xx/routing/configuration/guide/b-routing-cg-asr9000-26xx/implementing-bgp-flowspec.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B350-501%2001bc802c%5D%20Unfragmented%20UDP%20packets%20from%20source%20port%20123%20of%20many%20changi&exam=350-501&question=01bc802c>)

</details>

## <a id="q-76cbfbb3"></a>Question 2

*Domain: Networking*

In a Level 2 only network with narrow metrics, IPv4 static routes are redistributed into IS-IS with an external metric type, so that Level 2 intra-area routes with an internal metric type rank first. After the move to wide metrics, all these routes are advertised in TLV 135. What happens to the ranking by metric type?

- **A.** It is lost, because TLV 135 does not separate internal from external metrics
- **B.** It is lost, because TLV 135 carries a metric for internal prefixes only
- **C.** It remains, because TLV 135 keeps the metric type field of TLV 130 unchanged
- **D.** It remains, because external routes are still advertised in TLV 130

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** The old TLVs marked a metric as internal or external. TLV 135 does not support this distinction. Level 2 intra-area and Level 2 external routes share one preference class, so within it the metric value decides. Reference: <https://www.rfc-editor.org/rfc/rfc7775.html>
- **B.** TLV 135 carries a 32-bit metric for each prefix, also for redistributed ones. What is missing is the internal or external type of the metric. Reference: <https://www.rfc-editor.org/rfc/rfc7775.html>
- **C.** The internal and external metric type of TLVs 128 and 130 is one of the attributes that TLV 135 does not support. Reference: <https://www.rfc-editor.org/rfc/rfc7775.html>
- **D.** The scenario says that the routes are now in TLV 135. With wide metrics alone, the old TLV 130 is no longer generated. Reference: <https://www.rfc-editor.org/rfc/rfc3787.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B350-501%2076cbfbb3%5D%20In%20a%20Level%202%20only%20network%20with%20narrow%20metrics%2C%20IPv4%20static%20r&exam=350-501&question=76cbfbb3>)

</details>

## <a id="q-03af5ab8"></a>Question 3

*Domain: Networking*

An IOS XR router reaches three OSPFv2 peers through full-mesh circuits that carry no multicast. The primary addresses of all four interfaces are in one subnet with the same mask, and pings succeed. All use network non-broadcast with matching area and timers. The neighbor table is empty, and no neighbor-specific OSPF configuration exists. What is missing?

- **A.** A virtual link that names the router ID of each peer in the area
- **B.** A network statement that covers the shared subnet with a wildcard mask
- **C.** A priority of 255 on one router so that it becomes the DR
- **D.** A static neighbor entry for each peer under the OSPFv2 interface

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** A virtual link connects an area to the backbone through a transit area when it has no direct connection. The peers here share a subnet and an area, so discovery on the nonbroadcast circuits is the problem. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/asr9000/software/26xx/routing/configuration/guide/b-routing-cg-asr9000-26xx/implementing-ospf.html>
- **B.** On IOS XR the network command under OSPF selects the network type and takes no address range. The interface is already in the area, but no peer addresses are known on the nonbroadcast circuits. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/asr9000/software/routing/command/reference/b-routing-cr-asr9000/ospf-commands.html>
- **C.** Priority influences which router wins the election among neighbors that exchange Hellos. Without configured neighbors no Hellos reach the peers, so the neighbor table stays empty. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/asr9000/software/routing/command/reference/b-routing-cr-asr9000/ospf-commands.html>
- **D.** On a nonbroadcast network IOS XR needs one neighbor entry for each known neighbor. Entries for peers that may become DR or BDR should carry their nonzero priority, because the default in the entry is 0 and at startup Hellos go only to neighbors with a nonzero priority. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/asr9000/software/routing/command/reference/b-routing-cr-asr9000/ospf-commands.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B350-501%2003af5ab8%5D%20An%20IOS%20XR%20router%20reaches%20three%20OSPFv2%20peers%20through%20full-mes&exam=350-501&question=03af5ab8>)

</details>

## <a id="q-62339469"></a>Question 4

*Domain: Networking*

An IOS XR router in AS 64500 has redistribute bgp 64500 under router ospf 1, without a route policy. Prefixes learned from eBGP peers appear in OSPF, but the iBGP prefixes in the default IPv4 routing table do not. A review has approved advertising them as well. Which configuration command enables their redistribution?

- **A.** bgp redistribute-internal under router bgp 64500
- **B.** redistribute ospf 1 match internal under BGP IPv4 unicast
- **C.** default-information originate under router bgp 64500
- **D.** route-reflector-client under IPv4 unicast of the neighbors

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** By default, iBGP routes are not redistributed into an IGP. This command allows it. After the commit, IOS XR requires clear route \* to reinstall the existing BGP routes. Cisco advises caution, because iBGP routes in an IGP can cause routing loops inside the AS. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/asr9000/software/routing/command/reference/b-routing-cr-asr9000/bgp-commands.html>
- **B.** This statement brings OSPF internal routes into BGP. The iBGP prefixes have to go in the other direction, from BGP into OSPF, and internal here refers to OSPF route types. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/asr9000/software/routing/command/reference/b-routing-cr-asr9000/bgp-commands.html>
- **C.** This command concerns a default route that is redistributed into BGP. The missing prefixes are iBGP routes that should leave BGP toward OSPF. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/asr9000/software/routing/command/reference/b-routing-cr-asr9000/bgp-commands.html>
- **D.** This command decides whether routes from iBGP peers are reflected to other iBGP peers. It does not affect redistribution from BGP into OSPF. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/asr9000/software/routing/command/reference/b-routing-cr-asr9000/bgp-commands.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B350-501%2062339469%5D%20An%20IOS%20XR%20router%20in%20AS%2064500%20has%20redistribute%20bgp%2064500%20unde&exam=350-501&question=62339469>)

</details>

## <a id="q-935be9ca"></a>Question 5

*Domain: MPLS and Segment Routing*

MPLS OAM is enabled in a Unified MPLS network. Two IOS XR PEs in different IGP domains know the loopback 192.0.2.44/32 in the default VRF through BGP labeled unicast, and LDP supplies the transport labels inside each domain. LSP ping with the matching FEC type fails. Which command tests the labeled path hop by hop against the FEC type known at both PEs?

- **A.** traceroute mpls ipv4 192.0.2.44/32 fec-type bgp
- **B.** traceroute mpls ipv4 192.0.2.44/32 fec-type ldp
- **C.** traceroute 192.0.2.44 source Loopback0
- **D.** ping mpls ipv4 192.0.2.44/32 fec-type bgp repeat 100

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** LSP traceroute supports BGP signaled LSPs for IPv4 unicast prefixes in the default VRF, also in combination with LDP. The option states BGP as the type that both PEs use for this prefix. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/asr9000/software/26xx/mpls/configuration/guide/b-mpls-cg-asr9000-26xx/implementing-mpls-oam.html>
- **B.** This states LDP as the target FEC type, but both PEs know this loopback through BGP labeled unicast. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/asr9000/software/26xx/mpls/configuration/guide/b-mpls-cg-asr9000-26xx/implementing-mpls-oam.html>
- **C.** An IP traceroute sends IP probes. The target FEC that the routers can check is carried in an MPLS echo request, so this test does not check the BGP FEC of the prefix. Reference: <https://www.rfc-editor.org/rfc/rfc8029.html>
- **D.** The FEC type matches, but LSP ping checks the LSP end to end. More requests do not show the hop at which the path breaks. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/asr9000/software/mpls/command/reference/b-mpls-cr-asr9000/mpls-oam-commands.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B350-501%20935be9ca%5D%20MPLS%20OAM%20is%20enabled%20in%20a%20Unified%20MPLS%20network.%20Two%20IOS%20XR%20PE&exam=350-501&question=935be9ca>)

</details>

## <a id="q-ec0ffb04"></a>Question 6

*Domain: MPLS and Segment Routing*

An RSVP-TE link between two IOS XR routers is an Ethernet bundle with eight members. The loss of two members is acceptable. When a third member fails, Fast Reroute should move the protected LSPs to a backup tunnel on a separate path, although the other five links still work. The bundle may go down in this case. What provides this trigger?

- **A.** An RSVP bandwidth limit on the bundle
- **B.** BFD over the VLANs that use this bundle
- **C.** Node protection for the TE tunnels
- **D.** A minimum-links threshold on the bundle

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** This value sets the bandwidth that RSVP can reserve on the interface. It is not the threshold that compares the number of active members. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/asr9000/software/26xx/mpls/configuration/guide/b-mpls-cg-asr9000-26xx/implementing-mpls-te.html>
- **B.** BFD checks the forwarding connectivity to the neighbor and does not enforce a number of active members. A member failure that leaves the bundled VLAN up does not by itself bring down the BFD session. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/asr9000/software/26xx/routing/configuration/guide/b-routing-cg-asr9000-26xx/implementing-bfd.html>
- **C.** Node protection asks for a backup path that avoids the next router. It does not define how many bundle members may fail before FRR starts. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/asr9000/software/mpls/command/reference/b-mpls-cr-asr9000/mpls-traffic-engineering-commands.html>
- **D.** IOS XR can use minimum links as a threshold that triggers FRR over a bundle interface. With a minimum of six active links, the third failure leaves five links and takes the bundle down. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/asr9000/software/26xx/mpls/configuration/guide/b-mpls-cg-asr9000-26xx/implementing-mpls-te.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B350-501%20ec0ffb04%5D%20An%20RSVP-TE%20link%20between%20two%20IOS%20XR%20routers%20is%20an%20Ethernet%20bu&exam=350-501&question=ec0ffb04>)

</details>

## <a id="q-4130326f"></a>Question 7

*Domain: Services*

Each subnet of a tenant has hosts behind one EVPN PE only, and hosts in different subnets must reach each other. A PE should have bridge tables and IRB interfaces only for subnets with local hosts, and it must not keep ARP entries for remote hosts. Which integrated routing and bridging (IRB) design meets this?

- **A.** Symmetric IRB, with all tenant subnets on each PE
- **B.** Symmetric IRB, with only the local subnets on each PE
- **C.** Asymmetric IRB, with only the local subnets on each PE
- **D.** Asymmetric IRB, with all tenant subnets on each PE

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Symmetric IRB does not need subnets without local hosts on a PE. Bridge tables and IRB interfaces for all tenant subnets would go against the provisioning requirement. Reference: <https://www.rfc-editor.org/rfc/rfc9135.html>
- **B.** Both PEs route in symmetric IRB. A PE then keeps ARP entries for its local hosts and bridge tables for its locally configured subnets. Reference: <https://www.rfc-editor.org/rfc/rfc9135.html>
- **C.** In asymmetric IRB, the ingress PE delivers into the destination subnet itself. It needs all subnets of the tenant, including those that are not local. Reference: <https://www.rfc-editor.org/rfc/rfc9135.html>
- **D.** Asymmetric IRB could route between the subnets this way, but each PE would have subnets without local hosts and would keep ARP entries for remote hosts. Reference: <https://www.rfc-editor.org/rfc/rfc9135.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B350-501%204130326f%5D%20Each%20subnet%20of%20a%20tenant%20has%20hosts%20behind%20one%20EVPN%20PE%20only%2C%20a&exam=350-501&question=4130326f>)

</details>

## <a id="q-9d230075"></a>Question 8

*Domain: Services*

An ASR 9000 port has three EFPs: .1 with encapsulation dot1q 100, .2 with encapsulation dot1q 100 second-dot1q 20, and .3 with encapsulation default. The port uses the default QinQ EtherType. A frame arrives with two 802.1Q tags (EtherType 0x8100), outer VLAN 100 and inner VLAN 20. Which EFP processes it?

- **A.** EFP .3, because two EFPs match the same outer tag
- **B.** EFPs .1 and .2, because both of them match the frame
- **C.** EFP .2, because its match is more specific
- **D.** EFP .1, because the outer tag is matched first

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** The default EFP receives traffic that matches no other EFP of the port. This frame matches .2, and overlapping EFPs are allowed when an order can be determined. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/asr9000/software/26xx/l2vpn/configuration/guide/b-l2vpn-cg-asr9000-26xx/carrier-ethernet-model.html>
- **B.** A frame is processed by one EFP and is not copied to all that could match. The more specific match in .2 is applied before the one in .1. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/asr9000/software/26xx/l2vpn/configuration/guide/b-l2vpn-cg-asr9000-26xx/carrier-ethernet-model.html>
- **C.** IOS XR processes more specific matches before less specific ones. EFP .2 names both tags of the frame, while .1 names only the outer tag. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/asr9000/software/26xx/l2vpn/configuration/guide/b-l2vpn-cg-asr9000-26xx/carrier-ethernet-model.html>
- **D.** EFP .1 also matches the outer tag, but the order follows how specific the match is. The match on two tags in .2 comes before the match on one tag. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/asr9000/software/26xx/l2vpn/configuration/guide/b-l2vpn-cg-asr9000-26xx/carrier-ethernet-model.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B350-501%209d230075%5D%20An%20ASR%209000%20port%20has%20three%20EFPs%3A%20.1%20with%20encapsulation%20dot1q&exam=350-501&question=9d230075>)

</details>

## <a id="q-a4440329"></a>Question 9

*Domain: Services*

An IOS XR edge interface must continuously forward the high-rate video channel of source 192.0.2.10 and group 232.1.1.10 to a device that sends no IGMP reports. The packets arrive on the correct RPF interface and must not be punted to the route processor. Which command under this interface in router igmp meets the requirement?

- **A.** explicit-tracking VIDEO-CHANNEL-LIST
- **B.** access-group VIDEO-CHANNELS
- **C.** static-group 232.1.1.10 192.0.2.10
- **D.** join-group 232.1.1.10 192.0.2.10

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Explicit tracking records which IGMPv3 hosts joined a group, which lowers the leave latency. The attached device sends no reports, so there is no membership to track. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/asr9000/software/multicast/command/reference/b-multicast-cr-asr9000/m-igmp.html>
- **B.** The access-group command limits the groups that hosts on the interface may join. It creates no forwarding state for a device that sends no reports. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/asr9000/software/multicast/command/reference/b-multicast-cr-asr9000/m-igmp.html>
- **C.** The static-group command switches the packets of the channel out of the interface without a host report, provided that they arrive on the correct RPF interface. It has no impact on system performance. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/asr9000/software/multicast/command/reference/b-multicast-cr-asr9000/m-igmp.html>
- **D.** The join-group command makes the router itself a member, so the packets of the group are punted to the route processor. The requirement rules this out for the high-rate channel. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/asr9000/software/multicast/command/reference/b-multicast-cr-asr9000/m-igmp.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B350-501%20a4440329%5D%20An%20IOS%20XR%20edge%20interface%20must%20continuously%20forward%20the%20high-&exam=350-501&question=a4440329>)

</details>

## <a id="q-721e0de1"></a>Question 10

*Domain: Automation and Assurance*

A gNMI collector wants to stream an OpenConfig interfaces path that an IOS XR router supports. gRPC, TLS and the authorization of the collector already work, but the router configuration contains nothing under telemetry model-driven. What defines the sensor path and the stream mode for this subscription?

- **A.** The destination group that is configured on the router
- **B.** The subscription request that the collector sends
- **C.** The gRPC server block that is configured on the router
- **D.** The sensor group that is configured on the router

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** A destination group holds the address and the transport of a collector for dial-out. Here the collector opens the session and subscribes by gNMI. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/asr9000/software/26xx/programmability/configuration/guide/b-telemetry-cg-asr9000-26xx/dial-out-telemetry-session-from-router-to-destination.html>
- **B.** gNMI does not require a sensor path to be configured on the router beforehand. The collector requests the sensor paths and can specify a subscription mode for each path. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/asr9000/software/26xx/programmability/configuration/guide/b-programmability-cg-asr9000-26xx/use-grpc-protocol-to-define-network-operation-with-data-models.html>
- **C.** The gRPC settings make the gNMI service available to the collector. The paths and their modes are part of the request that the collector sends over this session. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/asr9000/software/26xx/programmability/configuration/guide/b-programmability-cg-asr9000-26xx/use-grpc-protocol-to-define-network-operation-with-data-models.html>
- **D.** A sensor group lists the paths for subscriptions that are configured on the router. A gNMI collector requests its paths itself, so this configuration is not needed here. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/asr9000/software/26xx/programmability/configuration/guide/b-programmability-cg-asr9000-26xx/use-grpc-protocol-to-define-network-operation-with-data-models.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B350-501%20721e0de1%5D%20A%20gNMI%20collector%20wants%20to%20stream%20an%20OpenConfig%20interfaces%20pa&exam=350-501&question=721e0de1>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Cisco. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← Cisco exams](../README.md) · [All exams](../../README.md)
