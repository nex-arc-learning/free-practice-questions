[← Azure exams](../README.md) · [All exams](../../README.md)

# Azure AZ-700: Network Engineer Associate — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [20 more free questions and the full practice exam](<https://nex-arc-learning.com/azure/az-700>)

## <a id="q-865d8c2e"></a>Question 1 · ID 865d8c2e

*Domain: Design and implement core networking infrastructure*

You have an Azure subscription that contains VNet1 with address space 10.0.0.0/16 that is peered with VNet2 with address space 10.1.0.0/16. The peering status shows Connected. A network administrator reports that virtual machines in VNet1 cannot communicate with virtual machines in VNet2 after an address space modification was made to VNet2 yesterday. You check the effective routes on a VM in VNet1 and notice the routes for VNet2's address space are missing. What should you do to resolve the issue?

- **A.** Run Sync-AzVirtualNetworkPeering on the peering from VNet1 to VNet2
- **B.** Delete the peering and recreate it with the updated address space
- **C.** Redeploy the virtual machines in VNet1 to refresh network configuration
- **D.** Add a user-defined route to VNet1 pointing to VNet2's address space

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Running Sync-AzVirtualNetworkPeering is the correct action. When the address space on a peered virtual network is updated, you must sync the peering connection from the remote virtual network to learn the updated address space. The sync operation needs to be called on the remote (peered) virtual network to update its routing information. Reference: <https://learn.microsoft.com/en-us/powershell/module/az.network/sync-azvirtualnetworkpeering>
- **B.** Deleting and recreating the peering is unnecessary and disruptive. Azure supports updating address space on peered virtual networks without requiring peering deletion. The sync operation is sufficient to propagate address space changes to peered virtual networks and restore the correct effective routes. Reference: <https://learn.microsoft.com/en-us/azure/virtual-network/update-virtual-network-peering-address-space>
- **C.** Redeploying virtual machines will not resolve the issue because the problem is with the peering configuration, not the VM network interfaces. The effective routes are determined by the peering configuration at the virtual network level. Syncing the peering connection will update the routes for all resources in the virtual network. Reference: <https://learn.microsoft.com/en-us/azure/virtual-network/update-virtual-network-peering-address-space>
- **D.** Adding user-defined routes is not the correct solution for this scenario. The missing routes are due to the peering not being synchronized after VNet2's address space was modified. Syncing the peering will automatically restore the system routes for the peered virtual network's address space without manual route configuration. Reference: <https://learn.microsoft.com/en-us/azure/virtual-network/update-virtual-network-peering-address-space>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAZ-700%20865d8c2e%5D%20You%20have%20an%20Azure%20subscription%20that%20contains%20VNet1%20with%20addr&exam=AZ-700&question=865d8c2e>)

</details>

## <a id="q-8fee2339"></a>Question 2 · ID 8fee2339

*Domain: Design and implement core networking infrastructure*

You have an Azure subscription that contains four virtual networks with the following address spaces: VNet1: 10.0.0.0/16, VNet2: 10.1.0.0/16, VNet3: 10.0.128.0/17, VNet4: 172.16.0.0/16. You need to peer VNet1 with each of the other virtual networks. With which virtual networks can you successfully establish VNet peering?

- **A.** VNet4 only
- **B.** VNet2 and VNet4 only
- **C.** VNet2, VNet3, and VNet4
- **D.** VNet2 and VNet3 only

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** While VNet4 (172.16.0.0/16) can be peered with VNet1 because its address space does not overlap, VNet2 (10.1.0.0/16) also does not overlap with VNet1 (10.0.0.0/16). Both VNet2 and VNet4 have non-overlapping address spaces and can be successfully peered with VNet1. Reference: <https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-manage-peering>
- **B.** VNet2 (10.1.0.0/16) and VNet4 (172.16.0.0/16) do not overlap with VNet1 (10.0.0.0/16). VNet peering can be established because their address spaces are completely separate. VNet3 (10.0.128.0/17) overlaps with VNet1 because the 10.0.128.0/17 range falls within the 10.0.0.0/16 address space. Virtual networks with overlapping address spaces cannot be peered due to the potential for IP address conflicts. Reference: <https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-manage-peering>
- **C.** VNet3 (10.0.128.0/17) cannot be peered with VNet1 (10.0.0.0/16) because their address spaces overlap. The 10.0.128.0/17 address range is contained within the 10.0.0.0/16 address space. You cannot enable virtual network peering if address spaces overlap. Reference: <https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-manage-peering>
- **D.** VNet2 does not overlap with VNet1, but VNet3 (10.0.128.0/17) overlaps with VNet1 (10.0.0.0/16) because 10.0.128.0/17 is a subset of 10.0.0.0/16. Azure does not allow virtual network peering when address spaces overlap. This option is incorrect because VNet3 cannot be peered with VNet1. Reference: <https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-manage-peering>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAZ-700%208fee2339%5D%20You%20have%20an%20Azure%20subscription%20that%20contains%20four%20virtual%20ne&exam=AZ-700&question=8fee2339>)

