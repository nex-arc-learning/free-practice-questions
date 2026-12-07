[← Cisco exams](../README.md) · [All exams](../../README.md)

# Cisco 300-415: ENSDWI – SD-WAN — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [10 more free questions and the full practice exam](<https://nex-arc-learning.com/cisco/300-415>)

## <a id="q-9eef5175"></a>Question 1 · ID 9eef5175

*Domain: Management and Operations*

A junior operator on the SD-WAN team has been granted the default 'operator' user group in Cisco SD-WAN Manager but cannot start a software upgrade task on WAN Edge routers. Which built-in user group must the operator be a member of to schedule and activate device software upgrades from SD-WAN Manager?

- **A.** operator
- **B.** tenantadmin
- **C.** netadmin
- **D.** basic

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** 'operator' is a read-only group; it can view but not initiate software upgrade tasks. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/sdwan/configuration/system-interface/ios-xe-17/systems-interfaces-book-xe-sdwan/user-access-authentication.html>
- **B.** 'tenantadmin' is used in multitenant deployments to manage a single tenant's resources and is not the default group for upgrade operations in single-tenant mode. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/sdwan/configuration/system-interface/ios-xe-17/systems-interfaces-book-xe-sdwan/user-access-authentication.html>
- **C.** The default 'netadmin' user group has full read/write access to all SD-WAN Manager features, including the Maintenance &gt; Software Upgrade workflow used to schedule and activate device upgrades. The 'operator' group is read-only by default. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/sdwan/configuration/system-interface/ios-xe-17/systems-interfaces-book-xe-sdwan/user-access-authentication.html>
- **D.** The 'basic' group provides limited read/write to interface and system data only and cannot launch upgrade tasks. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/sdwan/configuration/system-interface/ios-xe-17/systems-interfaces-book-xe-sdwan/user-access-authentication.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-415%209eef5175%5D%20A%20junior%20operator%20on%20the%20SD-WAN%20team%20has%20been%20granted%20the%20de&exam=300-415&question=9eef5175>)

</details>

## <a id="q-a9ff0b9c"></a>Question 2 · ID a9ff0b9c

*Domain: Policies*

An engineer's centralized data policy bound from-service to a branch site-list contains sequence 10, which matches the entire 10.10.0.0/16 source subnet with an accept action, and sequence 20, which matches DSCP EF and applies set local-tloc color mpls. After activation, voice from that subnet is not pinned to mpls and instead follows OMP best path, even though counters confirm the policy is installed. The engineer must restore the intended voice steering with the smallest change. What is the correct fix?

- **A.** Bind the DSCP EF sequence to a separate VPN-list with a higher numeric priority so vSmart evaluates that sequence before the broad sequence regardless of its position in the list.
- **B.** Add a count action to the broad accept sequence so the WAN Edge continues evaluating later sequences after recording the first match on those packets.
- **C.** Leave the order unchanged but convert the broad accept sequence into a default-action accept and move all set-actions into the default action, so every flow is permitted first and then re-matched against the DSCP EF criteria on a second evaluation pass.
- **D.** Reorder so the specific DSCP EF sequence precedes the broad subnet-accept sequence, because data policy sequences are evaluated top-down and the first matching sequence's action is applied.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Incorrect. Sequence evaluation is by position within the policy, not by VPN-list 'priority,' and splitting into another VPN-list does not change first-match ordering. Reordering the sequences is the correct fix. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/sdwan/configuration/policies/ios-xe-17/policies-book-xe/m-localized-policy.html>
- **B.** Incorrect. Adding count does not make an accept non-terminating; the accept still ends evaluation for matched packets. Sequence order, not a count action, governs which set-action applies. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/sdwan/configuration/policies/ios-xe-17/policies-book-xe/m-traffic-flow-monitoring.html>
- **C.** Incorrect. There is no second evaluation pass, and the default-action cannot carry per-match set-actions for selective steering. The fix is simply to order the specific sequence before the broad one. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/sdwan/configuration/policies/ios-xe-17/policies-book-xe/centralized-policy.html>
- **D.** Correct. Data policy sequences are processed in order, and the first match wins. The broad sequence 10 matches the voice packets first and accepts them, so sequence 20 never runs. Placing the specific DSCP EF sequence ahead of the broad accept lets the set local-tloc action take effect. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/sdwan/configuration/policies/ios-xe-17/policies-book-xe/centralized-policy.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-415%20a9ff0b9c%5D%20An%20engineer's%20centralized%20data%20policy%20bound%20from-service%20to%20&exam=300-415&question=a9ff0b9c>)

