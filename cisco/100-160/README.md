[← Cisco exams](../README.md) · [All exams](../../README.md)

# Cisco 100-160: CCST Cybersecurity — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [10 more free questions and the full practice exam](<https://nex-arc-learning.com/cisco/100-160>)

## <a id="q-1c7ef749"></a>Question 1 · ID 1c7ef749

*Domain: Incident Handling*

During the Detection and Analysis phase of the NIST SP 800-61 Rev.2 lifecycle, your SIEM forwards a web server log entry showing an external vulnerability scanner systematically probing your public-facing site, though no system has yet been compromised. How does NIST SP 800-61 Rev.2 classify this type of sign?

- **A.** An artifact, because it is evidence left behind by an attacker
- **B.** A precursor, because it is a sign that an incident may occur in the future
- **C.** A trigger, because it starts the incident response workflow
- **D.** An indicator, because it shows that an incident has already happened

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** An artifact is a piece of evidence such as a malware file or modified registry key left after activity occurs, not an early warning that an attack may be coming. Reference: <https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-61r2.pdf>
- **B.** NIST SP 800-61 Rev.2 defines a precursor as a sign that an incident may occur in the future; reconnaissance such as a vulnerability scan against a public server is a classic precursor that analysts review to anticipate an attack. Reference: <https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-61r2.pdf>
- **C.** Trigger is not a category NIST SP 800-61 Rev.2 uses to classify signs of incidents during the Detection and Analysis phase. Reference: <https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-61r2.pdf>
- **D.** An indicator is a sign that an incident may already have occurred or is occurring, such as an antivirus alert or anomalous host behavior, which does not match a scan that precedes any compromise. Reference: <https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-61r2.pdf>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B100-160%201c7ef749%5D%20During%20the%20Detection%20and%20Analysis%20phase%20of%20the%20NIST%20SP%20800-6&exam=100-160&question=1c7ef749>)

</details>

## <a id="q-74158b2f"></a>Question 2 · ID 74158b2f

*Domain: Vulnerability Assessment and Risk Management*

While documenting disaster recovery controls, you must classify each control as preventive, detective, or corrective. You need to label a control that discovers and signals a problem as it is occurring. Which of the following is a detective disaster recovery control?

- **A.** A sensor that monitors server-room temperature and alerts staff when readings exceed a safe threshold
- **B.** A process that restores affected servers from backup media after an outage has occurred
- **C.** An uninterruptible power supply that maintains continuous electrical power to systems during a short utility outage
- **D.** A fire-suppression system that automatically discharges to extinguish a fire in the data center

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** A detective control identifies and signals an adverse event as it occurs, and an environmental sensor that raises an alert on high temperature detects a developing problem in real time. Reference: <https://csrc.nist.gov/pubs/sp/800/34/r1/upd1/final>
- **B.** Restoring systems from backups after an outage is a corrective control that repairs damage following an incident, not one that detects it. Reference: <https://csrc.nist.gov/pubs/sp/800/34/r1/upd1/final>
- **C.** An uninterruptible power supply is a preventive control because it stops a disruption from occurring during a brief outage rather than detecting an event. Reference: <https://csrc.nist.gov/pubs/sp/800/34/r1/upd1/final>
- **D.** A fire-suppression system that acts to put out a fire is a corrective control that limits damage once the event happens, rather than a detective control. Reference: <https://csrc.nist.gov/pubs/sp/800/34/r1/upd1/final>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B100-160%2074158b2f%5D%20While%20documenting%20disaster%20recovery%20controls%2C%20you%20must%20class&exam=100-160&question=74158b2f>)

</details>

## <a id="q-67c514d0"></a>Question 3 · ID 67c514d0

*Domain: Vulnerability Assessment and Risk Management*

You are hardening a fleet of Windows 11 endpoints and enable a Microsoft Defender attack surface reduction (ASR) rule that blocks Office applications from creating child processes, stopping macro-based malware before it can launch. Within disaster recovery control categories, how is this endpoint safeguard classified?

