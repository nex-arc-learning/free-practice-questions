[← Cisco exams](../README.md) · [All exams](../../README.md)

# Cisco 300-420: ENSLD – Enterprise Design — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [10 more free questions and the full practice exam](<https://nex-arc-learning.com/cisco/300-420>)

## <a id="q-dda1bffa"></a>Question 1 · ID dda1bffa

*Domain: Network Services*

In a PIM-SM deployment with default Cisco IOS settings, what is the behavior of a last-hop DR after the first multicast packet for a group is received via the shared tree?

- **A.** The DR sends an (S,G) Join toward the source to switch to the shortest-path tree
- **B.** The DR keeps using the RPT until the source rate exceeds 8 kbps, then it switches
- **C.** The DR sends a PIM Register-Stop to the RP to terminate the registration process
- **D.** The DR remains on the shared tree permanently because spt-threshold defaults to infinity

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** With Cisco IOS the default ip pim spt-threshold is 0 kbps, so the last-hop DR switches from the RPT to the SPT as soon as the first packet arrives, sending an (S,G) Join toward the source. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipmulti_optim/configuration/12-4t/imc-optim-12-4t-book/imc_pim_sparse.html>
- **B.** No fixed 8 kbps trigger exists; the default threshold is 0 kbps, which causes an immediate switch on the first packet, not at a hardcoded rate. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipmulti_pim/configuration/15-mt/imc-pim-15-mt-book/imc-basic-cfg.html>
- **C.** Register-Stop is sent by the RP to the FHR DR (not by the LHR) once the RP has joined the SPT toward the source. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipmulti_pim/configuration/xe-16/imc-pim-xe-16-book/imc-basic-cfg.html>
- **D.** spt-threshold infinity is a non-default knob used to keep traffic on the RPT (for example with BIDIR-like designs); the default is 0 kbps, not infinity. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipmulti_optim/configuration/xe-3s/asr1000/imc-optim-xe-3s-asr1000-book/imc_pim_sparse.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-420%20dda1bffa%5D%20In%20a%20PIM-SM%20deployment%20with%20default%20Cisco%20IOS%20settings%2C%20what&exam=300-420&question=dda1bffa>)

</details>

## <a id="q-f179b32f"></a>Question 2 · ID f179b32f

*Domain: Advanced Addressing and Routing Solutions*

On an L1L2 border router that has IS-IS route leaking enabled, an engineer configures 'summary-address 10.0.0.0 255.0.0.0 level-1' under router isis. Which advertisement does this design control?

- **A.** Aggregation of Level-2 prefixes that are leaked down into the local Level-1 area, so L1-only routers see one summary instead of many specifics
- **B.** Aggregation of Level-1 prefixes advertised into Level 2; the level-1 keyword identifies the source level of the components
- **C.** Aggregation in both Level 1 and Level 2 simultaneously, regardless of the keyword used
- **D.** Aggregation of redistributed external prefixes only; internal IS-IS prefixes are not affected

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** The level keyword on summary-address selects the destination level into which the aggregate is injected; level-1 advertises the summary into Level 1, which is meaningful when L2 prefixes are being leaked down to L1. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/iproute_isis/command/irs-cr-book/irs-s1.html>
- **B.** The level keyword identifies the destination level of the summary, not the source of components; level-2 (the default) is what advertises the aggregate into L2. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/iproute_isis/command/irs-cr-book/irs-s1.html>
- **C.** Both directions require either the level-1-2 keyword or two separate summary-address statements; level-1 alone affects only L1. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/iproute_isis/command/irs-cr-book/irs-s1.html>
- **D.** summary-address aggregates any matching prefix in the IS-IS database, internal or redistributed, when injected into the specified level.

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-420%20f179b32f%5D%20On%20an%20L1L2%20border%20router%20that%20has%20IS-IS%20route%20leaking%20enable&exam=300-420&question=f179b32f>)

</details>

## <a id="q-574c26ff"></a>Question 3 · ID 574c26ff

