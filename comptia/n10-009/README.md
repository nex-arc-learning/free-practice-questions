[← CompTIA exams](../README.md) · [All exams](../../README.md)

# CompTIA N10-009: Network+ — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [20 more free questions and the full practice exam](<https://nex-arc-learning.com/comptia/n10-009>)

## <a id="q-7bd72a64"></a>Question 1 · ID 7bd72a64

*Domain: Network Operations*

A company needs to establish a permanent encrypted connection between its headquarters and a remote branch office so that both networks can securely communicate over the internet. Which of the following VPN types should be implemented?

- **A.** SSL/TLS portal VPN with web-based access
- **B.** Client-to-site VPN with full tunneling
- **C.** IPSec VPN configured in transport mode
- **D.** Site-to-site VPN

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** An SSL portal VPN provides browser-based access to specific applications and resources for individual users. It does not create a network-to-network tunnel for permanent, full connectivity between two office sites. Reference: <https://www.comptia.org/certifications/network> and <https://csrc.nist.gov/pubs/sp/800/113/final>
- **B.** A client-to-site VPN connects individual remote users to a corporate network, not entire networks to each other. It is designed for mobile or remote workers, not for establishing permanent connectivity between two office locations. Reference: <https://www.comptia.org/certifications/network> and <https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-77r1.pdf>
- **C.** IPSec transport mode encrypts only the payload while leaving the original IP header intact, and is used for direct host-to-host communication. It does not encapsulate traffic for gateway-to-gateway network connectivity between offices. Reference: <https://www.comptia.org/certifications/network> and <https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-77r1.pdf>
- **D.** A site-to-site VPN creates a permanent encrypted tunnel between two network gateways, such as at headquarters and a branch office, allowing entire networks to communicate securely over the public internet. This is the standard approach for connecting fixed office locations. Reference: <https://www.comptia.org/certifications/network> and <https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-77r1.pdf>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BN10-009%207bd72a64%5D%20A%20company%20needs%20to%20establish%20a%20permanent%20encrypted%20connectio&exam=N10-009&question=7bd72a64>)

</details>

## <a id="q-e98d366c"></a>Question 2 · ID e98d366c

*Domain: Networking Concepts*

Which of the following describes the initial behavior of PIM Dense Mode when a new multicast source begins transmitting?

- **A.** It delivers packets to the topologically nearest receiver node using standard unicast routing metrics
- **B.** It registers the source with a Rendezvous Point that builds a shared tree for group receivers
- **C.** It sends IGMP queries to discover all receivers in the network before forwarding any multicast data
- **D.** It floods multicast datagrams to all network areas and prunes branches with no group members

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Delivering packets to only the nearest node describes anycast behavior, not multicast; PIM Dense Mode delivers multicast traffic to all areas of the network, not just the closest receiver. Reference: <https://www.comptia.org/certifications/network>
- **B.** This describes PIM Sparse Mode, where a Rendezvous Point serves as the root of a shared distribution tree and sources send Register messages to the RP, which then forwards data to receivers. Reference: <https://www.rfc-editor.org/rfc/rfc7761>
- **C.** IGMP queries are sent periodically by routers to maintain group membership state, but PIM Dense Mode does not wait for query responses before forwarding; it floods data immediately and prunes afterward. Reference: <https://www.rfc-editor.org/rfc/rfc3973>
- **D.** PIM Dense Mode assumes all downstream systems want multicast data, so it initially floods traffic everywhere and then uses prune messages to remove forwarding branches where no receivers exist, in a flood-and-prune cycle. Reference: <https://www.rfc-editor.org/rfc/rfc3973> and <https://www.comptia.org/certifications/network>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BN10-009%20e98d366c%5D%20Which%20of%20the%20following%20describes%20the%20initial%20behavior%20of%20PIM&exam=N10-009&question=e98d366c>)

</details>

## <a id="q-68fe8857"></a>Question 3 · ID 68fe8857

*Domain: Network Implementation*

A technician is reviewing the translation table on a border router configured for PAT. Which of the following combinations of information would the technician find in each table entry?

