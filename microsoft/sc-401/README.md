[← Microsoft exams](../README.md) · [All exams](../../README.md)

# Microsoft SC-401: Information Security Administrator Associate — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [20 more free questions and the full practice exam](<https://nex-arc-learning.com/microsoft/sc-401>)

## <a id="q-064f4312"></a>Question 1 · ID 064f4312

*Domain: Implement information protection*

You have a Microsoft 365 E5 subscription. You are creating a custom sensitive information type with a new keyword list. It must detect the mixed Japanese and English phrase 極秘report. Users type it with and without a space between 極秘 and report. You need to configure the keyword list. What should you add?

- **A.** Both 極秘report and 極秘 report
- **B.** 極秘report in the English-only keyword list
- **C.** 極秘report with word match
- **D.** 極秘、report as one term

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** To detect patterns that combine Chinese or Japanese characters with English, define two variants of the keyword, one with and one without a space, because Purview adds a space between double-byte words. Reference: <https://learn.microsoft.com/en-us/purview/sit-create-a-custom-sensitive-information-type>
- **B.** Creating one list for keywords with Chinese or Japanese characters and another for English-only keywords is recommended, and you still define two variants of the keyword. Reference: <https://learn.microsoft.com/en-us/purview/sit-create-a-custom-sensitive-information-type>
- **C.** Purview adds a space between double-byte words, so you define two variants of the keyword, and Microsoft recommends a string match instead of a word match in a keyword list. Reference: <https://learn.microsoft.com/en-us/purview/sit-create-a-custom-sensitive-information-type>
- **D.** Double-byte special characters shouldn't be used in the keyword, and Purview removes special characters such as punctuation. Reference: <https://learn.microsoft.com/en-us/purview/sit-create-a-custom-sensitive-information-type>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSC-401%20064f4312%5D%20You%20have%20a%20Microsoft%20365%20E5%20subscription.%20You%20are%20creating%20a&exam=SC-401&question=064f4312>)

</details>

## <a id="q-687e9fc8"></a>Question 2 · ID 687e9fc8

*Domain: Implement information protection*

You have a Microsoft 365 E5 subscription. Admin1 is a member of the Information Protection Admins role group. Admin1 must manage label policies only for users in France. Your organization has a Microsoft Entra administrative unit named AU-France that contains the French users. What should you do?

- **A.** Add AU-France to Label1 encryption settings
- **B.** Create a label policy scoped to France
- **C.** Move Admin1 to the Information Protection Readers group
- **D.** Assign AU-France to Admin1 in the role group

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Encryption settings assign usage rights to content and do not restrict which users an administrator can manage. Reference: <https://learn.microsoft.com/en-us/purview/encryption-sensitivity-labels>
- **B.** Scoping one policy to French users does not stop Admin1 from managing other users; administrative units must be assigned to Admin1 in the role group. Reference: <https://learn.microsoft.com/en-us/purview/get-started-with-sensitivity-labels>
- **C.** Information Protection Readers has view-only access, so Admin1 could no longer manage label policies at all. Reference: <https://learn.microsoft.com/en-us/defender-office-365/scc-permissions>
- **D.** Edit the role group, select the individual member, and use Assign admin units; Admin1 is then restricted to managing just the users in AU-France. References: <https://learn.microsoft.com/en-us/purview/get-started-with-sensitivity-labels> and <https://learn.microsoft.com/en-us/purview/purview-admin-units>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSC-401%20687e9fc8%5D%20You%20have%20a%20Microsoft%20365%20E5%20subscription.%20Admin1%20is%20a%20member&exam=SC-401&question=687e9fc8>)

</details>

## <a id="q-ada901fc"></a>Question 3 · ID ada901fc

*Domain: Implement data loss prevention and retention*

Your organization uses Microsoft Purview Data Loss Prevention (DLP). One DLP policy for OneDrive accounts must cover members of the Legal distribution group plus two interns, Kai and Noor, who belong to no group. Legal membership changes weekly, and new members must be covered without policy edits. No other users may be in scope. What should you do?