*Domain: Network Services*

A design must give the operations team a single Catalyst Center dashboard that surfaces, for every managed Catalyst 9000 device, deviations such as running configuration drift from the intended template, software image noncompliance against the site golden image, and applicable Cisco PSIRT security advisories. Which Catalyst Center capability satisfies this requirement?

- **A.** Assurance Network Health dashboard
- **B.** Compliance dashboard
- **C.** Inventory page with Manageability column
- **D.** Software Image Management (SWIM) repository

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Network Health surfaces device reachability, CPU/memory, and link KPIs for operational health scoring; it does not report PSIRT advisories or configuration drift. Reference: <https://www.cisco.com/c/en/us/td/docs/cloud-systems-management/network-automation-and-management/dna-center/2-3-7/user_guide/b_cisco_dna_center_ug_2_3_7/m_monitor-and-troubleshoot-network-health.html>
- **B.** The Catalyst Center Compliance dashboard aggregates Startup vs Running, Image, PSIRT, Network Settings, Network Profile, Fabric, and Application Visibility compliance into a single per-device view, which matches the requirement for unified config-drift, image, and advisory visibility. Reference: <https://www.cisco.com/c/en/us/td/docs/cloud-systems-management/network-automation-and-management/dna-center/2-3-7/user_guide/b_cisco_dna_center_ug_2_3_7/m_compliance-audit-for-network-devices.html> Reference: <https://www.cisco.com/c/en/us/td/docs/cloud-systems-management/network-automation-and-management/dna-center/2-3-7/user_guide/b_cisco_dna_center_ug_2_3_7/m_manage-your-inventory.html>
- **C.** Inventory shows reachability and managed state but does not correlate intended templates, image goldens, or PSIRT exposure into a single drift view.
- **D.** SWIM stores and distributes images and tracks the golden image per site, but it does not expose configuration-template drift or PSIRT correlation in one dashboard.

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-420%20574c26ff%5D%20A%20design%20must%20give%20the%20operations%20team%20a%20single%20Catalyst%20Cen&exam=300-420&question=574c26ff>)

</details>

## <a id="q-a58f3742"></a>Question 4 · ID a58f3742

*Domain: Advanced Addressing and Routing Solutions*

A dual-RP enterprise edge router peers iBGP with route reflectors that do not advertise the BGP graceful restart capability. The platform supports SSO, and the design requires that an RP switchover not reset the iBGP sessions or cause traffic loss. Which feature satisfies this requirement without depending on peer participation?

- **A.** BGP Nonstop Routing (NSR) with SSO, which replicates BGP TCP and session state to the standby RP so the peers never observe the switchover.
- **B.** Increasing the iBGP hold-time to 720 seconds on every session so that the TCP connection survives the RP switchover without resetting BGP.
- **C.** BGP graceful-restart helper-only mode on the local router, which causes the route reflectors to retain stale routes during the local switchover.
- **D.** Configuring 'bgp graceful-restart restart-time 600' on the local router so that route reflectors honor the announced restart time even without GR awareness.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** BGP NSR with SSO replicates the TCP session and BGP state from the active RP to the standby RP, allowing a switchover to occur transparently to the peer; because the peer never sees the session drop, it does not need to be graceful-restart aware. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/iproute_bgp/configuration/xe-3s/irg-xe-3s-book/bgp-support-for-nonstop-routing-nsr-with-stateful-switchover-sso.html>
- **B.** Raising the BGP hold time does not preserve the underlying TCP socket; without NSR or GR, the TCP session is lost during a switchover and BGP will reset regardless of the hold timer.
- **C.** Helper-only mode allows the local router to retain stale routes for a restarting peer; it does not protect the local router's own sessions during its own RP switchover and still relies on the peer to be GR-capable in the reverse direction. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/iproute_bgp/configuration/xe-16/irg-xe-16-book/bgp-graceful-restart-per-neighbor.html>
- **D.** The restart-time value is signaled inside the BGP graceful restart capability and is only honored by peers that are themselves GR-aware; non-aware peers ignore the capability and reset the session on TCP loss. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/iproute_bgp/configuration/xe-16/irg-xe-16-book/bgp-graceful-restart-per-neighbor.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-420%20a58f3742%5D%20A%20dual-RP%20enterprise%20edge%20router%20peers%20iBGP%20with%20route%20refle&exam=300-420&question=a58f3742>)