- **A.** Compensating
- **B.** Detective
- **C.** Corrective
- **D.** Preventive

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** A compensating control is an alternative safeguard used when a primary control is not feasible; the ASR rule is a direct primary control, not a substitute. Reference: <https://learn.microsoft.com/en-us/defender-endpoint/attack-surface-reduction-rules-deployment>
- **B.** Detective controls discover and report incidents that are already occurring or have occurred, such as scheduled log review; an ASR rule that blocks execution acts before the incident, so it is not detective. Reference: <https://learn.microsoft.com/en-us/defender-endpoint/attack-surface-reduction-rules-reference>
- **C.** Corrective controls restore systems after an incident, such as restoring files from backup; blocking the macro from launching happens beforehand and is not remediation. Reference: <https://learn.microsoft.com/en-us/windows/win32/sr/about-system-restore>
- **D.** Preventive controls stop an incident from occurring in the first place. The ASR rule blocks the malicious behavior before any code executes, lowering the likelihood that malware ever runs on the endpoint, which is the defining purpose of a preventive control. Reference: <https://learn.microsoft.com/en-us/defender-endpoint/attack-surface-reduction>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B100-160%2067c514d0%5D%20You%20are%20hardening%20a%20fleet%20of%20Windows%2011%20endpoints%20and%20enable&exam=100-160&question=67c514d0>)

</details>

## <a id="q-7be5819c"></a>Question 4 · ID 7be5819c

*Domain: Endpoint Security Concepts*

During an endpoint assessment you want to determine whether any unfamiliar foreign IP addresses currently have established connections with the host. Which OS-native command-line tool surfaces this information?

- **A.** pathping
- **B.** nslookup
- **C.** getmac
- **D.** netstat

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** pathping combines ping and tracert to measure latency and loss along a route to a destination; it does not list the host's current established connections. Reference: <https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/pathping>
- **B.** nslookup is used to resolve hostnames against DNS and does not enumerate the established connections on the local endpoint. Reference: <https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/nslookup>
- **C.** getmac returns the MAC addresses of the network adapters on a system; it does not show active connections to foreign IP addresses. Reference: <https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/getmac>
- **D.** netstat lists the host's active connections together with the local and remote (foreign) addresses and their states, allowing an analyst to identify connections to unfamiliar external IP addresses. Reference: <https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/netstat>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B100-160%207be5819c%5D%20During%20an%20endpoint%20assessment%20you%20want%20to%20determine%20whether%20&exam=100-160&question=7be5819c>)

</details>

## <a id="q-406004e3"></a>Question 5 · ID 406004e3

*Domain: Basic Network Security Concepts*

An administrator configures static NAT on a Cisco IOS perimeter router to publish an internal web server (10.1.1.50) as a public address (203.0.113.10). From a security visibility perspective, what is a correct characterization of this configuration?

- **A.** Static NAT encrypts the TCP payload between the external client and the internal server, so HTTPS configuration on the server is unnecessary.
- **B.** Static NAT hides the internal address from external hosts, but without an ACL or firewall policy it does not restrict which external sources may reach the mapped service.
- **C.** Static NAT automatically blocks unsolicited inbound connections to the mapped address, eliminating the need for an inbound ACL.
- **D.** Static NAT randomizes the internal address on every new connection, making it impossible for an attacker to enumerate the real topology.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** NAT provides no cryptographic protection; confidentiality for web traffic still requires TLS/HTTPS on the server. Reference: <https://datatracker.ietf.org/doc/html/rfc2663>
- **B.** Static NAT creates a permanent one-to-one mapping that conceals the real internal address, yet it does not by itself filter traffic; any external host can reach the translated service unless an ACL or stateful firewall policy restricts inbound connections. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipaddr_nat/configuration/15-mt/nat-15-mt-book/iadnat-addr-consv.html>
- **C.** Static NAT explicitly permits inbound traffic to the mapped service; it is not a substitute for an inbound ACL or firewall rule that restricts source addresses or protocols. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipaddr_nat/configuration/15-mt/nat-15-mt-book.html>
- **D.** Static NAT provides a fixed one-to-one mapping and does not randomize the internal address per connection. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipaddr_nat/configuration/15-mt/nat-15-mt-book/iadnat-addr-consv.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B100-160%20406004e3%5D%20An%20administrator%20configures%20static%20NAT%20on%20a%20Cisco%20IOS%20perime&exam=100-160&question=406004e3>)

