[← Cisco exams](../README.md) · [All exams](../../README.md)

# Cisco 100-140: CCST IT Support — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [10 more free questions and the full practice exam](<https://nex-arc-learning.com/cisco/100-140>)

## <a id="q-536b51c5"></a>Question 1 · ID 536b51c5

*Domain: Common Threats and Preventions*

To protect confidential customer data managed through Webex Control Hub, an organization wants every administrator who signs in to Control Hub to be authenticated with a second factor in addition to their password. Which approach BEST enforces this requirement?

- **A.** Enable end-to-end encryption for messages so admin sign-ins are protected
- **B.** Restrict Control Hub access to the corporate LAN by IP allow list only
- **C.** Integrate Control Hub with the company's identity provider using SSO and require MFA in the IdP
- **D.** Share a single admin account among the IT team and rotate the password monthly

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** End-to-end encryption protects user message and file content in transit and at rest. It does not authenticate administrators or add a second factor to Control Hub sign-in.
- **B.** An IP allow list controls network location but does not verify the identity of the user with a second factor. A stolen password used from an allow-listed network would still grant admin access. Reference: <https://www.cisco.com/c/en/us/products/collateral/conferencing/webex-control-hub/datasheet-c78-740770.html>
- **C.** Cisco's recommended approach is to federate Control Hub sign-in with the corporate identity provider via SAML SSO, then enforce multi-factor authentication policies in the IdP. This ensures every administrator login is subject to the company's MFA policy. Reference: <https://www.cisco.com/c/en/us/products/collateral/conferencing/webex-control-hub/datasheet-c78-740770.html>
- **D.** Shared accounts eliminate accountability, prevent per-administrator audit logging, and do not provide a second authentication factor. This violates Cisco confidentiality and admin best practices. Reference: <https://www.cisa.gov/news-events/news/avoiding-social-engineering-and-phishing-attacks>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B100-140%20536b51c5%5D%20To%20protect%20confidential%20customer%20data%20managed%20through%20Webex%20&exam=100-140&question=536b51c5>)

</details>

## <a id="q-d6fb3174"></a>Question 2 · ID d6fb3174

*Domain: Operating System and Application Issues*

A user successfully completes Cisco ISE BYOD onboarding on a personal Android phone, but after the Network Setup Assistant finishes, the phone keeps reconnecting to the open provisioning SSID instead of the secure corporate 802.1X SSID. What is the BEST guidance for the help desk technician to give the user?

- **A.** Reset the phone's network settings, which will preserve the new corporate 802.1X profile while removing only the provisioning SSID
- **B.** Re-run the BYOD self-registration portal a second time to install a second copy of the corporate SSID profile at higher priority
- **C.** Disable and re-enable Bluetooth on the phone so the corporate SSID profile becomes the highest-priority network
- **D.** Forget the provisioning SSID in the Android Wi-Fi settings so the phone uses the new corporate SSID profile installed by the Network Setup Assistant

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** A network settings reset on Android removes all Wi-Fi profiles, including the corporate 802.1X profile just installed by the Network Setup Assistant, forcing the user to onboard again. Reference: <https://www.cisco.com/c/en/us/td/docs/security/ise/3-3/admin_guide/b_ise_admin_3_3/b_ISE_admin_33_byod.html>
- **B.** The Network Setup Assistant installs a single supplicant profile; re-running the portal creates a duplicate registration in ISE rather than reordering Wi-Fi priority on the device. Reference: <https://www.cisco.com/c/en/us/td/docs/security/ise/3-3/admin_guide/b_ise_admin_3_3/b_ISE_admin_33_byod.html>
- **C.** Bluetooth state has no effect on Wi-Fi network selection priority on Android. Toggling Bluetooth will not change which SSID the phone joins. Reference: <https://www.cisco.com/c/en/us/td/docs/security/ise/3-3/admin_guide/b_ise_admin_3_3/b_ISE_admin_33_byod.html>
- **D.** Android remembers previously joined networks and prefers a saved open SSID over a newly added secured one if both are in range. Forgetting the provisioning SSID removes that preference, allowing the device to associate to the corporate 802.1X SSID using the supplicant profile that BYOD onboarding just installed. Reference: <https://www.cisco.com/c/en/us/td/docs/security/ise/3-3/admin_guide/b_ise_admin_3_3/b_ISE_admin_33_byod.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B100-140%20d6fb3174%5D%20A%20user%20successfully%20completes%20Cisco%20ISE%20BYOD%20onboarding%20on%20a&exam=100-140&question=d6fb3174>)

