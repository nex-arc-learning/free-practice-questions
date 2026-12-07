[← AWS exams](../README.md) · [All exams](../../README.md)

# AWS ANS-C01: Advanced Networking – Specialty — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [20 more free questions and the full practice exam](<https://nex-arc-learning.com/aws/ans-c01>)

## <a id="q-662d26c9"></a>Question 1 · ID 662d26c9

*Domain: Network Security, Compliance, and Governance*

A company deployed AWS Network Firewall with a firewall policy using strict evaluation order. The default stateful action is set to 'Drop established' to block all traffic that does not match any pass rules. The security team configured alert logging to send logs to an Amazon CloudWatch Logs log group. However, the team reports that no alert logs are being generated for dropped traffic. What should a network engineer do to resolve this issue?

- **A.** Configure the stateful default actions to include 'Alert established' in addition to 'Drop established' to generate alert logs for dropped traffic.
- **B.** Change the firewall policy from strict evaluation order to default action order so that drop rules automatically generate alert logs.
- **C.** Add explicit drop rules with the alert keyword for all traffic patterns that should generate logs when blocked by the firewall.
- **D.** Enable flow logging in addition to alert logging to capture all network traffic that passes through the stateful rules engine.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct. Flows dropped by the 'Drop established' or 'Drop all' stateful default actions will not generate alert logs unless you configure a stateful default alert action. You can select 'Alert all' to log an alert message on all packets, or 'Alert established' to log an alert message only on packets that are in established connections. This configuration enables logging of traffic being dropped by the default action. Reference: <https://docs.aws.amazon.com/network-firewall/latest/developerguide/troubleshooting-logging.html>
- **B.** Incorrect. Changing from strict to default action order does not resolve the alert logging issue for default dropped traffic. Both evaluation orders require explicit configuration of alert actions to generate logs. The stateful default alert action must be enabled regardless of the evaluation order. Reference: <https://docs.aws.amazon.com/network-firewall/latest/developerguide/troubleshooting-rules.html>
- **C.** Incorrect. While adding explicit drop rules with the alert keyword would generate alert logs, this approach is impractical for a default-deny policy where you want to log all traffic that does not match pass rules. The correct approach is to enable the stateful default alert action alongside the Drop established action. Reference: <https://docs.aws.amazon.com/network-firewall/latest/developerguide/troubleshooting-logging.html>
- **D.** Incorrect. Flow logs capture network traffic flow information but do not provide stateful inspection details such as whether traffic was blocked or allowed by rules. Flow logs would not capture information about why traffic was dropped by the default Drop established action. Alert logging with proper default alert action configuration is required. Reference: <https://docs.aws.amazon.com/network-firewall/latest/developerguide/firewall-logging.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BANS-C01%20662d26c9%5D%20A%20company%20deployed%20AWS%20Network%20Firewall%20with%20a%20firewall%20poli&exam=ANS-C01&question=662d26c9>)

</details>

## <a id="q-2dafc177"></a>Question 2 · ID 2dafc177

*Domain: Network Implementation*

A company is designing a highly available centralized DNS solution using Route 53 Resolver endpoints. The solution must support DNS resolution for mission-critical applications across multiple AWS accounts in the us-east-1 Region, which has six Availability Zones. The DNS infrastructure must continue operating if a single Availability Zone becomes unavailable. Which design meets these requirements?

