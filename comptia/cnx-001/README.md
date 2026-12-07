[← CompTIA exams](../README.md) · [All exams](../../README.md)

# CompTIA CNX-001: CloudNetX — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [20 more free questions and the full practice exam](<https://nex-arc-learning.com/comptia/cnx-001>)

## <a id="q-a681f89f"></a>Question 1 · ID a681f89f

*Domain: Network troubleshooting*

An organization has three VPCs: VPC-A hosts shared services, VPC-B hosts production workloads, and VPC-C hosts development workloads. VPC-A is peered with VPC-B, and VPC-A is peered with VPC-C. Instances in VPC-B cannot communicate with instances in VPC-C, although both VPCs can successfully reach resources in VPC-A. Which of the following explains this connectivity failure?

- **A.** VPC peering does not support transitive routing, requiring a direct peering connection between VPC-B and VPC-C
- **B.** The security groups on VPC-A instances must be updated to allow forwarded traffic between VPC-B and VPC-C
- **C.** A static route must be added to VPC-A's route table to enable packet forwarding between VPC-B and VPC-C
- **D.** DNS hostname resolution must be enabled on all peering connections before cross-VPC traffic can be routed

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** VPC peering is a point-to-point connectivity mechanism that does not support transitive peering relationships. Traffic cannot route from VPC-B through VPC-A to reach VPC-C even though both are independently peered with VPC-A. Each pair of VPCs that needs to communicate must have its own direct peering connection. Alternatively, a transit gateway can act as a central hub to provide transitive routing and eliminate the need for full-mesh peering at scale. Reference: <https://docs.aws.amazon.com/vpc/latest/peering/vpc-peering-basics.html>
- **B.** Security groups control traffic to and from specific instances but cannot enable transit routing through a VPC. Even if security groups on VPC-A instances were configured to allow all traffic from any source, VPC peering fundamentally does not forward traffic from one peering connection out through another. The non-transitive nature of VPC peering is an architectural limitation of the service, not a security group configuration issue that can be resolved by modifying rules. Reference: <https://docs.aws.amazon.com/vpc/latest/peering/vpc-peering-basics.html>
- **C.** Adding routes to VPC-A's route table cannot enable transit routing between VPC-B and VPC-C because VPC peering does not support transitive traffic regardless of route table entries. Route tables in VPC peering determine how each VPC directs traffic to its own direct peer, but they cannot instruct VPC-A to forward packets between two separate peering connections. This is a fundamental architectural limitation of the peering service. Reference: <https://docs.aws.amazon.com/vpc/latest/peering/vpc-peering-basics.html>
- **D.** DNS hostname resolution settings on VPC peering connections determine whether public DNS hostnames resolve to private IP addresses across the peering, but they do not affect IP-level routing or the ability to forward packets between VPCs. DNS settings control name resolution behavior, not packet routing behavior, and enabling them on all peering connections would not overcome the non-transitive routing limitation of VPC peering. Reference: <https://docs.aws.amazon.com/vpc/latest/peering/vpc-peering-basics.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BCNX-001%20a681f89f%5D%20An%20organization%20has%20three%20VPCs%3A%20VPC-A%20hosts%20shared%20services%2C&exam=CNX-001&question=a681f89f>)

</details>

## <a id="q-8e834d75"></a>Question 2 · ID 8e834d75

*Domain: Network security*

After deploying a CASB in API mode for its sanctioned cloud applications, a security team discovers that employees are exfiltrating sensitive financial data from corporate laptops to unsanctioned personal cloud storage services. The API-based CASB cannot detect or prevent these uploads because it has no integration with the unsanctioned services. Which change to the CASB deployment would address this gap?