</details>

## <a id="q-7e12c119"></a>Question 3 · ID 7e12c119

*Domain: Common Threats and Preventions*

A help desk technician is reviewing a suspicious email's From header and notices the sender address is 'security@<!-- -->xn--accunts-h2a.com'. The visible display name reads 'Microsoft Account Team'. Which type of phishing technique is the attacker using?

- **A.** A display-name-only spoof where the underlying email address is unrelated to Microsoft
- **B.** An internationalized domain name (IDN) homograph attack using Punycode to mimic a trusted domain
- **C.** A reply-chain hijacking attack inserting malicious content into a legitimate thread
- **D.** A DKIM replay attack reusing a valid signature from a legitimate Microsoft message

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** A pure display-name spoof would show 'Microsoft' as the friendly name with an obviously unrelated address (such as @<!-- -->gmail.com). Here the domain itself is crafted to look like 'accounts' once the Punycode is rendered, which is an IDN homograph rather than a simple display-name spoof. Reference: <https://www.cisco.com/c/en/us/products/security/what-is-social-engineering.html>
- **B.** The 'xn--' prefix in the domain indicates a Punycode-encoded internationalized domain name. Attackers register IDN domains that contain non-ASCII characters that visually resemble Latin letters, so the rendered domain looks like a trusted brand while the underlying ASCII Punycode form differs. Cisco Secure Email's URL and sender analysis is designed to detect these homograph/lookalike domains. Reference: <https://www.cisco.com/c/en/us/products/security/email-security/what-is-phishing.html>
- **C.** Reply-chain hijacking requires an attacker to gain access to an existing email thread and inject a malicious reply. The scenario describes a brand-new message from a lookalike Punycode domain, with no evidence of an ongoing conversation being hijacked.
- **D.** A DKIM replay attack reuses a previously valid DKIM-signed message to deliver new spam, but it does not involve registering a Punycode-encoded lookalike domain. The 'xn--' prefix is the signature of an IDN homograph, not a signature reuse. Reference: <https://www.cisa.gov/news-events/news/avoiding-social-engineering-and-phishing-attacks>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B100-140%207e12c119%5D%20A%20help%20desk%20technician%20is%20reviewing%20a%20suspicious%20email's%20Fro&exam=100-140&question=7e12c119>)

</details>

## <a id="q-249039b7"></a>Question 4 · ID 249039b7

*Domain: Job Tools*

When a help desk technician opens a TAC case in Cisco Support Case Manager (SCM) for a non-production issue—such as a request for documentation clarification or general product information that has no operational impact—which severity level matches Cisco's published severity definitions?

- **A.** Severity 1
- **B.** Severity 2
- **C.** Severity 4
- **D.** Severity 3

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Severity 1 is reserved for production network down conditions or critical business impact. Using S1 for a documentation question would misuse Cisco's escalation resources and incorrectly raise the case priority. Reference: <https://www.cisco.com/c/dam/en_us/about/doing_business/legal/service_descriptions/docs/cisco-severity-and-escalation-guidelines.pdf>
- **B.** Severity 2 indicates that network operation is severely degraded or significant aspects of the business are negatively impacted. An informational request does not meet that threshold. Reference: <https://www.cisco.com/c/dam/en_us/about/doing_business/legal/service_descriptions/docs/cisco-severity-and-escalation-guidelines.pdf>
- **C.** Cisco's published severity definitions reserve Severity 4 for issues with no impact on operations, such as requests for information, documentation clarification, or general product questions. Selecting S4 in SCM correctly sets customer expectations and routes the case appropriately. Reference: <https://www.cisco.com/c/dam/en_us/about/doing_business/legal/service_descriptions/docs/cisco-severity-and-escalation-guidelines.pdf>
- **D.** Severity 3 applies when network performance is degraded but most business operations remain functional. A pure information request has no operational impact and should be opened as Severity 4 instead. Reference: <https://www.cisco.com/c/dam/en_us/about/doing_business/legal/service_descriptions/docs/cisco-severity-and-escalation-guidelines.pdf>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B100-140%20249039b7%5D%20When%20a%20help%20desk%20technician%20opens%20a%20TAC%20case%20in%20Cisco%20Suppor&exam=100-140&question=249039b7>)

