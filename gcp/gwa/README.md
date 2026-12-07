[← GCP exams](../README.md) · [All exams](../../README.md)

# GCP GWA: Workspace Administrator — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [20 more free questions and the full practice exam](<https://nex-arc-learning.com/gcp/gwa>)

## <a id="q-54d525b1"></a>Question 1 · ID 54d525b1

*Domain: Managing core Workspace services*

Your organization wants to prevent data leakage through file sharing in Google Chat with external users. Internal file sharing should remain unrestricted. What is the appropriate configuration in the Admin console?

- **A.** Navigate to Apps &gt; Google Workspace &gt; Google Chat, select Chat File Sharing, and set External file sharing to 'No files'.
- **B.** Navigate to Security &gt; Data protection, create a DLP rule that blocks file uploads when the recipient domain is external.
- **C.** Navigate to Apps &gt; Google Workspace &gt; Google Drive and Docs, select Sharing settings, and configure external sharing restrictions for all Drive files.
- **D.** Navigate to Apps &gt; Google Workspace &gt; Google Chat, select Chat File Sharing, and set both Internal and External file sharing to 'No files'.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct. In the Chat File Sharing settings, you can configure external file sharing separately from internal file sharing. Setting External file sharing to 'No files' prevents users from sharing files with external users in Chat, while internal file sharing remains unrestricted. This helps protect sensitive information from unauthorized external sharing. Reference: <https://knowledge.workspace.google.com/?visit_id=639201296971352099-723898520&rd=1>
- **B.** Incorrect. While DLP rules can help prevent sharing of sensitive content, they are not designed to completely block file sharing based on whether the recipient is external. The Chat File Sharing settings provide direct control over external file sharing capabilities.
- **C.** Incorrect. Drive sharing settings control Drive file sharing, not Chat file sharing. While there may be overlap when sharing Drive files in Chat, the specific control for Chat file sharing is found in the Google Chat settings within the Admin console. Reference: <https://support.google.com/a/answer/10208642>
- **D.** Incorrect. This configuration would prevent all file sharing in Chat, including internal sharing. The requirement is to only restrict external file sharing while allowing internal sharing to remain unrestricted. Reference: <https://knowledge.workspace.google.com/?visit_id=639201296971352099-723898520&rd=1>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BGWA%2054d525b1%5D%20Your%20organization%20wants%20to%20prevent%20data%20leakage%20through%20file&exam=GWA&question=54d525b1>)

</details>

## <a id="q-5cf85826"></a>Question 2 · ID 5cf85826

*Domain: Monitoring and troubleshooting common issues*

Your organization uses automated monitoring tools and you want to receive programmatic notifications when Google Workspace services experience disruptions. You need to integrate service status information with your existing incident management system. What should you do?

- **A.** Enable the Workspace Status API in the Google Cloud Console and create a Cloud Run function to poll for status changes.
- **B.** Subscribe to the RSS feed provided by the Google Workspace Status Dashboard and configure your monitoring system to parse the feed for incident updates.
- **C.** Configure alert rules in the Admin console Security Center to trigger notifications when Google services experience disruptions.
- **D.** Set up activity rules in the Admin console to monitor Google Workspace service status changes and send email notifications.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Incorrect. There is no separate 'Workspace Status API' for Google Workspace services. The RSS feed from the Status Dashboard is the recommended method for programmatic integration with external monitoring systems. Reference: <https://support.google.com/a/answer/9318715>
- **B.** Correct. The Google Workspace Status Dashboard provides an RSS feed that delivers real-time updates about service disruptions. Organizations can integrate this feed with their monitoring and incident management systems to receive automated notifications when issues occur. Reference: <https://support.google.com/a/answer/9318715>
- **C.** Incorrect. The Security Center in the Admin console provides security-related alerts for your organization, such as suspicious activity or potential threats. It does not provide alerts about Google service disruptions or outages. Reference: <https://knowledge.workspace.google.com/admin/security/use-the-security-dashboard?visit_id=639201296623524757-792943799&rd=1>
- **D.** Incorrect. Activity rules in the Admin console are used to create alerts based on user or admin activity events within your organization, such as login attempts or file sharing. They cannot monitor external Google service status changes. Reference: <https://knowledge.workspace.google.com/admin/security/view-alert-details?visit_id=639201296643258199-1273727345&rd=1>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BGWA%205cf85826%5D%20Your%20organization%20uses%20automated%20monitoring%20tools%20and%20you%20wa&exam=GWA&question=5cf85826>)

