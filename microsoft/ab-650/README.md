[← Microsoft exams](../README.md) · [All exams](../../README.md)

# Microsoft AB-650: M365 &amp; AI Services Administrator Associate — Free Practice Questions

10 sample questions from our full practice exam, with answers and explanations. [20 more free questions and the full practice exam](<https://nex-arc-learning.com/microsoft/ab-650>)

## <a id="q-33042ee0"></a>Question 1

*Domain: Configure and manage Microsoft 365 tenants and workloads*

Guests from Tailspin Toys sign in to Contoso's shared sites with accounts from their own Microsoft Entra tenant. Contoso has company branding, but Tailspin Toys has none. When these guests are asked for their password, they see Microsoft's default look. Which change would show them a customized page at this point?

- **A.** Contoso adds a browser language version for the guests' language
- **B.** Contoso maps a group theme to a Microsoft 365 group with the guests
- **C.** Contoso adds the Tailspin Toys logo to its default sign-in experience
- **D.** Tailspin Toys configures company branding in its own tenant

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** A browser language version belongs to Contoso's company branding. The guests are shown the branding of their home tenant, which has none. Reference: <https://learn.microsoft.com/en-us/entra/fundamentals/how-to-customize-branding>
- **B.** A group theme appears in the Microsoft 365 navigation bar. It doesn't change the page on which the guests are asked for their password. Reference: <https://learn.microsoft.com/en-us/microsoft-365/admin/setup/customize-your-organization-theme>
- **C.** The guests see the branding of their home tenant when they sign in across tenants. Contoso's default sign-in experience isn't used in place of the missing branding. Reference: <https://learn.microsoft.com/en-us/entra/fundamentals/how-to-customize-branding>
- **D.** For cross-tenant sign-ins of B2B collaboration users, the home tenant's branding appears, even if none is configured there. Only branding in the Tailspin Toys tenant changes what these guests see. Reference: <https://learn.microsoft.com/en-us/entra/fundamentals/how-to-customize-branding>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAB-650%2033042ee0%5D%20Guests%20from%20Tailspin%20Toys%20sign%20in%20to%20Contoso's%20shared%20sites%20&exam=AB-650&question=33042ee0>)

</details>

## <a id="q-066f0f73"></a>Question 2

*Domain: Configure and manage Microsoft 365 tenants and workloads*

The marketing group has a custom Teams meeting policy with transcription turned off, and its regular meetings aren't transcribed. Webinars with about 300 attendees that the same users organize are still transcribed. These webinars should no longer be transcribed. None of the users has a directly assigned policy or a policy from another group. What should you do?

- **A.** Turn off transcription in the Global meeting policy of the tenant
- **B.** Assign the group a meeting policy with live captions turned off
- **C.** Assign the group an events policy with transcription turned off
- **D.** Assign the attendees a meeting policy with transcription turned off

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** The Global meeting policy covers meetings of users without another assignment. Transcription of webinars is set in an events policy. Reference: <https://learn.microsoft.com/en-us/microsoftteams/meeting-transcription-captions>
- **B.** Live captions are a separate setting and are not saved. Turning them off does not change whether webinars are transcribed. Reference: <https://learn.microsoft.com/en-us/microsoftteams/meeting-transcription-captions>
- **C.** Webinars are controlled by the events policy, which has a setting for transcription of events with up to 1,000 attendees. If it is off for the organizer, the webinar cannot be transcribed. Reference: <https://learn.microsoft.com/en-us/microsoftteams/meeting-transcription-captions>
- **D.** The attendees' meeting policy is not the place for webinar transcription. The events policy decides whether transcription can be enabled for events that the group organizes. Reference: <https://learn.microsoft.com/en-us/microsoftteams/meeting-transcription-captions>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAB-650%20066f0f73%5D%20The%20marketing%20group%20has%20a%20custom%20Teams%20meeting%20policy%20with%20t&exam=AB-650&question=066f0f73>)

</details>

## <a id="q-7b36f81d"></a>Question 3

*Domain: Govern and secure Microsoft 365 tenants and workloads*

Activation of Exchange Administrator in PIM requires ticket information. A user activated the role with a ticket number that does not exist in the service desk system. In the future, an activation must not take effect until someone has verified the ticket. What should you configure for the role?

