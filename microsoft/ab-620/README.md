[← Microsoft exams](../README.md) · [All exams](../../README.md)

# Microsoft AB-620: AI Agent Builder Associate — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [20 more free questions and the full practice exam](<https://nex-arc-learning.com/microsoft/ab-620>)

## <a id="q-ad94e649"></a>Question 1 · ID ad94e649

*Domain: Plan and configure agent solutions*

A Microsoft Copilot Studio topic calls an agent flow that submits a purchase request into a multistage approval. Approvers routinely take a day to respond, but the topic must answer the user within the same conversation turn and must then state exactly where the request stands. The maker cannot keep the conversation waiting for the approval decision. How should the maker design the flow's response and the topic's branching?

- **A.** Return no output parameters at all, and have the topic tell every user that a decision about their request will reach them by email at some later point.
- **B.** Have the Respond to the agent action return an explicit submitted status and a request identifier before the approval stages run, and branch on that status in the topic's Condition node.
- **C.** Return the text of the approval notification that the request generates, and have the topic search that text for the words that name the approver's decision.
- **D.** Place the Respond to the agent action after the approval stages have all completed, so that the topic receives the approver's real decision in the flow's output.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Output parameters on the Respond to the agent action are how a flow returns data to the agent, so a flow that declares none leaves the Action node with no variable for any later node to read. The topic can only send one fixed sentence, which means it cannot state where an individual request stands or branch on anything. Reference: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/advanced-flow-create>
- **B.** A flow used as an agent tool must respond in real time with the Asynchronous response toggle off, and Microsoft documents that actions which need to run longer can be placed after the Respond to the agent action, where they continue to run well beyond the conversation. Returning a status value plus an identifier first therefore lets the flow answer immediately while the approval keeps running, and because that value is one of a known set, the topic's Condition node compares the variable against it and tells the user precisely where the request stands. Reference: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/advanced-flow-create> Reference: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/authoring-using-conditions>
- **C.** The notification is written for the human approver and carries the title, assignee, and details they need to decide, so the decision it eventually reports doesn't exist at the moment the topic must reply. Branching on wording aimed at a person also breaks whenever that wording is edited, which is what a structured status value avoids. Reference: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/flows-advanced-approvals>
- **D.** Approval stages are gate points where the flow pauses and waits for a designated approver to review before it continues, and approvers answer through Teams, Outlook, or the Power Automate portal on their own schedule. A flow used as a tool must respond within the action limit, so a response placed behind a human gate leaves the conversation waiting for a reply it cannot receive in time. Reference: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/flows-advanced-approvals>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAB-620%20ad94e649%5D%20A%20Microsoft%20Copilot%20Studio%20topic%20calls%20an%20agent%20flow%20that%20su&exam=AB-620&question=ad94e649>)

</details>

## <a id="q-d94c5bb0"></a>Question 2 · ID d94c5bb0

*Domain: Plan and configure agent solutions*

A Microsoft Copilot Studio topic calls an agent flow that queries an inventory API. The flow returns the whole API result to the agent as a single text output that holds raw JSON with warehouse, quantity, and restock date fields. Later nodes in the topic must read those fields individually, and the maker wants Power Fx IntelliSense while writing the expressions that use them. What should the maker add after the Action node?