</details>

## <a id="q-09b18ec6"></a>Question 3 · ID 09b18ec6

*Domain: Managing core Workspace services*

An employee left your company, and you need to transfer all files from a Shared Drive they created to continue the department's work. Unlike personal My Drive files, what is important to understand about file ownership in Shared Drives when managing this transition?

- **A.** Files in Shared Drives are owned by the organization, not by individual users, so no ownership transfer is needed when an employee leaves.
- **B.** You must export all files from the Shared Drive and reimport them under a new owner's account to maintain access.
- **C.** The Shared Drive creator owns all files, so you must transfer ownership of each file to another user before deleting the account.
- **D.** Files in Shared Drives are owned by whoever uploaded them, requiring individual ownership transfers for each file.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct. Unlike files in My Drive which are owned by individual users, files stored in Shared Drives are owned by the organization. When an employee leaves, their access to the Shared Drive is removed, but the files remain accessible to other members without any ownership transfer. This is a key benefit of using Shared Drives for team collaboration. Reference: <https://support.google.com/a/answer/7212025>
- **B.** Incorrect. Exporting and reimporting files is unnecessary because Shared Drive files are owned by the organization. The files remain in place and accessible to all Shared Drive members when a user leaves. This approach would also result in losing version history and collaboration features. Reference: <https://support.google.com/a/answer/7212025>
- **C.** Incorrect. In Shared Drives, the organization owns all files regardless of who created them or uploaded them. Individual users, including the Shared Drive creator, do not own files within a Shared Drive. Ownership transfer is only relevant for files in personal My Drive storage. Reference: <https://support.google.com/a/answer/7212025>
- **D.** Incorrect. Shared Drive files are owned by the organization, not by the user who uploaded them. This organizational ownership model means files remain accessible to members even when uploaders leave, eliminating the need to track and transfer individual file ownership. Reference: <https://support.google.com/a/answer/7212025>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BGWA%2009b18ec6%5D%20An%20employee%20left%20your%20company%2C%20and%20you%20need%20to%20transfer%20all%20&exam=GWA&question=09b18ec6>)

</details>

## <a id="q-313b2839"></a>Question 4 · ID 313b2839

*Domain: Managing security policies and access controls*

Your security team is concerned about the number of third-party applications that users have granted access to company data. They want to identify which apps have been granted access and what data they can access. You need to provide this visibility. What should you do?

