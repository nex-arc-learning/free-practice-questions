[← Cisco exams](../README.md) · [All exams](../../README.md)

# Cisco 300-440: ENCC – Cloud Connectivity — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [10 more free questions and the full practice exam](<https://nex-arc-learning.com/cisco/300-440>)

## <a id="q-84fe5d55"></a>Question 1 · ID 84fe5d55

*Domain: SD-WAN Cloud Connectivity*

A Cisco Catalyst SD-WAN engineer writes an application-aware routing policy for Microsoft Teams that references an SLA class with the 'strict' keyword and lists 'biz-internet' as the preferred-color. No backup-sla-preferred-color is configured. During a brownout, both transports violate the SLA. What happens to Teams traffic while the SLA is violated?

- **A.** The traffic is load-balanced across all overlay tunnels with packet duplication (FEC) until at least one transport meets the SLA again.
- **B.** The traffic is automatically sent through the vSmart controller, which forwards it to a healthy transit site until the SLA is restored.
- **C.** The traffic is dropped because the 'strict' keyword instructs the data plane to discard matching packets when no tunnel meets the SLA class.
- **D.** The traffic is forwarded over the preferred-color tunnel anyway because 'strict' applies only at policy commit time and does not affect runtime forwarding decisions.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Packet duplication and FEC are independent loss-mitigation features that must be configured explicitly; they are not triggered by 'strict' SLA violations. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/sdwan/configuration/policies/ios-xe-17/policies-book-xe/forward-error-correction.html>
- **B.** vSmart is a control-plane component and never forwards data-plane packets; SD-WAN data traffic always traverses cEdge-to-cEdge tunnels, regardless of policy state. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/sdwan/configuration/sdwan-xe-gs-book/system-overview.html>
- **C.** With the 'strict' option configured on the SLA class, the data policy enforces a hard match: if no available tunnel meets the SLA, matching application traffic is dropped rather than being forwarded over a non-compliant path, which is the defined behavior used when application correctness is preferred over best-effort delivery. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/sdwan/configuration/policies/ios-xe-17/policies-book-xe/application-aware-routing.html>
- **D.** The 'strict' keyword is enforced continuously in the data plane, not only at commit; runtime forwarding decisions reference the current SLA state and drop the flow when no compliant path exists. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/sdwan/configuration/policies/ios-xe-17/policies-book-xe/centralized-policy.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-440%2084fe5d55%5D%20A%20Cisco%20Catalyst%20SD-WAN%20engineer%20writes%20an%20application-aware&exam=300-440&question=84fe5d55>)

</details>

## <a id="q-e9d993bf"></a>Question 2 · ID e9d993bf

*Domain: Architecture Models*

An architect is documenting design trade-offs for terminating an internet-based IPsec VPN from a Cisco IOS XE router on an Azure VPN Gateway. The customer wants to use IKEv2 and run BGP across the tunnel so that on-premises and Azure VNet prefixes are exchanged dynamically. Which Azure VPN Gateway SKU and IOS XE tunnel type combination meets these requirements?

- **A.** Azure route-based VPN Gateway paired with a crypto map and proxy ACLs matching the VNet address space on IOS XE.
- **B.** Azure policy-based VPN Gateway paired with a crypto map and proxy ACLs on the IOS XE router.
- **C.** Azure route-based VPN Gateway paired with an IKEv2 IPsec VTI on the IOS XE router.
- **D.** Azure policy-based VPN Gateway paired with an IKEv2 IPsec VTI on the IOS XE router using static routing only.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Although an Azure route-based gateway supports BGP, a crypto-map design on IOS XE cannot carry BGP across the tunnel because traffic must traverse a routable tunnel interface, not a policy-based SA. Reference: <https://learn.microsoft.com/en-us/azure/vpn-gateway/vpn-gateway-bgp-overview>
- **B.** Azure policy-based gateways do not support BGP and are limited to single-SA, static-prefix tunnels, so they cannot meet the dynamic-routing requirement of the design. Reference: <https://learn.microsoft.com/en-us/azure/vpn-gateway/vpn-gateway-connect-multiple-policybased-rm-ps>
- **C.** Azure supports BGP only on route-based VPN gateways, and on IOS XE the equivalent route-based construct is a static or dynamic VTI, allowing IKEv2 and BGP to run across the tunnel as required. Reference: <https://learn.microsoft.com/en-us/azure/vpn-gateway/vpn-gateway-about-vpngateways>
- **D.** Azure policy-based gateways are not compatible with route-based VTI peers; the SA selectors negotiated by a policy-based gateway will not match the any/any selectors a VTI proposes. Reference: <https://learn.microsoft.com/en-us/azure/vpn-gateway/vpn-gateway-connect-multiple-policybased-rm-ps>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-440%20e9d993bf%5D%20An%20architect%20is%20documenting%20design%20trade-offs%20for%20terminatin&exam=300-440&question=e9d993bf>)

