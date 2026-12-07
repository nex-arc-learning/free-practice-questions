[← Microsoft exams](../README.md) · [All exams](../../README.md)

# Microsoft AB-900: Copilot &amp; Agent Admin Fundamentals — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [20 more free questions and the full practice exam](<https://nex-arc-learning.com/microsoft/ab-900>)

## <a id="q-aba2dd93"></a>Question 1 · ID aba2dd93

*Domain: Identify the core features and objects of Microsoft 365 services*

You are an IT administrator at Contoso. You need to view and modify Microsoft 365 Copilot scenarios in the Microsoft 365 admin center while following the principle of least privilege. Which Microsoft Entra role should you sign in with?

- **A.** Global Administrator, because only Global Administrators can access and configure Copilot settings in the Microsoft 365 admin center.
- **B.** AI Administrator, which provides permission to view and make changes to Copilot scenarios in the admin center.
- **C.** Global Reader, which provides the permissions to both view and modify all Copilot scenarios in the Microsoft 365 admin center.
- **D.** License Administrator, which provides full management access to Copilot features and all scenarios in the Microsoft 365 admin center.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Incorrect. While Global Administrator can manage Copilot settings, it has far more permissions than needed. Microsoft states that Global Administrator is a highly privileged role and should be limited to emergency scenarios. Reference: <https://learn.microsoft.com/en-us/copilot/microsoft-365/microsoft-365-copilot-page>
- **B.** Correct. The AI Administrator role is the least privileged role that allows both viewing and modifying Copilot scenarios in the Microsoft 365 admin center. Microsoft recommends using roles with the fewest permissions needed to complete tasks. Reference: <https://learn.microsoft.com/en-us/copilot/microsoft-365/microsoft-365-copilot-page>
- **C.** Incorrect. The Global Reader role only allows viewing Copilot scenarios in the admin center. It does not provide permission to make changes to Copilot settings or configurations. Reference: <https://learn.microsoft.com/en-us/copilot/microsoft-365/microsoft-365-copilot-page>
- **D.** Incorrect. The License Administrator role manages product license assignments. It does not provide permission to view or modify Copilot scenarios and settings in the admin center. Reference: <https://learn.microsoft.com/en-us/copilot/microsoft-365/microsoft-365-copilot-page>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAB-900%20aba2dd93%5D%20You%20are%20an%20IT%20administrator%20at%20Contoso.%20You%20need%20to%20view%20and&exam=AB-900&question=aba2dd93>)

</details>

## <a id="q-95650a35"></a>Question 2 · ID 95650a35

*Domain: Identify the core features and objects of Microsoft 365 services*

You are an Exchange Online administrator at Adventure Works. An employee is leaving the company, and the department manager wants the team to continue accessing the departing employee's mailbox for ongoing customer correspondence. What should you do?

- **A.** Convert the user mailbox to a shared mailbox in the Exchange admin center, then assign delegation permissions to team members.
- **B.** Configure email forwarding on the departing employee's mailbox to redirect all messages to the department manager's mailbox.
- **C.** Change the mailbox type from User to Shared in the Microsoft Entra admin center under the departing employee's account properties.
- **D.** Delete the departing employee's mailbox and create a new shared mailbox with the same email address and imported content.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct. The Exchange admin center provides a Convert to shared mailbox option in the user mailbox properties. After conversion, administrators can assign Full Access and Send As permissions so team members can access and respond from the shared mailbox. Reference: <https://learn.microsoft.com/en-us/exchange/recipients-in-exchange-online/manage-user-mailboxes/convert-a-mailbox>
- **B.** Incorrect. Email forwarding only redirects new incoming messages and does not give team members access to existing mailbox content, sent items, or the ability to respond as the original mailbox. Reference: <https://learn.microsoft.com/en-us/exchange/recipients-in-exchange-online/manage-user-mailboxes/manage-user-mailboxes>
- **C.** Incorrect. Microsoft Entra admin center manages identity and access settings, not Exchange mailbox types. Mailbox type conversions are performed in the Exchange admin center or Microsoft 365 admin center. Reference: <https://learn.microsoft.com/en-us/exchange/recipients-in-exchange-online/manage-user-mailboxes/convert-a-mailbox>
- **D.** Incorrect. Deleting the mailbox risks data loss and requires a complex restoration process. The Exchange admin center has a built-in option to convert an existing user mailbox directly to a shared mailbox without data loss. Reference: <https://learn.microsoft.com/en-us/exchange/recipients-in-exchange-online/manage-user-mailboxes/convert-a-mailbox>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAB-900%2095650a35%5D%20You%20are%20an%20Exchange%20Online%20administrator%20at%20Adventure%20Works.&exam=AB-900&question=95650a35>)