- **A.** Navigate to Reporting &gt; Audit and investigation &gt; OAuth log events to view which users granted access to which apps, including the OAuth scopes that were authorized for each app.
- **B.** Navigate to Apps &gt; Google Workspace Marketplace apps &gt; Installed apps to view all third-party applications installed across the organization.
- **C.** Navigate to Security &gt; Access and Data Control &gt; API controls &gt; Manage third-party app access to view all apps with any level of access configured by administrators.
- **D.** Navigate to Security &gt; Security center &gt; Dashboard to view the OAuth grants activity charts showing new app authorizations across the organization.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct. The OAuth log events (OAuth Token audit log) records when users grant access to third-party applications, including the app name, user, and the APIs/scopes the app can access. This provides the visibility needed to identify which apps have been granted access and what data they can access. Reference: <https://knowledge.workspace.google.com/admin/reports/oauth-log-events?visit_id=639201296599192061-1600578758&rd=1>
- **B.** Incorrect. The Marketplace apps section only shows apps installed from the Google Workspace Marketplace. It does not show OAuth authorizations for web-based third-party apps that users authorize directly, nor does it show the specific OAuth scopes granted. Reference: <https://knowledge.workspace.google.com/admin/apps/manage-the-marketplace-app-allowlist-for-your-organization?visit_id=639201296564094226-1864085266&rd=1>
- **C.** Incorrect. The Manage third-party app access page shows apps that administrators have explicitly configured (trusted, limited, or blocked), but it does not show all apps that users have granted access to. Users can grant access to unconfigured apps based on the organization's settings. Reference: <https://knowledge.workspace.google.com/admin/apps/control-which-apps-access-google-workspace-data?visit_id=639201296560462212-3196546768&rd=1>
- **D.** Incorrect. While the Security dashboard provides charts on OAuth grants to new apps, it shows aggregate trends rather than detailed information about specific apps and their scopes. For detailed audit information about which users granted access to which apps with specific scopes, the OAuth log events provide more comprehensive data. Reference: <https://knowledge.workspace.google.com/admin/security/use-the-security-dashboard?visit_id=639201296623524757-792943799&rd=1>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BGWA%20313b2839%5D%20Your%20security%20team%20is%20concerned%20about%20the%20number%20of%20third-pa&exam=GWA&question=313b2839>)

</details>

## <a id="q-249720f9"></a>Question 5 · ID 249720f9

*Domain: Managing user accounts, domains, and Directory*

You are designing an OU structure for a multinational company with offices in the United States, Europe, and Asia. Each region has three departments: Sales, Operations, and IT. The company requires data residency compliance for European users. You need to design the OU hierarchy. What is the most appropriate approach?

- **A.** Create region-based parent OUs (US, Europe, Asia) as the first level, then create department child OUs under each region. Configure data region settings at the Europe parent OU.
- **B.** Create a single OU for all European users regardless of department and configure data region settings. Create department-based OUs only for US and Asian users.
- **C.** Create a flat OU structure with nine separate child OUs directly under the root OU representing each region-department combination. Configure data region settings for each European-related OU.
- **D.** Create department-based parent OUs (Sales, Operations, IT) as the first level, then create regional child OUs under each department. Apply data region settings to each regional child OU under each department separately.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct. When data residency is a primary requirement, region-based OUs at the top level allow administrators to apply geographic data region settings to all users in that region efficiently. Department OUs can then be created under regional OUs for department-specific policies. Data region settings can be applied at the OU level and inherited by child OUs. Reference: <https://support.google.com/a/answer/9378028>
- **B.** Incorrect. This approach prevents applying department-specific policies to European users since they would all be in a single OU. A hierarchical structure with Europe as the parent and departments as children allows both data residency and department-specific policy management. Reference: <https://support.google.com/a/answer/9378028>
- **C.** Incorrect. A flat structure with nine OUs requires redundant configuration of the same data region settings for three European OUs. This approach does not leverage OU hierarchy inheritance efficiently and increases administrative burden. Reference: <https://support.google.com/a/answer/9378028>
- **D.** Incorrect. While this structure is possible, it requires configuring data region settings multiple times (once for each European child OU under each department). This creates additional administrative overhead and increases the risk of configuration errors when a region-based structure would allow a single configuration point for data residency. Reference: <https://support.google.com/a/answer/9378028>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BGWA%20249720f9%5D%20You%20are%20designing%20an%20OU%20structure%20for%20a%20multinational%20compan&exam=GWA&question=249720f9>)

</details>

## <a id="q-47505e68"></a>Question 6 · ID 47505e68

*Domain: Managing user accounts, domains, and Directory*

Your company has expanded to three new office buildings across different cities. You need to design an organizational unit (OU) structure that allows building-specific administrators to manage users and apply distinct Google Workspace policies per building while maintaining centralized oversight. What should you do?

