[← Microsoft exams](../README.md) · [All exams](../../README.md)

# Microsoft AB-100: Agentic AI Business Solutions Architect — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [20 more free questions and the full practice exam](<https://nex-arc-learning.com/microsoft/ab-100>)

## <a id="q-51a48be6"></a>Question 1 · ID 51a48be6

*Domain: Plan AI-powered business solutions*

Your organization is designing an event-driven data distribution pipeline using Azure Event Hubs for a multi-agent business solution. Three agent types - a sales forecasting agent, a customer sentiment agent, and an inventory optimization agent - must independently process the same stream of customer transaction events at their own pace. Which Event Hubs capability should you recommend to enable this pattern?

- **A.** Configure the Event Hub to use push delivery mode so each partition broadcasts events simultaneously to all connected agents
- **B.** Configure a separate consumer group for each agent type processing the event stream
- **C.** Create three separate Event Hub instances within the namespace and replicate events across all three using Azure Functions
- **D.** Deploy all three agent types as consumers within a single shared consumer group using separate partition assignments

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Incorrect. Event Hubs uses a pull model where consumers request events rather than having events pushed to them. There is no push broadcast mode configuration in Event Hubs. Consumer groups are the correct mechanism for multiple independent readers. Reference: <https://learn.microsoft.com/en-us/azure/event-hubs/event-hubs-features>
- **B.** Correct. In Event Hubs, a consumer group is an independent view of the event stream. Each downstream application equates to a consumer group, enabling multiple agent types to read the same events independently at their own pace and offsets without interfering with each other. Reference: <https://learn.microsoft.com/en-us/azure/event-hubs/event-hubs-features>
- **C.** Incorrect. Replicating events across multiple Event Hub instances introduces unnecessary complexity, data duplication costs, and synchronization overhead. Consumer groups are the native Event Hubs mechanism for enabling multiple independent readers of the same event stream. Reference: <https://learn.microsoft.com/en-us/azure/event-hubs/event-hubs-features>
- **D.** Incorrect. Within a single consumer group, each partition can have only one active epoch consumer at a time. Using a single consumer group would mean agents compete for partitions rather than each independently processing all events in the stream. Reference: <https://learn.microsoft.com/en-us/azure/event-hubs/event-hubs-features>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAB-100%2051a48be6%5D%20Your%20organization%20is%20designing%20an%20event-driven%20data%20distribu&exam=AB-100&question=51a48be6>)

</details>

## <a id="q-4ebe98e4"></a>Question 2 · ID 4ebe98e4

*Domain: Design AI-powered business solutions*

A Copilot Studio agent using generative orchestration stops returning responses after the architect adds complex instructions. The architect suspects the instructions are causing issues. What should the architect do FIRST to diagnose and resolve the problem?

- **A.** Increase the maximum token limit setting for the agent's generative AI model to accommodate longer instructions
- **B.** Delete the agent entirely and recreate it from scratch with a simplified instruction set and fewer tools
- **C.** Switch the agent from generative orchestration to classic orchestration to bypass the instruction processing layer
- **D.** Remove all agent instructions and add them back one at a time, testing between each addition

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Incorrect. Agent instruction issues are not resolved by increasing token limits. The problem typically stems from conflicting or incorrectly structured instructions that prevent the agent from generating valid responses. The systematic removal and re-addition approach is the recommended diagnostic method. Reference: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/guidance/generative-mode-guidance>
- **B.** Incorrect. Deleting and recreating the agent is unnecessary and destructive. The recommended approach is incremental removal and re-addition of instructions with testing at each step, which preserves the agent configuration while isolating the problematic instruction. Reference: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/guidance/generative-mode-guidance>
- **C.** Incorrect. Switching to classic orchestration changes the agent's fundamental behavior model and removes the LLM-driven planning capabilities. The correct approach is to diagnose which specific instruction causes the failure by systematically testing individual instructions. Reference: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/guidance/generative-mode-guidance>
- **D.** Correct. Microsoft recommends that when complex instructions cause response failures, you remove all instructions and add them back individually, testing between each addition. The system treats agent instructions similar to code, and incorrect instructions can break the agent, particularly around citations and response display. Reference: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/guidance/generative-mode-guidance>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAB-100%204ebe98e4%5D%20A%20Copilot%20Studio%20agent%20using%20generative%20orchestration%20stops%20&exam=AB-100&question=4ebe98e4>)