</details>

## <a id="q-4dc69a38"></a>Question 3 · ID 4dc69a38

*Domain: Understand data protection and governance tasks for Microsoft 365 and Copilot*

You are a compliance administrator at Contoso. You need to discover which files across Exchange, SharePoint, and OneDrive contain data matching built-in sensitive information types like credit card numbers and social security numbers. Which Microsoft Purview tool provides this data discovery capability?

- **A.** Use Compliance Manager, which automatically scans your content locations and generates a detailed list of files matching each sensitive information type.
- **B.** Use Microsoft Purview audit logs, which record every instance where a sensitive information type is detected in content across Exchange, SharePoint, and OneDrive.
- **C.** Use Activity Explorer, which scans all content locations and generates a real-time inventory of files matching each sensitive information type.
- **D.** Use Data Explorer, which displays a snapshot of items classified by sensitive information types across your organization's content locations.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Incorrect. Compliance Manager assesses your organization's compliance posture against regulatory requirements and provides improvement actions. It does not scan content to identify sensitive information types in specific files. Reference: <https://learn.microsoft.com/en-us/purview/compliance-manager>
- **B.** Incorrect. Audit logs record user and administrator activities such as sign-ins and configuration changes. They do not provide an inventory of content classified by sensitive information types. Reference: <https://learn.microsoft.com/en-us/purview/audit-solutions-overview>
- **C.** Incorrect. Activity Explorer tracks actions users take on labeled content, such as labeling events and DLP policy matches. It does not provide a snapshot of where sensitive information types exist across content locations. Reference: <https://learn.microsoft.com/en-us/purview/data-classification-activity-explorer>
- **D.** Correct. Data Explorer shows a current snapshot of items that have been classified as a sensitive information type in your organization. You can filter by specific SITs and drill into Exchange, SharePoint, and OneDrive locations to discover where sensitive data resides. Reference: <https://learn.microsoft.com/en-us/purview/data-classification-data-explorer>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAB-900%204dc69a38%5D%20You%20are%20a%20compliance%20administrator%20at%20Contoso.%20You%20need%20to%20d&exam=AB-900&question=4dc69a38>)

</details>

## <a id="q-6c191ac3"></a>Question 4 · ID 6c191ac3

*Domain: Perform basic administrative tasks for Copilot and agents*

The IT team at Fabrikam has been using a PowerShell script with Set-MgUserLicense to assign Copilot licenses to individual users. As the organization grows, the team finds it difficult to maintain the script as new employees join and others leave departments. What is a more scalable approach to manage ongoing Copilot license assignments?

- **A.** Assign the Copilot license to a Microsoft Entra ID security group so members automatically receive and lose the license.
- **B.** Create a scheduled PowerShell script that runs daily using Task Scheduler to detect new unlicensed department members and assign Copilot licenses.
- **C.** Configure a distribution list in Exchange Online with automatic license assignment enabled to grant Copilot licenses to all distribution list members.
- **D.** Build a Power Automate flow that triggers when a new user is created in Microsoft Entra ID and calls Set-MgUserLicense through a custom HTTP connector.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct. Group-based licensing in Microsoft Entra ID automatically assigns licenses to all group members. When users are added to or removed from the group, their licenses are updated automatically, eliminating the need for per-user scripting. Reference: <https://learn.microsoft.com/en-us/entra/identity/users/licensing-powershell-graph-examples>
- **B.** Incorrect. While scheduled scripts provide some automation, group-based licensing is the recommended built-in approach for dynamic license management. Scheduled scripts require ongoing maintenance and do not respond to changes in real time. Reference: <https://learn.microsoft.com/en-us/entra/identity/users/licensing-powershell-graph-examples>
- **C.** Incorrect. Distribution lists in Exchange Online are used for email delivery and do not support license assignment. Microsoft Entra ID security groups with group-based licensing provide automatic license management for members. Reference: <https://learn.microsoft.com/en-us/entra/identity/users/licensing-powershell-graph-examples>
- **D.** Incorrect. While Power Automate can automate workflows, group-based licensing in Microsoft Entra ID is the built-in and recommended solution for automatically assigning licenses to users without custom automation development. Reference: <https://learn.microsoft.com/en-us/entra/identity/users/licensing-powershell-graph-examples>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAB-900%206c191ac3%5D%20The%20IT%20team%20at%20Fabrikam%20has%20been%20using%20a%20PowerShell%20script%20w&exam=AB-900&question=6c191ac3>)

