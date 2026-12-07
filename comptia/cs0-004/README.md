[← CompTIA exams](../README.md) · [All exams](../../README.md)

# CompTIA CS0-004: CySA+ — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [20 more free questions and the full practice exam](<https://nex-arc-learning.com/comptia/cs0-004>)

## <a id="q-f4bf5595"></a>Question 1 · ID f4bf5595

*Domain: Security Operations*

An auditor finds that the SOC's data breach playbook was approved three years ago and has not changed since. The SOC manager responds that approval by the CISO proves the playbook works and that no review is needed. Which of the following best describes the flaw in this reasoning?

- **A.** Systems and contacts may have changed since approval
- **B.** Playbooks must be approved by an external auditor
- **C.** Three-year-old documents cannot be stored
- **D.** The CISO lacks authority to approve playbooks

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct. Initial approval does not show the procedure still matches current systems, response dependencies and contacts; it must be exercised and updated. NIST SP 800-61r3 (ID.IM-04) states incident response plans should be established, communicated, maintained and improved. Reference: <https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-61r3.pdf>
- **B.** Incorrect. No such requirement applies; internal ownership is normal. CISA recommends fine-tuning playbooks after responses, showing ongoing maintenance is expected. Reference: <https://www.cisa.gov/news-events/news/lessons-cisas-cyber-incident>
- **C.** Incorrect. Storage is irrelevant to whether the procedure still works. CISA's playbooks call for reviewing and updating roles, responsibilities and procedures after incidents. Reference: <https://www.cisa.gov/sites/default/files/2024-08/Federal_Government_Cybersecurity_Incident_and_Vulnerability_Response_Playbooks_508C.pdf>
- **D.** Incorrect. The approver's authority is not the issue; the procedure's currency is. NIST SP 800-84 says exercises should be held following organizational changes or updates to plans. Reference: <https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-84.pdf>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BCS0-004%20f4bf5595%5D%20An%20auditor%20finds%20that%20the%20SOC's%20data%20breach%20playbook%20was%20app&exam=CS0-004&question=f4bf5595>)

</details>

## <a id="q-f22aa644"></a>Question 2 · ID f22aa644

*Domain: Security Operations*

Network segmentation separates assets into zones and permits only defined traffic between them. A SIEM alert shows a print server in the office zone opening SQL connections to a host in the database zone. How should this traffic be assessed?

- **A.** Ignore it because the database uses encryption
- **B.** Accept it since both zones use private IPs
- **C.** Treat it as normal since both are internal hosts
- **D.** Check it against the allowed paths between the zones

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Incorrect. Encryption protects the session content and says nothing about whether the path is allowed. Reference: <https://www.cisa.gov/sites/default/files/2025-07/ZT-Microsegmentation-Guidance-Part-One_508c.pdf>
- **B.** Incorrect. Private addressing is not a restriction and does not make the flow expected. Reference: <https://attack.mitre.org/techniques/T1046/>
- **C.** Incorrect. Zero Trust grants no implicit trust to internal location, so internal origin proves nothing. Reference: <https://csrc.nist.gov/pubs/sp/800/207/final>
- **D.** Correct. Segmentation limits connections to defined zones, so the permitted paths determine whether cross-zone traffic is expected; unexpected flows can indicate lateral movement. References: <https://www.cisa.gov/sites/default/files/2025-07/ZT-Microsegmentation-Guidance-Part-One_508c.pdf> and <https://csrc.nist.gov/pubs/sp/800/207/final>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BCS0-004%20f22aa644%5D%20Network%20segmentation%20separates%20assets%20into%20zones%20and%20permits&exam=CS0-004&question=f22aa644>)

</details>

## <a id="q-41c33209"></a>Question 3 · ID 41c33209

*Domain: Security Operations*

An incoming analyst reads this handoff note: Case: IR-4471 \| Host: FIN-WS-22 Evidence: memory image stored, hash recorded Actions: host isolated 21:40 Pending: decide whether to disable user jlee Which of the following critical items is missing from the note?