</details>

## <a id="q-1ccf50dd"></a>Question 3 · ID 1ccf50dd

*Domain: Design AI-powered business solutions*

You are designing a solution where Copilot Studio agents query finance and operations data. The organization has existing Azure SQL Database instances containing supplementary transactional data not available through Dataverse virtual entities. Which approach should you recommend for integrating this supplementary data into agent responses?

- **A.** Create Azure Functions with SQL input bindings exposed as agent tools in Copilot Studio
- **B.** Replicate the entire Azure SQL Database schema into SharePoint lists for Copilot knowledge grounding
- **C.** Manually export the Azure SQL data to CSV files and upload them as static knowledge sources weekly
- **D.** Grant the Copilot Studio agent direct SQL Server Management Studio access to run ad-hoc queries

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct. Azure Functions SQL input bindings provide a declarative way to read data from Azure SQL Database and expose the results through HTTP endpoints. These endpoints can be registered as tools in Copilot Studio, enabling agents to query supplementary transactional data alongside virtual entity knowledge sources. Reference: <https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-azure-sql>
- **B.** Incorrect. SharePoint lists have row and column limits that make them unsuitable for transactional database volumes. Replicating full database schemas introduces data synchronization complexity, latency, and potential data consistency issues. Reference: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/copilot-connectors-in-copilot-studio>
- **C.** Incorrect. Manual CSV exports introduce data staleness and do not support real-time transactional queries. This approach contradicts the requirement for real-time data access and creates ongoing maintenance overhead without automation benefits. Reference: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/copilot-connectors-in-copilot-studio>
- **D.** Incorrect. Copilot Studio agents cannot directly execute queries through SQL Server Management Studio. SSMS is a developer tool for interactive database management, not an integration surface for AI agents. Agent integrations require API-based connectivity. Reference: <https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-azure-sql>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAB-100%201ccf50dd%5D%20You%20are%20designing%20a%20solution%20where%20Copilot%20Studio%20agents%20que&exam=AB-100&question=1ccf50dd>)

</details>

## <a id="q-1ded1e27"></a>Question 4 · ID 1ded1e27

*Domain: Deploy AI-powered business solutions*

You are designing a test case generation strategy for a Copilot Studio agent that handles customer support across Dynamics 365 Sales. The agent must be validated for both common user scenarios and organization-specific business logic. Which approach BEST achieves comprehensive test coverage?

- **A.** Create only manually written test cases because AI-generated queries provide no measurable value for business solution testing
- **B.** Rely exclusively on AI-generated test queries from the agent metadata because they automatically cover all organization-specific business logic
- **C.** Combine AI-generated queries for common scenario breadth with manual test cases for domain-specific depth
- **D.** Deploy the agent without formal test sets and rely exclusively on end-user feedback collected after the production launch to identify quality issues

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Incorrect. AI-generated test queries from agent metadata provide significant value by delivering quick visibility into agent quality without requiring manual effort for expected answers. They efficiently test common scenarios before deeper domain-specific manual testing is added. Reference: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/guidance/sec-gov-phase4>
- **B.** Incorrect. While AI-generated test queries provide quick visibility into agent quality from the agent metadata and knowledge sources, they do not automatically cover organization-specific business rules. Additional manually created test sets are needed for deeper evaluation of custom scenarios. Reference: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/guidance/evaluation-checklist>
- **C.** Correct. Microsoft recommends mixing AI-generated queries with manual or imported test sets to expand coverage. AI-generated queries evaluate breadth by covering common scenarios from agent metadata, while manually added test cases provide depth for organization-specific business logic validation. Reference: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/guidance/evaluation-checklist>
- **D.** Incorrect. Enterprise makers need testing that is built-in, automated, and at-scale before deploying agents. Relying solely on post-launch feedback exposes the organization to quality failures and does not meet enterprise-grade agent deployment standards. Reference: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/guidance/sec-gov-phase4>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAB-100%201ded1e27%5D%20You%20are%20designing%20a%20test%20case%20generation%20strategy%20for%20a%20Copi&exam=AB-100&question=1ded1e27>)

