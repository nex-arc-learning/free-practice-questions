[← GitHub exams](../README.md) · [All exams](../../README.md)

# GitHub GH-600: Developing in Agentic AI Systems — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [10 more free questions and the full practice exam](<https://nex-arc-learning.com/github/gh-600>)

## <a id="q-183e0bd4"></a>Question 1 · ID 183e0bd4

*Domain: Implement tool use and environment interaction*

A developer in VS Code has 11 MCP servers installed for different projects. While working in a repository named geo-services, every agent request fails with the error "Cannot have more than 128 tools per request." Only two of the servers are relevant to this repository, and the developer wants to keep all of the servers installed for other projects. What should the developer do?

- **A.** Uninstall the nine unneeded MCP servers from the user profile so that fewer tools load.
- **B.** Move the two relevant servers into the workspace .vscode/mcp.json file so that VS Code loads only workspace servers.
- **C.** Set chat.agent.thinking.collapsedTools so that tool calls are grouped into fewer entries.
- **D.** Deselect the unneeded MCP servers in the chat tools picker to bring the request under the limit.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Uninstalling does reduce the count, but it removes servers the developer needs for other projects; deselecting servers in the tools picker reduces the enabled count without uninstalling anything. Reference: <https://code.visualstudio.com/docs/agents/run/tools>
- **B.** Servers configured in the user profile's mcp.json are available across all workspaces, so adding workspace servers does not stop the other nine from contributing tools to the request. Reference: <https://code.visualstudio.com/docs/agent-customization/mcp-servers>
- **C.** chat.agent.thinking.collapsedTools only changes how tool call details are grouped in the chat conversation; it does not reduce the number of tools enabled for a request. Reference: <https://code.visualstudio.com/docs/agents/run/tools>
- **D.** VS Code documents that a chat request can have at most 128 tools enabled at a time; the fix is to open the tools picker in the Chat view and deselect some tools or entire MCP servers to reduce the count. Limiting enabled tools to those relevant to the task is also the documented practice, and it keeps every server installed. References: <https://code.visualstudio.com/docs/agents/run/tools> and <https://code.visualstudio.com/docs/agents/concepts/tools>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BGH-600%20183e0bd4%5D%20A%20developer%20in%20VS%20Code%20has%2011%20MCP%20servers%20installed%20for%20diff&exam=GH-600&question=183e0bd4>)

</details>

## <a id="q-4b149cf0"></a>Question 2 · ID 4b149cf0

*Domain: Orchestrate multi-agent coordination*

An investigator in a GitHub repository named claims-ops must report, for every artifact that workflow run 8842 produced, the date on which GitHub will delete it. The report must reflect what is stored for each existing artifact rather than what the repository retention setting currently says. You have a token with read access. Which REST request should you send?

- **A.** GET /repos/{owner}/{repo}/actions/runs/8842/logs, which downloads the complete log archive for that workflow run.
- **B.** GET /repos/{owner}/{repo}/actions/runs/8842, which returns that workflow run's own record.
- **C.** GET /repos/{owner}/{repo}/actions/artifacts/{artifact\_id}/zip, which downloads one artifact.
- **D.** GET /repos/{owner}/{repo}/actions/runs/8842/artifacts, which returns each artifact's expires\_at.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** The run logs endpoint returns the archived logs of the run, not artifact metadata, so nothing in its response states when an uploaded artifact is scheduled for deletion. References: <https://docs.github.com/en/rest/actions/workflow-runs> and <https://docs.github.com/en/rest/actions/artifacts>
- **B.** The workflow run record describes the run itself, including its status, conclusion and head commit; artifact expiration is carried on the artifact records that the run's artifacts endpoint returns. References: <https://docs.github.com/en/rest/actions/workflow-runs> and <https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/enabling-features-for-your-repository/managing-github-actions-settings-for-a-repository>
- **C.** The download endpoint returns the artifact's contents in the requested archive format and takes one artifact id, so it neither enumerates a run's artifacts nor reports a scheduled deletion date. References: <https://docs.github.com/en/rest/actions/artifacts> and <https://docs.github.com/en/actions/how-tos/manage-workflow-runs/download-workflow-artifacts>
- **D.** The list workflow run artifacts endpoint returns the artifact records for one run, and each record carries expires\_at, the date-time at which that artifact is scheduled to be deleted. The removal documentation points at exactly this value when you need to confirm the date an artifact will be removed. References: <https://docs.github.com/en/rest/actions/artifacts> and <https://docs.github.com/en/actions/how-tos/manage-workflow-runs/remove-workflow-artifacts>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BGH-600%204b149cf0%5D%20An%20investigator%20in%20a%20GitHub%20repository%20named%20claims-ops%20must&exam=GH-600&question=4b149cf0>)

