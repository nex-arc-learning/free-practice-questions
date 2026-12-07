[← Cisco exams](../README.md) · [All exams](../../README.md)

# Cisco 100-150: CCST Networking — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [10 more free questions and the full practice exam](<https://nex-arc-learning.com/cisco/100-150>)

## <a id="q-fd9e9251"></a>Question 1 · ID fd9e9251

*Domain: Diagnosing Problems*

On a Linux workstation, a technician must document the complete list of routers that traffic passes through between the host and a remote DNS server for a network map. Which tool produces this information?

- **A.** Run an nslookup query against the DNS server
- **B.** Run a traceroute to the remote DNS server
- **C.** Open a Wireshark capture session on the host
- **D.** Run a ping sweep of the local subnet

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** The nslookup utility resolves names to IP addresses through DNS, but it provides no information about the routers along the path to that server. Reference: <https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/nslookup>
- **B.** Traceroute lists each router hop between the source and destination by sending probes with increasing TTL values, providing the ordered path needed to document the route. Reference: <https://man7.org/linux/man-pages/man8/traceroute.8.html>
- **C.** A Wireshark capture records packets seen by the local interface, but it does not enumerate the ordered list of routers between the host and a remote server. Reference: <https://www.wireshark.org/docs/wsug_html_chunked/ChapterCapture.html>
- **D.** A ping sweep identifies which hosts on a subnet are reachable, but it does not reveal the sequence of routers traversed to a remote destination. Reference: <https://man7.org/linux/man-pages/man8/ping.8.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B100-150%20fd9e9251%5D%20On%20a%20Linux%20workstation%2C%20a%20technician%20must%20document%20the%20compl&exam=100-150&question=fd9e9251>)

</details>

## <a id="q-a10a8b1f"></a>Question 2 · ID a10a8b1f

*Domain: Standards and Concepts*

Which list correctly identifies, in order, the four messages of the DHCP DORA process that a client and server use to assign an IP address?

- **A.** Offer, Discover, Acknowledgment, Request
- **B.** Discover, Offer, Request, Acknowledgment
- **C.** Discover, Request, Offer, Acknowledgment
- **D.** Request, Discover, Offer, Acknowledgment

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** This begins with the server's Offer, but the process must start with the client's Discover broadcast used to locate available DHCP servers. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipaddr_dhcp/configuration/15-sy/dhcp-15-sy-book/dhcp-overview.html>
- **B.** DORA proceeds as the client broadcasts a Discover, the server replies with an Offer, the client sends a Request to accept it, and the server returns an Acknowledgment to finalize the lease. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipaddr_dhcp/configuration/15-sy/dhcp-15-sy-book/dhcp-overview.html>
- **C.** This swaps the second and third steps; the server must Offer addressing before the client can Request it, so Offer precedes Request in the sequence. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipaddr_dhcp/configuration/15-sy/dhcp-15-sy-book/dhcp-overview.html>
- **D.** This starts with a Request, but the client cannot request an address before discovering a server and receiving an Offer, so Discover must come first. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipaddr_dhcp/configuration/15-sy/dhcp-15-sy-book/dhcp-overview.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B100-150%20a10a8b1f%5D%20Which%20list%20correctly%20identifies%2C%20in%20order%2C%20the%20four%20messages&exam=100-150&question=a10a8b1f>)

</details>

## <a id="q-97db5f15"></a>Question 3 · ID 97db5f15

*Domain: Standards and Concepts*

An 802.11 access point's Ethernet uplink is plugged into a Cisco Catalyst 2960 access port. Which statement best describes how this design relates the WLAN to the wired LAN?