- **A.** Who owns the pending decision
- **B.** A copy of the SOC's incident response policy
- **C.** The host's full hardware specifications
- **D.** The analyst's favorite SIEM query

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct. The note records state, evidence and actions, but not who is responsible for the outstanding account decision, so it may be left unresolved. NIST SP 800-61r3 recommends tracking the status and expected time frame of each assigned action and considering an incident lead for each incident. Reference: <https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-61r3.pdf>
- **B.** Incorrect. The policy is available separately and does not assign the pending decision. NIST SP 800-61r3 lists roles and authorities in policy, while each incident's assignments are tracked in its record. References: <https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-61r3.pdf> and <https://www.cisa.gov/resources-tools/resources/federal-government-cybersecurity-incident-and-vulnerability-response-playbooks>
- **C.** Incorrect. Hardware details are rarely needed to continue the case and are not a handoff essential. The Canadian Centre for Cyber Security advises defining use cases first and assessing how much data to collect from them. Reference: <https://www.cyber.gc.ca/en/guidance/using-security-information-event-management-tools-manage-cyber-security-risks-itsm80024>
- **D.** Incorrect. Personal query preferences do not affect case continuity. CISA's playbooks focus handoff-relevant records on affected systems, activity and impact. Reference: <https://www.cisa.gov/sites/default/files/2024-08/Federal_Government_Cybersecurity_Incident_and_Vulnerability_Response_Playbooks_508C.pdf>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BCS0-004%2041c33209%5D%20An%20incoming%20analyst%20reads%20this%20handoff%20note%3A%20Case%3A%20IR-4471%20%7C&exam=CS0-004&question=41c33209>)

</details>

## <a id="q-af348a67"></a>Question 4 · ID af348a67

*Domain: Vulnerability Management*

A development team is building a payments microservice that will not have a deployable build for another six weeks. The security lead wants injection flaws found now, directly in the source code committed to the repository. Which of the following testing methods should the analyst recommend?

- **A.** Dynamic scanning
- **B.** Penetration testing
- **C.** Static analysis
- **D.** Dependency scanning

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Incorrect. DAST tools scan a running web application from the outside; no deployable build exists yet to exercise. Reference: <https://community.owasp.org/Vulnerability_Scanning_Tools>
- **B.** Incorrect. Penetration testing attempts to defeat the security features of a working system, which does not exist yet. Reference: <https://csrc.nist.gov/glossary/term/penetration_testing>
- **C.** Correct. Static application security testing analyzes source code or compiled code without a running application, so it can run during development before anything is deployable. Reference: <https://community.owasp.org/Source_Code_Analysis_Tools>
- **D.** Incorrect. Software composition analysis checks third-party dependencies for known vulnerabilities; it does not analyze the team's own code for injection flaws. Reference: <https://owasp.org/projects/dependency-check>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BCS0-004%20af348a67%5D%20A%20development%20team%20is%20building%20a%20payments%20microservice%20that%20&exam=CS0-004&question=af348a67>)

</details>

## <a id="q-848788ca"></a>Question 5 · ID 848788ca

*Domain: Incident Response and Management*

An analyst needs connection records for a remote employee whose home router is personally owned and outside company control. The employee declined to provide access, and counsel confirms there is no basis to compel it. Which of the following should the analyst do next?

- **A.** Use the corporate VPN logs as an alternative source
- **B.** Close the investigation for lack of evidence
- **C.** Log in to the router with its default password
- **D.** Take the router during a scheduled home visit

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct. When direct collection is unavailable, consider authorized alternative sources; the organization controls its own VPN concentrator logs. NIST SP 800-86 recommends identifying alternate data sources. Incident handling also calls for coordination with legal departments. References: <https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-86.pdf> and <https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-61r3.pdf> and <https://www.cyber.gc.ca/en/guidance/cyber-security-privacy-risk-management/itsp10033/incident-response>
- **B.** Incorrect. Authorized alternative sources remain available, so closing is premature. Reference: <https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-61r3.pdf>
- **C.** Incorrect. Accessing a personally owned device without authority is unauthorized access. Reference: <https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-86.pdf>
- **D.** Incorrect. Seizing personal property without authority repeats the same authority failure. Reference: <https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-86.pdf>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BCS0-004%20848788ca%5D%20An%20analyst%20needs%20connection%20records%20for%20a%20remote%20employee%20wh&exam=CS0-004&question=848788ca>)

</details>

## <a id="q-d56be31a"></a>Question 6 · ID d56be31a

*Domain: Vulnerability Management*

An analyst's fingerprinting tool reports that a host is "Linux 3.x (78% confidence)", but the asset owner says it is a network storage appliance. The analyst knows firewalls and administrators can alter how hosts respond. Which of the following conclusions is best supported?