</details>

## <a id="q-6045fff5"></a>Question 3 · ID 6045fff5

*Domain: Implement tool use and environment interaction*

Your platform team's VS Code setup for a repository named ops-toolkit combines built-in tools with many MCP server and extension tools, and agent requests regularly exceed the limit of 128 tools per request. Developers need every tool to stay enabled without deselecting tools manually before each request, and the solution must use a VS Code setting. What should you configure?

- **A.** Configure github.copilot.chat.planAgent.additionalTools so that extra tools load only during planning.
- **B.** Configure workbench.browser.enableChatTools to turn off the built-in browser tools and reduce the tool count.
- **C.** Configure github.copilot.chat.virtualTools.threshold so that VS Code groups large tool sets into virtual tools automatically.
- **D.** Configure chat.agent.thinking.collapsedTools so that tool calls are grouped together in the chat conversation.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** github.copilot.chat.planAgent.additionalTools gives the Plan agent access to additional tools during research and planning; it adds tools rather than managing a set that already exceeds the limit. Reference: <https://code.visualstudio.com/docs/agents/run/planning>
- **B.** workbench.browser.enableChatTools controls whether the built-in browser tools are available; turning it off removes tools from the agent, which breaks the requirement to keep every tool enabled. Reference: <https://code.visualstudio.com/docs/agents/run/browser-tools>
- **C.** github.copilot.chat.virtualTools.threshold sets the tool count over which virtual tools are used; virtual tools group similar tools and let the model activate them on demand, which lets a request go beyond the limit of 128 tools. VS Code names it as the alternative to deselecting tools when a request exceeds the limit. References: <https://code.visualstudio.com/docs/agents/reference/ai-settings> and <https://code.visualstudio.com/docs/agents/run/tools>
- **D.** chat.agent.thinking.collapsedTools controls how tool call details are grouped in the chat conversation; it is a display setting and does not change how many tools a request can carry. Reference: <https://code.visualstudio.com/docs/agents/run/tools>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BGH-600%206045fff5%5D%20Your%20platform%20team's%20VS%20Code%20setup%20for%20a%20repository%20named%20op&exam=GH-600&question=6045fff5>)

</details>

## <a id="q-015de99f"></a>Question 4 · ID 015de99f

*Domain: Implement guardrails and accountability*

You have a GitHub repository named risk-engine whose preToolUse command hook is a bash script. The script echoes a progress object, then echoes one decision object for its file check and a second decision object for its network check. In testing the hook's decisions are ignored and every tool call follows the default permission flow. What explains this behaviour?

- **A.** Two decision objects concatenate into invalid JSON, so the hook is treated as producing no output.
- **B.** Progress objects are parsed as decisions, so the progress line overrode both decision objects that followed it.
- **C.** Decision objects are read only from stderr, so nothing written to stdout reached the permission flow.
- **D.** Decision objects are ignored unless the hook entry also sets a matcher for the tool name.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Copilot strips recognized progress lines and then parses everything remaining as a single JSON document. The reference states that two or more non-progress JSON objects on stdout concatenate into invalid JSON and are ignored, and that output which fails to parse falls through to default behaviour, so exactly one final decision object must be emitted. Reference: <https://docs.github.com/en/copilot/reference/hooks-reference>
- **B.** Progress messages are display-only and are removed from the output stream before parsing, so they never reach the decision logic or override anything. The reference states explicitly that emitting progress lines alongside a final decision object is the intended pattern. References: <https://docs.github.com/en/copilot/reference/hooks-reference> and <https://docs.github.com/en/copilot/concepts/agents/hooks>
- **C.** The decision channel for a command hook is stdout: exit code 0 means stdout is parsed as the hook output JSON, and stderr is surfaced to the user rather than parsed. The how-to's debugging guidance also sends diagnostic text to stderr precisely to keep stdout clean. References: <https://docs.github.com/en/copilot/reference/hooks-reference> and <https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/use-hooks>
- **D.** A matcher filters which invocations a hook fires for and is optional; omitting it means the hook receives every tool. Because the hook clearly ran, filtering is not what discarded its output. Reference: <https://docs.github.com/en/copilot/reference/hooks-reference>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BGH-600%20015de99f%5D%20You%20have%20a%20GitHub%20repository%20named%20risk-engine%20whose%20preTool&exam=GH-600&question=015de99f>)

