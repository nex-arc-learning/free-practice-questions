[← Microsoft exams](../README.md) · [All exams](../../README.md)

# Microsoft SC-300: Identity &amp; Access Administrator — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [20 more free questions and the full practice exam](<https://nex-arc-learning.com/microsoft/sc-300>)

## <a id="q-d0a9cc28"></a>Question 1 · ID d0a9cc28

*Domain: Plan and automate identity governance*

You have a Microsoft 365 E5 subscription. In Microsoft Secure Score, the identity recommended action Enable policy to block legacy authentication is To address. A line-of-business app still requires legacy authentication. Management decides not to block legacy authentication and not to deploy a compensating control. You need to record this decision so that it remains visible in history and can be reversed later. Which status should you set?

- **A.** Change it to Planned
- **B.** Leave it as To address
- **C.** Mark it third-party resolved
- **D.** Change it to Risk accepted

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Incorrect. Planned means there are concrete plans in place to complete the recommended action, but management decided not to implement it. Reference: <https://learn.microsoft.com/en-us/defender-xdr/microsoft-secure-score-improvement-actions>
- **B.** Incorrect. To address means you recognize that the recommended action is necessary and plan to address it at some point in the future, which contradicts the decision not to implement it. Reference: <https://learn.microsoft.com/en-us/defender-xdr/microsoft-secure-score-improvement-actions>
- **C.** Incorrect. Resolved through third party is for an action already addressed by a third-party application or software and awards the action's points; no compensating product exists here, and Microsoft has no visibility into the completeness of an action marked this way. References: <https://learn.microsoft.com/en-us/defender-xdr/microsoft-secure-score-improvement-actions> and <https://learn.microsoft.com/en-us/entra/identity/monitoring-health/concept-identity-secure-score>
- **D.** Correct. When a recommendation doesn't work for your environment, you can accept the risk and not enact the recommended action; this status gives no points, and you can view the action in history or undo it at any time. References: <https://learn.microsoft.com/en-us/defender-xdr/microsoft-secure-score-improvement-actions> and <https://learn.microsoft.com/en-us/defender-xdr/microsoft-secure-score>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSC-300%20d0a9cc28%5D%20You%20have%20a%20Microsoft%20365%20E5%20subscription.%20In%20Microsoft%20Secur&exam=SC-300&question=d0a9cc28>)

</details>

## <a id="q-57911738"></a>Question 2 · ID 57911738

*Domain: Implement authentication and access management*

You have a Microsoft Entra tenant that uses SAML single sign-on for an app named App3. App3 also lets users sign in directly with a local username and password, and App3 does not support automatic provisioning. You disabled a former employee named User6 and revoked the sessions of User6, but User6 can still sign in directly to App3. You need to block this access path. What should you do?

- **A.** Require MFA for all App3 sign-ins
- **B.** Delete User6 in Entra ID
- **C.** Disable User6's devices
- **D.** Disable User6's account in App3

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** A direct sign-in to App3 with local credentials doesn't use a Microsoft Entra token, so Microsoft Entra policies aren't evaluated for that path. Reference: <https://learn.microsoft.com/en-us/entra/identity/users/users-revoke-access>
- **B.** Microsoft Entra changes reach an app's accounts through the provisioning service, which App3 doesn't support, so App3's local account stays usable. Reference: <https://learn.microsoft.com/en-us/entra/identity/app-provisioning/how-provisioning-works>
- **C.** Disabling devices is a separate Microsoft Entra step and doesn't change the local credentials that App3 accepts for direct sign-in. Reference: <https://learn.microsoft.com/en-us/entra/identity/users/users-revoke-access>
- **D.** Disabling or deprovisioning the account in the app itself is required here. Deprovisioning is effective for apps that let users sign in directly without a Microsoft Entra token, and apps that don't support automatic provisioning need a manual deprovisioning process. References: <https://learn.microsoft.com/en-us/entra/identity/users/users-revoke-access> and <https://learn.microsoft.com/en-us/entra/identity/app-provisioning/user-provisioning>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSC-300%2057911738%5D%20You%20have%20a%20Microsoft%20Entra%20tenant%20that%20uses%20SAML%20single%20sign&exam=SC-300&question=57911738>)

