[← CompTIA exams](../README.md) · [All exams](../../README.md)

# CompTIA SY0-701: Security+ — Free Practice Questions

10 sample questions from our full practice exam, with answers and explanations. [20 more free questions and the full practice exam](<https://nex-arc-learning.com/comptia/sy0-701>)

## <a id="q-3448d8c2"></a>Question 1

*Domain: Threats, Vulnerabilities, and Mitigations*

On the same day, ransomware hits a dozen unrelated small businesses. Each uses the same IT provider, which administers their systems remotely through a shared management platform. Which of the following was most likely the initial access vector?

- **A.** Watering hole website
- **B.** Malicious email attachment
- **C.** Managed service provider
- **D.** Infected USB drive

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** A watering hole attack delivers exploits through a website frequented by the intended targets during normal browsing. The scenario shows no shared browsing exposure across the victims; their common factor is the provider's privileged management access. Reference: <https://attack.mitre.org/techniques/T1189/>
- **B.** A spearphishing attachment is a malicious file delivered by email, which usually relies on a user opening it. There is no evidence of a shared email lure across the victims, while all of them share one provider with privileged remote access. Reference: <https://attack.mitre.org/techniques/T1566/001/>
- **C.** MSPs usually require trusted network connectivity and privileged access to customer systems, and CISA warns that threat actors can use a vulnerable MSP as an initial access vector to multiple victim networks, enabling follow-on ransomware across the MSP's customer base. Simultaneous ransomware at unrelated clients of one provider fits that pattern. Reference: <https://www.cisa.gov/news-events/cybersecurity-advisories/aa22-131a>
- **D.** An infected removable device can carry malware onto a system when it is connected to that system. The scenario shows no shared removable-media exposure across the victims; what they have in common is the provider's management relationship. References: <https://attack.mitre.org/techniques/T1091/> and <https://www.cisa.gov/news-events/cybersecurity-advisories/aa22-131a>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSY0-701%203448d8c2%5D%20On%20the%20same%20day%2C%20ransomware%20hits%20a%20dozen%20unrelated%20small%20bus&exam=SY0-701&question=3448d8c2>)

</details>

## <a id="q-1b4d2246"></a>Question 2

*Domain: Threats, Vulnerabilities, and Mitigations*

A company lets employees reach corporate email from personal phones enrolled in its management platform. A compliance check reports that one enrolled phone has been rooted. Which of the following should the security team do?

- **A.** Block its enterprise access
- **B.** Enable remote location tracking
- **C.** Require a longer device passcode
- **D.** Push an always-on VPN profile

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Rooting bypasses the device's built-in security restrictions, leaving it untrusted. NIST lists limiting or preventing access to enterprise services based on whether a device has been rooted or jailbroken as an EMM policy option. Reference: <https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-124r2.pdf>
- **B.** Location tracking reports where a device is and raises privacy concerns for personally owned devices. Knowing the phone's location does not address its bypassed security restrictions. Reference: <https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-124r2.pdf>
- **C.** A stronger passcode protects the lock screen against brute-force guessing. The device's security restrictions stay bypassed, so it remains untrusted. Reference: <https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-124r2.pdf>
- **D.** A VPN encrypts communications between the device and the organization. It protects traffic in transit but does not make a rooted device trustworthy. Reference: <https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-124r2.pdf>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSY0-701%201b4d2246%5D%20A%20company%20lets%20employees%20reach%20corporate%20email%20from%20personal&exam=SY0-701&question=1b4d2246>)

</details>

## <a id="q-138d5c5c"></a>Question 3

*Domain: Threats, Vulnerabilities, and Mitigations*

An intruder changed the cooling setpoints in a server room, and servers failed hours later. The manager wants temperature and humidity held within protected, approved limits that local setpoint changes cannot override. Which of the following should the manager implement?

