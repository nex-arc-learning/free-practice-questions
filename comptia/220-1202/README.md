[← CompTIA exams](../README.md) · [All exams](../../README.md)

# CompTIA 220-1202: A+ Core 2 — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [20 more free questions and the full practice exam](<https://nex-arc-learning.com/comptia/220-1202>)

## <a id="q-04c7f271"></a>Question 1 · ID 04c7f271

*Domain: Operating systems*

A technician is preparing to install an application on an Ubuntu Linux workstation using the terminal. Which of the following commands should the technician run first to ensure the latest package information is available?

- **A.** sudo apt update
- **B.** sudo apt autoremove
- **C.** sudo yum update
- **D.** sudo apt upgrade

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** The 'sudo apt update' command refreshes the local package index by downloading the latest package information from configured repositories. Running this before installing software ensures the system has current data about available packages and versions, which is a recommended first step on Debian-based distributions like Ubuntu. Reference: <https://www.comptia.org/en-us/certifications/a/core-2-v15/>
- **B.** The 'sudo apt autoremove' command removes packages that were automatically installed as dependencies but are no longer required by any currently installed package. This is a cleanup operation and does not update the package index or prepare the system for installing new software. Reference: <https://www.comptia.org/en-us/certifications/a/core-2-v15/>
- **C.** The yum package manager is used on Red Hat-based distributions such as CentOS and RHEL, not on Ubuntu. Ubuntu uses the Advanced Package Tool (apt) as its default package manager, so running 'yum' on a standard Ubuntu workstation would return a command-not-found error. Reference: <https://www.comptia.org/en-us/certifications/a/core-2-v15/>
- **D.** The 'sudo apt upgrade' command installs newer versions of already-installed packages on the system. While important for system maintenance, it upgrades existing software rather than refreshing the package index and should be run after 'sudo apt update,' not as the first step before a new installation. Reference: <https://www.comptia.org/en-us/certifications/a/core-2-v15/>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B220-1202%2004c7f271%5D%20A%20technician%20is%20preparing%20to%20install%20an%20application%20on%20an%20Ub&exam=220-1202&question=04c7f271>)

</details>

## <a id="q-d9e81678"></a>Question 2 · ID d9e81678

*Domain: Software troubleshooting*

A user's smartphone becomes very hot and apps begin responding slowly after extended use. Once the device cools down, performance returns to normal. Which of the following best explains the cause of the performance degradation while the device is overheating?

- **A.** The battery automatically reduces its output voltage when overheated.
- **B.** The display driver crashes and requires reinitialization by the OS.
- **C.** The operating system enters safe mode to protect the system files.
- **D.** The processor reduces its clock speed to lower the device temperature.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** While extreme temperatures can affect battery chemistry over time, the described performance pattern of slowness during heat with recovery after cooling is caused by the processor's thermal throttling mechanism, not by reduced battery voltage output. Reference: <https://www.comptia.org/en-us/certifications/a/core-2-v15/>
- **B.** A display driver crash would cause visual artifacts, a black screen, or an unresponsive display rather than a gradual slowdown across all applications. The symptom pattern of overheating followed by slowness with recovery after cooling points to CPU thermal throttling. Reference: <https://www.comptia.org/en-us/certifications/a/core-2-v15/>
- **C.** Overheating does not cause the operating system to enter safe mode. Safe mode is a diagnostic startup state that loads only essential drivers and services, typically triggered manually or by repeated software failures rather than by thermal events. Reference: <https://www.comptia.org/en-us/certifications/a/core-2-v15/>
- **D.** When a mobile device overheats, the processor engages thermal throttling by reducing its clock speed to lower heat generation. This directly causes the sluggish response the user experiences, and performance returns to normal once the device cools and throttling is lifted. Reference: <https://www.comptia.org/en-us/certifications/a/core-2-v15/>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B220-1202%20d9e81678%5D%20A%20user's%20smartphone%20becomes%20very%20hot%20and%20apps%20begin%20respondi&exam=220-1202&question=d9e81678>)