- **A.** List every Legal member and intern individually
- **B.** Include Kai's and Noor's accounts, then Legal
- **C.** Include Legal plus Kai's and Noor's accounts
- **D.** Put both interns in one group; include only groups

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** OneDrive scope accepts accounts, and a users-only list is the union of the listed users, but someone who joins Legal later isn't in scope until the policy is edited. References: <https://learn.microsoft.com/en-us/purview/dlp-learn-about-dlp> and <https://learn.microsoft.com/en-us/purview/dlp-policy-reference>
- **B.** DLP determines the scope by evaluating the union of groups, then the union of users, and then their intersection, so the interns remain outside the scope whichever is listed first. Reference: <https://learn.microsoft.com/en-us/purview/dlp-policy-reference>
- **C.** When users and groups are mixed, DLP scopes the policy only to the intersection of the listed groups' members and the listed users, and Kai and Noor aren't Legal members. Reference: <https://learn.microsoft.com/en-us/purview/dlp-policy-reference>
- **D.** For a policy that covers groups plus a few individuals outside them, the documented practice is to put those individuals into a group of their own. When only groups are listed, DLP adds all members of all the groups, and include options limit the location to those instances. References: <https://learn.microsoft.com/en-us/purview/dlp-policy-reference> and <https://learn.microsoft.com/en-us/purview/dlp-create-deploy-policy>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSC-401%20ada901fc%5D%20Your%20organization%20uses%20Microsoft%20Purview%20Data%20Loss%20Preventio&exam=SC-401&question=ada901fc>)

</details>

## <a id="q-c46003a3"></a>Question 4 · ID c46003a3

*Domain: Implement data loss prevention and retention*

You have a Microsoft 365 E5 subscription that uses Endpoint DLP on Windows 11 devices. You need one device rule that uses the File extension is condition to detect customer numbers in .dwg, .stp, and .igs engineering files. How should you enter the extensions in the condition?

- **A.** One extension per rule
- **B.** Separated by semicolons
- **C.** Separated by commas
- **D.** As a single wildcard pattern

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** The File extension is condition takes the extensions you need, separated by commas, in a single rule, so separate rules aren't needed. Reference: <https://learn.microsoft.com/en-us/purview/dlp-policy-reference>
- **B.** The documented format for the File extension is condition is a list of file extensions separated by commas. Reference: <https://learn.microsoft.com/en-us/purview/dlp-policy-reference>
- **C.** To use the File extension is condition, add the file extensions you need to monitor, separated by commas, to a rule in your policy. Reference: <https://learn.microsoft.com/en-us/purview/dlp-policy-reference>
- **D.** The File extension is condition takes the specific file extensions you need to monitor, separated by commas, rather than a pattern. Reference: <https://learn.microsoft.com/en-us/purview/dlp-policy-reference>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSC-401%20c46003a3%5D%20You%20have%20a%20Microsoft%20365%20E5%20subscription%20that%20uses%20Endpoint%20&exam=SC-401&question=c46003a3>)

</details>

## <a id="q-6c2ffae4"></a>Question 5 · ID 6c2ffae4

*Domain: Implement data loss prevention and retention*

You have a Microsoft 365 E5 subscription. An auto-apply retention label policy uses the U.S. Social Security Number (SSN) sensitive info type for a site named Site1. Site1 requires check-out, and several documents have only minor versions that were never published. Those documents aren't labeled, but published documents are. What is the cause?

- **A.** Built-in SITs aren't supported here
- **B.** Check-out disables all auto-labeling
- **C.** Site1 has no retention policy
- **D.** They have never been published

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Auto-applying retention labels supports specific types of sensitive information, including built-in types; only EDM-based types and document fingerprinting are excluded. References: <https://learn.microsoft.com/en-us/purview/retention> and <https://learn.microsoft.com/en-us/purview/apply-retention-labels-automatically>
- **B.** The published documents in the same site are labeled; the documented exclusion is specifically for draft or never-published items. Reference: <https://learn.microsoft.com/en-us/purview/apply-retention-labels-automatically>
- **C.** Retention policies apply to containers such as sites, while retention labels apply to individual items such as documents, so a site retention policy doesn't decide which documents get labels. Reference: <https://learn.microsoft.com/en-us/purview/create-retention-labels-data-lifecycle-management>
- **D.** SharePoint items that are in draft or that have never been published aren't supported when retention labels are auto-applied based on sensitive information, queries, or trainable classifiers. Reference: <https://learn.microsoft.com/en-us/purview/apply-retention-labels-automatically>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSC-401%206c2ffae4%5D%20You%20have%20a%20Microsoft%20365%20E5%20subscription.%20An%20auto-apply%20rete&exam=SC-401&question=6c2ffae4>)

</details>

## <a id="q-8b1057ee"></a>Question 6 · ID 8b1057ee

*Domain: Implement data loss prevention and retention*