</details>

## <a id="q-1e64fb5d"></a>Question 3 · ID 1e64fb5d

*Domain: Controller Deployment*

After Cisco PKI has signed and installed certificates on all controllers, an administrator wants to safeguard against a vManage disaster-recovery event in which signed controller certificates would otherwise need to be re-issued. Which task should be performed on Cisco SD-WAN Manager?

- **A.** Generate a new CSR for each controller and submit it manually to Cisco PKI for resigning
- **B.** Take a configuration database backup so the installed controller certificates and serial numbers are preserved
- **C.** Export the Cisco PKI Smart Account token and store it on each controller's bootflash
- **D.** Disable the Cisco PKI authorization method and switch to Enterprise Root Certificate before recovery

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Re-generating CSRs creates new key pairs and certificates, which is unnecessary and disruptive when a database backup preserves the existing PKI state.
- **B.** A vManage configuration-database backup stores the issued controller certificates, the trusted serial-number list, and related PKI state, allowing them to be restored after a DR event without re-requesting certificates from Cisco PKI. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/sdwan/configuration/sdwan-xe-gs-book/sdwan-xe-disaster-recovery.html>
- **C.** There is no requirement to copy a Smart Account token to controller bootflash; certificates are already stored on each controller. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/sdwan/configuration/sdwan-xe-gs-book/cisco-sd-wan-overlay-network-bringup.html>
- **D.** Switching authorization methods invalidates existing certificates and forces re-issuance, which is the opposite of what is desired. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/sdwan/configuration/sdwan-xe-gs-book/cisco-sd-wan-overlay-network-bringup.html> Reference: <https://www.cisco.com/c/en/us/td/docs/routers/sdwan/configuration/sdwan-xe-gs-book/sdwan-xe-disaster-recovery.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-415%201e64fb5d%5D%20After%20Cisco%20PKI%20has%20signed%20and%20installed%20certificates%20on%20all&exam=300-415&question=1e64fb5d>)

</details>

## <a id="q-09caca08"></a>Question 4 · ID 09caca08

*Domain: Security and Quality of Service*

An engineer protects a real-time control-system application in VPN 50 at a remote site that suffers intermittent loss. The site has one MPLS IPsec transport (color mpls) to the regional hub. In the centralized data policy the engineer selects the Packet Duplication loss-correction action, matches the application, and attaches the policy in the from-service direction. After deployment, tunnel statistics show no duplicated packets and the impairment is unchanged, while reachability, BFD, and the SLA class are all healthy. Why is packet duplication failing to protect this flow?

