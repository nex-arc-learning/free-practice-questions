[← Microsoft exams](../README.md) · [All exams](../../README.md)

# Microsoft AB-100: Agentic AI Business Solutions Architect — Free Practice Questions

10 sample questions from our full practice exam, with answers and explanations. [20 more free questions and the full practice exam](<https://nex-arc-learning.com/microsoft/ab-100>)

## <a id="q-88853ad1"></a>Question 1

*Domain: Plan AI-powered business solutions*

A manufacturer's AI steering committee receives agent proposals from sales, HR, and operations. Each business unit scores its own proposals with its own criteria, so leaders can't compare them across units, and two funded pilots were already cancelled after their benefits failed to appear. You need to recommend a prioritization approach that follows the Cloud Adoption Framework guidance for AI agents. What should you recommend?

- **A.** Score every proposal on business impact, user desirability, and technical feasibility
- **B.** Let each business unit keep its criteria and fund each unit's top proposal
- **C.** Score every proposal on projected savings and fund the highest savings first
- **D.** Score every proposal on technical feasibility and fund the most feasible first

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** A consistent approach lets leaders compare proposals from different business units on equal terms, and business impact, user desirability, and technical feasibility should guide prioritization. Funding the wrong candidates wastes budget and erodes executive confidence. Reference: <https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ai-agents/organizational-readiness>
- **B.** Separate criteria are what prevent leaders from comparing proposals across business units on equal terms. Reference: <https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ai-agents/organizational-readiness>
- **C.** Savings cover only part of business impact. Prioritization should also consider user desirability and technical feasibility. Reference: <https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ai-agents/organizational-readiness>
- **D.** Feasibility alone ignores user desirability; an agent that people avoid delivers no value regardless of its technical quality. Reference: <https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ai-agents/organizational-readiness>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAB-100%2088853ad1%5D%20A%20manufacturer's%20AI%20steering%20committee%20receives%20agent%20propos&exam=AB-100&question=88853ad1>)

</details>

## <a id="q-f4cc257f"></a>Question 2

*Domain: Plan AI-powered business solutions*

Woodgrove Bank's makers build every agent in Microsoft Copilot Studio, while its pro-code team builds some agents in Microsoft Foundry. Two teams recently built overlapping fraud-triage agents on different surfaces, and the agents integrate with the bank's core systems in different ways. The CoE lead wants one role to make the build-surface call consistently. You need to recommend which role decides when to use Copilot Studio and when to use Microsoft Foundry. What should you recommend?

- **A.** The service and platform admins who manage Copilot Studio and Foundry licensing
- **B.** The enterprise and solution architects who set the architecture and integration standards
- **C.** The makers who build each agent within the CoE's guardrails and golden paths
- **D.** The executive sponsor who secures the funding and sets the overall ambition for the agent program

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Service and platform admins administer services such as Copilot Studio and Microsoft Foundry, including licensing, environments and configuration. They don't decide which surface an agent is built on. Reference: <https://learn.microsoft.com/en-us/agents/center-of-excellence/roles-responsibilities>
- **B.** Enterprise and solution architects set architecture and integration standards and decide which agent-building surface to use and when. Giving them the Copilot Studio versus Microsoft Foundry decision makes the choice consistent across teams. Reference: <https://learn.microsoft.com/en-us/agents/center-of-excellence/roles-responsibilities>
- **C.** Makers build and configure agents within the guardrails and golden paths that the CoE provides. Deciding which agent-building surface to use and when is assigned to enterprise and solution architects. Reference: <https://learn.microsoft.com/en-us/agents/center-of-excellence/roles-responsibilities>
- **D.** The executive sponsor sets the ambition and guardrails, secures funding and removes blockers. The choice of agent-building surface belongs to enterprise and solution architects. Reference: <https://learn.microsoft.com/en-us/agents/center-of-excellence/roles-responsibilities>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAB-100%20f4cc257f%5D%20Woodgrove%20Bank's%20makers%20build%20every%20agent%20in%20Microsoft%20Copil&exam=AB-100&question=f4cc257f>)

</details>

## <a id="q-6aef11c3"></a>Question 3

*Domain: Plan AI-powered business solutions*

A Contoso maker in Microsoft Copilot Studio adapts a prompt library template that drafts replies to customer complaints. Each reply must reflect the customer's service tier, which is stored in the Account table in Microsoft Dataverse. The prompt receives the customer's unique account number as an input at run time. The maker wants to keep the template's tested instructions rather than build a new prompt from a blank page. You need to recommend how the maker brings the tier data into the template-based prompt. What should you recommend?

- **A.** Edit the template and add the Account table from the Data used panel.
- **B.** Raise the Record retrieval value in the template's prompt settings.
- **C.** Add a Power Fx input that reads Account through a Dataverse connector.
- **D.** Switch the template's output to JSON with a field for the service tier.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** A prompt library template can be edited, and the Data used panel adds a Dataverse table to it. The maker selects the service tier column and filters the table on the account number input, so the tier comes from the matching account. References: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/prompt-library> and <https://learn.microsoft.com/en-us/microsoft-copilot-studio/use-your-own-prompt-data>
- **B.** Record retrieval sets the number of records retrieved for the knowledge sources a prompt already has. It doesn't add the Account table to the prompt. Reference: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/prompt-model-settings>
- **C.** Power Fx inputs can use Power Fx functions that aren't related to connectors, so a connector-based read isn't available. Dataverse data is added to a template through its data option. References: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/add-inputs-prompt> and <https://learn.microsoft.com/en-us/microsoft-copilot-studio/prompt-library>
- **D.** JSON output changes the structure of the response so agents, cloud flows and apps can process its elements. It doesn't retrieve the tier from Dataverse. Reference: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/process-responses-json-output>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAB-100%206aef11c3%5D%20A%20Contoso%20maker%20in%20Microsoft%20Copilot%20Studio%20adapts%20a%20prompt%20&exam=AB-100&question=6aef11c3>)

</details>

## <a id="q-82044fc7"></a>Question 4

*Domain: Plan AI-powered business solutions*

A year ago, Adventure Works introduced strict agent development standards. Every knowledge source needs CoE approval, even when data governance policies already permit it, and every agent must use one centrally approved model. An inventory of agents now shows that many makers have built agents with unapproved third-party tools outside the governed platforms. The CISO wants agent creation back on the governed platforms without leaving risk unmanaged. You need to recommend a change to the standards. What should you recommend?

- **A.** Add a mandatory CoE review of every agent before publication on all governed platforms.
- **B.** Narrow central restrictions to capabilities that need organizational control, such as noncompliant models.
- **C.** Block the unapproved third-party tools on the network and keep the current standards in place.
- **D.** Withdraw the standards and let each business unit govern its own agents independently.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Adding another central review increases the restriction that CAF says pushes creators toward unapproved tools. CAF recommends that standards set boundaries without central approval for every integration. Reference: <https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ai-agents/operational-standards>
- **B.** The Cloud Adoption Framework (CAF) warns that standards that restrict too much push creators toward unapproved tools, while standards that restrict too little leave risk unmanaged. CAF recommends allowing governance-permitted knowledge sources and prohibiting only models that fail organizational requirements, so central control stays on the capabilities that need it. Reference: <https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ai-agents/operational-standards>
- **C.** Blocking the tools leaves in place the over-restrictive standards that CAF says push creators toward unapproved tools. CAF lets agents use governance-permitted knowledge sources and keeps other compliant models available, which the current standards don't. Reference: <https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ai-agents/operational-standards>
- **D.** CAF says standards that restrict too little leave risk unmanaged and that inconsistent choices across teams multiply risk and support costs. Removing organization-wide standards fails the requirement to keep risk managed. Reference: <https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ai-agents/operational-standards>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAB-100%2082044fc7%5D%20A%20year%20ago%2C%20Adventure%20Works%20introduced%20strict%20agent%20developm&exam=AB-100&question=82044fc7>)

