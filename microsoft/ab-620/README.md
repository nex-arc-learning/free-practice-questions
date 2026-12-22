[← Microsoft exams](../README.md) · [All exams](../../README.md)

# Microsoft AB-620: AI Agent Builder Associate — Free Practice Questions

10 sample questions from our full practice exam, with answers and explanations. [20 more free questions and the full practice exam](<https://nex-arc-learning.com/microsoft/ab-620>)

## <a id="q-13a4094e"></a>Question 1

*Domain: Plan and configure agent solutions*

You have a Copilot Studio agent named Agent1 that is powered by the Microsoft Copilot harness and runs in Environment1. You plan to pass warranty requests from Agent1 to another Copilot Studio agent. The following agents can handle warranty requests, and all of them are shared with you: WarrantyAgentA: Microsoft Copilot harness, Environment1, published, available to connect. WarrantyAgentB: standard harness, Environment1, published. WarrantyAgentC: Microsoft Copilot harness, Environment2, published, available to connect. WarrantyAgentD: Microsoft Copilot harness, Environment1, not published. Which agent can you add to Agent1 as a connected agent without further changes?

- **A.** WarrantyAgentB
- **B.** WarrantyAgentD
- **C.** WarrantyAgentA
- **D.** WarrantyAgentC

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** The other Copilot Studio agent must be powered by the Microsoft Copilot harness. WarrantyAgentB runs on the standard harness, so it doesn't meet this prerequisite. Reference: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/add-agent-connected>
- **B.** The other agent must be published and configured as available to connect. WarrantyAgentD isn't published, so a change is needed before you can add it. Reference: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/add-agent-connected>
- **C.** WarrantyAgentA meets every prerequisite: it runs on the Microsoft Copilot harness in the same environment as Agent1, it's published and available to connect, and it's shared with you. Reference: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/add-agent-connected>
- **D.** The other Copilot Studio agent must be in the same environment as the agent that calls it. WarrantyAgentC is in Environment2, while Agent1 runs in Environment1. Reference: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/add-agent-connected>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAB-620%2013a4094e%5D%20You%20have%20a%20Copilot%20Studio%20agent%20named%20Agent1%20that%20is%20powered&exam=AB-620&question=13a4094e>)

</details>

## <a id="q-43bc5f4b"></a>Question 2

*Domain: Integrate and extend agents in Copilot Studio*

A Copilot Studio agent uses a synced Copilot connector as knowledge. The connection is set to only people with access to the data source. An administrator opens a contract in the index browser and uses Check user access for User1. User1 belongs to two groups that are listed for the contract. The group Sales is allowed to view the contract, and the group Contractors is denied. You need to determine whether User1 can get the contract through the index. What should you conclude?

- **A.** User1 can view the contract, because one allowed group is enough.
- **B.** User1 can't view the contract, because one denied group is enough.
- **C.** User1 can view the contract, because the connection ignores groups.
- **D.** User1 can't view the contract, because users must be listed individually.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** An allowed group isn't enough when the user also belongs to a denied group. The denial revokes the overall permission. References: <https://learn.microsoft.com/en-us/microsoft-365/copilot/connectors/indexed-content>
- **B.** If the user is denied access through any of the groups, the overall permission to view the item is revoked. The allowed group Sales doesn't change that. References: <https://learn.microsoft.com/en-us/microsoft-365/copilot/connectors/indexed-content>
- **C.** Specific permissions aren't enforced when a connection allows everyone. This connection is set to only people with access, so the groups count. References: <https://learn.microsoft.com/en-us/microsoft-365/copilot/connectors/indexed-content>
- **D.** The index browser shows both individual users and groups. Users can get access through an allowed group, but here a denied group revokes it. References: <https://learn.microsoft.com/en-us/microsoft-365/copilot/connectors/indexed-content>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAB-620%2043bc5f4b%5D%20A%20Copilot%20Studio%20agent%20uses%20a%20synced%20Copilot%20connector%20as%20kn&exam=AB-620&question=43bc5f4b>)

</details>

## <a id="q-353450e2"></a>Question 3

*Domain: Integrate and extend agents in Copilot Studio*

You have a Power Platform environment that contains Agent1, a Copilot Studio agent powered by the Microsoft Copilot harness. Agent1 already has many connectors and workflows. A colleague wants to attach three more MCP servers to Agent1 and assumes that MCP servers are free of any allowance because they run outside Copilot Studio. Before you agree to the plan, you need to tell the colleague which limit of Agent1 each additional MCP server counts against. Which limit should you name?