</details>

## <a id="q-1411bba0"></a>Question 3 · ID 1411bba0

*Domain: IPsec Cloud Connectivity*

After establishing an IKEv2/IPsec VTI tunnel and eBGP session between an on-premises Cisco IOS XE router and a Cisco Catalyst 8000V in AWS, EC2 instances in a VPC subnet whose default route points to the C8000v's LAN-side ENI cannot reach on-premises hosts. 'show ip route' on the C8000v lists the branch prefix learned via BGP, 'show crypto ipsec sa' shows encaps and decaps incrementing in both directions, and AWS VPC Flow Logs on the C8000v's LAN ENI mark the decrypted return packets as REJECT. Which change resolves the issue?

- **A.** Attach an IAM instance profile granting ec2:ModifyNetworkInterfaceAttribute to the C8000v.
- **B.** Replace the Elastic IP attached to the C8000v's WAN-side ENI with a Bring-Your-Own-IP (BYOIP) address.
- **C.** Add a secondary private IP for each on-premises subnet to the C8000v's LAN-side ENI.
- **D.** Disable source/destination check on the C8000v's LAN-side ENI through the EC2 console or API.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** IAM permissions control which API calls a principal may invoke; they do not influence whether AWS data-plane filtering on an ENI accepts or drops in-flight packets. Reference: <https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_switch-role-ec2_instance-profiles.html>
- **B.** The tunnel is already established and encrypted/decrypted packets are reaching the C8000v, so the public-side EIP is functioning correctly; BYOIP would not change how AWS treats forwarded LAN traffic. Reference: <https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-byoip.html>
- **C.** Secondary private IPs only add additional addresses owned by the ENI itself; they do not authorize the instance to forward packets sourced from foreign IP ranges such as the branch network. Reference: <https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/MultipleIP.html>
- **D.** By default an AWS ENI drops any packet whose source or destination IP does not match an address assigned to the ENI; because the C8000v forwards decrypted packets whose source is the remote branch (not its own ENI IP), source/destination check must be disabled on the LAN ENI for the instance to act as a router. Reference: <https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-eni.html#eni-basics>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-440%201411bba0%5D%20After%20establishing%20an%20IKEv2%2FIPsec%20VTI%20tunnel%20and%20eBGP%20sessio&exam=300-440&question=1411bba0>)

</details>

## <a id="q-075e0a38"></a>Question 4 · ID 075e0a38

*Domain: SD-WAN Cloud Connectivity*

A Cisco IOS XE SD-WAN branch edge has three biz-internet transports providing local DIA breakout, and Cloud OnRamp for SaaS is enabled for Salesforce. The engineer wants Salesforce flows to be distributed across any DIA interface whose latency is within 10 ms and loss within 1 percent of the best path, rather than pinning all flows to the single best interface. Which configuration achieves this?