- **A.** Require an authentication context, and keep the ticket information
- **B.** Require approval, and have the approvers verify the ticket number
- **C.** Require multifactor authentication, and keep the ticket information
- **D.** Require justification, and have users enter the ticket number there

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** An authentication context enforces Conditional Access requirements, such as a method or a compliant device. It does not make someone verify the ticket in the service desk system. Reference: <https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-how-to-change-default-settings>
- **B.** Requiring ticket information alone does not validate the number, because the field is for information only. With approval required, the activation waits for an approver, who can check the ticket in the service desk system before approving. Reference: <https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-how-to-change-default-settings>
- **C.** Multifactor authentication verifies the identity of the user. A user with a ticket number that does not exist could still activate the role. Reference: <https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-how-to-change-default-settings>
- **D.** A justification is text that the user enters when activating the role. Nobody has to verify the ticket before the activation takes effect. Reference: <https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-how-to-change-default-settings>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAB-650%207b36f81d%5D%20Activation%20of%20Exchange%20Administrator%20in%20PIM%20requires%20ticket%20&exam=AB-650&question=7b36f81d>)

</details>

## <a id="q-af50a86e"></a>Question 4

*Domain: Govern and secure Microsoft 365 tenants and workloads*

A user moved from the group New Hires to the group Field Staff and then received a Temporary Access Pass. The pass is valid and unused, but the user isn't asked for it at sign-in. The Temporary Access Pass method is enabled for New Hires. All members of Field Staff should be able to use passes. What should the administrator do?

- **A.** Create another pass with a longer lifetime for the user in Field Staff
- **B.** Include the group Field Staff in the registration campaign of the tenant
- **C.** Include the group Field Staff in the Temporary Access Pass method
- **D.** Set One-time use to False in the Temporary Access Pass method

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** The existing pass is valid and unused, so its lifetime isn't the cause. The user would still be out of scope. Reference: <https://learn.microsoft.com/en-us/entra/identity/authentication/howto-authentication-temporary-access-pass>
- **B.** A campaign prompts users to set up a passkey or Microsoft Authenticator. It doesn't put them in scope for passes. Reference: <https://learn.microsoft.com/en-us/entra/identity/authentication/how-to-mfa-registration-campaign>
- **C.** A pass is offered to users who are in scope of the method. After the move, the user is no longer in an included group. Reference: <https://learn.microsoft.com/en-us/entra/identity/authentication/howto-authentication-temporary-access-pass>
- **D.** This allows passes for multiple use. It doesn't bring the group Field Staff into the scope of the method. Reference: <https://learn.microsoft.com/en-us/entra/identity/authentication/howto-authentication-temporary-access-pass>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAB-650%20af50a86e%5D%20A%20user%20moved%20from%20the%20group%20New%20Hires%20to%20the%20group%20Field%20Sta&exam=AB-650&question=af50a86e>)

</details>

## <a id="q-fe464b0f"></a>Question 5

*Domain: Govern and secure Microsoft 365 tenants and workloads*

A default alert policy raises alerts for an activity from any location. Your team wants alerts for this activity from one IP address range and no longer from elsewhere. The activity can also be selected in custom alert policies, where a condition for IP addresses is available. What should you do?

- **A.** Create a custom policy with the IP address range and keep the default policy on
- **B.** Edit the default policy and add the IP address range to its conditions
- **C.** Create a custom policy with the IP address range and turn off the default policy
- **D.** Edit the default policy and set a daily limit for its notification emails

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** The custom policy covers the range, but the default policy would still raise alerts for the activity from elsewhere. The team no longer wants those. Reference: <https://learn.microsoft.com/en-us/defender-xdr/alert-policies>
- **B.** The activity and the conditions of a default policy can't be edited. Its status, recipients and daily notification limit can be changed. Reference: <https://learn.microsoft.com/en-us/defender-xdr/alert-policies>
- **C.** The conditions of a default policy can't be edited, so the range belongs in a custom policy. Turning off the default policy stops its alerts for activity from elsewhere. Reference: <https://learn.microsoft.com/en-us/defender-xdr/alert-policies>
- **D.** The limit reduces emails from the policy. Alerts for the activity from other locations would still be raised. Reference: <https://learn.microsoft.com/en-us/defender-xdr/alert-policies>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAB-650%20fe464b0f%5D%20A%20default%20alert%20policy%20raises%20alerts%20for%20an%20activity%20from%20an&exam=AB-650&question=fe464b0f>)

