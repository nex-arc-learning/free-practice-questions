[← Cisco exams](../README.md) · [All exams](../../README.md)

# Cisco 350-401: ENCOR – Enterprise Core — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [10 more free questions and the full practice exam](<https://nex-arc-learning.com/cisco/350-401>)

## <a id="q-6abcbe44"></a>Question 1 · ID 6abcbe44

*Domain: Infrastructure*

A network architect is designing a multi-area OSPF campus network. One remote building has low-memory routers that cannot store a large LSDB, but the building also has a local ASBR redistributing routes from a legacy RIP domain. Which OSPF area type should be configured for this remote building's area?

- **A.** Standard area, because it supports all LSA types and allows full route redistribution
- **B.** Totally stubby area, because it provides maximum LSDB reduction with only a default route
- **C.** Stub area, because it reduces memory usage by filtering external LSAs from the LSDB
- **D.** NSSA, because it blocks Type 5 LSAs while allowing local route redistribution via Type 7 LSAs

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** A standard area supports all LSA types including Type 5 externals and permits route redistribution. However, it provides no LSDB size reduction because all external LSAs from the entire OSPF domain are flooded into the area, which contradicts the requirement for low-memory routers. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/iproute_ospf/configuration/xe-16/iro-xe-16-book.html>
- **B.** A totally stubby area provides the maximum LSDB reduction by blocking all Type 3, 4, and 5 LSAs except a single default Type 3 LSA. However, like stub areas, totally stubby areas prohibit any form of external route redistribution within the area, preventing the local ASBR from importing RIP routes. Reference: <https://www.cisco.com/c/en/us/support/docs/ip/open-shortest-path-first-ospf/13703-8.html>
- **C.** A stub area blocks Type 5 external LSAs, reducing LSDB size. However, stub areas prohibit any route redistribution within the area. Since the building has a local ASBR redistributing RIP routes, a stub area configuration would prevent these external routes from being imported into OSPF. Reference: <https://www.cisco.com/c/en/us/support/docs/ip/open-shortest-path-first-ospf/13703-8.html>
- **D.** An NSSA filters Type 5 AS-external LSAs from entering the area, reducing the LSDB size. Simultaneously, it permits local route redistribution by converting external routes into Type 7 LSAs that remain within the NSSA. The ABR translates selected Type 7 LSAs into Type 5 LSAs for the rest of the domain. This addresses both memory constraints and redistribution requirements. Reference: <https://www.cisco.com/c/en/us/support/docs/ip/open-shortest-path-first-ospf/6208-nssa.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B350-401%206abcbe44%5D%20A%20network%20architect%20is%20designing%20a%20multi-area%20OSPF%20campus%20ne&exam=350-401&question=6abcbe44>)

</details>

## <a id="q-867688b4"></a>Question 2 · ID 867688b4

*Domain: Network Assurance*

An engineer reviews the Cisco Catalyst Center Assurance Health dashboard and observes the overall network health displayed as 72%. What does this percentage represent?

- **A.** The percentage of time during the selected window that the network experienced zero packet loss
- **B.** The ratio of successful SNMP polling responses to total polling attempts against all managed devices
- **C.** The average bandwidth utilization measured across all monitored WAN interfaces on managed routers
- **D.** The proportion of managed network devices with a health score in the healthy range

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Zero packet loss duration is not the basis for the network health percentage. The dashboard aggregates individual device health scores — which factor in CPU, memory, link errors, and reachability — to determine what fraction of the device population is in healthy status. Reference: <https://www.cisco.com/c/en/us/support/cloud-systems-management/dna-center/series.html>
- **B.** SNMP polling success rates are an internal data collection metric, not the basis for the network health score. The health percentage reflects the proportion of devices classified as healthy based on multi-factor health scores computed from telemetry including CPU, memory, interface status, and reachability. Reference: <https://www.cisco.com/c/en/us/support/cloud-systems-management/dna-center/series.html>
- **C.** Average bandwidth utilization is a per-interface metric and is not how the overall network health percentage is calculated. The network health score is derived from the proportion of devices with healthy individual health scores, not from averaging any single performance metric like bandwidth. Reference: <https://www.cisco.com/c/en/us/support/cloud-systems-management/dna-center/series.html>
- **D.** The Catalyst Center Assurance Health dashboard calculates the overall network health percentage as the ratio of devices whose individual health score falls in the healthy range (typically 8-10 on a 1-10 scale) to the total number of managed devices. A score of 72% means 72% of devices are reporting healthy status while 28% are in fair or poor health categories. Reference: <https://www.cisco.com/c/en/us/support/cloud-systems-management/dna-center/series.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B350-401%20867688b4%5D%20An%20engineer%20reviews%20the%20Cisco%20Catalyst%20Center%20Assurance%20Heal&exam=350-401&question=867688b4>)