</details>

## <a id="q-02db0f73"></a>Question 5 · ID 02db0f73

*Domain: Perform basic administrative tasks for Copilot and agents*

You are reviewing the Microsoft 365 Copilot usage report at Fabrikam. The report shows 300 Enabled Users but only 150 Active Users. What does the Active Users metric measure?

- **A.** The number of users who submitted at least ten prompts to Copilot Chat during the selected timeframe to qualify as actively engaged.
- **B.** The number of users who signed in to any Microsoft 365 application during the selected timeframe regardless of their Copilot usage.
- **C.** The number of enabled users who tried a user-initiated Copilot feature in one or more Microsoft 365 apps during the selected timeframe.
- **D.** The number of users whose Microsoft 365 Copilot licenses are currently assigned and not in a suspended or disabled state in the tenant.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Incorrect. There is no minimum prompt threshold for Active Users. A user is counted as active if they tried any user-initiated Copilot feature in any Microsoft 365 app during the selected timeframe. Reference: <https://learn.microsoft.com/en-us/microsoft-365/admin/activity-reports/microsoft-365-copilot-usage>
- **B.** Incorrect. Active Users specifically measures Copilot feature usage, not general Microsoft 365 sign-ins. A user who signs in to Outlook but never uses a Copilot feature would not be counted as active. Reference: <https://learn.microsoft.com/en-us/microsoft-365/admin/activity-reports/microsoft-365-copilot-usage>
- **C.** Correct. Active Users in the Copilot usage report represents enabled users who tried a user-initiated Microsoft 365 Copilot feature in one or more apps during the selected timeframe. This measures actual Copilot engagement beyond license assignment. Reference: <https://learn.microsoft.com/en-us/microsoft-365/admin/activity-reports/microsoft-365-copilot-usage>
- **D.** Incorrect. Active Users measures actual Copilot usage, not license status. Enabled Users tracks users with assigned licenses. A user with an assigned license who never uses Copilot is enabled but not active. Reference: <https://learn.microsoft.com/en-us/microsoft-365/admin/activity-reports/microsoft-365-copilot-usage>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAB-900%2002db0f73%5D%20You%20are%20reviewing%20the%20Microsoft%20365%20Copilot%20usage%20report%20at%20&exam=AB-900&question=02db0f73>)

</details>

## <a id="q-d22dce47"></a>Question 6 · ID d22dce47

*Domain: Identify the core features and objects of Microsoft 365 services*

A security administrator at Contoso needs to investigate suspicious identity activity. The administrator opens Microsoft Entra ID Protection and wants to understand which reports are available for investigation. Which statement correctly describes the reports provided by ID Protection?

- **A.** ID Protection provides three reports: risk detections for individual suspicious events, risky sign-ins for sign-ins with detections, and risky users for accounts at risk.
- **B.** ID Protection generates a single consolidated risk report that combines all risk events, sign-in anomalies, and user threats into a unified view organized by severity level.
- **C.** ID Protection sends risk data exclusively to Microsoft Defender XDR and requires administrators to investigate all identity risks from within the Microsoft Defender portal only.
- **D.** ID Protection produces monthly compliance reports that summarize the total number of blocked sign-ins without providing details about individual risk detections or affected user accounts.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct. ID Protection provides three key reports for administrators to investigate risks: risk detections report each suspicious event, risky sign-ins report sign-ins with one or more risk detections, and risky users report accounts with risky sign-ins or risk detections. Reference: <https://learn.microsoft.com/en-us/entra/id-protection/overview-identity-protection>
- **B.** Incorrect. ID Protection does not combine all risks into a single report. It separates risk information into three distinct reports: risk detections, risky sign-ins, and risky users to support structured investigation workflows. Reference: <https://learn.microsoft.com/en-us/entra/id-protection/overview-identity-protection>
- **C.** Incorrect. While ID Protection integrates with Microsoft Defender XDR, it also provides native risk reports directly in the Microsoft Entra admin center for risk detections, risky sign-ins, and risky users. Reference: <https://learn.microsoft.com/en-us/entra/id-protection/overview-identity-protection>
- **D.** Incorrect. ID Protection provides detailed and continuously updated reports on individual risk detections, risky sign-ins, and risky users rather than monthly compliance summaries. Reference: <https://learn.microsoft.com/en-us/entra/id-protection/overview-identity-protection>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAB-900%20d22dce47%5D%20A%20security%20administrator%20at%20Contoso%20needs%20to%20investigate%20sus&exam=AB-900&question=d22dce47>)