</details>

## <a id="q-4173b59e"></a>Question 5 · ID 4173b59e

*Domain: Deploy AI-powered business solutions*

You are configuring Azure Monitor alerts for AI agents connected to Application Insights. Agent response latency varies significantly between business hours and off-hours due to different usage patterns, and you do not have established baseline thresholds. Which approach should you use when configuring the alert rule condition?

- **A.** Configure a metric alert rule with dynamic thresholds to automatically learn baseline patterns using machine learning
- **B.** Configure a log search alert rule with a fixed KQL query that runs once every 24 hours to calculate average daily latency
- **C.** Configure a metric alert rule with a static threshold set to the maximum acceptable latency value across all time periods
- **D.** Configure an activity log alert rule to monitor resource health change events for the Application Insights resource

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct. Dynamic thresholds use advanced machine learning to learn historical metric behavior, identifying patterns such as hourly and weekly seasonality. They automatically adjust upper and lower bounds as the system learns, making them ideal when latency patterns vary and no established baseline exists. Reference: <https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/alerts-dynamic-thresholds>
- **B.** Incorrect. A 24-hour evaluation frequency is too infrequent to detect real-time agent performance degradation. A fixed KQL query with static comparison logic cannot automatically adapt to seasonal patterns the way dynamic thresholds adjust over time. Reference: <https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/alerts-types>
- **C.** Incorrect. A single static threshold cannot account for variable latency patterns between business hours and off-hours. It would either miss genuine anomalies during high-usage periods or generate false positive alerts during expected low-usage periods when latency naturally differs. Reference: <https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/alerts-dynamic-thresholds>
- **D.** Incorrect. Activity log alerts monitor Azure resource management events such as resource creation and configuration changes. They cannot track application-level performance metrics like agent response latency or adapt to varying performance patterns. Reference: <https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/alerts-types>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAB-100%204173b59e%5D%20You%20are%20configuring%20Azure%20Monitor%20alerts%20for%20AI%20agents%20conne&exam=AB-100&question=4173b59e>)

</details>

## <a id="q-b51220d9"></a>Question 6 · ID b51220d9

*Domain: Design AI-powered business solutions*

Fabrikam's Copilot Studio agent currently runs in classic orchestration. The architect wants the agent to call tools from a connected Model Context Protocol server. What design change must the architect make for this to work?

- **A.** Remove the existing data loss prevention policies so the agent can reach the MCP server endpoints
- **B.** Switch the agent to generative orchestration, which is required before the MCP server tools can be used
- **C.** Attach a custom small language model so the agent can interpret the MCP server responses
- **D.** Keep classic orchestration and add the MCP server tools directly to a single fallback topic

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Incorrect. Removing data loss prevention policies weakens governance and is not the requirement for MCP; generative orchestration is. MCP access actually respects connector data policies rather than requiring their removal. Reference: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-components-to-agent>
- **B.** Correct. Copilot Studio requires generative orchestration to be turned on in order to use MCP server tools. Moving the agent from classic to generative orchestration is the prerequisite design change. Reference: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/agent-extend-action-mcp>
- **C.** Incorrect. Using MCP does not depend on attaching a custom small language model; the gating requirement is generative orchestration. Adding a custom model addresses a different need and would not enable MCP. Reference: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/agent-extend-action-mcp>
- **D.** Incorrect. MCP cannot be used while the agent remains in classic orchestration, regardless of where the tools are placed. Generative orchestration must be enabled first. Reference: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/agent-extend-action-mcp>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAB-100%20b51220d9%5D%20Fabrikam's%20Copilot%20Studio%20agent%20currently%20runs%20in%20classic%20or&exam=AB-100&question=b51220d9>)

</details>

## <a id="q-84eca67b"></a>Question 7 · ID 84eca67b

*Domain: Plan AI-powered business solutions*

A marketing team at Contoso wants Copilot in Dynamics 365 Customer Insights - Journeys to generate email content that better aligns with their brand voice. Currently AI-generated suggestions feel generic and disconnected from the company's established tone. What should the architect recommend to improve grounding quality for content generation?