</details>

## <a id="q-1857370c"></a>Question 3 · ID 1857370c

*Domain: Implement and manage user identities*

You have a Microsoft Entra tenant and an AD DS domain named contoso.com. You configure Microsoft Entra Cloud Sync to provision groups only from Microsoft Entra ID to contoso.com, and you enable group membership provisioning to on-premises users. A cloud security group named Group1 contains User1, a user synchronized from contoso.com with a matching onPremisesObjectIdentifier, and User2, a cloud-only user with no AD DS account. You need to identify the membership of Group1 in contoso.com after provisioning. What will Group1 contain?

- **A.** User1 and a new User2 account
- **B.** User1 and User2 as members
- **C.** No members at all
- **D.** Only User1 as a member

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Incorrect. Cloud Sync creates AD accounts for in-scope cloud members only when the configuration also provisions users. A groups-only configuration doesn't create User2 in AD DS. References: <https://learn.microsoft.com/en-us/entra/identity/hybrid/cloud-sync/how-provisioning-to-active-directory-works> and <https://learn.microsoft.com/en-us/entra/identity/hybrid/cloud-sync/concept-deployment-options-provision-to-active-directory>
- **B.** Incorrect. Group membership written to AD DS includes only members that have an AD DS account, and a cloud-managed user with no AD DS account is skipped. References: <https://learn.microsoft.com/en-us/entra/identity/hybrid/cloud-sync/how-to-prerequisites-provision-entra-to-active-directory> and <https://learn.microsoft.com/en-us/entra/identity/hybrid/cloud-sync/concept-deployment-options-provision-to-active-directory>
- **C.** Incorrect. With membership provisioning to on-premises users turned on, a groups-only configuration provisions the group and includes member references for the on-premises members. Reference: <https://learn.microsoft.com/en-us/entra/identity/hybrid/cloud-sync/how-provisioning-to-active-directory-works>
- **D.** Correct. In a groups-only configuration, a member reference is written only when the member has an AD DS account. The synchronized User1 is referenced, and a cloud-managed user that has no AD DS account, such as User2, is skipped. References: <https://learn.microsoft.com/en-us/entra/identity/hybrid/cloud-sync/how-provisioning-to-active-directory-works> and <https://learn.microsoft.com/en-us/entra/identity/hybrid/cloud-sync/how-to-prerequisites-provision-entra-to-active-directory>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSC-300%201857370c%5D%20You%20have%20a%20Microsoft%20Entra%20tenant%20and%20an%20AD%20DS%20domain%20named%20&exam=SC-300&question=1857370c>)

</details>

## <a id="q-9f8f763b"></a>Question 4 · ID 9f8f763b

*Domain: Plan and implement workload identities*

You have a Microsoft Entra tenant. You are signed in to Microsoft Graph PowerShell as a Cloud Application Administrator. App5 requires the Microsoft Graph User.Read.All and Group.Read.All delegated permissions. You need to grant consent for these permissions on behalf of every user in the organization by using a script, without showing an admin consent prompt. Which approach should you use?

- **A.** New-MgOauth2PermissionGrant with ConsentType AllPrincipals
- **B.** New-MgServicePrincipalAppRoleAssignment to Graph
- **C.** New-MgOauth2PermissionGrant with ConsentType Principal
- **D.** Update-MgPolicyAuthorizationPolicy for default users

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct. Delegated permissions are granted as an oAuth2PermissionGrant. A ConsentType of AllPrincipals grants consent on behalf of all users in the tenant, and you can sign in as at least a Cloud Application Administrator to create it. Programmatic grants take effect immediately without review. References: <https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/grant-admin-consent> and <https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/manage-application-permissions>
- **B.** Incorrect. App role assignments grant application permissions, not delegated permissions. Granting Microsoft Graph app roles also requires at least the Privileged Role Administrator role. References: <https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/grant-admin-consent> and <https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/manage-application-permissions>
- **C.** Incorrect. ConsentType Principal records consent on behalf of one specific user, not the whole organization. References: <https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/grant-consent-single-user> and <https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/grant-admin-consent>
- **D.** Incorrect. Updating the authorization policy changes the user consent settings, which affect only future consent operations. It doesn't grant consent for App5. Reference: <https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/configure-user-consent>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSC-300%209f8f763b%5D%20You%20have%20a%20Microsoft%20Entra%20tenant.%20You%20are%20signed%20in%20to%20Micr&exam=SC-300&question=9f8f763b>)