</details>

## <a id="q-c3c969e2"></a>Question 3 · ID c3c969e2

*Domain: Infrastructure*

An enterprise network engineer wants to influence outbound traffic to prefer routes learned from ISP-A over ISP-B on a single border router without affecting any other routers in the AS. Which BGP path attribute should the engineer configure?

- **A.** AS-PATH prepending, because adding AS hops controls local outbound traffic preferences
- **B.** Local Preference, because it overrides all other attributes in the selection process
- **C.** Weight, because it is local to the router and is not propagated to any BGP peers
- **D.** MED, because it is set locally and influences the entire AS routing decision

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** AS-PATH prepending is applied to outbound route advertisements to influence how remote ASes route traffic toward your network. It does not directly control outbound path selection on the local router. To influence outbound traffic, the engineer needs to modify attributes on received routes, not advertised routes. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/iproute_bgp/configuration/xe-16/irg-xe-16-book.html>
- **B.** Local Preference is evaluated after Weight in the best path algorithm, so it does not override all other attributes. More importantly, Local Preference is advertised to all iBGP peers within the AS, so changing it on one router would influence path selection on every iBGP router in the AS, not just the local router. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/iproute_bgp/configuration/xe-16/irg-xe-16-book.html>
- **C.** The Weight attribute is Cisco-proprietary and is local to the router where it is configured. It is never advertised to iBGP or eBGP neighbors, making it ideal for influencing path selection on a single router without affecting other routers in the AS. The highest Weight value is preferred. Reference: <https://www.cisco.com/c/en/us/support/docs/ip/border-gateway-protocol-bgp/13753-25.html>
- **D.** MED is used to influence how a neighboring AS enters your network. It is an optional non-transitive attribute sent to eBGP peers and does not control outbound path preference on the local router. MED is also evaluated much later than Weight in the best path algorithm. Reference: <https://www.cisco.com/c/en/us/support/docs/ip/border-gateway-protocol-bgp/13753-25.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B350-401%20c3c969e2%5D%20An%20enterprise%20network%20engineer%20wants%20to%20influence%20outbound%20t&exam=350-401&question=c3c969e2>)

</details>

## <a id="q-34c4c62e"></a>Question 4 · ID 34c4c62e

*Domain: Automation and Artificial Intelligence*

After obtaining a JSESSIONID cookie from the Cisco SD-WAN Manager API, an engineer retrieves a CSRF token from /dataservice/client/token. How must this CSRF token be used in subsequent API interactions?