</details>

## <a id="q-b3c0c8cc"></a>Question 5 · ID b3c0c8cc

*Domain: IT Support Job Tasks and Responsibilities*

In the Knowledge-Centered Service (KCS) methodology used by many help desks that contribute to and consume the Cisco.com Knowledge Base, a complete knowledge article is structured around four standard sections. Which set of sections BEST represents the KCS article structure?

- **A.** Summary, Screenshots, Workaround, Owner
- **B.** Symptom, Root Cause Analysis, Change Request, Post-Mortem
- **C.** Title, Severity, Priority, Status
- **D.** Issue, Environment, Resolution, Cause

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Screenshots, workaround, and owner are optional metadata, not the four required KCS content sections. An article structured this way would lack the standardized Issue/Environment/Resolution/Cause fields needed for reuse. Reference: <https://www.cisco.com/c/dam/en_us/about/doing_business/legal/service_descriptions/docs/cisco-severity-and-escalation-guidelines.pdf>
- **B.** Root cause analysis, change requests, and post-mortems are problem-management and ITIL artifacts. They are not the four content sections of a KCS knowledge article and would not be created during normal help desk interactions.
- **C.** Severity, priority, and status are ticket fields rather than the body sections of a KCS knowledge article. They describe how an incident is being managed, not the reusable knowledge content. Reference: <https://www.cisco.com/c/en/us/support/web/tsd-cisco-worldwide-contacts.html>
- **D.** KCS v6 defines the standard article template as Issue (the question or symptom in the user's words), Environment (the product, version, and context), Resolution (the steps that fixed it), and Cause (why it happened). This structure is what Cisco-aligned help desks use so that articles are searchable, reusable, and consistent. Reference: <https://www.atlassian.com/itsm/service-request-management/slas>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B100-140%20b3c0c8cc%5D%20In%20the%20Knowledge-Centered%20Service%20(KCS)%20methodology%20used%20by%20&exam=100-140&question=b3c0c8cc>)

</details>

## <a id="q-10833783"></a>Question 6 · ID 10833783

*Domain: Connectivity and Resource Access Issues*

A small organization has just created a new Microsoft Entra ID tenant. The IT administrator wants the simplest, no-cost way to ensure that all users, including administrators, are required to register for and use multifactor authentication with the Microsoft Authenticator app. The organization does not have Entra ID P1 or P2 licenses. Which option BEST meets this requirement?

- **A.** Enable Microsoft Entra ID security defaults for the tenant
- **B.** Configure per-user MFA from the legacy MFA portal for each account
- **C.** Create a Conditional Access policy that requires MFA for all users
- **D.** Deploy Microsoft Entra Connect with password hash synchronization

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Security defaults are a free, preconfigured set of identity security settings available to all Entra ID tenants. When enabled, they require all users to register for MFA using the Microsoft Authenticator app and enforce MFA for administrators and risky sign-ins, with no P1/P2 license required. Reference: <https://learn.microsoft.com/en-us/entra/fundamentals/security-defaults>
- **B.** Per-user MFA is a legacy approach that Microsoft recommends moving away from in favor of security defaults or Conditional Access. It also does not automatically enforce Authenticator registration for all users in a managed way. Reference: <https://learn.microsoft.com/en-us/entra/identity/authentication/howto-mfa-userstates>
- **C.** Conditional Access provides granular control but requires a Microsoft Entra ID P1 (or higher) license for the users it targets. It does not meet the 'no-cost, no P1/P2' constraint stated in the scenario. Reference: <https://learn.microsoft.com/en-us/entra/identity/conditional-access/overview>
- **D.** Entra Connect with password hash sync synchronizes on-premises AD identities and password hashes to the cloud. It is an identity sync solution and does not, by itself, enforce MFA registration or sign-in requirements. Reference: <https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/whatis-phs>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B100-140%2010833783%5D%20A%20small%20organization%20has%20just%20created%20a%20new%20Microsoft%20Entra%20&exam=100-140&question=10833783>)