</details>

## <a id="q-7f42d44a"></a>Question 6 · ID 7f42d44a

*Domain: Essential Security Principles*

After compromising a user's workstation through phishing, an attacker uses the stolen credentials to connect from that workstation to several internal file servers and domain controllers it has never communicated with before. Which adversary behavior does this activity represent?

- **A.** Privilege escalation
- **B.** Lateral movement
- **C.** Exfiltration
- **D.** Reconnaissance

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Privilege escalation is the act of gaining higher permissions on a single system (for example, from standard user to administrator) and does not by itself describe spreading to additional hosts. Reference: <https://attack.mitre.org/tactics/TA0004/>
- **B.** Lateral movement is the set of techniques adversaries use to pivot from an initial foothold to other internal systems to expand access and reach their objectives. East-west connections from a compromised host to peers it never normally contacts are a hallmark indicator. Reference: <https://attack.mitre.org/tactics/TA0008/>
- **C.** Exfiltration is the unauthorized transfer of data out of the network to an attacker-controlled location and is distinct from pivoting between internal systems. Reference: <https://attack.mitre.org/tactics/TA0010/>
- **D.** Reconnaissance is the information-gathering phase used to profile a target before exploitation; connecting with stolen credentials to access file shares is post-exploitation activity. Reference: <https://attack.mitre.org/tactics/TA0043/>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B100-160%207f42d44a%5D%20After%20compromising%20a%20user's%20workstation%20through%20phishing%2C%20an&exam=100-160&question=7f42d44a>)

</details>

## <a id="q-471a0c13"></a>Question 7 · ID 471a0c13

*Domain: Incident Handling*

During an incident, your team identifies that an unpatched vulnerability on a payment-processing server was exploited. Beyond removing the malware, which compliance-aligned safeguard most directly reduces the chance of the same exploit recurring?

- **A.** Change the server's IP address so attackers cannot locate it again.
- **B.** Disable logging on the server to reduce the data attackers can gather.
- **C.** Apply the missing security patches to remediate the known vulnerability.
- **D.** Rename the administrator account to make brute-force attacks harder.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Changing an IP address does not fix the underlying vulnerability; an attacker can rediscover the host and the flaw remains exploitable. Reference: <https://csrc.nist.gov/pubs/sp/800/40/r4/final>
- **B.** Disabling logging removes visibility needed for detection and investigation and does nothing to close the vulnerability. Reference: <https://csrc.nist.gov/pubs/sp/800/92/final>
- **C.** Patch management addresses the underlying flaw that allowed the exploit. Applying the missing patches removes the vulnerable condition so the same exploit cannot recur, which aligns with compliance expectations to maintain secure systems. Reference: <https://csrc.nist.gov/pubs/sp/800/40/r4/final>
- **D.** Renaming an account is a minor measure that does not remediate the exploited software vulnerability that enabled the incident. Reference: <https://csrc.nist.gov/pubs/sp/800/40/r4/final>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B100-160%20471a0c13%5D%20During%20an%20incident%2C%20your%20team%20identifies%20that%20an%20unpatched%20v&exam=100-160&question=471a0c13>)

</details>

## <a id="q-b1dcb643"></a>Question 8 · ID b1dcb643

*Domain: Endpoint Security Concepts*

A vendor security advisory for your switch model lists the 'first fixed release' for each affected software train, and your switch runs a version within one of the affected trains. To remediate the vulnerability with the least disruptive change, which firmware version should you target?