- **A.** Create the Route 53 Resolver endpoints with at least three IP addresses distributed across three different Availability Zones. Share the resolver rules with spoke accounts using AWS RAM.
- **B.** Create one Route 53 Resolver endpoint in us-east-1 and another in us-west-2 with cross-Region replication of resolver rules for geographic redundancy.
- **C.** Create the Route 53 Resolver endpoints with two IP addresses in a single Availability Zone for performance. Deploy a backup endpoint in another Availability Zone with manual failover.
- **D.** Create the Route 53 Resolver endpoints with the minimum two IP addresses in different Availability Zones. Use Route 53 health checks to monitor endpoint availability and perform automatic failover.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct. For mission-critical applications in Regions with three or more Availability Zones, AWS recommends deploying at least three Resolver endpoint network interfaces across different Availability Zones. This ensures that if one Availability Zone fails, two endpoints remain operational to handle DNS queries. Sharing resolver rules via AWS RAM enables spoke accounts to use the centralized endpoints. Reference: <https://aws.amazon.com/blogs/networking-and-content-delivery/how-to-achieve-dns-high-availability-with-route-53-resolver-endpoints/>
- **B.** Incorrect. Route 53 Resolver endpoints are Regional and cannot forward queries across Regions. Resolver rules can only be shared and associated with VPCs in the same Region where they were created. For multi-Region applications, you must create separate Resolver endpoints and rules in each Region. Reference: <https://docs.aws.amazon.com/whitepapers/latest/hybrid-cloud-dns-options-for-vpc/route-53-resolver-endpoints-and-forwarding-rules.html>
- **C.** Incorrect. Placing both endpoint IP addresses in a single Availability Zone creates a single point of failure. If that Availability Zone becomes unavailable, all DNS resolution through the endpoints fails. Route 53 Resolver endpoints require a minimum of two IP addresses, and they should be distributed across different Availability Zones for high availability. Reference: <https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resolver-forwarding-inbound-queries-values.html>
- **D.** Incorrect. While using two IP addresses in different Availability Zones is the minimum requirement, Route 53 health checks cannot be used to monitor Resolver endpoints or trigger failover between endpoint IP addresses. For mission-critical applications, AWS recommends using at least three endpoint IP addresses across three Availability Zones to ensure continued operation during AZ failures. Reference: <https://aws.amazon.com/blogs/networking-and-content-delivery/how-to-achieve-dns-high-availability-with-route-53-resolver-endpoints/>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BANS-C01%202dafc177%5D%20A%20company%20is%20designing%20a%20highly%20available%20centralized%20DNS%20so&exam=ANS-C01&question=2dafc177>)

</details>

## <a id="q-f98b53e3"></a>Question 3 · ID f98b53e3

*Domain: Network Security, Compliance, and Governance*

A financial services company must establish an AWS Site-to-Site VPN connection that meets strict regulatory compliance requirements. The compliance mandate specifies that all VPN tunnel encryption must use AES-256 with GCM mode and Diffie-Hellman groups 19 or higher for Perfect Forward Secrecy during key exchange. The network engineer needs to configure the Phase 1 IKE negotiation settings. Which configuration meets these compliance requirements?

- **A.** Set Phase 1 encryption algorithm to AES256-GCM-16 and set Phase 1 DH groups to 19, 20, 21, 22, 23, and 24.
- **B.** Set Phase 1 encryption algorithm to AES256 and set Phase 1 DH groups to 14, 15, 16, 17, and 18.
- **C.** Set Phase 1 encryption algorithm to AES128-GCM-16 and set Phase 1 DH groups to 19, 20, 21, 22, 23, and 24.
- **D.** Set Phase 1 encryption algorithm to AES256-GCM-16 and set Phase 1 DH groups to 2, 5, 14, 15, 16, 17, and 18.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct. AES256-GCM-16 provides AES-256 encryption with Galois/Counter Mode as required. Diffie-Hellman groups 19-24 are elliptic curve groups that provide strong key exchange security and Perfect Forward Secrecy. AWS supports DH groups 2, 14-24 for Phase 1, so this configuration uses only the compliant higher groups. Reference: <https://docs.aws.amazon.com/vpn/latest/s2svpn/VPNTunnels.html>
- **B.** Incorrect. While AES256 provides 256-bit encryption, it does not use GCM mode as required by the compliance mandate. Additionally, DH groups 14-18 are lower than the required minimum of 19 specified in the compliance requirements. Reference: <https://docs.aws.amazon.com/vpn/latest/s2svpn/VPNTunnels.html>
- **C.** Incorrect. AES128-GCM-16 uses 128-bit encryption with GCM mode, but the compliance requirement specifically mandates AES-256 encryption. The 128-bit key length does not meet the security requirement even though the DH groups are compliant. Reference: <https://docs.aws.amazon.com/vpn/latest/s2svpn/VPNTunnels.html>
- **D.** Incorrect. While the encryption algorithm meets the requirement, DH group 2 and 5 are considered weaker groups and groups 2-18 are below the compliance requirement of group 19 or higher. DH group 5 is also not supported for Phase 1. Reference: <https://docs.aws.amazon.com/vpn/latest/s2svpn/VPNTunnels.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BANS-C01%20f98b53e3%5D%20A%20financial%20services%20company%20must%20establish%20an%20AWS%20Site-to-S&exam=ANS-C01&question=f98b53e3>)

