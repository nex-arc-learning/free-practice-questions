[← Cisco exams](../README.md) · [All exams](../../README.md)

# Cisco 300-710: SNCF – Firepower — Free Practice Questions

10 sample questions from our full practice exam, with answers and explanations. [20 more free questions and the full practice exam](<https://nex-arc-learning.com/cisco/300-710>)

## <a id="q-e665c89a"></a>Question 1

*Domain: Deployment*

A transparent firewall with a decryption policy proxies TLS 1.3 sessions between remote clients and remote servers, but it has a route only to the servers. What must be added for the keepalives of the firewall in idle sessions?

- **A.** A route to the client networks
- **B.** A BVI in the client network
- **C.** A static MAC entry for each client
- **D.** An access rule for TCP ACKs

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** The firewall sends keepalives toward the client or the server, depending on the state of the connection. It therefore needs routes for the addresses on both sides. Reference: <https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/management-center/device-config/100/management-center-device-config-10-0/get-started-tfw.html>
- **B.** The clients are in remote networks, and the BVI address must be in the subnet of the bridge group members. The keepalives need a route. Reference: <https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/management-center/device-config/100/management-center-device-config-10-0/get-started-tfw.html>
- **C.** Remote clients are reached through a router, so their own MAC addresses are not used in the bridge group. The firewall needs a route to find the next hop. Reference: <https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/management-center/device-config/100/management-center-device-config-10-0/get-started-tfw.html>
- **D.** The keepalives originate on the firewall and are not passthrough packets. The documented solution is a route for the client and server addresses. Reference: <https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/management-center/device-config/100/management-center-device-config-10-0/get-started-tfw.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-710%20e665c89a%5D%20A%20transparent%20firewall%20with%20a%20decryption%20policy%20proxies%20TLS%20&exam=300-710&question=e665c89a>)

</details>

## <a id="q-6f97a898"></a>Question 2

*Domain: Deployment*

Asymmetric flows that return through another FTD device show tcp-not-syn drops on an inline set without tap mode, although no decryption policy is in use; which access control policy setting was most likely just enabled?

- **A.** Adaptive profile updates
- **B.** Elephant flow detection
- **C.** Latency-based packet handling
- **D.** TLS server identity discovery

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** These updates adapt traffic processing to host information. They do not turn on TCP state checks for inline sets. Reference: <https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/management-center/device-config/100/management-center-device-config-10-0/advanced-access-settings.html>
- **B.** Detection identifies very large flows, and bypassing or throttling them needs separately configured remediation. Neither of them disables the default TCP State Bypass of inline sets. Reference: <https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/management-center/device-config/100/management-center-device-config-10-0/advanced-access-elephant-flow.html>
- **C.** Packet latency thresholding stops the inspection of a packet that takes too long. It does not enforce TCP state checks. Reference: <https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/management-center/device-config/100/management-center-device-config-10-0/advanced-access-settings.html>
- **D.** Its application and URL detection option disables the default TCP State Bypass of inline sets. FTD then enforces TCP state checks, so a non-SYN packet that arrives without a matching connection can be dropped as tcp-not-syn. Reference: <https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/management-center/device-config/100/management-center-device-config-10-0/advanced-access-settings.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-710%206f97a898%5D%20Asymmetric%20flows%20that%20return%20through%20another%20FTD%20device%20show&exam=300-710&question=6f97a898>)

</details>

## <a id="q-01b946d3"></a>Question 3

*Domain: Deployment*

An adapter was added at the end of the adapter list of a powered-off Threat Defense Virtual on VMware that the device manager manages. After the start, the new interface is missing. What should the engineer do next?