- **A.** A Power Fx formula in a Message node that calls ParseJSON on the returned text and reads the three fields from the result.
- **B.** A Set variable value node that assigns the returned text to a new variable that the maker declares with the record type.
- **C.** A Set variable value node whose Power Fx formula pulls each field out of the returned text by finding its name and taking the characters that follow it.
- **D.** A Parse value node that converts the returned text into a typed record by generating its schema from a sample JSON response.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Without its optional type argument, ParseJSON returns a Dynamic value, and the documentation states that a Dynamic value requires explicit conversion of each field with functions such as Text or Value at the point of use. No typed record variable is produced, so every later node repeats the conversions and none of them gains IntelliSense over the fields. Reference: <https://learn.microsoft.com/en-us/power-platform/power-fx/reference/function-parsejson>
- **B.** A new variable created in a Set variable value node has the type unknown until a value is assigned, and the first assignment sets the type permanently. Assigning JSON text produces a String variable rather than a Record, and the node's To value control only accepts a literal, a variable of the same type, or a Power Fx formula. Reference: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/authoring-variables-about>
- **C.** Power Fx string handling in Copilot Studio covers functions such as Find, Replace and Substitute, Len, and StartsWith, all of which operate on text positions. Slicing a JSON payload that way produces strings that break whenever field order, whitespace, or an optional field changes, and it creates no typed fields, so later nodes still get no IntelliSense and no reliable access. Reference: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/advanced-power-fx>
- **D.** Microsoft describes this exact pattern: an agent calls a flow that calls an API, the entire API result comes back as a string, and the Parse value node converts that string variable into a variable of type Record. You add the node from Variable management, select the variable to parse, choose From Sample Data, select Get Schema from Sample JSON, paste a representative response, and store the result in a new variable. The output variable then has the record type, and the Power Fx editor provides IntelliSense code completion for its fields. Reference: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/authoring-variables>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAB-620%20d94c5bb0%5D%20A%20Microsoft%20Copilot%20Studio%20topic%20calls%20an%20agent%20flow%20that%20qu&exam=AB-620&question=d94c5bb0>)

</details>

## <a id="q-cfe30015"></a>Question 3 · ID cfe30015

*Domain: Integrate and extend agents in Copilot Studio*

A maker adds a REST API tool to a Microsoft Copilot Studio agent that uses generative orchestration. The operation requires three inputs, and the maker does not want to author a topic or hand-build a Question node for each input. Users should be able to request the operation in their own words, and the agent should ask for whatever information it still needs. Each of the tool's inputs already carries a clear description. What should the maker do?

- **A.** Set every input's Fill using option to Custom value and enter a Power Fx formula that supplies the value.
- **B.** Add the API's parameter reference page as a public website knowledge source so users learn the input names.
- **C.** Leave Allow agent to decide dynamically selected and let the orchestrator collect any missing inputs at run time.
- **D.** Author a topic with one Question node for every input, store each answer in a topic variable, and pass those variables into an Add a tool node.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** An overridden input stops the agent asking the user for that value entirely, so all three inputs would carry maker-defined values and users could never supply their own. Overrides suit constants, not values that differ for each request. Reference: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/add-tools-custom-agent>
- **B.** A public website source sends the query to Bing and returns results only from the pages you listed, grounding what the agent says about the API. It supplies no values to the tool's inputs, and expecting users to read documentation and quote parameter names is the opposite of letting them ask in their own words. Reference: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/knowledge-add-public-website>
- **C.** With Allow agent to decide dynamically selected, the orchestrator can choose the tool from its name and description when a user's intent matches. Microsoft documents that the same descriptive information helps the orchestrator generate questions to collect inputs, that each input defaults to Dynamically fill with AI so the agent first tries to extract the value from context and otherwise generates a question, and that as a result you don't need to manually author question nodes to gather the inputs a tool needs. Reference: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/add-tools-custom-agent>
- **D.** This is the classic-mode pattern, where you must author question nodes for any required information. It works but rebuilds by hand exactly what the orchestrator already does at run time, and the requirement is explicitly to avoid authoring a topic and per-input Question nodes. Reference: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/advanced-generative-actions>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAB-620%20cfe30015%5D%20A%20maker%20adds%20a%20REST%20API%20tool%20to%20a%20Microsoft%20Copilot%20Studio%20a&exam=AB-620&question=cfe30015>)

</details>

## <a id="q-304d7f7d"></a>Question 4 · ID 304d7f7d

*Domain: Integrate and extend agents in Copilot Studio*

A maker must extend a Copilot Studio main agent with a Microsoft Fabric data agent that a colleague published in the same tenant. The maker is signed in to Copilot Studio and to Microsoft Fabric with the same account, has read access to the data agent and to its warehouse, and no Fabric connection exists in the environment yet. The main agent already has several tools whose descriptions mention sales data. What sequence should the maker follow on the Agents page?

