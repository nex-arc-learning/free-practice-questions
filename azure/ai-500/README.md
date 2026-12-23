[← Azure exams](../README.md) · [All exams](../../README.md)

# Azure AI-500: Multi-Agent AI Solutions Expert — Free Practice Questions

10 sample questions from our full practice exam, with answers and explanations. [20 more free questions and the full practice exam](<https://nex-arc-learning.com/azure/ai-500>)

## <a id="q-871a2a22"></a>Question 1

*Domain: Architect multi-agent solutions*

An incident agent once resolved a rare network fault with a long sequence of tool calls. When the same type of fault returns weeks later, it starts again with trial and error, although it retrieves the correct facts about the network. The tool calls of the resolved incident are recorded. The general instructions should stay unchanged, and each incident runs in its own thread. What should you add?

- **A.** Semantic memory: store more facts about the network and retrieve them by similarity for each fault
- **B.** Short-term memory: save the state of each incident with a checkpointer and keep it for a longer time
- **C.** Episodic memory: store the successful sequence and use it as a few-shot example for similar faults
- **D.** Procedural memory: let the agent rewrite its system prompt after each incident that it has resolved

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** The agent already retrieves the correct facts. Semantic memory describes the network, but not the sequence of actions that resolved the fault. Reference: <https://docs.langchain.com/oss/python/concepts/memory>
- **B.** A checkpoint belongs to the thread of the earlier incident. A new incident runs in its own thread and would start without that sequence. Reference: <https://docs.langchain.com/oss/python/concepts/memory>
- **C.** The agent lacks the experience of how it solved the task, not the facts. Episodic memory stores past actions and is often implemented through few-shot examples from which the agent learns the sequence. Reference: <https://docs.langchain.com/oss/python/concepts/memory>
- **D.** This changes the rules by which the agent works in all incidents. The general instructions should stay unchanged, and the experience concerns one rare type of fault. Reference: <https://docs.langchain.com/oss/python/concepts/memory>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAI-500%20871a2a22%5D%20An%20incident%20agent%20once%20resolved%20a%20rare%20network%20fault%20with%20a%20&exam=AI-500&question=871a2a22>)

</details>

## <a id="q-8c903b02"></a>Question 2

*Domain: Architect multi-agent solutions*

In the traces of a Python agent built with Microsoft Agent Framework, the execute\_tool spans show the tool name and the duration but no arguments. Engineers need the arguments to find out why the agent sends wrong filters to a search tool. The test environment uses synthetic data, and its traces may store content. Production traces may not. What should you do?

- **A.** Set ENABLE\_INSTRUMENTATION to true in the test environment, and reproduce the wrong filters there.
- **B.** Set ENABLE\_SENSITIVE\_DATA to true in the test environment, and reproduce the wrong filters there.
- **C.** Set ENABLE\_CONSOLE\_EXPORTERS to true in the test environment, and read the arguments in the console output.
- **D.** Set the logger of the framework to the DEBUG level in the test environment, and repeat the wrong calls.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Instrumentation is already enabled by default, which is why the spans exist. This setting doesn't add arguments or other content to them. Reference: <https://learn.microsoft.com/en-us/agent-framework/agents/observability>
- **B.** Function call arguments and results are left out until sensitive-data capture is enabled. In the test environment this content may be stored, and production keeps the default of false. Reference: <https://learn.microsoft.com/en-us/agent-framework/agents/observability>
- **C.** This setting sends the same telemetry to the console. The spans contain no arguments there either while sensitive-data capture is disabled. Reference: <https://learn.microsoft.com/en-us/agent-framework/agents/observability>
- **D.** The log level doesn't control the content of spans. The arguments stay out of the telemetry as long as sensitive-data capture is disabled. Reference: <https://learn.microsoft.com/en-us/agent-framework/agents/observability>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAI-500%208c903b02%5D%20In%20the%20traces%20of%20a%20Python%20agent%20built%20with%20Microsoft%20Agent%20F&exam=AI-500&question=8c903b02>)

</details>

## <a id="q-4fbfd38a"></a>Question 3

*Domain: Develop multi-agent solutions in Azure*

A production agent reaches a knowledge base at low effort through its MCP endpoint. For some test questions, developers need to see which subqueries ran against which source and which source failed. The agent's connection must stay as it is. What should the developers do?

- **A.** Send the test questions to the retrieve action with includeActivity set to true and read the activity array.
- **B.** Send the test questions to the retrieve action with includeReferences set to true and read the references array.
- **C.** Log the complete tool result in the MCP client and read the activity array next to the returned content.
- **D.** Trace the agent and read the subqueries and source errors from the output of the knowledge\_base\_retrieve call.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** The retrieve action can return the activity array with planning, source queries and errors. The developers call it separately with the test questions, so the agent's MCP connection stays unchanged. Reference: <https://learn.microsoft.com/en-us/azure/search/agentic-retrieval-how-to-retrieve>
- **B.** The references array describes the grounding data that was kept, not the subqueries. A source that failed delivers no reference, so the array doesn't show the failure. Reference: <https://learn.microsoft.com/en-us/azure/search/agentic-retrieval-how-to-retrieve>
- **C.** The MCP result holds the grounding content as text and doesn't return separate activity or references arrays. Logging it in full therefore doesn't show the subqueries or the failed source. Reference: <https://learn.microsoft.com/en-us/azure/search/agentic-retrieval-how-to-retrieve>
- **D.** A trace can show the input and output of the tool call. That output is the MCP result, which carries no separate activity data about subqueries and failed sources. Reference: <https://learn.microsoft.com/en-us/azure/search/agentic-retrieval-how-to-retrieve>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAI-500%204fbfd38a%5D%20A%20production%20agent%20reaches%20a%20knowledge%20base%20at%20low%20effort%20th&exam=AI-500&question=4fbfd38a>)

</details>

## <a id="q-e21ae450"></a>Question 4

*Domain: Develop multi-agent solutions in Azure*

A workflow in a running Standard logic app on a Workflow Service Plan is an MCP tool. Its ERP action sometimes fails or times out. The Response action directly after it runs only on success, so the agent gets no useful message. The agent should learn the reason within the same call. All retries and the response fit within the request timeout. What should you change?

- **A.** Add more attempts to the retry policy of the ERP action, so that the workflow reaches the present Response action.
- **B.** Add a Terminate action after the ERP action that sets the run status to Failed and records an error code and message.
- **C.** Add an Application Insights alert that informs the operations team when the ERP action of the workflow has failed.
- **D.** Let the Response action run after the ERP action has succeeded, failed or timed out, and return the result or an error message.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** More attempts can get past a short disturbance. The ERP action can still fail or time out after the last attempt. The Response action, which runs only on success, is then skipped, and the agent receives no reason. Reference: <https://learn.microsoft.com/en-us/azure/logic-apps/error-exception-handling>
- **B.** The Terminate action stops the run and sets the status and the error of the workflow run. It does not create the payload for the response to the request, which is the task of the Response action. Reference: <https://learn.microsoft.com/en-us/azure/logic-apps/logic-apps-workflow-actions-triggers>
- **C.** Run history and Application Insights help operators with diagnosis. The agent, which waits for the result of its tool call, would still not learn the reason within the same call. Reference: <https://learn.microsoft.com/en-us/azure/logic-apps/create-model-context-protocol-server-standard>
- **D.** The runAfter property can be used to return an appropriate error message to the caller. With the statuses Succeeded, Failed and TimedOut for the ERP action, the Response action also runs after an unsuccessful ERP action. The agent gets the message because all steps finish within the request timeout. Reference: <https://learn.microsoft.com/en-us/azure/logic-apps/create-model-context-protocol-server-standard>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAI-500%20e21ae450%5D%20A%20workflow%20in%20a%20running%20Standard%20logic%20app%20on%20a%20Workflow%20Ser&exam=AI-500&question=e21ae450>)

</details>

## <a id="q-c1da9090"></a>Question 5

*Domain: Develop multi-agent solutions in Azure*

An agent on a GPT-5.4 deployment sends 300 requests per minute. All requests share one fixed 4,000-token beginning and one prompt\_cache\_key. The cached\_tokens value shows that part of the requests miss the prompt cache, although the beginning is identical. What should you do?

- **A.** Give each request a new key of its own, so that no key gets more than one request per minute.
- **B.** Remove the key from all requests, so that the service can spread them over its caches freely.
- **C.** Keep the one key for all requests, and send the fixed beginning twice in each of the long prompts.
- **D.** Spread the requests over several keys, and keep each key mapped to the same prompt beginning.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** The rate per key falls, but requests with the same prefix no longer share a key. A stable mapping between keys and prefixes is needed to make hits more likely. Reference: <https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/prompt-caching>
- **B.** Without the key, the hint that helps to route related requests is gone. For high volumes, the guidance is to distribute the requests over several keys. Reference: <https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/prompt-caching>
- **C.** A longer beginning doesn't change the rate of 300 requests per minute for one prefix and key, which can lead to misses. It also adds input tokens to each request. Reference: <https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/prompt-caching>
- **D.** For one combination of prefix and key, more than about 15 requests per minute can lead to misses. Several keys with a stable mapping lower the rate for each combination. Reference: <https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/prompt-caching>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAI-500%20c1da9090%5D%20An%20agent%20on%20a%20GPT-5.4%20deployment%20sends%20300%20requests%20per%20minu&exam=AI-500&question=c1da9090>)