- **A.** It must replace the JSESSIONID cookie as the sole authentication credential for all subsequent API requests
- **B.** It must be included in the JSON request body as a token field alongside the operational payload data
- **C.** It must be included as an X-XSRF-TOKEN header in all POST, PUT, and DELETE requests to prevent cross-site request forgery
- **D.** It must be appended as a query string parameter named csrf\_token in the URL of every API request

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** The CSRF token does not replace the JSESSIONID cookie. Both are required simultaneously — the JSESSIONID cookie maintains session state for all requests, while the CSRF token provides additional protection specifically for state-changing operations. Reference: <https://developer.cisco.com/docs/sdwan/>
- **B.** The CSRF token is not embedded in the JSON request body. Mixing security tokens with API payload data would require modifying every request schema. The vManage API uses the X-XSRF-TOKEN header to keep the security mechanism separate from the operational data. Reference: <https://developer.cisco.com/docs/sdwan/>
- **C.** The vManage API requires the CSRF token to be sent in the X-XSRF-TOKEN HTTP header for all state-changing operations (POST, PUT, DELETE). This protects against cross-site request forgery attacks by ensuring that only clients who completed the authentication flow can modify resources. GET requests do not require this token. Reference: <https://developer.cisco.com/docs/sdwan/>
- **D.** The CSRF token is transmitted via the X-XSRF-TOKEN HTTP header, not as a URL query parameter. Including security tokens in URLs exposes them in server logs and browser history, which is why vManage uses header-based token transmission. Reference: <https://developer.cisco.com/docs/sdwan/>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B350-401%2034c4c62e%5D%20After%20obtaining%20a%20JSESSIONID%20cookie%20from%20the%20Cisco%20SD-WAN%20Ma&exam=350-401&question=34c4c62e>)

</details>

## <a id="q-1a6c463d"></a>Question 5 · ID 1a6c463d

*Domain: Infrastructure*

A network engineer configures 'neighbor 192.168.1.2 weight 500' on Router R1 for an eBGP peer in AS 65002. R1 learns prefix 10.0.0.0/8 from this peer and then advertises it to iBGP peer R2 within AS 65001. What Weight value does R2 associate with this prefix?

- **A.** 32768, because R2 treats the iBGP-learned route as locally originated and assigns the default local origination Weight value automatically
- **B.** 0, because Weight is not carried in BGP update messages and defaults to 0 for routes learned from BGP peers
- **C.** 500, because Weight is an optional transitive BGP attribute that is included in all BGP UPDATE messages exchanged between peers
- **D.** 500, because the Weight attribute is propagated to iBGP peers within the same AS to maintain consistent path selection decisions

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** The Weight value of 32768 is only assigned to routes that are locally originated by the router itself, such as routes injected via the network statement or redistribute command. Routes learned from any BGP peer, whether iBGP or eBGP, default to a Weight of 0 unless explicitly overridden. Reference: <https://www.cisco.com/c/en/us/support/docs/ip/border-gateway-protocol-bgp/13753-25.html>
- **B.** The BGP Weight attribute is Cisco-proprietary and is local to the router where it is configured. It is not included in any BGP UPDATE messages sent to peers. When R2 receives the prefix via iBGP from R1, R2 assigns its own default Weight of 0 since no specific weight is configured on R2 for that neighbor. Reference: <https://www.cisco.com/c/en/us/support/docs/ip/border-gateway-protocol-bgp/13753-25.html>
- **C.** Weight is not defined in any BGP RFC and is not a BGP path attribute carried in UPDATE messages. It is a Cisco-proprietary, locally significant value used only for local best path selection. Optional transitive attributes like Community are carried in updates, but Weight is not among them. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/iproute_bgp/configuration/xe-16/irg-xe-16-book.html>
- **D.** Weight is never propagated in BGP UPDATE messages to any peer, whether iBGP or eBGP. It is strictly a local routing policy attribute. Each router in the AS must independently configure Weight if it wishes to influence its own local path selection for specific neighbors. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/iproute_bgp/configuration/xe-16/irg-xe-16-book.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B350-401%201a6c463d%5D%20A%20network%20engineer%20configures%20'neighbor%20192.168.1.2%20weight%205&exam=350-401&question=1a6c463d>)

</details>

## <a id="q-2b5a31db"></a>Question 6 · ID 2b5a31db

*Domain: Architecture*