- **A.** Add forward proxy mode for inline enforcement
- **B.** Switch to reverse proxy mode
- **C.** Increase the API scanning frequency
- **D.** Extend API connectors to unsanctioned services

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** A CASB forward proxy sits inline with outbound user traffic on managed devices, inspecting uploads to both sanctioned and unsanctioned cloud applications in real time. Adding forward proxy alongside the existing API deployment creates a multimode architecture that covers data at rest through API scanning and data in motion through inline inspection. Reference: <https://cloudsecurityalliance.org/research/guidance/>
- **B.** A CASB reverse proxy is positioned in front of sanctioned cloud applications through identity provider redirection, providing real-time session controls for those specific applications. Reverse proxy mode cannot intercept traffic destined for unsanctioned services because it only handles sessions that are redirected through the sanctioned application's authentication flow and identity provider integration. Reference: <https://cloudsecurityalliance.org/research/guidance/>
- **C.** Increasing the API scanning interval reduces the time between scans but does not expand the scope of services the CASB can monitor. API scanning only operates against sanctioned applications where the organization has established authorized API integration, so personal unsanctioned cloud storage services remain outside the reach of API-based controls regardless of how frequently scans execute. Reference: <https://cloudsecurityalliance.org/research/guidance/>
- **D.** API-based CASB integration requires the target cloud service to expose API access and the organization to hold administrative control over the service tenant. Unsanctioned personal cloud storage accounts are individually owned by employees rather than the organization, making it impossible to establish authorized API connections because the organization has no administrative authority over personal consumer accounts to configure integration. Reference: <https://cloudsecurityalliance.org/research/guidance/>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BCNX-001%208e834d75%5D%20After%20deploying%20a%20CASB%20in%20API%20mode%20for%20its%20sanctioned%20cloud%20&exam=CNX-001&question=8e834d75>)

</details>

## <a id="q-383b6fe3"></a>Question 3 · ID 383b6fe3

*Domain: Network operations, monitoring, and performance*

A network operations team uses a GitOps workflow where a version-controlled repository serves as the single source of truth for hybrid network configurations. During an incident, an engineer modifies a cloud security group directly through the provider console, bypassing the established workflow. How should the GitOps reconciliation model handle this out-of-band change?

- **A.** Preserve the manual change in production and alert the team for review
- **B.** Automatically commit the manual change into the repository as a new version
- **C.** Revert the security group to match the state defined in the repository
- **D.** Suspend all pipeline deployments until the team investigates the discrepancy

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Preserving the manual change while sending an alert treats the system as a detective-only control rather than an enforcement mechanism. This approach allows infrastructure to remain in an unapproved state indefinitely until someone manually intervenes, contradicting the GitOps principle that deployed state must continuously match the declared repository state. Reference: <https://learn.microsoft.com/en-us/azure/architecture/example-scenario/gitops-aks/gitops-blueprint-aks>
- **B.** Committing unreviewed manual changes into the repository undermines the GitOps principle that the repository is the authoritative source of approved configurations. Accepting out-of-band modifications bypasses the code review, testing, and approval processes that the workflow enforces, which risks introducing noncompliant or untested configurations into the version-controlled codebase. Reference: <https://learn.microsoft.com/en-us/azure/architecture/example-scenario/gitops-aks/gitops-blueprint-aks>
- **C.** In the GitOps model, a reconciliation agent continuously compares the actual state of deployed infrastructure against the desired state declared in the version-controlled repository. When it detects drift caused by an out-of-band manual change, the agent automatically reverts the live configuration back to the repository-defined state. This ensures that the Git repository remains the authoritative source of truth and that unapproved modifications do not persist in the environment. Reference: <https://learn.microsoft.com/en-us/azure/architecture/example-scenario/gitops-aks/gitops-blueprint-aks>
- **D.** Suspending all deployments halts pipeline activity for the entire environment and impacts unrelated scheduled changes across the hybrid infrastructure. The GitOps model is designed to handle drift through continuous automated reconciliation rather than requiring operational freezes and manual intervention that delay all workflows. Reference: <https://learn.microsoft.com/en-us/azure/architecture/example-scenario/gitops-aks/gitops-blueprint-aks>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BCNX-001%20383b6fe3%5D%20A%20network%20operations%20team%20uses%20a%20GitOps%20workflow%20where%20a%20ver&exam=CNX-001&question=383b6fe3>)

</details>

## <a id="q-08d5759e"></a>Question 4 · ID 08d5759e

*Domain: Network security*

A security architect is designing a SAML 2.0 SSO implementation for a hybrid environment. The architect must choose between SP-initiated and IdP-initiated SSO for cloud application access. The primary concern is minimizing the risk of cross-site request forgery during the authentication flow. Which of the following should the architect recommend?