</details>

## <a id="q-549f8244"></a>Question 4 · ID 549f8244

*Domain: Network Implementation*

A network engineer is designing an automated solution that responds to new VPC attachments on a Transit Gateway in a centralized networking account. When a VPC attachment from a spoke account reaches the 'available' state, a Lambda function must automatically associate the attachment with the appropriate Transit Gateway route table and enable route propagation. The Transit Gateway is registered with AWS Network Manager in a global network. The engineer creates a Lambda function and an EventBridge rule, but the automation is not being triggered when new VPC attachments are created. Which configuration issue is MOST likely causing this problem?

- **A.** The Transit Gateway has not been shared with the spoke accounts using AWS Resource Access Manager (RAM), preventing the event notifications from being generated.
- **B.** The EventBridge rule is configured to match events from the aws.ec2 event source instead of the aws.networkmanager event source for Transit Gateway topology changes.
- **C.** The Lambda function is missing the ec2:CreateTransitGatewayVpcAttachment permission in its execution role to create new VPC attachments dynamically.
- **D.** The EventBridge rule was created in the same Region as the Transit Gateway instead of the US West (Oregon) us-west-2 Region where Network Manager events are delivered.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Incorrect. RAM sharing is required for spoke accounts to create attachments to a shared Transit Gateway, but the scenario states that VPC attachments are being created. The issue is that the automation is not being triggered, not that attachments cannot be created. Reference: <https://docs.aws.amazon.com/vpc/latest/tgw/working-with-transit-gateways.html>
- **B.** Incorrect. While the event source should indeed be aws.networkmanager for Network Manager events, if the rule is in the wrong Region, events will not be received regardless of the event source configuration. The us-west-2 Region requirement is the most likely root cause. Reference: <https://docs.aws.amazon.com/network-manager/latest/tgwnm/monitoring-events.html>
- **C.** Incorrect. The scenario describes associating and propagating routes for existing attachments, not creating new VPC attachments. The Lambda function needs permissions like ec2:AssociateTransitGatewayRouteTable and ec2:EnableTransitGatewayRouteTablePropagation, not ec2:CreateTransitGatewayVpcAttachment. Reference: <https://docs.aws.amazon.com/vpc/latest/tgw/transit-gateway-authentication-access-control.html>
- **D.** Correct. AWS Network Manager sends all events to EventBridge in the US West (Oregon) us-west-2 Region, regardless of where the Transit Gateway is located. If the EventBridge rule is created in any other Region, it will not receive the Network Manager topology change events. The Lambda function and EventBridge rule must be deployed in us-west-2 to capture these events. Reference: <https://docs.aws.amazon.com/network-manager/latest/tgwnm/monitoring-events.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BANS-C01%20549f8244%5D%20A%20network%20engineer%20is%20designing%20an%20automated%20solution%20that%20r&exam=ANS-C01&question=549f8244>)

</details>

## <a id="q-c95cc7fa"></a>Question 5 · ID c95cc7fa

*Domain: Network Design*

A company is implementing a hub-and-spoke network architecture across multiple AWS accounts within an AWS Organization. The networking team creates a transit gateway in the central networking account and shares it with spoke accounts using AWS Resource Access Manager (RAM). A spoke account administrator needs to connect their VPC to the shared transit gateway and wants to create a custom route table to control traffic routing. What permissions does the spoke account have regarding the shared transit gateway?

