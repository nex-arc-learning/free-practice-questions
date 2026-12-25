[← GitHub exams](../README.md) · [All exams](../../README.md)

# GitHub GH-500: GitHub Advanced Security — Free Practice Questions

10 sample questions from our full practice exam, with answers and explanations. [20 more free questions and the full practice exam](<https://nex-arc-learning.com/github/gh-500>)

## <a id="q-13ea3a3a"></a>Question 1

*Domain: Describe GitHub Security suites, features, and ecosystem*

CodeQL reported an alert in a pull request on March 28. The developer fixed the alert on April 9, and the pull request was merged into the protected default branch on May 2. In June, you open the CodeQL tab of the report on code scanning in pull requests and want this alert to be included. Which month should you select in the date picker?

- **A.** June, because the report shows the state of this month
- **B.** March, because the alert was created in this month
- **C.** April, because the alert was fixed in this month
- **D.** May, because the pull request was merged in this month

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** The date picker does not select alerts by the day on which you view the report. It uses the date on which the alert was created. Reference: <https://docs.github.com/en/code-security/how-tos/view-and-interpret-data/analyze-organization-data/viewing-metrics-for-pull-request-alerts>
- **B.** The date picker of this report filters the data by the date on which the pull request alerts were created. The alert was created on March 28. Reference: <https://docs.github.com/en/code-security/how-tos/view-and-interpret-data/analyze-organization-data/viewing-metrics-for-pull-request-alerts>
- **C.** The date of the fix does not decide which alerts the report includes. The date picker uses the date of creation, which is in March. Reference: <https://docs.github.com/en/code-security/how-tos/view-and-interpret-data/analyze-organization-data/viewing-metrics-for-pull-request-alerts>
- **D.** The merge matters for whether the alert is tracked in the report. The date picker, however, filters by the date on which the alert was created. Reference: <https://docs.github.com/en/code-security/how-tos/view-and-interpret-data/analyze-organization-data/viewing-metrics-for-pull-request-alerts>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BGH-500%2013ea3a3a%5D%20CodeQL%20reported%20an%20alert%20in%20a%20pull%20request%20on%20March%2028.%20The%20&exam=GH-500&question=13ea3a3a>)

</details>

## <a id="q-0d34fd2f"></a>Question 2

*Domain: Describe GitHub Security suites, features, and ecosystem*

You have a repository with a ruleset for the main branch that requires CodeQL code scanning results with a High or higher threshold for security alerts. A pull request has the required approval, and its unit tests have passed. The CodeQL analysis of the latest commit is still running and has not reported an alert so far. The author has no bypass permission and wants to merge at once. What applies to the pull request?

- **A.** It can be merged at once, because the approval and the unit tests satisfy the ruleset.
- **B.** It stays blocked while the analysis is running, even though no alert has been reported.
- **C.** It can be merged at once, because no alert at or above the threshold has been reported yet.
- **D.** It stays blocked until a security manager confirms that the analysis found no alert.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Approval and tests are separate requirements. The rule for code scanning results adds its own condition, and the required CodeQL analysis has not finished. Reference: <https://docs.github.com/en/code-security/concepts/code-scanning/merge-protection>
- **B.** The rule holds a pull request back as long as the analysis of a required tool is in progress. An unfinished scan does not count as a clean one. Reference: <https://docs.github.com/en/code-security/concepts/code-scanning/merge-protection>
- **C.** The threshold is only one of the conditions. The rule also blocks while the analysis of the required tool is in progress, so the lack of alerts is not sufficient yet. Reference: <https://docs.github.com/en/code-security/concepts/code-scanning/merge-protection>
- **D.** The rule does not ask for a confirmation by a person. It waits for the analysis of the required tool and then evaluates the reported alerts. Reference: <https://docs.github.com/en/code-security/concepts/code-scanning/merge-protection>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BGH-500%200d34fd2f%5D%20You%20have%20a%20repository%20with%20a%20ruleset%20for%20the%20main%20branch%20tha&exam=GH-500&question=0d34fd2f>)

</details>

## <a id="q-04fd4d2b"></a>Question 3

*Domain: Describe GitHub Security suites, features, and ecosystem*

A Dependabot alert concerns a framework whose patched version requires extensive changes. The upgrade is planned for the next quarter with a named owner, and the security lead has approved the date. Until then, the team wants the open list to contain only alerts that nobody has assessed yet. The record must show the true reason. Your role allows you to dismiss alerts directly. What should you do with the alert?

- **A.** Dismiss it with a fitting reason and a comment that names the planned upgrade.
- **B.** Dismiss it as inaccurate and enter the planned upgrade in the project board.
- **C.** Keep it open and assign it to the owner of the planned upgrade as a reminder.
- **D.** Keep it open and turn off Dependabot alerts until the planned upgrade is done.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Scheduled extensive work on an upgrade is a documented case for dismissing a Dependabot alert. The comment goes to the timeline and shows the plan, and the alert can be reopened later. Reference: <https://docs.github.com/en/code-security/how-tos/manage-security-alerts/manage-dependabot-alerts/view-dependabot-alerts>
- **B.** The alert is right about the vulnerable version, so this reason would be false. The record has to show the true reason. Reference: <https://docs.github.com/en/code-security/how-tos/manage-security-alerts/manage-dependabot-alerts/view-dependabot-alerts>
- **C.** An assignment makes the responsibility clear, but the alert stays in the open list. That list should contain only alerts without an assessment. Reference: <https://docs.github.com/en/code-security/concepts/supply-chain-security/dependabot-alerts>
- **D.** This would also stop alerts for other vulnerable packages in the repository. New alerts that need an assessment would no longer appear. Reference: <https://docs.github.com/en/code-security/concepts/supply-chain-security/dependabot-alerts>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BGH-500%2004fd4d2b%5D%20A%20Dependabot%20alert%20concerns%20a%20framework%20whose%20patched%20versio&exam=GH-500&question=04fd4d2b>)

</details>

## <a id="q-e30ca2aa"></a>Question 4

*Domain: Configure and use Secret Protection (formerly secret scanning)*

A published custom pattern of an organization is included in push protection. A script should end this through the REST API, while secret scanning keeps creating alerts for the pattern. The script sends push\_protection\_setting: not-set for the pattern in custom\_pattern\_settings. All other required fields and versions are correct, but the request is rejected. How should you change the request?

- **A.** Send the pattern in provider\_pattern\_settings instead.
- **B.** Send enabled as the value for the custom pattern.
- **C.** Send disabled as the value for the custom pattern.
- **D.** Send not-set without the custom\_pattern\_version field.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** The value not-set exists there, but the list is for provider patterns. The pattern in question is a custom pattern of the organization. Reference: <https://docs.github.com/en/rest/secret-scanning/push-protection>
- **B.** The API accepts this value, but it includes the pattern in push protection. The script is meant to end the block. Reference: <https://docs.github.com/en/rest/secret-scanning/push-protection>
- **C.** For custom patterns, the field accepts only disabled and enabled. The value disabled ends the block and leaves the pattern itself published for alerts. Reference: <https://docs.github.com/en/rest/secret-scanning/push-protection>
- **D.** The version is a required field for each custom pattern, so the request would lack something else. The value not-set also stays invalid for custom patterns. Reference: <https://docs.github.com/en/rest/secret-scanning/push-protection>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BGH-500%20e30ca2aa%5D%20A%20published%20custom%20pattern%20of%20an%20organization%20is%20included%20in&exam=GH-500&question=e30ca2aa>)

</details>

## <a id="q-f806562c"></a>Question 5

*Domain: Configure and use Secret Protection (formerly secret scanning)*

A secret scanning alert for a provider pattern is no longer in the alert list of a repository, neither among the open nor among the closed alerts. The repository and its settings are unchanged, and the filters of the list are cleared. The team did not resolve the alert. As an organization owner, you want to find out why the alert has disappeared. Which audit log event should you look for?

- **A.** secret\_scanning\_alert.resolve, and read its field resolution
- **B.** repository\_secret\_scanning\_custom\_pattern.delete, and read its actor
- **C.** secret\_scanning\_alert.unassign, and read its field number
- **D.** secret\_scanning\_alert.delete, and read its field reason

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** This event belongs to alerts that were closed. A closed alert is still in the list of closed alerts, where this one is missing. Reference: <https://docs.github.com/en/organizations/keeping-your-organization-secure/managing-security-settings-for-your-organization/audit-log-events-for-your-organization>
- **B.** This event records that a custom pattern was removed from a repository. The missing alert came from a provider pattern, and the settings are unchanged. Reference: <https://docs.github.com/en/organizations/keeping-your-organization-secure/managing-security-settings-for-your-organization/audit-log-events-for-your-organization>
- **C.** This event records that a user was removed as the assignee of an alert. Without an assignee, the alert would still be in the list. Reference: <https://docs.github.com/en/organizations/keeping-your-organization-secure/managing-security-settings-for-your-organization/audit-log-events-for-your-organization>
- **D.** GitHub records this event when it deletes a secret scanning alert, and the field reason explains the deletion. The alert came from a provider pattern, so the exception for custom patterns does not apply. Reference: <https://docs.github.com/en/organizations/keeping-your-organization-secure/managing-security-settings-for-your-organization/audit-log-events-for-your-organization>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BGH-500%20f806562c%5D%20A%20secret%20scanning%20alert%20for%20a%20provider%20pattern%20is%20no%20longer%20&exam=GH-500&question=f806562c>)

</details>

## <a id="q-b05476e3"></a>Question 6

*Domain: Configure and use Secret Protection (formerly secret scanning)*

A security configuration is applied to the repositories of your organization, with push protection enabled and bypass privileges limited to specific actors. A GitHub App owned by the organization imports old repositories, and its pushes must not trigger push protection. The people who maintain the app must stay covered by push protection. You find that the reviewers list in the REST API accepts reviewer\_type: TEAM or ROLE. What should you do?

- **A.** List the maintainers' team in the configuration by REST API, and set mode: EXEMPT.
- **B.** Select the app in the configuration's bypass list on GitHub, and mark it Exempt.
- **C.** Select the app in the configuration's bypass list on GitHub, and leave it as a bypasser.
- **D.** Grant the app permission to review bypass requests, and let it approve its own requests.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** This exempts the people in the team, who must stay covered. Their membership does not name the app as the exempt actor. Reference: <https://docs.github.com/en/rest/code-security/configurations>
- **B.** Apps can be exempted in the settings of a security configuration, although the reviewers list of the REST API offers only teams and roles. The exemption covers the app and leaves its maintainers under push protection. Reference: <https://docs.github.com/en/code-security/how-tos/secure-your-secrets/manage-bypass-requests/enable-delegated-bypass>
- **C.** Bypass privileges let an actor get past a block that has occurred. The pushes of the app would still trigger push protection, which the scenario rules out. Reference: <https://docs.github.com/en/code-security/concepts/secret-security/push-protection>
- **D.** An app can review bypass requests, but a request arises only after push protection has blocked a commit. The pushes of the app must not trigger it at all. Reference: <https://docs.github.com/en/code-security/concepts/secret-security/bypass-requests>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BGH-500%20b05476e3%5D%20A%20security%20configuration%20is%20applied%20to%20the%20repositories%20of%20y&exam=GH-500&question=b05476e3>)

</details>

## <a id="q-a055b1ef"></a>Question 7

*Domain: Configure and use supply chain security (formerly Dependabot/Dependency Review)*

In a public repository on GitHub.com, a workflow builds a binary and then writes an SPDX SBOM of that binary to a file. The attest action runs with only the subject-path input and creates a build provenance attestation. The job has the permissions it needs. Customers also ask for a signed statement that links the SBOM to the binary. You add a second attest step with the same subject-path. Which input must this step also contain?

- **A.** subject-name, set to the file name of the SPDX file
- **B.** subject-digest, set to the SHA256 digest of the SPDX file
- **C.** sbom-path, set to the path of the generated SPDX file
- **D.** push-to-registry, set to true for the SPDX file

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** The subject name identifies the attested artifact, for example a container image. It does not hand the content of the SBOM to the action, so no link between SBOM and binary is created. Reference: <https://docs.github.com/en/actions/how-tos/secure-your-work/use-artifact-attestations/use-artifact-attestations>
- **B.** The subject digest identifies the artifact that is attested, not the SBOM that describes it. The binary is already identified by subject-path, and the step still lacks the SBOM. Reference: <https://docs.github.com/en/actions/how-tos/secure-your-work/use-artifact-attestations/use-artifact-attestations>
- **C.** The sbom-path input turns the step into an SBOM attestation. The action then links the SBOM file at that path to the binary that subject-path names. Reference: <https://docs.github.com/en/actions/how-tos/secure-your-work/use-artifact-attestations/use-artifact-attestations>
- **D.** This input appears in the documented steps for container images, where the attestation is pushed to the registry. The scenario attests a binary, and the input does not name the SBOM. Reference: <https://docs.github.com/en/actions/how-tos/secure-your-work/use-artifact-attestations/use-artifact-attestations>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BGH-500%20a055b1ef%5D%20In%20a%20public%20repository%20on%20GitHub.com%2C%20a%20workflow%20builds%20a%20bi&exam=GH-500&question=a055b1ef>)

</details>

## <a id="q-d3c1f5fa"></a>Question 8

*Domain: Configure and use supply chain security (formerly Dependabot/Dependency Review)*

A Dependabot alert reports a vulnerability in the XML import function of a package. The installed version is in the affected range. Your team reviewed the code and confirmed that the application never calls this function. No upgrade is planned. You need to dismiss the alert through the REST API, and auditors want the recorded reason to show why the application is not affected. Which request body should you use?

- **A.** state=dismissed, dismissed\_reason=not\_used, and a comment with the review result
- **B.** state=dismissed, dismissed\_reason=inaccurate, and a comment with the review result
- **C.** state=dismissed, dismissed\_reason=fix\_started, and a comment with the version
- **D.** state=dismissed, dismissed\_reason=tolerable\_risk, and a comment with the version

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** The value not\_used stands for vulnerable code that is not actually used, which is what the review confirmed. The comment is kept with the alert and can serve as justification in an audit. Reference: <https://docs.github.com/en/rest/dependabot/alerts>
- **B.** The value inaccurate stands for an alert that is wrong. The installed version is in the affected range, so the alert itself is correct. Reference: <https://docs.github.com/en/code-security/reference/security-at-scale/overview-dashboard-filters>
- **C.** The value fix\_started records that a fix is already in progress. No upgrade is planned, so this entry would be false. Reference: <https://docs.github.com/en/code-security/reference/security-at-scale/overview-dashboard-filters>
- **D.** The value tolerable\_risk records that the project accepts a risk. The auditors want to see that the vulnerable function is not used. Reference: <https://docs.github.com/en/code-security/reference/security-at-scale/overview-dashboard-filters>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BGH-500%20d3c1f5fa%5D%20A%20Dependabot%20alert%20reports%20a%20vulnerability%20in%20the%20XML%20import&exam=GH-500&question=d3c1f5fa>)

</details>

## <a id="q-2a770975"></a>Question 9

*Domain: Security operations: best practices, prioritization, and remediation*

The Security team in your organization has three visible child teams, AppSec, Compliance and Incident Response. The people belong to the child teams and are not direct members of Security. All of them have read access to a repository in which you track a critical vulnerability in an issue. You need to notify all three teams with a single team mention. Team structure and membership must not change. What should you do?

- **A.** Mention a new team with all the people on the issue.
- **B.** Mention Security after adding the people to it directly.
- **C.** Mention the Security team in a comment on the issue.
- **D.** Mention the AppSec team in a comment on the issue.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** A mention of a new team could reach the people, but it has to be created and filled first. The scenario requires that structure and membership stay as they are. Reference: <https://docs.github.com/en/enterprise-cloud@latest/organizations/organizing-members-into-teams/about-teams>
- **B.** Direct membership is unnecessary, because members of child teams are notified when the parent team is mentioned. It would also change the membership of Security. Reference: <https://docs.github.com/en/enterprise-cloud@latest/organizations/organizing-members-into-teams/about-teams>
- **C.** When a parent team is mentioned, the members of its child teams are notified as well. One mention of Security therefore covers AppSec, Compliance and Incident Response without a change to the teams. Reference: <https://docs.github.com/en/enterprise-cloud@latest/organizations/organizing-members-into-teams/about-teams>
- **D.** A mention of a child team at the bottom of the hierarchy notifies only that team. Compliance and Incident Response would not be notified. Reference: <https://docs.github.com/en/enterprise-cloud@latest/organizations/organizing-members-into-teams/about-teams>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BGH-500%202a770975%5D%20The%20Security%20team%20in%20your%20organization%20has%20three%20visible%20chi&exam=GH-500&question=2a770975>)

</details>

## <a id="q-bcc66ff9"></a>Question 10

*Domain: GitHub Security suites administration*

The owner of an organization sets a shorter maximum lifetime for personal access tokens (classic). A member's existing token, created with a lifetime of one year, is now rejected when it calls the API for the organization's private repositories. Colleagues with 30-day classic tokens still have access. The security team wants the one-year token to stop working everywhere, including in the member's personal repositories. What should you do about this token?

- **A.** Restrict classic tokens in the organization, because this setting revokes members' tokens.
- **B.** Deny the token as an owner, because the policy sends noncompliant tokens to a new approval.
- **C.** Ask the member to delete the token, because the policy only blocks it from the organization.
- **D.** Take no further action, because the policy revokes a noncompliant token at its next use.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** The restriction keeps classic tokens away from resources of the organization. It would also shut out the colleagues' tokens, and it does not reach the member's personal repositories. Reference: <https://docs.github.com/en/enterprise-cloud@latest/organizations/managing-programmatic-access-to-your-organization/setting-a-personal-access-token-policy-for-your-organization>
- **B.** Approval applies to fine-grained tokens, and the token in the scenario is a classic one. A lifetime policy blocks a noncompliant token from the organization and does not open an approval request. Reference: <https://docs.github.com/en/enterprise-cloud@latest/organizations/managing-programmatic-access-to-your-organization/setting-a-personal-access-token-policy-for-your-organization>
- **C.** A lifetime policy keeps noncompliant tokens of members away from the organization, but it does not revoke or disable them. The token can still work in the member's personal repositories until it is deleted or expires. Reference: <https://docs.github.com/en/enterprise-cloud@latest/organizations/managing-programmatic-access-to-your-organization/setting-a-personal-access-token-policy-for-your-organization>
- **D.** The rejected calls show that the token is blocked from the organization. The policy does not revoke or disable it, so it can still work in the member's personal repositories. Reference: <https://docs.github.com/en/enterprise-cloud@latest/organizations/managing-programmatic-access-to-your-organization/setting-a-personal-access-token-policy-for-your-organization>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BGH-500%20bcc66ff9%5D%20The%20owner%20of%20an%20organization%20sets%20a%20shorter%20maximum%20lifetime&exam=GH-500&question=bcc66ff9>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by GitHub. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← GitHub exams](../README.md) · [All exams](../../README.md)