- **A.** Configure equal-cost multipath under the BGP process so the Salesforce endpoint prefix is reachable across each biz-internet DIA transport simultaneously.
- **B.** Define an SLA class with latency 10 ms and loss 1 percent, then bind it to the three biz-internet TLOCs and let Cloud OnRamp share flows across compliant TLOCs.
- **C.** Build an application-aware routing policy that lists Salesforce, sets three preferred TLOC colors, and uses a backup-tloc-list of none across all biz-internet DIA exits.
- **D.** Set 'probe-path load-balance-dia latency-variance 10' and 'probe-path load-balance-dia loss-variance 1' under the Cloud OnRamp for SaaS probe configuration on the edge.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Cloud OnRamp for SaaS does not install per-application prefixes into BGP; ECMP on a default route would hash flows blindly and ignore the per-interface vQoE measurements that the requirement is based on. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/sdwan/configuration/cloudonramp/ios-xe-17/cloud-onramp-book-xe/cor-saas.html>
- **B.** SLA classes are AAR constructs measured by BFD between TLOCs, not by Cloud OnRamp HTTP probes to the SaaS endpoint, so they cannot govern DIA load balancing for Cloud OnRamp for SaaS. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/sdwan/configuration/policies/ios-xe-17/policies-book-xe/application-aware-routing.html>
- **C.** AAR steers traffic to TLOCs meeting an SLA class but operates independently of Cloud OnRamp for SaaS vQoE probing; it cannot share flows across DIA exits based on probe-measured latency and loss variance. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/sdwan/configuration/policies/ios-xe-17/policies-book-xe/application-aware-routing.html>
- **D.** These probe-path commands enable Cloud OnRamp for SaaS load balancing across DIA interfaces whose latency and loss are within the configured variance of the best path, exactly matching the requirement. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/sdwan/command/iosxe/qualified-cli-command-reference-guide/cor-saas-commands.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-440%20075e0a38%5D%20A%20Cisco%20IOS%20XE%20SD-WAN%20branch%20edge%20has%20three%20biz-internet%20tra&exam=300-440&question=075e0a38>)

</details>

## <a id="q-c64a2f37"></a>Question 5 · ID c64a2f37

*Domain: IPsec Cloud Connectivity*

An engineer terminates two HA VPN tunnels from a Cisco IOS XE router to Google Cloud and uses ECMP over the tunnel pair. Application owners report intermittent packet loss for a single high-throughput flow, and 'show crypto ipsec sa' on the IOS XE router shows a steadily incrementing '\#pkts replay failed' counter on the inbound SAs. Per-flow reordering caused by the GCP-side ECMP is suspected. Which change on the IOS XE router most directly addresses the symptom?

