[← Cisco exams](../README.md) · [All exams](../../README.md)

# Cisco 200-201: CCNA Cybersecurity — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [10 more free questions and the full practice exam](<https://nex-arc-learning.com/cisco/200-201>)

## <a id="q-7888d744"></a>Question 1 · ID 7888d744

*Domain: Security Policies and Procedures*

Following a confirmed data exfiltration incident, the SOC lead conducts a lessons-learned meeting per NIST SP 800-61 and identifies that Cisco Stealthwatch missed early indicators because the affected database server was not classified correctly. Which post-incident action best feeds this lesson back into the detection capability?

- **A.** Disable the affected host group temporarily to prevent further false negatives during baseline learning
- **B.** Export all historical flow data to an offline archive and remove it from the Flow Collector
- **C.** Increase the global alarm severity threshold so previously missed flows generate critical alarms
- **D.** Update the host group classification and rebuild the behavioral baseline for the database server

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Disabling a host group stops monitoring of those assets and creates a visibility gap rather than improving detection. The post-incident phase requires improved detection coverage, not removal of monitoring on critical assets. Reference: <https://csrc.nist.gov/pubs/sp/800/61/r2/final>
- **B.** Archiving and removing flow data reduces the historical context Stealthwatch uses to model behavior and conflicts with the NIST SP 800-61 requirement to retain evidence and refine detection. Reference: <https://csrc.nist.gov/pubs/sp/800/61/r2/final>
- **C.** Raising the global severity threshold suppresses lower-severity alarms instead of surfacing them and does not address the underlying classification problem that caused the missed detection. Reference: <https://www.cisco.com/c/en/us/products/security/stealthwatch/index.html>
- **D.** Reclassifying the asset into the correct Stealthwatch host group ensures the Flow Collector applies the appropriate policy and Core Events for that role, and rebuilding the baseline lets Secure Network Analytics learn the expected traffic profile so future deviations trigger alarms. This directly implements the NIST SP 800-61 post-incident recommendation to improve detection based on lessons learned. Reference: <https://www.cisco.com/c/en/us/support/security/stealthwatch/products-installation-and-configuration-guides-list.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B200-201%207888d744%5D%20Following%20a%20confirmed%20data%20exfiltration%20incident%2C%20the%20SOC%20le&exam=200-201&question=7888d744>)

</details>

## <a id="q-a4c271a9"></a>Question 2 · ID a4c271a9

*Domain: Host-Based Analysis*

A SOC integrates Cisco Secure Network Analytics (SNA) alarms with a SIEM that already collects Windows Event Logs and Linux auditd records. Which native SNA mechanism is used to forward alarms to the SIEM for correlation with the host artifacts?

- **A.** An auditd plugin on the Flow Collector that streams /var/log/audit/audit.log to the SIEM
- **B.** A Response Management action on the SMC that sends a syslog message in CEF format to the SIEM collector
- **C.** NetFlow v9 templates exported directly from the SMC to the SIEM ingestion port
- **D.** Windows Event Forwarding (WEF) configured on the Flow Collector to push events to the SIEM

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** auditd is a Linux host audit daemon used on monitored endpoints; SNA does not expose its internal appliance audit log as a SIEM data source for alarm forwarding, which is performed via Response Management syslog actions instead. Reference: <https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/8/html/security_hardening/auditing-the-system_security-hardening>
- **B.** Cisco Secure Network Analytics forwards alarms to a SIEM by configuring an Action under Configuration &gt; Response Management on the SMC (Manager) that emits a syslog message, commonly using a CEF-formatted custom string that the SIEM parses for correlation with host logs. Reference: <https://www.cisco.com/c/en/us/td/docs/security/stealthwatch/management_console/smc_users_guide/SW_7_0_0_SMC_Users_Guide_DV_1_0.html>
- **C.** The SMC consumes flow telemetry; it does not export NetFlow to downstream collectors. Raw NetFlow originates from exporters such as routers, switches, or Flow Sensors and is sent to the Flow Collector, not from the SMC to the SIEM.
- **D.** Windows Event Forwarding is a Microsoft host-based mechanism that subscribes to Windows Event Logs from other Windows endpoints; it is not a feature of Cisco Secure Network Analytics appliances, which run on a Linux-based image. Reference: <https://learn.microsoft.com/en-us/windows/security/threat-protection/use-windows-event-forwarding-to-assist-in-intrusion-detection>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B200-201%20a4c271a9%5D%20A%20SOC%20integrates%20Cisco%20Secure%20Network%20Analytics%20(SNA)%20alarms&exam=200-201&question=a4c271a9>)

