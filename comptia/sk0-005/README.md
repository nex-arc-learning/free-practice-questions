[← CompTIA exams](../README.md) · [All exams](../../README.md)

# CompTIA SK0-005: Server+ — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [20 more free questions and the full practice exam](<https://nex-arc-learning.com/comptia/sk0-005>)

## <a id="q-fe08ef01"></a>Question 1 · ID fe08ef01

*Domain: Server Administration*

An administrator manages on-premises servers for an e-commerce application. During seasonal sales events, the on-premises environment reaches full capacity. The administrator needs to temporarily extend compute resources to the cloud while keeping the primary database on premises. Which of the following BEST describes this cloud strategy?

- **A.** Resource pooling in a community cloud
- **B.** Cloud bursting in a hybrid cloud
- **C.** Load balancing in a private cloud
- **D.** Auto-scaling in a public cloud

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Resource pooling in a community cloud shares infrastructure among multiple organizations with common concerns. This does not address a single organization's need to temporarily extend its own on-premises capacity to an external cloud environment during seasonal traffic spikes. Reference: <https://csrc.nist.gov/pubs/sp/800/145/final>
- **B.** Cloud bursting is a hybrid cloud technique where an application runs on premises under normal conditions but extends into the public cloud during peak demand periods. NIST SP 800-145 identifies cloud bursting as a characteristic example of hybrid cloud load balancing between clouds. Reference: <https://csrc.nist.gov/pubs/sp/800/145/final>
- **C.** Load balancing in a private cloud distributes traffic across servers within the organization's own exclusive infrastructure. This does not extend capacity beyond the on-premises environment and cannot provide additional compute resources from an external cloud during peak demand. Reference: <https://csrc.nist.gov/pubs/sp/800/145/final>
- **D.** Auto-scaling in a public cloud provisions additional resources within the same public cloud environment. However, this approach requires the entire application including the database to reside in the public cloud rather than maintaining the database on the on-premises infrastructure. Reference: <https://csrc.nist.gov/pubs/sp/800/145/final>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSK0-005%20fe08ef01%5D%20An%20administrator%20manages%20on-premises%20servers%20for%20an%20e-commer&exam=SK0-005&question=fe08ef01>)

</details>

## <a id="q-390bc713"></a>Question 2 · ID 390bc713

*Domain: Server Hardware Installation and Management*

An organization stores 20TB of virtual desktop images for 200 employees. Data analysis shows approximately 80% of the content is identical across images, and projections estimate a 25% increase in images over the next year. Which of the following technologies would provide the GREATEST reduction in physical storage consumption?

- **A.** Enabling data deduplication on the volume hosting the virtual desktop images
- **B.** Implementing SSD-to-HDD storage tiering policies across the virtual desktop image volumes
- **C.** Deploying thin-provisioned LUNs for the volume hosting the virtual desktop image storage
- **D.** Configuring RAID 5 parity striping to optimize disk utilization efficiency for the virtual desktop image files

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Data deduplication identifies and eliminates redundant data blocks across files, replacing duplicates with references to a single unique copy. With 80% identical data across virtual desktop images, deduplication can achieve savings exceeding 80%, dramatically reducing the physical storage footprint both now and as additional images are added. Reference: <https://learn.microsoft.com/en-us/windows-server/storage/data-deduplication/understand>
- **B.** Storage tiering moves data between high-performance SSD and lower-cost HDD media based on access frequency, optimizing performance and cost. While it can reduce expenses, tiering does not eliminate duplicate data blocks and therefore does not reduce the total physical storage consumed by the images. Reference: <https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2012-r2-and-2012/dn789160(v=ws.11)>
- **C.** Thin provisioning allocates physical storage on demand rather than pre-allocating the full volume size, improving utilization of unwritten capacity. However, since the virtual desktop images contain actual data that consumes physical space, thin provisioning does not reduce the footprint of the identical data stored across the images. Reference: <https://learn.microsoft.com/en-us/windows-hardware/drivers/storage/thin-provisioning>
- **D.** RAID 5 provides fault tolerance through distributed parity and offers better capacity utilization than mirroring, but it does not detect or eliminate duplicate data across files. The parity overhead would actually increase total raw storage requirements beyond the data footprint. Reference: <https://www.comptia.org/certifications/server>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSK0-005%20390bc713%5D%20An%20organization%20stores%2020TB%20of%20virtual%20desktop%20images%20for%2020&exam=SK0-005&question=390bc713>)