</details>

## <a id="q-96fac2a6"></a>Question 6

*Domain: Govern and secure Microsoft 365 tenants and workloads*

An item-level scan in a data risk assessment flags a SharePoint file with an anonymous sharing link. A business partner might still use the link. The site owner knows the background and should decide what happens. Until then, access must not be interrupted. Which action should the administrator select for the file?

- **A.** Remove sharing link, so that the site owner can share the file again
- **B.** Notify, so that the site owner learns of the flagged item by email
- **C.** Apply sensitivity label, so that the site owner notices the file
- **D.** Resolve, so that the flagged item no longer needs a decision

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** The existing link would stop working at once. The partner's access must not be interrupted before the site owner has decided. Reference: <https://learn.microsoft.com/en-us/purview/data-security-posture-management-oversharing>
- **B.** Notify sends the site owner an email with information about the potentially overshared items. The link keeps working until the owner decides. Reference: <https://learn.microsoft.com/en-us/purview/data-security-posture-management-oversharing>
- **C.** A label classifies the file and can add protection. The action for informing the site owner about the item is a different one. Reference: <https://learn.microsoft.com/en-us/purview/data-security-posture-management-oversharing>
- **D.** Resolve is meant for items that aren't considered at risk. Here, the decision is still open and belongs to the site owner. Reference: <https://learn.microsoft.com/en-us/purview/data-security-posture-management-oversharing>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAB-650%2096fac2a6%5D%20An%20item-level%20scan%20in%20a%20data%20risk%20assessment%20flags%20a%20SharePo&exam=AB-650&question=96fac2a6>)

</details>

## <a id="q-2b3fce80"></a>Question 7

*Domain: Manage and secure AI services in Microsoft 365*

Tailspin Toys set OpenAI to No users under AI providers operating as Microsoft subprocessors. Several days later, users still see GPT models in Microsoft Copilot, and the security team suspects that the setting has failed. How should the administrator explain the result?

- **A.** The setting removes GPT models only after all other subprocessors are turned off
- **B.** The setting takes effect for a user only after the Copilot license is reassigned
- **C.** The setting covers agents in Copilot Studio, but it isn't enforced in the Copilot apps
- **D.** OpenAI models that Microsoft operates remain available whatever the setting is

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** The setting for OpenAI doesn't depend on other subprocessors. Even with all of them turned off, OpenAI models operated by Microsoft stay available in Copilot. Reference: <https://learn.microsoft.com/en-us/copilot/implement/openai-subprocessor>
- **B.** The setting is made for the provider and needs no license change. The GPT models remain because Microsoft operates OpenAI models itself. Reference: <https://learn.microsoft.com/en-us/copilot/implement/openai-subprocessor>
- **C.** Provider assignments are enforced in Copilot and in Copilot Studio. The visible GPT models are explained by the OpenAI models that Microsoft operates. Reference: <https://learn.microsoft.com/en-us/copilot/implement/openai-subprocessor>
- **D.** The setting controls only the models that OpenAI operates itself as a subprocessor. OpenAI models operated by Microsoft in Azure aren't affected, so GPT models in Copilot are expected. Reference: <https://learn.microsoft.com/en-us/copilot/implement/openai-subprocessor>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAB-650%202b3fce80%5D%20Tailspin%20Toys%20set%20OpenAI%20to%20No%20users%20under%20AI%20providers%20oper&exam=AB-650&question=2b3fce80>)

</details>

## <a id="q-964803f8"></a>Question 8

*Domain: Manage and secure AI services in Microsoft 365*

Employees use many agents from external publishers. After a security finding, one of these agents must no longer be usable by anyone in the organization. All other external agents, including new ones, should remain available. What should the administrator do?