</details>

## <a id="q-d3fcfa57"></a>Question 3 · ID d3fcfa57

*Domain: Security Concepts*

During post-incident review, a SOC analyst discovers that a confirmed ransomware payload traversed a Cisco FTD device protected by an intrusion policy, but no intrusion event was generated in Firepower Management Center for the malicious traffic. How should this gap be classified?

- **A.** True positive
- **B.** False negative
- **C.** False positive
- **D.** Indicator of attack

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** A true positive requires that a detection rule correctly fire on actual malicious activity. Because no intrusion event was generated, no detection occurred, so this cannot be a true positive.
- **B.** A false negative occurs when malicious traffic passes through a detection system without triggering an alert or event. The ransomware traversing FTD without generating an intrusion event in FMC is a classic false negative, indicating a signature gap or misconfigured intrusion policy. Reference: <https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/management-center/device-config/740/management-center-device-config-74/intrusion-policies-overview.html>
- **C.** A false positive is a benign event incorrectly flagged as malicious. In this scenario, actual malicious traffic was missed entirely, which is the opposite of a false positive. Reference: <https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/management-center/device-config/740/management-center-device-config-74/intrusion-tuning-rules.html>
- **D.** An indicator of attack describes observed adversary tactics or behavior in progress. The scenario is about a detection failure category, not about characterizing the type of evidence observed. Reference: <https://www.cisco.com/c/en/us/products/security/what-is-threat-intelligence.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B200-201%20d3fcfa57%5D%20During%20post-incident%20review%2C%20a%20SOC%20analyst%20discovers%20that%20a%20&exam=200-201&question=d3fcfa57>)

</details>

## <a id="q-95670ca4"></a>Question 4 · ID 95670ca4

*Domain: Network Intrusion Analysis*

In Cisco Secure Network Analytics (Stealthwatch), an internal host generates a 'Suspect Data Loss' alarm after transferring 4.2 GB to an external IP over 6 hours via HTTPS, far exceeding its 24-hour rolling baseline of 80 MB. Which conclusion best classifies this event as impactful versus no-impact?

- **A.** No-impact event because the Suspect Data Loss alarm only triggers on internal-to-internal flows
- **B.** No-impact event because Stealthwatch only inspects packet payloads and HTTPS encryption prevents any conclusion
- **C.** Impactful event only if the destination IP appears in the Stealthwatch Labs Intelligence Center (SLIC) feed
- **D.** Impactful event because the flow telemetry shows a confirmed deviation from the host's behavioral baseline consistent with exfiltration

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** The Suspect Data Loss alarm specifically tracks outbound transfers from inside hosts to external destinations, not internal-to-internal flows, which would generate different behavioral alarms.
- **B.** Stealthwatch is a flow-based analytics platform that does not require payload decryption; it derives detections from NetFlow/IPFIX metadata such as byte counts and flow duration, so HTTPS does not nullify the alarm. Reference: <https://www.cisco.com/c/en/us/products/security/stealthwatch/index.html>
- **C.** While SLIC threat intelligence enrichment increases confidence, the alarm itself is generated from baseline deviation and is considered impactful regardless of SLIC correlation; SLIC matching is corroborative, not required. Reference: <https://www.cisco.com/c/en/us/products/security/stealthwatch/index.html>
- **D.** The Suspect Data Loss alarm fires when outbound bytes from a host significantly exceed its established baseline, providing flow-based evidence of probable exfiltration that warrants investigation as a high-impact event. Reference: <https://www.cisco.com/c/en/us/support/security/stealthwatch/products-installation-and-configuration-guides-list.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B200-201%2095670ca4%5D%20In%20Cisco%20Secure%20Network%20Analytics%20(Stealthwatch)%2C%20an%20interna&exam=200-201&question=95670ca4>)

