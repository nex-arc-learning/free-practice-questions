[← GCP exams](../README.md) · [All exams](../../README.md)

# GCP PCNE: Professional Network Engineer — Free Practice Questions

10 sample questions from our full practice exam, with answers and explanations. [20 more free questions and the full practice exam](<https://nex-arc-learning.com/gcp/pcne>)

## <a id="q-d409d017"></a>Question 1

*Domain: Designing and planning a Google Cloud VPC network*

Two regional external Application Load Balancers are joined by a health-checked Cloud DNS failover policy. The record has a TTL of 300 seconds. The health check runs every 60 seconds and marks an endpoint unhealthy after 5 failed probes, so the documented formula estimates an outage of up to 10 minutes. Both load balancers are external endpoints for the health check. A new availability objective limits the estimated outage to 3 minutes, and the failover must remain automatic. Which settings meet the objective?

- **A.** TTL of 60 seconds, check interval of 30 seconds, unhealthy threshold of 3
- **B.** TTL of 30 seconds, check interval of 60 seconds, unhealthy threshold of 3
- **C.** TTL of 120 seconds, check interval of 30 seconds, unhealthy threshold of 3
- **D.** TTL of 60 seconds, check interval of 10 seconds, unhealthy threshold of 10

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** The outage is estimated as DNS TTL plus check interval times unhealthy threshold. Here that is 60 + 30 x 3 = 150 seconds, which is below the 180 seconds allowed. Reference: <https://docs.cloud.google.com/load-balancing/docs/https/reg-applb-ha-overview>
- **B.** The estimate is 30 + 60 x 3 = 210 seconds. The short TTL doesn't make up for the time that detection takes with an interval of 60 seconds. Reference: <https://docs.cloud.google.com/load-balancing/docs/https/reg-applb-ha-overview>
- **C.** The estimate is 120 + 30 x 3 = 210 seconds. A resolver may cache the primary address just before Cloud DNS marks it as unhealthy after about 90 seconds, and then serve it for another 120 seconds. Reference: <https://docs.cloud.google.com/load-balancing/docs/https/reg-applb-ha-overview>
- **D.** The formula gives 160 seconds, but these settings are not possible. For external endpoints, Cloud DNS needs a health check interval between 30 and 300 seconds. Reference: <https://docs.cloud.google.com/dns/docs/routing-policies-overview>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPCNE%20d409d017%5D%20Two%20regional%20external%20Application%20Load%20Balancers%20are%20joined%20&exam=PCNE&question=d409d017>)

</details>

## <a id="q-37850efa"></a>Question 2

*Domain: Designing and planning a Google Cloud VPC network*

A new test lab in your data center uses 10.20.4.128/25. The on-premises routers announce this prefix over established BGP sessions, together with other on-premises prefixes that work. VMs in Google Cloud can't reach the lab, and the VPC network shows no dynamic route for it. The VPC network has a regular subnet with the range 10.20.4.0/24. What should you do?

- **A.** Renumber the lab network to a prefix that lies outside the subnet ranges of the VPC network.
- **B.** Announce the lab prefix from the on-premises routers with a MED value lower than that of the others.
- **C.** Add the lab prefix as a custom learned route to the BGP sessions of the Cloud Router.
- **D.** Create a static route for 10.20.4.128/25 whose next hop is a router appliance VM.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Google Cloud creates no dynamic route for a received prefix that matches or fits within a subnet route. 10.20.4.128/25 fits within 10.20.4.0/24, so the addressing has to change. Reference: <https://docs.cloud.google.com/vpc/docs/routes>
- **B.** MED ranks routes to the same destination. For a prefix that fits within a subnet route, no dynamic route is created, whatever its MED value is. Reference: <https://docs.cloud.google.com/vpc/docs/routes>
- **C.** A custom learned route is processed like a received BGP route. The prefix still fits within the subnet range, so no dynamic route is created for it. Reference: <https://docs.cloud.google.com/network-connectivity/docs/router/concepts/learned-routes>
- **D.** Google Cloud doesn't let you create a static route whose destination fits within an existing subnet route, so 10.20.4.128/25 is refused. Reference: <https://docs.cloud.google.com/vpc/docs/routes>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPCNE%2037850efa%5D%20A%20new%20test%20lab%20in%20your%20data%20center%20uses%2010.20.4.128%2F25.%20The%20&exam=PCNE&question=37850efa>)

</details>

## <a id="q-0e4aaf86"></a>Question 3

*Domain: Implementing a VPC network*

Two of your VPC networks, prod and shared-services, are connected by VPC Network Peering, and different teams manage their subnets. You try to expand a subnet in prod from 10.90.0.0/22 to 10.90.0.0/21, and Google Cloud returns an error because the new range overlaps another one. You have confirmed that no primary or secondary range of any subnet, no allocated range and no static route in prod uses any part of 10.90.4.0/22. You need to find the conflicting range. What should you do next?

- **A.** Check whether prod exports custom routes to shared-services.
- **B.** Check whether a subnet range in shared-services overlaps 10.90.4.0/22.
- **C.** Check whether an alias IP range of a VM in prod overlaps 10.90.4.0/22.
- **D.** Check whether a firewall rule in prod denies traffic from 10.90.4.0/22.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** This setting controls the exchange of static and dynamic routes. It does not show which range conflicts with the expanded subnet. Reference: <https://docs.cloud.google.com/vpc/docs/vpc-peering>
- **B.** While networks are peered, the expansion of a primary range returns an error if the result overlaps a subnet range of the peer network. Reference: <https://docs.cloud.google.com/vpc/docs/vpc-peering>
- **C.** Alias IP ranges are always taken from the primary or secondary ranges of subnets. These ranges have already been checked in prod, so an alias IP range there cannot be the conflict. Reference: <https://docs.cloud.google.com/vpc/docs/configure-alias-ip-ranges>
- **D.** Firewall rules can name any range and do not reserve address space. They cannot cause an overlap error. Reference: <https://docs.cloud.google.com/firewall/docs/firewalls>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPCNE%200e4aaf86%5D%20Two%20of%20your%20VPC%20networks%2C%20prod%20and%20shared-services%2C%20are%20conn&exam=PCNE&question=0e4aaf86>)

</details>

## <a id="q-940e4dd8"></a>Question 4

*Domain: Implementing a VPC network*

In a GKE cluster that enforces network policies, one policy lets every Pod connect to the orders database. You added a second policy that selects the same database Pods and admits only the checkout Pods. Pods of other applications can still open new connections to the database, which must stop. What should you do?

- **A.** Add the type Egress without any rules to the second policy.
- **B.** Re-create the database Pods so that the second policy applies to them.
- **C.** Delete both policies, and create the second policy before the first one.
- **D.** Narrow the ingress rule of the first policy to the checkout Pods.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** This would isolate the database Pods for outbound connections. It has no effect on the incoming connections that the first policy allows. Reference: <https://kubernetes.io/docs/concepts/services-networking/network-policies/>
- **B.** The second policy already selects the running Pods. New Pods with the same labels would still accept the connections that the first policy allows. Reference: <https://kubernetes.io/docs/concepts/services-networking/network-policies/>
- **C.** The order in which policies are created or evaluated doesn't matter. The result is always the union of what all applicable policies allow. Reference: <https://kubernetes.io/docs/concepts/services-networking/network-policies/>
- **D.** Network policies are additive: the database Pods accept whatever any applicable policy allows. As long as the broad rule exists, a narrower policy can't take its connections back. Reference: <https://kubernetes.io/docs/concepts/services-networking/network-policies/>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPCNE%20940e4dd8%5D%20In%20a%20GKE%20cluster%20that%20enforces%20network%20policies%2C%20one%20policy%20&exam=PCNE&question=940e4dd8>)

</details>

## <a id="q-e67f1208"></a>Question 5

*Domain: Configuring managed network services*

One backend service of a global external Application Load Balancer has four instance groups of the same fixed size, two in us-east1 and two in europe-west1. All use RATE mode with a target of 100 requests per second per instance. VMs in us-east1 become slow above 60, while the healthy VMs in europe-west1 have free capacity. Distribution settings are at their defaults. Spillover to Europe should begin when the us-east1 VMs receive about 60 requests per second each on average. What should you do?

- **A.** Raise maxRatePerInstance to 200 on both instance groups in europe-west1.
- **B.** Lower maxRatePerInstance to 60 on one instance group in us-east1.
- **C.** Set the capacity scaler to 0 for both groups in us-east1.
- **D.** Lower maxRatePerInstance to 60 on both instance groups in us-east1.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** A higher target in the distant region doesn't start the spillover earlier, because the backends in us-east1 keep their target of 100. Reference: <https://docs.cloud.google.com/load-balancing/docs/https/request-distribution>
- **B.** The second group would keep its target of 100. The region would reach its capacity only at an average of about 80 requests per second per instance. Reference: <https://docs.cloud.google.com/load-balancing/docs/https/request-distribution>
- **C.** A region whose backends all have zero capacity is excluded. All new requests would go to Europe at any load. Reference: <https://docs.cloud.google.com/load-balancing/docs/https/request-distribution>
- **D.** Requests can spill over when all backends in the first-choice region are at capacity. With the lower target on both groups, us-east1 reaches its capacity at about 60 instead of 100 requests per second per instance. Reference: <https://docs.cloud.google.com/load-balancing/docs/https/request-distribution>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPCNE%20e67f1208%5D%20One%20backend%20service%20of%20a%20global%20external%20Application%20Load%20Ba&exam=PCNE&question=e67f1208>)

</details>

## <a id="q-b4be2dd6"></a>Question 6

*Domain: Configuring managed network services*

A subsidiary no longer needs DNSSEC for its registered domain, but the public zone in Cloud DNS must stay in use. The zone holds 400 record sets, and many customers of the subsidiary use validating resolvers. You have to turn off signing without any interruption of name resolution. What should you do first?

- **A.** Set the DNSSEC state of the managed zone to Off.
- **B.** Remove the DNSKEY and RRSIG records from the managed zone.
- **C.** Remove the DS records of the domain at its registrar.
- **D.** Set the DNSSEC state of the managed zone to Transfer.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** With the DS record still in the parent zone, validating resolvers would reject the unsigned answers, and the names would stop resolving for their users. Reference: <https://docs.cloud.google.com/dns/docs/dnssec-config>
- **B.** Cloud DNS creates and manages these records while DNSSEC is on. Without them, validation would fail for as long as the parent zone has a DS record. Reference: <https://docs.cloud.google.com/dns/docs/dnssec>
- **C.** While the parent zone holds a DS record, validating resolvers expect a signed zone. Remove the DS records first, wait until they've disappeared from resolver caches, and then disable DNSSEC. Reference: <https://docs.cloud.google.com/dns/docs/registrars>
- **D.** The Transfer state is for moving a signed zone to or from another DNS operator. The zone stays signed, and the DS record stays in the parent zone. Reference: <https://docs.cloud.google.com/dns/docs/dnssec-migrate>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPCNE%20b4be2dd6%5D%20A%20subsidiary%20no%20longer%20needs%20DNSSEC%20for%20its%20registered%20domai&exam=PCNE&question=b4be2dd6>)

</details>

## <a id="q-90bbdf68"></a>Question 7

*Domain: Configuring and implementing hybrid and multicloud network interconnectivity*

Your Cloud Router advertises all subnets and the custom ranges 10.200.0.0/16 and 10.201.0.0/16 to four on-premises peers. All BGP sessions use default advertisement mode. Only the peer in Frankfurt must additionally receive 10.202.0.0/16. The other peers must not learn this range, and no peer may lose a route that it receives today. How should you configure the advertisement for the Frankfurt peer?

- **A.** Default mode on its session, with 10.202.0.0/16 added to the Cloud Router
- **B.** Custom mode on its session, with all subnets and the range 10.202.0.0/16
- **C.** Custom mode on its session, with only the range 10.202.0.0/16
- **D.** Custom mode on its session, with all subnets and all three ranges

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** All four sessions inherit the advertisement of the router. The other three peers would learn 10.202.0.0/16 as well, which isn't allowed. Reference: <https://docs.cloud.google.com/network-connectivity/docs/router/concepts/advertised-routes>
- **B.** The session no longer inherits the ranges of the router. The Frankfurt peer would lose 10.200.0.0/16 and 10.201.0.0/16. Reference: <https://docs.cloud.google.com/network-connectivity/docs/router/how-to/advertising-custom-ip>
- **C.** The session settings replace those of the router instead of extending them. The Frankfurt peer would lose the subnet routes and both existing ranges. Reference: <https://docs.cloud.google.com/network-connectivity/docs/router/how-to/advertising-custom-ip>
- **D.** A session with its own custom advertisement ignores the configuration of the Cloud Router. It has to repeat the subnets and both existing ranges in addition to the new range. Reference: <https://docs.cloud.google.com/network-connectivity/docs/router/concepts/advertised-routes>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPCNE%2090bbdf68%5D%20Your%20Cloud%20Router%20advertises%20all%20subnets%20and%20the%20custom%20rang&exam=PCNE&question=90bbdf68>)

</details>

## <a id="q-ee326a67"></a>Question 8

*Domain: Managing, monitoring, and troubleshooting network operations*

Before you migrate a trading application, you have to measure the latency and the path MTU between your data center and your VPC network. The traffic uses a VLAN attachment on a Dedicated Interconnect connection. The BGP session is established, and no workload runs in the VPC network yet. A first test with pings from the data center to the link-local address of the Cloud Router gave results that varied widely. You need reliable measurements. What should you do?

- **A.** Run get-diagnostics for the connection every minute, and derive the latency and the path MTU from the optical power and LACP values of the links.
- **B.** Create a VM in the VPC network, install the required performance tools on it, and run the measurements between the data center and the internal IP address of this VM.
- **C.** Keep the Cloud Router address as the target, send several thousand pings of different sizes at night, and use the average of all of the results.
- **D.** Create a second VLAN attachment on the same connection, and compare the ping results of the two Cloud Router addresses during business hours.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Diagnostics show the optical, LACP and ARP state of the links from Google's side. They contain neither latency nor path MTU values. Reference: <https://docs.cloud.google.com/network-connectivity/docs/interconnect/how-to/dedicated/getting-diagnostics>
- **B.** Google recommends testing the performance of a VLAN attachment with a VM in the VPC network. Tests against the link-local address of the Cloud Router can give unpredictable results. Reference: <https://docs.cloud.google.com/network-connectivity/docs/interconnect/support/troubleshooting>
- **C.** The Cloud Router address isn't a suitable target for latency or path MTU tests. More pings and an average don't remove the unpredictable behavior. Reference: <https://docs.cloud.google.com/network-connectivity/docs/interconnect/support/troubleshooting>
- **D.** The second attachment would only add another link-local address on Cloud Router. Tests against such addresses remain unpredictable. Reference: <https://docs.cloud.google.com/network-connectivity/docs/interconnect/support/troubleshooting>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPCNE%20ee326a67%5D%20Before%20you%20migrate%20a%20trading%20application%2C%20you%20have%20to%20measur&exam=PCNE&question=ee326a67>)

</details>

## <a id="q-d4be8107"></a>Question 9

*Domain: Managing, monitoring, and troubleshooting network operations*

After a migration, clients in your VPC network receive the error "connection refused" from an internal web application on TCP port 8080. You run a connectivity test from one of these clients to the application VM with the same protocol and port. The result is Reachable, and all live data plane probes arrived. What should you check next?

- **A.** The VPC firewall rules that apply to the application VM
- **B.** The route between the client and the application subnet
- **C.** The service and the firewall inside the application VM
- **D.** The packet loss between the zones of the client and the application

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** The configuration analysis evaluated the VPC firewall rules for exactly this flow and found no obstacle. Reference: <https://docs.cloud.google.com/network-intelligence-center/docs/connectivity-tests/concepts/reachability>
- **B.** The analysis evaluates the routes as well, and all probes reached the destination. Reference: <https://docs.cloud.google.com/network-intelligence-center/docs/connectivity-tests/concepts/reachability>
- **C.** Connectivity Tests doesn't check whether a server is running at the destination or whether the operating system firewall blocks the traffic. Both are the next points to verify. Reference: <https://docs.cloud.google.com/network-intelligence-center/docs/connectivity-tests/concepts/reachability>
- **D.** Performance Dashboard would show loss for a zone pair. All probes arrived, and loss wouldn't cause a refused connection. Reference: <https://docs.cloud.google.com/network-intelligence-center/docs/performance-dashboard/concepts/overview>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPCNE%20d4be8107%5D%20After%20a%20migration%2C%20clients%20in%20your%20VPC%20network%20receive%20the%20e&exam=PCNE&question=d4be8107>)

</details>

## <a id="q-ed4e490f"></a>Question 10

*Domain: Configuring, implementing and managing a cloud network security solution*

You are converting the VPC firewall rules of a network into one new global network firewall policy. Many of the old rules use the default priority of 1000, and some allow and deny rules with this number overlap. When you add the second rule with priority 1000 to the policy, the request is rejected. The policy must treat all traffic in the same way as the old rules do today, and it will be the only policy of this network. What should you do?

- **A.** Keep the priority number 1000 for the rules in the policy, and give each of the rules a different name to make them unique.
- **B.** Give every rule its own priority number in the old order, and place deny rules ahead of the allow rules that had the same number as they did.
- **C.** Give every rule its own priority number in the old order, and place allow rules ahead of the deny rules that had the same number.
- **D.** Keep the priority number 1000 for the rules, and distribute them over several global policies that you associate with the same network.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** A different name doesn't make a duplicate number possible. Each rule in a firewall policy must have a unique priority. Reference: <https://docs.cloud.google.com/firewall/docs/firewall-policies-rule-details>
- **B.** Priorities must be unique within a firewall policy, and the order of rules with different numbers must stay the same. Among VPC firewall rules with equal priority, the deny rule wins, so it has to come first within such a group. Reference: <https://docs.cloud.google.com/firewall/docs/network-firewall-policies>
- **C.** Unique numbers are necessary, but this order reverses the result. Overlapping traffic that the old deny rules blocked would be allowed. Reference: <https://docs.cloud.google.com/firewall/docs/firewalls>
- **D.** A VPC network can be associated with only one global network firewall policy, so the rules can't be split in this way. Reference: <https://docs.cloud.google.com/firewall/docs/network-firewall-policies>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPCNE%20ed4e490f%5D%20You%20are%20converting%20the%20VPC%20firewall%20rules%20of%20a%20network%20into%20&exam=PCNE&question=ed4e490f>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Google. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← GCP exams](../README.md) · [All exams](../../README.md)