- **A.** Disable anti-replay globally with 'no crypto ipsec security-association replay' so that out-of-order packets are no longer discarded.
- **B.** Configure 'crypto ipsec security-association replay window-size 1024' so reordered ESP packets that arrive within a larger window are still accepted.
- **C.** Add 'set replay disable' under the IPsec transform-set so the HA VPN tunnels skip replay checks.
- **D.** Apply 'crypto ipsec df-bit clear' under the IPsec profile so reordered fragmented packets pass replay validation.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Disabling anti-replay entirely removes a key ESP integrity protection and contradicts both Cisco and Google security guidance, so it is not the appropriate remedy when widening the window is sufficient (.
- **B.** IOS XE supports increasing the anti-replay window up to 1024 packets; widening it lets legitimately reordered ESP packets pass replay validation rather than being silently dropped, which is the documented remedy for replay-failure counters in high-throughput IPsec designs (Reference: <https://www.cisco.com/c/en/us/support/docs/ip/internet-key-exchange-ike/116858-problem-replay-00.html>).
- **C.** 'set replay disable' is not a valid transform-set keyword on IOS XE; replay behavior is controlled through the 'crypto ipsec security-association replay' commands instead (Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/security/a1/sec-a1-cr-book/sec-cr-c5.html>).
- **D.** Clearing the DF bit influences IP fragmentation behavior of the encrypted packet but has no effect on the ESP sequence-number replay window, which is what is dropping the reordered packets (Reference: <https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/sec-vpn/b-security-vpn/m_sec-ipsec-antireplay-0.html>).

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-440%20c64a2f37%5D%20An%20engineer%20terminates%20two%20HA%20VPN%20tunnels%20from%20a%20Cisco%20IOS%20X&exam=300-440&question=c64a2f37>)

</details>

## <a id="q-94d10bcf"></a>Question 6 · ID 94d10bcf

*Domain: Operation*

On a Cisco IOS XE router backing up an eBGP session to an AWS Transit Gateway, the engineer intends a floating static route over an internet IPsec tunnel to be installed only when 'track 7' is Up. The configuration shows: 'ip sla 7 / icmp-echo 10.50.0.10 / frequency 5', 'track 7 ip sla 7 reachability', and 'ip route 10.50.0.0 255.255.0.0 Tunnel100 220'. The engineer notes that the static route appears in 'show ip route' as a backup candidate even after deliberately breaking probe reachability and confirming 'show track 7' reports Down. What is the cause?

- **A.** The floating static route was configured without the 'track 7' keyword, so its installation depends only on Tunnel100's line protocol, not on the IP SLA result.
- **B.** Track objects with type 'ip sla reachability' affect only routing-protocol neighbors and do not influence static route installation.
- **C.** The administrative distance of 220 is below the BGP backdoor threshold, so the static is preferred regardless of track state.
- **D.** Tunnel100's line protocol toggled to down, which forcibly inserted the route as a stale entry in the RIB.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Object tracking is bound to a static route only when the 'track &lt;object-id&gt;' keyword is appended to the 'ip route' statement; otherwise the route is governed solely by next-hop or exit-interface reachability and the IP SLA result has no effect on RIB installation. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/ip-addressing/b-ip-addressing/m_iap-eot-xe.html>
- **B.** IP SLA reachability tracks are commonly and explicitly supported for conditioning static routes via the 'track' keyword on the 'ip route' command; the limitation described does not exist. Reference: <https://www.cisco.com/c/en/us/td/docs/switches/lan/c9000/lyr3-fwd/enhanced-object-tracking/enhanced-object-tracking-configuration-guide/static-route-object-tracking.html>
- **C.** There is no 'BGP backdoor threshold' that overrides object tracking; backdoor is an unrelated BGP feature for changing AD on specific networks and does not impact how tracked statics install in the RIB.
- **D.** A static route pointing to an interface whose line protocol is down is withdrawn from the RIB, not inserted; the observed behavior is the opposite of what would happen if the tunnel were down. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/ip-addressing/b-ip-addressing/m_iap-eot-xe.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-440%2094d10bcf%5D%20On%20a%20Cisco%20IOS%20XE%20router%20backing%20up%20an%20eBGP%20session%20to%20an%20AW&exam=300-440&question=94d10bcf>)

</details>

## <a id="q-c28a640f"></a>Question 7 · ID c28a640f

*Domain: IPsec Cloud Connectivity*

An engineer wants a BGP session running over an IKEv2/IPsec VTI between an on-premises Cisco IOS XE router and a Cisco Catalyst 8000V in AWS to detect a failed forwarding path in under one second, without lowering BGP keepalive/hold timers to aggressive values. Which configuration achieves this on both routers?

- **A.** Enable IKEv2 Dead Peer Detection with 'crypto ikev2 dpd 2 2 on-demand' so BGP follows the tunnel state.
- **B.** Enable BFD on the VTI interface and add 'neighbor &lt;peer&gt; fall-over bfd' under the BGP address family.
- **C.** Lower the BGP keepalive and hold timers on the neighbor statement to 1 and 3 seconds respectively.
- **D.** Configure 'keepalive 1 3' under the Tunnel interface to send GRE keepalives every second.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** On-demand DPD only probes when no inbound IPsec traffic is seen and uses a multi-second interval; it cannot deliver sub-second failure notification to BGP, and a healthy data plane suppresses the probes entirely (Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/sec_conn_ike2vpn/configuration/xe-17/sec-flex-vpn-xe-17-book-cat8000/sec-cfg-ikev2-flex.html>).
- **B.** Configuring 'bfd interval ... min\_rx ... multiplier' on the VTI and binding the BGP neighbor to BFD with 'fall-over bfd' lets BFD detect a path failure in sub-second time and immediately notify BGP, which then tears the session down without touching BGP's own keepalive timers (Reference: <https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/ip-routing/b-ip-routing/m_irg-sup-for-bfd.html>).
- **C.** Sub-second detection is not achievable with BGP timers, whose minimum hold time is 3 seconds, and the requirement explicitly excludes lowering BGP timers (Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/iproute_bgp/configuration/xe-17/irg-xe-17-book/configuring-a-basic-bgp-network.html>).
- **D.** GRE keepalives are not supported on an IPsec VTI (tunnel mode ipsec ipv4), so the command is ignored and provides no path-failure signaling to BGP (Reference: <https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/sec-vpn/b-security-vpn/m_sec-ipsec-virt-tunnl-0.html>).

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-440%20c28a640f%5D%20An%20engineer%20wants%20a%20BGP%20session%20running%20over%20an%20IKEv2%2FIPsec%20&exam=300-440&question=c28a640f>)