</details>

## <a id="q-21b9812d"></a>Question 5 · ID 21b9812d

*Domain: Security Monitoring*

A SOC analyst inspects an X.509 certificate in Wireshark and needs to identify the Certificate Authority that issued the server certificate. Which certificate field provides this information?

- **A.** Authority Key Identifier
- **B.** Serial Number
- **C.** Issuer
- **D.** Subject

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** The Authority Key Identifier extension provides a hash of the issuing CA's public key to assist in chain building, but it does not contain the CA's name. The Issuer DN is the human-readable identification. Reference: <https://datatracker.ietf.org/doc/html/rfc5280#section-4.2.1.1>
- **B.** The Serial Number is a unique integer assigned by the issuing CA to distinguish the certificate from others it has issued, but it does not name the CA itself. Reference: <https://datatracker.ietf.org/doc/html/rfc5280#section-4.1.2.2>
- **C.** The Issuer field contains the Distinguished Name of the Certificate Authority that signed and issued the certificate. It is used to build the trust chain by matching against the Subject of the issuing CA certificate. Reference: <https://datatracker.ietf.org/doc/html/rfc5280#section-4.1.2.4>
- **D.** The Subject field identifies the entity the certificate was issued to (such as the server hostname or organization), not the CA that issued it. Reference: <https://datatracker.ietf.org/doc/html/rfc5280#section-4.1.2.6>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B200-201%2021b9812d%5D%20A%20SOC%20analyst%20inspects%20an%20X.509%20certificate%20in%20Wireshark%20and&exam=200-201&question=21b9812d>)

</details>

## <a id="q-00c8c9aa"></a>Question 6 · ID 00c8c9aa

*Domain: Security Monitoring*

An analyst must investigate suspected malware command-and-control communications occurring over HTTPS. Which approach does Cisco Encrypted Traffic Analytics use to identify the malicious sessions?

- **A.** Acts as a TLS man-in-the-middle proxy and decrypts each session for inspection
- **B.** Blocks all outbound HTTPS sessions until each destination is manually whitelisted
- **C.** Analyzes flow metadata and cryptographic packet characteristics without decrypting the payload
- **D.** Requires the web server's private key to decrypt and re-encrypt each TLS flow

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Inline TLS decryption is performed by SSL/TLS proxies and middleboxes, not by ETA. The ETA solution was specifically designed to deliver detection without breaking end-to-end encryption.
- **B.** ETA is a detection and analytics technology, not an enforcement allowlist. Blocking all HTTPS would break normal business traffic and is not how ETA operates. Reference: <https://www.cisco.com/c/en/us/solutions/enterprise-networks/enterprise-network-security/eta.html>
- **C.** Cisco ETA detects threats in encrypted traffic by inspecting metadata exposed during the TLS handshake and observing packet timing and length patterns produced by the flow. This avoids the privacy, performance, and key-management problems of inline decryption while still enabling high-fidelity malware detection. Reference: <https://www.cisco.com/c/en/us/solutions/enterprise-networks/enterprise-network-security/eta.html>
- **D.** Passive key-based decryption requires the server private key and only works with RSA key exchange, not modern PFS ciphers. ETA does not consume private keys; it operates on observable metadata. Reference: <https://www.cisco.com/c/en/us/td/docs/security/stealthwatch/eta/SW_7_0_0_Encrypted_Traffic_Analytics_DV_3_0.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B200-201%2000c8c9aa%5D%20An%20analyst%20must%20investigate%20suspected%20malware%20command-and-co&exam=200-201&question=00c8c9aa>)

</details>