Your organization uses Microsoft Purview Data Loss Prevention (DLP). Admin5 is a member of the Information Protection Admins and Organization Management role groups and holds no Microsoft Entra roles. Admin5 must keep managing DLP policies but must no longer view, create, or modify role groups. Other administrators' permissions must not change. What should you do?

- **A.** Remove Admin5 from Information Protection Admins
- **B.** Add Admin5 to the Information Protection Readers role group
- **C.** Remove Admin5 from the Organization Management role group
- **D.** Remove Role Management from Organization Management

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Organization Management includes both the DLP Compliance Management and Role Management roles by default, so Admin5 would keep managing DLP policies and could still modify role groups. Reference: <https://learn.microsoft.com/en-us/defender-office-365/scc-permissions>
- **B.** Adding a role group membership grants that group's roles but doesn't remove Admin5 from Organization Management, so Admin5 keeps the Role Management role that allows modifying role groups. References: <https://learn.microsoft.com/en-us/purview/purview-permissions> and <https://learn.microsoft.com/en-us/defender-office-365/scc-permissions>
- **C.** The Role Management role, which allows users to view, create, and modify role groups, is assigned to Organization Management and isn't a default role of Information Protection Admins. Information Protection Admins remains a role group that can create and deploy DLP policies. References: <https://learn.microsoft.com/en-us/defender-office-365/scc-permissions> and <https://learn.microsoft.com/en-us/purview/dlp-create-deploy-policy>
- **D.** A role group is the set of roles that its members receive, so removing Role Management from Organization Management would also take that role away from the group's other members. Reference: <https://learn.microsoft.com/en-us/purview/purview-permissions>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSC-401%208b1057ee%5D%20Your%20organization%20uses%20Microsoft%20Purview%20Data%20Loss%20Preventio&exam=SC-401&question=8b1057ee>)

</details>

## <a id="q-18825273"></a>Question 7 · ID 18825273

*Domain: Implement information protection*

You have a Microsoft 365 E5 subscription. User1 applies the Confidential label, which encrypts content, to an email and attaches an unencrypted Excel workbook named Q3.xlsx. The email goes to a colleague in your tenant. At the moment the email is sent, what does Q3.xlsx receive?

- **A.** Neither label nor encryption
- **B.** The encryption, but not the label
- **C.** The label and its encryption
- **D.** The label only, without the encryption

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Unencrypted Office documents attached to an encrypted email automatically inherit the same encryption settings, and that inheritance can't be turned off with a setting. Reference: <https://learn.microsoft.com/en-us/purview/encryption-sensitivity-labels>
- **B.** Unencrypted Office attachments inherit the email's encryption, but the email's sensitivity label isn't inherited; a label could later be applied by encryption-based label matching when a user in the tenant opens it. References: <https://learn.microsoft.com/en-us/purview/encryption-sensitivity-labels> and <https://learn.microsoft.com/en-us/purview/sensitivity-labels-office-apps>
- **C.** The attachment inherits the encryption settings, but any sensitivity label from the email isn't inherited by the attachment. Reference: <https://learn.microsoft.com/en-us/purview/encryption-sensitivity-labels>
- **D.** Label inheritance doesn't happen at send time; the encryption is what attachments inherit. References: <https://learn.microsoft.com/en-us/purview/encryption-sensitivity-labels> and <https://learn.microsoft.com/en-us/purview/rights-management-usage-rights>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSC-401%2018825273%5D%20You%20have%20a%20Microsoft%20365%20E5%20subscription.%20User1%20applies%20the%20&exam=SC-401&question=18825273>)

</details>

## <a id="q-be0abdfd"></a>Question 8 · ID be0abdfd

*Domain: Manage risks, alerts, and activities*

You have a Microsoft 365 E5 subscription. Several DLP alerts concern email messages that were later deleted. You need to identify which situation prevents you from downloading the email from within the DLP alert in the DLP Alerts dashboard. Which situation should you identify?