</details>

## <a id="q-be014116"></a>Question 3 · ID be014116

*Domain: Server Administration*

A server administrator is writing a Python script that pings a list of 15 server hostnames and records whether each one responds. Which of the following scripting constructs should the administrator use to process each hostname in the list?

- **A.** A for loop that iterates over the hostname list
- **B.** An if/else statement that evaluates each hostname individually
- **C.** A function definition that accepts a single hostname as input
- **D.** A variable assignment that stores all hostnames in one string

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** A for loop is the correct Python construct for sequentially processing each item in a collection such as a list. When applied to a list of server hostnames, the for loop executes the same block of code for each hostname, making it the standard approach for repetitive server administration tasks. Reference: <https://docs.python.org/3/tutorial/controlflow.html> and <https://www.comptia.org/certifications/server>
- **B.** An if/else statement is a conditional construct that evaluates whether a condition is true or false and branches execution accordingly. It does not provide iteration capability and would require manually writing a separate conditional branch for each of the 15 hostnames, which is impractical and inefficient. Reference: <https://docs.python.org/3/tutorial/controlflow.html> and <https://www.comptia.org/certifications/server>
- **C.** A function definition creates a reusable block of code that performs a specific task but does not by itself iterate over a list. While defining a function for the ping operation is good practice, a for loop is still required to call that function for each hostname in the list. Reference: <https://docs.python.org/3/tutorial/controlflow.html> and <https://www.comptia.org/certifications/server>
- **D.** Storing all hostnames in a single concatenated string variable makes the data accessible but does not provide a mechanism to process each hostname individually. Additional string parsing would be needed to separate and process each hostname, which is unnecessarily complex compared to iterating over a list. Reference: <https://docs.python.org/3/tutorial/introduction.html> and <https://www.comptia.org/certifications/server>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSK0-005%20be014116%5D%20A%20server%20administrator%20is%20writing%20a%20Python%20script%20that%20pings&exam=SK0-005&question=be014116>)

</details>

## <a id="q-c88c5f4d"></a>Question 4 · ID c88c5f4d

*Domain: Security and Disaster Recovery*

A healthcare organization is configuring retention schedules in the backup software for a file server that stores HIPAA compliance documentation, including security policies and audit logs. Which of the following minimum retention periods should the administrator configure to meet HIPAA requirements?

- **A.** Ten years from the date of initial document archival
- **B.** Six years from creation or last effective date
- **C.** Three years from the date of original document creation
- **D.** One year from completion of the last compliance audit

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** While retaining records longer than the HIPAA minimum is not a regulatory violation, a ten-year period significantly exceeds the six-year requirement and increases storage costs without a corresponding compliance benefit. The question asks for the minimum period mandated by HIPAA, which is six years. Reference: <https://www.hhs.gov/hipaa/for-professionals/security/index.html> and <https://www.comptia.org/certifications/server>
- **B.** HIPAA requires that compliance-related documentation, including policies, procedures, and action plans, be retained for a minimum of six years from the date of creation or the date when the document was last in effect, as specified in CFR 164.316(b)(2)(i). Configuring a six-year retention schedule in the backup software ensures the organization meets this regulatory minimum. Reference: <https://www.hhs.gov/hipaa/for-professionals/security/index.html> and <https://www.comptia.org/certifications/server>
- **C.** A three-year retention period does not correspond to any standard HIPAA documentation retention requirement. Configuring a three-year schedule would cause the backup software to purge compliance documentation three years before the six-year HIPAA minimum expires, creating a significant compliance gap during potential audits. Reference: <https://www.hhs.gov/hipaa/for-professionals/security/index.html> and <https://www.comptia.org/certifications/server>
- **D.** A one-year retention period aligns with PCI-DSS audit log retention requirements, not HIPAA documentation requirements. Retaining HIPAA compliance documentation for only one year would result in premature deletion and leave the organization non-compliant during the remaining five years of the mandatory retention window. Reference: <https://www.hhs.gov/hipaa/for-professionals/security/index.html> and <https://www.comptia.org/certifications/server>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSK0-005%20c88c5f4d%5D%20A%20healthcare%20organization%20is%20configuring%20retention%20schedules&exam=SK0-005&question=c88c5f4d>)