- **A.** Scan for interface changes in the device manager
- **B.** Restore the latest backup of the configuration
- **C.** Deploy the pending changes to the firewall
- **D.** Migrate the last interface to the missing interface

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** The scan detects added and removed interfaces. The new interface can be configured and deployed after it. Reference: <https://www.cisco.com/c/en/us/td/docs/security/firepower/10-0/fdm/fptd-fdm-config-guide-10-0/fptd-fdm-interfaces.html>
- **B.** A restored backup brings back the old interface information, and the scan must then be performed again. Reference: <https://www.cisco.com/c/en/us/td/docs/security/firepower/10-0/fdm/fptd-fdm-config-guide-10-0/fptd-fdm-interfaces.html>
- **C.** Deployment is blocked until an interface scan has been performed, so it cannot bring in the new interface. Reference: <https://www.cisco.com/c/en/us/td/docs/security/firepower/10-0/fdm/fptd-fdm-config-guide-10-0/fptd-fdm-interfaces.html>
- **D.** Migration changes the security policy from one interface to another known interface. The scan must detect the new one first. Reference: <https://www.cisco.com/c/en/us/td/docs/security/firepower/10-0/fdm/fptd-fdm-config-guide-10-0/fptd-fdm-interfaces.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-710%2001b946d3%5D%20An%20adapter%20was%20added%20at%20the%20end%20of%20the%20adapter%20list%20of%20a%20pow&exam=300-710&question=01b946d3>)

</details>

## <a id="q-4e5c5416"></a>Question 4

*Domain: Configuration*

Browsers are redirected to the captive portal on a routed interface but time out, because no rule permits this traffic before the final Block All rule; which access control rule is missing for the default portal port?

- **A.** Allow TCP 80 to the routed interface
- **B.** Allow TCP 8443 to the routed interface
- **C.** Allow TCP 885 to the routed interface
- **D.** Allow TCP 389 to the AD directory

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** The portal does not use port 80. It supports port 885, which is the default, and ports 1025 through 65535. Reference: <https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/management-center/device-config/100/management-center-device-config-10-0/identity-captive-portal.html>
- **B.** Port 8443 is in the range that an administrator can choose for the portal, but the default port is in use here. The rule must match the configured port. Reference: <https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/management-center/device-config/100/management-center-device-config-10-0/identity-captive-portal.html>
- **C.** The captive portal listens on TCP 885 by default. An access control rule must allow traffic to the address and port of the device that hosts the portal. Reference: <https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/management-center/device-config/100/management-center-device-config-10-0/identity-captive-portal.html>
- **D.** This rule would allow LDAP from the clients to the directory. The browsers wait for the login page on the device, which uses TCP 885 by default. Reference: <https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/management-center/device-config/100/management-center-device-config-10-0/identity-captive-portal.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-710%204e5c5416%5D%20Browsers%20are%20redirected%20to%20the%20captive%20portal%20on%20a%20routed%20in&exam=300-710&question=4e5c5416>)

</details>

## <a id="q-ccc19594"></a>Question 5

*Domain: Configuration*

EVE in version 10 runs in Protect mode at level High and blocks legitimate clients rated High, while clients rated Very High in the same networks must stay blocked. Which change is needed?

- **A.** Disable logging in the Allow rules
- **B.** Switch the policy to Monitor mode
- **C.** Exempt the client source networks
- **D.** Change the block level to Very High

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Logging decides which connections appear in events and on the EVE dashboard. It does not change what EVE blocks. Reference: <https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/management-center/device-config/100/management-center-device-config-10-0/encrypted-traffic-eve.html>
- **B.** Monitor mode shows verdicts but does not block by threat confidence. EVE would no longer block the clients rated Very High. Reference: <https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/roadmap/management-center-new-features-by-release.html>
- **C.** An exception lifts the EVE block verdict for all matching connections. Clients rated Very High in the same networks would pass as well. Reference: <https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/management-center/device-config/100/management-center-device-config-10-0/encrypted-traffic-eve.html>
- **D.** At this level EVE blocks only connections in the highest band. Connections rated High pass EVE, while those rated Very High are still blocked. Reference: <https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/management-center/device-config/100/management-center-device-config-10-0/encrypted-traffic-eve.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-710%20ccc19594%5D%20EVE%20in%20version%2010%20runs%20in%20Protect%20mode%20at%20level%20High%20and%20blo&exam=300-710&question=ccc19594>)