</details>

## <a id="q-8862faed"></a>Question 6

*Domain: Evaluate, optimize, and monitor multi-agent solutions*

A Foundry evaluation sends each question of a generated Simple Q&amp;A dataset to an agent. The builtin.similarity evaluator must then compare the agent's plain text answer with the reference answer in the same dataset row. Which data\_mapping should you configure for the evaluator?

- **A.** {"query": "{{item.query}}", "response": "{{item.ground\_truth}}", "ground\_truth": "{{sample.output\_text}}"}
- **B.** {"query": "{{item.query}}", "response": "{{sample.output\_text}}", "ground\_truth": "{{item.ground\_truth}}"}
- **C.** {"query": "{{item.query}}", "response": "{{sample.output\_text}}", "ground\_truth": "{{item.context}}"}
- **D.** {"query": "{{item.query}}", "response": "{{item.response}}", "ground\_truth": "{{item.ground\_truth}}"}

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** This mapping swaps the two texts. The evaluator would treat the agent's answer as the reference and the reference answer of the dataset as the response under test. Reference: <https://learn.microsoft.com/en-us/azure/foundry/concepts/evaluation-evaluators/textual-similarity-evaluators>
- **B.** Simple Q&amp;A rows contain query and ground\_truth, which are referenced through item. The answer that the agent generates in the run is referenced through sample.output\_text. Reference: <https://learn.microsoft.com/en-us/azure/foundry/observability/how-to/cloud-evaluation-targets>
- **C.** The reference answer of a Simple Q&amp;A row is in the ground\_truth field. The generated dataset has no context field, so this mapping does not supply the reference answer. Reference: <https://learn.microsoft.com/en-us/azure/foundry/observability/how-to/evaluation-dataset-synthetic>
- **D.** A Simple Q&amp;A dataset has the fields query and ground\_truth, but no response. The agent's answer is created during the run, so item.response does not reference it. Reference: <https://learn.microsoft.com/en-us/azure/foundry/observability/how-to/evaluation-dataset-synthetic>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAI-500%208862faed%5D%20A%20Foundry%20evaluation%20sends%20each%20question%20of%20a%20generated%20Simp&exam=AI-500&question=8862faed>)