- **A.** Upload all historical customer interaction data directly into Azure OpenAI to create a personalized content generation model for each customer segment
- **B.** Ensure at least 20 ready-to-send marketing emails exist so Copilot can analyze organizational content patterns and improve relevancy
- **C.** Deploy a dedicated Azure OpenAI Service resource and fine-tune a custom GPT model specifically trained on the organization's historical marketing dataset
- **D.** Disable the global cross-geography data flow consent to keep all AI processing local and force Copilot to generate content based solely on regional data sources

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Incorrect. Uploading raw customer interaction data directly into Azure OpenAI is not how the content ideas Copilot works and raises data privacy concerns. The built-in grounding mechanism uses ready-to-send marketing emails, not raw customer data, to improve content relevance while maintaining privacy. Reference: <https://learn.microsoft.com/en-us/dynamics365/customer-insights/journeys/copilot-consent-journeys>
- **B.** Correct. The content ideas Copilot analyzes the organization's ready-to-send or live marketing existing emails (minimum 20) in addition to internet sources to increase the relevancy of generated ideas. This one-time analysis process grounds the AI in the organization's established communication style and tone, making suggestions more brand-aligned. Reference: <https://learn.microsoft.com/en-us/dynamics365/customer-insights/journeys/content-ideas>
- **C.** Incorrect. Building a custom fine-tuned model is unnecessary and overly complex for this scenario. The built-in content ideas Copilot already provides organizational grounding by analyzing existing ready-to-send emails without requiring a separate Azure OpenAI deployment or custom model training effort. Reference: <https://learn.microsoft.com/en-us/dynamics365/customer-insights/journeys/content-ideas>
- **D.** Incorrect. Disabling cross-geography data flow does not improve content relevance and may restrict Copilot features entirely in regions where Azure OpenAI Service is not deployed. Content grounding quality is determined by organizational email analysis, not by data flow configuration settings. Reference: <https://learn.microsoft.com/en-us/dynamics365/customer-insights/journeys/copilot-consent-journeys>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAB-100%2084eca67b%5D%20A%20marketing%20team%20at%20Contoso%20wants%20Copilot%20in%20Dynamics%20365%20Cu&exam=AB-100&question=84eca67b>)

</details>

## <a id="q-0a209c08"></a>Question 8 · ID 0a209c08

*Domain: Deploy AI-powered business solutions*

Your AI solution architect team is analyzing Azure OpenAI token usage costs for agents integrated with Dynamics 365 Finance. The agents use lengthy, identical system prompts across all requests. Which Azure OpenAI capability reduces both latency and input token costs for this usage pattern?

- **A.** Response batching, which combines multiple user requests into a single model inference call for bulk processing at reduced cost.
- **B.** Token compression, which automatically reduces the character-to-token ratio for repetitive system prompt content before model inference.
- **C.** Dynamic prompt sharding, which splits long system prompts across multiple model instances to reduce individual request processing time.
- **D.** Prompt caching, which retains processed computations for identical prompt prefixes across subsequent requests.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Incorrect. Batch processing is designed for non-real-time, large-scale workloads with a 24-hour turnaround target. It does not reduce latency for interactive agent requests and does not cache identical prompt prefixes between requests. The scenario requires real-time responses. Reference: <https://learn.microsoft.com/en-us/azure/ai-foundry/foundry-models/concepts/deployment-types>
- **B.** Incorrect. Azure OpenAI does not provide an automatic token compression feature. Token encoding is determined by the model's tokenizer and cannot be modified. Prompt caching is the correct mechanism for reducing costs associated with repetitive prompt content. Reference: <https://learn.microsoft.com/en-us/azure/ai-foundry/openai/how-to/prompt-caching>
- **C.** Incorrect. Azure OpenAI does not offer a prompt sharding feature that distributes prompts across instances. Prompts are processed as complete units by a single model instance. Prompt caching is the mechanism that addresses repeated identical prompt content. Reference: <https://learn.microsoft.com/en-us/azure/ai-foundry/openai/how-to/prompt-caching>
- **D.** Correct. Prompt caching 'allows you to reduce overall request latency and cost for longer prompts that have identical content at the beginning of the prompt.' Rather than reprocessing the same input tokens repeatedly, the service retains a temporary cache of processed computations. Reference: <https://learn.microsoft.com/en-us/azure/ai-foundry/openai/how-to/prompt-caching>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAB-100%200a209c08%5D%20Your%20AI%20solution%20architect%20team%20is%20analyzing%20Azure%20OpenAI%20to&exam=AB-100&question=0a209c08>)