</details>

## <a id="q-2ce1f0ea"></a>Question 5 · ID 2ce1f0ea

*Domain: Orchestrate multi-agent coordination*

You have a GitHub repository named catalog-api. Two agents each added a different validation rule inside the same conflicting block of src/validate.ts, and the reconciled file must contain both rules exactly once. A reviewer wants the inline conflict action that retains the current version and the incoming version together, without editing the block by hand. Which action should the reviewer select?

- **A.** Complete Merge without editing that block
- **B.** Accept Current Change on that conflict block
- **C.** Accept Both Changes on that conflict block
- **D.** Accept Incoming Change on that conflict block

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Complete Merge is taken once all conflicts are resolved: it stages the changes and closes the editor, so it finishes a resolution rather than choosing which versions the block keeps. References: <https://code.visualstudio.com/docs/sourcecontrol/merge-conflicts> and <https://code.visualstudio.com/docs/agents/run/review-code-edits>
- **B.** Accept Current Change keeps only your branch's version, so the second agent's rule is discarded and the requirement that both rules survive cannot be met. The rules arrived on separate branches, which worktrees keep apart until this merge. References: <https://code.visualstudio.com/docs/sourcecontrol/merge-conflicts> and <https://code.visualstudio.com/docs/sourcecontrol/branches-worktrees>
- **C.** The inline conflict editor offers Accept Current Change, Accept Incoming Change, and Accept Both Changes, and the last of these is documented as keeping both versions, one after the other. Where two agent contributions are additive rather than mutually exclusive, that action produces the required file directly. Reference: <https://code.visualstudio.com/docs/sourcecontrol/merge-conflicts>
- **D.** Accept Incoming Change keeps only the incoming branch's version, which drops the rule the current branch contributed and therefore fails the same requirement. Reference: <https://code.visualstudio.com/docs/sourcecontrol/merge-conflicts>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BGH-600%202ce1f0ea%5D%20You%20have%20a%20GitHub%20repository%20named%20catalog-api.%20Two%20agents%20e&exam=GH-600&question=2ce1f0ea>)

</details>

## <a id="q-3ead3cc5"></a>Question 6 · ID 3ead3cc5

*Domain: Perform evaluation, error analysis, and tuning*

A developer uses GitHub Copilot CLI in a repository named metrics-lib. Since adding a user-level instruction file at <span>$</span>HOME/.copilot/instructions/style.instructions.md, the agent formats Python with tabs. You are evaluating whether that file causes the behavior. You need to exclude only that file for the current session and repeat the task, without deleting or editing any file. What should you do?

- **A.** Delete the style file, restart Copilot CLI, and rerun the task in a new session.
- **B.** Set COPILOT\_CUSTOM\_INSTRUCTIONS\_DIRS to an empty folder and restart so no user-level instruction files load.
- **C.** Run /instructions, disable the user-level style file for this session, and rerun the task.
- **D.** Run /context and remove the Custom Instructions category from the current session.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Deleting the file violates the requirement not to delete or edit files, and it removes the instructions from every later session instead of only the current one. The session-level toggle exists for this comparison. Reference: <https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions>
- **B.** COPILOT\_CUSTOM\_INSTRUCTIONS\_DIRS names additional directories to search for AGENTS.md and \*.instructions.md files; it adds sources rather than suppressing the user-level locations under <span>$</span>HOME/.copilot. The style file would still load. References: <https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions> and <https://docs.github.com/en/copilot/how-tos/copilot-cli/cli-best-practices>
- **C.** The /instructions command shows the instruction files discovered for the current session and lets you enable or disable individual files; a disabled file is not included. That isolates the suspected source for a controlled comparison without changing anything on disk. References: <https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions> and <https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-command-reference>
- **D.** /context visualizes context window usage, including a Custom Instructions line showing how many tokens loaded instructions use. It is a read-only usage view and cannot remove or disable instruction files. Reference: <https://docs.github.com/en/copilot/concepts/agents/copilot-cli/context-management>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BGH-600%203ead3cc5%5D%20A%20developer%20uses%20GitHub%20Copilot%20CLI%20in%20a%20repository%20named%20me&exam=GH-600&question=3ead3cc5>)

</details>