- **A.** The access point bridges wireless clients onto the wired LAN, extending Layer 2 connectivity through the 2960 switch
- **B.** The access point and the 2960 together form a PAN because they connect over a short patch cable run
- **C.** The 2960 routes traffic between the WLAN and LAN as completely separate Layer 3 networks by default
- **D.** The Catalyst 2960 converts the wired LAN into a WLAN by transmitting 802.11 radio signals from its ports

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** The access point converts 802.11 frames to 802.3 Ethernet and forwards them through its uplink, so wireless clients share the same Layer 2 LAN reached through the 2960. Reference: <https://www.cisco.com/c/en/us/td/docs/solutions/CVD/Campus/cisco-campus-lan-wlan-design-guide.html>
- **B.** Cable length does not define a PAN; a PAN is a short-range personal device grouping, while an AP feeding a switch builds WLAN and wired LAN infrastructure. Reference: <https://www.cisco.com/site/us/en/learn/topics/networking/what-is-a-wireless-lan.html>
- **C.** The Catalyst 2960 is a Layer 2 access switch that bridges frames rather than routing between separate Layer 3 networks by default. Reference: <https://www.cisco.com/c/en/us/products/switches/what-is-a-lan-local-area-network.html>
- **D.** The Catalyst 2960 has no radios and cannot transmit 802.11 signals; the access point, not the switch, provides the wireless WLAN service. Reference: <https://www.cisco.com/c/en/us/products/collateral/switches/catalyst-2960-s-series-switches/data_sheet_c78-726680.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B100-150%2097db5f15%5D%20An%20802.11%20access%20point's%20Ethernet%20uplink%20is%20plugged%20into%20a%20C&exam=100-150&question=97db5f15>)

</details>

## <a id="q-5b461d2a"></a>Question 4 · ID 5b461d2a

*Domain: Addressing and Subnet Formats*

A technician uses Cisco Packet Tracer to examine the output of 'show ipv6 interface' on a router and notices the address '::' listed as a source during DHCPv6 solicitation. What does this address represent?

- **A.** The IPv6 loopback address
- **B.** The IPv6 unspecified address
- **C.** An IPv4-mapped IPv6 address
- **D.** The IPv6 default route

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** The IPv6 loopback address is ::1/128, used by a node to send packets to itself. The unspecified address is ::/128 with all zeros. Reference: <https://www.rfc-editor.org/rfc/rfc4291>
- **B.** The all-zeros address ::/128 is the IPv6 unspecified address, used as a source when a host has not yet been assigned an address, such as during DHCPv6 Solicit messages. Reference: <https://www.rfc-editor.org/rfc/rfc4291>
- **C.** IPv4-mapped IPv6 addresses always begin with the 96-bit prefix ::ffff:0:0/96, not with all zeros, and embed a 32-bit IPv4 address in the low-order bits. Reference: <https://datatracker.ietf.org/doc/html/rfc4291>
- **D.** The IPv6 default route is written as ::/0, which matches every destination in a routing table; it is not the same as the all-zeros host address ::/128. Reference: <https://www.rfc-editor.org/rfc/rfc4291>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B100-150%205b461d2a%5D%20A%20technician%20uses%20Cisco%20Packet%20Tracer%20to%20examine%20the%20output%20&exam=100-150&question=5b461d2a>)

</details>

## <a id="q-2f14cc11"></a>Question 5 · ID 2f14cc11

*Domain: Security*

After a network engineer successfully logs in to a Cisco switch, the AAA system must decide which configuration commands that engineer is allowed to execute. Which component of AAA performs this function?

- **A.** Association
- **B.** Accounting
- **C.** Authorization
- **D.** Authentication

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Association is a term used in 802.11 wireless networking when a client joins an access point. It is not a component of the AAA security framework on Cisco devices. Reference: <https://www.cisco.com/c/en/us/support/docs/security-vpn/terminal-access-controller-access-control-system-tacacs-/10384-security.html>
- **B.** Accounting logs user activity such as commands entered and session duration for auditing. It records what was done but does not control which commands are permitted. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/sec_usr_aaa/configuration/15-mt/sec-usr-aaa-15-mt-book/sec-cfg-accountg.html>
- **C.** Authorization is the AAA component that determines the specific services, commands, and privilege levels a user is permitted to access after their identity has been verified. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/sec_usr_aaa/configuration/15-mt/sec-usr-aaa-15-mt-book/sec-cfg-authorizatn.html>
- **D.** Authentication validates a user's identity by checking credentials such as a username and password. It takes place before authorization and does not define which commands can be executed. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/sec_usr_aaa/configuration/15-mt/sec-usr-aaa-15-mt-book/sec-cfg-authentifcn.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B100-150%202f14cc11%5D%20After%20a%20network%20engineer%20successfully%20logs%20in%20to%20a%20Cisco%20swi&exam=100-150&question=2f14cc11>)

