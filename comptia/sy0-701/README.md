[← CompTIA exams](../README.md) · [All exams](../../README.md)

# CompTIA SY0-701: Security+ — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [20 more free questions and the full practice exam](<https://nex-arc-learning.com/comptia/sy0-701>)

## <a id="q-72f79833"></a>Question 1 · ID 72f79833

*Domain: Security Program Management and Oversight*

An organization's compliance team discovers that 40% of employees have not completed their required annual security awareness training by the established deadline. Which action BEST addresses this compliance gap?

- **A.** Escalate to management and enforce mandatory completion with a firm deadline
- **B.** Remove the deadline entirely and allow employees to finish at their own pace
- **C.** Replace the structured training with a brief security awareness email to all staff
- **D.** Exempt the non-compliant employees and require training only for future new hires

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Escalating non-compliance to management and establishing a firm remediation deadline enforces the organization's training requirements and ensures the workforce receives mandatory security awareness education on schedule. Reference: <https://www.comptia.org/certifications/security>
- **B.** Removing deadlines eliminates accountability and enforcement mechanisms, undermining the compliance monitoring process and leaving the organization's mandatory training requirement effectively unenforceable. Reference: <https://csrc.nist.gov/pubs/sp/800/50/r1/final>
- **C.** Replacing structured, interactive training with an informal email notification fails to meet compliance requirements and significantly reduces the depth and effectiveness of security education. Reference: <https://csrc.nist.gov/pubs/sp/800/50/r1/final>
- **D.** Exempting non-compliant employees leaves 40% of the workforce untrained, directly violating established security awareness policy and significantly increasing the organization's human risk exposure. Reference: <https://www.comptia.org/certifications/security>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSY0-701%2072f79833%5D%20An%20organization's%20compliance%20team%20discovers%20that%2040%25%20of%20empl&exam=SY0-701&question=72f79833>)

</details>

## <a id="q-d77b0ed8"></a>Question 2 · ID d77b0ed8

*Domain: Security Program Management and Oversight*

Before starting a security audit, a consulting firm will access an organization's network diagrams, vulnerability reports, and proprietary source code. The organization must legally prevent the firm from sharing this sensitive information with unauthorized parties. Which agreement type BEST addresses this requirement?

- **A.** Memorandum of agreement (MOA)
- **B.** Master service agreement (MSA)
- **C.** Service level agreement (SLA)
- **D.** Non-disclosure agreement (NDA)

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** An MOA commits parties to specific actions and resource allocations for a joint collaboration, but its primary purpose is not to restrict the disclosure of sensitive or proprietary information. Reference: <https://csrc.nist.gov/glossary/term/memorandum_of_understanding_or_agreement>
- **B.** An MSA establishes overarching contractual terms for a long-term service relationship such as liability and dispute resolution provisions, but it does not specifically restrict the disclosure of confidential information. Reference: <https://csrc.nist.gov/glossary/term/master_services_agreement>
- **C.** An SLA specifies measurable performance metrics and associated penalties for service delivery between a provider and customer but does not contain provisions restricting disclosure of confidential information. Reference: <https://csrc.nist.gov/glossary/term/service_level_agreement>
- **D.** An NDA delineates specific information, materials, or knowledge that the signatories agree not to release or divulge to any other parties, directly protecting the confidential materials the consulting firm will access. Reference: <https://csrc.nist.gov/glossary/term/non_disclosure_agreement>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSY0-701%20d77b0ed8%5D%20Before%20starting%20a%20security%20audit%2C%20a%20consulting%20firm%20will%20acc&exam=SY0-701&question=d77b0ed8>)

</details>

## <a id="q-bc568ca2"></a>Question 3 · ID bc568ca2

*Domain: Threats, Vulnerabilities, and Mitigations*

A security analyst runs an offline boot-based antimalware scan on a suspected compromised workstation. The scan reveals several active processes and files that are not visible when examined through the live operating system's standard utilities. Which malware type BEST explains this discrepancy?