- **A.** The newest release available from any software train, regardless of which train the switch currently runs.
- **B.** The first fixed release identified for the specific software train that your switch currently runs.
- **C.** The release immediately preceding the first fixed release, because earlier builds in the train are the most thoroughly tested.
- **D.** Any release with a higher build number than the current version, even if it belongs to a different software train.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Jumping to a different train or the newest build introduces unnecessary feature and compatibility changes and is more disruptive than moving to the first fixed release in the current train. Reference: <https://sec.cloudapps.cisco.com/security/center/resources/security_vulnerability_policy.html>
- **B.** Vendor advisories list the earliest release in each affected train that contains the fix, so upgrading to the first fixed release for your current train remediates the issue with the smallest, most compatible version change. Reference: <https://sec.cloudapps.cisco.com/security/center/resources/security_vulnerability_policy.html>
- **C.** A release before the first fixed release does not contain the patch, so it leaves the vulnerability unresolved. Reference: <https://sec.cloudapps.cisco.com/security/center/resources/security_vulnerability_policy.html>
- **D.** A higher build number in a different train may not include the specific fix and can change supported features, so it does not reliably remediate the advisory. Reference: <https://sec.cloudapps.cisco.com/security/center/resources/security_vulnerability_policy.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B100-160%20b1dcb643%5D%20A%20vendor%20security%20advisory%20for%20your%20switch%20model%20lists%20the%20'&exam=100-160&question=b1dcb643>)

</details>

## <a id="q-9ae91d5c"></a>Question 9 · ID 9ae91d5c

*Domain: Basic Network Security Concepts*

A logistics company has a regional distribution warehouse in another city that houses several barcode scanners, printers, and workstations. Management wants every device in the warehouse to reach the inventory servers at headquarters continuously and securely over the internet, without installing or maintaining client software on each individual device. Which VPN type best meets this requirement?

- **A.** Split tunneling
- **B.** Remote-access VPN
- **C.** Clientless SSL VPN
- **D.** Site-to-site VPN

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Split tunneling is a configuration choice that determines which traffic enters a tunnel, not a deployment type that continuously links two office networks for all of their devices. Reference: <https://www.cisco.com/c/en/us/solutions/small-business/resource-center/security/how-does-a-vpn-work.html>
- **B.** A remote-access VPN connects an individual user device through client software or a browser to the corporate network, which would require configuring software on every warehouse device rather than a single gateway-to-gateway link. Reference: <https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/management-center/device-config/730/management-center-device-config-73/vpn-overview.html>
- **C.** A clientless SSL VPN lets a single user reach selected internal resources through a web browser, which is a remote-access approach for individuals and does not provide an always-on link for an entire site's devices. Reference: <https://www.cisco.com/c/en/us/solutions/small-business/resource-center/security/how-does-a-vpn-work.html>
- **D.** A site-to-site VPN forms a continuous, encrypted tunnel between the security gateways at two locations, so all hosts behind each gateway communicate across the internet without any per-device client software. This fits the warehouse scenario where many devices must reach headquarters automatically. Reference: <https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/management-center/device-config/730/management-center-device-config-73/vpn-overview.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B100-160%209ae91d5c%5D%20A%20logistics%20company%20has%20a%20regional%20distribution%20warehouse%20in&exam=100-160&question=9ae91d5c>)

</details>

## <a id="q-f53842bc"></a>Question 10 · ID f53842bc

*Domain: Essential Security Principles*

When evaluating a hash algorithm for verifying file integrity, you want assurance that an attacker cannot craft a different file that produces the same digest as the original. Which hash property provides this assurance?

- **A.** Forward secrecy
- **B.** Perfect availability
- **C.** Mutual authentication
- **D.** Collision resistance

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Forward secrecy is a key-exchange property ensuring past session keys remain protected if a long-term key is compromised; it does not apply to hash output uniqueness. Reference: <https://csrc.nist.gov/pubs/sp/800/131/a/r2/final>
- **B.** Availability concerns timely access to systems and data and is unrelated to whether two inputs can share a digest.
- **C.** Mutual authentication verifies the identities of two communicating parties and does not address the uniqueness of hash outputs. Reference: <https://datatracker.ietf.org/doc/html/rfc2104>
- **D.** Collision resistance means it is computationally infeasible to find two distinct inputs that hash to the same digest, which prevents an attacker from substituting a different file while preserving the expected hash value. Reference: <https://csrc.nist.gov/pubs/sp/800/107/r1/final>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B100-160%20f53842bc%5D%20When%20evaluating%20a%20hash%20algorithm%20for%20verifying%20file%20integrit&exam=100-160&question=f53842bc>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Cisco. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← Cisco exams](../README.md) · [All exams](../../README.md)
