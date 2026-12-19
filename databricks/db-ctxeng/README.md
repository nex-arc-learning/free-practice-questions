[← Databricks exams](../README.md) · [All exams](../../README.md)

# Databricks DB-CTXENG: Context Engineer Associate — Free Practice Questions

10 sample questions from our full practice exam, with answers and explanations. [20 more free questions and the full practice exam](<https://nex-arc-learning.com/databricks/db-ctxeng>)

## <a id="q-f33f68aa"></a>Question 1

*Domain: Foundations of Context Engineering*

A context engineer reviews a Databricks FinOps advisor agent that workspace admins revisit weekly, expecting it to recall budget thresholds agreed in earlier conversations. Answers must reproduce the exact threshold figures admins quote. Sessions peak near 70,000 tokens on a 1M-token model. A shared template enabled compaction at 50,000 tokens, tool-result clearing at 40,000 tokens, and Lakebase-backed agent memory. MLflow traces show compaction firing in most sessions and repeated calls to a rate-limited billing API for queries already answered that session. Which configuration should the engineer deploy?

- **A.** Keep the Lakebase-backed agent memory and turn off compaction and clearing, so sessions stay unsummarized while saved agreements still carry over
- **B.** Keep compaction and memory and turn off clearing, so earlier billing-query results stay available while the summary bounds the window
- **C.** Keep clearing and memory and turn off compaction, so older turns stay verbatim while stale query results still leave the window
- **D.** Keep compaction and clearing and turn off memory, so each session's window stays bounded by the summary and placeholder text

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct. Agent memory stores durable facts that an agent recalls in later, separate conversations, which the admins rely on, so it stays. The cookbook advises skipping compaction when sessions stay under the context limit, because it is lossy, and skipping clearing when the agent needs past tool results, because cleared results must be re-fetched and re-calling a rate-limited API can be costly. References: <https://docs.databricks.com/aws/en/agents/custom-agents/stateful-agents> and <https://platform.claude.com/cookbook/tool-use-context-engineering-context-engineering-tools>
- **B.** Incorrect. A 50,000-token trigger still fires in sessions that peak near 70,000 tokens, and the API then continues from a summary in place of the older content. The cookbook notes that a summary may drop specific numbers, such as the quoted thresholds, and that skipping compaction suits sessions that stay under the limit. References: <https://platform.claude.com/docs/en/build-with-claude/compaction-threshold> and <https://platform.claude.com/cookbook/tool-use-context-engineering-context-engineering-tools>
- **C.** Incorrect. Clearing replaces old tool results with placeholder text, so the agent must call the tool again to see one, and the cookbook notes that re-calling a rate-limited or slow API can be costly. The repeated billing-API calls in the traces are consistent with that cost, in sessions far below the window. References: <https://platform.claude.com/docs/en/build-with-claude/context-editing> and <https://platform.claude.com/cookbook/tool-use-context-engineering-context-engineering-tools>
- **D.** Incorrect. Clearing and compaction both operate on the current context, and the cookbook notes that neither helps when a new session starts with an empty window. Agent memory is what carries durable facts into later, separate conversations, so the agreed thresholds would be lost between visits. References: <https://platform.claude.com/cookbook/tool-use-context-engineering-context-engineering-tools> and <https://docs.databricks.com/aws/en/agents/custom-agents/stateful-agents>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDB-CTXENG%20f33f68aa%5D%20A%20context%20engineer%20reviews%20a%20Databricks%20FinOps%20advisor%20agent&exam=DB-CTXENG&question=f33f68aa>)

</details>

## <a id="q-6ec213f3"></a>Question 2

*Domain: Foundations of Context Engineering*

A context engineer reviews an HR assistant built as an MCP-based agent on Databricks. The policy corpus holds 4,200 documents, roughly 2.6 million tokens, and already sits in a Databricks AI Search (formerly Vector Search) index that uses Databricks-managed embeddings. The current draft concatenates the 300 most-read policies into the system prompt, and answer quality drops on long conversations even though most turns cite only one or two policies. Which change best reduces context window pressure before compaction becomes necessary?

- **A.** Move the agent to a model with a larger context window and preload the full 4,200-document corpus, letting every policy stay available on every turn.
- **B.** Stop preloading policies and connect the agent to the AI Search MCP server for the managed-embedding index, letting policy text enter the window only on turns where it searches.
- **C.** Keep the 300 preloaded policies in the system prompt and enable compaction with a lower trigger, letting summaries absorb the policy text as conversations grow longer.
- **D.** Keep the 300 preloaded policies and enable tool-result clearing with a low trigger, letting older retrieved content be replaced with placeholders during long sessions.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Incorrect. More context is not automatically better: as token count grows, accuracy and recall degrade, so pushing 2.6 million tokens of policy into the window works against the quality problem the team already sees. Reference: <https://platform.claude.com/docs/en/build-with-claude/context-windows>
- **B.** Correct. The AI Search MCP server gives an agent semantic search over an AI Search index that uses Databricks-managed embeddings, so policy text is fetched just in time instead of occupying the system prompt on every turn. Curating what sits in the window matters because accuracy and recall degrade as token count grows. References: <https://docs.databricks.com/aws/en/agents/mcp-tools/ai-search> and <https://platform.claude.com/docs/en/build-with-claude/context-windows>
- **C.** Incorrect. Compaction replaces older conversation turns with a summary; the preloaded policies in the system prompt are sent again on every turn, so the standing pressure from the preload remains and summaries also lose specifics. References: <https://platform.claude.com/docs/en/build-with-claude/compaction> and <https://platform.claude.com/cookbook/tool-use-context-engineering-context-engineering-tools>
- **D.** Incorrect. Clearing replaces tool\_result blocks and leaves everything else untouched; policies concatenated into the system prompt are not tool results, so clearing never removes them from the window. References: <https://platform.claude.com/cookbook/tool-use-context-engineering-context-engineering-tools> and <https://platform.claude.com/docs/en/build-with-claude/context-editing>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDB-CTXENG%206ec213f3%5D%20A%20context%20engineer%20reviews%20an%20HR%20assistant%20built%20as%20an%20MCP-b&exam=DB-CTXENG&question=6ec213f3>)

</details>

## <a id="q-71195641"></a>Question 3

*Domain: Foundations of Context Engineering*

A context engineer at a consulting firm is building a Databricks agent that reads project channel threads in Slack and posts a daily status summary back to each channel. Every consultant must act through their own Slack account so the agent sees only channels that person can access. The platform team will not run, patch, or scale any server process for this integration, and Databricks Apps capacity is reserved for other projects. Which approach should the engineer use to give the agent its Slack tools?

- **A.** Connect the agent to the Databricks-provided system.ai.slack MCP, and have each consultant complete a one-time Slack sign-in when a tool first needs it.
- **B.** Give the agent the system.ai.sandbox MCP and have it run Python code that calls the Slack Web API to read threads and post summaries.
- **C.** Write a Unity Catalog function that calls http\_request through a Slack connection of the User-to-Machine Per User type, and expose it to the agent as a tool.
- **D.** Build a custom MCP server from the Databricks Apps MCP Server (OpenAPI) template, using a Slack OpenAPI specification and an HTTP connection holding the credentials.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Databricks-provided MCPs in the system.ai schema need no server to host or register, and for external services such as system.ai.slack each user signs in to the provider with their own account the first time a tool needs it. If the Slack workspace requires app approval, a Slack Workspace Owner or app manager must first approve the Databricks Genie app, including its Send messages on a user's behalf permission (chat:write), so the connector can post; a user who signed in before that approval signs in again. References: <https://docs.databricks.com/aws/en/agents/mcp-tools/built-in-mcp-services> and <https://docs.databricks.com/aws/en/agents/mcp-tools/connected-app-setup>
- **B.** system.ai.sandbox runs Python or shell code in an isolated environment, but network egress from it isn't guaranteed, and Databricks advises against relying on sandbox code that calls external APIs. Reference: <https://docs.databricks.com/aws/en/agents/mcp-tools/built-in-mcp-services>
- **C.** Unity Catalog functions that wrap http\_request are the legacy approach and no longer the recommended way to reach external services, and SQL access with http\_request is blocked for the User-to-Machine Per User connection type. Reference: <https://docs.databricks.com/aws/en/agents/mcp-tools/rest-api-proxy>
- **D.** A custom MCP server is built and run as a Databricks Apps app, so it needs the reserved Apps capacity and leaves the team operating a server, while Slack is already offered as a Databricks-provided MCP that needs no hosting. References: <https://docs.databricks.com/aws/en/agents/mcp-tools/custom-mcp> and <https://docs.databricks.com/aws/en/agents/mcp-tools/>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDB-CTXENG%2071195641%5D%20A%20context%20engineer%20at%20a%20consulting%20firm%20is%20building%20a%20Databr&exam=DB-CTXENG&question=71195641>)

</details>

## <a id="q-4a1406f6"></a>Question 4

*Domain: Foundations of Context Engineering*

A context engineer builds a Databricks research agent whose Databricks AI Search retrieval tool returns policy passages as tool results to a Databricks-hosted Claude model. To control formatting, the tool's code appends 'Answer in three bullet points and cite each passage ID' to the end of every result it returns. Traces show the model ignoring that line, and in some turns noting that the retrieved content contained an instruction it would not follow. Which change should the engineer make?

- **A.** Move the formatting line to the start of each tool result so that the model reads it before the passages that follow it.
- **B.** Shorten each returned passage so that the formatting line is no longer lost among the long retrieved text at the end of each tool result.
- **C.** Stop appending the line to tool output, and send the formatting instruction in the user turn that follows the returned tool results.
- **D.** Wrap the formatting line in &lt;instructions&gt; tags inside the tool result, so the model can tell it apart from the passage text.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Moving the line to the start of the result still leaves it inside the tool result. Anthropic states that Claude treats tool-result content as untrusted data, so instructions placed there might be ignored or flagged as a potential injection, and it recommends sending your instructions in a user turn that follows the tool\_result block instead. Reference: <https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/mitigate-jailbreaks>
- **B.** The traces show the model reading the line and declining it as an embedded instruction, which points to where the line sits rather than to passage length. Anthropic states that instructions placed in tool results might be ignored or flagged as a potential injection, and recommends sending them in a user turn that follows the tool\_result block. Reference: <https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/mitigate-jailbreaks>
- **C.** Anthropic's prompt-injection guidance says not to put your own instructions in tool results: because Claude treats tool-result content as untrusted data, instructions placed there might be ignored or flagged as a potential injection, which is what the traces show. The same guidance says to send your instructions in a user turn that follows the tool\_result block. The retrieved passages themselves stay in the tool results, because Anthropic advises keeping untrusted content inside tool results rather than in system prompts or plain user text. References: <https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/mitigate-jailbreaks> and <https://platform.claude.com/docs/en/agents-and-tools/tool-use/handle-tool-calls>
- **D.** Wrapping content types in their own XML tags, such as &lt;instructions&gt;, helps Claude parse a prompt and reduces misinterpretation, but here the tagged line would still sit inside the tool result. Anthropic's guidance is not to put your own instructions in tool results, because Claude treats that content as untrusted data and might ignore or flag instructions placed there. References: <https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices> and <https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/mitigate-jailbreaks>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDB-CTXENG%204a1406f6%5D%20A%20context%20engineer%20builds%20a%20Databricks%20research%20agent%20whose%20&exam=DB-CTXENG&question=4a1406f6>)

</details>

## <a id="q-0b77aea9"></a>Question 5

*Domain: Foundations of Context Engineering*

A context engineer migrates a multi-turn analytics agent from the databricks-claude-sonnet-4-5 serving endpoint to Claude Opus 5.5 called through the Claude Messages API, keeping prompts and turn counts unchanged and passing every response back as returned. After the switch, input tokens on late turns are much higher than before, although each turn's own thinking output is similar in size. The team wants to explain the growth before changing anything. Which explanation accounts for the higher input tokens?

- **A.** Opus 5.5 has a 1M-token context window, so the API reserves part of it as input on every request regardless of content.
- **B.** Opus 5.5 counts each request's own thinking as input tokens rather than as output, so the current reasoning shows up inside the input totals.
- **C.** Opus 5.5 keeps thinking from all earlier turns in context by default, so it counts as input on later requests, unlike Sonnet 4.5 does.
- **D.** Opus 5.5 returns summarized thinking by default, and the visible summary text that is passed back on every later turn adds new input tokens.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Incorrect. The window size is a ceiling; what counts toward it is the system prompt, messages, tool results, tool definitions and the generated output of each request. Reference: <https://platform.claude.com/docs/en/build-with-claude/context-windows>
- **B.** Incorrect. Current-turn thinking always counts toward max\_tokens and is billed as output tokens; only thinking retained from prior turns is billed as input. References: <https://platform.claude.com/docs/en/build-with-claude/thinking> and <https://platform.claude.com/docs/en/build-with-claude/thinking-steering-and-cost>
- **C.** Correct. Opus 5.5 is a keep-all model whose prior-turn thinking stays in context and is billed as input, while Sonnet 4.5 shows the model only the last turn's or tool-use session's reasoning. References: <https://platform.claude.com/docs/en/build-with-claude/thinking> and <https://docs.databricks.com/aws/en/machine-learning/model-serving/query-reason-models>
- **D.** Incorrect. On Claude 5 models the display defaults to omitted, and billing is the same whether thinking is summarized or omitted, so visible summaries do not explain the growth. References: <https://platform.claude.com/docs/en/build-with-claude/thinking> and <https://platform.claude.com/docs/en/build-with-claude/thinking-steering-and-cost>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDB-CTXENG%200b77aea9%5D%20A%20context%20engineer%20migrates%20a%20multi-turn%20analytics%20agent%20fro&exam=DB-CTXENG&question=0b77aea9>)

</details>

## <a id="q-ecfd44d0"></a>Question 6

*Domain: System Prompt and Instruction Design*

A context engineer manages a Genie Agent for a sales operations team that serves about 80 account executives across three regions. Over two weeks the Monitor tab shows 23 responses rated Fix it on questions about net bookings, and the users' comments say Genie subtracts cancellations twice. A team lead proposes leaving the agent unchanged, arguing that the accumulating Fix it ratings will steer Genie toward the right calculation. The engineer must stop the recurring error for every user. What should the engineer do?

- **A.** Grant the affected users CAN EDIT on the agent, so that their Fix it ratings and comments are written into its general instructions automatically.
- **B.** Leave the agent unchanged and encourage users to keep selecting Fix it, so the ratings accumulate until Genie stops subtracting cancellations twice.
- **C.** Ask users to click Submit and try again on every wrong answer, so each regenerated response becomes the agent's default net bookings calculation.
- **D.** Review the flagged responses, then correct the net bookings logic with a SQL expression or example SQL query and retest it in a chat.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** CAN EDIT lets a user add or edit instructions, but nothing writes feedback into the instructions automatically. Feedback is something an editor reviews and then acts on, since the agent's behavior does not change based on user feedback alone. References: <https://docs.databricks.com/aws/en/security/auth/access-control/> and <https://docs.databricks.com/aws/en/genie-agents/monitor>
- **B.** Accumulated ratings do not retrain the agent. Databricks states that the agent's behavior does not change based on user feedback alone and that editors should use feedback to identify improvement opportunities, so the double subtraction would continue. Reference: <https://docs.databricks.com/aws/en/genie-agents/monitor>
- **C.** Submit and try again regenerates that one response using the feedback the user provided; it does not edit the agent's instructions or examples. Genie does not automatically learn or change its behavior in response to feedback, so the net bookings logic stays as it was and the double subtraction can recur for other users until the curator corrects the agent's context. References: <https://docs.databricks.com/aws/en/genie-agents/monitor> and <https://docs.databricks.com/aws/en/genie-agents/talk-to-genie>
- **D.** A Genie Agent's behavior does not change based on user feedback alone; feedback identifies improvement opportunities for the curator to act on. Databricks recommends SQL expressions for common business metrics and example SQL queries for complex question patterns, and both are context Genie uses to answer, so correcting the net bookings definition there is what stops the error. References: <https://docs.databricks.com/aws/en/genie-agents/monitor> and <https://docs.databricks.com/aws/en/genie-agents/best-practices> and <https://docs.databricks.com/aws/en/genie-agents/tune-quality>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDB-CTXENG%20ecfd44d0%5D%20A%20context%20engineer%20manages%20a%20Genie%20Agent%20for%20a%20sales%20operati&exam=DB-CTXENG&question=ecfd44d0>)

</details>

## <a id="q-1a5acab9"></a>Question 7

*Domain: System Prompt and Instruction Design*

A context engineer is tuning a Databricks Genie agent for a sales team. Users repeatedly ask for 'a breakdown of performance', and Genie returns a single revenue total. The team means closed sales split by region, sales rep, and manager. A teammate proposes defining 'performance' as a SQL expression in the knowledge store, while the engineer has room for one more instruction before the agent reaches its instruction limit. Which addition best teaches Genie how to answer this recurring request?

- **A.** A general text instruction defining performance breakdowns, since text instructions are the preferred first tool for handling ambiguous prompts.
- **B.** An example SQL query that answers the breakdown request with closed sales grouped by region, sales rep, and manager, rather than a new SQL expression.
- **C.** An example SQL query for total revenue by month, since a clean, fully specified query gives Genie a reliable baseline for every performance question.
- **D.** A SQL expression named performance that computes closed sales, since reusable business concepts are the best way to teach Genie a recurring prompt format.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Databricks says to use example SQL for common ambiguous prompts and to use text instructions only as a last resort when SQL expressions and examples cannot address the need. Reference: <https://docs.databricks.com/aws/en/genie-agents/best-practices>
- **B.** Databricks explains that SQL expressions define reusable business concepts, but example SQL queries are more helpful for teaching Genie how to approach common user prompt formats, using this exact case: 'a breakdown of performance' means closed sales by region, sales rep, and manager. Best practices also say to use example SQL to handle common ambiguous prompts. References: <https://docs.databricks.com/aws/en/genie-agents/tune-quality> and <https://docs.databricks.com/aws/en/genie-agents/best-practices>
- **C.** A fully specified monthly revenue query does not show what 'a breakdown of performance' means; Databricks recommends example queries that highlight logic unique to the organization for common questions. Reference: <https://docs.databricks.com/aws/en/genie-agents/tune-quality>
- **D.** SQL expressions define business concepts such as measures, but Databricks says example SQL queries are more helpful for teaching how to approach common prompt formats like the breakdown request. Reference: <https://docs.databricks.com/aws/en/genie-agents/tune-quality>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDB-CTXENG%201a5acab9%5D%20A%20context%20engineer%20is%20tuning%20a%20Databricks%20Genie%20agent%20for%20a%20&exam=DB-CTXENG&question=1a5acab9>)

</details>

## <a id="q-fbe7a927"></a>Question 8

*Domain: Knowledge Retrieval and Genie Configuration*

A context engineer reviews benchmark results for a sales Genie Agent (formerly Genie space) over sales.core.accounts. A past migration left segment\_v1, a stale copy of customer\_segment, in the table, and both columns carry similar descriptions inherited from Unity Catalog. Across benchmark runs of the question revenue by segment, Genie's SQL groups by segment\_v1 in some runs and by customer\_segment in others, so the totals differ. A reconciliation job still reads segment\_v1. Which change most directly removes the cause of this inconsistency?

- **A.** Hide segment\_v1 in the agent's Sources settings so the overlapping copy leaves Genie's context while the table and reconciliation job keep it.
- **B.** Refresh the prompt matching data on customer\_segment so Genie samples that column's current values and then prefers it for every segment question.
- **C.** Apply a Unity Catalog column mask to segment\_v1 so Genie excludes that column from prompt matching and stops choosing it for grouping.
- **D.** Remove sales.core.accounts from the agent and add it back again so that Genie reloads both columns' descriptions from the Unity Catalog metadata.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Overlapping columns make it difficult for Genie to know which data to use, and Databricks recommends removing overlapping columns, including by hiding them in the agent without changing the underlying data objects. Hiding removes segment\_v1 from Genie's context so Genie won't reference it in SQL, while the column stays in the table for the job. References: <https://docs.databricks.com/aws/en/genie-agents/troubleshooting> and <https://docs.databricks.com/aws/en/genie-agents/tune-quality>
- **B.** Refreshing prompt matching data updates a column's stored values when new values are added or their format changes. It leaves segment\_v1 in Genie's context as an overlapping column, which is the documented reason Genie struggles to choose which data to use. References: <https://docs.databricks.com/aws/en/genie-agents/tune-quality> and <https://docs.databricks.com/aws/en/genie-agents/troubleshooting>
- **C.** The documented effect of a column mask on Genie is that Genie excludes the masked column from prompt matching, whereas hiding is the documented way to remove a column from Genie's context. A column mask also controls the values a user sees at query time, so it could alter what the reconciliation job reads. References: <https://docs.databricks.com/aws/en/genie-agents/tune-quality> and <https://docs.databricks.com/aws/en/data-governance/unity-catalog/filters-and-masks>
- **D.** The default table description shows the Unity Catalog metadata of the data asset, so re-adding the table brings back the same columns with the same inherited descriptions. Overlapping columns make it difficult for Genie to know which data to use, and this overlap would remain. References: <https://docs.databricks.com/aws/en/genie-agents/tune-quality> and <https://docs.databricks.com/aws/en/genie-agents/troubleshooting>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDB-CTXENG%20fbe7a927%5D%20A%20context%20engineer%20reviews%20benchmark%20results%20for%20a%20sales%20Gen&exam=DB-CTXENG&question=fbe7a927>)

</details>

## <a id="q-b1513273"></a>Question 9

*Domain: Knowledge Retrieval and Genie Configuration*

A context engineer is extending a revenue Genie Agent (formerly Genie space) to an external partner-analyst group that may see only EMEA rows in finance.core.bookings, while internal analysts using the same agent see every region. The draft change adds 'Only use EMEA rows for partner analysts' to the agent's general instructions. The security reviewer requires the scope to hold even if a partner analyst explicitly asks the agent for global totals. Which change should the engineer make instead?

- **A.** Add a Unity Catalog row filter on finance.core.bookings that returns only EMEA rows for members of the partner-analyst group.
- **B.** Keep the instruction and add a trusted example query filtered to EMEA, so Genie reuses verified EMEA logic whenever a partner analyst asks.
- **C.** Keep the instruction and add an EMEA filter as a knowledge store SQL expression, so queries Genie writes for partners include the EMEA condition.
- **D.** Move the instruction into the agent's benchmarks, so Genie checks each partner answer against EMEA-only expected results before it responds.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** A row filter is a SQL function evaluated at query time that excludes rows where it returns FALSE, commonly used to restrict users to a region. Genie enforces Unity Catalog row filters per user automatically, whatever the question asks. References: <https://docs.databricks.com/aws/en/data-governance/unity-catalog/filters-and-masks> and <https://docs.databricks.com/aws/en/genie-agents/concepts>
- **B.** A trusted asset makes an answer come from verified logic when Genie uses it, but it restricts nothing for other questions; per-user filtering belongs in row-level security on the table. Reference: <https://docs.databricks.com/aws/en/genie-agents/concepts>
- **C.** Knowledge store SQL expressions describe business semantics and are scoped to the agent and do not affect Unity Catalog metadata, so they guide query generation rather than enforce access. References: <https://docs.databricks.com/aws/en/genie-agents/tune-quality> and <https://docs.databricks.com/aws/en/genie-agents/concepts>
- **D.** Benchmarks are for evaluation only, and Genie does not use benchmark questions or SQL to improve its context. Reference: <https://docs.databricks.com/aws/en/genie-agents/concepts>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDB-CTXENG%20b1513273%5D%20A%20context%20engineer%20is%20extending%20a%20revenue%20Genie%20Agent%20(forme&exam=DB-CTXENG&question=b1513273>)

</details>

## <a id="q-73c4095e"></a>Question 10

*Domain: Memory Architecture with Lakebase and MLflow*

A context engineer has tested 14 configurations of a Databricks insurance-claims agent; each run logs 38 parameters covering model settings, retriever options and prompt flags, plus five evaluation metrics. The best run clears every metric threshold and the worst fails three of them. The engineer selects those two runs, clicks Compare, and faces Parameters and Metrics tables where most rows hold identical values for both runs. What is the fastest way to isolate the settings that separate the two runs?

- **A.** Use the Columns menu on the runs table to add all 38 parameters as columns, so both runs' settings can be scanned side by side in one table.
- **B.** Select chunk\_size in the Chart view Group by dropdown, so the two runs are grouped by chunk size and the differing setting is highlighted.
- **C.** Toggle Show diff only on the Comparing Runs page, so the parameters and metrics that are identical in both selected runs are hidden.
- **D.** Download the runs shown as a CSV from the kebab menu, so the file lists only the parameters whose values differ between them.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** The Columns menu only chooses which columns the runs table displays. Adding all 38 parameters shows identical and differing values alike, so the engineer still has to find the differences by hand. Reference: <https://docs.databricks.com/aws/en/mlflow/runs>
- **B.** Group by groups runs by the chosen parameter's values; it does not detect which of the 38 parameters differ. It also presumes chunk\_size is the differing setting before anything has been compared. Reference: <https://docs.databricks.com/aws/en/mlflow/visualize-runs>
- **C.** The Parameters and Metrics tables on the Comparing Runs page list every parameter and metric of the selected runs, and toggling Show diff only hides the ones that are identical in all of them. What remains are the settings that differ, which is how comparing runs shows how performance depends on parameter settings. References: <https://docs.databricks.com/aws/en/mlflow/runs> and <https://docs.databricks.com/aws/en/mlflow/tracking>
- **D.** The CSV download from the kebab menu writes one row per run shown (up to 100) with start time, duration, run ID and every parameter and metric. It does not filter out identical values. Reference: <https://docs.databricks.com/aws/en/mlflow/runs>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDB-CTXENG%2073c4095e%5D%20A%20context%20engineer%20has%20tested%2014%20configurations%20of%20a%20Databri&exam=DB-CTXENG&question=73c4095e>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Databricks. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← Databricks exams](../README.md) · [All exams](../../README.md)