- **A.** Private IP address, subnet mask, public IP address, and gateway
- **B.** Private IP address, source port, public IP address, and translated port
- **C.** Private IP address, MAC address, public IP address, and VLAN ID
- **D.** Private IP address, TTL value, public IP address, and hop count

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Subnet masks and default gateways define network boundaries and routing, not session-level translations. The PAT translation table stores IP address and port mappings to differentiate individual sessions, not interface configuration parameters. Reference: <https://www.comptia.org/certifications/network>
- **B.** A PAT translation table records the private IP and source port mapped to the public IP and translated port for each session. This four-tuple mapping allows the router to translate outbound packets and route return traffic to the correct originating internal host. Reference: <https://www.comptia.org/certifications/network> and <https://datatracker.ietf.org/doc/html/rfc3022>
- **C.** PAT translation tables do not store MAC addresses or VLAN IDs, as these are Layer 2 identifiers. PAT operates at Layers 3 and 4, mapping private IP addresses and port numbers to public IP addresses and translated port numbers. Reference: <https://www.comptia.org/certifications/network>
- **D.** TTL and hop count are IP header fields used to prevent routing loops and are modified during packet forwarding. They are not stored in the PAT translation table, which specifically tracks IP address and port number pairings for session translation. Reference: <https://www.comptia.org/certifications/network>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BN10-009%2068fe8857%5D%20A%20technician%20is%20reviewing%20the%20translation%20table%20on%20a%20border%20&exam=N10-009&question=68fe8857>)

</details>

## <a id="q-c9bd8a80"></a>Question 4 · ID c9bd8a80

*Domain: Network Operations*

A network engineer submits a request to modify firewall ACLs on a production network. According to change management best practices, which of the following should be performed before the modification is approved?

- **A.** A penetration test of the firewall management interface
- **B.** A wireless site survey of the affected building
- **C.** A port utilization report from all connected network switches
- **D.** A risk assessment to evaluate service impact

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** A penetration test actively probes for exploitable vulnerabilities and is part of security assessment, not a standard prerequisite in the change management approval process for routine configuration modifications. Reference: <https://www.comptia.org/certifications/network>
- **B.** A wireless site survey measures RF signal strength and coverage for wireless deployments. It is unrelated to evaluating the risk or impact of a firewall ACL modification on production network traffic flows. Reference: <https://www.comptia.org/certifications/network>
- **C.** A port utilization report shows how many switch ports are in use and is relevant to capacity planning. It does not assess the risk or potential service disruption caused by modifying firewall ACL rules. Reference: <https://www.comptia.org/certifications/network>
- **D.** Change management requires a risk assessment before approving modifications to production systems. This step determines how the proposed change could affect network services, users, and business operations, ensuring stakeholders understand and accept the risk before proceeding. Reference: <https://www.comptia.org/certifications/network>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BN10-009%20c9bd8a80%5D%20A%20network%20engineer%20submits%20a%20request%20to%20modify%20firewall%20ACLs&exam=N10-009&question=c9bd8a80>)

</details>

## <a id="q-088b7bfe"></a>Question 5 · ID 088b7bfe

*Domain: Networking Concepts*

Which of the following security appliances is deployed directly in the network traffic path and can automatically drop packets that match known attack signatures?

- **A.** Load balancer
- **B.** IDS
- **C.** IPS
- **D.** Proxy server

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** A load balancer distributes client requests across multiple backend servers to optimize resource utilization and availability; it does not inspect traffic for attack signatures or drop malicious packets. Reference: <https://www.comptia.org/certifications/network>
- **B.** An Intrusion Detection System typically operates in passive mode by monitoring a copy of traffic and generating alerts for security administrators; it does not sit inline to automatically drop packets. Reference: <https://csrc.nist.gov/publications/detail/sp/800-94/final>
- **C.** An Intrusion Prevention System is deployed inline with network traffic and actively inspects packets in real time, automatically dropping or blocking those that match known attack signatures without requiring manual intervention. Reference: <https://csrc.nist.gov/publications/detail/sp/800-94/final>
- **D.** A proxy server acts as an intermediary for client requests to external resources and may cache or filter content, but it does not perform signature-based detection to automatically drop attack packets. Reference: <https://csrc.nist.gov/pubs/sp/800/41/r1/final>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BN10-009%20088b7bfe%5D%20Which%20of%20the%20following%20security%20appliances%20is%20deployed%20direc&exam=N10-009&question=088b7bfe>)

</details>

## <a id="q-de73ac76"></a>Question 6 · ID de73ac76

*Domain: Network Troubleshooting*

A network administrator wants a core switch to automatically send an alert to the management station whenever an interface error counter exceeds a predefined threshold. Which of the following should the administrator configure on the switch?