- **A.** The number of agents that Agent1 can call
- **B.** The total number of tools that Agent1 can host
- **C.** The number of sources that Agent1 can search
- **D.** The size of the files that Agent1 can create

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Connected agents take over delegated tasks and are a separate component. The documentation counts an MCP server as a tool of the agent, not as a connected agent. References: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/tools-overview>
- **B.** MCP servers count against the total number of tools that an agent can host. They share this allowance with the other tools of Agent1, although the servers run elsewhere. References: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/tools-overview>
- **C.** Knowledge sources give the agent content to search. An MCP server is attached as a tool and counts against the number of tools. References: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/tools-overview>
- **D.** The 10 MB cap applies to each file that the agent creates during a turn. Attaching an MCP server doesn't use up any of it. References: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/tools-overview>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAB-620%20353450e2%5D%20You%20have%20a%20Power%20Platform%20environment%20that%20contains%20Agent1%2C%20&exam=AB-620&question=353450e2>)

</details>

## <a id="q-88f49dba"></a>Question 4

*Domain: Test and manage agents*

You have a Microsoft Copilot Studio agent named Agent1 that uses the standard harness. Customers give an order number at the start of a session. Two messages later, they ask about the delivery date without repeating the number. In production, Agent1 sometimes asks for the order number again. You need to test whether Agent1 still uses the number at that point. All of the tests must run together as one agent evaluation, and the delivery question must stay worded as customers ask it. What should you create?

- **A.** A test chat session in which a tester types the messages of a customer
- **B.** A conversation test set whose cases also include the earlier messages
- **C.** A single response test set whose questions state the order number
- **D.** A single response test set whose cases follow the order of the session

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** The test chat allows a full session with several messages, but a tester enters them one at a time. The tests have to run together as one agent evaluation. Reference: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/analytics-agent-evaluation-intro>
- **B.** A conversation test case holds several messages, so the order number from the start is part of the context when the delivery question follows. Conversational evaluations can show whether an agent maintains context. Reference: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/analytics-agent-evaluation-multi-turn>
- **C.** If the question repeats the number, Agent1 can answer it without the earlier messages. That also changes the wording that customers use, which has to stay as it is. Reference: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/analytics-agent-evaluation-create>
- **D.** A single response evaluation tests one unconnected question at a time. The order of the cases doesn't give the delivery question the order number from an earlier case. Reference: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/analytics-agent-evaluation-create>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAB-620%2088f49dba%5D%20You%20have%20a%20Microsoft%20Copilot%20Studio%20agent%20named%20Agent1%20that%20&exam=AB-620&question=88f49dba>)

</details>

## <a id="q-51c9b62e"></a>Question 5

*Domain: Test and manage agents*

You have a Copilot Studio agent named Agent1. A language model grader with an editable rubric evaluates its replies. In one test case, the grader fails a reply because it "doesn't mention the return policy." The reply states the return policy clearly. You review the other 45 verdicts of the run and find that all of them are correct. You need to reduce the risk that this error recurs. The language model grader must remain in use for this test set. What should you do?

- **A.** Add examples of acceptable and unacceptable replies to the rubric.
- **B.** Add an instruction to Agent1 to state the return policy twice.
- **C.** Remove the test case from the set, and keep the rubric as it is.
- **D.** Audit ten or more verdicts for a pattern before you act on it.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** The grader invented a reason in a single case. For such an isolated factual error, Microsoft recommends to review the rubric and to add specific acceptable or unacceptable examples. References: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/guidance/evaluation-triage-remediation>
- **B.** The reply already states the return policy, so Agent1 behaves correctly. A change to the agent would adapt it to an error of the grader. References: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/guidance/evaluation-triage-remediation>
- **C.** The test case and the reply are valid. Without the case, the grader keeps the same rubric and can make the same error with another reply. References: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/guidance/evaluation-triage-remediation>
- **D.** An audit for a pattern fits a systematic bias. You already reviewed the other 45 verdicts and found no further error, so the fault is isolated. References: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/guidance/evaluation-triage-remediation>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAB-620%2051c9b62e%5D%20You%20have%20a%20Copilot%20Studio%20agent%20named%20Agent1.%20A%20language%20mod&exam=AB-620&question=51c9b62e>)

</details>

## <a id="q-ea317437"></a>Question 6

*Domain: Test and manage agents*