## <a id="q-28be6894"></a>Question 7 · ID 28be6894

*Domain: Host-Based Analysis*

A SOC analyst opens the Device Trajectory view in Cisco Secure Endpoint for an infected workstation. Which information does this view primarily provide to support host-based investigation?

- **A.** A list of every endpoint in the organization that has ever executed the same SHA-256 hash as the infected workstation
- **B.** A static inventory of installed applications, OS patches, and registry keys present on the workstation
- **C.** A NetFlow export of all bidirectional sessions to and from the host within the last 24 hours
- **D.** A chronological timeline of file, process, and network activity observed by the connector on that specific endpoint

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Tracking a single file's spread across multiple endpoints is the function of File Trajectory, not Device Trajectory, which is scoped to one host.
- **B.** Device Trajectory presents activity events over time, not a static configuration inventory; software inventory is a separate Secure Endpoint capability. Reference: <https://docs.amp.cisco.com/en/SecureEndpoint/Secure%20Endpoint%20User%20Guide.pdf>
- **C.** Flow-level visibility from network telemetry is provided by Cisco Secure Network Analytics, not by the Secure Endpoint Device Trajectory view, which is sourced from connector telemetry. Reference: <https://www.cisco.com/c/en/us/products/security/stealthwatch/index.html>
- **D.** Device Trajectory shows the sequence of file creations, executions, parent/child process relationships, and network connections recorded by the Secure Endpoint connector, allowing analysts to reconstruct exactly what happened on the host and when. Reference: <https://docs.amp.cisco.com/en/SecureEndpoint/Secure%20Endpoint%20User%20Guide.pdf>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B200-201%2028be6894%5D%20A%20SOC%20analyst%20opens%20the%20Device%20Trajectory%20view%20in%20Cisco%20Secu&exam=200-201&question=28be6894>)

</details>

## <a id="q-1a88c10a"></a>Question 8 · ID 1a88c10a

*Domain: Security Concepts*

A network team connects a Firepower Threat Defense sensor to a switch SPAN port to analyze traffic without affecting forwarding. Which deployment characteristic best describes this setup?

- **A.** Routed firewall deployment performing stateful NAT translation
- **B.** Passive IDS deployment that can alert but not block
- **C.** Inline IPS deployment with fail-open hardware bypass
- **D.** Inline tap mode that drops matched packets after copying them

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** A SPAN feed carries mirrored frames only and cannot be used for routing or NAT; the sensor is not in the forwarding path and does not perform Layer 3 rewriting. Reference: <https://www.cisco.com/c/en/us/td/docs/security/firepower/70/configuration/guide/fpmc-config-guide-v70/interface_overview_for_firepower_threat_defense.html>
- **B.** A SPAN or tap feed delivers only copies of packets to the sensor, so Firepower operates as an IDS that generates intrusion events for analysis in FMC but cannot drop, modify, or reset the original flows. Reference: <https://www.cisco.com/c/en/us/td/docs/security/firepower/70/configuration/guide/fpmc-config-guide-v70/ips_device_deployments_and_configuration.html>
- **C.** An inline IPS sits in the data path on a bridged interface pair, optionally using fail-to-wire NICs; a SPAN-fed sensor never sees production packets directly, so it is not an inline deployment. Reference: <https://www.cisco.com/c/en/us/td/docs/security/firepower/70/configuration/guide/fpmc-config-guide-v70/ips_device_deployments_and_configuration.html>
- **D.** Inline tap mode places the sensor in the path and inspects a copy of the traffic, but it explicitly does not drop packets; production traffic is forwarded untouched while the original copy is analyzed. Reference: <https://www.cisco.com/c/en/us/td/docs/security/firepower/70/configuration/guide/fpmc-config-guide-v70/ips_device_deployments_and_configuration.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B200-201%201a88c10a%5D%20A%20network%20team%20connects%20a%20Firepower%20Threat%20Defense%20sensor%20to&exam=200-201&question=1a88c10a>)

</details>