- **A.** Turn off agents built by external publishers in "Agent and plugin access"
- **B.** Unpin the agent for all users in the list of pinned agents
- **C.** Set "User access" to no users until the publisher has corrected the agent
- **D.** Block the agent in the agent registry of the Microsoft 365 admin center

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** This works on the whole publisher type. The other external agents would disappear from the Agent Store too, although they should remain available. Reference: <https://learn.microsoft.com/en-us/microsoft-agent-365/admin/agent-settings>
- **B.** Pinning makes an agent more prominent in Copilot. Without the pin, users can still find and use the agent, although nobody should be able to use it. Reference: <https://learn.microsoft.com/en-us/microsoft-agent-365/admin/agent-registry-overview>
- **C.** This option withdraws agents and plugins from all users in general. The other external agents would no longer be available. Reference: <https://learn.microsoft.com/en-us/microsoft-agent-365/admin/agent-settings>
- **D.** Blocking restricts access to this agent across the organization and prevents any user from using it. The publisher type stays allowed, so the other external agents remain available. Reference: <https://learn.microsoft.com/en-us/microsoft-agent-365/admin/agent-actions>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAB-650%20964803f8%5D%20Employees%20use%20many%20agents%20from%20external%20publishers.%20After%20a%20&exam=AB-650&question=964803f8>)

</details>

## <a id="q-fd705feb"></a>Question 9

*Domain: Manage and secure AI services in Microsoft 365*

A single-tenant Copilot Studio agent serves employees, who sign in, and visitors, who use it without signing in. In the eligible tenant, Agent 365 shows the employees' sessions, but no session of a visitor appears. What explains the difference?

- **A.** Telemetry is captured for multitenant agents, which excludes this agent.
- **B.** Telemetry is captured for authenticated sessions, which excludes the visitors.
- **C.** Telemetry is captured for sessions that the maker instruments with an SDK.
- **D.** Telemetry is captured for users to whom an Agent 365 license is assigned.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** It is the other way around: multitenant agents are excluded. This agent is single-tenant, and its employee sessions do appear. Reference: <https://learn.microsoft.com/en-us/microsoft-agent-365/builder/observability>
- **B.** Copilot Studio captures telemetry only for authenticated sessions. The visitors don't sign in, so their sessions are missing. Reference: <https://learn.microsoft.com/en-us/microsoft-agent-365/builder/observability>
- **C.** Copilot Studio needs no SDK, because its runtime sends the telemetry. The employees' sessions show that sending works for this agent. Reference: <https://learn.microsoft.com/en-us/microsoft-agent-365/builder/observability>
- **D.** At least one user in the tenant needs the license, but that user doesn't have to be the person who calls the agent. Reference: <https://learn.microsoft.com/en-us/microsoft-agent-365/developer/observability-concepts>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAB-650%20fd705feb%5D%20A%20single-tenant%20Copilot%20Studio%20agent%20serves%20employees%2C%20who%20s&exam=AB-650&question=fd705feb>)

</details>

## <a id="q-0d3e9866"></a>Question 10

*Domain: Manage and secure AI services in Microsoft 365*

An HR agent in Copilot Studio is covered by a resource-based spending policy with a limit of 10,000 credits per agent. A recruiter who runs the agent is covered by an identity-based policy with a limit of 3,000 credits per user. No other spending policy applies. Which limit governs the recruiter's use of the HR agent?

- **A.** The 3,000 credits of the identity-based policy
- **B.** The 10,000 credits of the resource-based policy
- **C.** The 7,000 credits by which the limits differ
- **D.** The 13,000 credits of both policies combined

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** The identity-based policy of the recruiter ranks behind the policy that covers the agent, so its limit does not govern this usage. Reference: <https://learn.microsoft.com/en-us/copilot/implement/usage-based-billing-manage-copilot-studio-costs>
- **B.** A policy for the agent takes precedence over a policy for the person who uses the agent. It applies regardless of who runs the agent. Reference: <https://learn.microsoft.com/en-us/copilot/implement/usage-based-billing-manage-copilot-studio-costs>
- **C.** The limits are not offset against each other. The policy that covers the agent takes precedence and applies with its own limit. Reference: <https://learn.microsoft.com/en-us/copilot/implement/usage-based-billing-manage-copilot-studio-costs>
- **D.** Spending limits from overlapping policies are not combined. The resource-based policy of the agent applies to this usage. Reference: <https://learn.microsoft.com/en-us/copilot/implement/usage-based-billing-manage-copilot-studio-costs>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAB-650%200d3e9866%5D%20An%20HR%20agent%20in%20Copilot%20Studio%20is%20covered%20by%20a%20resource-based&exam=AB-650&question=0d3e9866>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Microsoft. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← Microsoft exams](../README.md) · [All exams](../../README.md)