</details>

## <a id="q-859941b4"></a>Question 3 · ID 859941b4

*Domain: Design and implement private access to Azure services*

You have an Azure subscription that contains a storage account named storage1 and a virtual network named VNet1 with a subnet named Subnet1. You configure the storage account firewall to allow access from selected virtual networks and add Subnet1 as an allowed network. After enabling the Microsoft.Storage service endpoint on Subnet1, you find that IP network rules you previously configured for an on-premises network no longer affect traffic from Subnet1. What is the cause of this behavior?

- **A.** Service endpoints block all IP-based access to storage accounts from the configured subnet
- **B.** The storage account firewall automatically disables IP rules when virtual network rules are configured
- **C.** IP network rules have lower priority than virtual network rules in the storage account firewall
- **D.** Service endpoints cause traffic to use private IP addresses instead of public IP addresses

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** This is incorrect because service endpoints do not block IP-based access. Instead, they change the source IP address used by traffic from the subnet. The traffic still reaches the storage account but now uses the private IP address of the VM rather than a public IP address. Reference: <https://learn.microsoft.com/en-us/azure/storage/common/storage-network-security>
- **B.** This is incorrect because IP network rules and virtual network rules can coexist on a storage account. The firewall does not automatically disable IP rules. The issue is that traffic from the subnet now uses private IP addresses due to the service endpoint, making IP rules irrelevant for that traffic. Reference: <https://learn.microsoft.com/en-us/azure/storage/common/storage-network-security>
- **C.** This is incorrect because the storage account firewall does not use a priority system that causes IP rules to be ignored when virtual network rules exist. Both rule types are evaluated, but the service endpoint causes the subnet traffic to use private IPs, which IP rules cannot match. Reference: <https://learn.microsoft.com/en-us/azure/storage/common/storage-network-security>
- **D.** After service endpoint deployment, the source IP addresses switch from using public IPv4 addresses to using private IPv4 addresses when communicating with the storage account. Since IP network rules only allow specific public IP addresses, they no longer have an effect on traffic from subnets with service endpoints enabled because the traffic now uses private IPs. Reference: <https://learn.microsoft.com/en-us/azure/storage/common/storage-network-security>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAZ-700%20859941b4%5D%20You%20have%20an%20Azure%20subscription%20that%20contains%20a%20storage%20accou&exam=AZ-700&question=859941b4>)

</details>

## <a id="q-aa7d290e"></a>Question 4 · ID aa7d290e

*Domain: Design, implement, and manage connectivity services*

You have an Azure VPN gateway configured in active-active mode using the VpnGw2AZ SKU. You need to connect to a single on-premises VPN device. How many IPsec tunnels must the on-premises device support to fully utilize the active-active configuration?

- **A.** Two tunnels, one to each Azure gateway instance public IP address.
- **B.** One tunnel to the primary Azure gateway instance only.
- **C.** Three tunnels to support load balancing across zones.
- **D.** Four tunnels for full mesh connectivity to Azure.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** In active-active mode, each Azure gateway instance has a unique public IP address and establishes an IPsec/IKE S2S VPN tunnel to the on-premises device. The on-premises VPN device must accept or establish two S2S VPN tunnels to both Azure gateway public IP addresses to fully utilize the active-active configuration. Reference: <https://learn.microsoft.com/en-us/azure/vpn-gateway/about-active-active-gateways>
- **B.** Establishing a tunnel to only one gateway VM instance means the connection will go down during maintenance of that instance. To benefit from active-active mode, tunnels must be established to each gateway VM instance. Reference: <https://learn.microsoft.com/en-us/azure/vpn-gateway/about-active-active-gateways>
- **C.** Active-active VPN gateways have two gateway instances with two public IP addresses, requiring two tunnels. Three tunnels are only required when configuring Point-to-Site VPN on an active-active gateway for IKEv2 load balancing. Reference: <https://learn.microsoft.com/en-us/azure/vpn-gateway/about-active-active-gateways>
- **D.** Four tunnels are required only when you have dual-redundancy with two on-premises VPN devices connecting to an active-active Azure gateway. With a single on-premises device, only two tunnels are needed. Reference: <https://learn.microsoft.com/en-us/azure/vpn-gateway/vpn-gateway-highlyavailable>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAZ-700%20aa7d290e%5D%20You%20have%20an%20Azure%20VPN%20gateway%20configured%20in%20active-active%20mo&exam=AZ-700&question=aa7d290e>)