You have a Copilot Studio agent named Agent1 with an evaluation set of 100 test cases. A language model grades the responses. The set scores 90 percent on Monday and 87 percent on Tuesday. The configuration of Agent1, its model, its knowledge sources and the evaluation set are unchanged, and all dependencies were healthy. A colleague suspects a regression and asks you to act on it. You need to respond in proportion to the size of the difference. What should you do?

- **A.** Treat the difference as normal variance.
- **B.** Start a root cause analysis of Agent1.
- **C.** Recalibrate the grader before the next run.
- **D.** Restore an earlier version of the instructions.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** A variance of up to 5 percent between runs is normal for language model graders. A difference of 3 points with an unchanged agent gives no reason to intervene. References: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/guidance/evaluation-triage-readiness>
- **B.** Nothing in Agent1 or its environment changed, and the difference lies within the normal range. It doesn't indicate a regression that would justify the analysis. References: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/guidance/evaluation-triage-readiness>
- **C.** The reliability of the grader becomes the first question when runs differ by more than 10 percent. A difference of 3 points is well below this. References: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/guidance/evaluation-triage-readiness>
- **D.** The instructions are the same in both runs, so restoring an earlier version doesn't address the difference. It would introduce a change without a finding. References: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/guidance/evaluation-triage-readiness>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAB-620%20ea317437%5D%20You%20have%20a%20Copilot%20Studio%20agent%20named%20Agent1%20with%20an%20evaluat&exam=AB-620&question=ea317437>)

</details>

## <a id="q-242d938b"></a>Question 7

*Domain: Test and manage agents*

Monitoring over the last two months documents that a Copilot Studio agent named Agent1 in production often skips steps that its instructions require. You reviewed the instructions, the knowledge sources, and the tool descriptions, and they are clear and correct. The current model isn't scheduled for retirement. Another supported model can be selected for Agent1. You need to respond to the documented gap in this quarter, and production users must not be exposed to an untested model. What should you do?

- **A.** Select the other model in production, and continue the monitoring.
- **B.** Wait with the evaluation until the current model is to be retired.
- **C.** Evaluate the other model in a nonproduction copy of Agent1.
- **D.** Rewrite the tool descriptions, and keep the current model for now.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** This exposes production users to an untested model. The candidate has to be compared with the current model before the change. References: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/guidance/manage-agent-model-migration>
- **B.** A retirement isn't the only reason to evaluate a model. No retirement is scheduled, so the gap wouldn't be addressed in this quarter. References: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/guidance/manage-agent-model-upgrade>
- **C.** A production gap that monitoring documents, such as failures to follow instructions, is a good reason to evaluate a candidate. The other causes were already ruled out, and the nonproduction copy keeps the untested model away from users. References: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/guidance/manage-agent-model-upgrade>
- **D.** The review found the tool descriptions clear and correct. Rewriting them doesn't respond to skipped steps in the instructions. References: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/guidance/manage-agent-model-upgrade>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAB-620%20242d938b%5D%20Monitoring%20over%20the%20last%20two%20months%20documents%20that%20a%20Copilot&exam=AB-620&question=242d938b>)

</details>

## <a id="q-210dca74"></a>Question 8

*Domain: Test and manage agents*

You have a development environment that contains an unmanaged solution named Solution1. Solution1 contains a Copilot Studio agent. You export Solution1 as managed for the next release. The agent is already in use in production. You need to check the managed version before the release. The check must meet the following requirements: The unmanaged Solution1 stays in development for ongoing work. Production isn't changed before the check is complete. Where should you import the managed file?

- **A.** Into production, outside the hours in which the agent is used
- **B.** Into the development environment, after you delete the unmanaged Solution1
- **C.** Into the development environment, next to the unmanaged Solution1
- **D.** Into a separate environment that doesn't contain the unmanaged Solution1

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** The import would change production before the check is complete, which the requirements rule out. References: <https://learn.microsoft.com/en-us/training/modules/implement-alm-agents-power-platform/3-package-agents-solutions>
- **B.** Deleting the unmanaged Solution1 breaks the requirement that it stays in development for ongoing work. References: <https://learn.microsoft.com/en-us/training/modules/implement-alm-agents-power-platform/3-package-agents-solutions>
- **C.** This import isn't possible. The development environment holds the unmanaged solution from which the managed file was exported. References: <https://learn.microsoft.com/en-us/training/modules/implement-alm-agents-power-platform/3-package-agents-solutions>
- **D.** A managed solution can't be imported into the environment that holds the unmanaged solution it came from. A separate environment allows the check and leaves development and production unchanged. References: <https://learn.microsoft.com/en-us/training/modules/implement-alm-agents-power-platform/3-package-agents-solutions>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAB-620%20210dca74%5D%20You%20have%20a%20development%20environment%20that%20contains%20an%20unmanage&exam=AB-620&question=210dca74>)