## <a id="q-c260837e"></a>Question 9 · ID c260837e

*Domain: Network Intrusion Analysis*

Which Snort rule header correctly alerts on inbound TCP traffic from any external host to a web server farm on port 443?

- **A.** alert tcp <span>$</span>HOME\_NET 443 -&gt; <span>$</span>EXTERNAL\_NET any
- **B.** alert tcp <span>$</span>EXTERNAL\_NET any -&gt; <span>$</span>HOME\_NET 443
- **C.** alert tcp <span>$</span>EXTERNAL\_NET 443 &lt;- <span>$</span>HOME\_NET any
- **D.** log udp <span>$</span>EXTERNAL\_NET any &lt;&gt; <span>$</span>HOME\_NET 443

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** This header reverses source and destination, alerting on outbound traffic originating from the internal web server's port 443 to any external port, which would match server response traffic rather than inbound connections. Reference: <https://docs.snort.org/rules/headers/>
- **B.** This header uses the correct action (alert), protocol (tcp), variables (<span>$</span>EXTERNAL\_NET as source and <span>$</span>HOME\_NET as destination), the unidirectional operator (-&gt;), and specifies the destination port 443 for HTTPS traffic, matching only inbound connections to internal web servers. Reference: <https://docs.snort.org/rules/headers/>
- **C.** Snort does not support a left-pointing direction operator (&lt;-); only -&gt; and &lt;&gt; are valid. Additionally, the source port and destination layout are reversed for the stated objective. Reference: <https://docs.snort.org/rules/headers/>
- **D.** This rule uses the wrong protocol (udp instead of tcp), the wrong action (log instead of alert), and the bidirectional operator (&lt;&gt;), making it unsuitable for alerting on inbound TCP web traffic. Reference: <https://docs.snort.org/rules/headers/>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B200-201%20c260837e%5D%20Which%20Snort%20rule%20header%20correctly%20alerts%20on%20inbound%20TCP%20traf&exam=200-201&question=c260837e>)

</details>

## <a id="q-b11b3d9e"></a>Question 10 · ID b11b3d9e

*Domain: Security Monitoring*

An analyst is hunting for reflected XSS attempts using Cisco Secure Network Analytics (Stealthwatch). Which characteristic of NetFlow telemetry limits direct detection of the XSS payload?

- **A.** NetFlow records flow metadata and does not contain HTTP URI or payload content
- **B.** NetFlow records are encrypted end-to-end, preventing the Flow Collector from analyzing URI fields
- **C.** NetFlow only exports records for sessions terminated by a TCP RST, so short web requests are dropped
- **D.** NetFlow strips the source IP from external clients before export to the Flow Collector

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** NetFlow exports key/value flow records (IP addresses, ports, protocol, byte and packet counts, timestamps) and does not include application payload such as HTTP request URIs where reflected XSS strings appear, so payload-based XSS detection requires a complementary application-layer source. Reference: <https://www.cisco.com/c/en/us/products/security/stealthwatch/index.html>
- **B.** NetFlow/IPFIX exports are not end-to-end encrypted to obscure URIs from the Flow Collector; the URI is simply not part of the standard flow record format. Reference: <https://www.rfc-editor.org/rfc/rfc7011>
- **C.** NetFlow exports records based on inactive/active flow timeouts and cache eviction, not exclusively on RST termination, so short HTTP transactions are still recorded. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/fnetflow/configuration/15-mt/fnf-15-mt-book.html>
- **D.** NetFlow preserves the 5-tuple including source IP; this preservation is the basis for host-based investigation and policy enforcement in Secure Network Analytics. Reference: <https://www.cisco.com/c/en/us/products/collateral/security/stealthwatch/at-a-glance-c45-739398.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B200-201%20b11b3d9e%5D%20An%20analyst%20is%20hunting%20for%20reflected%20XSS%20attempts%20using%20Cisco&exam=200-201&question=b11b3d9e>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Cisco. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← Cisco exams](../README.md) · [All exams](../../README.md)