</details>

## <a id="q-d71e7916"></a>Question 5 · ID d71e7916

*Domain: Design and implement core networking infrastructure*

You are configuring hybrid DNS resolution using Azure DNS Private Resolver. Azure virtual machines need to resolve records in the on-premises domain contoso.local. You have created an outbound endpoint and a DNS forwarding ruleset. What must you configure in the DNS forwarding ruleset to enable Azure resources to resolve contoso.local?

- **A.** Create a virtual network link from the Azure Private DNS zone contoso.local to the hub VNet containing the outbound endpoint.
- **B.** Create a forwarding rule with domain name contoso.local. and destination IP addresses set to your on-premises DNS server IP addresses.
- **C.** Create a forwarding rule with domain name contoso.local. and destination IP address set to 168.63.129.16.
- **D.** Create a forwarding rule with domain name contoso.local. and destination IP address set to the inbound endpoint IP address.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** This is incorrect because on-premises domain names are not hosted in Azure Private DNS zones. Azure Private DNS zones are for Azure-hosted DNS records. To resolve on-premises domains, you must use forwarding rules that direct queries to on-premises DNS servers capable of resolving those domains. Reference: <https://learn.microsoft.com/en-us/azure/dns/private-resolver-hybrid-dns>
- **B.** To resolve on-premises domain names from Azure, you must create a forwarding rule that specifies the on-premises domain name (with a trailing dot) and the IP addresses of your on-premises DNS servers as the destination. The outbound endpoint forwards DNS queries matching this rule to the specified on-premises DNS servers. You can specify up to six target DNS servers per forwarding rule. Reference: <https://learn.microsoft.com/en-us/azure/dns/private-resolver-hybrid-dns>
- **C.** This is incorrect because 168.63.129.16 is the Azure-provided DNS IP address, which cannot resolve on-premises domain names. You cannot enter the Azure DNS IP address of 168.63.129.16 as the destination IP address for a forwarding rule. The destination must be the IP addresses of DNS servers that can resolve the target domain. Reference: <https://learn.microsoft.com/en-us/azure/dns/private-resolver-endpoints-rulesets>
- **D.** This is incorrect because the inbound endpoint is used to receive DNS queries from on-premises, not to forward queries to on-premises DNS servers. Using the inbound endpoint IP address as a forwarding destination would not enable resolution of on-premises domains. The destination must be your on-premises DNS server IP addresses. Reference: <https://learn.microsoft.com/en-us/azure/dns/private-resolver-hybrid-dns>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAZ-700%20d71e7916%5D%20You%20are%20configuring%20hybrid%20DNS%20resolution%20using%20Azure%20DNS%20Pr&exam=AZ-700&question=d71e7916>)

</details>

## <a id="q-73b0b5ad"></a>Question 6 · ID 73b0b5ad

*Domain: Design and implement Azure network security services*

Your company deploys a web application protected by Azure Front Door Premium with WAF. You need to configure the WAF to protect against malicious bot traffic while allowing legitimate search engine crawlers to access your content. Which bot categories are supported by the Azure WAF Bot Manager rule set?

- **A.** Trusted, Untrusted, and Blocked
- **B.** Good, Bad, and Unknown
- **C.** Allowed, Denied, and Monitored
- **D.** Verified, Suspicious, and Malicious

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Trusted, Untrusted, and Blocked is incorrect because these do not represent the bot categories in Azure WAF. The Bot Manager rule set categorizes bot traffic into Good, Bad, and Unknown categories, each with default actions that can be customized based on your security requirements. Reference: <https://learn.microsoft.com/en-us/azure/web-application-firewall/afds/afds-overview>
- **B.** The Azure WAF Bot Manager rule set supports three bot categories: Good, Bad, and Unknown. Good bots are trusted user agents like verified search engine bots (Googlebot, Bingbot) and social media bots. Bad bots are those with malicious IP addresses or falsified identities. Unknown bots are user agents without additional validation and may include medium-confidence IP Indicators of Compromise from Microsoft Threat Intelligence. Reference: <https://learn.microsoft.com/en-us/azure/web-application-firewall/afds/afds-overview>
- **C.** Allowed, Denied, and Monitored is incorrect because these terms describe actions, not bot categories. The Azure WAF Bot Manager rule set uses Good, Bad, and Unknown as category classifications, and actions such as Allow, Block, Log, and JS Challenge can be applied to each category. Reference: <https://learn.microsoft.com/en-us/azure/web-application-firewall/afds/afds-overview>
- **D.** Verified, Suspicious, and Malicious is incorrect because these are not the actual bot category names used by the Azure WAF Bot Manager rule set. The correct categories are Good, Bad, and Unknown, which provide granular control over how different types of bot traffic are handled. Reference: <https://learn.microsoft.com/en-us/azure/web-application-firewall/afds/afds-overview>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAZ-700%2073b0b5ad%5D%20Your%20company%20deploys%20a%20web%20application%20protected%20by%20Azure%20Fr&exam=AZ-700&question=73b0b5ad>)