## <a id="q-32c60981"></a>Question 7 · ID 32c60981

*Domain: Manage memory, state, and execution*

After GitHub Copilot upgrade generated plan.md for a repository named retail-suite, a developer wants to delete the Common project from the plan to save time, although the Web and Api projects both depend on it. Execution has not started yet. You need to advise the developer about editing the plan before telling Copilot to move to execution. What should you say?

- **A.** Delete it and list Common in upgrade-options.md, so the agent upgrades it in a later scenario run.
- **B.** Delete it, because plan.md edits are ignored once the execution stage creates tasks.md.
- **C.** Keep Common in the plan, because removing a dependency of Web and Api can make their upgrade fail.
- **D.** Delete it freely, because Copilot re-derives the dependency order from the solution during execution.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** upgrade-options.md stores confirmed decisions such as strategy, project approach and package management, not a list of projects deferred to another run. Reference: <https://learn.microsoft.com/en-us/dotnet/core/porting/github-copilot-upgrade/concepts>
- **B.** Editing the plan to adjust upgrade steps before moving to execution is supported, and execution builds its tasks from that plan, so the edit would take effect. Reference: <https://learn.microsoft.com/en-us/dotnet/core/porting/github-copilot-upgrade/how-to-upgrade-with-github-copilot>
- **C.** The plan depends on project interdependencies, and the upgrade doesn't succeed if you modify the plan so that the upgrade path cannot complete; removing a project that others depend on is the documented example. Reference: <https://learn.microsoft.com/en-us/dotnet/core/porting/github-copilot-upgrade/how-to-upgrade-with-github-copilot>
- **D.** Execution breaks the plan into sequential tasks, and plan.md documents the dependency paths to follow, which is why removing a depended-on project from it can break the upgrade. Reference: <https://learn.microsoft.com/en-us/dotnet/core/porting/github-copilot-upgrade/overview>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BGH-600%2032c60981%5D%20After%20GitHub%20Copilot%20upgrade%20generated%20plan.md%20for%20a%20reposit&exam=GH-600&question=32c60981>)

</details>

## <a id="q-5df3822f"></a>Question 8 · ID 5df3822f

*Domain: Prepare agent architecture and SDLC processes*

A developer starts GitHub Copilot CLI in a repository named issue-triage with --available-tools='bash,edit,view' and --allow-tool='Tracker(create\_issue)' for a configured MCP server named Tracker. The developer expected the agent to open tracking issues without prompting, but it never calls create\_issue during the whole session. You need to explain the result. What should you tell the developer?

- **A.** The tool is outside the available set, so the model cannot use it despite the --allow-tool grant.
- **B.** MCP server tools always require an interactive prompt, whatever --allow-tool specifies.
- **C.** The --allow-tool grant needs one interactive approval first, so the tool waits for a prompt that never came.
- **D.** \--available-tools is a deny rule, and deny rules take precedence over the grant.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** \--available-tools disables all tools other than those specified, and GitHub states that a tool outside the available set cannot be used at all, even if it is specified with --allow-tool. Visibility and permission are separate layers of control. References: <https://docs.github.com/en/copilot/how-tos/copilot-cli/use-copilot-cli/allowing-tools> and <https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-command-reference>
- **B.** GitHub documents --allow-tool='MyMCP(create\_issue)' as allowing that MCP tool without prompting. Reference: <https://docs.github.com/en/copilot/how-tos/copilot-cli/use-copilot-cli/allowing-tools>
- **C.** A tool named with --allow-tool can be used without prompting from the start of the session; command-line grants apply to the current session directly. Reference: <https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-command-reference>
- **D.** \--available-tools restricts which tools the model is aware of; it is the visibility layer, separate from the allow and deny permission rules of --allow-tool and --deny-tool. References: <https://docs.github.com/en/copilot/how-tos/copilot-cli/use-copilot-cli/allowing-tools> and <https://docs.github.com/en/copilot/concepts/agents/copilot-cli/about-copilot-cli>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BGH-600%205df3822f%5D%20A%20developer%20starts%20GitHub%20Copilot%20CLI%20in%20a%20repository%20named%20&exam=GH-600&question=5df3822f>)

</details>

## <a id="q-e5d7f3a1"></a>Question 9 · ID e5d7f3a1

*Domain: Perform evaluation, error analysis, and tuning*