</details>

## <a id="q-d3c2f6df"></a>Question 7 · ID d3c2f6df

*Domain: IT Support Job Tasks and Responsibilities*

A help desk technician is finalizing a ticket after replacing a faulty docking station. In what order should the technician structure the closure summary so it is most useful to future technicians?

- **A.** Resolution applied, results observed, troubleshooting steps performed, problem description
- **B.** Troubleshooting steps performed, problem description, resolution applied, results observed
- **C.** Problem description, troubleshooting steps performed, results observed, resolution applied
- **D.** Results observed, resolution applied, problem description, troubleshooting steps performed

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Leading with the resolution before the problem is stated makes the note difficult to search and reuse. A reader cannot tell whether the fix applies to their case until the symptom is described first. Reference: <https://www.cisco.com/site/us/en/learn/training-certifications/exams/ccst-it-support.html>
- **B.** Listing steps before the problem is defined inverts the diagnostic narrative and obscures why those steps were chosen. The problem description must come first to provide context. Reference: <https://learningcontent.cisco.com/documents/100-140+CCST+IT+Support+BP+04052024-FINAL_dm.pdf>
- **C.** Cisco's documentation guidance recommends a logical narrative that begins with what was reported, lists what was tried, records what was observed, and ends with the final fix. This order lets future technicians match symptoms first and then follow the path to the resolution. Reference: <https://learningcontent.cisco.com/documents/100-140+CCST+IT+Support+BP+04052024-FINAL_dm.pdf>
- **D.** Starting with results and resolution before describing the problem prevents another technician from matching the entry to a similar incident. The recommended order is problem first, then actions, results, and resolution. Reference: <https://www.cisco.com/c/en/us/training-events/training-certifications/certifications/entry/ccst/it-support.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B100-140%20d3c2f6df%5D%20A%20help%20desk%20technician%20is%20finalizing%20a%20ticket%20after%20replacin&exam=100-140&question=d3c2f6df>)

</details>

## <a id="q-61fdf4f3"></a>Question 8 · ID 61fdf4f3

*Domain: Hardware Issues*

A user is trying to install a 3D modeling application that requires 20 GB of free disk space on the system drive. The installer fails partway through with an insufficient space error. Using System Information (msinfo32), where should the help desk technician look to confirm the free space on the C: drive?

- **A.** Components &gt; Storage &gt; Drives
- **B.** System Summary &gt; Installed Physical Memory
- **C.** Hardware Resources &gt; Memory
- **D.** Software Environment &gt; Loaded Modules

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** In System Information, the Components &gt; Storage &gt; Drives node lists each logical drive with its size, free space, file system, and volume name. This is the documented location to verify available disk space for an installation. Reference: <https://support.microsoft.com/en-US/Windows/Experience/description-of-microsoft-system-information-msinfo32-exe-tool>
- **B.** Installed Physical Memory reports total RAM, not disk capacity. It is unrelated to evaluating storage space for application installation. Reference: <https://support.microsoft.com/en-US/Windows/Experience/description-of-microsoft-system-information-msinfo32-exe-tool>
- **C.** The Hardware Resources &gt; Memory node lists memory address ranges reserved by hardware devices. It does not display logical drive capacity or free space. Reference: <https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/msinfo32>
- **D.** Loaded Modules lists the DLLs currently loaded by running processes. It contains no information about drive capacity or free space. Reference: <https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/msinfo32>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B100-140%2061fdf4f3%5D%20A%20user%20is%20trying%20to%20install%20a%203D%20modeling%20application%20that%20r&exam=100-140&question=61fdf4f3>)

</details>

## <a id="q-d64c430c"></a>Question 9 · ID d64c430c