</details>

## <a id="q-5752b07d"></a>Question 6

*Domain: Configuration*

In routed mode, a static identity NAT rule with the same source object on both sides has inside and outside selected as interfaces. Its packets leave through outside, although their active route uses DMZ. Which advanced option corrects this?

- **A.** Fallthrough to Interface PAT (Destination Interface)
- **B.** Perform Route Lookup for Destination Interface
- **C.** Translate DNS replies that match this rule
- **D.** Do not proxy ARP on Destination Interface

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** This option is for dynamic rules and uses the interface address as a backup when the other mapped addresses are allocated. Reference: <https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/management-center/device-config/100/management-center-device-config-10-0/network-policies-nat.html>
- **B.** The option is available because both interfaces are selected and the source object is the same on both sides. The active route then sets the egress interface, here DMZ. Reference: <https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/management-center/device-config/100/management-center-device-config-10-0/network-policies-nat.html>
- **C.** This option rewrites addresses in DNS replies and should not be configured for identity NAT. Reference: <https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/management-center/device-config/100/management-center-device-config-10-0/network-policies-nat.html>
- **D.** This option stops the ARP replies for the mapped addresses. It does not affect the egress interface. Reference: <https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/management-center/device-config/100/management-center-device-config-10-0/network-policies-nat.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-710%205752b07d%5D%20In%20routed%20mode%2C%20a%20static%20identity%20NAT%20rule%20with%20the%20same%20sou&exam=300-710&question=5752b07d>)

</details>

## <a id="q-e61f67c1"></a>Question 7

*Domain: Management and Troubleshooting*

A management center has a new reachable IP address but cannot contact a device behind PAT, which was added with only a NAT ID and still uses the old address. How is the connection restored without resetting the device?

- **A.** Edit the manager address at the CLI of the device
- **B.** Edit the host address of the device in the management center
- **C.** Wait until the device finds the new address of the management center
- **D.** Delete the manager at the CLI of the device and register it again

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** The device has to start the connection, so it needs the new address. "configure manager edit" with the identifier, "hostname" and the new IP address updates the manager entry. Reference: <https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/management-center/device-config/100/management-center-device-config-10-0/interfaces-settings-device.html>
- **B.** The device is behind PAT, so there is no reachable device address that could be entered in the management center. Reference: <https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/management-center/device-config/100/management-center-device-config-10-0/interfaces-settings-device.html>
- **C.** The device keeps trying the old IP address in its manager entry until this entry is updated at its CLI. Reference: <https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/management-center/device-config/100/management-center-device-config-10-0/interfaces-settings-device.html>
- **D.** "configure manager delete" resets the threat defense configuration to the factory default. A change of the manager entry is enough. Reference: <https://www.cisco.com/c/en/us/td/docs/security/firepower/command_ref/b_Command_Reference_for_Firepower_Threat_Defense/c_3.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-710%20e61f67c1%5D%20A%20management%20center%20has%20a%20new%20reachable%20IP%20address%20but%20canno&exam=300-710&question=e61f67c1>)

</details>

## <a id="q-b2a10dce"></a>Question 8

*Domain: Management and Troubleshooting*

One test connection must show at the FTD CLI both the detailed evaluation of the access control rules and the verdict for each packet sent to Snort. How can this be done with a single command run?