</details>

## <a id="q-4831ca6d"></a>Question 3 · ID 4831ca6d

*Domain: Operating systems*

A new employee wants their corporate email, calendar, and contacts to appear on their mobile device and remain current automatically. Which device setting should the technician configure to meet this need?

- **A.** Enable account synchronization for the corporate email account so its data stays current automatically.
- **B.** Enable the device's mobile hotspot so the corporate mail server can push data directly to it.
- **C.** Disable background app refresh so the corporate account always loads the newest information.
- **D.** Turn on airplane mode so the device prioritizes corporate data traffic over the cellular network.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Enabling synchronization for the corporate account lets the device automatically retrieve and keep email, calendar, and contacts up to date, which directly satisfies the employee's request. Reference: <https://support.microsoft.com/en-us/office/set-up-an-outlook-account-on-the-ios-mail-app-7e5b180f-bc8f-45cc-8da1-5cefc1e633d1>
- **B.** A mobile hotspot shares the device's internet connection with other devices and does nothing to synchronize the user's own mail, calendar, or contacts. Reference: <https://support.microsoft.com/en-us/office/set-up-an-outlook-account-on-the-ios-mail-app-7e5b180f-bc8f-45cc-8da1-5cefc1e633d1>
- **C.** Disabling background app refresh stops the account from updating while running in the background, making the data less current rather than more, so it works against the goal. Reference: <https://support.microsoft.com/en-us/office/set-up-an-outlook-account-on-the-ios-mail-app-7e5b180f-bc8f-45cc-8da1-5cefc1e633d1>
- **D.** Airplane mode disables the device's wireless radios and would prevent it from receiving any corporate data at all, so it cannot keep information current. Reference: <https://support.microsoft.com/en-us/office/set-up-an-outlook-account-on-the-ios-mail-app-7e5b180f-bc8f-45cc-8da1-5cefc1e633d1>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B220-1202%204831ca6d%5D%20A%20new%20employee%20wants%20their%20corporate%20email%2C%20calendar%2C%20and%20co&exam=220-1202&question=4831ca6d>)

</details>

## <a id="q-58d38e9e"></a>Question 4 · ID 58d38e9e

*Domain: Software troubleshooting*

A user installed a free flashlight app on their phone, and afterward the device began displaying frequent targeted advertisements while the app requested access to contacts and location services. Which of the following should the technician do first to address the unauthorized behavior?

- **A.** Review the app's granted permissions and revoke the unnecessary ones.
- **B.** Reset the device's screen lock to a stronger passcode value.
- **C.** Perform a full factory reset of the mobile device immediately.
- **D.** Initiate a remote wipe of the device through the MDM platform.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** A flashlight app has no legitimate need for contacts or location access, so reviewing the app's permissions and revoking those that are unnecessary directly addresses the suspicious behavior. Permission review is the appropriate first step when an app requests access unrelated to its function. Reference: <https://www.cisa.gov/resources-tools/training/manage-application-permissions-privacy-and-security>
- **B.** Strengthening the screen lock improves physical access security but does nothing about an installed app that already has permission to read contacts and location. The unauthorized data access would continue unchanged. Reference: <https://learn.microsoft.com/en-us/intune/intune-service/remote-actions/device-passcode-reset>
- **C.** A factory reset is a drastic measure that erases all user data and settings. It is excessive for a single overreaching app whose behavior can be contained by adjusting or removing its permissions first. Reference: <https://www.cisa.gov/resources-tools/training/manage-application-permissions-privacy-and-security>
- **D.** A remote wipe destroys all data and is intended for lost, stolen, or fully compromised devices. It is disproportionate when the issue is an app with excessive permissions that can simply be reviewed and revoked. Reference: <https://learn.microsoft.com/en-us/intune/intune-service/remote-actions/device-wipe>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B220-1202%2058d38e9e%5D%20A%20user%20installed%20a%20free%20flashlight%20app%20on%20their%20phone%2C%20and%20a&exam=220-1202&question=58d38e9e>)