- **A.** Packet duplication is only valid as an action inside an application-aware routing policy, so placing it in a centralized data policy prevents the router from ever creating duplicates.
- **B.** Packet duplication operates only on GRE-encapsulated tunnels, so an IPsec transport silently ignores the duplication action regardless of how the policy is matched.
- **C.** Packet duplication requires the SLA class to first declare the mpls tunnel out of profile on loss, latency, and jitter simultaneously before the router begins copying packets onto the reserved low-latency parity queue for that color.
- **D.** Packet duplication copies packets onto an alternate SD-WAN tunnel to the next hop, so a site with a single transport has no second tunnel to carry the duplicates and the feature cannot engage.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Incorrect. Packet duplication and FEC are loss-correction actions configured within a centralized data policy, not an app-aware routing SLA class. Placing it in the data policy is correct; the data policy is not the problem. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/sdwan/configuration/policies/ios-xe-17/policies-book-xe/packet-duplication.html>
- **B.** Incorrect. Packet duplication operates over SD-WAN IPsec tunnels, not GRE; the IPsec encapsulation here is fully supported. The encapsulation claim is reversed. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/sdwan/configuration/policies/ios-xe-17/policies-book-xe/packet-duplication.html>
- **C.** Incorrect. Packet duplication is not gated by an SLA class declaring a tunnel out of profile, and there is no reserved parity queue prerequisite; it duplicates onto an alternate tunnel when one exists. The described trigger chain is fabricated. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/sdwan/configuration/policies/ios-xe-17/policies-book-xe/packet-duplication.html>
- **D.** Correct. Packet duplication mitigates loss by duplicating packets onto an alternate available SD-WAN tunnel to the next-hop router, preferring a tunnel with a different local color. With only one mpls tunnel, there is no second path to carry the copies, so no duplicated packets are produced and the flow gains no resiliency. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/sdwan/configuration/policies/ios-xe-17/policies-book-xe/packet-duplication.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-415%2009caca08%5D%20An%20engineer%20protects%20a%20real-time%20control-system%20application%20&exam=300-415&question=09caca08>)

</details>

## <a id="q-59e6f98f"></a>Question 5 · ID 59e6f98f

*Domain: Policies*

A branch guest VPN uses local DIA on biz-internet and currently relies on Cisco Umbrella DNS-layer security, in which the WAN Edge acts as a DNS forwarder and sends guest DNS queries to Umbrella for domain enforcement. Compliance now mandates full inspection of guest web sessions — including IP and port filtering, URL/web-layer control, and file inspection — performed in the cloud rather than on the WAN Edge. The engineer must select the change that meets the new requirement. Which option satisfies it?

- **A.** Keep the DNS-layer Umbrella integration and add an on-box application-aware firewall, URL filtering, IPS, and AMP profile to the guest VPN so the edge performs deep inspection locally while DNS queries are still resolved by the Umbrella cloud service.
- **B.** Extend the existing DNS security policy with additional blocked categories and a local-domain bypass list so the DNS forwarder enforces URL and file controls during resolution.
- **C.** Redirect the guest VPN internet traffic to Cisco Umbrella through a SIG tunnel, which forwards the full traffic flow to the cloud for L3 through L7 inspection beyond DNS resolution.
- **D.** Replace DNS security with a centralized data policy that NATs guest flows out the local DIA interface, applying web-layer inspection inline as packets exit.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Incorrect. This performs the deep inspection on the WAN Edge, but the requirement explicitly mandates cloud-based inspection rather than on-box enforcement. It also leaves DNS resolution as the only cloud function, not full-flow inspection. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/sdwan/configuration/security/ios-xe-17/security-book-xe/m-secure-internet-gateway.html>
- **B.** Incorrect. DNS security operates only at name resolution; adding categories or a bypass list cannot deliver IP/port, full-URL, or file inspection because the DNS forwarder never sees the actual web session payload. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/sdwan/configuration/Policy-Groups/policy-groups/m-security-policy.html>
- **C.** Correct. DNS-layer security only inspects and enforces on DNS queries. To inspect the full session (IP/port, URL/web layer, and files) in the cloud, the branch must tunnel guest traffic to Umbrella via SIG, which sends the entire flow to the cloud security stack rather than just resolving domains. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/sdwan/configuration/security/ios-xe-17/security-book-xe/m-secure-internet-gateway.html>
- **D.** Incorrect. A NAT DIA action only breaks traffic out locally; it does not by itself perform web-layer or file inspection, and the inspection would be on-box rather than in the cloud as required. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/sdwan/configuration/security/ios-xe-17/security-book-xe/m-secure-internet-gateway.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-415%2059e6f98f%5D%20A%20branch%20guest%20VPN%20uses%20local%20DIA%20on%20biz-internet%20and%20curren&exam=300-415&question=59e6f98f>)

