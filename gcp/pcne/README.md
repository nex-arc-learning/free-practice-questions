[← GCP exams](../README.md) · [All exams](../../README.md)

# GCP PCNE: Professional Network Engineer — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [20 more free questions and the full practice exam](<https://nex-arc-learning.com/gcp/pcne>)

## <a id="q-a24b414b"></a>Question 1 · ID a24b414b

*Domain: Configuring, implementing and managing a cloud network security solution*

Your organization operates workloads in the us-east1 region across multiple subnets in a single VPC. You need to configure Packet Mirroring to send all traffic from instances with the network tag 'web-tier' to collector instances running intrusion detection software. The collector instances are deployed in us-west1 where your security operations center is located. What should you do to implement this requirement?

- **A.** Deploy new collector instances and an internal passthrough Network Load Balancer in us-east1, and create a Packet Mirroring policy that uses network tags to select mirrored sources.
- **B.** Create a Packet Mirroring policy in us-east1 with network tag 'web-tier' as the mirrored source and specify the us-west1 collector load balancer as the destination.
- **C.** Enable VPC global routing and create a cross-region Packet Mirroring policy that references both the us-east1 mirrored sources and us-west1 collector destination.
- **D.** Configure VPC Network Peering between networks in both regions and create a Packet Mirroring policy to forward traffic to the peered network collectors.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct. Mirrored sources and collector destinations must be in the same region. You cannot mirror traffic from instances in us-east1 to collectors in us-west1. You must deploy collectors in the same region as the mirrored sources. Reference: <https://cloud.google.com/vpc/docs/packet-mirroring>
- **B.** Incorrect. Packet Mirroring requires that the collector destination be in the same region as the mirrored sources. A policy cannot span regions. Reference: <https://cloud.google.com/vpc/docs/packet-mirroring>
- **C.** Incorrect. Packet Mirroring is a regional service and does not support cross-region configurations. VPC global routing does not extend Packet Mirroring capabilities across regions. Reference: <https://cloud.google.com/vpc/docs/packet-mirroring>
- **D.** Incorrect. While Packet Mirroring supports peered VPCs, the collector and mirrored sources must still be in the same region regardless of whether they are in peered networks. Reference: <https://cloud.google.com/vpc/docs/packet-mirroring>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPCNE%20a24b414b%5D%20Your%20organization%20operates%20workloads%20in%20the%20us-east1%20region%20&exam=PCNE&question=a24b414b>)

</details>

## <a id="q-fab3a8da"></a>Question 2 · ID fab3a8da

*Domain: Configuring and implementing hybrid and multi-cloud network interconnectivity*

You already operate a Network Connectivity Center hub providing site-to-site data transfer between three on-premises sites: two attached as HA VPN hybrid spokes and one as a Dedicated Interconnect VLAN attachment hybrid spoke, all in one transit VPC network. A fourth branch connects through third-party SD-WAN router appliance VMs that you deployed in the same transit VPC network. You want this branch to participate in the same any-to-any transit fabric across Google's backbone without creating a separate routing domain. What should you do?

- **A.** Create a producer spoke that references the Router appliance VMs and enable site-to-site data transfer.
- **B.** Deploy a second NCC hub for the router appliance, peer it with the first hub by using VPC Network Peering, and configure custom route export and import so the two hubs can exchange the branch routes.
- **C.** Create a hybrid spoke that references the Router appliance VMs on the same hub, and enable site-to-site data transfer on that spoke.
- **D.** Add the transit VPC network as a VPC spoke on the hub so the router appliance routes propagate to the other spokes.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Incorrect because producer spokes are reserved for Private Service Connect producers and cannot represent Router appliance VMs. Reference: <https://docs.cloud.google.com/network-connectivity/docs/network-connectivity-center/concepts/overview>
- **B.** Incorrect because it creates a separate routing domain and adds unnecessary complexity; a single hub already supports adding the router appliance as a hybrid spoke. Reference: <https://docs.cloud.google.com/network-connectivity/docs/network-connectivity-center/concepts/site-to-cloud>
- **C.** Correct because Router appliance VMs are a supported hybrid spoke resource, and enabling data transfer lets their learned routes be re-advertised to the existing HA VPN and Interconnect spokes on the same hub. Reference: <https://docs.cloud.google.com/network-connectivity/docs/network-connectivity-center/concepts/site-to-cloud>
- **D.** Incorrect because a VPC spoke represents the VPC network itself and is not the construct used to bring router appliance hybrid connectivity into site-to-site data transfer. Reference: <https://docs.cloud.google.com/network-connectivity/docs/network-connectivity-center/concepts/overview>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPCNE%20fab3a8da%5D%20You%20already%20operate%20a%20Network%20Connectivity%20Center%20hub%20provid&exam=PCNE&question=fab3a8da>)

