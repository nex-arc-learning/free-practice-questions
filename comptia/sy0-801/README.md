[← CompTIA exams](../README.md) · [All exams](../../README.md)

# CompTIA SY0-801: Security+ — Free Practice Questions

10 sample questions from our full practice exam, with answers and explanations. [20 more free questions and the full practice exam](<https://nex-arc-learning.com/comptia/sy0-801>)

Also free: [What changed from SY0-701 to SY0-801: study worksheet](./what-changed-from-sy0-701.md)

## <a id="q-0f2d7a51"></a>Question 1

*Domain: General Security Concepts*

A small finance team cannot separate the duties of entering and approving payments. As a substitute, an outside accountant checks all completed payments each day for fraud. Which of the following combinations describes the daily check?

- **A.** Compensating and detective
- **B.** Corrective and detective
- **C.** Corrective and preventive
- **D.** Compensating and preventive

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** The check stands in for the separation of duties that the team cannot apply, so it is compensating. It finds fraud in payments that are already completed, so it is also detective. Reference: <https://www.cisa.gov/sites/default/files/c3vp/crr_resources_guides/CRR_Resource_Guide-CM.pdf>
- **B.** Finding fraud is detective, but the check does not limit or reverse the damage. Its second role is to make up for the missing separation of duties. Reference: <https://nvlpubs.nist.gov/nistpubs/ir/2025/NIST.IR.8286r1.pdf>
- **C.** The check neither repairs damage nor keeps a fraudulent payment from being made. It looks for fraud after the payment, in place of a control that is missing. Reference: <https://nvlpubs.nist.gov/nistpubs/ir/2025/NIST.IR.8286r1.pdf>
- **D.** The check does replace a missing control. It is not preventive, however, because the payments have been completed before the accountant looks at them. Reference: <https://nvlpubs.nist.gov/nistpubs/ir/2025/NIST.IR.8286r1.pdf>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSY0-801%200f2d7a51%5D%20A%20small%20finance%20team%20cannot%20separate%20the%20duties%20of%20entering%20&exam=SY0-801&question=0f2d7a51>)

</details>

## <a id="q-f6c4398a"></a>Question 2

*Domain: General Security Concepts*

An upgrade gave a menu option in the backup software a new function. Operators who follow the documented steps exactly now delete older backups. Which of the following should the company do to correct the cause?

- **A.** Retrain the operators.
- **B.** Extend data retention.
- **C.** Update the procedure.
- **D.** Reinstall the software.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Training helps when staff do not know or do not follow the right steps. These operators follow the document exactly, so training on the same document would repeat the error. Reference: <https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-12r1.pdf>
- **B.** Retention schedules set how long backups are kept. A stricter setting might limit the damage if it blocks deletion, but the documented steps would still be wrong. Reference: <https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-34r1.pdf>
- **C.** The upgrade made the documented steps wrong, so everyone who follows them repeats the mistake. Correcting the procedure through change control removes the cause. Reference: <https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-53r5.pdf>
- **D.** Installing the same version again would bring back the same menu. The documented steps would still not match it, and operators would continue to delete older backups. Reference: <https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-128.pdf>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSY0-801%20f6c4398a%5D%20An%20upgrade%20gave%20a%20menu%20option%20in%20the%20backup%20software%20a%20new%20f&exam=SY0-801&question=f6c4398a>)

</details>

## <a id="q-676bb680"></a>Question 3

*Domain: General Security Concepts*

A vendor states that its file encryption product is safer than others because the vendor keeps the encryption algorithm secret. A security administrator rejects this argument. Which of the following should the protection of the encrypted files depend on instead?

- **A.** Secrecy of the source code
- **B.** Secrecy of the salt
- **C.** Secrecy of the nonce
- **D.** Secrecy of the key

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Hiding the source code is the same reliance on obscurity as hiding the algorithm. Reverse engineering of the program can reveal how it works. Reference: <https://cwe.mitre.org/data/definitions/656.html>
- **B.** A salt is a non-secret value that makes the same password produce different keys. The files must stay protected even when an attacker knows the salt. Reference: <https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-132.pdf>
- **C.** A nonce generally does not have to be secret and may be stored or sent with the ciphertext. Schemes such as AES-GCM need a nonce that is unique for each encryption under a key, not a hidden one. Reference: <https://www.rfc-editor.org/rfc/rfc5116.txt>
- **D.** The protection of encrypted data should rest on keeping the key secret, because the algorithm may become public. Someone who knows the algorithm but lacks the key should still be unable to decrypt the files. Reference: <https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-175Br1.pdf>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSY0-801%20676bb680%5D%20A%20vendor%20states%20that%20its%20file%20encryption%20product%20is%20safer%20th&exam=SY0-801&question=676bb680>)