- **A.** Create Google Groups for each building and apply all policies at the group level instead of using organizational units.
- **B.** Place all users in the root OU and use configuration groups to apply building-specific policies to avoid complexity.
- **C.** Create separate Google Workspace accounts for each building to ensure complete isolation of users and policies between locations.
- **D.** Create child OUs under the root OU for each building and delegate administrative roles to building-specific administrators for their respective OUs.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Incorrect. While groups can be used for some settings, OUs are the recommended structure for applying location-based policies such as service access, security settings, and feature rollouts. Groups cannot replace OUs for all policy types. Reference: <https://knowledge.workspace.google.com/admin/users/advanced/how-the-organizational-structure-works?visit_id=639201296603575388-3463568504&rd=1>
- **B.** Incorrect. Keeping all users in the root OU would make it difficult to apply comprehensive building-specific policies. OUs provide more granular control over Workspace services and settings than groups alone. Reference: <https://knowledge.workspace.google.com/admin/users/advanced/how-the-organizational-structure-works?visit_id=639201296603575388-3463568504&rd=1>
- **C.** Incorrect. Creating separate Google Workspace accounts would fragment administration and prevent centralized oversight. Google recommends using OUs within a single account to maintain unified management while enabling location-specific policies. Reference: <https://knowledge.workspace.google.com/admin/users/advanced/how-the-organizational-structure-works?visit_id=639201296603575388-3463568504&rd=1>
- **D.** Correct. Creating child OUs for each building allows you to segment users by location and apply building-specific policies. Delegating administrative roles to building administrators for their respective OUs follows Google-recommended practices for OU hierarchy design while maintaining centralized control at the root level. Reference: <https://knowledge.workspace.google.com/admin/users/advanced/how-the-organizational-structure-works?visit_id=639201296603575388-3463568504&rd=1>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BGWA%2047505e68%5D%20Your%20company%20has%20expanded%20to%20three%20new%20office%20buildings%20acro&exam=GWA&question=47505e68>)

</details>

## <a id="q-6e3c8920"></a>Question 7 · ID 6e3c8920

*Domain: Managing data governance and compliance*

Your organization's legal department requires that all outbound emails containing the word 'Confidential' in the subject line be reviewed before delivery. Users should still be able to send the emails, but an administrator must approve them first. You need to configure Gmail to meet this requirement. What should you do?

- **A.** Create a content compliance rule that matches the full headers for the keyword 'Confidential' and set the action to reject the message.
- **B.** Create an objectionable content rule that scans all content for 'Confidential' and adds a custom header to flag the message.
- **C.** Create a routing rule that adds a compliance footer to all outbound messages containing 'Confidential' in the body.
- **D.** Create a content compliance rule that matches the subject header for the keyword 'Confidential' and set the action to quarantine the message.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Incorrect. Rejecting messages would prevent users from sending the emails entirely, which does not meet the requirement for administrator review before delivery. Additionally, full headers would scan all headers rather than specifically the subject line. Reference: <https://knowledge.workspace.google.com/admin/gmail/advanced/set-up-rules-for-advanced-email-content-filtering?visit_id=639201296638081551-3968311063&rd=1>
- **B.** Incorrect. Adding a custom header does not address the requirement for administrator review before delivery. The objectionable content setting would scan body content rather than specifically the subject line. Reference: <https://knowledge.workspace.google.com/admin/gmail/advanced/set-up-rules-for-advanced-email-content-filtering?visit_id=639201296638081551-3968311063&rd=1>
- **C.** Incorrect. Adding a compliance footer does not provide the required administrator review functionality before message delivery. The requirement specifically calls for messages to be reviewed before being sent. Reference: <https://knowledge.workspace.google.com/admin/gmail/advanced/set-up-rules-for-advanced-email-content-filtering?visit_id=639201296638081551-3968311063&rd=1>
- **D.** Correct. Content compliance rules in Gmail can match specific content in the subject header. Setting the action to quarantine allows administrators to review messages before delivery, meeting the legal department's requirements without blocking users from sending emails. Reference: <https://knowledge.workspace.google.com/admin/gmail/advanced/set-up-rules-for-advanced-email-content-filtering?visit_id=639201296638081551-3968311063&rd=1>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BGWA%206e3c8920%5D%20Your%20organization's%20legal%20department%20requires%20that%20all%20outbo&exam=GWA&question=6e3c8920>)