- **A.** Protected power equipment and power cabling
- **B.** Emergency power shutoff
- **C.** Master water shutoff valves
- **D.** Automatic controls with locked limits

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** PE-9 protects power equipment and power cabling from damage and destruction. That keeps power flowing but does not counter temperature or humidity changes in the room. Reference: <https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-53r5.pdf>
- **B.** PE-10 provides the capability to shut off power in emergency situations. Cutting power does not keep temperature or humidity within acceptable levels. Reference: <https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-53r5.pdf>
- **C.** PE-15 uses master shutoff or isolation valves to protect systems from water leakage. Valves do not detect or correct rising temperature or humidity. Reference: <https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-53r5.pdf>
- **D.** PE-14 requires maintaining and monitoring the conditions an organization selects, here temperature and humidity, at defined acceptable levels, and PE-14(1) employs automatic environmental controls to prevent harmful fluctuations. Locking the approved limits so only authorized staff can change them applies CM-5 access restrictions for changes, so a local setpoint change cannot defeat the regulation. Reference: <https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-53r5.pdf>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSY0-701%20138d5c5c%5D%20An%20intruder%20changed%20the%20cooling%20setpoints%20in%20a%20server%20room%2C%20&exam=SY0-701&question=138d5c5c>)

</details>

## <a id="q-ee6e8369"></a>Question 4

*Domain: Threats, Vulnerabilities, and Mitigations*

A company's signature-based antivirus is fully up to date. Threat intelligence warns that an adversary targeting the company builds custom malware for each victim. Which of the following should the security team add to its endpoints?

- **A.** Full disk encryption
- **B.** Endpoint detection and response
- **C.** Application deny listing
- **D.** Faster signature update cycles

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Disk encryption addresses data theft or exposure from lost, stolen or improperly decommissioned devices. It provides no malware monitoring, detection or response on the endpoint. Reference: <https://learn.microsoft.com/en-us/windows/security/operating-system-security/data-protection/bitlocker/>
- **B.** NIST notes that antivirus detects malware mainly by characteristics of known instances and is not so effective against highly customized malware. EDR adds near real-time, actionable attack detections and response actions that analysts use to remediate threats. References: <https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-83r1.pdf> and <https://learn.microsoft.com/en-us/defender-endpoint/overview-endpoint-detection-response>
- **C.** A deny list blocks only entities already determined to be associated with malicious activity and permits everything else. Custom malware that is not yet on the list would be allowed to run. Reference: <https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-167.pdf>
- **D.** Antivirus detects malware mainly by characteristics of known instances, so it is not so effective against highly customized, tailored malware. Delivering known signatures faster does not reliably cover custom samples whose characteristics those signatures miss. Reference: <https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-83r1.pdf>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSY0-701%20ee6e8369%5D%20A%20company's%20signature-based%20antivirus%20is%20fully%20up%20to%20date.%20T&exam=SY0-701&question=ee6e8369>)

</details>

## <a id="q-ca03ed80"></a>Question 5

*Domain: Security Architecture*

A development team enforces authentication and access control for all microservices only at an API gateway. The services remain reachable on the internal network. Which of the following controls should be added to address the remaining risk?

- **A.** Gateway load balancing
- **B.** Gateway circuit breakers
- **C.** Gateway rate-limiting rules
- **D.** Mutual authentication

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Load balancing, per NIST SP 800-204, distributes requests evenly across service instances to avoid overload; direct connections that skip the gateway are untouched by it. Reference: <https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-204.pdf>
- **B.** NIST SP 800-204 describes a circuit breaker as cutting off requests to a failing instance to avoid cascading failure; it does not stop clients that bypass the gateway entirely. Reference: <https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-204.pdf>
- **C.** NIST SP 800-204 describes rate limiting as restricting incoming requests to keep a service available; it acts only on traffic through the gateway, not on direct connections. Reference: <https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-204.pdf>
- **D.** NIST SP 800-204 warns that when authentication is centralized at an API gateway, any suitably positioned component can make anonymous connections directly to the services, bypassing the gateway, and recommends mitigating controls such as mutual authentication to prevent direct, anonymous connections. References: <https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-204.pdf> and <https://csrc.nist.gov/glossary/term/mutual_authentication>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSY0-701%20ca03ed80%5D%20A%20development%20team%20enforces%20authentication%20and%20access%20contro&exam=SY0-701&question=ca03ed80>)