</details>

## <a id="q-14ea1f81"></a>Question 6 · ID 14ea1f81

*Domain: Architecture*

In an MRF fabric, branches in access region 2 cannot reach branches in access region 3, yet intra-region connectivity and reachability to each region's hub work normally. Control connections to the SD-WAN Controllers are healthy and the border routers report the correct Border-Router role. On region 2 edge routers, OMP routes for region 3 prefixes are absent from the table. The engineer suspects the inter-region route propagation at the border is broken. Which border-router behavior explains inter-region reachability and indicates what to verify to restore it?

- **A.** The SD-WAN Controller automatically leaks region 3 prefixes into region 2 without any border-router involvement, so the border-router role is irrelevant to inter-region routing.
- **B.** Border routers re-originate OMP routes between the core and their access region; verify that region 3 prefixes carried across the core are being re-advertised by region 2's border router into region 2.
- **C.** Border routers only forward data-plane traffic and never re-originate OMP routes, so the missing region 3 prefixes must originate from a control-policy filter on the controller.
- **D.** Region 2 edge routers must form direct SD-WAN tunnels to region 3's edge routers, so the fix is to enable a full-mesh data policy on the controller that disables border-router re-origination and lets the two access regions exchange OMP routes without ever traversing the core.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Incorrect. Inter-region prefix propagation in MRF depends on border routers re-originating routes between regions; the controller does not bypass them to leak prefixes directly between access regions. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/sdwan/configuration/hierarchical-sdwan/hierarchical-sdwan-guide/m-subregions.html>
- **B.** Correct. A border router re-originates routes learned in one region into the other region it belongs to, so region 3 prefixes reach region 2 by being re-originated through the core by each region's border routers. Missing region 3 prefixes in region 2 point to a re-origination failure at the border to verify. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/sdwan/configuration/hierarchical-sdwan/hierarchical-sdwan-guide/m-subregions.html>
- **C.** Incorrect. Re-originating OMP routes between an access region and the core is a defining border-router function, not solely a data-plane role; assuming they never touch OMP misdiagnoses the inter-region reachability failure. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/sdwan/configuration/hierarchical-sdwan/hierarchical-sdwan-guide/m-subregions.html>
- **D.** Incorrect. Edge routers in different access regions do not build direct cross-core tunnels; inter-region reachability depends on border-router re-origination through the core, not on disabling it. The proposed full-mesh override is not how MRF inter-region routing works. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/sdwan/configuration/hierarchical-sdwan/hierarchical-sdwan-guide/m-subregions.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-415%2014ea1f81%5D%20In%20an%20MRF%20fabric%2C%20branches%20in%20access%20region%202%20cannot%20reach%20b&exam=300-415&question=14ea1f81>)

</details>

## <a id="q-e6868dcf"></a>Question 7 · ID e6868dcf

*Domain: Security and Quality of Service*

A network engineer wants the Cisco Umbrella integration on a Catalyst SD-WAN WAN Edge router to send DNS lookups for risky domain categories (such as newly seen domains) to a cloud-based proxy for deeper URL and file inspection. Which Cisco Umbrella subscription package must the customer have to enable this Intelligent Proxy capability?

- **A.** Cisco Umbrella DNS Security Essentials
- **B.** Cisco Umbrella Investigate API license
- **C.** Cisco Umbrella DNS Security Advantage
- **D.** Cisco Umbrella Insights free trial license

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** DNS Security Essentials provides DNS-layer category and threat blocking but does not include the Intelligent Proxy. Reference: <https://www.cisco.com/c/en/us/products/collateral/security/umbrella/datasheet-c78-742916.html>
- **B.** Investigate is a threat-intelligence research subscription and does not enable the Intelligent Proxy on policies. Reference: <https://www.cisco.com/c/en/us/products/security/umbrella/index.html>
- **C.** The Intelligent Proxy (selective cloud proxy) feature is included with the DNS Security Advantage package; the Essentials tier provides only DNS-layer blocking and category enforcement. Reference: <https://www.cisco.com/c/en/us/products/collateral/security/umbrella/datasheet-c78-742916.html>
- **D.** A free trial does not unlock the Intelligent Proxy capability for production policies. Reference: <https://www.cisco.com/c/en/us/products/security/umbrella/index.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-415%20e6868dcf%5D%20A%20network%20engineer%20wants%20the%20Cisco%20Umbrella%20integration%20on%20a&exam=300-415&question=e6868dcf>)