- **A.** The fingerprint is an uncertain inference to confirm with other evidence.
- **B.** The fingerprint proves the host is Linux, so the owner is mistaken.
- **C.** Low confidence means removing the host from the inventory.
- **D.** The topology map should decide which operating system this host really runs.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct. Fingerprinting infers a device type from observed responses, and those responses can be shaped by filtering or deliberate configuration, so the result should be confirmed (for example with the owner or an authenticated check). NIST SP 800-115 states OS fingerprinting is not foolproof because firewalls block traffic and administrators can configure nonstandard responses. References: <https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-115.pdf> and <https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-53r5.pdf>
- **B.** Incorrect. A probabilistic fingerprint does not override other evidence; NIST SP 800-115 says OS fingerprinting is not foolproof. Reference: <https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-115.pdf>
- **C.** Incorrect. Uncertainty about device type is a reason to reconcile, not to delete; NIST SP 800-53 CM-8 requires an inventory that accurately reflects the system. Reference: <https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-53r5.pdf>
- **D.** Incorrect. A topology map shows connectivity, not operating systems; NIST defines network mapping as producing a network map. Reference: <https://csrc.nist.gov/glossary/term/network_mapping>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BCS0-004%20d56be31a%5D%20An%20analyst's%20fingerprinting%20tool%20reports%20that%20a%20host%20is%20%22Lin&exam=CS0-004&question=d56be31a>)

</details>

## <a id="q-07b818a7"></a>Question 7 · ID 07b818a7

*Domain: Incident Response and Management*

After a ransomware incident, the restore queue follows the order in which systems were imaged: 1 HR portal 2 ERP application servers 3 File server with user shares 4 Domain controllers and DNS The ERP application, the organization's most critical service, authenticates users through the directory. Which of the following should be restored first?

- **A.** ERP application servers
- **B.** The HR portal
- **C.** Domain controllers and DNS
- **D.** The file server with user shares

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Incorrect. The ERP is the critical service, but restoring it before its authentication dependency delivers no usable function. Reference: <https://www.cisa.gov/stopransomware/ransomware-guide>
- **B.** Incorrect. It is first only because it was imaged first; it is neither the most critical service nor a dependency. Reference: <https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-61r3.pdf>
- **C.** Correct. Restoration is prioritized by critical services and the systems they depend on; the ERP cannot deliver a usable business function until directory and name services are back. CISA advises prioritizing restoration by a critical asset list that includes the systems those assets depend on. References: <https://www.cisa.gov/stopransomware/ransomware-guide> and <https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-61r3.pdf>
- **D.** Incorrect. User shares matter, but they also depend on directory services and are less critical than the ERP. Reference: <https://www.cisa.gov/stopransomware/ive-been-hit-ransomware>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BCS0-004%2007b818a7%5D%20After%20a%20ransomware%20incident%2C%20the%20restore%20queue%20follows%20the%20o&exam=CS0-004&question=07b818a7>)

</details>

## <a id="q-6354ce51"></a>Question 8 · ID 6354ce51

*Domain: Vulnerability Management*

During an approved weekend scan window, a WAN link to a remote branch saturates and the branch's VoIP calls drop. The scan targets all 900 branch hosts at once from the headquarters scanner. The weekend window cannot be changed. Which of the following is the best adjustment?

- **A.** Stop scanning the branch and rely on annual penetration tests there.
- **B.** Split the branch into smaller scan batches with lower concurrency.
- **C.** Run a deeper policy with more plugins so fewer weekends are needed.
- **D.** Move the unchanged all-hosts scan to Sunday night instead of Saturday.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Incorrect. Annual testing leaves long gaps in vulnerability visibility; CIS Control 7 calls for continuously assessing vulnerabilities on all enterprise assets. Reference: <https://www.cisecurity.org/controls/continuous-vulnerability-management>
- **B.** Correct. The window is fixed and already off-peak, so the scan's volume over the WAN link must drop: split the 900 hosts into smaller batches and lower concurrency. NIST SP 800-115 notes network-based vulnerability scanning can harm network segments through which scanning traffic traverses, and that high-volume discovery can slow traffic or drop packets. References: <https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-115.pdf> and <https://www.cisecurity.org/controls/continuous-vulnerability-management>
- **C.** Incorrect. A deeper policy sends more checks per host and increases load on the saturated link; NIST SP 800-53 RA-5(3) distinguishes scan depth, which raises the work per component. Reference: <https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-53r5.pdf>
- **D.** Incorrect. The same volume over the same link produces the same saturation on another night; NIST SP 800-115 attributes such impact to the amount of scanning traffic. Reference: <https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-115.pdf>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BCS0-004%206354ce51%5D%20During%20an%20approved%20weekend%20scan%20window%2C%20a%20WAN%20link%20to%20a%20remo&exam=CS0-004&question=6354ce51>)