- **A.** SP-initiated SSO because the SP encrypts the authentication request using the RADIUS shared secret
- **B.** IdP-initiated SSO because the IdP signs assertions before any SP interaction occurs
- **C.** SP-initiated SSO because the SP generates a request with a unique identifier that is validated in the IdP response
- **D.** IdP-initiated SSO because the LDAP directory validates user credentials before assertions are issued

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** SAML authentication requests are not encrypted using RADIUS shared secrets. RADIUS and SAML are independent protocols operating in different layers of the authentication architecture. SP-initiated SSO uses SAML protocol bindings such as HTTP Redirect or HTTP POST, not RADIUS, and CSRF protection comes from request-response state correlation, not from any encryption mechanism applied to the authentication request. Reference: <https://datatracker.ietf.org/doc/html/rfc2865>
- **B.** While IdP-initiated SSO does involve the IdP signing assertions, the signature only validates the assertion's integrity and origin. It does not protect against CSRF because the SP receives an unsolicited response without having generated a prior request containing state parameters. Without a request-response correlation mechanism, the SP cannot verify that the authentication flow was intentionally initiated by the user through a legitimate interaction. Reference: <https://cheatsheetseries.owasp.org/cheatsheets/SAML_Security_Cheat_Sheet.html>
- **C.** In SP-initiated SSO, the service provider generates an AuthnRequest containing a unique identifier before redirecting the user to the identity provider. When the IdP returns the SAML response, the SP validates that the InResponseTo attribute matches the original request identifier, confirming the response corresponds to a legitimate authentication request. This request-response correlation provides protection against CSRF because unsolicited responses without a matching request are rejected. Reference: <https://docs.oasis-open.org/security/saml/v2.0/saml-core-2.0-os.pdf>
- **D.** LDAP credential validation at the IdP ensures that only authenticated users receive SAML assertions, but this addresses authentication strength rather than CSRF protection. CSRF attacks exploit the trust a site has in a user's browser by forging requests, which occurs regardless of how strongly the user authenticated. LDAP backend validation does not add state-based request tracking needed for CSRF mitigation. Reference: <https://datatracker.ietf.org/doc/html/rfc4511>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BCNX-001%2008d5759e%5D%20A%20security%20architect%20is%20designing%20a%20SAML%202.0%20SSO%20implementat&exam=CNX-001&question=08d5759e>)

</details>

## <a id="q-2eec1215"></a>Question 5 · ID 2eec1215

*Domain: Network architecture design*

An e-commerce platform experiences predictable traffic increases during weekly promotional events and occasional unpredictable spikes from viral social media activity. The architect must ensure capacity is pre-provisioned before scheduled events while also responding to sudden unplanned demand. Which of the following scaling combinations best meets these requirements?

- **A.** Simple scaling with reduced cooldowns combined with a permanently over-provisioned static baseline
- **B.** Step scaling with aggressive thresholds combined with vertical resizing during promotional periods
- **C.** Scheduled scaling for promotional events with target tracking for real-time demand
- **D.** Predictive scaling as the sole policy addressing both planned and unplanned demand patterns

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Maintaining a permanently over-provisioned baseline wastes significant resources during normal and low-demand periods, substantially increasing operational costs without proportional benefit. Simple scaling with reduced cooldowns risks flapping between scale-out and scale-in actions due to rapid oscillation around thresholds. Neither component addresses the specific requirement to pre-provision capacity before known weekly promotional events on a predictable schedule. Reference: <https://docs.aws.amazon.com/autoscaling/ec2/userguide/simple-scaling-policies.html>
- **B.** Step scaling with low thresholds can respond to demand changes more quickly but remains reactive and cannot pre-provision capacity before scheduled promotional events begin generating traffic. Combining step scaling with vertical resizing introduces application downtime during instance type changes, which conflicts with maintaining availability during high-traffic promotional periods when users are actively engaging with the platform. Reference: <https://docs.aws.amazon.com/autoscaling/ec2/userguide/as-scaling-simple-step.html>
- **C.** Scheduled scaling pre-provisions capacity at predetermined times before known promotional events, ensuring instances are initialized and available before anticipated traffic arrives. Dynamic target tracking continuously monitors real-time utilization metrics and adjusts capacity automatically to handle unpredictable social media spikes by scaling out when demand exceeds the target value. This combination provides proactive preparation for planned events and reactive responsiveness for unforeseen surges. Reference: <https://docs.aws.amazon.com/autoscaling/ec2/userguide/scaling-overview.html>
- **D.** Predictive scaling uses machine learning to forecast demand based on recurring historical patterns and works well for cyclical workloads with consistent behavior. However, it cannot anticipate truly unpredictable events like viral social media activity because these spikes have no consistent historical precedent in the workload data. Relying on a single predictive policy leaves the application vulnerable to sudden unplanned surges that deviate from established traffic patterns. Reference: <https://docs.aws.amazon.com/autoscaling/ec2/userguide/ec2-auto-scaling-predictive-scaling.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BCNX-001%202eec1215%5D%20An%20e-commerce%20platform%20experiences%20predictable%20traffic%20incre&exam=CNX-001&question=2eec1215>)

