# Security+ SY0-701 to SY0-801: what to study again

CompTIA publishes no mapping between the two versions, so we compared the published exam objectives ourselves. Of the 201 top-level topics in SY0-801, we classified **63 as unchanged**, **103 as changed** and **35 as new**, with no direct counterpart in SY0-701. This is our reading of the objective lists, without the acronym lists at the end of both documents, and not a CompTIA document.

Use it as a checklist to look for gaps in your SY0-701 notes, book or course. Unchanged topics are only counted; some of them name fewer examples than before. Tick off a topic once you can explain it without notes.

CompTIA says the English SY0-701 exam retires on June 11, 2027. More about both versions and free practice questions: [SY0-801 practice exam](https://nex-arc-learning.com/comptia/sy0-801).

## General Security Concepts (16% of the exam)

### 1.1 Explain security concepts and controls

- [ ] **Changed: Defense in depth**: Heading "Defense in depth" is new; CIA, AAA, non-repudiation, Zero Trust and least privilege carried over as its examples; Zero Trust planes no longer listed here.
- Unchanged: 2 topics

### 1.2 Given a scenario, demonstrate the impact of change management processes on security

- [ ] **Changed: Business processes impacting security operations**: Adds change advisory board (CAB) and fail forward.
- Unchanged: 3 topics

### 1.3 Explain the importance of using appropriate cryptographic solutions

- [ ] **Changed: Encryption**: Adds Protocols; rest carried over.
- Unchanged: 7 topics

## Threats, Vulnerabilities, and Attacks (24% of the exam)

### 2.1 Explain characteristics of threats and vulnerabilities

- [ ] **Changed: Threats**: Adds threat life cycle and intelligence sources as a threat characteristic; threat feeds, likelihood and impact existed.
- Unchanged: 1 topic

### 2.2 Describe common threat actors and motivations

- [ ] **Changed: Threat actors**: Adds terrorist, competitor, accidental/unintentional; shadow IT moved to 2.4.
- [ ] **Changed: Motivations**: Adds influence, intellectual property, notoriety, general curiosity; drops data exfiltration, service disruption, war.
- Unchanged: 1 topic

### 2.3 Describe threat vectors and sources

- [ ] **New: Advanced persistent threat (APT)**: Now a listed threat; SY0-701 has APT only in its acronym list; nearest is nation-state.
- [ ] **Changed: Message-based**: Adds RCS and collaboration tools.
- [ ] **Changed: Image-based**: SY0-701 had no examples; adds QR codes, embedded content, CAPTCHA.
- [ ] **Changed: Attachment-based**: SY0-701 "File-based" without examples; adds embedded macros, RTF, PDF.
- [ ] **Changed: Browser-based**: Browser as a threat vector (extensions, JavaScript, password managers, cookies, session tokens); SY0-701 covers web-based vulnerabilities and names secure cookies and password managers as controls.
- [ ] **Changed: Network-based**: Now infrastructure devices, virtualized devices, session keys.
- [ ] **Changed: Remote access**: SY0-701 lists remote access and VPN as secure communication; now a vector, with remote desktop and VNC.
- [ ] **Changed: Endpoint-based**: Endpoints as a threat vector, incl. built-in and living-off-the-land tools; SY0-701 covers endpoints as hardening targets and in endpoint detection and endpoint logs.
- [ ] **Changed: Supply chain-based**: Adds logistic and SaaS providers.
- [ ] **Changed: External media-based**: Removable device; adds malicious USB.
- [ ] **Changed: Human-based**: Impersonation and watering hole kept; adds contractor, visitor, biometric.
- [ ] **Changed: Internet of Things (IoT)-based**: IoT was an architecture model and hardening target; now a vector (cameras, sensors, printers).
- [ ] **Changed: Operational technology (OT)-based**: ICS/SCADA was an architecture model and hardening target; OT now a vector.
- [ ] **Changed: Physical-based**: Access vestibule and passes were controls; now a vector, with lock and key.
- [ ] **Changed: Signal-based**: Bluetooth and RFID existed; adds RF and NFC as vectors.

### 2.4 Explain types of vulnerabilities and attack surfaces

- [ ] **New: Unmanaged systems**
- [ ] **New: Code**: Hardcoded secrets, unsafe exception handling.
- [ ] **New: Unmanaged/stale credentials**: Unmanaged or stale credentials as an attack surface; SY0-701 names default credentials, credential replay and ephemeral credentials.
- [ ] **New: Rogue devices**
- [ ] **New: Large language models (LLMs)**: LLMs as attack surface.
- [ ] **New: Identity providers**: SY0-701 covers federation and SSO as controls, not the identity provider as attack surface.
- [ ] **New: Public repositories**
- [ ] **Changed: Unpatched systems**: SY0-701 names patching as mitigation and patch availability as consideration; now the vulnerability itself.
- [ ] **Changed: Shadow IT**: SY0-701 lists shadow IT as a threat actor; now an attack surface.
- [ ] **Changed: Wireless and low-powered communications**: Adds low-powered communications.
- [ ] **Changed: Public object storage**: SY0-701 "Cloud-specific" without examples; now public object storage.
- Unchanged: 10 topics

### 2.5 Given a scenario, analyze indicators of malicious activity

- [ ] **Changed: Malware attacks**: Adds adware and fileless malware; drops bloatware.
- [ ] **Changed: Physical attacks**: New list: tailgating, shoulder surfing, skimming, forced entry.
- [ ] **Changed: Network attacks**: Adds rogue, sniffing, spoofing, cache poisoning; protocol downgrade moved from cryptographic attacks.
- [ ] **Changed: Social engineering attacks**: Adds whaling, spear phishing, quishing, deepfake.
- [ ] **Changed: Indicators of compromise**: Adds hash, IP address, domain, malicious processes, file system artifacts, timestamp, plaintext strings.
- [ ] **Changed: Credential attacks**: Adds user enumeration and MFA bypass; credential replay moved here.
- Unchanged: 1 topic

### 2.6 Summarize threats and vulnerabilities associated with artificial intelligence (AI) usage

- [ ] **New: Model manipulation**
- [ ] **New: Poisoning**
- [ ] **New: Prompt injection**
- [ ] **New: Data loss**
- [ ] **New: Bias**
- [ ] **New: Explainability**
- [ ] **New: Hallucinations**
- [ ] **New: Jailbreaking**: SY0-701 "Jailbreaking" in 2.3 means mobile devices.
- [ ] **New: Evasion**
- [ ] **New: Privacy**: SY0-701 privacy in 5.4 is legal compliance.
- [ ] **New: Ethical considerations**
- [ ] **New: Session hijacking**
- [ ] **New: Code execution**

## Security Architecture (19% of the exam)

### 3.1 Compare and contrast security implications of different architecture models

- [ ] **Changed: Architecture and infrastructure concepts**: Adds private, public and community deployment models and OT; physical isolation now physical segmentation; drops containerization, RTOS, embedded systems, SDN and others.
- [ ] **Changed: Technical considerations**: Adds proprietary vs. open source and usability.
- [ ] **Changed: Business considerations**: Adds ownership and environmental requirements; cost, scalability, risk, sovereignty, classification regrouped.

### 3.2 Given a scenario, manage the security architecture to best protect the infrastructure

- [ ] **Changed: Infrastructure considerations**: Adds diversity; appliances, port security and firewall types moved or dropped.
- [ ] **Changed: Zero Trust architecture**: From control/data plane terms to user authentication, device management (health, inventory), application access control.
- [ ] **Changed: Secure communication/access**: Adds user management, end-to-end encrypted messaging, out-of-band management, file transfer, SSE; drops SD-WAN and SASE.
- [ ] **Changed: Identity management**: Adds gMSAs and privilege creep; least privilege existed.
- Unchanged: 1 topic

### 3.3 Summarize concepts and strategies used to protect data

- [ ] **Changed: Data types**: Now structured and unstructured; financial, intellectual property and legal data moved to data compliance in 3.3; regulated, trade secret, human- and non-human-readable data no longer listed here.
- [ ] **Changed: Data classifications**: Adds secret and top secret; drops private.
- [ ] **Changed: Methods used to secure data**: Adds filtering, data transpose, deidentification.
- [ ] **Changed: Data protection roles**: Adds data operator and data subprocessor.
- [ ] **Changed: Data handling**: Adds endpoints, marking and labeling, data placement; geolocation and geographic restrictions existed.
- [ ] **Changed: Data management life cycle**: Data gets its own life cycle, with creation and distribution named; SY0-701 covers data together with hardware and software in 4.2, from acquisition to retention and disposal.
- [ ] **Changed: Data compliance**: Adds standards, health data, personal information, child/minor data.
- Unchanged: 1 topic

### 3.4 Explain the importance of resilience and recovery in security architecture

- [ ] **New: Storage**: Storage as its own resilience topic.
- [ ] **Changed: Site considerations**: Adds environmental; drops geographic dispersion.
- [ ] **Changed: Platform diversity**: SY0-701 had no examples; adds vendor platform, hardware, virtualization.
- [ ] **Changed: Redundancy strategies and solutions**: Adds autoscaling, redundant power supply, surge protector.
- [ ] **Changed: Backups**: Adds retention, immutability, scope, restoration testing.
- [ ] **Changed: Disaster recovery**: SY0-701 names it under policies in 5.1; now also a resilience and recovery topic.
- [ ] **Changed: Business continuity**: SY0-701 names it under policies in 5.1; now also a resilience and recovery topic.
- Unchanged: 3 topics

## Security Operations (27% of the exam)

### 4.1 Given a scenario, apply mitigating controls, techniques, and solutions to secure the environment

- [ ] **New: Repositories**: Repositories, secrets scanning.
- [ ] **Changed: Deception and disruption technology**: Adds canary account.
- [ ] **Changed: Intrusion detection/prevention systems**: Adds HIDS and wireless IPS; trends and signatures no longer listed here.
- [ ] **Changed: Firewalls**: Adds rate-limiting requests; NGFW and screened subnets no longer listed here.
- [ ] **Changed: Network access control**: Adds captive portals and endpoint posture/compliance.
- [ ] **Changed: Email security**: Adds BIMI; drops gateway.
- Unchanged: 11 topics

### 4.2 Explain the security implications of proper hardware, software, and data asset management

- [ ] **New: Planning/scoping**: Planning/scoping stage.
- [ ] **Changed: Asset management life cycle**: Life cycle as its own topic; SY0-701 names only the single stages.
- Unchanged: 4 topics

### 4.3 Given a scenario, perform tasks associated with vulnerability management

- [ ] **Changed: Identification methods**: Adds IPAM and CSPM; scanning and source code review (static analysis) existed.
- [ ] **Changed: Prioritization**: Adds penetration test report review.
- [ ] **Changed: Reporting**: Adds the split into internal and external reporting; bounty program and responsible disclosure moved here.
- Unchanged: 2 topics

### 4.4 Explain security alerting and monitoring concepts and tools

- [ ] **New: Network management systems**: SY0-701 names only SNMP traps.
- [ ] **Changed: Tools**: Adds orchestration and packet analyzer.
- [ ] **Changed: Protocols**: Adds syslog; NetFlow, SNMP and SCAP existed as tools.
- [ ] **Changed: Port mirroring**: SY0-701 names only inline vs. tap/monitor.
- [ ] **Changed: Dashboards**: SY0-701 lists dashboards as a data source for investigations; now also a monitoring tool.
- Unchanged: 3 topics

### 4.5 Given a scenario, apply concepts related to identity and access management

- [ ] **New: Account types**: Account types (user, privileged, service, third-party, emergency access).
- [ ] **Changed: MFA**: Adds one-time password and backup code; factors no longer listed here.
- [ ] **Changed: Access control models**: Adds just-in-time as a model, which SY0-701 lists under privileged access management tools; attribute-based no longer listed here.
- [ ] **Changed: Access management**: Adds logical/technical vs. administrative/business access policies.
- [ ] **Changed: Access review**: SY0-701 "Attestation"; now access review as such.
- [ ] **Changed: Password concepts**: Adds passkey, compromised credential monitoring, account auditing, policy report.
- Unchanged: 5 topics

### 4.6 Given a scenario, apply automation and orchestration solutions to secure operations

- [ ] **New: AI**: AI capabilities (agentic, chatbot, predictive analysis, AI-augmented baselines).
- [ ] **Changed: Use cases of automation and scripting**: Adds desired state management and anomaly detection.
- [ ] **Changed: Considerations**: Adds automation logic, process engineering, process risks, deployment; guardrails moved here.
- [ ] **Changed: Intended outcomes**: Adds continuous improvements, reduced downtime, increased proactivity.
- [ ] **Changed: SecOps**: SecOps heading and continuous deployment are new; continuous integration existed.
- [ ] **Changed: Workflows**: Workflows as such are new; integrations and APIs existed.

### 4.7 Summarize concepts associated with incident response activities

- [ ] **New: Negotiation**
- [ ] **Changed: Preparation**: Adds roles; training, testing, tabletop, simulation and playbooks existed.
- [ ] **Changed: Identification**: Adds internal and external advisories.
- [ ] **Changed: Notification/external reporting**: Incident notification to stakeholders, customers and law enforcement, and mandatory reporting; SY0-701 names external reporting only for compliance.
- [ ] **Changed: Post-incident**: Adds post-incident reporting.
- Unchanged: 3 topics

### 4.8 Given a scenario, use data, artifacts and sources to support a security investigation

- [ ] **New: Log-parsing techniques**
- [ ] **Changed: Log and trace data types**: Adds access and accounting, authentication, communication, audit, device and server types; drops firewall, IPS/IDS logs.
- [ ] **Changed: Data sources**: Adds IPFIX, surveillance footage, security tools.
- [ ] **Changed: File/log integrity**: Adds log integrity to file integrity.
- [ ] **Changed: System image**: SY0-701 names only acquisition; adds memory dump, bit-level copy, snapshot.
- [ ] **Changed: Stakeholders**: Investigation stakeholders (HR, accounts, legal); SY0-701 names stakeholders only in change management.

## Security Program Management and Oversight (14% of the exam)

### 5.1 Explain the importance of governance, risk, and compliance artifacts

- [ ] **Changed: Guidelines**: SY0-701 had no examples; adds benchmarks, advisories, implementation guides, reference architecture.
- [ ] **Changed: Standards**: Adds baselines and RFC; access control moved to policies.
- [ ] **Changed: Procedures**: Adds runbooks; SOP existed in change management.
- [ ] **Changed: Policies**: Adds BYOD, clean desk, data classification and retention, access control, data disposal, vulnerability disclosure, privacy; drops SDLC and change management.
- Unchanged: 1 topic

### 5.2 Explain the impact of risk management processes on the security of the organization

- [ ] **Changed: Risk identification**: SY0-701 had no examples; adds asset identification and stakeholder ownership.
- [ ] **Changed: Risk assessment**: Now scoring and categorization; SY0-701 assessment frequencies dropped.
- [ ] **Changed: Risk analysis**: Adds current mitigations; SLE, ALE and ARO now under business-level considerations in 5.2.
- [ ] **Changed: Risk register**: Now communication and reviews; key risk indicators and risk threshold dropped.
- [ ] **Changed: Business-level considerations**: Adds residual risk, stakeholder involvement, management oversight; BIA, appetite, SLE, ALE, ARO regrouped.
- Unchanged: 1 topic

### 5.3 Explain the assessment and management processes associated with third-party risk

- [ ] **New: Limitations/constraints**: Limitations/constraints incl. ROI, vendor lock-in, jurisdiction.
- [ ] **Changed: Vendor selection**: Adds RFP, RFI, RFQ, EOI.
- [ ] **Changed: Agreement types**: Adds SLO; drops BPA and work order.
- [ ] **Changed: Vendor monitoring**: Adds service-level monitoring, vendor registry, compliance attestation.
- Unchanged: 1 topic

### 5.4 Summarize elements of effective security compliance

- [ ] **New: Compliance training**: Compliance training (data handling, AML/CTF, anti-bribery).
- [ ] **Changed: Consequences of non-compliance**: Adds legal consequences; "Fines" now "Financial".
- [ ] **Changed: Privacy**: Adds opt-in/opt-out, data correction, processing restrictions and prevention.
- [ ] **Changed: Legal compliance**: Adds legal orders; legal hold and data retention existed.
- Unchanged: 1 topic

### 5.5 Explain concepts associated with audit and assessment activities

- [ ] **New: Scoping**: Audit charter, frequency.
- [ ] **New: Functional testing**
- [ ] **New: Behavioral testing**
- [ ] **Changed: Data gathering**: SY0-701 names only questionnaires, for vendor assessment; adds sampling, interviews, assertion and reference sources such as ATT&CK, Cyber Kill Chain and Diamond Model.
- [ ] **Changed: Engagement types**: Adds benchmarking; internal, external and gap analysis existed.
- [ ] **Changed: Frameworks and standards**: Audit frameworks and standards: industry-based, international and region-specific; SY0-701 names standards and external considerations under governance.
- Unchanged: 1 topic

### 5.6 Given a scenario, apply security awareness concepts to improve organizational security

- [ ] **New: Delivery mechanisms**: LMS, self-service portals, one-to-one, one-to-many.
- [ ] **Changed: Types of training**: Adds targeted and corrective; initial and recurring existed.
- [ ] **Changed: Reporting and monitoring of effectiveness**: Adds metrics, managerial reports, personnel behavior risk scoring.
- [ ] **Changed: Common training topics**: Adds emerging security topics and BYOD; BEC moved from threat vectors.

Sources: [official SY0-801 objectives](https://lecbyo.files.cmp.optimizely.com/download/77f3bd3223ac11f180820e495f189928), version 2.0, and [official SY0-701 objectives](https://lecbyo.files.cmp.optimizely.com/download/cf25ec24b8a511ef9ecbb69c0f9687be), version 7.0; the retirement date is on the [CompTIA Security+ page](https://www.comptia.org/en-us/certifications/security/). Independent of CompTIA. Made with the help of AI.