</details>

## <a id="q-d5edb960"></a>Question 8 · ID d5edb960

*Domain: Managing security policies and access controls*

You are deploying phishing-resistant 2-Step Verification for your entire organization. Users in the finance department must only use security keys for authentication due to regulatory requirements. How should you configure this requirement in the Admin console?

- **A.** Navigate to Directory &gt; Organizational units &gt; Finance, edit the security settings, and check the box for 'Require hardware security key for sign-in'.
- **B.** Navigate to Security &gt; Authentication &gt; Advanced Protection Program, select the finance organizational unit, and enable automatic enrollment for all users.
- **C.** Navigate to Security &gt; Access and data control &gt; Context-Aware Access, create an access level requiring security key authentication, and apply it to the finance organizational unit.
- **D.** Navigate to Security &gt; Authentication &gt; 2-Step Verification, select the finance organizational unit, set Enforcement to On, and under Methods select 'Only security key'.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Incorrect. Security key requirements are not configured in the organizational unit directory settings. The proper configuration is in Security &gt; Authentication &gt; 2-Step Verification where you can specify allowed methods and enforcement per organizational unit. Reference: <https://knowledge.workspace.google.com/admin/security/protect-your-business-with-2-step-verification?visit_id=639201296593672782-3723189921&rd=1>
- **B.** Incorrect. The Advanced Protection Program requires users to self-enroll and cannot be automatically enforced by administrators. Additionally, APP enrollment is organization-wide enablement, not automatic user enrollment. Security key enforcement is configured separately in 2-Step Verification settings. Reference: <https://knowledge.workspace.google.com/admin/security/protect-your-business-with-2-step-verification?visit_id=639201296593672782-3723189921&rd=1>
- **C.** Incorrect. Context-aware access controls where and how users can access services based on conditions like location and device, but it does not enforce the specific 2SV method used for authentication. Security key-only authentication is configured in 2-Step Verification settings. Reference: <https://knowledge.workspace.google.com/admin/security/protect-your-business-with-2-step-verification?visit_id=639201296593672782-3723189921&rd=1>
- **D.** Correct. To enforce security key-only authentication for a specific organizational unit, administrators configure 2-Step Verification settings at the OU level, enable enforcement, and restrict the allowed methods to 'Only security key'. This ensures phishing-resistant authentication is required. Reference: <https://knowledge.workspace.google.com/admin/security/protect-your-business-with-2-step-verification?visit_id=639201296593672782-3723189921&rd=1>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BGWA%20d5edb960%5D%20You%20are%20deploying%20phishing-resistant%202-Step%20Verification%20for&exam=GWA&question=d5edb960>)

</details>

## <a id="q-781a2b3c"></a>Question 9 · ID 781a2b3c

*Domain: Managing browsers and endpoints*

An employee has left your organization and you need to offboard their company-owned mobile device. The device contains both corporate applications and sensitive company data. You want to ensure all data is removed and the device can be reassigned to a new employee. What should you do?