</details>

## <a id="q-d14b0da6"></a>Question 6 · ID d14b0da6

*Domain: Network security*

An organization uses cloud-native security groups to restrict traffic to instances by IP address and port. The security team must add protection against application-layer threats in traffic crossing the hybrid perimeter between on-premises and cloud environments. Which approach aligns with defense-in-depth best practices?

- **A.** Deploy an NGFW at the perimeter and retain security groups at the instance level
- **B.** Remove security groups and configure the NGFW to handle all traffic filtering at every network layer
- **C.** Replace security groups with the NGFW to avoid conflicting rule sets across multiple tools
- **D.** Configure application-layer threat signatures within the existing security group rules

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Deploying an NGFW at the hybrid perimeter adds application-layer inspection, intrusion prevention, and deep packet inspection to cross-environment traffic while security groups continue providing instance-level port and IP filtering. This layered approach ensures that if one control is bypassed or misconfigured, the other still provides protection at a different enforcement point. Combining the NGFW's Layer 7 capabilities with security groups' Layer 3 and 4 filtering creates proper defense-in-depth. Reference: <https://csrc.nist.gov/pubs/sp/800/41/r1/final>
- **B.** Removing security groups and depending solely on the NGFW creates a single point of security control at the perimeter. If the NGFW is misconfigured, bypassed through a routing change, or experiences a failure, no secondary control protects the instances from unauthorized access. Security groups provide enforcement at the virtual network interface regardless of network path changes, complementing the NGFW for proper defense-in-depth. Reference: <https://csrc.nist.gov/pubs/sp/800/41/r1/final>
- **C.** Replacing security groups with NGFW rules eliminates a layer of defense, directly violating defense-in-depth principles. Security groups enforce rules at the instance network interface independent of network path routing, which the NGFW cannot replicate from a centralized perimeter position. Removing security groups creates a single enforcement point where a misconfiguration or bypass would leave instances completely unprotected against threats including lateral movement. Reference: <https://csrc.nist.gov/pubs/sp/800/41/r1/final>
- **D.** Cloud-native security groups operate at Layer 3 and Layer 4, filtering traffic based on IP address, port, and protocol. Security groups cannot perform deep packet inspection, application-layer threat detection, or intrusion prevention because they do not analyze packet payloads or application protocol state. These advanced inspection capabilities require a dedicated NGFW or similar Layer 7 security appliance deployed inline in the traffic path. Reference: <https://csrc.nist.gov/pubs/sp/800/41/r1/final>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BCNX-001%20d14b0da6%5D%20An%20organization%20uses%20cloud-native%20security%20groups%20to%20restric&exam=CNX-001&question=d14b0da6>)

</details>

## <a id="q-2981802c"></a>Question 7 · ID 2981802c

*Domain: Network troubleshooting*

A CASB ingests firewall and web proxy logs from headquarters to discover shadow IT. The dashboard reports 200 cloud applications in use. However, the security team suspects significantly more shadow IT activity because remote employees access cloud services directly from personal devices over home internet connections without traversing the corporate network. Which of the following would most effectively expand shadow IT visibility for these users?