- **A.** Select Add an agent, choose Microsoft Fabric, create the Fabric connection, select Next, pick the data agent from the list, and adjust its description before adding it.
- **B.** Select Add an agent, choose Agent2Agent, enter the Fabric workspace address as the endpoint URL, and select None for authentication.
- **C.** Select Add an agent, choose New child agent, name it after the Fabric data agent, and enter instructions that describe its warehouse.
- **D.** Select Add an agent, choose Copilot Studio, pick the data agent from the list of agents in the environment, and accept the imported description.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** That is the documented order: from the main agent's Agents page select Add an agent, choose Microsoft Fabric under Connect to an external agent, select or create the Fabric connection, select Next, then choose the desired agent from the list of Fabric data agents you have access to. The final step is to adjust the description so it is more contextual for the main agent, which matters here because existing tools already describe sales data and overlapping descriptions confuse selection. References: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/add-agent-fabric-data-agent> and <https://learn.microsoft.com/en-us/fabric/data-science/data-agent-microsoft-copilot-studio>
- **B.** The Agent2Agent option expects the endpoint used for communication with an agent that implements the A2A protocol, and it reads a name and description from an agent card at the standard .well-known URL. A Fabric workspace address is neither an A2A communication endpoint nor an agent card, and Fabric has its own entry in the wizard. Reference: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/add-agent-agent-to-agent>
- **C.** New child agent creates a lightweight agent inside the main agent with its own name, description, instructions, knowledge, and tools. Describing a warehouse in those instructions establishes no connection to the published Fabric item and no query path into OneLake, so the governed analytics are never reached. Reference: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/add-agent-child-agent>
- **D.** The Copilot Studio option connects another Copilot Studio agent that is in the same environment, is published, and is configured to allow connections, so a Fabric workspace item never appears in that list. That flow also has you control the description locally, because updates on the source agent don't sync into the main agent. Reference: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/add-agent-copilot-studio-agent>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAB-620%20304d7f7d%5D%20A%20maker%20must%20extend%20a%20Copilot%20Studio%20main%20agent%20with%20a%20Micro&exam=AB-620&question=304d7f7d>)

</details>

## <a id="q-7de2f487"></a>Question 5 · ID 7de2f487

*Domain: Test and manage agents*

A team imports a custom solution containing an agent into the production environment. The import fails, and the downloaded log file shows that the solution didn't contain some required components. Reviewing the package, the team finds that the agent calls an agent flow and reads two environment variables, and that neither the workflow nor the variable definitions appear among the solution's objects. What should the team do so that the next attempt imports cleanly?

- **A.** Import the package into production as unmanaged so the missing components are created during the import.
- **B.** In development, add the workflow and the variable definitions with their required objects, then export a new version.
- **C.** Retry the production import with plugin steps and flows disabled, and create the missing flow and variables directly in production.
- **D.** Run the deployment from a pipeline so the missing components are resolved before production is updated.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Importing an unmanaged solution adds the components the package contains in a draft state that you then publish, and it overwrites existing customizations of those components. Nothing about an unmanaged import creates a component the package never held. Reference: <https://learn.microsoft.com/en-us/power-apps/maker/data-platform/import-update-export-solutions>
- **B.** When an agent uses Power Automate flows or environment variables, the corresponding workflows and variable definitions belong in the solution, and you run Advanced and Add required objects on them so their own dependencies travel too. The fix belongs in the source solution, since the most common cause of a failed import is a package missing required components. References: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/authoring-solutions-import-export> and <https://learn.microsoft.com/en-us/power-apps/maker/data-platform/import-update-export-solutions>
- **C.** Authoring components straight in production breaks the ALM golden rules, which state that you don't customize outside a development environment and that solutions are the containers that transport artifacts across environments. Production would then hold components no future deployment reproduces. Reference: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/guidance/alm>
- **D.** Pipelines prevalidate deployments against the target and surface missing dependencies up front, and the exported artifact moves through the stages unchanged with tampering prevented. The pipeline reports the same gap and cannot add a workflow or a variable definition to the solution. Reference: <https://learn.microsoft.com/en-us/power-platform/alm/pipelines>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAB-620%207de2f487%5D%20A%20team%20imports%20a%20custom%20solution%20containing%20an%20agent%20into%20th&exam=AB-620&question=7de2f487>)