A governance review at Contoso examines twenty merged agent pull requests. Each one contains a clean diff and a green check, and nothing else: no scope statement, no assumptions, and no record of the decision points the agent passed through. Reviewers repeatedly cannot say at which stage a later regression was introduced, even with the full commit history available. Which anti-pattern does this describe?

- **A.** Blind trust in automation, because the reviewers accepted the green check as sufficient evidence for merging the work.
- **B.** Over-permissioned agents, because a workflow able to merge its own change needs no reviewer to record any decision.
- **C.** Hidden reasoning, because the workflow exposes only the diff without the intermediate artifacts such as the plan, assumptions and decision points.
- **D.** Planless execution, because a diff accompanied by a passing check proves the agent never formed any approach at all.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** That anti-pattern is the mindset that a passing build makes a change safe, whereas the described gap is the missing decision trail rather than over-reliance on checks. Reference: <https://learn.microsoft.com/en-us/training/modules/foundations-agentic-ai/5-identify-risks-traceability>
- **B.** Over-permissioned agents concerns tokens and tooling holding broader access than necessary, which is unrelated to whether intermediate reasoning artifacts were published. Reference: <https://learn.microsoft.com/en-us/training/modules/foundations-agentic-ai/5-identify-risks-traceability>
- **C.** Traceability guidance defines hidden reasoning as a workflow that exposes only outputs, meaning the diff, without intermediate artifacts such as the plan, assumptions, decision points, and execution context. Its mitigation is to require a plan, link workflow runs, and record decisions in pull request comments so the failing stage can be located. References: <https://learn.microsoft.com/en-us/training/modules/foundations-agentic-ai/5-identify-risks-traceability> and <https://docs.github.com/en/copilot/how-tos/copilot-on-github/use-copilot-agents/manage-and-track-agents>
- **D.** Planless execution is the agent beginning to change code without a clear, inspectable approach; here the shortfall observed is that no intermediate artifact was exposed for review, even though reviewing the plan is a documented part of the workflow. References: <https://learn.microsoft.com/en-us/training/modules/foundations-agentic-ai/5-identify-risks-traceability> and <https://docs.github.com/en/copilot/how-tos/copilot-on-github/use-copilot-agents/research-plan-iterate>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BGH-600%20e5d7f3a1%5D%20A%20governance%20review%20at%20Contoso%20examines%20twenty%20merged%20agent%20&exam=GH-600&question=e5d7f3a1>)

</details>

## <a id="q-2bd0a285"></a>Question 10 · ID 2bd0a285

*Domain: Prepare agent architecture and SDLC processes*

You have a GitHub repository named claims-hub whose Copilot cloud agent jobs send a record of each tool call to `https://audit.contoso.com/ingest` through an http postToolUse hook entry. No records reach the collector, and each new pull request body contains a firewall warning that names audit.contoso.com. The records must be retained outside the ephemeral sandbox. You need to fix the delivery. What should you do?

- **A.** Move the hooks file from the default branch to the pull request branch the agent creates.
- **B.** Raise the hook entry's timeoutSec so that slow responses from the collector are not dropped.
- **C.** Have a repository administrator add audit.contoso.com to the cloud agent firewall's custom allowlist.
- **D.** Change the entry to a command hook that appends each record to a CSV file in the workspace.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Copilot cloud agent uses the hooks configuration file only when it is present on the repository's default branch, so moving it off that branch would stop the hook entirely. Reference: <https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/use-hooks>
- **B.** The pull request warning shows that the firewall blocked the request, which a longer timeout cannot change; timeoutSec only sets how long a hook may run, 30 seconds by default. References: <https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-the-firewall> and <https://docs.github.com/en/copilot/concepts/agents/hooks>
- **C.** The cloud agent sandbox is restricted by its firewall, so reaching a host such as this collector requires an admin-configured allow rule, and a request blocked by the firewall adds a warning to the pull request body. Repository administrators can add the domain to the firewall's custom allowlist. References: <https://docs.github.com/en/copilot/reference/hooks-reference> and <https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-the-firewall>
- **D.** Files that hooks write inside the cloud agent sandbox, such as logs and CSVs, are discarded when the job ends; to retain hook output, it must be sent through an http hook entry. Reference: <https://docs.github.com/en/copilot/reference/hooks-reference>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BGH-600%202bd0a285%5D%20You%20have%20a%20GitHub%20repository%20named%20claims-hub%20whose%20Copilot%20&exam=GH-600&question=2bd0a285>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by GitHub. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← GitHub exams](../README.md) · [All exams](../../README.md)