</details>

## <a id="q-8585f10b"></a>Question 5 · ID 8585f10b

*Domain: Troubleshooting*

A server administrator is reviewing disaster recovery metrics after three separate server outages occurred in the past quarter. The total downtime across all three incidents was 12 hours. Which of the following metrics represents the average time it took to restore services per incident?

- **A.** MTTR
- **B.** RPO
- **C.** MTBF
- **D.** RTO

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Mean Time To Repair (MTTR) measures the average time required to restore a system to full functionality after a failure occurs. It is calculated by dividing total downtime by the number of repairs. In this scenario, MTTR equals 12 hours divided by 3 incidents, resulting in a 4-hour average restoration time per incident. Reference: <https://csrc.nist.gov/pubs/sp/800/34/r1/final>
- **B.** Recovery Point Objective (RPO) defines the maximum acceptable amount of data loss measured in time and determines how frequently data should be backed up to minimize loss. RPO does not measure how long a restore takes; it measures acceptable data loss since the last backup. Reference: <https://csrc.nist.gov/pubs/sp/800/53/r5/final>
- **C.** Mean Time Between Failures (MTBF) measures the average operational time between repairable failures of a system, indicating hardware reliability rather than recovery speed. MTBF is calculated by dividing total operational uptime by the number of failures, not total downtime. Reference: <https://www.comptia.org/en-us/certifications/server/>
- **D.** Recovery Time Objective (RTO) is a target metric that defines the maximum allowable duration within which a service must be restored after a disruption. RTO represents an organizational goal, whereas the scenario asks for the measured average of actual recovery times across incidents.

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSK0-005%208585f10b%5D%20A%20server%20administrator%20is%20reviewing%20disaster%20recovery%20metric&exam=SK0-005&question=8585f10b>)

</details>

## <a id="q-69723ff1"></a>Question 6 · ID 69723ff1

*Domain: Security and Disaster Recovery*

A security administrator is selecting an MFA method for server administrators who connect to servers remotely. The security policy requires phishing-resistant authentication for all privileged access. Which of the following BEST meets this requirement?

- **A.** Knowledge-based security questions as a secondary verification
- **B.** SMS-based one-time password sent to a registered mobile device
- **C.** Smart card with PKI certificate-based authentication
- **D.** TOTP application generating time-based one-time passwords

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Security questions are a knowledge-based factor, the same type as passwords. Combining two knowledge factors does not constitute true multi-factor authentication and offers no phishing resistance for securing privileged server accounts. Reference: <https://csrc.nist.gov/glossary/term/multi_factor_authentication> and <https://www.comptia.org/certifications/server>
- **B.** SMS-based OTP is considered the weakest common MFA method because messages can be intercepted through SIM-swapping attacks or SS7 protocol vulnerabilities. It provides no phishing resistance and is not recommended for privileged access. Reference: <https://pages.nist.gov/800-63-3/sp800-63b.html> and <https://www.comptia.org/certifications/server>
- **C.** PKI-based smart card authentication is phishing-resistant because it uses a cryptographic challenge-response protocol bound to the legitimate server identity. The private key never leaves the physical smart card and cannot be intercepted or relayed by an attacker through a phishing site. Reference: <https://pages.nist.gov/800-63-3/sp800-63b.html> and <https://www.comptia.org/certifications/server>
- **D.** While TOTP is a strong second factor, it is not phishing-resistant because a user can be deceived into entering a valid code on a fraudulent website. The attacker can then relay the code to the legitimate server in real time to gain access. Reference: <https://pages.nist.gov/800-63-3/sp800-63b.html> and <https://www.comptia.org/certifications/server>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSK0-005%2069723ff1%5D%20A%20security%20administrator%20is%20selecting%20an%20MFA%20method%20for%20serv&exam=SK0-005&question=69723ff1>)