In a Cisco Catalyst SD-WAN deployment, an engineer needs to create device configuration templates, manage software upgrades, and monitor overlay tunnel health from a single dashboard. Which SD-WAN component provides these management plane capabilities?

- **A.** vBond orchestrator
- **B.** vManage
- **C.** vSmart controller
- **D.** WAN Edge router

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** The vBond orchestrator operates in the orchestration plane, authenticating devices and facilitating initial connections between WAN Edge routers and controllers. It does not manage configuration templates, software upgrades, or network monitoring. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/sdwan/configuration/sdwan-xe-gs-book/system-overview.html>
- **B.** vManage (now Cisco Catalyst SD-WAN Manager) serves as the centralized management plane for the SD-WAN fabric. It provides the GUI and REST API for template-based configuration, policy creation, software image management, and network monitoring across all overlay devices. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/sdwan/configuration/sdwan-xe-gs-book/system-overview.html>
- **C.** The vSmart controller operates in the control plane, not the management plane. It distributes routing information and security policies to WAN Edge routers using OMP, but does not provide template management or a centralized monitoring dashboard. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/sdwan/configuration/sdwan-xe-gs-book/system-overview.html>
- **D.** WAN Edge routers operate in the data plane, forwarding user traffic and applying policies received from the controllers. They do not provide centralized management, template creation, or fabric-wide monitoring capabilities. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/sdwan/configuration/sdwan-xe-gs-book/system-overview.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B350-401%202b5a31db%5D%20In%20a%20Cisco%20Catalyst%20SD-WAN%20deployment%2C%20an%20engineer%20needs%20to%20&exam=350-401&question=2b5a31db>)

</details>

## <a id="q-acf35bad"></a>Question 7 · ID acf35bad

*Domain: Security*

A network engineer enables DHCP snooping on VLAN 10 on a Catalyst 9300 access switch. All access ports remain at the default trust state, and the uplink to the distribution switch is configured with 'ip dhcp snooping trust'. A rogue device connected to an access port begins transmitting DHCP Offer messages. What action does the switch take on these packets?

- **A.** The switch drops the DHCP Offer messages received on the untrusted access port
- **B.** The switch rate-limits the DHCP Offer messages to 15 packets per second on the untrusted access port
- **C.** The switch forwards the DHCP Offer if the source MAC address matches an existing snooping binding table entry
- **D.** The switch forwards the DHCP Offer messages but logs a syslog warning about the untrusted source port

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** When DHCP snooping is enabled, all ports default to untrusted. Untrusted ports permit only DHCP client-originated messages such as Discover and Request, and unconditionally drop DHCP server-originated messages such as Offer and Acknowledge. This prevents rogue DHCP servers from distributing malicious network configurations through access ports. Reference: <https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9300/software/release/17-9/configuration_guide/sec/b_179_sec_9300_cg/configuring_dhcp_snooping.html>
- **B.** The 15 packets per second rate limit is the default for Dynamic ARP Inspection on untrusted ports, not a DHCP snooping behavior. DHCP snooping unconditionally drops all DHCP server-originated messages on untrusted ports rather than rate-limiting them. Reference: <https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9300/software/release/17-9/configuration_guide/sec/b_179_sec_9300_cg/configuring_dai.html>
- **C.** DHCP snooping does not evaluate binding table entries when deciding whether to forward DHCP server messages on untrusted ports. All DHCP server messages including Offer and Acknowledge are unconditionally dropped on untrusted ports, regardless of whether any matching binding entry exists. Reference: <https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9300/software/release/17-9/configuration_guide/sec/b_179_sec_9300_cg/configuring_dhcp_snooping.html>
- **D.** DHCP snooping does not forward server messages received on untrusted ports under any circumstances. Untrusted ports unconditionally drop DHCP Offer and Acknowledge messages regardless of logging configuration. There is no forward-and-log behavior for server messages on untrusted ports. Reference: <https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9300/software/release/17-9/configuration_guide/sec/b_179_sec_9300_cg/configuring_dhcp_snooping.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B350-401%20acf35bad%5D%20A%20network%20engineer%20enables%20DHCP%20snooping%20on%20VLAN%2010%20on%20a%20Cat&exam=350-401&question=acf35bad>)