</details>

## <a id="q-42127076"></a>Question 7

*Domain: Evaluate, optimize, and monitor multi-agent solutions*

During one run, a Python Agent Framework agent calls a small model several times and a reasoning model once. The run took 31 seconds, of which function tools used less than one. You must find out from the trace which single model call took longest. What should you do?

- **A.** Open the execute\_tool spans below the invoke\_agent span and compare their durations.
- **B.** Open the chat spans below the invoke\_agent span and compare their durations.
- **C.** Open the invoke\_agent span and divide its duration according to its token counts.
- **D.** Open the metric gen\_ai.client.operation.duration and read the highest value of the day.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** These spans describe calls to function tools, which account for less than a second of this run. Model calls have their own chat spans. Reference: <https://learn.microsoft.com/en-us/agent-framework/agents/observability>
- **B.** A chat span is created each time the agent calls the chat model, and its name contains the model. Comparing the durations of these spans identifies the single call that used the time. Reference: <https://learn.microsoft.com/en-us/agent-framework/agents/observability>
- **C.** The top-level span holds the totals of the run. Dividing them gives an estimate and does not show how long a single call took. Reference: <https://learn.microsoft.com/en-us/agent-framework/agents/observability>
- **D.** The metric is a histogram over many operations. It does not lead to the individual call in this run. Reference: <https://learn.microsoft.com/en-us/agent-framework/agents/observability>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAI-500%2042127076%5D%20During%20one%20run%2C%20a%20Python%20Agent%20Framework%20agent%20calls%20a%20small&exam=AI-500&question=42127076>)

</details>

## <a id="q-e381e43e"></a>Question 8

*Domain: Secure, govern, and deploy multi-agent solutions*

Eight agents read the same partner API key from Azure Key Vault before each tool call. At peak load, 429 responses from the vault delay the tool calls. The partner API accepts only this key, which is rotated monthly while the agents run. Which design should you use?