- **A.** Deploy additional log collectors at each branch office to capture cloud-bound traffic from all remote locations and forward the logs to the CASB for analysis
- **B.** Configure the CASB to collect DNS query logs from the corporate recursive DNS resolvers to identify all cloud service domains being accessed by all users
- **C.** Enable the CASB reverse proxy mode to intercept and inspect all traffic from unmanaged personal devices connecting to sanctioned cloud applications
- **D.** Integrate endpoint-based discovery agents that report cloud application traffic to the CASB regardless of the network path used

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Adding log collectors at branch offices expands the network-based discovery scope to capture traffic from those locations, but it does not address the core visibility gap. Remote employees working from home on personal devices generate cloud traffic that never traverses branch office firewalls or proxies. Network-based log collection only captures activity that passes through instrumented network chokepoints, leaving off-network traffic from personal devices completely invisible. Reference: <https://learn.microsoft.com/en-us/defender-cloud-apps/tutorial-shadow-it>
- **B.** Collecting DNS logs from corporate recursive resolvers captures domain resolution queries from devices using the corporate DNS infrastructure. However, remote employees on personal devices connected through home or public networks typically use their local ISP or third-party DNS resolvers rather than corporate DNS servers. Their cloud service queries would not appear in the corporate DNS logs, making this approach ineffective for extending visibility beyond the corporate network boundary.
- **C.** CASB reverse proxy mode redirects user traffic through the CASB by rewriting application URLs, enabling real-time session controls on both managed and unmanaged devices for sanctioned applications. However, reverse proxy mode only functions with applications that have been explicitly configured for URL rewriting in the CASB. It does not provide visibility into unsanctioned shadow IT applications because those services are not registered for reverse proxy redirection in the CASB configuration. Reference: <https://cloudsecurityalliance.org/research/guidance/>
- **D.** Endpoint-based discovery agents installed on user devices monitor cloud application traffic at the source and report it directly to the CASB regardless of whether the device is on the corporate network, a home network, or a public connection. This approach captures shadow IT activity from remote employees whose traffic never passes through corporate firewalls or proxies, closing the visibility gap inherent in network-based log collection alone. Reference: <https://learn.microsoft.com/en-us/defender-cloud-apps/tutorial-shadow-it>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BCNX-001%202981802c%5D%20A%20CASB%20ingests%20firewall%20and%20web%20proxy%20logs%20from%20headquarters&exam=CNX-001&question=2981802c>)

</details>

## <a id="q-5e29f1a1"></a>Question 8 · ID 5e29f1a1

*Domain: Network operations, monitoring, and performance*

A network engineer configures NetFlow on a core router to export traffic telemetry to a collector for bandwidth baselining in a hybrid environment. The engineer needs to understand which packet attributes the router uses to distinguish one flow from another in the NetFlow cache. Which of the following represents the standard key fields that define a unique ingress NetFlow flow?

- **A.** Five-tuple plus ToS byte and input logical interface
- **B.** Source and destination MAC addresses, VLAN ID, and EtherType
- **C.** Source and destination IP addresses, DSCP, TTL, and TCP flags
- **D.** Source and destination IP addresses, ports, and protocol only

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** NetFlow defines a unique ingress flow using seven key fields: source IP address, destination IP address, source port, destination port, Layer 3 protocol type, type of service (ToS) byte, and input logical interface (ifIndex). Any observed packet with a different value in any of these seven fields creates a new entry in the NetFlow cache. Including ToS and input interface allows differentiation by quality-of-service marking and ingress point. Reference: <https://www.rfc-editor.org/rfc/rfc3954>
- **B.** MAC addresses, VLAN IDs, and EtherType are Layer 2 attributes that may be captured by Layer 2-aware flow technologies but are not part of the standard NetFlow key fields. Standard NetFlow operates at Layer 3 and above, using IP addresses, transport ports, and protocol fields rather than data-link layer attributes to distinguish unique flows in the cache. Reference: <https://www.rfc-editor.org/rfc/rfc3954>
- **C.** While DSCP, TTL, and TCP flags may appear as non-key attributes within exported NetFlow records, TTL and TCP flags are not part of the key fields that define unique flows. These are informational values recorded within an existing flow cache entry but changes in their values alone do not cause the router to create separate flow entries in the NetFlow cache. Reference: <https://www.rfc-editor.org/rfc/rfc3954>
- **D.** The five-tuple of source IP, destination IP, source port, destination port, and protocol is a common abstraction for flow identification, but it does not represent the complete set of key fields used by standard NetFlow. Without the ToS byte and input logical interface, packets with different quality-of-service markings or arriving on different router interfaces would be incorrectly aggregated into one flow. Reference: <https://www.rfc-editor.org/rfc/rfc3954>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BCNX-001%205e29f1a1%5D%20A%20network%20engineer%20configures%20NetFlow%20on%20a%20core%20router%20to%20ex&exam=CNX-001&question=5e29f1a1>)

</details>

## <a id="q-d03d8bd6"></a>Question 9 · ID d03d8bd6

*Domain: Network architecture design*

An enterprise deploying SD-WAN across 300 branches connected to multiple cloud providers requires that security and routing policies are applied consistently at every edge device. When the security team updates a policy, the change must propagate to all sites automatically. Which of the following SD-WAN components enables this requirement?