- **A.** The spoke account must create their own transit gateway first and then establish a peering connection with the shared transit gateway to gain route table management capabilities.
- **B.** The spoke account can create VPC attachments to the shared transit gateway, but cannot create, modify, or delete transit gateway route tables or their propagations and associations.
- **C.** The spoke account can create VPC attachments and also create custom transit gateway route tables specific to their attachment, while the transit gateway owner manages the default route table.
- **D.** The spoke account can fully manage the shared transit gateway including creating route tables and peering attachments since they have accepted the RAM resource share invitation.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Incorrect. Creating a separate transit gateway and peering connection is not required to attach VPCs to a shared transit gateway. The spoke account can directly create VPC attachments to the shared transit gateway but will still not gain route table management capabilities on either gateway. Reference: <https://docs.aws.amazon.com/vpc/latest/tgw/working-with-transit-gateways.html>
- **B.** Correct. When a transit gateway is shared with you through AWS RAM, you cannot create, modify, or delete its transit gateway route tables, or its transit gateway route table propagations and associations. Only the transit gateway owner account can manage route tables, while spoke accounts can only create and delete their own VPC attachments. Reference: <https://docs.aws.amazon.com/vpc/latest/tgw/working-with-transit-gateways.html>
- **C.** Incorrect. Spoke accounts that receive a shared transit gateway cannot create, modify, or delete any transit gateway route tables. All route table management, including custom route tables, must be performed by the transit gateway owner in the central networking account. Reference: <https://docs.aws.amazon.com/vpc/latest/tgw/working-with-transit-gateways.html>
- **D.** Incorrect. Accepting a RAM resource share invitation grants limited permissions. The spoke account cannot perform operations like creating route tables, peering attachments, or VPN attachments. VPN attachments must be created in the same AWS account that owns the transit gateway. Reference: <https://docs.aws.amazon.com/vpc/latest/tgw/working-with-transit-gateways.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BANS-C01%20c95cc7fa%5D%20A%20company%20is%20implementing%20a%20hub-and-spoke%20network%20architectu&exam=ANS-C01&question=c95cc7fa>)

</details>

## <a id="q-e1f8d0ce"></a>Question 6 · ID e1f8d0ce

*Domain: Network Management and Operation*

A company has a transit gateway with multiple VPC attachments spanning three Availability Zones in us-east-1. The operations team reports intermittent packet drops affecting applications in one specific Availability Zone. A network engineer needs to identify and isolate the traffic patterns for each Availability Zone to troubleshoot the issue. Which approach provides the required granular visibility into per-Availability Zone traffic metrics for the transit gateway VPC attachments?

- **A.** Create separate CloudWatch dashboards for each VPC attachment and manually correlate packet drop counts with application logs to identify the affected Availability Zone.
- **B.** Use CloudWatch metrics in the AWS/TransitGateway namespace with the AvailabilityZone dimension to view per-AZ metrics including BytesIn, BytesOut, PacketsIn, PacketsOut, and PacketDropCount for VPC attachments.
- **C.** Enable Transit Gateway Flow Logs and filter the log entries by Availability Zone using CloudWatch Logs Insights queries to analyze traffic patterns.
- **D.** Configure VPC Traffic Mirroring on the transit gateway attachments and analyze the captured packets using a third-party network analysis tool.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Incorrect. This approach does not provide direct per-AZ visibility. Transit Gateway now supports native per-AZ metrics that automatically provide Availability Zone-level granularity for VPC attachments without requiring manual correlation. The per-AZ metrics are available directly in CloudWatch with the AvailabilityZone dimension. Reference: <https://docs.aws.amazon.com/vpc/latest/tgw/transit-gateway-cloudwatch-metrics.html>
- **B.** Correct. Transit Gateway now supports per-AZ metrics delivered to CloudWatch. These metrics are available in the AWS/TransitGateway namespace under 'Per-TransitGatewayAttachment AvailabilityZone Metrics'. The per-AZ metrics provide granular visibility for VPC attachments and include metrics such as bytes in/out, packets in/out, and packets dropped. This enables rapid troubleshooting of AZ-level impairments. Reference: <https://docs.aws.amazon.com/vpc/latest/tgw/transit-gateway-cloudwatch-metrics.html>
- **C.** Incorrect. While Transit Gateway Flow Logs provide detailed traffic information, the question specifically asks about CloudWatch metrics visibility for identifying AZ-level issues. Per-AZ CloudWatch metrics are the appropriate tool for rapid identification of AZ-level traffic patterns and impairments without the additional processing overhead of flow log analysis. Reference: <https://docs.aws.amazon.com/vpc/latest/tgw/transit-gateway-cloudwatch-metrics.html>
- **D.** Incorrect. VPC Traffic Mirroring captures actual packet data and requires additional infrastructure for analysis. It does not provide the summarized metric-based visibility needed for rapid AZ-level troubleshooting. Per-AZ CloudWatch metrics are the appropriate built-in solution for monitoring traffic patterns at the Availability Zone level. Reference: <https://docs.aws.amazon.com/vpc/latest/tgw/transit-gateway-cloudwatch-metrics.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BANS-C01%20e1f8d0ce%5D%20A%20company%20has%20a%20transit%20gateway%20with%20multiple%20VPC%20attachment&exam=ANS-C01&question=e1f8d0ce>)