</details>

## <a id="q-367d9a01"></a>Question 6 · ID 367d9a01

*Domain: Security*

A technician is following a home router hardening checklist after enabling WPA2-AES. Which combination of ancillary features should be disabled to reduce the attack surface?

- **A.** WPS, UPnP, and remote management
- **B.** SSID broadcast, UPnP, and NAT
- **C.** WPA3, UPnP, and remote management
- **D.** WPS, NAT, and DHCP

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** CISA and other security guidance recommend disabling WPS (PIN brute-force risk), UPnP (automatic firewall bypass), and remote management (internet-facing admin exposure) as standard home router hardening steps once WPA2/WPA3 is configured. Reference: <https://www.cisa.gov/news-events/news/home-network-security>
- **B.** Disabling SSID broadcast offers minimal real security benefit, and NAT should remain enabled for normal network operation and basic inbound protection. Reference: <https://www.cisa.gov/sites/default/files/publications/HomeRouterSecurity2011.pdf>
- **C.** WPA3 provides the strongest wireless authentication and encryption available on home routers and should remain enabled, not disabled, as part of hardening. Reference: <https://www.cisa.gov/audiences/high-risk-communities/projectupskill/module5>
- **D.** NAT hides internal addresses and DHCP provides IP configuration; both are normal operational features that should remain enabled. Only WPS belongs on a disable list. Reference: <https://www.cisa.gov/audiences/high-risk-communities/projectupskill/module5>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B100-150%20367d9a01%5D%20A%20technician%20is%20following%20a%20home%20router%20hardening%20checklist%20&exam=100-150&question=367d9a01>)

</details>

## <a id="q-468c0195"></a>Question 7 · ID 468c0195

*Domain: Addressing and Subnet Formats*

An engineer runs 'show ip interface brief' on a Cisco router and observes the following interfaces and addresses: Gi0/0 with 11.0.0.1, Gi0/1 with 10.255.255.1, Gi0/2 with 192.167.1.1, and Gi0/3 with 192.168.1.1. How many of these interfaces are configured with RFC 1918 private addresses?

- **A.** Three
- **B.** Two
- **C.** Four
- **D.** One

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Only two addresses fall within RFC 1918 blocks. 11.0.0.1 and 192.167.1.1 are commonly confused with private ranges but are actually publicly routable. Reference: <https://datatracker.ietf.org/doc/html/rfc1918>
- **B.** Only 10.255.255.1 (within 10.0.0.0/8) and 192.168.1.1 (within 192.168.0.0/16) are RFC 1918 private addresses. 11.0.0.1 is outside the 10.0.0.0/8 block and 192.167.1.1 is outside the 192.168.0.0/16 block; both are public. Reference: <https://datatracker.ietf.org/doc/html/rfc1918>
- **C.** Not all four addresses are private. 11.0.0.1 falls outside 10.0.0.0/8 and 192.167.1.1 falls outside 192.168.0.0/16, so both are publicly routable addresses. Reference: <https://datatracker.ietf.org/doc/html/rfc1918>
- **D.** This is incorrect because two of the four addresses fall within the RFC 1918 reserved ranges. Both 10.255.255.1 and 192.168.1.1 are private, requiring careful boundary analysis. Reference: <https://datatracker.ietf.org/doc/html/rfc1918>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B100-150%20468c0195%5D%20An%20engineer%20runs%20'show%20ip%20interface%20brief'%20on%20a%20Cisco%20router&exam=100-150&question=468c0195>)

</details>

## <a id="q-db017686"></a>Question 8 · ID db017686

*Domain: Infrastructure*

A packet arrives at a Cisco ISR 1000 router, but its destination IP address does not match any entry in the routing table and no default route is configured. What does the router do with the packet?