- **A.** Centralized SD-WAN orchestrator with policy templates
- **B.** Autonomous edge devices generating local policies from observed traffic patterns
- **C.** Per-site BGP route reflectors synchronizing routing tables
- **D.** Local RADIUS servers authenticating configuration changes at each site

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** The SD-WAN centralized orchestrator maintains a single authoritative policy repository and distributes configurations to all edge devices through template-based push mechanisms. When the security team modifies a routing or security policy, the orchestrator automatically propagates the updated template to every connected edge device across all 300 branches without requiring site-by-site manual intervention. This centralized model ensures policy consistency and eliminates configuration drift between sites. Reference: <https://csrc.nist.gov/pubs/sp/800/53/r5/final>
- **B.** Autonomous edge devices creating their own policies based on local traffic analysis would produce inconsistent configurations across sites, directly contradicting the requirement for uniform policy enforcement. Each device would develop different rules based on its unique traffic patterns, leading to configuration drift and security policy gaps. Centralized policy definition and automated distribution is specifically required to ensure identical enforcement across all 300 branch locations.
- **C.** BGP route reflectors distribute routing information between BGP peers to reduce the number of required peering sessions, but they operate at the routing protocol layer and do not manage or distribute security policies, application-aware steering rules, or device configurations. Route reflectors address routing scalability within a BGP domain, not centralized SD-WAN policy management across edge devices that require coordinated security, QoS, and traffic steering policies. Reference: <https://www.comptia.org/en-us/certifications/cloudnetx/>
- **D.** RADIUS servers provide authentication, authorization, and accounting services for user and device access control, not for managing or distributing SD-WAN device configurations and policies across the fabric. While RADIUS can authenticate administrator access to network devices, it does not serve as a centralized policy repository or provide the template-based configuration distribution needed to propagate changes automatically across hundreds of branch locations. Reference: <https://datatracker.ietf.org/doc/html/rfc8572>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BCNX-001%20d03d8bd6%5D%20An%20enterprise%20deploying%20SD-WAN%20across%20300%20branches%20connected&exam=CNX-001&question=d03d8bd6>)

</details>

## <a id="q-41dd67ed"></a>Question 10 · ID 41dd67ed

*Domain: Network architecture design*

A company runs containerized microservices on a spine-and-leaf fabric with GENEVE overlay managed by an SDN controller. Containers frequently scale and migrate between hosts attached to different leaf switches. The security team needs east-west policies that persist regardless of container placement. Which of the following approaches best meets this requirement?

- **A.** Microsegmentation policies using workload identity tags distributed by the SDN controller
- **B.** Port-based access control lists applied to the physical interfaces of each leaf switch in the fabric
- **C.** VLAN segmentation using unique 802.1Q tags assigned per container network namespace on each host
- **D.** Static IP-based firewall rules configured individually on each leaf switch's management plane

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Identity-based tagging allows the SDN controller to assign microsegmentation policies based on workload identity rather than static network constructs. When containers scale or migrate between hosts on different leaf switches, the identity tags follow the workload and the SDN controller dynamically reprograms enforcement points, ensuring consistent policy application regardless of physical placement. Reference: <https://csrc.nist.gov/publications/detail/sp/800-207/final>
- **B.** Port-based ACLs enforce policies based on the physical switch port where a host connects, applying identical rules to all workloads behind that port. Since multiple containers share a single host and physical port connection, port-based ACLs cannot differentiate between individual container workloads and do not follow containers that migrate to other hosts. Reference: <https://csrc.nist.gov/publications/detail/sp/800-207/final>
- **C.** VLAN segmentation is limited by the 4094-VLAN maximum of 802.1Q and requires Layer 2 adjacency, making it unsuitable for large container deployments spanning multiple racks in a routed spine-and-leaf fabric. VLANs do not dynamically follow containers as they migrate between hosts on different leaf switches without additional overlay mechanisms being configured. Reference: <https://csrc.nist.gov/publications/detail/sp/800-207/final>
- **D.** Static IP-based firewall rules are bound to specific IP addresses that change when containers scale horizontally or migrate to new hosts on different leaf switches. Each container event would require reconfiguration of rules across every affected switch, creating security gaps during transitions and increasing the administrative burden of maintaining consistent policy enforcement. Reference: <https://csrc.nist.gov/publications/detail/sp/800-207/final>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BCNX-001%2041dd67ed%5D%20A%20company%20runs%20containerized%20microservices%20on%20a%20spine-and-le&exam=CNX-001&question=41dd67ed>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by CompTIA. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← CompTIA exams](../README.md) · [All exams](../../README.md)