</details>

## <a id="q-4fd95c1a"></a>Question 5

*Domain: Plan AI-powered business solutions*

Proseware's legal operations team runs a Copilot Studio agent that drafts contract summaries. Usage telemetry shows how many summaries the agent produced each week, but leadership doubts the time-saved estimate that the team derived from those counts. The team can add short surveys for the lawyers and keeps full access to the agent's telemetry. You need to recommend how to measure the time that the agent returns. What should you recommend?

- **A.** Combine usage telemetry with time that the lawyers self-report.
- **B.** Keep telemetry alone, and multiply the summaries by a default time.
- **C.** Use the number of licensed lawyers as the measure of time returned.
- **D.** Use the self-reported time alone, and stop collecting telemetry.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Microsoft recommends combining telemetry with self-reported time: usage telemetry shows what the agent did, and asking people shows how much time it returned and where that reclaimed time now goes. Reference: <https://learn.microsoft.com/en-us/agents/center-of-excellence/measure-report-value>
- **B.** Multiplying summary counts by a generic time assumption gives an unvalidated estimate for this workflow, and leadership already doubts that figure. With surveys and telemetry both available, Microsoft recommends combining telemetry with self-reported time so that reported time per task grounds the activity data. References: <https://learn.microsoft.com/en-us/agents/center-of-excellence/measure-report-value> and <https://learn.microsoft.com/en-us/microsoft-copilot-studio/guidance/agent-business-value-measure-impact>
- **C.** Active users against assigned licenses is an adoption measure that shows whether agents reach people. It doesn't measure the time the agent returned. Reference: <https://learn.microsoft.com/en-us/agents/center-of-excellence/measure-report-value>
- **D.** Microsoft recommends combining both sources: usage telemetry shows what the agent did, and self-reported time shows what it returned. Dropping telemetry loses the record of agent activity. Reference: <https://learn.microsoft.com/en-us/agents/center-of-excellence/measure-report-value>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAB-100%204fd95c1a%5D%20Proseware's%20legal%20operations%20team%20runs%20a%20Copilot%20Studio%20agen&exam=AB-100&question=4fd95c1a>)