</details>

## <a id="q-d5254159"></a>Question 4

*Domain: Threats, Vulnerabilities, and Attacks*

Which of the following should a company do first to find out which threat information it is missing before it pays for an external threat intelligence feed?

- **A.** Inventory internal logs and sensors
- **B.** Subscribe to open-source feeds
- **C.** Join every available sharing group
- **D.** Compare prices of commercial feeds

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** An inventory of internal sources of threat information helps an organization to identify its knowledge gaps. It can then choose an external source that fills those gaps. Reference: <https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-150.pdf>
- **B.** Open-source feeds are an external source that can fill a gap. The company first has to find out which gap it has. Reference: <https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-150.pdf>
- **C.** Sharing groups supply external information, but joining all of them does not reveal what is missing. It also brings in more data than the company may be able to act on. Reference: <https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-150.pdf>
- **D.** Prices matter once the company knows what it needs. A comparison of offers does not show which information its own tools already provide. Reference: <https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-150.pdf>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSY0-801%20d5254159%5D%20Which%20of%20the%20following%20should%20a%20company%20do%20first%20to%20find%20out&exam=SY0-801&question=d5254159>)

</details>

## <a id="q-a12ed697"></a>Question 5

*Domain: Threats, Vulnerabilities, and Attacks*

An analyst rates a state as a minor threat because its own cyber program is small. The state regularly pays skilled intrusion specialists from abroad. Which of the following is the main flaw in this rating?

- **A.** It treats past attacks as current
- **B.** It leaves out capability that is hired
- **C.** It confuses capability with intent
- **D.** It attributes attacks without proof

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** The rating rests on the present size of the program. No earlier attack is used as evidence, so outdated events are not the problem. Reference: <https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-30r1.pdf>
- **B.** States without a developed cyber program can use commercial tools and the global pool of talent for sophisticated activity. The specialists it can draw on belong in the assessment. Reference: <https://www.cyber.gc.ca/en/guidance/introduction-cyber-threat-environment>
- **C.** Confusing the two would mean judging ability by what the state wants. The analyst did look at ability but counted only the state's own program. Reference: <https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-30r1.pdf>
- **D.** Attribution determines who is responsible for a particular activity. The analyst rates a possible threat and does not assign any attack to the state. Reference: <https://www.cyber.gc.ca/en/guidance/introduction-cyber-threat-environment>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSY0-801%20a12ed697%5D%20An%20analyst%20rates%20a%20state%20as%20a%20minor%20threat%20because%20its%20own%20c&exam=SY0-801&question=a12ed697>)

</details>

## <a id="q-7cea42a6"></a>Question 6

*Domain: Threats, Vulnerabilities, and Attacks*

A utility sends sensor values to its control center over an untrusted IP network. The sensor protocol cannot detect altered messages and cannot be replaced. Which of the following should the utility add to protect the values in transit?

- **A.** Traffic prioritization
- **B.** Encrypted database of readings
- **C.** Authenticated IPsec tunnel
- **D.** Redundant network path

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Prioritization gives important packets preferred delivery. An altered value would be delivered with the same preference. Reference: <https://csrc.nist.gov/glossary/term/quality_of_service>
- **B.** Database encryption protects values after they are stored. The values could already have been altered on the way to the control center. Reference: <https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-82r3.pdf>
- **C.** IPsec works below the sensor protocol, so that protocol can stay in place. With integrity protection enabled, the receiving side can detect and discard altered packets. Reference: <https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-82r3.pdf>
- **D.** A second path helps when a connection fails. Messages on either path could still be altered without detection. Reference: <https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-53r5.pdf>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSY0-801%207cea42a6%5D%20A%20utility%20sends%20sensor%20values%20to%20its%20control%20center%20over%20an%20&exam=SY0-801&question=7cea42a6>)

</details>

## <a id="q-75980d09"></a>Question 7

*Domain: Security Architecture*

An engineer designs the networks of a chemical plant. One of them connects only the devices that support the emergency shutdown system. Which of the following is the best choice for this network because of its high criticality?

- **A.** Separate subnet on office routers
- **B.** Dedicated physical switches
- **C.** Encrypted tunnel over office Wi-Fi
- **D.** Separate VLAN on shared switches

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** A subnet on a shared router is still a logical separation. The safety devices would share hardware with the office network. Reference: <https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-82r3.pdf>
- **B.** Physically separate switches should be considered for high-criticality devices, such as those that support safety systems. A VLAN error on a shared switch then cannot join this network to others. Reference: <https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-82r3.pdf>
- **C.** Encryption protects the content of the traffic, but the safety devices would depend on the shared office network. It offers no separate hardware. Reference: <https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-82r3.pdf>
- **D.** A VLAN can be a cost-effective solution for less critical systems. Here the separation would depend on the configuration of a shared switch. Reference: <https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-82r3.pdf>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSY0-801%2075980d09%5D%20An%20engineer%20designs%20the%20networks%20of%20a%20chemical%20plant.%20One%20of&exam=SY0-801&question=75980d09>)