- **A.** Give each agent a managed identity, and let it call the partner API with a Microsoft Entra token instead of the key.
- **B.** Keep the key in memory after the first read, and read it from the vault again when the agents are next restarted.
- **C.** Keep the key in memory after the first read, and read it from the vault again when the partner API rejects it.
- **D.** Read the key from the vault before each tool call, and retry a 429 response with exponential back-off.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Direct Microsoft Entra authentication would remove the secret, but the partner API accepts only the key. Reference: <https://learn.microsoft.com/en-us/azure/key-vault/general/overview-throttling>
- **B.** The cache relieves the vault, but the key changes while the agents run. They would keep sending the rejected key until someone restarts them. Reference: <https://learn.microsoft.com/en-us/azure/key-vault/general/overview-throttling>
- **C.** Reuse from memory takes the per-call reads off the vault. Reading the key again when the cached copy stops working picks up the monthly rotation without a restart. Reference: <https://learn.microsoft.com/en-us/azure/key-vault/general/overview-throttling>
- **D.** Back-off is the right reaction to a single 429 response, but the number of reads per tool call stays the same. At peak load, tool calls would still wait for the vault. Reference: <https://learn.microsoft.com/en-us/azure/key-vault/general/overview-throttling>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAI-500%20e381e43e%5D%20Eight%20agents%20read%20the%20same%20partner%20API%20key%20from%20Azure%20Key%20Va&exam=AI-500&question=e381e43e>)

</details>

## <a id="q-2a0005b6"></a>Question 9

*Domain: Secure, govern, and deploy multi-agent solutions*

A Foundry project in West Europe uses Palo Alto Networks Prisma AIRS as a third-party integration on its guardrail. The external checks sometimes time out. The integration points to the product's US endpoint, although a European one is available. The product's detections are required, and the project must stay in its region. What should you change?

- **A.** Move the Foundry project to a US region, so that it is close to the endpoint in use today.
- **B.** Point the integration to the product's European endpoint, with the API key that belongs to it.
- **C.** Store the API key of the US endpoint in a Key Vault that is located in West Europe.
- **D.** Detach the integration from the guardrail, and rely on the harm controls of Foundry instead.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** This would also bring both sides together, but the project must stay in its region. Reference: <https://learn.microsoft.com/en-us/azure/foundry/guardrails/third-party-integrations>
- **B.** The recommendation is to keep the Foundry project and the third-party endpoint in the same region, because different regions can cause higher latency and timeouts. The project stays where it is. Reference: <https://learn.microsoft.com/en-us/azure/foundry/guardrails/third-party-integrations>
- **C.** This changes where the key is stored. The checks would still go to the US endpoint, so the distance that can cause the timeouts remains. Reference: <https://learn.microsoft.com/en-us/azure/foundry/guardrails/third-party-integrations>
- **D.** This removes the external call and its timeouts, but also the product's detections, which are required. Reference: <https://learn.microsoft.com/en-us/azure/foundry/guardrails/third-party-integrations>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAI-500%202a0005b6%5D%20A%20Foundry%20project%20in%20West%20Europe%20uses%20Palo%20Alto%20Networks%20Pri&exam=AI-500&question=2a0005b6>)

</details>

## <a id="q-83ecda3f"></a>Question 10

*Domain: Secure, govern, and deploy multi-agent solutions*

A pipeline deployed a release of a planner agent from test to staging although eleven regression tests had failed. The results were published, but nobody read them. Releases with failed tests must no longer reach staging, and deployments should remain fully automatic. What should you change?

- **A.** Send the test report to the release team, so that a member can read it after each deployment to staging.
- **B.** Make the test results a condition of the transition, so that failed tests stop the deployment to staging.
- **C.** Add a manual approval before staging, in which a release manager reads the results and then starts the stage.
- **D.** Run the regression suite again in staging, so that the pipeline can roll the environment back on failure.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** The report arrives after the deployment. A release with failed tests would still have reached staging. Reference: <https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/considerations/environments>
- **B.** Checks on test results can control the transition between environments automatically, so that failing tests prevent the deployment to the next one. Reference: <https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/considerations/environments>
- **C.** An approver can hold back a faulty release, but each deployment would wait for a person, and deployments should remain fully automatic. Reference: <https://learn.microsoft.com/en-us/azure/devops/pipelines/process/approvals?view=azure-devops>
- **D.** The tests would run after the deployment, so a release with failed tests reaches staging before it is rolled back. Reference: <https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/considerations/environments>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAI-500%2083ecda3f%5D%20A%20pipeline%20deployed%20a%20release%20of%20a%20planner%20agent%20from%20test%20t&exam=AI-500&question=83ecda3f>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Microsoft. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← Azure exams](../README.md) · [All exams](../../README.md)