- **A.** Ransomware encrypting user files and demanding payment
- **B.** A rootkit intercepting OS calls to hide processes
- **C.** A logic bomb awaiting a specific condition to execute
- **D.** Spyware monitoring user activity to steal credentials

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Ransomware encrypts user data and displays ransom demands in plain view; it does not conceal its own processes or files from operating system utilities or task managers. Reference: <https://www.cisa.gov/stopransomware/ransomware-guide>
- **B.** Rootkits operate at the kernel or user level to intercept system calls and hide their processes, files, and registry entries from standard OS tools, which is why they are only revealed through trusted offline scanning environments. Reference: <https://csrc.nist.gov/glossary/term/rootkit>
- **C.** A logic bomb remains dormant until a predefined trigger condition is met and then executes a destructive payload; it does not actively hide running processes or files from operating system tools. Reference: <https://csrc.nist.gov/pubs/sp/800/83/r1/final>
- **D.** Spyware secretly collects user data for exfiltration but typically runs as a standard user-mode process; it does not intercept OS-level system calls to hide its own files and processes from utilities. Reference: <https://csrc.nist.gov/pubs/sp/800/83/r1/final>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSY0-701%20bc568ca2%5D%20A%20security%20analyst%20runs%20an%20offline%20boot-based%20antimalware%20sc&exam=SY0-701&question=bc568ca2>)

</details>

## <a id="q-b7ebd0b7"></a>Question 4 · ID b7ebd0b7

*Domain: Security Architecture*

A company deploys a public-facing web application in the DMZ behind a load balancer. The security team wants to centralize TLS certificate management and reduce cryptographic processing on backend servers. Which load balancer feature BEST accomplishes this?

- **A.** SSL/TLS offloading, which terminates encrypted sessions at the load balancer
- **B.** Round-robin scheduling, which distributes requests evenly across all backend servers
- **C.** TCP pass-through, which forwards encrypted traffic directly to each backend server
- **D.** Active health monitoring, which verifies backend server availability and responsiveness

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** SSL/TLS offloading decrypts incoming HTTPS traffic at the load balancer, centralizing certificate management in one location and removing the cryptographic processing burden from individual backend servers. Reference: <https://www.comptia.org/certifications/security> and <https://csrc.nist.gov/pubs/sp/800/52/r2/final>
- **B.** Round-robin is a traffic distribution algorithm that balances load among servers; it does not manage TLS certificates or address the cryptographic overhead on backend systems. Reference: <https://www.comptia.org/certifications/security>
- **C.** TCP pass-through relays encrypted traffic without decrypting it, which means each backend server must manage its own certificate and handle its own TLS processing — the opposite of centralized management. Reference: <https://www.comptia.org/certifications/security>
- **D.** Health monitoring checks whether backend servers are operational and removes failed targets from the pool; it does not perform TLS termination, certificate management, or cryptographic offloading. Reference: <https://www.comptia.org/certifications/security>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSY0-701%20b7ebd0b7%5D%20A%20company%20deploys%20a%20public-facing%20web%20application%20in%20the%20DMZ&exam=SY0-701&question=b7ebd0b7>)

</details>

## <a id="q-0c9d4cb1"></a>Question 5 · ID 0c9d4cb1

*Domain: Security Operations*

After an IDS alert fires for a suspected buffer overflow attempt against a web server, the incident response team needs to reconstruct the exact malicious payload delivered by the attacker. Which data source provides the level of detail required for this reconstruction?

- **A.** Packet capture (PCAP) containing the full session data
- **B.** IDS alert log entry with the matched signature identifier
- **C.** sFlow sampling data from the switch port facing the server
- **D.** NetFlow records for the session between attacker and server

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** PCAP files record complete packet headers and payloads for the captured session, allowing analysts to extract and replay the exact malicious input that was delivered to the web server. Reference: <https://csrc.nist.gov/pubs/sp/800/86/final>
- **B.** The IDS alert identifies which signature rule matched and the hosts involved but typically stores only a limited excerpt or no session payload, which is insufficient for complete exploit reconstruction. Reference: <https://csrc.nist.gov/pubs/sp/800/94/r1/ipd>
- **C.** sFlow captures only a statistical sample of packets passing through the switch port, so critical portions of the exploit payload are likely missing from the incomplete sampled data set. Reference: <https://www.comptia.org/certifications/security>
- **D.** NetFlow provides flow-level metadata including IP addresses, ports, byte counts, and timestamps but does not capture any packet payload content, so the exploit code cannot be recovered from it. Reference: <https://csrc.nist.gov/pubs/sp/800/86/final>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSY0-701%200c9d4cb1%5D%20After%20an%20IDS%20alert%20fires%20for%20a%20suspected%20buffer%20overflow%20att&exam=SY0-701&question=0c9d4cb1>)

</details>

## <a id="q-fdc4ffbd"></a>Question 6 · ID fdc4ffbd

*Domain: General Security Concepts*

During a TLS handshake, a client application queries an OCSP responder by providing a server certificate's serial number. The OCSP responder confirms that the issuing CA has revoked this certificate. Which status value does the OCSP responder include in its signed response?