</details>

## <a id="q-252794a5"></a>Question 7 · ID 252794a5

*Domain: Understand data protection and governance tasks for Microsoft 365 and Copilot*

You are a security administrator at Northwind Traders. You need a point-in-time inventory showing where confidential-labeled documents are currently stored across Microsoft 365, rather than a history of the actions users have taken on those documents. Which tool meets this need?

- **A.** Data explorer, which presents the current locations of items that carry sensitivity labels or match sensitive information types.
- **B.** Content search in eDiscovery, which collects documents matching keywords for a legal investigation and can place them on hold.
- **C.** Communication Compliance, which reviews messages for policy violations such as harassment or regulatory breaches.
- **D.** Activity explorer, which presents the actions taken on labeled content over time, such as label changes, downloads, and sharing events.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct. Data explorer gives a snapshot of where classified items reside, making it the right choice when you need to know where labeled content currently exists rather than what was done to it. Reference: <https://learn.microsoft.com/en-us/purview/data-classification-data-explorer>
- **B.** Incorrect. Content search locates items for investigations by keyword and query, not a classification-based inventory of labeled content locations. Reference: <https://learn.microsoft.com/en-us/purview/ediscovery-content-search-overview>
- **C.** Incorrect. Communication Compliance detects risky or non-compliant communications and does not provide an inventory of where labeled documents are stored. Reference: <https://learn.microsoft.com/en-us/purview/communication-compliance>
- **D.** Incorrect. Activity explorer focuses on the history of actions performed on labeled content, not a point-in-time inventory of where items are stored. Reference: <https://learn.microsoft.com/en-us/purview/data-classification-activity-explorer>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAB-900%20252794a5%5D%20You%20are%20a%20security%20administrator%20at%20Northwind%20Traders.%20You%20n&exam=AB-900&question=252794a5>)

</details>

## <a id="q-108a15e2"></a>Question 8 · ID 108a15e2

*Domain: Understand data protection and governance tasks for Microsoft 365 and Copilot*

A colleague at Fabrikam asks you how Microsoft 365 Copilot is able to include relevant emails, documents, and chats from across the organization when generating a response to a user's prompt. Which statement correctly describes the role of Microsoft Graph?

- **A.** Microsoft Graph copies all organizational content into a separate Copilot database each night so that Copilot can respond without checking permissions during the day.
- **B.** Microsoft Graph assigns each user a fixed set of documents at license assignment, and Copilot can only reference those documents for the life of the license.
- **C.** Microsoft Graph grounds Copilot's responses by connecting the prompt to the user's relevant Microsoft 365 content, such as emails, documents, and chats they can access.
- **D.** Microsoft Graph translates the user's prompt into the appropriate language before Copilot searches public web sources for matching information.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Incorrect. Microsoft Graph does not duplicate content into a separate database that bypasses permissions. It surfaces content the user is authorized to access at query time. Reference: <https://learn.microsoft.com/en-us/copilot/microsoft-365/microsoft-365-copilot-privacy>
- **B.** Incorrect. Microsoft Graph does not assign a static document set. It dynamically surfaces relevant content the user can access for each prompt. Reference: <https://learn.microsoft.com/en-us/copilot/microsoft-365/microsoft-365-copilot-architecture>
- **C.** Correct. Microsoft Graph provides the connection to organizational content that grounds Copilot responses, surfacing relevant emails, files, and chats that the signed-in user already has permission to access. Reference: <https://learn.microsoft.com/en-us/copilot/microsoft-365/microsoft-365-copilot-architecture>
- **D.** Incorrect. Microsoft Graph connects Copilot to organizational data, not to language translation or public web searches for grounding. Reference: <https://learn.microsoft.com/en-us/copilot/microsoft-365/microsoft-365-copilot-overview>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAB-900%20108a15e2%5D%20A%20colleague%20at%20Fabrikam%20asks%20you%20how%20Microsoft%20365%20Copilot%20i&exam=AB-900&question=108a15e2>)