</details>

## <a id="q-2ae1225b"></a>Question 6

*Domain: Design AI-powered business solutions*

Litware enabled Extend agent with Copilot Studio for Copilot in Dynamics 365 Customer Service, and a tool in the managed agent answers billing questions from an external system. During the rollout, an administrator cleared the knowledge base option of the Customer Support agent. Pilot users now get no useful answer to general product questions that the billing tool can't answer. Before the rollout, those questions were answered from the Dynamics 365 knowledge base. You need to restore those answers and keep the billing tool. What should you do?

- **A.** Select the organization's knowledge base again as a knowledge source.
- **B.** Edit the managed agent's instructions to answer product questions from general knowledge.
- **C.** Clear the Extend agent with Copilot Studio check box for the Customer Support agent.
- **D.** Turn on the Deterministic response setting on the Overview tab of the Customer Support agent.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** When extensibility is on, Copilot shows a confident Copilot Studio response if one exists; otherwise it falls back to its configured knowledge sources if they're enabled. Re-enabling the knowledge base restores the fallback while the billing tool keeps working. References: <https://learn.microsoft.com/en-us/dynamics365/customer-service/administer/extend-copilot-with-copilot-studio> and <https://learn.microsoft.com/en-us/dynamics365/contact-center/administer/copilot-enable-help-pane>
- **B.** The instructions of the managed Customer Service Copilot Bot can't currently be updated. Answers for questions the extension can't handle come from Copilot's configured knowledge sources when they're enabled. Reference: <https://learn.microsoft.com/en-us/dynamics365/customer-service/administer/extend-copilot-with-copilot-studio>
- **C.** Clearing the check box turns off Copilot Studio extensibility, which removes the billing tool from Ask a question. The documented fallback to configured knowledge sources works with extensibility on, as long as those sources are enabled. Reference: <https://learn.microsoft.com/en-us/dynamics365/customer-service/administer/extend-copilot-with-copilot-studio>
- **D.** Deterministic response makes Copilot return consistent, repeatable outputs for the same input. It doesn't add a knowledge source, so questions that the tool can't answer still have no enabled fallback. References: <https://learn.microsoft.com/en-us/dynamics365/contact-center/administer/copilot-enable-help-pane> and <https://learn.microsoft.com/en-us/dynamics365/customer-service/administer/extend-copilot-with-copilot-studio>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAB-100%202ae1225b%5D%20Litware%20enabled%20Extend%20agent%20with%20Copilot%20Studio%20for%20Copilot&exam=AB-100&question=2ae1225b>)

</details>

## <a id="q-426a406a"></a>Question 7

*Domain: Design AI-powered business solutions*

Litware creates an autonomous Copilot Studio agent that uses the Power Apps MCP server with maker-provided credentials and records its completed work with log\_for\_review. The agent is published in the same environment as Litware's procurement model-driven app. System administrators open the procurement app but see no agent feed and none of the agent's tasks. The app hasn't been edited since the agent was created. What should you do?