</details>

## <a id="q-58ea9b3a"></a>Question 8 · ID 58ea9b3a

*Domain: Architecture*

In the Cisco Catalyst SD-WAN Cloud OnRamp for IaaS workflow, when an administrator maps a discovered AWS host VPC or Azure host VNet to a transit VPC/VNet, which additional selection in vManage determines which segment of the SD-WAN overlay the host workloads will be placed into?

- **A.** The TLOC color value configured on the transit VPC WAN Edge transport interfaces
- **B.** The service VPN (segment) identifier associated with the host VPC/VNet mapping
- **C.** The vSmart controller affinity group assigned to the WAN Edges in the host VPC/VNet
- **D.** The OMP graceful restart timer value applied to advertised host VPC/VNet prefixes

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** TLOC color identifies the WAN transport (e.g., biz-internet, mpls) used by tunnels between WAN Edges; it does not select the service-side VPN segment for a mapped host VPC or VNet. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/sdwan/configuration/policies/ios-xe-17/policies-book-xe/centralized-policy.html>
- **B.** Each host VPC or VNet mapping in Cloud OnRamp for IaaS is bound to a service-side VPN ID configured on the transit WAN Edges. That VPN selection determines which overlay segment the host workloads join, preserving end-to-end VRF segmentation between branch and cloud. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/sdwan/configuration/cloudonramp/ios-xe-17/cloud-onramp-book-xe/m-cloud-onramp-iaas-wan.html>
- **C.** Controller affinity steers WAN Edges to a preferred set of vSmart controllers for control plane scaling; it does not influence which service VPN a mapped host network is placed into. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/sdwan/configuration/sdwan-xe-gs-book/cisco-sd-wan-overlay-network-bringup.html>
- **D.** The OMP graceful restart timer governs route persistence during controller restarts and has no role in determining the overlay segment a mapped cloud network joins. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/sdwan/configuration/routing/ios-xe-17/routing-protocols-configuration-guide/OMP-routing-protocol/omp-route-advertisements.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-415%2058ea9b3a%5D%20In%20the%20Cisco%20Catalyst%20SD-WAN%20Cloud%20OnRamp%20for%20IaaS%20workflow%2C&exam=300-415&question=58ea9b3a>)

</details>

## <a id="q-474c4c2c"></a>Question 9 · ID 474c4c2c

*Domain: Router Deployment*

During a ZTP rollout of vEdge routers, several branches boot, receive DHCP on the WAN port, resolve the ZTP server, and get redirected to the vBond validator, yet the routers never finish joining the overlay and never receive a configuration. The organization-name and vBond IP in Administration &gt; Settings are correct, certificates are valid, and the WAN transport is reachable. The engineer suspects a SD-WAN Manager preparation step was skipped. Which prerequisite most likely remains unmet for these devices to complete ZTP successfully?