</details>

## <a id="q-32faa27a"></a>Question 9 · ID 32faa27a

*Domain: Reporting and Communication*

A SOC metric defines mean time to respond as the interval from an alert reaching the queue to an analyst's first containment action. The value rose from 20 minutes to 3 hours. Detection timestamps are unchanged, and the queue shows alerts waiting unassigned overnight. Which action targets the measured delay?

- **A.** Add new detections
- **B.** Redefine the metric to start at triage
- **C.** Fix overnight queue staffing
- **D.** Shorten the log retention period

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Incorrect. Detection happens before the clock starts, so more coverage does not shorten the measured queue delay. NIST SP 800-55v1 says the implementation evidence should identify probable causes of unsatisfactory results. Reference: <https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-55v1.pdf>
- **B.** Incorrect. Moving the start event hides the queue delay instead of fixing it. NIST SP 800-55v1 says keeping metrics consistent over time supports trend evaluation. Reference: <https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-55v1.pdf>
- **C.** Correct. The metric starts at notification, so the bottleneck is after detection, in assignment. The FISMA CIO metrics define a similar post-alert interval, time between receiving and investigating an alert, and NIST SP 800-61r3 (RS.MA-04 R1) calls for tracking status to spot incidents needing more resources. References: <https://www.cisa.gov/sites/default/files/2026-09/fy26-fy27-fisma-cio-metrics-508.pdf> and <https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-61r3.pdf>
- **D.** Incorrect. Retention has no bearing on how quickly an analyst acts. NIST SP 800-55v1 says a measure's formula defines what is being assessed. Reference: <https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-55v1.pdf>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BCS0-004%2032faa27a%5D%20A%20SOC%20metric%20defines%20mean%20time%20to%20respond%20as%20the%20interval%20fr&exam=CS0-004&question=32faa27a>)

</details>

## <a id="q-3a76c7d4"></a>Question 10 · ID 3a76c7d4

*Domain: Reporting and Communication*

Open high-severity findings by month: January 410, February 402, March 655 In March, the team switched every Windows server from unauthenticated to authenticated scanning. A director asks whether remediation performance got worse in March. Which of the following should the analyst do?

- **A.** Remove the authenticated-scan results from the March totals
- **B.** Attribute the entire March increase to the new scanning method
- **C.** Report that remediation performance declined sharply in March
- **D.** Flag the method change and compare like-for-like data

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Incorrect. Discarding the more accurate data hides exposure that is now visible. The CISA guide says recorded vulnerability data provides historical information that may be used as part of measuring effectiveness. Reference: <https://www.cisa.gov/sites/default/files/publications/CRR_Resource_Guide-VM_0.pdf>
- **B.** Incorrect. A method change makes a rise plausible but does not prove that every additional finding came from it; new vulnerabilities or slower remediation may coexist. NIST SP 800-115 notes that scanners also have high false negative rates, so neither period's count is a complete measure of what is present. Reference: <https://nvlpubs.nist.gov/nistpubs/legacy/sp/nistspecialpublication800-115.pdf>
- **C.** Incorrect. The measurement changed between February and March, so the rise cannot be read directly as a remediation decline. NIST SP 800-40 Rev. 4 warns that inaccurate low-level metrics give a misleading picture of the vulnerability management program. Reference: <https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-40r4.pdf>
- **D.** Correct. NIST SP 800-40 Rev. 4 notes that unauthenticated scans generally underreport vulnerabilities, so a switch in method can reveal findings that were present but invisible. The counts alone cannot say how much of the rise is new visibility, so the analyst should note the change and compare populations scanned the same way before drawing a conclusion. The CISA guide likewise treats newly introduced detection methodologies as a change that warrants review. References: <https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-40r4.pdf> and <https://www.cisa.gov/sites/default/files/publications/CRR_Resource_Guide-VM_0.pdf>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BCS0-004%203a76c7d4%5D%20Open%20high-severity%20findings%20by%20month%3A%20January%20410%2C%20February%20&exam=CS0-004&question=3a76c7d4>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by CompTIA. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← CompTIA exams](../README.md) · [All exams](../../README.md)