</details>

## <a id="q-b2d33acb"></a>Question 8 · ID b2d33acb

*Domain: SD-WAN Cloud Connectivity*

An engineer enables Cisco Catalyst SD-WAN Cloud OnRamp for SaaS in Cisco Catalyst SD-WAN Manager and selects both Salesforce and Webex. After the commit, Salesforce shows valid vQoE scores at the branch Cisco IOS XE SD-WAN edge, but the Webex application status remains 'Unknown' and the edge sends no Webex probes. Which prerequisite must be enabled in Cisco Catalyst SD-WAN Manager?

- **A.** Cisco SD-AVC must be enabled in the Cisco Catalyst SD-WAN Manager cluster because Cloud OnRamp for SaaS for Webex and Microsoft 365 depends on SD-AVC.
- **B.** Configure NAT64 on the biz-internet transport because Webex responder endpoints answer only over IPv6 from the Cloud OnRamp probe agent.
- **C.** Enable Snort IPS/IDS under the localized security policy on the branch edge so that Webex application signatures are recognized and counted in vQoE.
- **D.** Push a Cflowd telemetry template to the branch edge so Cloud OnRamp can collect Webex flow records that vManage then converts into the vQoE score.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Cloud OnRamp for SaaS for Webex and Microsoft 365 explicitly requires that SD-AVC be enabled in SD-WAN Manager; without it, no Webex probes are generated and the application status remains 'Unknown'. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/sdwan/configuration/cloudonramp/ios-xe-17/cloud-onramp-book-xe/cloud-onramp-saas.html>
- **B.** Webex responder endpoints respond over IPv4; NAT64 is unrelated to enabling Webex probes in Cloud OnRamp for SaaS and is not a documented prerequisite. Reference: <https://www.cisco.com/c/en/us/solutions/collateral/enterprise-networks/sd-wan/nb-06-cloud-onramp-saas-faq-cte-en.html>
- **C.** Snort IPS is a security inspection feature and is unrelated to Cloud OnRamp for SaaS probe generation or vQoE scoring for Webex. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/sdwan/configuration/security/ios-xe-17/security-book-xe/intrusion-prevention.html>
- **D.** Cflowd exports flow records to a collector but is not the source of Cloud OnRamp vQoE; vQoE comes from active HTTP/responder probes, not from Cflowd flow exports. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/sdwan/configuration/policies/ios-xe-17/policies-book-xe/traffic-flow-monitor.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-440%20b2d33acb%5D%20An%20engineer%20enables%20Cisco%20Catalyst%20SD-WAN%20Cloud%20OnRamp%20for%20S&exam=300-440&question=b2d33acb>)

</details>

## <a id="q-2761f3ad"></a>Question 9 · ID 2761f3ad

*Domain: Operation*

While diagnosing Salesforce performance, an engineer runs 'show sdwan cloudexpress applications' on a branch cEdge and observes loss=0%, latency=42 ms, jitter=4 ms toward the Salesforce endpoint over biz-internet, yet the vQoE score is reported as 6 (yellow). Which factor best explains why the score is not green despite the apparently good measurements?