</details>

## <a id="q-60326fd9"></a>Question 6 · ID 60326fd9

*Domain: Integrate and extend agents in Copilot Studio*

A maker tests a newly configured computer use tool in Microsoft Copilot Studio. The left panel shows the tool's instructions with a step-by-step log of its reasoning and actions, and the right panel previews the machine. Partway through, the maker sees that the run has opened the wrong customer record and is positioning to overwrite its address fields. The maker must halt every action on the machine at once and then correct the automation. What should the maker do?

- **A.** Sign out of the machine's Windows session from Power Automate, then refine the tool's instructions and retest.
- **B.** Turn off Store logs in Dataverse for the Computer Use feature, then refine the tool's instructions.
- **C.** Select Stop testing, then refine the instructions on the tool's configuration page and run the test again.
- **D.** Turn off the tool with the Enabled toggle on its configuration page, then refine its instructions.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Signing a user out of a lingering Windows session is the documented recovery when a disconnected session on the target machine blocks a run from starting. It is not a control offered during a test, and the automation already executing is the thing that must stop immediately. References: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/troubleshooting-computer-use> and <https://learn.microsoft.com/en-us/microsoft-copilot-studio/computer-use>
- **B.** Store logs in Dataverse is an environment-level logging setting in the Power Platform admin center that is on by default and populates the detailed activity side panel with session replay screenshots and per-action data. Turning it off disables enhanced Dataverse activity details rather than stopping the current run; basic transcript logs and screenshots still remain. Reference: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/monitor-computer-use>
- **C.** The computer use test experience is built for this: while a test is in progress you can select Stop testing to immediately stop all actions on the machine. Microsoft's documented follow-up is that if the result isn't what you expect, you go to the configuration page and refine your instructions, adding more details to improve accuracy, and then test again before the agent is published. Reference: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/computer-use>
- **D.** Turning a tool off blocks the agent from using it while keeping it connected to the agent, so it governs future invocations rather than the session already executing on the machine. The wrong record would still be overwritten while the maker navigates to the toggle and saves. Reference: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/add-tools-custom-agent>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAB-620%2060326fd9%5D%20A%20maker%20tests%20a%20newly%20configured%20computer%20use%20tool%20in%20Micros&exam=AB-620&question=60326fd9>)

</details>

## <a id="q-5a60b8c9"></a>Question 7 · ID 5a60b8c9

*Domain: Integrate and extend agents in Copilot Studio*

A maker inherits an agent in Microsoft Copilot Studio that responds only by matching a user's wording against the trigger phrases of its topics. The maker imports a returns service REST API, writes a detailed description of its operations using the words customers actually use, and adds the tool to the agent. In testing, the agent never calls the returns tool unless a topic calls it. What should the maker do so the description governs when the tool runs?

- **A.** Move the tool's description text into the agent's instructions on the Overview page.
- **B.** In the agent's Settings, under Generative AI, turn on generative orchestration for the agent.
- **C.** Import the returns specification again and complete every blank parameter description.
- **D.** Add the words customers use for returns as trigger phrases on the agent's existing topics.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Instructions guide an agent that is already planning across its tools and knowledge, and Microsoft notes you don't need to define the available tools in them. Under classic orchestration there is no such planning step, so relocating the text changes nothing. Reference: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/guidance/generative-mode-guidance>
- **B.** The behavior described is classic orchestration, in which the agent selects topics by matching a query against trigger phrases and tools can only be called explicitly from within a topic. Description-driven tool selection is a generative orchestration capability: with it turned on, the agent can choose to call tools based on their name and description, and can combine tools, topics, knowledge, and other agents in one response. You switch modes on the agent's Settings page, in the Generative AI section under Orchestration. Reference: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/advanced-generative-actions>
- **C.** Parameter descriptions define what individual input and output values are used for and are already required before the wizard proceeds. Rebuilding the tool produces the same artifact under the same orchestration mode, which still calls tools only from topics. Reference: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/agent-extend-action-rest-api>
- **D.** Trigger phrases route a user to a topic; they never cause a tool to run. The agent would enter a topic that has no call to the returns tool, so the imported operations remain unreachable outside an authored call. Reference: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/advanced-generative-actions>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAB-620%205a60b8c9%5D%20A%20maker%20inherits%20an%20agent%20in%20Microsoft%20Copilot%20Studio%20that%20r&exam=AB-620&question=5a60b8c9>)