</details>

## <a id="q-d9d647a3"></a>Question 3 · ID d9d647a3

*Domain: Designing and planning a Google Cloud Virtual Private Cloud (VPC) network*

You are deploying an internal Application Load Balancer using GKE Ingress to expose services within your VPC. After creating the Ingress resource with the kubernetes.io/ingress.class: 'gce-internal' annotation, you observe that health checks to your Pods are failing and traffic is not reaching the backend endpoints. What is the most likely cause?

- **A.** The cluster is using routes-based networking instead of VPC-native networking, which prevents container-native load balancing from being enabled.
- **B.** You have not created firewall rules to allow traffic from the proxy-only subnet to your Pod's container port, and you must allow the load balancer health check probe IP ranges.
- **C.** The Service type is set to ClusterIP, which is not compatible with internal Application Load Balancers and must be changed to NodePort.
- **D.** You specified an IP address from the proxy-only subnet for the Ingress forwarding rule, which is reserved for load balancer proxies.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Incorrect. While routes-based clusters cannot use container-native load balancing for external Ingress, internal Ingress always requires VPC-native clusters and NEGs. The error would be different if this were the issue - you would see errors about NEGs not being supported rather than health check failures. Reference: <https://cloud.google.com/kubernetes-engine/docs/concepts/ingress>
- **B.** Correct. Internal Application Load Balancers use Envoy proxies that send traffic from the proxy-only subnet. You must create firewall rules to allow traffic from the proxy-only subnet to your Pods. Additionally, health check traffic comes from Google's health check probe IP ranges (130.211.0.0/22 and 35.191.0.0/16), which also require firewall rules. Reference: <https://cloud.google.com/kubernetes-engine/docs/how-to/internal-load-balance-ingress>
- **C.** Incorrect. Internal Application Load Balancers with NEG backends do not require NodePort Services. With container-native load balancing, the load balancer targets Pod IP addresses directly through NEGs, so ClusterIP Services work correctly. The issue is firewall configuration, not Service type. Reference: <https://cloud.google.com/kubernetes-engine/docs/concepts/ingress-ilb>
- **D.** Incorrect. The Ingress controller allocates IP addresses from the GKE node subnet, not the proxy-only subnet. Attempting to use a proxy-only subnet IP for the forwarding rule would cause a different error during resource creation. Health check failures indicate traffic connectivity issues, typically caused by missing firewall rules. Reference: <https://cloud.google.com/load-balancing/docs/proxy-only-subnets>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPCNE%20d9d647a3%5D%20You%20are%20deploying%20an%20internal%20Application%20Load%20Balancer%20usin&exam=PCNE&question=d9d647a3>)

</details>

## <a id="q-469d7eb2"></a>Question 4 · ID 469d7eb2

*Domain: Configuring and implementing hybrid and multi-cloud network interconnectivity*

Your organization has a Dedicated Interconnect connection to Google Cloud and requires faster failure detection to reduce network convergence time. You want to implement Bidirectional Forwarding Detection (BFD) on the Cloud Router BGP sessions. What requirement must be met before you can enable BFD?