</details>

## <a id="q-8cbecc53"></a>Question 7 · ID 8cbecc53

*Domain: Design, implement, and manage connectivity services*

You have configured a Point-to-Site VPN gateway with Microsoft Entra ID authentication. Users report that they can connect to the VPN even though they are not assigned to the custom Enterprise Application you created for VPN access control. You need to ensure only assigned users can authenticate. What should you configure?

- **A.** Create a new VPN gateway with a different Audience ID and redistribute client profiles
- **B.** Configure a Conditional Access policy to block all users except those in the VPN users group
- **C.** Set the User assignment required property to Yes on the Enterprise Application in Microsoft Entra ID
- **D.** Update the Tenant URL field on the VPN gateway to include only the assigned users group ID

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Creating a new VPN gateway is not necessary to restrict user access. The User assignment required setting on the existing Enterprise Application controls whether authentication is limited to assigned users. However, you should regenerate and redistribute VPN client profiles after making changes to ensure clients use the correct settings. Reference: <https://learn.microsoft.com/en-us/azure/vpn-gateway/point-to-site-entra-users-access>
- **B.** While Conditional Access can control access, the more direct solution is to set User assignment required to Yes on the Enterprise Application. This ensures only assigned users can authenticate without requiring additional Conditional Access policies for basic access control. Reference: <https://learn.microsoft.com/en-us/azure/vpn-gateway/point-to-site-entra-users-access>
- **C.** When User assignment required is set to Yes on the Enterprise Application, only users and groups explicitly assigned to the application can authenticate and access it. If this setting is No, all users in the tenant can sign in. This is the correct setting to restrict VPN access to assigned users only. Reference: <https://learn.microsoft.com/en-us/azure/vpn-gateway/point-to-site-entra-users-access>
- **D.** The Tenant URL field specifies the Microsoft Entra tenant for authentication and cannot be used to specify user groups. User access control is managed through the Enterprise Application properties and user/group assignments, not through the gateway Tenant URL configuration. Reference: <https://learn.microsoft.com/en-us/azure/vpn-gateway/point-to-site-entra-gateway>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAZ-700%208cbecc53%5D%20You%20have%20configured%20a%20Point-to-Site%20VPN%20gateway%20with%20Microso&exam=AZ-700&question=8cbecc53>)

</details>

## <a id="q-a7ae4316"></a>Question 8 · ID a7ae4316

*Domain: Design and implement Azure network security services*

You need to view the combined security rules affecting a virtual machine that has an NSG associated with both its network interface and its subnet. Which tool provides the aggregated view of all applicable security rules?

- **A.** Network Watcher Connection Monitor
- **B.** Effective security rules in the Azure portal
- **C.** NSG flow logs in Azure Storage
- **D.** Inbound security rules blade of the subnet NSG

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** This is incorrect because Connection Monitor is used to monitor network connectivity between endpoints, not to view the aggregated security rules. IP flow verify in Network Watcher can determine if traffic is allowed or denied, but effective security rules provide the complete aggregated view. Reference: <https://learn.microsoft.com/en-us/azure/network-watcher/effective-security-rules-overview>
- **B.** The effective security rules view in the Azure portal displays the aggregation of rules from NSGs associated with both the network interface and the subnet. This provides a consolidated view of all security rules that apply to the network interface, making it easier to troubleshoot connectivity issues. Reference: <https://learn.microsoft.com/en-us/azure/virtual-network/network-security-group-how-it-works>
- **C.** This is incorrect because NSG flow logs record information about IP traffic flowing through an NSG, not the aggregated view of security rules. Flow logs capture traffic data for analysis but do not show the combined effective rules from multiple NSGs. Reference: <https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview>
- **D.** This is incorrect because viewing the inbound security rules of the subnet NSG shows only the rules in that specific NSG, not the combined effective rules from both the subnet and NIC NSGs. You need the effective security rules view for the aggregated view. Reference: <https://learn.microsoft.com/en-us/azure/virtual-network/network-security-group-how-it-works>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAZ-700%20a7ae4316%5D%20You%20need%20to%20view%20the%20combined%20security%20rules%20affecting%20a%20vir&exam=AZ-700&question=a7ae4316>)