</details>

## <a id="q-7d9bca86"></a>Question 5 · ID 7d9bca86

*Domain: WAN for Enterprise Networks*

A Cisco IOS XE FlexVPN hub must terminate IKEv2 site-to-site sessions from several hundred spokes whose addresses change frequently. The architect wants a single template-based configuration on the hub that automatically clones a per-session virtual-access interface for each spoke as it connects, with tunnel protection and routing applied. Which interface construct should the hub use?

- **A.** Dynamic Virtual Tunnel Interface (DVTI) sourced from a virtual-template
- **B.** Crypto map applied to the outside interface of the hub
- **C.** Static Virtual Tunnel Interface (SVTI) per spoke with a fixed tunnel destination
- **D.** mGRE tunnel with NHRP only and no tunnel protection

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** A DVTI on the hub uses a virtual-template that the IKEv2 profile references; on every successful negotiation IOS XE clones a virtual-access interface inheriting the template's IPsec, IP, and routing settings, which is the recommended FlexVPN hub model for many dynamic spokes. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/sec_conn_ike2vpn/configuration/xe-16-8/sec-flex-vpn-xe-16-8-book/sec-cfg-flex-serv.html>
- **B.** Crypto maps are policy-based and cannot bind dynamic per-peer routing or per-spoke virtual-access interfaces; they are explicitly not used in FlexVPN designs. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/sec_conn_ike2vpn/configuration/xe-16-10/sec-flex-vpn-xe-16-10-book/sec-cfg-ikev2-flex.html>
- **C.** An SVTI requires a known peer address for each tunnel and a separate interface per spoke, which does not scale and cannot accept spokes whose addresses are unknown in advance. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/sec_conn_vpnips/configuration/xe-16-12/sec-for-vpns-w-ipsec-xe-16-12-book/sec-ipsec-virt-tunnl.html>
- **D.** mGRE without IPsec tunnel protection leaves the overlay unencrypted and does not satisfy a FlexVPN encrypted-aggregation requirement. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/sec_conn_dmvpn/configuration/xe-16/sec-conn-dmvpn-xe-16-book/sec-conn-dmvpn-dmvpn.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-420%207d9bca86%5D%20A%20Cisco%20IOS%20XE%20FlexVPN%20hub%20must%20terminate%20IKEv2%20site-to-site&exam=300-420&question=7d9bca86>)

</details>

## <a id="q-ead6a15b"></a>Question 6 · ID ead6a15b

*Domain: WAN for Enterprise Networks*

A security policy requires DMVPN routers to authenticate NHRP control messages so that only authorized routers can register and resolve mappings within the DMVPN cloud. Which command applied on the tunnel interface satisfies this requirement?

- **A.** tunnel key &lt;number&gt;
- **B.** ip nhrp authentication &lt;string&gt;
- **C.** ip nhrp network-id &lt;id&gt;
- **D.** crypto isakmp key &lt;key&gt; address &lt;addr&gt;

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** The GRE tunnel key is used to demultiplex multiple GRE tunnels sharing endpoints; it is not authentication and provides no security. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/sec-vpn/b-security-vpn/m_sec-ipsec-virt-tunnl-0.html>
- **B.** Configures a clear-text authentication string carried in NHRP control packets; the value must match across all routers in the DMVPN cloud or NHRP messages are dropped. This is the purpose-built NHRP authentication mechanism. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipaddr_nhrp/configuration/xe-17/nhrp-xe-17-book/config-nhrp.html>
- **C.** Identifies the NHRP domain locally on the router for NHRP processing; it is not transmitted on the wire as an authentication credential. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipaddr_nhrp/configuration/xe-17/nhrp-xe-17-book/config-nhrp.html>
- **D.** Configures an IKE pre-shared key for IPsec peers; it authenticates IPsec, not NHRP control messages. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/sec-vpn/b-security-vpn/m_sec-cfg-ikev2-flex.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-420%20ead6a15b%5D%20A%20security%20policy%20requires%20DMVPN%20routers%20to%20authenticate%20NHR&exam=300-420&question=ead6a15b>)

