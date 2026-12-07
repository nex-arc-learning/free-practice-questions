[← CompTIA exams](../README.md) · [All exams](../../README.md)

# CompTIA PT0-003: PenTest+ — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [20 more free questions and the full practice exam](<https://nex-arc-learning.com/comptia/pt0-003>)

## <a id="q-5293b931"></a>Question 1 · ID 5293b931

*Domain: Post-exploitation and Lateral Movement*

During an internal Active Directory engagement, a penetration tester used Responder and Mimikatz to capture an NTLM hash for a privileged account, then replayed it across the subnet with CrackMapExec to gain SMB access to multiple hosts. The tester also used GetUserSPNs to request service tickets for several service accounts and cracked their passwords offline with Hashcat. The findings are documented per PTES, and the client wants the single remediation that addresses the root cause of both demonstrated attacks. Which of the following recommendations should the tester prioritize?

- **A.** Disable legacy NTLM authentication domain-wide and migrate service accounts to group Managed Service Accounts (gMSAs) that use long, automatically managed passwords.
- **B.** Require multifactor authentication for every remote VPN connection into the corporate network.
- **C.** Apply the outstanding operating-system security patches identified by the unauthenticated Nessus vulnerability scan.
- **D.** Deploy a web application firewall in front of all internal web applications and enable strict server-side input validation so that injection and cross-site scripting payloads are filtered before they ever reach the application back end.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Disabling NTLM removes the protocol that makes pass-the-hash possible, while gMSAs assign 120-character randomized passwords that make Kerberoasted service tickets infeasible to crack offline — together addressing the root cause of both demonstrated attacks. Reference: <https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/group-managed-service-accounts/group-managed-service-accounts/group-managed-service-accounts-overview>
- **B.** MFA on the VPN hardens external remote access but does nothing to stop an attacker already inside the domain from replaying captured hashes or cracking service tickets, leaving both demonstrated root causes intact. Reference: <https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/security-policy-settings/network-security-restrict-ntlm-ntlm-authentication-in-this-domain>
- **C.** Patching remediates specific software CVEs but does not change how authentication credentials are stored or transmitted; pass-the-hash and Kerberoasting abuse legitimate protocol behavior, not unpatched code flaws. Reference: <https://attack.mitre.org/techniques/T1558/003/>
- **D.** A WAF protects web applications from injection and scripting attacks at the HTTP layer; it has no effect on NTLM hash replay over SMB or on offline cracking of Kerberos service tickets, so it addresses an unrelated finding category. Reference: <https://attack.mitre.org/techniques/T1550/002/>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPT0-003%205293b931%5D%20During%20an%20internal%20Active%20Directory%20engagement%2C%20a%20penetratio&exam=PT0-003&question=5293b931>)

</details>

## <a id="q-c59c9452"></a>Question 2 · ID c59c9452

*Domain: Attacks and Exploits*

A penetration tester is evaluating an AI agent that accepts image uploads and has tools for reading and writing files to a corporate SharePoint site. Which of the following approaches would MOST effectively demonstrate a chained prompt injection and excessive agency vulnerability?

- **A.** Use social engineering to obtain developer API credentials for the agent's model service
- **B.** Upload an image with hidden instructions directing the agent to exfiltrate files via its write tool
- **C.** Submit repeated queries to extract memorized training data from the agent's underlying model
- **D.** Send an oversized image payload to exhaust the agent's computational processing resources

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Social engineering to obtain API credentials is a traditional access-based attack targeting human operators, not a demonstration of how prompt injection chains with excessive agency vulnerabilities within the AI agent. This approach bypasses the agent entirely rather than exploiting its tool-use permissions. Reference: <https://owasp.org/www-community/attacks/PromptInjection> and <https://www.comptia.org/certifications/pentest>
- **B.** Chaining prompt injection with excessive agency requires exploiting both a multi-modal input vector and the agent's overly permissive tool access. Embedding hidden instructions in an uploaded image that direct the agent to misuse its file write tool demonstrates how indirect prompt injection through a visual input can trigger unauthorized file operations via excessive agency, validating both vulnerabilities in a single attack chain. Reference: <https://genai.owasp.org/llmrisk/llm062025-excessive-agency/> and <https://www.comptia.org/certifications/pentest>
- **C.** Training data extraction, sometimes called a model inversion attack, tests for sensitive information disclosure from the model's training pipeline. This does not demonstrate the chained exploitation of prompt injection and excessive agency in the agent's tool-use capabilities and targets a different vulnerability class entirely. Reference: <https://genai.owasp.org/llmrisk/llm022025-sensitive-information-disclosure/> and <https://www.comptia.org/certifications/pentest>
- **D.** Sending oversized payloads tests for unbounded consumption or denial-of-service vulnerabilities, not for the chained exploitation of prompt injection and excessive agency. This approach targets service availability rather than demonstrating unauthorized tool use through manipulated agent behavior. Reference: <https://genai.owasp.org/llmrisk/llm102025-unbounded-consumption/> and <https://www.comptia.org/certifications/pentest>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPT0-003%20c59c9452%5D%20A%20penetration%20tester%20is%20evaluating%20an%20AI%20agent%20that%20accepts%20&exam=PT0-003&question=c59c9452>)