</details>

## <a id="q-6cb5d891"></a>Question 9 · ID 6cb5d891

*Domain: Design and implement application delivery services*

You manage a Standard public Azure Load Balancer with a single frontend IP address. You need to configure outbound connectivity for VMs in the backend pool with control over which SNAT ports are allocated to each VM. What should you configure?

- **A.** An inbound NAT rule with floating IP enabled
- **B.** A health probe with increased probe interval
- **C.** An outbound rule with manual port allocation
- **D.** A load balancing rule with default SNAT enabled

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** An inbound NAT rule is used for port forwarding to forward traffic from the frontend IP to a specific backend VM. It does not configure outbound SNAT or control outbound connectivity. Floating IP is unrelated to outbound SNAT port allocation. Reference: <https://learn.microsoft.com/en-us/azure/load-balancer/inbound-nat-rules>
- **B.** A health probe monitors the availability of backend instances and does not configure outbound connectivity or SNAT port allocation. Health probes determine whether instances can receive traffic but have no impact on outbound connections from the backend VMs. Reference: <https://learn.microsoft.com/en-us/azure/load-balancer/components>
- **C.** An outbound rule enables you to explicitly define SNAT for a standard SKU public load balancer. Manual port allocation in outbound rules allows you to specify the exact number of SNAT ports per backend instance, providing control over outbound connectivity and helping to prevent SNAT port exhaustion in high-traffic scenarios. Reference: <https://learn.microsoft.com/en-us/azure/load-balancer/outbound-rules>
- **D.** A load balancing rule with default SNAT does not provide control over port allocation. Default port allocation automatically assigns a conservative number of ports based on backend pool size and is not recommended for production workloads as it can lead to SNAT port exhaustion. It does not meet the requirement for controlling SNAT port allocation. Reference: <https://learn.microsoft.com/en-us/azure/load-balancer/load-balancer-outbound-connections>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAZ-700%206cb5d891%5D%20You%20manage%20a%20Standard%20public%20Azure%20Load%20Balancer%20with%20a%20sing&exam=AZ-700&question=6cb5d891>)

</details>

## <a id="q-3889ebfd"></a>Question 10 · ID 3889ebfd

*Domain: Design and implement application delivery services*

You have an Azure Application Gateway with WAF enabled. You create multiple custom rules in your WAF policy. The rules have the following configurations: Rule A: Priority 50, Action Block. Rule B: Priority 10, Action Allow. Rule C: Priority 30, Action Log. An incoming request matches conditions for all three rules. Which rule action is applied to the request?

- **A.** Rule B: Allow
- **B.** Rule C: Log
- **C.** All three rules are applied in sequence.
- **D.** Rule A: Block

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Custom rules are evaluated in priority order, with lower priority numbers being evaluated first. Rule B has priority 10, which is the lowest value, so it is evaluated first. When a custom rule with an Allow action is triggered, evaluation stops and the request is forwarded to the backend. No further custom rules or managed rules are processed. Reference: <https://learn.microsoft.com/en-us/azure/web-application-firewall/ag/custom-waf-rules-overview>
- **B.** Rule C has priority 30, which is higher than Rule B's priority 10. Rule B is evaluated first due to having the lowest priority value. When Rule B's Allow action matches, rule evaluation stops immediately. Rule C's Log action is never applied to this request. Reference: <https://learn.microsoft.com/en-us/azure/web-application-firewall/ag/custom-waf-rules-overview>
- **C.** WAF does not apply all matching rules in sequence. When a custom rule with Allow or Block action is triggered, evaluation stops immediately. Only the Log action allows evaluation to continue to other rules. Since Rule B (Allow) is evaluated first due to lowest priority, it stops all further processing. Reference: <https://learn.microsoft.com/en-us/azure/web-application-firewall/ag/custom-waf-rules-overview>
- **D.** Rule A has priority 50, which is a higher number than Rule B's priority 10. Since rules with lower priority values are evaluated first, Rule B is processed before Rule A. Once Rule B's Allow action is triggered, evaluation stops and Rule A is never processed. Reference: <https://learn.microsoft.com/en-us/azure/web-application-firewall/ag/ag-overview>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAZ-700%203889ebfd%5D%20You%20have%20an%20Azure%20Application%20Gateway%20with%20WAF%20enabled.%20You%20&exam=AZ-700&question=3889ebfd>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Microsoft. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← Azure exams](../README.md) · [All exams](../../README.md)