</details>

## <a id="q-06132a63"></a>Question 8 · ID 06132a63

*Domain: Virtualization*

Two virtual machines on the same ESXi host are assigned to the same distributed port group on a vSphere Distributed Switch. How does the vDS forward traffic between these two VMs?

- **A.** The vDS encapsulates traffic in VXLAN and routes it through the physical NIC to an overlay gateway
- **B.** The vDS sends traffic out the physical uplink to the access-layer switch which hairpins it back
- **C.** The vDS switches frames locally within the hypervisor without forwarding them to a physical uplink
- **D.** vCenter Server intercepts the frames and applies centralized routing before delivering them locally

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** VXLAN encapsulation is used for overlay networking across different hosts or Layer 3 boundaries, typically with NSX. For two VMs on the same host in the same port group, standard Layer 2 local switching occurs within the hypervisor without overlay encapsulation. Reference: <https://docs.vmware.com/en/VMware-NSX/index.html>
- **B.** Hairpinning traffic through a physical switch is unnecessary for VM-to-VM communication on the same host. Virtual switches are specifically designed to perform local switching within the hypervisor, avoiding the latency and bandwidth consumption of sending traffic to the physical network. Reference: <https://docs.vmware.com/en/VMware-vSphere/8.0/vsphere-networking/GUID-350344DE-483A-42ED-B0E2-C811EE927D59.html>
- **C.** When two VMs reside on the same host and share the same port group, the vSphere Distributed Switch performs local switching entirely within the hypervisor kernel. Frames are forwarded directly between the VM virtual NICs without traversing any physical network interface or external switch. Reference: <https://techdocs.broadcom.com/us/en/vmware-cis/vsphere/vsphere/8-0/vsphere-networking.html>
- **D.** vCenter Server manages vDS configuration but does not participate in the data-plane forwarding path. Frame switching between VMs occurs entirely within the ESXi hypervisor kernel, and vCenter has no role in runtime packet delivery. Reference: <https://techdocs.broadcom.com/us/en/vmware-cis/vsphere/vsphere/8-0/vsphere-networking.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B350-401%2006132a63%5D%20Two%20virtual%20machines%20on%20the%20same%20ESXi%20host%20are%20assigned%20to%20t&exam=350-401&question=06132a63>)

</details>

## <a id="q-5bfff809"></a>Question 9 · ID 5bfff809

*Domain: Security*

A Catalyst 9300 switch has DHCP snooping enabled on VLAN 20 and Dynamic ARP Inspection enabled on VLAN 20. A host on an untrusted access port obtains IP address 10.10.20.50 via DHCP. When this host sends ARP requests, what does DAI use to determine whether the ARP packets are valid?