</details>

## <a id="q-be23d644"></a>Question 3 · ID be23d644

*Domain: Attacks and Exploits*

A penetration tester identifies that the target organization's endpoint protection solution hooks the LoadLibrary Windows API to detect DLL injection attempts. Which of the following techniques should the tester use to bypass this specific security control?

- **A.** DLL side-loading through a trusted application's import table
- **B.** DLL search order hijacking by planting a malicious DLL on disk
- **C.** Standard DLL injection via CreateRemoteThread and LoadLibrary
- **D.** Reflective DLL injection, which maps the DLL manually in memory

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** DLL side-loading causes a legitimate application to load a malicious DLL through its normal import resolution, which ultimately invokes LoadLibrary. The endpoint protection's hook on LoadLibrary would still detect this loading operation. Reference: <https://attack.mitre.org/techniques/T1574/002/>
- **B.** DLL search order hijacking relies on a legitimate application eventually calling LoadLibrary to load the planted DLL through the Windows search order. The LoadLibrary hook would detect the malicious DLL when it is loaded through this standard mechanism. Reference: <https://attack.mitre.org/techniques/T1574/001/>
- **C.** Standard DLL injection uses CreateRemoteThread to invoke LoadLibrary in the target process, which directly triggers the API hook the endpoint protection has placed on LoadLibrary. This technique would be immediately detected by the control described in the scenario. Reference: <https://attack.mitre.org/techniques/T1055/001/>
- **D.** Reflective DLL injection bypasses LoadLibrary by including its own loader that manually performs address relocation and import resolution directly in the target process's memory space. Because LoadLibrary is never called, the endpoint protection's API hook is not triggered. Reference: <https://attack.mitre.org/techniques/T1055/001/>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPT0-003%20be23d644%5D%20A%20penetration%20tester%20identifies%20that%20the%20target%20organization&exam=PT0-003&question=be23d644>)

</details>

## <a id="q-e9cbdfaf"></a>Question 4 · ID e9cbdfaf

*Domain: Attacks and Exploits*

A penetration tester is assessing an internal report-generation application that echoes a user-supplied report title back into the rendered page. The tester first runs sqlmap against the title parameter, but sqlmap reports the parameter is not injectable and no quote-based database errors are returned. Working manually in Burp Suite Repeater, the tester then submits {{7\*7}} and observes '49' in the server response body, while {{7\*8}} returns '56'. Which of the following injection classes best explains this server-side arithmetic evaluation and presents a path to remote code execution?

- **A.** Server-side template injection (SSTI)
- **B.** XML external entity (XXE) injection
- **C.** SQL injection
- **D.** OS command injection

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** The template engine evaluated the expression {{7\*7}} server-side and returned its computed result, which is the defining indicator of SSTI. Because many engines expose object and method access, SSTI commonly escalates to remote code execution. The absence of database errors and sqlmap's negative result reinforce that the query layer is not involved.
- **B.** XXE abuses an XML parser processing external entity declarations to read files or reach internal services, and it requires XML input with a crafted DOCTYPE. The field is evaluating template arithmetic, not parsing XML entities, so XXE does not explain the '49' result. Reference: <https://cheatsheetseries.owasp.org/cheatsheets/XML_External_Entity_Prevention_Cheat_Sheet.html>
- **C.** sqlmap reported the parameter was not injectable and no quote-based database errors appeared, indicating the payload is not reaching a SQL query. SQL injection would not arithmetically evaluate a template expression like {{7\*7}} into '49' in the rendered output. Reference: <https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/07-Input_Validation_Testing/05-Testing_for_SQL_Injection>
- **D.** OS command injection executes shell commands passed to a system call, typically confirmed with command separators such as semicolons or pipes rather than mathematical template expressions. Returning '49' from {{7\*7}} reflects template rendering, not direct shell execution. Reference: <https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/07-Input_Validation_Testing/12-Testing_for_Command_Injection>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPT0-003%20e9cbdfaf%5D%20A%20penetration%20tester%20is%20assessing%20an%20internal%20report-generat&exam=PT0-003&question=e9cbdfaf>)