</details>

## <a id="q-e0e605fa"></a>Question 8 · ID e0e605fa

*Domain: Plan and configure agent solutions*

Litware runs a Microsoft Copilot Studio agent on its public website, and the agent already reaches the Escalate system topic when a request exceeds what it may safely handle. Those requests must reach human specialists who work in Litware's own contact center product, which is not a Microsoft product but exposes documented APIs and an SDK. The specialist who picks up a case must receive the conversation transcript and the context the agent collected. Litware accepts that development work is required. Which approach should you use?

- **A.** Add the contact center product as a connector tool so the agent creates a case in it.
- **B.** Build a custom handoff adapter that consumes the agent's handoff event over Direct Line.
- **C.** Publish the agent to the Direct Line channel and read the conversation transcripts in Dataverse.
- **D.** Add the contact center product as a Model Context Protocol server tool.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** A connector tool lets the agent call an external API to pull in data or carry out an action, and the orchestrator decides when to invoke it from the tool's description. Creating a record is a transactional call that returns outputs to the agent; the conversation stays with the agent, so no specialist joins it and nothing hands over the transcript. Reference: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/add-tools-custom-agent>
- **B.** Microsoft documents that with some custom development you can hand off to any engagement hub that can interact programmatically through APIs or an SDK. Handoff currently supports only Direct Line: on handoff the agent raises a handoff.initiate event activity, and the adapter parses that activity to read the transcript attachment and the handoff context before routing the escalated conversation to an available human. That is what delivers the conversation and its collected context to the specialist. Reference: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/configure-generic-handoff>
- **C.** Conversation transcripts can be downloaded a few minutes after a conversation times out, session details and transcripts are retained for the last 28 days, and it can take up to an hour for related data to appear. That is retrospective reporting of finished sessions, so a specialist could read what happened but could never resume the conversation the customer is still in. Reference: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/analytics-overview>
- **D.** An MCP server is added as a tool so the agent can reach the tools and resources that the server publishes, which are functions the model calls and file-like data it reads. Copilot Studio treats it as a tool and data integration, so it gives the agent more to call rather than moving the live conversation and its context to a person. Reference: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/add-tools-custom-agent>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAB-620%20e0e605fa%5D%20Litware%20runs%20a%20Microsoft%20Copilot%20Studio%20agent%20on%20its%20public%20&exam=AB-620&question=e0e605fa>)

</details>

## <a id="q-c4136a8c"></a>Question 9 · ID c4136a8c

*Domain: Plan and configure agent solutions*

A managed Power Platform environment sends its flow telemetry to an Application Insights resource that several teams share. An existing alert rule on failed requests fires whenever any flow in that resource fails, so the operations team has learned to ignore its notifications entirely. The team must be paged only when runs of one business-critical flow in that environment fail, and the page must reach the team's own action group. What should you do?