- **A.** The DHCP snooping binding table entry mapping the host IP address to its MAC address
- **B.** The MAC address table entry that confirms the host MAC is learned on the correct switch port
- **C.** A reverse DNS query that resolves the host IP address and validates it against the source MAC address
- **D.** The switch local ARP cache that was populated when the host sent its first gratuitous ARP broadcast

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** DAI on untrusted ports intercepts ARP packets and validates the source IP-to-MAC mapping against the DHCP snooping binding table. When the host obtained its address via DHCP, the switch recorded the MAC address, IP address, VLAN, and interface in the binding table. DAI uses this entry to verify ARP legitimacy. Reference: <https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9300/software/release/17-x/configuration_guide/sec/b_17x_sec_9300_cg/configuring_dynamic_arp_inspection.html>
- **B.** The CAM (MAC address) table tracks which MAC addresses are learned on which ports for Layer 2 forwarding decisions. DAI does not use the CAM table for ARP validation — it specifically requires the DHCP snooping binding table or ARP ACLs to match IP-to-MAC associations in ARP packets. Reference: <https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9300/software/release/17-x/configuration_guide/sec/b_17x_sec_9300_cg/configuring_dynamic_arp_inspection.html>
- **C.** DAI does not perform DNS lookups of any kind. It operates entirely at Layer 2/3 by comparing ARP packet fields against the DHCP snooping binding table or ARP ACLs. DNS resolution plays no role in the DAI validation process. Reference: <https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9300/software/release/17-x/configuration_guide/sec/b_17x_sec_9300_cg/configuring_dynamic_arp_inspection.html>
- **D.** The switch ARP cache (used for Layer 3 forwarding on SVIs) is not consulted by DAI for ARP validation. DAI specifically relies on the DHCP snooping binding table or configured ARP ACLs to validate the source IP and MAC in ARP packets received on untrusted ports. Reference: <https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9300/software/release/17-x/configuration_guide/sec/b_17x_sec_9300_cg/configuring_dynamic_arp_inspection.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B350-401%205bfff809%5D%20A%20Catalyst%209300%20switch%20has%20DHCP%20snooping%20enabled%20on%20VLAN%2020%20&exam=350-401&question=5bfff809>)

</details>

## <a id="q-1c137302"></a>Question 10 · ID 1c137302

*Domain: Automation and Artificial Intelligence*

A network engineer configures an EEM applet: 'event manager applet LOGIN-PROTECT; event syslog pattern SEC\_LOGIN-4-LOGIN\_FAILED occurs 5 period 300; action 1.0 cli command enable; action 2.0 cli command configure terminal; action 3.0 cli command line vty 0 4; action 4.0 cli command access-class DENY-VTY in; action 5.0 cli command end; action 6.0 snmp-trap intdata 5 strdata VTY locked; action 7.0 syslog msg EEM: VTY access restricted'. What describes the behavior when this applet triggers?

- **A.** After 5 pattern matches in 300 seconds, EEM applies the access-class, sends the SNMP trap, then generates a syslog
- **B.** The SNMP trap and syslog actions execute before the CLI configuration commands to provide advance notification of the impending change
- **C.** The applet triggers on the first login failure syslog and sends the SNMP trap notification before applying any VTY configuration
- **D.** The applet detects 5 login failures then waits an additional 300 seconds before executing any of the configured remediation actions

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** The 'occurs 5 period 300' condition requires 5 matching syslog events within a 300-second window before the applet triggers. Once triggered, actions execute sequentially in ascending label order: CLI commands apply the VTY access-class (1.0-5.0), the SNMP trap is sent (6.0), and finally a syslog message is generated (7.0). Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/eem/configuration/xe-17/eem-xe-17-book.html>
- **B.** EEM actions are executed strictly in ascending numeric label order, not by action type priority. Since CLI commands have labels 1.0 through 5.0, they always execute before the SNMP trap at label 6.0 and the syslog action at label 7.0 regardless of action type. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/eem/configuration/xe-17/eem-xe-17-book.html>
- **C.** The 'occurs 5' parameter requires 5 matching syslog messages before the applet triggers, not just one. Additionally, EEM executes actions in ascending label order, meaning CLI configuration commands at labels 1.0-5.0 execute before the SNMP trap action at label 6.0. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/eem/configuration/xe-17/eem-xe-17-book.html>
- **D.** The 'period 300' parameter defines the rolling time window within which the 5 occurrences must be detected, not a post-detection delay. Once 5 matching messages appear within the 300-second window, the applet triggers and all configured actions execute immediately in label order. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/eem/configuration/xe-17/eem-xe-17-book.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B350-401%201c137302%5D%20A%20network%20engineer%20configures%20an%20EEM%20applet%3A%20'event%20manager%20&exam=350-401&question=1c137302>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Cisco. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← Cisco exams](../README.md) · [All exams](../../README.md)