</details>

## <a id="q-98d573e7"></a>Question 5 · ID 98d573e7

*Domain: Operating systems*

While optimizing a workstation, a technician wants to compare each auto-start program's rated startup performance impact of High, Medium, or Low to decide which single program to disable. Which Task Manager tab displays this impact rating?

- **A.** The Startup apps tab
- **B.** The Services tab
- **C.** The Processes tab
- **D.** The Performance tab

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** The Startup apps tab lists non-system programs that launch at sign-in and shows a startup impact assessment of High, Medium, or Low, giving the technician the rating needed to choose which item to disable. Reference: <https://learn.microsoft.com/en-us/archive/blogs/supportingwindows/windows-8-windows-server-2012-the-new-task-manager>
- **B.** The Services tab lists Windows services with their running or stopped status and start type, not the startup performance impact ratings of user applications. Reference: <https://learn.microsoft.com/en-us/troubleshoot/windows-server/support-tools/support-tools-task-manager>
- **C.** The Processes tab shows currently running apps and their live resource usage in sortable columns but does not assign any startup impact rating to auto-start programs. Reference: <https://learn.microsoft.com/en-us/troubleshoot/windows-server/support-tools/support-tools-task-manager>
- **D.** The Performance tab displays system-wide utilization graphs and offers no list of startup programs or any High, Medium, or Low impact ratings. Reference: <https://learn.microsoft.com/en-us/troubleshoot/windows-server/support-tools/support-tools-task-manager>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B220-1202%2098d573e7%5D%20While%20optimizing%20a%20workstation%2C%20a%20technician%20wants%20to%20compar&exam=220-1202&question=98d573e7>)

</details>

## <a id="q-da62a045"></a>Question 6 · ID da62a045

*Domain: Security*

A security audit reveals that users are creating passwords containing only lowercase letters. Which of the following settings should a technician enable in Local Security Policy to address this finding?

- **A.** Enforce password history to prevent password reuse
- **B.** Passwords must meet complexity requirements
- **C.** Minimum password length set to at least eight
- **D.** Store passwords using reversible encryption

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** 'Enforce password history' prevents users from reusing a specified number of previously used passwords. While this is a useful security practice that controls password reuse behavior, it does not enforce the types of characters that must be included when creating a new password. Reference: <https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/enforce-password-history>
- **B.** When enabled, the 'Passwords must meet complexity requirements' setting requires passwords to contain characters from at least three of four categories: uppercase letters, lowercase letters, base-10 digits, and non-alphabetic characters. This directly prevents users from creating passwords that use only one character type such as lowercase letters. Reference: <https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/password-must-meet-complexity-requirements>
- **C.** Minimum password length specifies the fewest number of characters required in a password. Although longer passwords improve resistance to brute-force attacks, this setting does not control the types of characters included, so a user could still create an all-lowercase password meeting the length requirement. Reference: <https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/minimum-password-length>
- **D.** 'Store passwords using reversible encryption' controls how Windows stores password data internally and is unrelated to password character composition. Enabling this setting actually weakens security by allowing passwords to be retrieved in a reversible format, which is the opposite of strengthening access controls. Reference: <https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/store-passwords-using-reversible-encryption>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B220-1202%20da62a045%5D%20A%20security%20audit%20reveals%20that%20users%20are%20creating%20passwords%20c&exam=220-1202&question=da62a045>)

</details>

## <a id="q-77e446de"></a>Question 7 · ID 77e446de

*Domain: Security*

A technician is upgrading a SOHO router from WPA2-Personal to WPA3-Personal. Which of the following authentication methods is used by WPA3-Personal to replace the pre-shared key (PSK) four-way handshake?