- **A.** Unauthorized, indicating the requesting client does not have permission to query the OCSP responder service
- **B.** Good, indicating the certificate is not currently revoked and is considered valid by the issuing CA
- **C.** Revoked, indicating the certificate has been revoked before its scheduled expiration
- **D.** Unknown, indicating the responder has no information about the certificate's current status

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Unauthorized is an OCSP error response status code indicating the client cannot make the request, not a certificate revocation status value. The three definitive certificate status values defined in RFC 6960 are good, revoked, and unknown. Reference: <https://datatracker.ietf.org/doc/html/rfc6960>
- **B.** The 'good' status indicates the certificate has not been revoked. Returning 'good' for a certificate that has been confirmed as revoked would be a critical error in the revocation checking infrastructure, creating a security vulnerability. Reference: <https://datatracker.ietf.org/doc/html/rfc6960>
- **C.** Per RFC 6960, an OCSP responder returns one of three definitive certificate status values: good, revoked, or unknown. When the issuing CA confirms revocation, the responder returns 'revoked' to indicate the certificate should no longer be trusted by any relying party. Reference: <https://partners.comptia.org/docs/default-source/resources/comptia-security-sy0-701-exam-objectives-(5-0)> and <https://datatracker.ietf.org/doc/html/rfc6960>
- **D.** The 'unknown' status indicates the OCSP responder does not recognize the certificate, typically because it was not issued by a CA the responder serves. It is not the correct response when the CA has already confirmed the certificate's revocation. Reference: <https://datatracker.ietf.org/doc/html/rfc6960>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSY0-701%20fdc4ffbd%5D%20During%20a%20TLS%20handshake%2C%20a%20client%20application%20queries%20an%20OCSP&exam=SY0-701&question=fdc4ffbd>)

</details>

## <a id="q-838a3ede"></a>Question 7 · ID 838a3ede

*Domain: Security Operations*

A SOC team reports that the majority of alerts generated by the SIEM are false positives, causing analyst fatigue and delayed response to real incidents. Which approach BEST reduces false positives while maintaining effective threat detection?

- **A.** Disable all detection rules that have generated at least one false positive alert within the past month
- **B.** Tune detection rules by analyzing and excluding entities consistently classified as false positives
- **C.** Route all SIEM alerts to an automated email distribution list for scheduled weekly batch review by the security team
- **D.** Increase the severity level assigned to all rules so that only critical alerts are displayed to the analysts

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Disabling entire detection rules because they produced any false positive would remove valid threat detection coverage entirely, leaving the organization blind to the real attacks those rules were designed to identify. Reference: <https://www.comptia.org/certifications/security>
- **B.** Analyzing closed incidents classified as false positives to identify recurring benign entities and then excluding them from detection rules is the recommended SIEM tuning approach that reduces noise while preserving coverage of genuine threats. Reference: <https://www.comptia.org/certifications/security> and <https://csrc.nist.gov/pubs/sp/800/92/final>
- **C.** Routing alerts to a weekly email review introduces unacceptable delays in incident response, potentially allowing real threats to persist uninvestigated for days, which directly contradicts real-time security monitoring best practices. Reference: <https://www.comptia.org/certifications/security>
- **D.** Changing severity labels does not eliminate false positive alerts from the system — it merely hides lower-severity alerts that could represent genuine threats, increasing the risk of missed detections across the environment. Reference: <https://csrc.nist.gov/pubs/sp/800/92/final>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSY0-701%20838a3ede%5D%20A%20SOC%20team%20reports%20that%20the%20majority%20of%20alerts%20generated%20by%20&exam=SY0-701&question=838a3ede>)

</details>

## <a id="q-f899506f"></a>Question 8 · ID f899506f

*Domain: Security Operations*

A security analyst uses EDR to detect suspicious PowerShell execution on a workstation. The analyst suspects the attacker also compromised cloud email accounts and accessed SaaS applications with stolen credentials. Which solution extends the investigation BEYOND endpoint telemetry to correlate these data sources?