</details>

## <a id="q-c104fdae"></a>Question 5 · ID c104fdae

*Domain: Attacks and Exploits*

After compromising a Linux host, a penetration tester discovers that /usr/bin/find has the SUID bit set and is owned by root. The tester references GTFOBins and runs: find . -exec /bin/sh -p \\; -quit. Which of the following explains why the -p flag is necessary for this attack to succeed?

- **A.** It instructs the shell to load and execute login profile scripts for the root account
- **B.** It prevents the shell from dropping elevated privileges when real and effective user IDs differ
- **C.** It forces the shell to run in a persistent mode that survives session disconnection
- **D.** It configures the shell to bypass AppArmor mandatory access control enforcement

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Loading login profile scripts is controlled by the -l (login) flag, not the -p flag. The -p flag specifically controls effective user ID handling when real and effective UIDs do not match. Reference: <https://attack.mitre.org/techniques/T1548/001/>
- **B.** When the shell detects that the effective UID differs from the real UID, as occurs with SUID binaries, it drops the effective UID back to the real UID by default. The -p flag overrides this behavior, preserving the elevated effective UID inherited from the SUID binary. Reference: <https://attack.mitre.org/techniques/T1548/001/> and <https://gtfobins.github.io/gtfobins/find/>
- **C.** The -p flag does not control session persistence or terminal handling. Session persistence is managed by tools like tmux or screen, not by shell invocation flags applied during SUID exploitation. Reference: <https://attack.mitre.org/techniques/T1548/001/>
- **D.** The -p flag does not interact with AppArmor or any mandatory access control framework. AppArmor policies are enforced at the kernel level independently of shell privilege flags used during invocation. Reference: <https://attack.mitre.org/techniques/T1548/001/>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPT0-003%20c104fdae%5D%20After%20compromising%20a%20Linux%20host%2C%20a%20penetration%20tester%20discov&exam=PT0-003&question=c104fdae>)

</details>

## <a id="q-9055ac7b"></a>Question 6 · ID 9055ac7b

*Domain: Vulnerability Discovery and Analysis*

During a DAST assessment using Burp Suite, the automated scanner flags a potential SQL injection vulnerability in a product search parameter with high confidence. Before documenting the finding in the report, the tester needs to manually resend the intercepted request with modified SQL payloads and carefully examine each server response to confirm exploitability. Which of the following Burp Suite tools is most appropriate for this validation?

- **A.** Repeater
- **B.** Decoder
- **C.** Intruder
- **D.** Comparer

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Repeater allows the tester to take an individual HTTP request, manually modify specific parameters or payload values, and resend the request to observe the server response in real time. This iterative workflow is ideal for manually validating and confirming scanner findings before including them in a report. Reference: <https://portswigger.net/burp/documentation/desktop/tools/repeater> and <https://www.comptia.org/certifications/pentest>
- **B.** Decoder transforms data between encoding schemes such as Base64, URL encoding, and HTML entities to reveal underlying data formats. It does not send HTTP requests to the target application and cannot be used to validate SQL injection or other runtime vulnerabilities. Reference: <https://portswigger.net/burp/documentation/desktop/tools/decoder> and <https://www.comptia.org/certifications/pentest>
- **C.** Intruder is designed for automated attacks that deliver multiple payloads from a wordlist to defined positions in an HTTP request template. While useful for large-scale fuzzing and brute-force tasks, it is not optimized for the iterative single-request testing workflow needed to confirm a specific finding. Reference: <https://portswigger.net/burp/documentation/desktop/tools/intruder> and <https://www.comptia.org/certifications/pentest>
- **D.** Comparer highlights differences between two data items such as HTTP requests or responses to identify subtle variations in content or behavior. While useful for comparing baseline and attack responses, it does not send requests or allow manual parameter modification for testing. Reference: <https://portswigger.net/burp/documentation/desktop/tools/comparer> and <https://www.comptia.org/certifications/pentest>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPT0-003%209055ac7b%5D%20During%20a%20DAST%20assessment%20using%20Burp%20Suite%2C%20the%20automated%20sca&exam=PT0-003&question=9055ac7b>)