</details>

## <a id="q-53264620"></a>Question 7 · ID 53264620

*Domain: Automation*

Which underlying protocol does gRPC use to transport model-driven telemetry messages between a Cisco IOS XR router and the collector?

- **A.** SSH on TCP/830
- **B.** TFTP over UDP/69
- **C.** SNMP over UDP
- **D.** HTTP/2

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** TCP/830 with SSH is the transport for NETCONF, not for gRPC telemetry streaming. Reference: <https://datatracker.ietf.org/doc/html/rfc6242>
- **B.** TFTP is a simple file transfer protocol with no session, encryption, or streaming semantics and is unrelated to telemetry. Reference: <https://datatracker.ietf.org/doc/html/rfc1350>
- **C.** SNMP is a separate management framework that does not provide the streaming model used by gRPC; UDP is connectionless and not used by gRPC.
- **D.** gRPC carries Protocol Buffers binary payloads over HTTP/2, taking advantage of HTTP/2 multiplexing, header compression, and bidirectional streaming for high-frequency telemetry export. Reference: <https://www.cisco.com/c/en/us/td/docs/iosxr/ncs560/programmability/711x/b-programmability-cg-711x-ncs560/grpc-session.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-420%2053264620%5D%20Which%20underlying%20protocol%20does%20gRPC%20use%20to%20transport%20model-d&exam=300-420&question=53264620>)

</details>

## <a id="q-af175762"></a>Question 8 · ID af175762

*Domain: Advanced Enterprise Campus Networks*

A campus access port connects to an unmanaged hub serving multiple non-VoIP workstations. The 802.1X design requires every workstation MAC behind the hub to be authenticated independently and to receive its own RADIUS authorization, rather than the first MAC opening the port for all. Which authentication host mode should be configured on the port?

- **A.** multi-domain
- **B.** multi-host
- **C.** multi-auth
- **D.** single-host

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Allows exactly one voice MAC and one data MAC and is intended for IP phone plus PC topologies, not multiple data workstations. Reference: <https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9300/software/release/17-9/configuration_guide/sec/b_179_sec_9300_cg/configuring_ieee_8021x_port_based_authentication.html>
- **B.** Only the first MAC authenticates; all subsequent MACs are forwarded without their own authentication, which violates the per-endpoint requirement. Reference: <https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9300/software/release/17-9/configuration_guide/sec/b_179_sec_9300_cg/configuring_ieee_8021x_port_based_authentication.html>
- **C.** Multi-auth requires each MAC observed on the port to authenticate via 802.1X or MAB independently and applies the per-session RADIUS authorization to that MAC only, satisfying per-endpoint enforcement behind a hub. Reference: <https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9300/software/release/17-9/configuration_guide/sec/b_179_sec_9300_cg/configuring_ieee_8021x_port_based_authentication.html>
- **D.** Permits only one MAC on the port and triggers a violation if a second MAC is seen, so it cannot serve multiple workstations through a hub. Reference: <https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9300/software/release/17-9/configuration_guide/sec/b_179_sec_9300_cg/configuring_ieee_8021x_port_based_authentication.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-420%20af175762%5D%20A%20campus%20access%20port%20connects%20to%20an%20unmanaged%20hub%20serving%20mu&exam=300-420&question=af175762>)

</details>

## <a id="q-527b35a9"></a>Question 9 · ID 527b35a9

*Domain: Advanced Enterprise Campus Networks*