*Domain: Job Tools*

A help desk technician uses Cisco Webex to start a screen-sharing session with a remote user who cannot open shared network drives. During the session, the technician confirms the symptoms, runs ipconfig /all and net use, and concludes that an expired Active Directory password is the probable cause. According to the Cisco eight-step problem-solving process, what should the technician do NEXT?

- **A.** Implement the password reset immediately because the cause has been identified
- **B.** Restart the Webex session and gather additional information about the user's environment
- **C.** Document the final resolution in the ticketing system to keep KPI metrics accurate
- **D.** Devise a plan to resolve the problem before making any changes on the user's device

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Implementing a change (Step 5) before devising a plan (Step 4) violates the documented sequence. Cisco's methodology requires a written plan before changes are made so the action can be reviewed and rolled back.
- **B.** Gathering information is Step 2 and has already been completed. Repeating earlier steps without first attempting a planned resolution wastes queue time and delays SLA-tracked tickets. Reference: <https://learningcontent.cisco.com/documents/100-140+CCST+IT+Support+BP+04052024-FINAL_dm.pdf>
- **C.** Documentation (Step 8) is performed after the change has been implemented and the results observed. Documenting before any corrective action has occurred records no resolution and skews KPI data. Reference: <https://learningcontent.cisco.com/documents/100-140+CCST+IT+Support+BP+04052024-FINAL_dm.pdf>
- **D.** Step 3 of the Cisco process is 'identify a probable cause,' which the technician has just completed. The next step (Step 4) is to devise a plan to resolve the problem so the change is deliberate and reversible before implementation. Reference: <https://learningcontent.cisco.com/documents/100-140+CCST+IT+Support+BP+04052024-FINAL_dm.pdf>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B100-140%20d64c430c%5D%20A%20help%20desk%20technician%20uses%20Cisco%20Webex%20to%20start%20a%20screen-sh&exam=100-140&question=d64c430c>)

</details>

## <a id="q-783add5f"></a>Question 10 · ID 783add5f

*Domain: Connectivity and Resource Access Issues*

A user calls the help desk because they were added to an Active Directory security group earlier this morning that grants access to the Finance shared drive, but they still receive "Access Denied" when trying to map the drive. The technician confirms the group membership is correct in Active Directory Users and Computers. What should the technician instruct the user to do FIRST to receive the new permissions?

- **A.** Run gpupdate /force at an elevated Command Prompt to immediately refresh the group membership in the local security token
- **B.** Sign out of Windows and sign back in to obtain an updated Kerberos ticket that includes the new group membership
- **C.** Clear the Windows credential cache from Credential Manager and then reconnect to the shared drive
- **D.** Ask the Active Directory administrator to replicate the domain controllers manually before retrying the mapping

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** gpupdate /force reapplies Group Policy settings but does not rebuild the Kerberos ticket or refresh group SIDs in the user's logon token. Group membership changes still require a new logon to take effect, even after gpupdate /force completes. Reference: <https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/gpupdate>
- **B.** Active Directory group memberships are placed into the user's Kerberos ticket (security token) at logon. When a user is added to a new security group, the existing ticket does not include the new SID until a new logon occurs. Signing out and back in forces issuance of a fresh ticket with the updated group membership, after which the share permission check will succeed. Reference: <https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/understand-security-groups>
- **C.** Credential Manager stores saved usernames and passwords for resources; it does not store the Kerberos ticket that carries group membership. Clearing it will not add the new group SID to the user's access token. Reference: <https://learn.microsoft.com/en-us/windows/win32/secauthn/credential-manager>
- **D.** Default AD replication completes within minutes between domain controllers in a site, and the technician has already verified the group membership is visible. Manual replication will not refresh the user's existing Kerberos ticket, which is the actual cause of the access denial. Reference: <https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/replication/active-directory-replication-concepts>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B100-140%20783add5f%5D%20A%20user%20calls%20the%20help%20desk%20because%20they%20were%20added%20to%20an%20Act&exam=100-140&question=783add5f>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Cisco. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← Cisco exams](../README.md) · [All exams](../../README.md)