- **A.** Change the agent to use request\_assistance so that its tasks appear in the feed
- **B.** In the app designer Agents tab, choose Add to feed for the agent, then republish the model-driven app
- **C.** Add the Power Apps MCP server tool to the agent a second time and republish the agent
- **D.** Configure the agent as the app assistant agent so that its tasks appear in Copilot Chat

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** log\_for\_review tasks already appear in the feed's Completed section. The feed is missing because the agent hasn't been added to the app's feed. References: <https://learn.microsoft.com/en-us/power-apps/user/supervise-agents-with-agent-feed> and <https://learn.microsoft.com/en-us/power-apps/maker/model-driven-apps/add-agents-to-app>
- **B.** An agent's tasks appear in an app only after the maker adds the agent to that app's feed: in the app designer Agents tab, select the agent's more options menu and then Add to feed, then save, publish, and play the app to verify it. References: <https://learn.microsoft.com/en-us/power-apps/maker/model-driven-apps/add-agents-to-app> and <https://learn.microsoft.com/en-us/power-apps/user/supervise-agents-with-agent-feed>
- **C.** The agent already uses the Power Apps MCP server. Being published in the same environment doesn't add it to an app; the maker must add it to the app's feed in the app designer. Reference: <https://learn.microsoft.com/en-us/power-apps/maker/model-driven-apps/add-agents-to-app>
- **D.** The app assistant agent provides topics and knowledge to the app's Copilot Chat; supervising an autonomous agent requires adding it to the app's agent feed. References: <https://learn.microsoft.com/en-us/power-apps/maker/model-driven-apps/add-app-assistant-agent> and <https://learn.microsoft.com/en-us/power-apps/maker/model-driven-apps/add-agents-to-app>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAB-100%20426a406a%5D%20Litware%20creates%20an%20autonomous%20Copilot%20Studio%20agent%20that%20uses&exam=AB-100&question=426a406a>)

</details>

## <a id="q-afde6060"></a>Question 8

*Domain: Design AI-powered business solutions*

Wingtip Toys builds a Copilot Studio agent powered by the Microsoft Copilot harness to read daily commodity prices from a public industry website that requires no sign-in. The website is served only over HTTP, and its owner has no plans to change that. The admin turned on computer use for the environment and allowed the website, and the agent uses a model that supports computer use. In the Preview tab, the agent can't open the website. You need to identify the cause. What is the cause?

- **A.** The admin must also turn on Enforce HTTPS so that the cloud browser can open the site.
- **B.** The cloud browser needs a Windows 365 Cloud PC pool assigned to the agent first.
- **C.** The agent must be published before computer use can open any allowed website.
- **D.** The cloud browser opens only websites that use HTTPS, and this can't be turned off.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Enforce HTTPS is a setting of the standard-harness computer use tool, and turning it on restricts computer use to HTTPS websites rather than opening HTTP ones. On the Microsoft Copilot harness, HTTP websites are always blocked. References: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/computer-use> and <https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/computer-use-overview>
- **B.** Computer use on the Microsoft Copilot harness runs in a Microsoft-hosted cloud browser inside the agent's secure sandbox, so you don't set up or manage a machine. The website fails because HTTP websites are always blocked. Reference: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/computer-use-overview>
- **C.** Microsoft recommends testing computer use in the Preview tab before you publish, where the agent posts screenshots of the pages it opens. Publishing isn't a prerequisite for opening an allowed HTTPS website. Reference: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/computer-use-overview>
- **D.** Computer use on the Microsoft Copilot harness opens only websites that use HTTPS. Websites that use HTTP are blocked, including redirects from HTTPS to HTTP, and this requirement is always on with no setting to turn it off. Reference: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/computer-use-overview>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAB-100%20afde6060%5D%20Wingtip%20Toys%20builds%20a%20Copilot%20Studio%20agent%20powered%20by%20the%20Mi&exam=AB-100&question=afde6060>)

</details>

## <a id="q-25f51858"></a>Question 9

*Domain: Design AI-powered business solutions*

Relecloud employees spend most of the day in Microsoft Copilot and rarely open Dynamics 365 Finance. The finance director wants them to ask Copilot about structured ERP data, such as open vendor invoices, without switching to the finance and operations app. The IT team also wants to add selected ERP actions for these users later, in the same experience. You need to recommend how to bring the ERP data into Microsoft Copilot. What should you recommend?