- **A.** The BGP sessions must be configured with HA VPN tunnels instead of VLAN attachments.
- **B.** The Cloud Router must be configured with global dynamic routing mode.
- **C.** The VLAN attachments must be using Dataplane version 2.
- **D.** The on-premises router must support BGP MD5 authentication.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Incorrect because BFD is not supported in BGP sessions configured for HA VPN tunnels. BFD can only be enabled in BGP sessions configured for VLAN attachments in Dedicated Interconnect or Partner Interconnect. Reference: <https://cloud.google.com/network-connectivity/docs/router/concepts/bfd>
- **B.** Incorrect because the VPC dynamic routing mode (regional or global) is not a requirement for enabling BFD. BFD is a forwarding path failure detection mechanism that operates independently of the dynamic routing mode configuration. The key requirement is Dataplane version 2 on VLAN attachments. Reference: <https://cloud.google.com/network-connectivity/docs/router/concepts/bfd>
- **C.** Correct because BFD can only be enabled on provisioned VLAN attachments that use Dataplane version 2. You can verify the dataplaneVersion for a VLAN attachment by using the interconnectAttachments.get API method or the gcloud compute interconnects attachments describe command. If the dataplaneVersion field shows version 1 or is absent, the attachment cannot be used with BFD. Reference: <https://cloud.google.com/network-connectivity/docs/router/concepts/bfd>
- **D.** Incorrect because MD5 authentication and BFD are separate features. While both can be configured on BGP sessions, MD5 authentication is not a prerequisite for enabling BFD. The requirement is that VLAN attachments use Dataplane version 2. Reference: <https://cloud.google.com/network-connectivity/docs/router/how-to/configuring-bfd>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPCNE%20469d7eb2%5D%20Your%20organization%20has%20a%20Dedicated%20Interconnect%20connection%20to&exam=PCNE&question=469d7eb2>)

</details>

## <a id="q-fca1dcbb"></a>Question 5 · ID fca1dcbb

*Domain: Managing, monitoring, and troubleshooting network operations*

Your organization runs a regulated payments subnet that requires full-fidelity VPC Flow Logs for forensic audit, alongside several development and analytics subnets that generate enormous east-west traffic. The Cloud Logging bill has grown sharply because flow logging is uniformly enabled. You must preserve complete forensic capture on the payments subnet while reducing the cost generated by the chatty subnets, following Google-recommended practices. What should you do?

- **A.** Configure VPC Flow Logs per subnet: keep 100% sampling with a short aggregation interval on the payments subnet, and on the chatty subnets lower the secondary sampling rate and increase the aggregation interval to reduce log volume.
- **B.** Disable VPC Flow Logs on the chatty subnets entirely, and enable it only on the payments subnet at 100% sampling with a short aggregation interval.
- **C.** Apply one organization-wide VPC Flow Logs configuration with a long aggregation interval and a low sampling rate to every subnet, then rely on Logs Explorer queries and saved searches to reconstruct the complete set of flows for the payments subnet whenever the auditors request them.
- **D.** Keep all subnets at the default sampling rate, and add Cloud Logging exclusion filters on the chatty subnets to drop most flow logs after they are generated.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct because VPC Flow Logs is configured at the subnet level, letting you tune sampling rate and aggregation interval independently so the sensitive subnet stays at full fidelity while chatty subnets emit far fewer, coarser entries. Reference: <https://cloud.google.com/vpc/docs/using-flow-logs>
- **B.** Incorrect because fully disabling logging on the other subnets removes all network visibility there; lowering sampling and lengthening the interval controls cost while retaining some visibility. Reference: <https://cloud.google.com/vpc/docs/using-flow-logs>
- **C.** Incorrect because a single low-fidelity configuration applied everywhere would undersample the payments subnet, and queries cannot reconstruct flows that were never captured. Reference: <https://cloud.google.com/vpc/docs/using-flow-logs>
- **D.** Incorrect because the recommended cost lever for flow logs is the source sampling rate and aggregation interval; relying solely on exclusion filters is a less effective and indirect approach to reducing flow log volume. Reference: <https://cloud.google.com/vpc/docs/using-flow-logs>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPCNE%20fca1dcbb%5D%20Your%20organization%20runs%20a%20regulated%20payments%20subnet%20that%20requ&exam=PCNE&question=fca1dcbb>)