</details>

## <a id="q-b7187692"></a>Question 7 · ID b7187692

*Domain: Troubleshooting*

A security team investigating a data breach discovers that an external attacker accessed an internal file server over port 445. A review of the firewall ACL reveals a rule permitting all TCP traffic from any source to any destination on all ports. Which of the following BEST describes the root cause of the breach?

- **A.** Port 445 traffic is exempted from stateful firewall inspection by default on most firewalls.
- **B.** An overly permissive firewall rule allowed unrestricted inbound access to the server.
- **C.** The attacker exploited a zero-day vulnerability in the SMB protocol implementation.
- **D.** The server host-based firewall was disabled during a recently scheduled maintenance window.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Port 445 is not exempted from firewall inspection by default. Standard firewall ACL processing applies equally to all port numbers unless explicitly configured otherwise. The traffic was permitted because of the overly broad allow rule in the ACL, not due to any port-specific firewall exemption. Reference: <https://csrc.nist.gov/pubs/sp/800/41/r1/final>
- **B.** A firewall ACL rule that permits all TCP traffic from any source to any destination on all ports effectively bypasses all port-based security controls. This type of overly permissive rule removes the firewall's ability to block unauthorized traffic, directly enabling the attacker to reach the SMB service on port 445 of the file server. Reference: <https://csrc.nist.gov/pubs/sp/800/41/r1/final>
- **C.** While SMB vulnerabilities exist, the question specifies that the ACL review found a rule permitting all TCP traffic. The root cause is the misconfigured firewall rule that allowed the traffic through, not a protocol-level exploit, since even a fully patched server would be exposed by this ACL. Reference: <https://csrc.nist.gov/pubs/sp/800/41/r1/final>
- **D.** A disabled host-based firewall would reduce defense in depth, but the primary root cause identified in the investigation is the network firewall ACL allowing all traffic. The network firewall should have blocked the external traffic regardless of the host-based firewall status on the server. Reference: <https://csrc.nist.gov/pubs/sp/800/123/final>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSK0-005%20b7187692%5D%20A%20security%20team%20investigating%20a%20data%20breach%20discovers%20that%20a&exam=SK0-005&question=b7187692>)

</details>

## <a id="q-33009c5e"></a>Question 8 · ID 33009c5e

*Domain: Server Administration*

A server administrator writes a Python script to validate backup files across multiple remote servers. The script must continue checking remaining servers if one server is unreachable. Which of the following Python constructs should the administrator implement inside the loop?

- **A.** An if/else statement to check the server hostname first
- **B.** A global variable that increments a failure count for each server
- **C.** A try/except block to handle connection errors
- **D.** A sys.exit() call to stop the script when a failure occurs

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** An if/else statement evaluates known conditions but cannot handle unexpected runtime exceptions such as network timeouts or connection refusals that occur when a remote server becomes unreachable during the backup validation attempt. Reference: <https://docs.python.org/3/tutorial/controlflow.html#if-statements>
- **B.** A global variable can record failure counts for later reporting purposes, but it does not provide the exception handling mechanism needed to prevent the script from crashing when a connection error is raised. Reference: <https://docs.python.org/3/faq/programming.html>
- **C.** A try/except block catches runtime exceptions such as connection timeouts or refused connections, allowing the script to log the error for the unreachable server and continue processing the next server in the loop instead of terminating the entire script. Reference: <https://docs.python.org/3/tutorial/errors.html#handling-exceptions>
- **D.** Using sys.exit() would halt the entire script upon encountering the first unreachable server, which directly contradicts the requirement to continue processing the remaining servers in the validation list. Reference: <https://docs.python.org/3/library/sys.html#sys.exit>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSK0-005%2033009c5e%5D%20A%20server%20administrator%20writes%20a%20Python%20script%20to%20validate%20ba&exam=SK0-005&question=33009c5e>)

</details>

## <a id="q-92d5e77e"></a>Question 9 · ID 92d5e77e

*Domain: Troubleshooting*