- **A.** A vQoE score below 8 is always caused by the cEdge having insufficient CPU to process probes, which adds artificial delay to the measurement.
- **B.** Yellow indicates that the probe is intermittently dropped by the SaaS endpoint, regardless of the loss percentage shown by the CLI command.
- **C.** The vQoE score is computed against per-application thresholds, and Salesforce uses stricter latency/jitter bounds than the raw values suggest, so 42 ms latency lands in the yellow band.
- **D.** The 'show sdwan cloudexpress applications' command displays instantaneous values, while the vQoE score is derived solely from BFD tunnel statistics between cEdges.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** cEdge platforms are sized to handle SaaS probing without measurable CPU-induced delay; vQoE scoring is the result of application-threshold mapping, not a platform performance limitation. Reference: <https://www.cisco.com/c/en/us/products/collateral/routers/catalyst-8000v-edge-software/datasheet-c78-744101.html>
- **B.** The loss column in the CLI already reflects probe drops by the SaaS endpoint; a yellow score with 0% reported loss must come from another factor in the score calculation, not from undetected probe drops. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/sdwan/configuration/cloudonramp/ios-xe-17/cloud-onramp-book-xe/cor-saas.html>
- **C.** Cloud OnRamp for SaaS uses application-specific loss, latency, and jitter thresholds to map raw probe measurements to a 0-10 vQoE score; a value such as 42 ms latency that is good for one app may fall in the yellow band for a latency-sensitive app like Salesforce. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/sdwan/configuration/cloudonramp/ios-xe-17/cloud-onramp-book-xe/cor-saas.html>
- **D.** BFD measures overlay tunnel health between SD-WAN peers; Cloud OnRamp for SaaS vQoE is computed from HTTP probes to the SaaS endpoint, not from BFD between cEdges.

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-440%202761f3ad%5D%20While%20diagnosing%20Salesforce%20performance%2C%20an%20engineer%20runs%20's&exam=300-440&question=2761f3ad>)

</details>

## <a id="q-8e7e45b7"></a>Question 10 · ID 8e7e45b7

*Domain: Design*

A Cisco Catalyst SD-WAN design must detect path degradation toward cloud workloads within one second and reroute critical SaaS flows to the healthy transport. Which combination of mechanisms should the architect specify in the design?

- **A.** OSPF hello/dead timers tuned to 1/4 seconds on the WAN interfaces, combined with a centralized data policy that drops traffic when OSPF adjacency flaps.
- **B.** IP SLA ICMP probes from each WAN Edge to a public DNS server, with EEM scripts to shut down the failing tunnel interface when probes fail.
- **C.** BFD with aggressive hello (300 ms) and multiplier 3 on both TLOCs, paired with an application-aware routing policy that uses BFD-measured loss, latency, and jitter to enforce SLA classes.
- **D.** Static default routes on both transports with equal administrative distance and PfRv3 monitoring to choose the best path to cloud destinations.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Catalyst SD-WAN transport tunnels use BFD, not OSPF, for liveness; tuning OSPF on the WAN side does not influence overlay tunnel detection or app-aware steering (Reference: <https://www.cisco.com/c/en/us/td/docs/routers/sdwan/configuration/routing/ios-xe-17/routing-protocols-configuration-guide/OMP-routing-protocol/omp-route-advertisements.html>).
- **B.** IP SLA plus EEM is an IOS XE legacy mechanism and is not the supported way to drive Catalyst SD-WAN path selection; it bypasses OMP and app-aware routing entirely (Reference: <https://www.cisco.com/c/en/us/td/docs/routers/sdwan/configuration/policies/ios-xe-17/policies-book-xe/application-aware-routing.html>).
- **C.** BFD at 300 ms x 3 yields \~900 ms detection, and app-aware routing uses those same BFD probes to compute per-tunnel loss/latency/jitter and steer flows to a TLOC meeting the SLA class, satisfying the sub-second reroute requirement (Reference: <https://www.cisco.com/c/en/us/td/docs/routers/sdwan/configuration/routing/ios-xe-17/routing-configuration-guide-17-x/bfd/bi-directional-forwarding-detection-bfd-.html>).
- **D.** PfRv3 is not used in Catalyst SD-WAN; overlay path selection is handled by OMP and app-aware routing using BFD measurements, not PfR (Reference: <https://www.cisco.com/c/en/us/td/docs/routers/sdwan/configuration/sdwan-xe-gs-book/system-overview.html>).

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-440%208e7e45b7%5D%20A%20Cisco%20Catalyst%20SD-WAN%20design%20must%20detect%20path%20degradation%20&exam=300-440&question=8e7e45b7>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Cisco. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← Cisco exams](../README.md) · [All exams](../../README.md)