</details>

## <a id="q-5115e710"></a>Question 6 · ID 5115e710

*Domain: Designing and planning a Google Cloud Virtual Private Cloud (VPC) network*

Your company uses Network Connectivity Center to connect branch offices in multiple regions to Google Cloud. You have configured HA VPN tunnels from each branch office to a single VPC network, and you want to enable site-to-site data transfer so branch offices can communicate through Google's network. What configuration requirements must you meet to successfully implement this solution?

- **A.** Create separate VPC networks for each branch office connection, enable site-to-site data transfer on all hybrid spokes, and configure VPC Network Peering between the VPC networks.
- **B.** Enable site-to-site data transfer on the hub, ensure each branch office uses a different ASN for route isolation, and configure the VPC network with regional dynamic routing mode.
- **C.** Enable site-to-site data transfer only on hybrid spokes that need inter-branch connectivity, use different ASNs for each Cloud Router to identify branch offices, and enable global routing mode on all VPC networks.
- **D.** Enable site-to-site data transfer on each hybrid spoke, ensure all Cloud Routers use the same ASN, and verify that all HA VPN tunnels are in the same VPC network with global dynamic routing mode enabled.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Incorrect because when site-to-site data transfer is enabled, all connectivity resources must be part of a single VPC network. Using separate VPC networks violates this requirement. Reference: <https://cloud.google.com/network-connectivity/docs/network-connectivity-center/concepts/data-transfer>
- **B.** Incorrect because site-to-site data transfer is enabled per spoke, not on the hub. All Cloud Routers connected to the same hub must use the same ASN, not different ASNs. Regional dynamic routing mode would prevent route exchange between spokes in different regions. Reference: <https://cloud.google.com/network-connectivity/docs/network-connectivity-center/concepts/asn-requirements>
- **C.** Incorrect because all Cloud Routers in hybrid spokes attached to the same hub must use the same ASN, not different ones. Using different ASNs would violate NCC requirements. Additionally, if any spokes use site-to-site data transfer, all associated resources must be in the same VPC network. Reference: <https://cloud.google.com/network-connectivity/docs/network-connectivity-center/concepts/asn-requirements>
- **D.** Correct because site-to-site data transfer requires all connectivity resources in spokes with this feature enabled to be in the same VPC network. Additionally, global dynamic routing mode is required to exchange routes between spokes in multiple regions. All Cloud Routers in hybrid spokes connected to the same hub must use the same ASN for proper route advertisement. Reference: <https://cloud.google.com/network-connectivity/docs/network-connectivity-center/concepts/data-transfer> and <https://cloud.google.com/network-connectivity/docs/network-connectivity-center/concepts/asn-requirements>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPCNE%205115e710%5D%20Your%20company%20uses%20Network%20Connectivity%20Center%20to%20connect%20bra&exam=PCNE&question=5115e710>)

</details>

## <a id="q-0c9bc1c1"></a>Question 7 · ID 0c9bc1c1

*Domain: Implementing a VPC network*

Your company uses a Network Connectivity Center hub with the star topology to connect multiple VPC networks. You have hybrid spokes with site-to-site data transfer enabled connecting to on-premises networks. When trying to add these hybrid spokes to the edge spoke group, the operation fails. What is causing this issue?