A campus SD-Access fabric site uses two collocated border nodes that hand off three virtual networks to a single fusion router. The design requires active/active forwarding per virtual network and sub-second traffic recovery if either border fails. Which routing design between the borders and the fusion router meets the requirement?

- **A.** Configure per-VRF eBGP sessions from each border node to the fusion router and enable BGP multipath inside every VRF
- **B.** Use floating static routes per VRF on the fusion router pointing to a virtual IP shared by both borders
- **C.** Run OSPF in each VRF between the borders and the fusion router and rely on default ECMP
- **D.** Configure a single per-VRF iBGP session from one border to the fusion router and use HSRP between the borders

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Catalyst Center provisions a Layer 3 handoff as eBGP per VRF over 802.1Q sub-interfaces. Peering each border to the fusion in every VRF and enabling multipath gives equal-cost active/active forwarding per VN and breaks loops on bidirectional redistribution. Reference: <https://www.cisco.com/c/en/us/support/docs/cloud-systems-management/dna-center/213525-sda-steps-to-configure-fusion-router.html>
- **B.** Static floating routes converge only after the primary next hop is declared dead and provide active/standby behavior, not active/active per-VN forwarding. Reference: <https://www.cisco.com/c/en/us/support/docs/cloud-systems-management/dna-center/213525-sda-steps-to-configure-fusion-router.html>
- **C.** OSPF inside each VRF works for reachability but is not the Catalyst Center automated handoff method and does not provide the loop-prevention semantics that eBGP gives at the fabric edge. Reference: <https://www.cisco.com/c/en/us/td/docs/solutions/CVD/Campus/cisco-sda-design-guide.html>
- **D.** iBGP from only one border leaves the second border with no handoff session and HSRP is a first-hop protocol, not a per-VRF inter-domain routing solution. Reference: <https://www.cisco.com/c/en/us/support/docs/cloud-systems-management/dna-center/213525-sda-steps-to-configure-fusion-router.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-420%20527b35a9%5D%20A%20campus%20SD-Access%20fabric%20site%20uses%20two%20collocated%20border%20no&exam=300-420&question=527b35a9>)

</details>

## <a id="q-83798323"></a>Question 10 · ID 83798323

*Domain: Advanced Enterprise Campus Networks*

A campus expansion has temporarily partitioned OSPF area 0, and the architect plans a virtual link across an existing non-backbone area to restore backbone continuity without renumbering. Which area type is NOT permitted to serve as the virtual link's transit area?

- **A.** a stub or NSSA area
- **B.** a regular non-backbone area
- **C.** an area that already contains another ABR
- **D.** an area that carries inter-area Type 3 LSAs

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** RFC 2328 explicitly forbids virtual links from transiting stub areas (and by extension totally stubby, NSSA, or totally NSSA areas) because the transit area must carry full topology information including external LSAs to support the virtual adjacency. Reference: <https://www.cisco.com/c/en/us/support/docs/ip/open-shortest-path-first-ospf/13703-8.html>
- **B.** A regular (standard) non-backbone area is exactly the type that is permitted as a virtual link transit area; this option is the supported case, not the prohibited one. Reference: <https://www.cisco.com/c/en/us/support/docs/ip/open-shortest-path-first-ospf/13703-8.html>
- **C.** Multiple ABRs in the transit area pose no restriction on virtual link feasibility; the virtual link is built between two specific ABRs regardless of how many other ABRs share the area. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/iproute_ospf/configuration/xe-17/iro-xe-17-book/iro-cfg.html>
- **D.** Carrying Type 3 LSAs is normal for any non-stub area and is required for proper inter-area routing across the virtual link; this is not a disqualifying property. Reference: <https://www.cisco.com/c/en/us/support/docs/ip/open-shortest-path-first-ospf/47864-ospfdb5.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-420%2083798323%5D%20A%20campus%20expansion%20has%20temporarily%20partitioned%20OSPF%20area%200%2C%20&exam=300-420&question=83798323>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Cisco. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← Cisco exams](../README.md) · [All exams](../../README.md)