- **A.** Ask the flow's owner to forward the per-run failure alert emails to the operations team's shared mailbox.
- **B.** Change the existing rule's signal to dependency call failures so that it reports action and trigger errors instead.
- **C.** Raise the threshold on the existing failed requests alert rule so that it fires only after a much larger number of failures occurs.
- **D.** Create a new alert rule whose condition is a custom log search that filters failed runs down to that flow's identifier and its environment identifier.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Per-run failure alerts reach only the flow's owner and co-owners, are sent only when the root cause matches a known issue with a specific fix, and are suppressed for the same flow during a cooldown period after one is sent. Forwarding therefore delivers nothing on most failures and never respects a threshold the team sets. Reference: <https://learn.microsoft.com/en-us/power-automate/understand-flow-failure-notifications>
- **B.** Cloud flow triggers and actions map to the Dependency calls signal, so this reports failures of individual steps rather than of runs, and it still covers every flow whose telemetry lands in the shared resource. Swapping the signal narrows nothing down to one flow. Reference: <https://learn.microsoft.com/en-us/power-platform/admin/app-insights-cloud-flow>
- **C.** The existing rule counts failed requests across the whole Application Insights instance, so a higher threshold still mixes every team's flows together and can be reached without the business-critical flow failing once. It also makes the shared rule less sensitive for the other teams that depend on it. Reference: <https://learn.microsoft.com/en-us/power-platform/admin/app-insights-cloud-flow>
- **D.** Out-of-the-box alerts track errors at the Application Insights instance level, and Microsoft's remedy when you want to restrict alerting to a specific environment or a specific set of flows is a Custom log search condition on the alert rule. The documented sample filters the requests table, which holds cloud flow runs, by the environment identifier and the flow identifier where the run did not succeed, and the rule is then bound to the action group that carries the notification. References: <https://learn.microsoft.com/en-us/power-platform/admin/app-insights-cloud-flow> and <https://learn.microsoft.com/en-us/power-automate/guidance/coding-guidelines/monitoring-and-alerting>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAB-620%20c4136a8c%5D%20A%20managed%20Power%20Platform%20environment%20sends%20its%20flow%20telemetr&exam=AB-620&question=c4136a8c>)

</details>

## <a id="q-2818dbc5"></a>Question 10 · ID 2818dbc5

*Domain: Test and manage agents*

A team develops an agent in Microsoft Copilot Studio in a sandbox environment. To stop makers from editing components, one of them changed the custom solution that contains the agent into a managed solution. The team now needs to move the agent to the test environment and finds that Export solution is no longer offered for that solution. Releases must keep flowing out of this same development environment in the future. You need to restore the team's ability to transport the agent. What should you do?

- **A.** Remove the unmanaged layer from the agent, and then export the managed solution again.
- **B.** Ask an administrator to grant the System Customizer security role so that Export solution becomes available.
- **C.** Create a new solution in the development environment, add the agent to it, and export that solution.
- **D.** Deploy the managed solution to test with a Power Platform pipeline, and then export it from the test environment.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Removing an unmanaged layer is the documented way to discard local edits that sit on top of a managed agent, reached through the agent's Advanced menu and See solution layers. It changes which layer wins at runtime and never converts a managed solution back into an exportable one. Reference: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/authoring-solutions-overview>
- **B.** System Customizer is the minimum role for using solution export and import at all. The command is unavailable because the solution is managed, and no security role makes a managed solution exportable. Reference: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/authoring-solutions-import-export>
- **C.** Copilot Studio's export prerequisites state that a solution is unmanaged when you create it, and that if you change it to a managed solution you can't export it and you need to create a new solution. The recovery is therefore a fresh unmanaged solution: create it in the solution explorer, use Add existing &gt; Agent to put the agent in it, and export from there. Reference: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/authoring-solutions-import-export>
- **D.** Pipelines can't be viewed or run from the default solution, from managed solutions, or in target environments, so no pipeline is available for this solution. Exporting from a downstream environment also inverts the ALM golden rules, which keep authoring and packaging in the development environment. Reference: <https://learn.microsoft.com/en-us/power-platform/alm/pipelines>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAB-620%202818dbc5%5D%20A%20team%20develops%20an%20agent%20in%20Microsoft%20Copilot%20Studio%20in%20a%20sa&exam=AB-620&question=2818dbc5>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Microsoft. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← Microsoft exams](../README.md) · [All exams](../../README.md)