</details>

## <a id="q-fcdf4f03"></a>Question 5 · ID fcdf4f03

*Domain: Plan and automate identity governance*

You have a Microsoft Entra tenant that uses entitlement management. A catalog named Catalog1 has Enabled for external users set to No. Catalog1 contains an access package named Package1. Package1 has one policy, and it's configured for users not in your directory from Fabrikam, a configured connected organization. User1 is a Fabrikam user who has never been invited to your tenant. How can User1 receive an assignment to Package1?

- **A.** Only by an administrator's direct assignment
- **B.** By a request or an administrator's direct assignment
- **C.** Only by requesting it in My Access
- **D.** Neither, while Enabled for external users is No

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct. Enabled for external users controls whether external users can request access packages through self-service, and it isn't required for administrators to directly assign external users, which the package policy controls. A direct assignment can invite an external user who is in the scope of a policy for users not in your directory, such as a configured connected organization. References: <https://learn.microsoft.com/en-us/entra/id-governance/entitlement-management-catalog-create> and <https://learn.microsoft.com/en-us/entra/id-governance/entitlement-management-access-package-request-policy>
- **B.** Incorrect. External requests require both the catalog setting Enabled for external users set to Yes and a package policy for identities not in your directory. The policy exists, but the catalog setting is No, so the request path is closed. Reference: <https://learn.microsoft.com/en-us/entra/id-governance/entitlement-management-external-users>
- **C.** Incorrect. For users from connected organizations to request access packages in a catalog, Enabled for external users must be set to Yes, and the package also needs a policy for users not in your directory. Catalog1 is set to No, so User1 can't self-request. Reference: <https://learn.microsoft.com/en-us/entra/id-governance/entitlement-management-delegate>
- **D.** Incorrect. The catalog setting governs self-service requests only and isn't required for an administrator to directly assign an external user. Package1's policy covers Fabrikam, so an administrator can still assign User1. Reference: <https://learn.microsoft.com/en-us/entra/id-governance/entitlement-management-catalog-create>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSC-300%20fcdf4f03%5D%20You%20have%20a%20Microsoft%20Entra%20tenant%20that%20uses%20entitlement%20mana&exam=SC-300&question=fcdf4f03>)

</details>

## <a id="q-ecad64ff"></a>Question 6 · ID ecad64ff

*Domain: Implement authentication and access management*

You have a Microsoft Entra tenant. A Conditional Access policy named CAP4 includes Group1, excludes Group2, targets App4, and requires MFA. Group2 contains service desk staff who must remain excluded from CAP4 because they use a separate verification process. User4 is a member of both groups and must stay in Group2. User4 isn't prompted for MFA when accessing App4. You need to ensure that User4 must complete MFA to access App4. What should you do?

- **A.** Create a separate policy for User4
- **B.** Give Group1 priority over Group2 in CAP4
- **C.** Add User4 to CAP4 as an included user
- **D.** Use All users as the CAP4 include

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct. The exclusion of Group2 overrides any inclusion in CAP4, but it affects only CAP4. A separate policy that includes User4, targets App4, and requires MFA applies independently, because all applicable policies must be satisfied. References: <https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-conditional-access-users-groups> and <https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-conditional-access-policies>
- **B.** Incorrect. A policy doesn't rank its include and exclude entries. The exclude action overrides the include action in a policy. Reference: <https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-conditional-access-users-groups>
- **C.** Incorrect. When a policy both includes and excludes a user, the user is excluded. User4 remains a member of Group2, so the exclusion still removes User4 from CAP4. Reference: <https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-conditional-access-users-groups>
- **D.** Incorrect. All users includes every user in the directory, including B2B guests, but the Group2 exclusion still overrides it. Microsoft also advises paying special attention to assignments that affect complete sets, such as all users. References: <https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-conditional-access-users-groups> and <https://learn.microsoft.com/en-us/entra/identity/conditional-access/troubleshoot-conditional-access>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSC-300%20ecad64ff%5D%20You%20have%20a%20Microsoft%20Entra%20tenant.%20A%20Conditional%20Access%20poli&exam=SC-300&question=ecad64ff>)