</details>

## <a id="q-76ccce62"></a>Question 9

*Domain: Test and manage agents*

You have an unmanaged solution that contains a cloud flow named Flow1. Flow1 reads a table through the SQL Server connector. Its connection reference points to a connection that uses basic SQL authentication. The read action takes the server and the database from the settings of this connection, and neither name is entered in the action. Production uses a different server and a different database, but the table has the same name. You have a SQL login for the production database. You need to provide the names of the production server and database when you deploy the solution. Flow1 must not be edited for the deployment. Where should you provide the two names?

- **A.** In two Data source variables that are set during the import
- **B.** In the production connection that the connection reference uses
- **C.** In the read action of Flow1, as explicit server and database names
- **D.** In one JSON variable that stores both names for each environment

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Separate variables for server and database are used with Microsoft Entra connections. With basic SQL authentication, the connection already contains both names. References: <https://learn.microsoft.com/en-us/power-apps/maker/data-platform/environmentvariables>
- **B.** With basic SQL authentication, server and database are entered when the connection is created and come from that connection. No environment variables are added for them. References: <https://learn.microsoft.com/en-us/power-apps/maker/data-platform/environmentvariables>, <https://learn.microsoft.com/en-us/training/modules/implement-alm-agents-power-platform/4-configure-environment-variables-connection-references>
- **C.** Flow1 would have to be edited, which the requirements rule out. Names that are fixed in the action would also have to change with each environment. References: <https://learn.microsoft.com/en-us/training/modules/implement-alm-agents-power-platform/4-configure-environment-variables-connection-references>
- **D.** The read action takes both names from the connection. A variable that no action reads wouldn't change the server or the database that Flow1 uses. References: <https://learn.microsoft.com/en-us/training/modules/implement-alm-agents-power-platform/4-configure-environment-variables-connection-references>, <https://learn.microsoft.com/en-us/power-apps/maker/data-platform/environmentvariables>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAB-620%2076ccce62%5D%20You%20have%20an%20unmanaged%20solution%20that%20contains%20a%20cloud%20flow%20na&exam=AB-620&question=76ccce62>)

</details>

## <a id="q-2dba1ae2"></a>Question 10

*Domain: Test and manage agents*

You have a pipeline in Power Platform named Pipeline1. It deployed a managed solution named Solution1 to production. Solution1 contains a Copilot Studio agent and a cloud flow named Flow1. A support engineer edited an action of Flow1 directly in production. The edit created an unmanaged layer on Flow1. You change the same action in development and plan to deploy a new version of Solution1 by using Pipeline1. You need to predict the behavior of Flow1 in production after a successful deployment. Nobody removes the unmanaged layer. What should you expect?

- **A.** The direct edit still applies, because Pipeline1 skips flows that already exist.
- **B.** The direct edit still applies, because Pipeline1 doesn't overwrite customizations.
- **C.** The new version applies, because the latest import takes precedence.
- **D.** The new version applies, because an upgrade removes the unmanaged layer.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** The outcome is right, but the reason is wrong. The new version of Flow1 is imported into the managed layer, while the unmanaged layer above it is left in place. References: <https://learn.microsoft.com/en-us/power-apps/maker/data-platform/solution-layers>
- **B.** The default import behavior of pipelines is an upgrade without overwriting customizations. The unmanaged layer stays above the managed layer, so the direct edit remains in effect. References: <https://learn.microsoft.com/en-us/power-platform/alm/pipelines>
- **C.** The unmanaged layer is above the managed layers and takes effect at runtime. A newer managed version doesn't change this order. References: <https://learn.microsoft.com/en-us/power-apps/maker/data-platform/solution-layers>
- **D.** Overwriting unmanaged customizations is a separate option of an import. Pipelines upgrade the solution without this option. References: <https://learn.microsoft.com/en-us/power-platform/alm/pipelines>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAB-620%202dba1ae2%5D%20You%20have%20a%20pipeline%20in%20Power%20Platform%20named%20Pipeline1.%20It%20de&exam=AB-620&question=2dba1ae2>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Microsoft. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← Microsoft exams](../README.md) · [All exams](../../README.md)