- **A.** SNMP trap
- **B.** Syslog facility
- **C.** SNMP community string
- **D.** NetFlow export

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** An SNMP trap is an unsolicited notification sent from the SNMP agent on the switch to the management station over UDP port 162 when a predefined condition, such as an error threshold being exceeded, is met. Reference: <https://www.comptia.org/certifications/network> and <https://www.rfc-editor.org/rfc/rfc3411>
- **B.** A syslog facility is a classification field that categorizes log messages by source type such as kernel or daemon; it is not a mechanism for configuring threshold-based interface counter alerting. Reference: <https://www.comptia.org/certifications/network> and <https://www.rfc-editor.org/rfc/rfc5424>
- **C.** An SNMP community string is an authentication credential used to control read or write access during SNMP communication; it does not define monitoring thresholds or trigger automatic notifications. Reference: <https://www.comptia.org/certifications/network> and <https://www.cisa.gov/news-events/alerts/2017/06/05/reducing-risk-snmp-abuse>
- **D.** NetFlow export sends traffic flow records containing source, destination, and byte count data to a collector for bandwidth analysis, but it does not generate alerts based on interface error counter thresholds. Reference: <https://www.comptia.org/certifications/network> and <https://www.rfc-editor.org/rfc/rfc3954>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BN10-009%20de73ac76%5D%20A%20network%20administrator%20wants%20a%20core%20switch%20to%20automatically&exam=N10-009&question=de73ac76>)

</details>

## <a id="q-4081be55"></a>Question 7 · ID 4081be55

*Domain: Network Implementation*

A network administrator is creating separate SSIDs for corporate users and visitors. The corporate SSID requires authentication against Active Directory. The visitor SSID requires only usage policy acceptance. Which of the following combinations meets these requirements?

- **A.** 802\.1X/RADIUS for corporate and a captive portal for visitors
- **B.** Open authentication for corporate and a pre-shared key for visitors
- **C.** MAC address filtering for corporate and EAP-TLS certificates for visitors
- **D.** PSK authentication for corporate and 802.1X with RADIUS for visitors

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** 802\.1X with RADIUS authenticates corporate users individually against Active Directory, while a captive portal allows visitors to accept a usage policy through a web page without requiring enterprise credentials or complex configuration. Reference: <https://www.comptia.org/certifications/network>
- **B.** Open authentication provides no security or user validation against Active Directory for corporate users. A pre-shared key for visitors does not present a mechanism for usage policy acceptance. Reference: <https://www.comptia.org/certifications/network>
- **C.** MAC filtering does not authenticate users against Active Directory and can be bypassed through MAC spoofing. EAP-TLS for visitors requires installing certificates on each guest device, which is impractical. Reference: <https://www.comptia.org/certifications/network>
- **D.** PSK does not authenticate individual users against Active Directory, failing the corporate requirement. Deploying 802.1X for visitors adds unnecessary infrastructure complexity when only policy acceptance is needed. Reference: <https://www.comptia.org/certifications/network>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BN10-009%204081be55%5D%20A%20network%20administrator%20is%20creating%20separate%20SSIDs%20for%20corpo&exam=N10-009&question=4081be55>)

</details>

## <a id="q-39ab571f"></a>Question 8 · ID 39ab571f

*Domain: Network Security*

A network architect is designing a system to replicate EU personal data to a data center in a non-EU country. The European Commission has issued an adequacy decision for the destination country. Which of the following describes the impact on this data transfer?

- **A.** Data transfers must be routed through a GDPR-certified proxy server
- **B.** Data must be fully anonymized before leaving the EU network perimeter
- **C.** Data can be transferred without additional safeguards
- **D.** Data must only use encryption algorithms specifically approved by the EU Commission

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** GDPR does not require data transfers to pass through any specific proxy or intermediary server; an adequacy decision itself provides the legal basis for the transfer without additional technical routing requirements. Reference: <https://www.comptia.org/certifications/network> and <https://gdpr.eu/article-45-transfers-on-the-basis-of-an-adequacy-decision/>
- **B.** An adequacy decision means the destination country has sufficient protections; GDPR does not require anonymization of personal data before transfer to a country already covered by an adequacy decision. Reference: <https://www.comptia.org/certifications/network> and <https://gdpr.eu/article-45-transfers-on-the-basis-of-an-adequacy-decision/>
- **C.** An adequacy decision by the European Commission under GDPR Article 45 confirms that the destination country provides adequate data protection, allowing personal data to transfer freely without requiring additional mechanisms. Reference: <https://www.comptia.org/certifications/network> and <https://gdpr.eu/article-45-transfers-on-the-basis-of-an-adequacy-decision/>
- **D.** GDPR does not mandate the use of EU Commission-approved encryption algorithms for transfers to adequate countries; the adequacy decision itself provides the sufficient legal framework for the transfer. Reference: <https://www.comptia.org/certifications/network> and <https://gdpr.eu/article-45-transfers-on-the-basis-of-an-adequacy-decision/>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BN10-009%2039ab571f%5D%20A%20network%20architect%20is%20designing%20a%20system%20to%20replicate%20EU%20pe&exam=N10-009&question=39ab571f>)