</details>

## <a id="q-3f15535c"></a>Question 7 · ID 3f15535c

*Domain: Implement and manage user identities*

You have a Microsoft 365 E5 subscription and a Microsoft Entra tenant that uses group-based licensing. A user named Admin1 must assign product licenses to existing groups, turn individual services on or off in those assignments, and reprocess failed assignments. Admin1 must not be able to create groups or users. You need to grant Admin1 the required permissions. The solution must follow the principle of least privilege. Which role should you assign to Admin1?

- **A.** Billing Administrator
- **B.** Groups Administrator
- **C.** User Administrator
- **D.** License Administrator

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Billing Administrator makes purchases and manages subscriptions and support tickets; it is not one of the roles listed for assigning licenses to groups. References: <https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/permissions-reference> and <https://learn.microsoft.com/en-us/microsoft-365/admin/manage/manage-group-licenses>
- **B.** Groups Administrator can assign group licenses, but it can also create and manage all groups in the organization, which Admin1 must not be able to do. Reference: <https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/permissions-reference>
- **C.** User Administrator can assign licenses, but it can also create and manage users, which exceeds the required permissions. References: <https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/permissions-reference> and <https://learn.microsoft.com/en-us/microsoft-365/admin/manage/assign-licenses-to-users>
- **D.** License Administrator can read, add, remove, and update license assignments on users and on groups through group-based licensing, and can reprocess group license assignments, but cannot create or manage groups or users beyond the usage location. References: <https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/permissions-reference> and <https://learn.microsoft.com/en-us/microsoft-365/admin/manage/manage-group-licenses>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSC-300%203f15535c%5D%20You%20have%20a%20Microsoft%20365%20E5%20subscription%20and%20a%20Microsoft%20Ent&exam=SC-300&question=3f15535c>)

</details>

## <a id="q-7d083a3f"></a>Question 8 · ID 7d083a3f

*Domain: Implement authentication and access management*

You have a Microsoft Entra tenant that contains a B2B guest user named Guest1. Guest1 signs in by using an account from the Microsoft Entra tenant of a partner organization. The contract of Guest1 ended, and you already cleared Account enabled for Guest1 in your tenant. You need to ensure that the refresh tokens held by Guest1 are revoked, as required by your incident playbook. What should you do?

- **A.** Rely on CAE critical events in your tenant
- **B.** Ask the partner tenant admin to revoke Guest1's sessions
- **C.** Select Revoke sessions for Guest1 in your own tenant
- **D.** Reset Guest1's password from your tenant

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Continuous access evaluation doesn't support guest user accounts, so CAE in your tenant won't revoke Guest1's tokens. Reference: <https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-continuous-access-evaluation>
- **B.** Refresh tokens aren't revoked for B2B users in their resource tenant; they must be revoked in the home tenant. The partner organization's administrator must revoke Guest1's sessions there. References: <https://learn.microsoft.com/en-us/entra/identity-platform/refresh-tokens> and <https://learn.microsoft.com/en-us/graph/api/user-revokesigninsessions>
- **C.** The revokeSignInSessions action doesn't revoke sign-in sessions for external users, because external users sign in through their home tenant. Reference: <https://learn.microsoft.com/en-us/graph/api/user-revokesigninsessions>
- **D.** Guest1 signs in through the home tenant, and revocation of Guest1's refresh tokens must happen in that home tenant, not through an action in your tenant. References: <https://learn.microsoft.com/en-us/graph/api/user-revokesigninsessions> and <https://learn.microsoft.com/en-us/entra/identity-platform/refresh-tokens>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSC-300%207d083a3f%5D%20You%20have%20a%20Microsoft%20Entra%20tenant%20that%20contains%20a%20B2B%20guest%20&exam=SC-300&question=7d083a3f>)