</details>

## <a id="q-8cf67557"></a>Question 7 · ID 8cf67557

*Domain: Reconnaissance and Enumeration*

A penetration tester uses the Metasploit auxiliary/scanner/snmp/snmp\_enum module against an internal router at 10.10.10.1. After setting RHOSTS and running the module, no data is returned. The tester confirms UDP port 161 is open on the target. Which of the following is the most likely reason for the empty results?

- **A.** The module requires valid SMBUser and SMBPass credentials to authenticate to the network device.
- **B.** The module only supports SNMPv3 queries and cannot communicate with SNMPv1 or SNMPv2c agents.
- **C.** The target SNMP community string differs from the module default value of 'public'.
- **D.** The RPORT option must be manually changed from the default TCP transport to UDP for SNMP communication.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** SMBUser and SMBPass are options for SMB-based Metasploit auxiliary modules such as smb\_enumshares. SNMP modules use community strings for SNMPv1/v2c or User-based Security Model credentials for SNMPv3, not SMB authentication parameters. Reference: <https://www.comptia.org/certifications/pentest> and <https://docs.metasploit.com/>
- **B.** The Metasploit snmp\_enum module supports SNMPv1 and SNMPv2c by default using community string authentication. It is not limited to SNMPv3 and successfully queries the older protocol versions commonly found on network infrastructure devices. Reference: <https://www.comptia.org/certifications/pentest> and <https://docs.metasploit.com/>
- **C.** The snmp\_enum module defaults to the community string 'public' for SNMPv1/v2c authentication. If the target device uses a custom community string, queries will fail authentication and no OID data is returned. The tester must set the COMMUNITY option to the correct value. Reference: <https://www.comptia.org/certifications/pentest> and <https://www.cisa.gov/news-events/alerts/2017/06/05/reducing-risk-snmp-abuse>
- **D.** The snmp\_enum module is preconfigured to use UDP port 161, which is the standard transport for SNMP. No manual transport protocol change is required, and the module handles UDP communication automatically when executed. Reference: <https://www.comptia.org/certifications/pentest> and <https://csrc.nist.gov/publications/detail/sp/800-115/final>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPT0-003%208cf67557%5D%20A%20penetration%20tester%20uses%20the%20Metasploit%20auxiliary%2Fscanner%2Fs&exam=PT0-003&question=8cf67557>)

</details>

## <a id="q-4f643363"></a>Question 8 · ID 4f643363

*Domain: Reconnaissance and Enumeration*

During OSINT reconnaissance, a penetration tester uses Maltego to investigate a target organization. The tester places a Domain entity on the graph and runs transforms that return IP Address entities. Additional transforms on each IP address reveal associated WHOIS records, email addresses, and person names displayed as interconnected nodes. Which of the following best describes the capability being demonstrated?

- **A.** Automated vulnerability assessment of discovered network infrastructure
- **B.** Active DNS zone transfer enumeration against the authoritative nameserver
- **C.** Iterative entity-to-entity transformation for visual data correlation
- **D.** Brute-force subdomain enumeration using built-in dictionary wordlists

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Maltego is a link analysis and OSINT correlation platform, not a vulnerability scanner. It discovers and visualizes relationships between entities such as domains, IP addresses, and persons but does not identify exploitable weaknesses or assess vulnerability severity ratings on discovered infrastructure. Reference: <https://www.comptia.org/certifications/pentest> and <https://academy.maltego.com/>
- **B.** DNS zone transfers are a specific active reconnaissance technique that requests all DNS records directly from a nameserver. Maltego transforms query multiple external open-source data providers and APIs to discover and correlate entities, which is fundamentally different from performing zone transfers. Reference: <https://www.comptia.org/certifications/pentest> and <https://academy.maltego.com/>
- **C.** Maltego's core function is converting one entity type to another through transforms and building a visual graph of interconnected relationships. Starting from a Domain entity and iteratively running transforms to discover IPs, WHOIS data, emails, and persons demonstrates how Maltego correlates diverse OSINT data points into a relationship map for intelligence analysis. Reference: <https://www.comptia.org/certifications/pentest> and <https://academy.maltego.com/>
- **D.** Brute-force subdomain enumeration systematically tests possible subdomain names against a target using wordlists. Maltego does not perform brute-force operations but instead queries external data sources through transforms that convert entities into related entities for visualization. Reference: <https://www.comptia.org/certifications/pentest> and <https://academy.maltego.com/>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPT0-003%204f643363%5D%20During%20OSINT%20reconnaissance%2C%20a%20penetration%20tester%20uses%20Malte&exam=PT0-003&question=4f643363>)