</details>

## <a id="q-a4fa06c8"></a>Question 7 · ID a4fa06c8

*Domain: Network Design*

A financial services company operates a trading platform across us-east-1 and eu-west-1 Regions. Each Region has an Application Load Balancer (ALB) in front of EC2 instances. The company requires that users are directed to the Region with the lowest latency. If all resources in the lowest-latency Region become unhealthy, traffic should automatically route to the other Region. The network architect needs to design the Route 53 configuration to meet these requirements. Which configuration should the network architect implement?

- **A.** Create latency records for each Region with the ALB IP addresses. Create separate Route 53 health checks for each ALB endpoint. Associate the health checks with the corresponding latency records.
- **B.** Create failover records with the primary Region ALB as Primary and the secondary Region ALB as Secondary. Set Evaluate Target Health to Yes and configure Route 53 health checks for both ALBs.
- **C.** Create weighted alias records for each Region with equal weights pointing to the respective ALB. Set Evaluate Target Health to No and create calculated health checks that monitor both Regions.
- **D.** Create latency alias records for each Region pointing to the respective ALB. Set Evaluate Target Health to Yes for both latency alias records. Ensure each ALB has healthy targets in its target groups.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Incorrect. ALB IP addresses can change dynamically, making them unsuitable for direct use in DNS records. Additionally, for alias records pointing to ALBs, you should use Evaluate Target Health instead of creating separate Route 53 health checks. AWS recommends not creating Route 53 health checks for EC2 instances registered with an ELB load balancer. Reference: <https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/dns-failover-simple-configs.html>
- **B.** Incorrect. While failover records provide active-passive failover, they do not consider user latency when making routing decisions. This configuration would always route users to the primary Region regardless of their geographic location, failing to meet the requirement for latency-based routing. Reference: <https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-policy-failover.html>
- **C.** Incorrect. Setting Evaluate Target Health to No would prevent Route 53 from considering the health of the ALBs when routing traffic. Additionally, weighted routing distributes traffic based on specified proportions, not latency, which does not meet the requirement to route users to the lowest-latency Region. Reference: <https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resource-record-sets-values-weighted-alias.html>
- **D.** Correct. Latency alias records direct users to the Region with the lowest latency. When Evaluate Target Health is set to Yes for alias records pointing to ALB, Route 53 checks the health of the load balancer's target groups. If all targets in the lowest-latency Region are unhealthy, Route 53 automatically backs out of that branch and selects the latency record for the next-best Region. This provides seamless failover without requiring separate health checks for ALBs. Reference: <https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/dns-failover-complex-configs.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BANS-C01%20a4fa06c8%5D%20A%20financial%20services%20company%20operates%20a%20trading%20platform%20acr&exam=ANS-C01&question=a4fa06c8>)

</details>

## <a id="q-acb30781"></a>Question 8 · ID acb30781

*Domain: Network Design*