- **A.** An internal email deleted only by the sender
- **B.** An internal-to-external email deleted by the recipient
- **C.** An external sender's email deleted by the internal recipient
- **D.** An internal email deleted only by its internal recipient

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** For internal-to-internal email, download is unavailable only when both sender and recipient delete it; eDiscovery remains the evidence route when needed. References: <https://learn.microsoft.com/en-us/purview/dlp-alerts-dashboard-get-started> and <https://learn.microsoft.com/en-us/purview/edisc>
- **B.** For internal-to-external email, the documented blocking case is deletion by the sender; deletion by the external recipient isn't a listed scenario that prevents download. DLP protects email shared outside the organization. References: <https://learn.microsoft.com/en-us/purview/dlp-alerts-dashboard-get-started> and <https://learn.microsoft.com/en-us/purview/dlp-learn-about-dlp>
- **C.** Emails can't be downloaded from a DLP alert when an external-to-internal message is deleted by the recipient, an internal-to-external message is deleted by the sender, or an internal message is deleted by both parties. Reference: <https://learn.microsoft.com/en-us/purview/dlp-alerts-dashboard-get-started>
- **D.** For internal-to-internal email, download is blocked only when both parties delete the message; one deletion leaves it downloadable. Reference: <https://learn.microsoft.com/en-us/purview/dlp-alerts-dashboard-get-started>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSC-401%20be0abdfd%5D%20You%20have%20a%20Microsoft%20365%20E5%20subscription.%20Several%20DLP%20alerts&exam=SC-401&question=be0abdfd>)

</details>

## <a id="q-23fd2684"></a>Question 9 · ID 23fd2684

*Domain: Manage risks, alerts, and activities*

You have a Microsoft 365 E5 subscription. Last quarter, the Insider Risk Management alert volume was set to Fewer alerts. Investigators now report that no low-severity alerts appear in any policy. They want a balanced amount of medium and low alerts again, without the extra false positives of the highest setting. What should you do?

- **A.** Raise the File activity detection count.
- **B.** Choose the highest alert volume.
- **C.** Lower each policy's indicator thresholds.
- **D.** Change the alert volume to Default volume.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** File activity detection sets the number of daily events required to boost the score for unusual downloads. It doesn't restore low-severity alerts. Reference: <https://learn.microsoft.com/en-us/purview/insider-risk-management-settings-intelligent-detections>
- **B.** More alerts shows all medium and high alerts and most low alerts, which might result in more false positives. Reference: <https://learn.microsoft.com/en-us/purview/insider-risk-management-settings-intelligent-detections#configure-alert-volume-levels>
- **C.** Indicator thresholds tune when individual policies score activity. Fewer alerts still excludes low-severity alerts for all policies. References: <https://learn.microsoft.com/en-us/purview/insider-risk-management-settings-policy-indicators> and <https://learn.microsoft.com/en-us/purview/insider-risk-management-settings-intelligent-detections#configure-alert-volume-levels>
- **D.** Default volume shows all high-severity alerts and a balanced amount of medium-severity and low-severity alerts. Fewer alerts shows no low-severity alerts, and More alerts might produce more false positives. Reference: <https://learn.microsoft.com/en-us/purview/insider-risk-management-settings-intelligent-detections#configure-alert-volume-levels>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSC-401%2023fd2684%5D%20You%20have%20a%20Microsoft%20365%20E5%20subscription.%20Last%20quarter%2C%20the%20&exam=SC-401&question=23fd2684>)

</details>

## <a id="q-b8b9f3bf"></a>Question 10 · ID b8b9f3bf

*Domain: Manage risks, alerts, and activities*

You have a Microsoft 365 E5 subscription. User4 is a contributor on Case1 and can manage that case. User4 now needs to confirm or dismiss insider risk alerts during triage but must not view forensic captures or Content explorer files. The solution must follow the principle of least privilege. What should you do?

- **A.** Assign User4 Role Management.
- **B.** Re-add User4 as a contributor.
- **C.** Add User4 to the Analysts role group.
- **D.** Add User4 to the Investigators role group.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** The Role Management role lets a user view and manage role groups, which is what adding contributors requires. It does not grant alert triage. Reference: <https://learn.microsoft.com/en-us/purview/purview-permissions>
- **B.** Contributors have all case management control except confirming or dismissing alerts and editing contributors. Re-adding User4 changes nothing. Reference: <https://learn.microsoft.com/en-us/purview/insider-risk-management-cases>
- **C.** Insider Risk Management Analysts can investigate alerts and cases. They cannot view forensic captures or the case Content explorer. Reference: <https://learn.microsoft.com/en-us/purview/insider-risk-management-permissions>
- **D.** Investigators can triage alerts, but they can also view forensic captures and Content explorer, which breaks the requirement. Reference: <https://learn.microsoft.com/en-us/purview/insider-risk-management-permissions>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSC-401%20b8b9f3bf%5D%20You%20have%20a%20Microsoft%20365%20E5%20subscription.%20User4%20is%20a%20contrib&exam=SC-401&question=b8b9f3bf>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Microsoft. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← Microsoft exams](../README.md) · [All exams](../../README.md)