</details>

## <a id="q-f66834ef"></a>Question 9 · ID f66834ef

*Domain: Engagement Management*

At 02:30, while running an authorized credentialed scan of the in-scope /24 production subnet, a penetration tester notices that one scanned host has a second interface bridging to a 10.50.0.0/16 management network, and a database server at 10.50.0.20 is reachable through it. The RoE scopes only the /24 and forbids denial-of-service techniques. Which of the following is the most appropriate next action?

- **A.** Add the entire 10.50.0.0/16 range to the active scan queue but throttle the scan rate so the additional traffic cannot cause a denial-of-service condition on the management network.
- **B.** Exclude the 10.50.0.20 host from testing and report its reachability to the client to determine whether a scope expansion is warranted.
- **C.** Test the database server immediately, since it is reachable from an in-scope host and therefore represents the same attack surface the engagement intends to assess.
- **D.** Pivot through the dual-homed host to enumerate the management network quietly, document everything discovered, and present the findings to the client as evidence of why the scope should have been broader from the start.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Silently expanding the scan to an unauthorized network breaches the scope boundary; throttling addresses only the DoS concern and does nothing to resolve the lack of authorization for the new range. Reference: <https://csrc.nist.gov/pubs/sp/800/115/final>
- **B.** The management host lies outside the authorized /24 scope, so testing it would breach the RoE; the tester must document the exposure and seek written authorization before any active testing of the newly discovered system. Reference: <https://csrc.nist.gov/pubs/sp/800/115/final>
- **C.** Network reachability does not equal authorization; the 10.50.0.0/16 network is not in the signed scope, so testing the database server without approval violates the RoE regardless of how it was reached. Reference: <https://csrc.nist.gov/pubs/sp/800/115/final>
- **D.** Pivoting into an out-of-scope network to enumerate it is unauthorized active testing; gathering evidence first and justifying it afterward does not satisfy the requirement to obtain authorization before acting. Reference: <https://csrc.nist.gov/pubs/sp/800/115/final>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPT0-003%20f66834ef%5D%20At%2002%3A30%2C%20while%20running%20an%20authorized%20credentialed%20scan%20of%20t&exam=PT0-003&question=f66834ef>)

</details>

## <a id="q-8007a49c"></a>Question 10 · ID 8007a49c

*Domain: Vulnerability Discovery and Analysis*

During an internal assessment, a penetration tester must scan production servers that cannot tolerate downtime. The tester is building a Nessus scan policy and needs to ensure that plugins capable of causing a denial of service are not launched against the live hosts. Which of the following configuration choices most directly satisfies this requirement?

- **A.** Increase the plugin timeout values so that intrusive checks finish gracefully instead of terminating hosts.
- **B.** Enable credentialed checks so the scanner authenticates to each host before assessing it.
- **C.** Restrict the engagement to host discovery and port enumeration only, then manually compare each open service banner to the benchmark so that no assessment plugin is ever launched against a live host.
- **D.** Enable the Safe Checks setting so potentially destructive and denial-of-service plugins are withheld from production hosts.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Adjusting timeouts changes how long checks run but does nothing to prevent destructive plugins from crashing a fragile production host. Reference: <https://docs.tenable.com/nessus/Content/SettingsAdvanced.htm>
- **B.** Credentialed checks improve accuracy and reduce some remote probing, but they do not by themselves prevent intrusive plugins from running against the hosts. Reference: <https://docs.tenable.com/nessus/Content/CredentialedChecksOnWindows.htm>
- **C.** Limiting the scan to discovery abandons the vulnerability and compliance assessment the engagement requires; Safe Checks lets assessment proceed while still protecting hosts. Reference: <https://docs.tenable.com/nessus/Content/ScanTargets.htm>
- **D.** Safe Checks instructs Nessus to rely on banner and version inference instead of running plugins known to be capable of disrupting or crashing the target, directly addressing the no-downtime constraint.

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPT0-003%208007a49c%5D%20During%20an%20internal%20assessment%2C%20a%20penetration%20tester%20must%20sca&exam=PT0-003&question=8007a49c>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by CompTIA. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← CompTIA exams](../README.md) · [All exams](../../README.md)