A company has a Site-to-Site VPN connection attached to a virtual private gateway with BGP dynamic routing. The company also has a static route in the VPC route table that points to an internet gateway for the destination 10.100.0.0/16. The on-premises customer gateway device begins advertising the same prefix 10.100.0.0/16 via BGP over the VPN connection. Network administrators notice that traffic destined for 10.100.0.0/16 continues to be routed to the internet gateway instead of the VPN tunnel. What explains this routing behavior?

- **A.** Static routes with targets such as internet gateways take priority over propagated routes from Site-to-Site VPN connections when the destination CIDR blocks are identical.
- **B.** The internet gateway route was created before the VPN connection was established, and route tables preserve first-in ordering for route selection.
- **C.** The customer gateway device must set the BGP LOCAL\_PREF attribute to a value higher than 100 for propagated routes to take precedence over static routes.
- **D.** BGP-advertised routes are always deprioritized in favor of any static route regardless of the route target, following the principle that static routes are more reliable.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct. When propagated routes from a Site-to-Site VPN connection have the same destination CIDR block as existing static routes, AWS prioritizes static routes whose targets include internet gateways, virtual private gateways, network interfaces, VPC peering connections, NAT gateways, transit gateways, or gateway VPC endpoints. Reference: <https://docs.aws.amazon.com/vpn/latest/s2svpn/vpn-route-priority.html>
- **B.** Incorrect. AWS VPC route tables do not use first-in ordering for route selection. Route priority is determined by specific rules including longest prefix match and route target type, not by the order in which routes were added to the table. Reference: <https://docs.aws.amazon.com/vpn/latest/s2svpn/vpn-route-priority.html>
- **C.** Incorrect. LOCAL\_PREF is a BGP attribute used within an autonomous system to influence outbound routing decisions and does not affect how AWS VPC route tables prioritize routes. The route priority in VPC route tables is determined by AWS-defined rules, not by BGP attributes set on the customer gateway. Reference: <https://docs.aws.amazon.com/vpn/latest/s2svpn/vpn-route-priority.html>
- **D.** Incorrect. While static routes do take priority in many scenarios, the specific behavior depends on the target of the static route. The priority rules are more nuanced than simply preferring all static routes over propagated routes. Additionally, reliability is not the determining factor in AWS route priority logic. Reference: <https://docs.aws.amazon.com/vpn/latest/s2svpn/vpn-route-priority.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BANS-C01%20acb30781%5D%20A%20company%20has%20a%20Site-to-Site%20VPN%20connection%20attached%20to%20a%20vi&exam=ANS-C01&question=acb30781>)

</details>

## <a id="q-9bf4337c"></a>Question 9 · ID 9bf4337c

*Domain: Network Management and Operation*

A company runs a machine learning training workload on Amazon EC2 p4d.24xlarge instances that requires high-bandwidth, low-latency communication between instances for distributed training using NCCL. The instances are launched in a cluster placement group. The network engineer needs to configure network interfaces to maximize GPU-to-GPU communication performance across instances. Which network interface configuration provides the highest network bandwidth for this workload?