- **A.** Extended detection and response (XDR)
- **B.** Network-based vulnerability scanner
- **C.** Host-based intrusion detection system (HIDS)
- **D.** Standalone data loss prevention (DLP) solution

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** XDR extends visibility beyond endpoints by correlating signals from endpoints, email, identity systems, cloud applications, and network layers into a unified view, enabling security teams to trace attack chains that span multiple domains. Reference: <https://www.comptia.org/certifications/security> and <https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final>
- **B.** A vulnerability scanner identifies missing patches and misconfigurations across network hosts but does not provide real-time behavioral detection or cross-domain correlation of active attack activity across email, identity, and cloud layers. Reference: <https://csrc.nist.gov/pubs/sp/800/115/final>
- **C.** A HIDS monitors activity on a single host for suspicious file changes and behavior. Like EDR, it is limited to the endpoint layer and cannot correlate email, identity, or cloud application telemetry across multiple security domains. Reference: <https://csrc.nist.gov/pubs/sp/800/94/final>
- **D.** DLP solutions monitor and prevent unauthorized data transfers based on content classification policies but are not designed to detect multi-domain attack chains or correlate behavioral indicators across endpoints, email, and identity systems. Reference: <https://www.comptia.org/certifications/security>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSY0-701%20f899506f%5D%20A%20security%20analyst%20uses%20EDR%20to%20detect%20suspicious%20PowerShell%20&exam=SY0-701&question=f899506f>)

</details>

## <a id="q-754a4ccb"></a>Question 9 · ID 754a4ccb

*Domain: Security Architecture*

A company replaces its on-premises email servers with a SaaS-based email platform. Under the cloud shared responsibility model, which security responsibility STILL belongs to the customer after this migration?

- **A.** Maintaining the physical security of the data center facilities hosting the email service
- **B.** Managing user accounts, access policies, and data protection within the service
- **C.** Patching the underlying operating system and middleware software hosting the SaaS application
- **D.** Configuring and managing the network infrastructure firewalls protecting the email platform

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Physical security of data centers is always the cloud provider's responsibility across all cloud service models — IaaS, PaaS, and SaaS. Customers never manage physical security of the provider's facilities. Reference: <https://learn.microsoft.com/en-us/azure/security/fundamentals/shared-responsibility>
- **B.** In SaaS, the provider manages the entire application and infrastructure stack, but the customer always retains responsibility for user accounts, access controls, data governance, and endpoint protection regardless of service model. Reference: <https://learn.microsoft.com/en-us/azure/security/fundamentals/shared-responsibility>
- **C.** In SaaS, the cloud provider manages and patches the entire stack including the operating system and middleware. Customers have no access to or responsibility for any infrastructure components underlying a SaaS application. Reference: <https://aws.amazon.com/compliance/shared-responsibility-model/>
- **D.** In SaaS, the provider manages all network infrastructure including firewalls protecting the platform. The customer does not configure or manage network-level security controls for the SaaS infrastructure. Reference: <https://learn.microsoft.com/en-us/azure/security/fundamentals/shared-responsibility>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSY0-701%20754a4ccb%5D%20A%20company%20replaces%20its%20on-premises%20email%20servers%20with%20a%20SaaS&exam=SY0-701&question=754a4ccb>)

</details>

## <a id="q-1fa721a4"></a>Question 10 · ID 1fa721a4

*Domain: Threats, Vulnerabilities, and Mitigations*

During a phishing investigation, a security analyst examines a suspicious email that appears to come from the company CEO. The message header reveals it originated from an unauthorized external server. Which characteristic of email communication MOST enables this type of sender impersonation?

- **A.** POP3 retrieves email from the server without performing any validation of sender certificates
- **B.** IMAP stores received email messages in plaintext on the destination mail server
- **C.** MMS transmits multimedia content through carrier gateways without applying encryption by default
- **D.** SMTP does not natively verify sender identity in the From field

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** POP3 is a mail retrieval protocol that transfers messages from the server to a local client device; it does not influence how sender identity is presented or verified during message transmission. Reference: <https://csrc.nist.gov/glossary/term/phishing>
- **B.** IMAP manages how clients access and organize email already delivered to a mailbox; its message storage mechanism does not enable attackers to forge sender information in outbound messages. Reference: <https://www.comptia.org/certifications/security>
- **C.** MMS is a mobile messaging standard for sending multimedia content between devices; it is entirely unrelated to email sender identity verification or email header forgery techniques. Reference: <https://www.comptia.org/certifications/security>
- **D.** SMTP was designed to relay messages without built-in sender authentication, allowing attackers to forge the From header and impersonate any sender in email spoofing attacks. Reference: <https://learn.microsoft.com/en-us/defender-office-365/email-authentication-about>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSY0-701%201fa721a4%5D%20During%20a%20phishing%20investigation%2C%20a%20security%20analyst%20examines&exam=SY0-701&question=1fa721a4>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by CompTIA. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← CompTIA exams](../README.md) · [All exams](../../README.md)