- **A.** It discards the packet and may send an ICMP destination unreachable message
- **B.** It forwards the packet to the device that originally sent it for rerouting
- **C.** It floods the packet out of every active interface except the one it arrived on
- **D.** It buffers the packet until a matching route is dynamically learned

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** When a router finds no matching route and no default route (gateway of last resort) exists, it drops the packet because it has no path to the destination, and it can notify the source with an ICMP destination unreachable message. Reference: <https://www.cisco.com/c/en/us/support/docs/ip/routing-information-protocol-rip/16448-default.html>
- **B.** Returning the packet to its sender is not standard forwarding behavior; an unroutable packet is discarded, not bounced back for the source to reroute. Reference: <https://www.cisco.com/c/en/us/support/docs/ip/routing-information-protocol-rip/16448-default.html>
- **C.** Flooding out all ports is switching behavior for unknown unicast frames at Layer 2, not how a router handles a packet with no matching route. Reference: <https://www.cisco.com/c/en/us/support/docs/ip/routing-information-protocol-rip/16448-default.html>
- **D.** Routers do not hold packets waiting for a route to appear; without a matching entry or default route the packet is dropped immediately rather than queued. Reference: <https://www.cisco.com/c/en/us/support/docs/ip/routing-information-protocol-rip/16448-default.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B100-150%20db017686%5D%20A%20packet%20arrives%20at%20a%20Cisco%20ISR%201000%20router%2C%20but%20its%20destina&exam=100-150&question=db017686>)

</details>

## <a id="q-30f85295"></a>Question 9 · ID 30f85295

*Domain: Endpoints and Media Types*

A technician suspects intermittent packet loss on a multi-hop path between a Windows 11 workstation and a remote server. Which diagnostic utility sends packets to each router along the path over a period of time and reports per-hop packet loss statistics?

- **A.** ping -t
- **B.** pathping
- **C.** netstat -s
- **D.** tracert

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** The ping -t option sends continuous ICMP echo requests to a single destination but does not enumerate intermediate hops or provide per-hop loss statistics. Reference: <https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/ping>
- **B.** pathping combines the functions of ping and tracert, identifying each router on the path and then sending echo requests over approximately 125 seconds to compute latency and packet loss statistics for each hop and link. Reference: <https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/pathping>
- **C.** netstat -s displays cumulative protocol statistics from the local host's network stack but does not send probes to remote hops or measure path loss. Reference: <https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/netstat>
- **D.** tracert identifies the routers along a path using ICMP Time Exceeded messages but only sends a small number of probes per hop and does not compute ongoing packet-loss statistics. Reference: <https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/tracert>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B100-150%2030f85295%5D%20A%20technician%20suspects%20intermittent%20packet%20loss%20on%20a%20multi-ho&exam=100-150&question=30f85295>)

</details>

## <a id="q-0360cc18"></a>Question 10 · ID 0360cc18

*Domain: Infrastructure*

During a structured troubleshooting call, a technician reports that a Catalyst 2960's SYST LED is completely off even though the switch is connected to a power strip, and a console session returns no output. Correlating the dark LED with the inability to collect any 'show' output, what should the technician conclude and do?

- **A.** POST has failed, so wait for the SYST LED to turn amber and then rerun show version
- **B.** The switch is operating normally, so collect 'show interfaces' output and then close the ticket
- **C.** The switch is still booting, so retry the console session once POST finishes shortly
- **D.** The switch has no power; verify the power source before escalating as a hardware issue

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** An amber SYST LED indicates the switch has power but failed POST, which is a different condition from an off LED; with no power the switch cannot run POST or return show output, so waiting for amber is incorrect. Reference: <https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst2960/hardware/installation/guide/2960_hg/higover.html>
- **B.** A steady green SYST LED indicates normal operation, not an off LED, and a powered-off switch cannot return any 'show interfaces' output, so the issue cannot be closed as healthy. Reference: <https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst2960/hardware/installation/guide/2960_hg/higover.html>
- **C.** A switch that is powering up energizes its SYST LED during boot rather than leaving it completely off, so an entirely dark LED with no console output points to no power rather than an in-progress boot. Reference: <https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst2960/hardware/installation/guide/2960_hg/hgtrbl.html>
- **D.** An off SYST LED means the switch is not powered on, which also explains why no console or 'show' output is available; the technician should verify the outlet, power strip, and power cord and escalate as a power or hardware fault. Reference: <https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst2960/hardware/installation/guide/2960_hg/hgtrbl.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B100-150%200360cc18%5D%20During%20a%20structured%20troubleshooting%20call%2C%20a%20technician%20repor&exam=100-150&question=0360cc18>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Cisco. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← Cisco exams](../README.md) · [All exams](../../README.md)