- **A.** Wi-Fi Protected Setup (WPS)
- **B.** Simultaneous Authentication of Equals (SAE)
- **C.** Extensible Authentication Protocol (EAP)
- **D.** Temporal Key Integrity Protocol (TKIP)

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** WPS is a convenience feature that simplifies connecting devices to a wireless network using a PIN or push-button method. It is not an authentication protocol used in WPA3 and should be disabled on SOHO routers due to well-documented brute-force PIN vulnerabilities. Reference: <https://www.comptia.org/en-us/certifications/a/core-2-v15/>
- **B.** WPA3-Personal replaces the WPA2 PSK four-way handshake with Simultaneous Authentication of Equals (SAE), also known as the Dragonfly handshake. SAE provides stronger password-based authentication and prevents offline dictionary attacks by verifying credentials without exposing the password during the exchange. Reference: <https://www.comptia.org/en-us/certifications/a/core-2-v15/>
- **C.** EAP is an authentication framework used in WPA2-Enterprise and WPA3-Enterprise environments that requires a RADIUS authentication server for centralized credential verification. It is not the method used by WPA3-Personal, which is specifically designed for password-based small office and home networks. Reference: <https://www.comptia.org/en-us/certifications/a/core-2-v15/>
- **D.** TKIP is a deprecated encryption protocol introduced with the original WPA standard as a temporary replacement for WEP encryption. It is an encryption cipher rather than an authentication protocol and has no role in the WPA3 security specification. Reference: <https://www.comptia.org/en-us/certifications/a/core-2-v15/>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B220-1202%2077e446de%5D%20A%20technician%20is%20upgrading%20a%20SOHO%20router%20from%20WPA2-Personal%20t&exam=220-1202&question=77e446de>)

</details>

## <a id="q-4bd0733d"></a>Question 8 · ID 4bd0733d

*Domain: Operational procedures*

A company is decommissioning 20 workstations that have reached end of life. Which of the following is the BEST way to handle the asset management records for these devices?

- **A.** Archive the records within the network topology diagram instead.
- **B.** Change the status to retired and document the disposal date.
- **C.** Leave the records unchanged until the replacement workstations are deployed.
- **D.** Delete the records from the database to keep the inventory current.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Network topology diagrams document the layout and connections of active network infrastructure. They are not designed to store or archive decommissioned asset records, which should be maintained within the asset management system. Ref: CompTIA A+ Core 2 (220-1202) Exam Objectives Domain 4.0 - Operational Procedures. Reference: <https://www.comptia.org/en-us/certifications/a/core-2-v15/>
- **B.** When decommissioning equipment, asset management best practices require updating the lifecycle status to retired and recording the disposal date. This maintains a complete audit trail from acquisition through disposal, which is essential for compliance, accountability, and accurate inventory records. Ref: CompTIA A+ Core 2 (220-1202) Exam Objectives Domain 4.0 - Operational Procedures. Reference: <https://www.comptia.org/en-us/certifications/a/core-2-v15/>
- **C.** Leaving asset records at their current active status after the devices are physically decommissioned creates inaccurate inventory data. The asset management system should reflect the actual state of all assets in real time regardless of replacement timelines. Ref: CompTIA A+ Core 2 (220-1202) Exam Objectives Domain 4.0 - Operational Procedures. Reference: <https://www.comptia.org/en-us/certifications/a/core-2-v15/>
- **D.** Deleting asset records eliminates the historical audit trail needed for compliance, financial reporting, and warranty tracking. Best practices require retaining records of all assets throughout their entire lifecycle, including after decommissioning and disposal. Ref: CompTIA A+ Core 2 (220-1202) Exam Objectives Domain 4.0 - Operational Procedures. Reference: <https://www.comptia.org/en-us/certifications/a/core-2-v15/>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B220-1202%204bd0733d%5D%20A%20company%20is%20decommissioning%2020%20workstations%20that%20have%20reach&exam=220-1202&question=4bd0733d>)