</details>

## <a id="q-d58e0297"></a>Question 9 · ID d58e0297

*Domain: Network Security*

A network technician has enabled DHCP snooping on a managed switch to build a binding database. Which of the following features should be enabled next to validate ARP packets and prevent ARP spoofing?

- **A.** IP Source Guard
- **B.** Dynamic ARP inspection
- **C.** 802\.1X port-based authentication
- **D.** Spanning tree BPDU guard

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** IP Source Guard uses the DHCP snooping database to filter traffic based on source IP and MAC addresses in data packets. While it prevents IP address spoofing, it does not specifically inspect or validate ARP packets against the binding database. Reference: <https://www.comptia.org/certifications/network>
- **B.** Dynamic ARP inspection (DAI) validates ARP packets by comparing sender MAC and IP addresses against entries in the DHCP snooping binding database. When an ARP packet does not match a valid binding, the switch drops it, preventing ARP cache poisoning. Reference: <https://www.comptia.org/certifications/network>
- **C.** 802\.1X provides network access control by authenticating devices before granting port access to the network. While it restricts unauthorized devices from connecting, it does not inspect individual ARP packets or validate them against a snooping database. Reference: <https://www.comptia.org/certifications/network>
- **D.** BPDU guard disables switch ports that receive unexpected bridge protocol data units to protect the STP topology from rogue switches. It has no function related to ARP packet validation or preventing ARP spoofing on the network. Reference: <https://www.comptia.org/certifications/network>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BN10-009%20d58e0297%5D%20A%20network%20technician%20has%20enabled%20DHCP%20snooping%20on%20a%20managed%20&exam=N10-009&question=d58e0297>)

</details>

## <a id="q-c9dea2a2"></a>Question 10 · ID c9dea2a2

*Domain: Network Troubleshooting*

A network administrator reviews NetFlow data from a core router and discovers that 80% of the WAN bandwidth is consumed by flows with a destination port of 443 during peak hours. Which of the following conclusions is BEST supported by this data?

- **A.** A DNS amplification attack is flooding the WAN link with large responses
- **B.** Spanning tree reconvergence is causing periodic broadcast storms
- **C.** HTTPS traffic is the primary contributor to WAN bandwidth saturation
- **D.** A misconfigured SNMP agent is generating excessive management traffic

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** DNS traffic uses port 53, not port 443. NetFlow data clearly identifies the destination port as 443, which rules out a DNS amplification attack as the cause of the observed bandwidth consumption. Reference: <https://www.comptia.org/certifications/network> and <https://datatracker.ietf.org/doc/html/rfc3954>
- **B.** Spanning tree reconvergence would manifest as Layer 2 broadcast traffic across multiple switch interfaces, not as consistent unidirectional flows to a specific destination port. NetFlow data showing sustained flows to port 443 does not indicate STP issues. Reference: <https://www.comptia.org/certifications/network>
- **C.** NetFlow records include source and destination IP addresses, port numbers, protocol type, and byte counts for each flow. Destination port 443 is the well-known port for HTTPS traffic. When 80% of bandwidth maps to this port, it clearly identifies HTTPS as the dominant bandwidth consumer on the WAN link. Reference: <https://www.comptia.org/certifications/network> and <https://datatracker.ietf.org/doc/html/rfc3954>
- **D.** SNMP uses UDP ports 161 for queries and 162 for traps. The NetFlow data shows traffic to port 443, which has no association with SNMP management traffic and would not indicate an SNMP misconfiguration. Reference: <https://www.comptia.org/certifications/network> and <https://datatracker.ietf.org/doc/html/rfc1157>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BN10-009%20c9dea2a2%5D%20A%20network%20administrator%20reviews%20NetFlow%20data%20from%20a%20core%20rou&exam=N10-009&question=c9dea2a2>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by CompTIA. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← CompTIA exams](../README.md) · [All exams](../../README.md)