</details>

## <a id="q-ec6d3760"></a>Question 6

*Domain: Security Architecture*

A load balancer must inspect HTTP paths inside incoming HTTPS requests before forwarding them. Which of the following locations must hold the server certificate?

- **A.** On the client devices
- **B.** On each target server
- **C.** On the DNS server
- **D.** On the load balancer

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Clients connect to the HTTPS listener, which presents the server certificate deployed on the load balancer. A server certificate on client devices does not let the balancer decrypt requests. Reference: <https://docs.aws.amazon.com/elasticloadbalancing/latest/application/create-https-listener.html>
- **B.** AWS requires at least one server certificate deployed on the load balancer for an HTTPS listener, which uses it to decrypt client requests. Certificates only on the targets would leave the balancer unable to read the requests it must inspect. Reference: <https://docs.aws.amazon.com/elasticloadbalancing/latest/application/create-https-listener.html>
- **C.** The load balancer uses a server certificate deployed on itself to terminate the front-end connection and decrypt requests. A certificate placed on a DNS server plays no part in that TLS session. Reference: <https://docs.aws.amazon.com/elasticloadbalancing/latest/application/create-https-listener.html>
- **D.** To create an HTTPS listener, you must deploy at least one server certificate on the load balancer. The load balancer uses it to terminate the front-end connection and decrypt requests before sending them to the targets. Reference: <https://docs.aws.amazon.com/elasticloadbalancing/latest/application/create-https-listener.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSY0-701%20ec6d3760%5D%20A%20load%20balancer%20must%20inspect%20HTTP%20paths%20inside%20incoming%20HTTP&exam=SY0-701&question=ec6d3760>)

</details>

## <a id="q-f4cb7004"></a>Question 7

*Domain: Security Architecture*

Windows event log files opened in a plain text editor show mostly unreadable characters. Which of the following should an analyst use to review the entries?

- **A.** Log compression
- **B.** Log reduction
- **C.** Log rotation
- **D.** Log viewer

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Log compression stores a log in less space without altering the meaning of its contents. A compressed binary log is no easier for a person to read. Reference: <https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-92.pdf>
- **B.** Log reduction removes unneeded entries to create a smaller log. The remaining entries would still be in the same binary format. Reference: <https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-92.pdf>
- **C.** Log rotation closes a log file and opens a new one when the first is complete. It manages file size and preservation and does not make binary entries readable. Reference: <https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-92.pdf>
- **D.** NIST SP 800-92 notes that binary log files often use proprietary, software-specific formats such as Windows event logs, and that log viewing is displaying log entries in a human-readable format; most log generators provide a viewing capability. Reference: <https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-92.pdf>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSY0-701%20f4cb7004%5D%20Windows%20event%20log%20files%20opened%20in%20a%20plain%20text%20editor%20show%20m&exam=SY0-701&question=f4cb7004>)

</details>

## <a id="q-b86741f2"></a>Question 8

*Domain: Security Architecture*

A company's disaster recovery plan assumes that because its EC2 instances run in one AWS Region, AWS will have copies available in another Region if that Region fails. Which of the following should the security analyst recommend?