</details>

## <a id="q-82c15ca7"></a>Question 9 · ID 82c15ca7

*Domain: Operational procedures*

A technician must replace a failed internal component on a desktop that is currently plugged into a wall outlet. To reduce the risk of electrical shock, which of the following should the technician do first before opening the case?

- **A.** Disconnect the device from the wall outlet before servicing.
- **B.** Attach an antistatic wrist strap to the metal chassis ground.
- **C.** Confirm the surge protector's power indicator light is lit.
- **D.** Raise the humidity level in the immediate work area.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** De-energizing equipment by powering it off and unplugging it from the electrical source removes the shock hazard before any internal work begins. Removing power first is the foundational electrical safety step when servicing a device connected to mains power. Reference: <https://www.osha.gov/laws-regs/regulations/standardnumber/1910/1910.333>
- **B.** An antistatic wrist strap protects sensitive components from electrostatic discharge, not the technician from electrical shock. The device must still be disconnected from power first to address the shock hazard described in the scenario. Reference: <https://www.osha.gov/laws-regs/regulations/standardnumber/1910/1910.333>
- **C.** Verifying that the surge protector is supplying power confirms the circuit is energized, which is the opposite of what is needed for safe servicing. This increases rather than reduces the shock hazard. Reference: <https://www.osha.gov/laws-regs/regulations/standardnumber/1910/1910.333>
- **D.** Increasing humidity helps reduce static buildup that causes electrostatic discharge, but it does nothing to eliminate the electrical shock hazard from a device that remains connected to live power. Reference: <https://www.osha.gov/laws-regs/regulations/standardnumber/1910/1910.147>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B220-1202%2082c15ca7%5D%20A%20technician%20must%20replace%20a%20failed%20internal%20component%20on%20a%20d&exam=220-1202&question=82c15ca7>)

</details>

## <a id="q-9f59a22c"></a>Question 10 · ID 9f59a22c

*Domain: Security*

A technician reviews the Security log in Event Viewer on a workstation and finds hundreds of Event ID 4625 entries with varying account names logged in rapid succession. Which of the following types of attack does this activity most likely indicate?

- **A.** Zero-day exploit
- **B.** On-path attack
- **C.** Cross-site scripting attack
- **D.** Brute-force attack

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** A zero-day exploit targets a previously unknown vulnerability in software before a patch is available. While a zero-day could be used to gain access, it would not typically produce hundreds of failed logon attempts because these attacks generally succeed without triggering multiple sequential authentication failures. Reference: <https://www.comptia.org/en-us/certifications/a/core-2-v15/>
- **B.** An on-path (man-in-the-middle) attack involves intercepting and potentially altering communications between two parties in transit. This type of attack operates at the network layer and does not produce a pattern of failed logon events with varying account names in the Windows Security log. Reference: <https://www.comptia.org/en-us/certifications/a/core-2-v15/>
- **C.** Cross-site scripting (XSS) is a web application vulnerability in which malicious scripts are injected into trusted websites to target users. It operates within web browsers and does not interact with the Windows authentication system or generate Event ID 4625 failed logon entries in the Security log. Reference: <https://www.comptia.org/en-us/certifications/a/core-2-v15/>
- **D.** Event ID 4625 records failed logon attempts in the Windows Security log. Hundreds of these events with different account names occurring in rapid succession is a classic indicator of a brute-force attack, where an attacker systematically attempts multiple username and password combinations to gain unauthorized access to the system. Reference: <https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/event-4625>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B220-1202%209f59a22c%5D%20A%20technician%20reviews%20the%20Security%20log%20in%20Event%20Viewer%20on%20a%20w&exam=220-1202&question=9f59a22c>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by CompTIA. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← CompTIA exams](../README.md) · [All exams](../../README.md)