- **A.** Hybrid spokes with site-to-site data transfer enabled must be placed in the center spoke group, not the edge spoke group.
- **B.** The edge spoke group only accepts VPC spokes from the same project as the hub and cannot accept cross-project hybrid spokes.
- **C.** Site-to-site data transfer must be disabled before adding any spoke to the edge group in a star topology configuration.
- **D.** The star topology does not support hybrid spokes at all; you must switch to mesh topology.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct because a hub configured to use the star topology enforces limitations on its hybrid spokes. Specifically, hybrid spokes with site-to-site data transfer enabled must be in the center spoke group. Only hybrid spokes without site-to-site data transfer enabled can be in either the center or edge spoke group. Reference: <https://cloud.google.com/network-connectivity/docs/network-connectivity-center/concepts/vpc-spokes-overview>
- **B.** Incorrect because the edge group supports hybrid spokes, but with the restriction that hybrid spokes with site-to-site data transfer enabled must be in the center group. The project location is not the limiting factor. Reference: <https://cloud.google.com/network-connectivity/docs/network-connectivity-center/concepts/connectivity-topologies>
- **C.** Incorrect because hybrid spokes without site-to-site data transfer enabled can be in either the center or edge spoke group. The issue is specifically that hybrid spokes with site-to-site data transfer enabled must be in the center group. Reference: <https://cloud.google.com/network-connectivity/docs/network-connectivity-center/concepts/connectivity-topologies>
- **D.** Incorrect because star topology does support hybrid spokes. The limitation is that hybrid spokes with site-to-site data transfer enabled must be in the center spoke group, not that they are unsupported entirely. Reference: <https://cloud.google.com/network-connectivity/docs/network-connectivity-center/concepts/connectivity-topologies>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPCNE%200c9bc1c1%5D%20Your%20company%20uses%20a%20Network%20Connectivity%20Center%20hub%20with%20the&exam=PCNE&question=0c9bc1c1>)

</details>

## <a id="q-6d5b11e8"></a>Question 8 · ID 6d5b11e8

*Domain: Configuring managed network services*

Your organization has deployed a regional internal Application Load Balancer in the us-east1 region. Client VMs in the asia-southeast1 region need to access services behind this load balancer. The client VMs currently cannot reach the load balancer's IP address. What should you do to enable cross-region client access while minimizing configuration changes?

- **A.** Configure VPC Network Peering between the regions and export the load balancer route to enable cross-region connectivity.
- **B.** Create a new regional internal Application Load Balancer in asia-southeast1 with backends that point to the us-east1 backends.
- **C.** Convert the regional internal Application Load Balancer to a cross-region internal Application Load Balancer and deploy new backends in asia-southeast1.
- **D.** Enable global access on the regional internal Application Load Balancer's forwarding rule.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Incorrect because VPC Network Peering connects different VPC networks, not different regions within the same network. Cross-region access for regional internal Application Load Balancers is controlled by the global access setting on the forwarding rule, not by network peering. Reference: <https://cloud.google.com/load-balancing/docs/l7-internal>
- **B.** Incorrect because regional internal Application Load Balancers require backends to be in the same region. You cannot configure a regional load balancer in asia-southeast1 with backends located in us-east1. This would require deploying new backends in asia-southeast1. Reference: <https://cloud.google.com/load-balancing/docs/l7-internal>
- **C.** Incorrect because this approach requires significant infrastructure changes including deploying new backends. If the requirement is only to enable client access from asia-southeast1 to existing backends in us-east1, enabling global access on the regional load balancer is the simpler solution. Reference: <https://cloud.google.com/load-balancing/docs/l7-internal>
- **D.** Correct because for regional internal Application Load Balancers, clients must be in the same region as the load balancer by default. Enabling global access allows clients from any region in the VPC to access the load balancer. This is a simple configuration change that requires modifying the forwarding rule's allowGlobalAccess flag to true. Reference: <https://cloud.google.com/load-balancing/docs/l7-internal>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPCNE%206d5b11e8%5D%20Your%20organization%20has%20deployed%20a%20regional%20internal%20Applicati&exam=PCNE&question=6d5b11e8>)

</details>

## <a id="q-4857337b"></a>Question 9 · ID 4857337b

*Domain: Implementing a VPC network*

Your organization has a Shared VPC with a host project and three service projects, each containing GKE clusters. Private Google Access is enabled on the shared subnet. You need to configure the clusters in the service projects to access Google APIs and services using private IP addresses without routing traffic through the internet. What additional configuration is required in this Shared VPC environment?