- **A.** Plan cross-Region recovery
- **B.** Rely on AWS replication
- **C.** Deploy into a Wavelength Zone
- **D.** Add a second Availability Zone

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** AWS designs Regions to be isolated from each other and does not automatically replicate resources across Regions, so launching the workload in one Region creates nothing in another. The company must explicitly arrange recovery in a second Region, for example by copying images and backups there or by configuring replication. References: <https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-regions-availability-zones.html> and <https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/CopyingAMIs.html>
- **B.** AWS states that it doesn't automatically replicate resources across Regions. Launching instances alone creates no cross-Region recovery copies; resources such as AMIs must be copied to each target Region, or replication configured, explicitly. References: <https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-regions-availability-zones.html> and <https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/CopyingAMIs.html>
- **C.** A Wavelength Zone is a logical extension of a Region at a carrier's 5G edge for ultra-low latency, and it is managed by the control plane in that Region. It is not an independent second Region for recovery. Reference: <https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-regions-availability-zones.html>
- **D.** Availability Zones are isolated locations within one Region. A deployment with redundant capacity and data in another zone can survive a single-zone failure, but both zones remain in the same Region, so it does not protect against losing the Region. Reference: <https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-regions-availability-zones.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSY0-701%20b86741f2%5D%20A%20company's%20disaster%20recovery%20plan%20assumes%20that%20because%20its%20&exam=SY0-701&question=b86741f2>)

</details>

## <a id="q-3511e276"></a>Question 9

*Domain: Security Operations*

A company will issue one standard smartphone model that it owns and restricts. Employees should still be able to install some personal apps and receive personal text messages. Which of the following deployment models fits?

- **A.** Corporate-owned, personally enabled
- **B.** Bring your own device
- **C.** Corporate-owned, enterprise only
- **D.** Choose your own device

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** COPE devices are issued and owned or leased by the enterprise, which enforces usage restrictions lenient enough to allow some personal use, such as downloading certain apps or receiving personal text messages. Reference: <https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-124r2.pdf>
- **B.** BYOD lets employees use personally owned devices, so the company would neither issue nor own them. Reference: <https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-124r2.pdf>
- **C.** In strict enterprise usage, devices are provided for enterprise use only and personal use is strictly limited, so employees typically carry a separate personal device. Reference: <https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-124r2.pdf>
- **D.** CYOD lets employees select a device from an enterprise-approved list, and in NIST's example the employee also purchases it. Here the company issues one standard model, so employees make no device choice. Reference: <https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-124r2.pdf>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSY0-701%203511e276%5D%20A%20company%20will%20issue%20one%20standard%20smartphone%20model%20that%20it%20o&exam=SY0-701&question=3511e276>)

</details>

## <a id="q-4199d661"></a>Question 10

*Domain: Security Program Management and Oversight*

In a holding company, each subsidiary's security team manages the cybersecurity risks of its own systems. Which of the following holds responsibility for tracking key enterprise risks and their impact on enterprise objectives?

- **A.** Corporate officers and board
- **B.** System owners
- **C.** Internal auditors
- **D.** Subsidiary security teams

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** NIST IR 8286r1 states that most cybersecurity risk management responsibilities are carried out by individual organizations within an enterprise, while responsibility for tracking key enterprise risks and their impacts on objectives is held by top-level corporate officers and board members with fiduciary and reporting duties. Reference: <https://nvlpubs.nist.gov/nistpubs/ir/2025/NIST.IR.8286r1.pdf>
- **B.** A system owner is responsible for the procurement, development, operation, maintenance and disposal of a system and for its security plan. That scope is one system, not the enterprise's key risks. Reference: <https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-12r1.pdf>
- **C.** An auditor provides independent and formal verification of the achievement of enterprise objectives and the application of ERM processes. Verifying is not the same as holding responsibility for tracking key enterprise risks. Reference: <https://nvlpubs.nist.gov/nistpubs/ir/2025/NIST.IR.8286r1.pdf>
- **D.** Subsidiaries are the organizations within the enterprise that carry out most cybersecurity risk management. Tracking key enterprise risks against enterprise objectives is held by top-level officers and board members. Reference: <https://nvlpubs.nist.gov/nistpubs/ir/2025/NIST.IR.8286r1.pdf>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSY0-701%204199d661%5D%20In%20a%20holding%20company%2C%20each%20subsidiary's%20security%20team%20manage&exam=SY0-701&question=4199d661>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by CompTIA. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← CompTIA exams](../README.md) · [All exams](../../README.md)