- **A.** Upload invoice exports as files to in-app help and guidance knowledge.
- **B.** Add the ERP data as a knowledge source to the Copilot for finance and operations apps agent.
- **C.** Add a client plugin global action that returns open vendor invoices.
- **D.** Create a declarative agent with the ERP knowledge and actions, then publish it to Copilot.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Files added to generative help and guidance ground the in-app sidecar's out-of-box topic, which assumes all its knowledge is about product functionality. Users in Microsoft Copilot don't use that sidecar. Reference: <https://learn.microsoft.com/en-us/dynamics365/fin-ops-core/dev-itpro/copilot/extend-copilot-generative-help>
- **B.** Knowledge added to Copilot for finance and operations apps serves users of the in-app sidecar chat. It doesn't make the data available to users working in Microsoft Copilot. Reference: <https://learn.microsoft.com/en-us/dynamics365/fin-ops-core/dev-itpro/copilot/chat-with-fno-data>
- **C.** Client plugins are invoked in the context of the finance and operations client; a global action is available in any form while the app's Copilot chat pane is open, not in Microsoft Copilot. Reference: <https://learn.microsoft.com/en-us/dynamics365/fin-ops-core/dev-itpro/copilot/copilot-client-plugins>
- **D.** Microsoft documents extending Copilot with finance and operations data by creating a declarative agent, adding the actions and knowledge you want available, and publishing the agent to Copilot. Declarative agents define knowledge and capabilities such as actions for a business scenario. References: <https://learn.microsoft.com/en-us/dynamics365/fin-ops-core/dev-itpro/copilot/chat-with-fno-data> and <https://learn.microsoft.com/en-us/plugins/overview-declarative-agent>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAB-100%2025f51858%5D%20Relecloud%20employees%20spend%20most%20of%20the%20day%20in%20Microsoft%20Copil&exam=AB-100&question=25f51858>)

</details>

## <a id="q-082201be"></a>Question 10

*Domain: Deploy AI-powered business solutions*

Contoso's release pipeline uses a service principal to deploy approved fine-tuned models to a Microsoft Foundry resource. The pipeline already has each model's ID and version and creates or updates Serverless deployments on the target resource; it doesn't use Managed Compute. Data scientists train the models separately. The pipeline identity must not run training jobs, manage projects or assign roles, and custom roles are allowed for automation. You need to grant access to the pipeline's service principal. What should you do?

- **A.** Assign the Foundry Agent Consumer role on the project that calls the model
- **B.** Assign a custom role with only the deployments/write permission on the target resource
- **C.** Assign the Foundry Owner role on the target Foundry resource that hosts the model deployments
- **D.** Assign the Foundry User role on the project where the fine-tuning jobs run

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Foundry Agent Consumer includes only the data action for interacting with agent endpoints. It can't create model deployments. Reference: <https://learn.microsoft.com/en-us/azure/foundry/concepts/rbac-foundry>
- **B.** Deploying a fine-tuned model with Serverless requires the Foundry Owner role or a role with Microsoft.CognitiveServices/accounts/deployments/write on the target resource. A custom role with only that action lets the pipeline create or update these deployments without the project management, development or role-assignment authority that Foundry Owner adds. References: <https://learn.microsoft.com/en-us/azure/foundry/fine-tuning/deploy-fine-tuned-models> and <https://learn.microsoft.com/en-us/azure/foundry/concepts/rbac-foundry>
- **C.** Foundry Owner can deploy, but it also grants access to manage projects and resources, build and develop with projects, and conditionally assign the Foundry User, ACR and monitoring roles. Even that limited role-assignment authority exceeds what the pipeline may hold. References: <https://learn.microsoft.com/en-us/azure/foundry/concepts/rbac-foundry> and <https://learn.microsoft.com/en-us/azure/foundry/fine-tuning/deploy-fine-tuned-models>
- **D.** Foundry User is the role for training and doesn't include model management. A Serverless deployment of the fine-tuned model requires Foundry Owner or the deployments/write permission. References: <https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/fine-tuning> and <https://learn.microsoft.com/en-us/azure/foundry/fine-tuning/deploy-fine-tuned-models>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAB-100%20082201be%5D%20Contoso's%20release%20pipeline%20uses%20a%20service%20principal%20to%20deplo&exam=AB-100&question=082201be>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Microsoft. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← Microsoft exams](../README.md) · [All exams](../../README.md)