A server administrator deploys a file server with a NIC team on a switch port configured as a trunk with native VLAN 1 and allowed VLANs 1 and 100. Servers on VLAN 100 report they cannot access the file server. The administrator uses a protocol analyzer and confirms all frames from the file server are leaving the NIC untagged. Which of the following is MOST likely the cause?

- **A.** The protocol analyzer is unable to display VLAN tags when capturing traffic on a teamed interface.
- **B.** The trunk port is automatically pruning VLAN 100 because no active devices are connected to it.
- **C.** The NIC team is not configured with a VLAN ID, so traffic defaults to the native VLAN.
- **D.** The NIC team failover configuration has disabled VLAN tagging on the current standby adapter.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Protocol analyzers are fully capable of capturing and displaying 802.1Q VLAN tags on teamed NIC interfaces. If VLAN tags were present in the outgoing frames, the analyzer would show them. The absence of tags in the capture confirms the server is genuinely sending untagged traffic rather than a capture limitation. Reference: <https://www.comptia.org/certifications/server> and <https://www.wireshark.org>
- **B.** VLAN pruning prevents unnecessary traffic from crossing trunk links when no ports on the remote switch belong to that VLAN. However, the protocol analyzer confirms the file server itself is not generating any VLAN 100 tagged frames, meaning the root cause is the server-side VLAN configuration rather than trunk pruning behavior. Reference: <https://www.comptia.org/certifications/server>
- **C.** When a NIC team does not have a VLAN ID configured, it sends all traffic without 802.1Q tags. On a trunk port, untagged frames are automatically assigned to the native VLAN, which is VLAN 1 in this scenario. Devices on VLAN 100 cannot reach the file server because it is operating on a different broadcast domain. Configuring VLAN 100 on the NIC team will resolve the issue. Reference: <https://www.comptia.org/certifications/server> and <https://standards.ieee.org/ieee/802.1Q/6844/>
- **D.** NIC team failover settings determine which adapter handles traffic during a link failure but do not affect VLAN tagging behavior. VLAN configuration is applied to the team interface as a whole and persists regardless of which physical adapter is currently active or in standby, so failover would not strip VLAN tags.

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSK0-005%2092d5e77e%5D%20A%20server%20administrator%20deploys%20a%20file%20server%20with%20a%20NIC%20team&exam=SK0-005&question=92d5e77e>)

</details>

## <a id="q-8d5b6ea6"></a>Question 10 · ID 8d5b6ea6

*Domain: Server Hardware Installation and Management*

A server administrator is sizing a UPS for a new rack with a total measured load of 1,800 watts. The available UPS units have a power factor of 0.9. Which of the following is the MINIMUM UPS volt-ampere (VA) rating required to support the load?

- **A.** 2,000 VA
- **B.** 1,800 VA
- **C.** 2,700 VA
- **D.** 1,620 VA

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** To convert watts to volt-amperes, divide the total wattage by the power factor: 1,800W divided by 0.9 equals 2,000 VA. The UPS must be rated at a minimum of 2,000 VA to adequately support the 1,800-watt load at the given power factor. Reference: <https://www.comptia.org/certifications/server> and <https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final>
- **B.** A rating of 1,800 VA equals the wattage but does not account for the power factor. Because VA ratings are higher than watts when the power factor is below 1.0, a 1,800 VA UPS would only deliver approximately 1,620 usable watts. Reference: <https://www.comptia.org/certifications/server>
- **C.** While a higher-rated UPS provides additional headroom for future growth, this value exceeds the calculated minimum by 35% and does not reflect the correct formula of watts divided by the power factor for minimum capacity sizing. Reference: <https://www.comptia.org/certifications/server>
- **D.** This value results from incorrectly multiplying watts by the power factor (1,800 x 0.9 = 1,620), which reverses the correct calculation and would significantly undersize the UPS, risking overload and potential shutdown during operation. Reference: <https://www.comptia.org/certifications/server>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSK0-005%208d5b6ea6%5D%20A%20server%20administrator%20is%20sizing%20a%20UPS%20for%20a%20new%20rack%20with%20a&exam=SK0-005&question=8d5b6ea6>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by CompTIA. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← CompTIA exams](../README.md) · [All exams](../../README.md)