- **A.** Run system support trace and answer y to the prompt for firewall-engine-debug
- **B.** Run capture-traffic on the data interfaces and add the option for verbose output
- **C.** Run system support trace and answer n to the prompt for firewall-engine-debug as well
- **D.** Run system support firewall-engine-debug and set a filter for the client

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** The trace reports the verdicts for the packets that are sent to Snort, and the enabled firewall engine debug adds the evaluation of the access control rules. Reference: <https://www.cisco.com/c/en/us/support/docs/security/firepower-ngfw/212321-clarify-the-firepower-threat-defense-acc.html>
- **B.** This tool shows the packets that reach Snort. It shows neither the rule evaluation nor the verdict. Reference: <https://www.cisco.com/c/en/us/support/docs/security/firepower-ngfw/212321-clarify-the-firepower-threat-defense-acc.html>
- **C.** The trace alone shows the verdict, but it leaves out the detailed evaluation of the rules that firewall engine debug adds. Reference: <https://www.cisco.com/c/en/us/support/docs/security/firepower-ngfw/212321-clarify-the-firepower-threat-defense-acc.html>
- **D.** This debug shows why an access control rule is matched or missed. The verdict for each packet comes from the trace. Reference: <https://www.cisco.com/c/en/us/support/docs/security/firepower-ngfw/214577-firepower-data-path-troubleshooting-phas.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-710%20b2a10dce%5D%20One%20test%20connection%20must%20show%20at%20the%20FTD%20CLI%20both%20the%20detail&exam=300-710&question=b2a10dce>)

</details>

## <a id="q-d56ab0b2"></a>Question 9

*Domain: Management and Troubleshooting*

Both the beginning and the end of the connections that match an Allow rule are logged, and an analyst wants to evaluate the applications in use. Which events are the reliable source?

- **A.** The beginning-of-connection events for this traffic
- **B.** The end-of-connection events for this traffic
- **C.** The intrusion events for this traffic
- **D.** The security-related events for this traffic

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** These events hold only what the first packets reveal. They are not guaranteed to contain the application. Reference: <https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/management-center/admin/100/management-center-admin-10-0/events-connection-secint.html>
- **B.** Application data is not guaranteed at the beginning. The end-of-connection event adds what the system learned during the session. Reference: <https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/management-center/admin/100/management-center-admin-10-0/events-connection-secint.html>
- **C.** This view covers only connections for which intrusion inspection logged an event. Connections without a logged intrusion event, for example because of a suppression, are missing. Reference: <https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/management-center/admin/100/management-center-admin-10-0/events-intrusion.html>, <https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/management-center/snort3/snort3-custom-policies/intrusion-policies/g_tuning_intrusion_policies_using_rules.html>
- **D.** These events are only a subset, such as Security Intelligence matches and some connections with intrusion or malware events. They do not cover all traffic of the rule. Reference: <https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/management-center/admin/100/management-center-admin-10-0/events-connection-secint.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-710%20d56ab0b2%5D%20Both%20the%20beginning%20and%20the%20end%20of%20the%20connections%20that%20match&exam=300-710&question=d56ab0b2>)

</details>

## <a id="q-52d2c52b"></a>Question 10

*Domain: Integration*

An inline device is holding a file for the pending cloud lookup of a Block Malware rule, and no other verdict or policy blocks it. What happens if the nonzero waiting time ends without a disposition?

- **A.** It is blocked once the time has elapsed
- **B.** It passes once the configured time has elapsed
- **C.** It is held until the AMP cloud answers
- **D.** It is added to the custom detection list

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** When the waiting time for this lookup ends without a disposition, the setting allows the file. The timeout itself is not a reason to block it. Reference: <https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/management-center/device-config/100/management-center-device-config-10-0/advanced-access-file.html>
- **B.** The device holds the file for this lookup only up to the configured time. If that time ends without a disposition, the transfer can complete. Reference: <https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/management-center/device-config/100/management-center-device-config-10-0/advanced-access-file.html>
- **C.** The device holds the last byte only up to the configured time and not without a limit. Reference: <https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/management-center/device-config/100/management-center-device-config-10-0/advanced-access-file.html>
- **D.** An administrator adds files to the custom detection list. A lookup that times out does not add an entry. Reference: <https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/management-center/device-config/100/management-center-device-config-10-0/advanced-access-file.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-710%2052d2c52b%5D%20An%20inline%20device%20is%20holding%20a%20file%20for%20the%20pending%20cloud%20loo&exam=300-710&question=52d2c52b>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Cisco. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← Cisco exams](../README.md) · [All exams](../../README.md)