</details>

## <a id="q-55ba4317"></a>Question 8

*Domain: Security Architecture*

Which of the following failure behaviors should a company choose for the sensor that stops a metal press when a worker's hand is inside, so that a broken sensor cannot lead to an injury?

- **A.** Fail-open
- **B.** Fail-safe
- **C.** Fail-soft
- **D.** Fail-secure

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** A fail-open control lets activity continue without the check. The press would keep running although the sensor could no longer detect a hand. Reference: <https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resolver-dns-firewall-vpc-configuration.html>
- **B.** A fail-safe design ends in a condition that prevents harm to people and equipment. If the sensor breaks, the press stops instead of running without protection. Reference: <https://csrc.nist.gov/glossary/term/fail_safe>
- **C.** A fail-soft design shuts down nonessential functions and keeps the rest running. It does not ensure that the press stops when its protective sensor is broken. Reference: <https://csrc.nist.gov/glossary/term/fail_soft>
- **D.** A fail-secure design preserves the secure state of a system, even if something may be damaged. The company needs protection from injury, not from unauthorized access. Reference: <https://csrc.nist.gov/glossary/term/fail_secure>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSY0-801%2055ba4317%5D%20Which%20of%20the%20following%20failure%20behaviors%20should%20a%20company%20ch&exam=SY0-801&question=55ba4317>)

</details>

## <a id="q-7079b58f"></a>Question 9

*Domain: Security Architecture*

A contract under the General Data Protection Regulation (GDPR) gives a processor general authorization to use subprocessors. The processor now plans to replace one of them. Which of the following must the processor do?

- **A.** Notify the controller in advance
- **B.** Request a new written authorization
- **C.** Notify the controller afterward
- **D.** Notify the supervisory authority

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** With general authorization, the processor must inform the controller of an intended change. The controller then has the opportunity to object. Reference: <https://www.edpb.europa.eu/system/files/documents/2023-10/EDPB_guidelines_202007_controllerprocessor_final_en.pdf>
- **B.** A general authorization already covers the use of subprocessors. A separate authorization for each company belongs to the specific form. Reference: <https://www.edpb.europa.eu/system/files/documents/2023-10/EDPB_guidelines_202007_controllerprocessor_final_en.pdf>
- **C.** A notice after the replacement comes too late. The controller must be able to object to the intended change. Reference: <https://www.edpb.europa.eu/system/files/documents/2023-10/EDPB_guidelines_202007_controllerprocessor_final_en.pdf>
- **D.** The duty to announce an intended replacement is owed to the controller. The rule does not require a notice to the authority. Reference: <https://www.edpb.europa.eu/system/files/documents/2023-10/EDPB_guidelines_202007_controllerprocessor_final_en.pdf>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSY0-801%207079b58f%5D%20A%20contract%20under%20the%20General%20Data%20Protection%20Regulation%20(GDP&exam=SY0-801&question=7079b58f>)

</details>

## <a id="q-9dfdb1a0"></a>Question 10

*Domain: Security Operations*

Some employees turned off the antivirus software on their laptops, and other laptops had outdated signatures. Nobody noticed until an infection occurred. Which of the following would best prevent this?

- **A.** Daily full-disk antivirus scans
- **B.** Network-based antivirus scanning
- **C.** User security awareness training
- **D.** Centrally managed antivirus software

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** A daily scan needs working software with current signatures. It does not run on a laptop where the software was turned off. Reference: <https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-83r1.pdf>
- **B.** Network-based scanning checks files in transit, for example at an email server. It does not stop users from turning off the software on their laptops. Reference: <https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-83r1.pdf>
- **C.** Training can reduce risky behavior. It neither updates the signatures nor shows the security team which laptops are unprotected. Reference: <https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-83r1.pdf>
- **D.** With central management, administrators control the settings and see which hosts are outdated. Users should not be able to disable the software. Reference: <https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-83r1.pdf>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSY0-801%209dfdb1a0%5D%20Some%20employees%20turned%20off%20the%20antivirus%20software%20on%20their%20la&exam=SY0-801&question=9dfdb1a0>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by CompTIA. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← CompTIA exams](../README.md) · [All exams](../../README.md)