</details>

## <a id="q-a9f02e40"></a>Question 9 · ID a9f02e40

*Domain: Understand data protection and governance tasks for Microsoft 365 and Copilot*

A user at Contoso opens a Word document labeled 'Confidential' and changes the label to 'General,' which has a lower priority. The label policy requires justification for lowering a label classification. What happens when the user makes this change?

- **A.** The label change request is routed to the compliance administrator for approval, and the document retains the Confidential label until the request is reviewed.
- **B.** The document encryption is permanently removed when the label is downgraded, and the original protection cannot be restored even if the Confidential label is reapplied.
- **C.** The label change is blocked because sensitivity labels cannot be downgraded after a higher-priority label has been applied to a document in Office apps.
- **D.** The user is prompted to provide a justification reason, which is recorded and visible to administrators in activity explorer.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Incorrect. Downgrade justification does not require administrator approval. The user provides a justification reason directly in the Office app and proceeds immediately after submitting it. Reference: <https://learn.microsoft.com/en-us/purview/sensitivity-labels>
- **B.** Incorrect. Protection settings change according to the new label configuration. Reapplying the original higher-priority label restores its configured encryption and protection settings. Reference: <https://learn.microsoft.com/en-us/purview/sensitivity-labels>
- **C.** Incorrect. Sensitivity labels can be downgraded by users. The label policy can require justification for the downgrade, but it does not permanently block the change from occurring. Reference: <https://learn.microsoft.com/en-us/purview/sensitivity-labels>
- **D.** Correct. When a label policy requires downgrade justification, users must provide a reason before the change is accepted. Administrators can view the justification reason along with the label change in activity explorer. Reference: <https://learn.microsoft.com/en-us/purview/sensitivity-labels>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAB-900%20a9f02e40%5D%20A%20user%20at%20Contoso%20opens%20a%20Word%20document%20labeled%20'Confidentia&exam=AB-900&question=a9f02e40>)

</details>

## <a id="q-697e50af"></a>Question 10 · ID 697e50af

*Domain: Perform basic administrative tasks for Copilot and agents*

A financial controller at Fabrikam opens a budget tracking workbook in Excel and finds that the Copilot button is greyed out. The file is saved as a .csv on the user's local desktop. What must the controller do to enable Copilot in Excel?

- **A.** Convert the budget data into a PivotTable and save the .csv file directly to SharePoint Online to activate the Copilot button.
- **B.** Save the file in a supported format such as .xlsx to OneDrive or SharePoint and enable AutoSave.
- **C.** Install the Copilot data analysis add-in from the Microsoft 365 app store and restart the Excel desktop application.
- **D.** Request that the administrator assign a dedicated Copilot for Excel license to the financial controller's user account.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Incorrect. Converting data to a PivotTable is not a prerequisite for Copilot. The .csv file format is not supported by Copilot in Excel regardless of where it is saved. The file must be saved as .xlsx, .xlsb, or .xlsm. Reference: <https://support.microsoft.com/en-us/topic/format-data-for-copilot-in-excel-1604c8eb-57f1-4db1-8363-d53336228c65>
- **B.** Correct. Copilot in Excel requires files saved in supported formats (.xlsx, .xlsb, or .xlsm) to OneDrive or SharePoint with AutoSave enabled. A .csv file stored locally does not meet any of these requirements. Reference: <https://support.microsoft.com/en-us/excel/copilot/frequently-asked-questions-about-copilot-in-excel>
- **C.** Incorrect. Copilot in Excel is a built-in feature included with Microsoft 365 Copilot licensing, not a separate add-in. The issue is the unsupported file format (.csv) and the local storage location, not a missing add-in. Reference: <https://support.microsoft.com/en-US/Excel/copilot/get-started-with-copilot-in-excel>
- **D.** Incorrect. There is no separate Copilot for Excel license. Copilot in Excel is included with the Microsoft 365 Copilot subscription. The problem is the file format and storage location, not a licensing issue. Reference: <https://support.microsoft.com/en-us/excel/copilot/frequently-asked-questions-about-copilot-in-excel>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAB-900%20697e50af%5D%20A%20financial%20controller%20at%20Fabrikam%20opens%20a%20budget%20tracking%20w&exam=AB-900&question=697e50af>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Microsoft. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← Microsoft exams](../README.md) · [All exams](../../README.md)