- **A.** An enterprise root-CA certificate must be manually installed on each vEdge over the console, because ZTP cannot distribute the root chain to hardware routers automatically.
- **B.** A static default route and loopback system-IP must be pre-configured on each router's bootflash, because ZTP requires a saved bootstrap file to redirect to vBond.
- **C.** A centralized control policy must be created on vSmart and applied to the branch site-list before ZTP completes, because vBond will not hand the routers their vManage and vSmart addresses until the OMP route table has been populated for the site.
- **D.** Each router's authorized serial/chassis number must be uploaded or synced into SD-WAN Manager's WAN Edge device list, and a device configuration must be attached to it.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Incorrect. vEdge hardware carries identity in its trusted board ID chip, and root certificates can be distributed automatically or during the provisioning process; manual per-device console installation is not a ZTP prerequisite. Reference: <https://www.cisco.com/c/en/us/td/docs/solutions/CVD/SDWAN/cisco-sdwan-design-guide.html>
- **B.** Incorrect. ZTP is the automated, no-touch path and does not depend on a pre-saved bootflash file; the device learns reachability via DHCP and is redirected by the ZTP server, which the scenario confirms already happened. Reference: <https://www.cisco.com/c/en/us/support/docs/routers/vedge-router/220445-onboard-new-vedge-device-by-sd-wan-ztp-p.html>
- **C.** Incorrect. Control connections and onboarding occur independently of any centralized policy; vBond brokers the vManage and vSmart addresses based on authentication, not on OMP routes, so a missing control policy is not the cause. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/sdwan/configuration/sdwan-xe-gs-book/cisco-sd-wan-overlay-network-bringup.html>
- **D.** Correct. The controllers can validate and authenticate a WAN Edge only if its serial and chassis numbers are present in the authorized device list, and SD-WAN Manager pushes configuration only when a device configuration is attached. Missing either step explains devices that reach vBond but never fully onboard or receive a config. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/sdwan/configuration/sdwan-xe-gs-book/cisco-sd-wan-overlay-network-bringup.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-415%20474c4c2c%5D%20During%20a%20ZTP%20rollout%20of%20vEdge%20routers%2C%20several%20branches%20boot&exam=300-415&question=474c4c2c>)

</details>

## <a id="q-3957bad2"></a>Question 10 · ID 3957bad2

*Domain: Router Deployment*

After attaching an updated device template containing a new OSPF feature template to a hub cEdge, an engineer must confirm from SD-WAN Manager—without opening an SSH session to the router—whether the service-side OSPF adjacency to the core has reached full state and which interfaces are participating. Which SD-WAN Manager capability provides this per-device protocol state for validation?

- **A.** The OMP feature template preview, which renders the live OSPF neighbor table once the device template is committed to the cEdge.
- **B.** The Configuration &gt; Templates device-template status page, which displays OSPF adjacency counters next to the template push results and automatically flags any neighbor that fails to reach full state during the attach operation.
- **C.** The Monitor &gt; Devices Real Time view, which queries the selected cEdge on demand for OSPF neighbor and interface state.
- **D.** The vSmart control-connections dashboard, which lists service-side OSPF neighbors because OMP relays their adjacency state to the controller.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Incorrect. A feature template preview shows intended configuration, not live operational state, and the OMP template does not display OSPF adjacencies. Real Time monitoring provides the actual neighbor status. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/sdwan/configuration/Monitor-And-Maintain/monitor-maintain-book/m-troubleshooting.html>
- **B.** Incorrect. The device-template status page reports template push/attach success, not live OSPF neighbor state; it does not poll protocol adjacencies. Real Time monitoring is the correct tool for protocol verification. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/sdwan/configuration/system-interface/ios-xe-17/systems-interfaces-book-xe-sdwan/configure-devices.html>
- **C.** Correct. The Real Time monitoring view under Monitor &gt; Devices issues live operational queries to a chosen device, including OSPF neighbor and OSPF interface data, letting the engineer verify adjacency state directly in SD-WAN Manager without a CLI session. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/sdwan/configuration/Monitor-And-Maintain/monitor-maintain-book/m-network.html>
- **D.** Incorrect. vSmart tracks control connections and OMP peering, not service-side IGP adjacencies; OSPF neighbor state is not relayed to the controller. Use the Real Time device view instead. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/sdwan/configuration/Monitor-And-Maintain/monitor-maintain-book/vmanage-monitor-overview.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-415%203957bad2%5D%20After%20attaching%20an%20updated%20device%20template%20containing%20a%20new%20&exam=300-415&question=3957bad2>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Cisco. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← Cisco exams](../README.md) · [All exams](../../README.md)