- **A.** Configure Cloud NAT in the host project and create firewall rules to allow traffic from the service projects' clusters to the NAT gateway.
- **B.** Enable Private Google Access separately in each service project by configuring DNS forwarding to private.googleapis.com for all clusters.
- **C.** No additional configuration is required for Private Google Access since it is already enabled on the subnet and GKE clusters in service projects can use it directly.
- **D.** Create Private Service Connect endpoints in each service project and configure the GKE clusters to use these endpoints for Google API access.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Incorrect because Cloud NAT is not required for accessing Google APIs and services. Private Google Access provides direct connectivity to Google APIs using private IP addresses without requiring NAT. Cloud NAT is only needed for external internet access. Reference: <https://cloud.google.com/kubernetes-engine/docs/best-practices/networking>
- **B.** Incorrect because Private Google Access is a subnet-level setting in the host project, not a project-level setting. Once enabled on the shared subnet, clusters using that subnet automatically benefit from it without requiring DNS forwarding configuration. Reference: <https://cloud.google.com/kubernetes-engine/docs/best-practices/networking>
- **C.** Correct because when Private Google Access is enabled on the shared subnet in the host project, GKE clusters in service projects using that subnet can access Google APIs and services using private IP addresses without additional configuration. The clusters inherit the Private Google Access setting from the shared subnet. Reference: <https://cloud.google.com/kubernetes-engine/docs/best-practices/networking>
- **D.** Incorrect because Private Service Connect endpoints are not required when Private Google Access is enabled on the subnet. While Private Service Connect is an alternative approach, the question states that Private Google Access is already enabled, which is sufficient for private access to Google APIs. Reference: <https://cloud.google.com/kubernetes-engine/docs/best-practices/networking>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPCNE%204857337b%5D%20Your%20organization%20has%20a%20Shared%20VPC%20with%20a%20host%20project%20and%20t&exam=PCNE&question=4857337b>)

</details>

## <a id="q-a813f8d0"></a>Question 10 · ID a813f8d0

*Domain: Configuring managed network services*

Your organization uses a VPC network with subnets in us-east1, us-west1, and europe-west1 regions. You create a Cloud DNS inbound server policy for this VPC to allow your on-premises data center in New York to resolve Cloud DNS private zones. The on-premises network connects via Cloud Interconnect with a VLAN attachment in us-east1. Which inbound server policy entry point should you use for optimal DNS resolution?

- **A.** Create a global internal load balancer with backends in all three regions and use its IP address as the single forwarding target for on-premises DNS servers.
- **B.** Use any of the three entry point IP addresses because Cloud DNS automatically load balances queries across all regions regardless of the ingress point.
- **C.** Use the entry point IP address from the europe-west1 subnet because Cloud DNS resolves queries faster from regions geographically distant from the on-premises location.
- **D.** Use the entry point IP address from the us-east1 subnet because it is in the same region as the Cloud Interconnect VLAN attachment, which is the recommended best practice.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Incorrect because Cloud DNS inbound server policy entry points cannot be placed behind a load balancer. You must use the direct entry point IP addresses created by Cloud DNS in each subnet. Reference: <https://cloud.google.com/dns/docs/server-policies-overview>
- **B.** Incorrect because while all entry points can receive queries, the associated region for a DNS query is the region of the VLAN attachment receiving the packets. Using a different region entry point could affect geolocation-based routing policies. Reference: <https://cloud.google.com/dns/docs/server-policies-overview>
- **C.** Incorrect because using a distant region does not improve performance. The best practice is to use the entry point in the same region as the hybrid connectivity (VLAN attachment or VPN tunnel) to ensure correct region association for DNS queries. Reference: <https://cloud.google.com/dns/docs/server-policies-overview>
- **D.** Correct because Google recommends sending DNS queries to the inbound server policy entry point in the same region as the Cloud VPN tunnel or Cloud Interconnect VLAN attachment. The associated region for geolocation routing policies is determined by where packets enter the VPC. Reference: <https://cloud.google.com/dns/docs/server-policies-overview>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPCNE%20a813f8d0%5D%20Your%20organization%20uses%20a%20VPC%20network%20with%20subnets%20in%20us-east&exam=PCNE&question=a813f8d0>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Google. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← GCP exams](../README.md) · [All exams](../../README.md)