- **A.** Block the device in the endpoints list and delete it from the company-owned inventory to prevent future use.
- **B.** Suspend the former employee's account and wait 30 days for automatic device data deletion.
- **C.** Perform an account wipe to remove the work account, then manually reset the device before reassigning it.
- **D.** Perform a device wipe from the Admin console to restore the device to factory settings and remove all corporate and personal data.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Incorrect. Blocking and deleting a device from inventory controls access records but does not remove data from the physical device. Corporate data would still exist on the device until it is wiped, posing a security risk if the device is lost or improperly disposed of. Reference: <https://cloud.google.com/endpoint-verification/docs/delete-device>
- **B.** Incorrect. Suspending a user account prevents sign-in but does not automatically delete data from devices. Corporate data remains on the device until an explicit wipe action is performed. For proper offboarding, you should actively wipe the device to ensure immediate data removal. Reference: <https://knowledge.workspace.google.com/admin/devices/wipe-corporate-data-from-a-device?visit_id=639201296599457941-1015322131&rd=1>
- **C.** Incorrect. While an account wipe removes corporate data associated with the work account, it leaves other data on the device. For a complete offboarding of a company-owned device, performing a device wipe is more efficient and ensures thorough data removal in a single action. Reference: <https://knowledge.workspace.google.com/admin/devices/wipe-corporate-data-from-a-device?visit_id=639201296599457941-1015322131&rd=1>
- **D.** Correct. For company-owned devices being offboarded, a device wipe performs a factory reset and removes all data from the device, preparing it for reassignment to a new employee. This is the appropriate action when the device is corporate property and will be reused. Reference: <https://knowledge.workspace.google.com/admin/devices/wipe-corporate-data-from-a-device?visit_id=639201296599457941-1015322131&rd=1>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BGWA%20781a2b3c%5D%20An%20employee%20has%20left%20your%20organization%20and%20you%20need%20to%20offbo&exam=GWA&question=781a2b3c>)

</details>

## <a id="q-017b8ef6"></a>Question 10 · ID 017b8ef6

*Domain: Managing data governance and compliance*

Your organization uses Drive labels to classify files as 'Public', 'Internal', 'Confidential', and 'Restricted'. A user reports that they applied the 'Restricted' label to a file but can still share it externally. You need to investigate and resolve this issue. What is the most likely cause and solution?

- **A.** DLP rules have not been configured to enforce sharing restrictions based on the 'Restricted' label. Create a DLP rule that blocks external sharing when the 'Restricted' label is applied.
- **B.** The file was created before the label was configured. Labels only apply restrictions to files created after label configuration.
- **C.** The 'Restricted' label was not created as a badged label. Convert it to a badged label in the Label Manager to automatically enforce sharing restrictions.
- **D.** The user's organizational unit has external sharing enabled, which overrides label-based restrictions. Disable external sharing at the OU level to enforce the restriction.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct. Drive labels alone do not enforce sharing restrictions; they only classify files. To restrict sharing based on labels, you must configure DLP rules that reference the label as a condition and define appropriate actions such as blocking external sharing. Without a corresponding DLP rule, users can still share labeled files. Reference: <https://knowledge.workspace.google.com/?visit_id=639201296972247343-2931427997&rd=1>
- **B.** Incorrect. Drive labels can be applied to both new and existing files, and DLP rules evaluate files based on their current label status, not when the file was created. The issue is the lack of a DLP rule to enforce sharing restrictions based on the label. Reference: <https://support.google.com/a/answer/9655387>
- **C.** Incorrect. While badged labels are visually prominent and can be required for certain actions, the label type (badged vs. standard) does not automatically enforce sharing restrictions. DLP rules must be configured separately to block sharing based on label values. Reference: <https://knowledge.workspace.google.com/?visit_id=639201296972247343-2931427997&rd=1>
- **D.** Incorrect. While OU-level sharing settings affect external sharing capabilities, completely disabling external sharing for an OU is not the targeted solution. DLP rules allow you to selectively block sharing based on specific label conditions without completely disabling external sharing for all files.

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BGWA%20017b8ef6%5D%20Your%20organization%20uses%20Drive%20labels%20to%20classify%20files%20as%20'Pu&exam=GWA&question=017b8ef6>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Google. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← GCP exams](../README.md) · [All exams](../../README.md)