- **A.** Configure all network interfaces as standard ENA interfaces with ENA Express enabled and jumbo frames set to MTU 8900 bytes for maximum single-flow throughput between instances.
- **B.** Configure each instance with a single EFA network interface attached to network card 0, as EFA traffic is limited to one interface per instance regardless of the number of available network cards.
- **C.** Configure standard ENI interfaces on all network cards and enable SR-IOV with Intel 82599 VF driver for hardware-level network virtualization with up to 10 Gbps bandwidth per interface.
- **D.** Configure the primary network interface as EFA with ENA and additional network interfaces as EFA-only on separate network cards, using the Scalable Reliable Datagram (SRD) protocol for inter-instance GPU communication.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Incorrect. ENA Express improves single-flow TCP/UDP bandwidth but does not provide the OS-bypass functionality required for optimal NCCL performance in ML workloads. NCCL applications benefit from EFA's direct hardware transport through Libfabric, which bypasses the kernel TCP/IP stack. ENA Express is designed for traditional networking applications, not HPC/ML workloads using MPI or NCCL. Reference: <https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ena-express.html>
- **B.** Incorrect. Instance types that support multiple network cards, like p4d.24xlarge, can be configured with one EFA or EFA-only interface per network card. This configuration enables higher aggregate EFA bandwidth than a single EFA interface. P4d instances specifically benefit from multiple EFA interfaces across network cards for distributed ML training workloads. Reference: <https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/efa-acc-inst-types.html>
- **C.** Incorrect. The Intel 82599 VF interface is a legacy enhanced networking option supporting up to 10 Gbps and is only available on older instance types like C3, C4, D2, I2, M4, and R3. P4d.24xlarge instances use ENA and support EFA for high-bandwidth ML workloads. EFA provides significantly higher bandwidth and lower latency than the Intel 82599 VF interface for inter-instance communication. Reference: <https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/enhanced-networking.html>
- **D.** Correct. For ML workloads using NCCL, EFA provides OS-bypass capability through the SRD protocol for low-latency GPU-to-GPU communication. P4d.24xlarge instances support multiple network cards with EFA. The primary interface must be EFA with ENA for VPC routing, while additional interfaces can be EFA-only to maximize EFA bandwidth. EFA-only interfaces do not consume IP addresses since SRD operates over MAC addresses, allowing maximum bandwidth for distributed training. Reference: <https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/efa.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BANS-C01%209bf4337c%5D%20A%20company%20runs%20a%20machine%20learning%20training%20workload%20on%20Amazo&exam=ANS-C01&question=9bf4337c>)

</details>

## <a id="q-a19f5e2e"></a>Question 10 · ID a19f5e2e

*Domain: Network Implementation*

A network engineer is creating a CloudFormation template that provisions a VPC with an internet gateway and public route table. The template includes an EC2 instance in a public subnet that requires internet access during instance initialization. During stack creation, the EC2 instance fails to reach the internet intermittently. What should the network engineer add to the template to ensure reliable connectivity?

- **A.** Add a DependsOn attribute to the EC2 instance resource that references the VPCGatewayAttachment resource to ensure the internet gateway is fully attached before instance launch.
- **B.** Export the internet gateway ID from the template outputs and import it using Fn::ImportValue in a separate nested stack that contains the EC2 instance.
- **C.** Create a custom resource that validates internet connectivity before allowing the EC2 instance creation to proceed using a wait condition.
- **D.** Configure the EC2 instance with a CreationPolicy that delays the resource until cfn-signal confirms internet connectivity from the instance UserData.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct. CloudFormation creates resources in parallel when possible and infers dependencies from references. However, the attachment of an internet gateway to a VPC does not create an automatic dependency for resources that need internet access. Adding an explicit DependsOn attribute to the EC2 instance that references the VPCGatewayAttachment ensures the gateway attachment completes before the instance is launched. Reference: <https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-attribute-dependson.html>
- **B.** Incorrect. Using cross-stack references or nested stacks does not address the timing issue. The internet gateway must be attached to the VPC before the EC2 instance launches, regardless of how the resources are organized across templates. The DependsOn attribute is the correct mechanism for this use case. Reference: <https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/walkthrough-crossstackref.html>
- **C.** Incorrect. While a custom resource could validate connectivity, this adds unnecessary complexity. The proper solution is to use the DependsOn attribute to establish an explicit dependency on the VPCGatewayAttachment resource. CloudFormation provides this mechanism specifically for handling cases where dependencies are not automatically inferred. Reference: <https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-attribute-dependson.html>
- **D.** Incorrect. CreationPolicy with cfn-signal is used to wait for configuration completion on the instance, but if the instance cannot reach the internet, it cannot send the signal to CloudFormation. The underlying issue is the timing of the gateway attachment, which must be resolved with DependsOn. Reference: <https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/using-cfn-waitcondition.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BANS-C01%20a19f5e2e%5D%20A%20network%20engineer%20is%20creating%20a%20CloudFormation%20template%20tha&exam=ANS-C01&question=a19f5e2e>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Amazon Web Services. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← AWS exams](../README.md) · [All exams](../../README.md)