</details>

## <a id="q-67f986fd"></a>Question 9 · ID 67f986fd

*Domain: Deploy AI-powered business solutions*

Wide World Importers published a Copilot Studio customer service agent, and analytics show many users begin conversations but leave before reaching a resolution or being transferred to a human. The architect must identify the signal that pinpoints where users disengage mid-conversation. Which metric should be prioritized FIRST?

- **A.** The abandonment rate reported in Copilot Studio analytics
- **B.** The average response latency between user input and agent reply
- **C.** The percentage of allocated Copilot Studio capacity consumed during peak hours
- **D.** The total number of sessions initiated against the agent over the reporting period

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct. Abandonment rate captures sessions where users leave before resolution or escalation, making it the primary signal for diagnosing mid-conversation disengagement and identifying topics or flow steps where users drop off. Reference: <https://learn.microsoft.com/en-us/dynamics365/customer-service/administer/configure-copilot-features>
- **B.** Incorrect. Response latency is a performance signal that may contribute to a poor experience, but it does not directly identify the conversation points where users disengage without resolution.
- **C.** Incorrect. Capacity consumption is an infrastructure utilization signal used for licensing and scaling decisions. It does not indicate where users abandon conversations or why effectiveness is declining. Reference: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/requirements-messages-management>
- **D.** Incorrect. Session volume measures overall usage but reveals nothing about where or why users disengage. A high session count can coexist with poor engagement, so it does not isolate the drop-off point. Reference: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/analytics-overview>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAB-100%2067f986fd%5D%20Wide%20World%20Importers%20published%20a%20Copilot%20Studio%20customer%20ser&exam=AB-100&question=67f986fd>)

</details>

## <a id="q-62ed2400"></a>Question 10 · ID 62ed2400

*Domain: Plan AI-powered business solutions*

You are planning an autonomous data analytics agent using Azure OpenAI Assistants API. Analysts need to iteratively refine their analysis across multiple conversation turns, asking follow-up questions that reference previous results. What architecture characteristic of the Assistants API supports this multi-turn analytics workflow?

- **A.** The Assistants API requires an external Azure Cache for Redis instance to persist conversation state between turns
- **B.** The Assistants API uses stateless request-response patterns that require the client application to manage all state
- **C.** The Assistants API stores conversation state in an Azure Cosmos DB database that the customer must provision separately
- **D.** The Assistants API is stateful and uses persistent threads that store message history across conversation turns

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Incorrect. The Assistants API manages state internally through its built-in thread mechanism stored in secure Microsoft-managed infrastructure. No external caching service is required to maintain conversation context between analytics turns. Reference: <https://learn.microsoft.com/en-us/azure/ai-services/openai/concepts/assistants>
- **B.** Incorrect. The Assistants API is explicitly a stateful API, not stateless. It uses persistent threads to store message history internally. The Chat Completions API is the stateless alternative that requires developers to manage conversation state on the client side. Reference: <https://learn.microsoft.com/en-us/azure/ai-services/openai/faq>
- **C.** Incorrect. State management is handled internally by the Assistants API using Microsoft-managed storage within the same geography as the resource. Customers do not need to provision any external database for conversation persistence. Reference: <https://learn.microsoft.com/en-us/azure/foundry/responsible-ai/openai/data-privacy>
- **D.** Correct. Unlike the Chat Completions API, the Azure OpenAI Assistants API is stateful and retains data. Threads simplify development by storing message history and truncating it when conversation gets too long for the model context, enabling analysts to build on previous results. Reference: <https://learn.microsoft.com/en-us/azure/ai-services/openai/concepts/assistants>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAB-100%2062ed2400%5D%20You%20are%20planning%20an%20autonomous%20data%20analytics%20agent%20using%20Az&exam=AB-100&question=62ed2400>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Microsoft. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← Microsoft exams](../README.md) · [All exams](../../README.md)