</details>

## <a id="q-bc7135dd"></a>Question 9 · ID bc7135dd

*Domain: Plan and implement workload identities*

You have a Microsoft Entra tenant that contains an app registration named App1. App1 signs users in by using OpenID Connect and requests the openid, profile and email scopes. For User1, sign-in succeeds and the ID token contains the sub and name claims but no email claim. The tokens of other users contain the claim. You need to identify the cause. What should you identify?

- **A.** No email address is associated with User1's account
- **B.** The email scope needs an application permission
- **C.** App1 has not enabled the ID token setting
- **D.** User1's authentication did not complete

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct. The email claim is included only if an email address is associated with the user account, which isn't always the case, so the app must handle a token with no email claim. The issued ID token itself is proof that User1 authenticated. References: <https://learn.microsoft.com/en-us/entra/identity-platform/scopes-oidc> and <https://learn.microsoft.com/en-us/entra/identity-platform/id-tokens>
- **B.** Incorrect. email is an OpenID Connect scope that can be used with openid and other scopes; application permissions are for daemon services, not signed-in users. Reference: <https://learn.microsoft.com/en-us/entra/identity-platform/scopes-oidc>
- **C.** Incorrect. The ID token implicit grant setting is what lets /authorize return ID tokens in the implicit or hybrid flow, and App1 already receives ID tokens, so that setting isn't the issue. Reference: <https://learn.microsoft.com/en-us/entra/identity-platform/v2-oauth2-auth-code-flow>
- **D.** Incorrect. An ID token serves as proof of authentication, so receiving one with sub and name shows that sign-in succeeded. Reference: <https://learn.microsoft.com/en-us/entra/identity-platform/id-tokens>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSC-300%20bc7135dd%5D%20You%20have%20a%20Microsoft%20Entra%20tenant%20that%20contains%20an%20app%20regis&exam=SC-300&question=bc7135dd>)

</details>

## <a id="q-b94b146f"></a>Question 10 · ID b94b146f

*Domain: Implement and manage user identities*

You have a Microsoft Entra tenant. You are building a nightly automation that runs as a daemon app without a signed-in user. The app must find administrative units that were deleted during the previous 24 hours and restore each unit that appears on an approved list. The solution must follow the principle of least privilege. Which Microsoft Graph application permission should you grant?

- **A.** AdministrativeUnit.ReadWrite.All
- **B.** RoleManagement.Read.Directory
- **C.** AdministrativeUnit.Read.All
- **D.** User.DeleteRestore.All

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** The restore operation lists AdministrativeUnit.ReadWrite.All as the least-privileged application permission for administrative units, and the administrativeUnit resource supports listing and restoring recently deleted units. References: <https://learn.microsoft.com/en-us/graph/api/directory-deleteditems-restore?view=graph-rest-1.0> and <https://learn.microsoft.com/en-us/graph/api/resources/administrativeunit?view=graph-rest-1.0>
- **B.** The restore operation doesn't list RoleManagement.Read.Directory for administrative units; it lists AdministrativeUnit.ReadWrite.All. Reference: <https://learn.microsoft.com/en-us/graph/api/directory-deleteditems-restore?view=graph-rest-1.0>
- **C.** A read permission can't restore objects; the restore operation requires AdministrativeUnit.ReadWrite.All for administrative units. Reference: <https://learn.microsoft.com/en-us/graph/api/directory-deleteditems-restore?view=graph-rest-1.0>
- **D.** User.DeleteRestore.All is the permission for deleting and restoring users, not administrative units. Reference: <https://learn.microsoft.com/en-us/graph/api/directory-deleteditems-delete?view=graph-rest-1.0>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSC-300%20b94b146f%5D%20You%20have%20a%20Microsoft%20Entra%20tenant.%20You%20are%20building%20a%20nightl&exam=SC-300&question=b94b146f>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Microsoft. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← Microsoft exams](../README.md) · [All exams](../../README.md)
