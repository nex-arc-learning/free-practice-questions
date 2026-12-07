[← Azure exams](../README.md) · [All exams](../../README.md)

# Azure AI-103: Developing AI Apps and Agents on Azure — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [20 more free questions and the full practice exam](<https://nex-arc-learning.com/azure/ai-103>)

## <a id="q-fa0aca80"></a>Question 1 · ID fa0aca80

*Domain: Implement text analysis solutions*

You define a function tool for a Foundry chat completion so the model's generated arguments always match your parameter schema, and you set strict to true on the function. The same request currently lets the model call several tools at once to cut latency. In testing, some emitted tool calls have arguments that don't match the schema. Which change makes the strict argument schema hold for every call?

- **A.** Turn strict off and validate each tool call's arguments in your own handler instead.
- **B.** Leave parallel\_tool\_calls on and wrap each tool call in a retry that reissues any whose generated arguments fail a downstream schema check.
- **C.** Keep parallel\_tool\_calls enabled and trust that strict true still constrains the arguments on every parallel call.
- **D.** Set parallel\_tool\_calls to false while keeping strict true on the function tool definitions in the request.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Turning strict off abandons the schema guarantee entirely and pushes all validation into your handler, the opposite of the requirement to make the strict schema hold; the fix is to disable parallel calls, not strict. Reference: <https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/structured-outputs>
- **B.** A retry wrapper is reactive and still runs with parallel calls active, where the strict guarantee doesn't apply, so malformed arguments keep occurring; the documented remedy is simply to set parallel\_tool\_calls to false. Reference: <https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/structured-outputs#json-schema-support-and-limitations>
- **C.** With parallel function calls enabled the strict argument guarantee no longer applies, which is why some emitted calls drift from the schema; Microsoft states structured outputs aren't supported with parallel function calls. Reference: <https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/structured-outputs#function-calling-with-structured-outputs>
- **D.** Structured outputs on a function tool are enabled with strict true, which forces the generated arguments to match the parameter schema. They aren't supported together with parallel function calling, so parallel\_tool\_calls must be set to false for the guarantee to hold on every call. Reference: <https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/structured-outputs#function-calling-with-structured-outputs>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAI-103%20fa0aca80%5D%20You%20define%20a%20function%20tool%20for%20a%20Foundry%20chat%20completion%20so%20&exam=AI-103&question=fa0aca80>)

</details>

## <a id="q-b95a261e"></a>Question 2 · ID b95a261e

*Domain: Implement generative AI and agentic solutions*

Your team's Foundry agent grounds answers with the file search tool over an uploaded product-manual vector store. A senior engineer wants to insert a custom stage that runs its own keyword search and then calls a separate reranking model to reorder results before the model sees them, believing the tool returns only raw nearest-neighbor vector matches. You need to correct this design with the least added infrastructure. Which statement should guide the decision?

- **A.** Build an external service that runs keyword queries, calls a reranker, and merges the reordered passages into the prompt, since file search returns only raw vector matches.
- **B.** File search already runs hybrid keyword-and-semantic retrieval and reranks results before the model sees them, so a separate reranking stage is redundant.
- **C.** Increase the number of chunks placed in context and skip ranking, assuming more passages guarantee the answer is present.
- **D.** Add the Azure AI Search tool alongside file search purely to obtain the semantic ranking you assume file search lacks.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** This rebuilds retrieval the tool performs natively: file search does not return only raw vector matches; it runs both keyword and semantic searches and reranks results before adding them to context, so an external stage duplicates that work. Reference: <https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/vector-stores>
- **B.** When you query, file search rewrites the query, runs hybrid search combining keyword and semantic matching, and reranks results before they reach the model, so the built-in pipeline already covers reranking. Reference: <https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/file-search>
- **C.** More chunks is not a substitute for ranking: retrieved passages increase input tokens and can add noise, whereas file search already reranks to select the most relevant content, which is what improves grounding. Reference: <https://learn.microsoft.com/en-us/azure/foundry/concepts/retrieval-augmented-generation>
- **D.** This is unnecessary because file search already applies semantic ranking; its retrieval reranks results before the model sees them, so a second tool added solely for ranking duplicates an existing capability. Reference: <https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/file-search>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAI-103%20b95a261e%5D%20Your%20team's%20Foundry%20agent%20grounds%20answers%20with%20the%20file%20sear&exam=AI-103&question=b95a261e>)

</details>

## <a id="q-42e5fb49"></a>Question 3 · ID 42e5fb49

*Domain: Implement generative AI and agentic solutions*

A Microsoft Foundry workflow asks the customer how many licenses they need and saves the reply in a workflow variable. A Logic node then branches: orders above a set quantity go to an enterprise quoting agent, and everything else goes to a self-service agent. The condition references the saved variable with its Local. prefix and compares it against the numeric limit, but the run stops with the Power Fx error "Type mismatch". What should you do?

- **A.** Verify what type the condition expects, then wrap the saved reply in a Power Fx conversion function so the branch compares numbers.
- **B.** Apply the Text function to the numeric limit so that both sides of the condition are evaluated as strings instead.
- **C.** Split the process into two smaller workflows, with the first one collecting the quantity and passing it to a second workflow that owns the branch.
- **D.** Change the variable's scope prefix from Local. to System. so that the branch resolves the customer's reply from built-in conversation context.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Foundry's workflow troubleshooting guidance maps the Power Fx "Type mismatch" error to one cause and one remedy: verify that the variable type matches the expected input, and use conversion functions such as Text() or Value() if needed. A greater-than test needs a numeric operand, and Value converts a string of text containing number characters to a numeric value, which is exactly what a quantity typed by a user is. Converting the variable is therefore the fix that lets the if/else branch evaluate. References: <https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/workflow> and <https://learn.microsoft.com/en-us/power-platform/power-fx/reference/function-value>
- **B.** Text converts a value and formats a number or date/time value to a string of text, so this converts in the wrong direction: it degrades the one operand that already had the type the comparison needs. The documented fix is to make the variable match the input the formula expects, which for an above-the-threshold test is a number. Reference: <https://learn.microsoft.com/en-us/power-platform/power-fx/reference/function-text>
- **C.** Breaking a complex workflow into smaller segments is the documented remedy for a workflow that times out, a different symptom entirely. Splitting the process carries the same untyped value into the second workflow, so the comparison still mixes types and fails, while adding a hand-off between two workflows that the process never needed. Reference: <https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/workflow>
- **D.** Scope prefixes govern name resolution, not type. System. addresses the built-in system variables Foundry documents (Activity, Bot, Conversation, LastMessage, Recognizer, User), whereas a value you saved yourself is a local workflow variable reached with Local. A wrong or missing prefix also surfaces as the separate "Name isn't valid" error, not "Type mismatch", so the formula here is already resolving the variable correctly. Reference: <https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/workflow>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAI-103%2042e5fb49%5D%20A%20Microsoft%20Foundry%20workflow%20asks%20the%20customer%20how%20many%20lice&exam=AI-103&question=42e5fb49>)

</details>

## <a id="q-2f97198c"></a>Question 4 · ID 2f97198c

*Domain: Implement information extraction solutions*

Your team ingests product-specification PDFs into an Azure AI Search index for a RAG copilot, and much of the meaning lives inside embedded charts and schematic diagrams that carry no descriptive caption. You want one built-in cracking skill that not only extracts and chunks the documents but also produces a natural-language description of every embedded chart and diagram for grounding, without chaining a separate verbalization skill afterward. Which single skill should you configure?

- **A.** The Azure Vision multimodal embeddings skill, which encodes each chart as a vector for visual similarity but generates no natural-language description to ground an answer on.
- **B.** The Document Layout skill, which cracks the files into Markdown and preserves image location but produces no natural-language description of a diagram's content.
- **C.** The Document Extraction skill combined with the Text Split skill, which crack and chunk the documents but have no image-description capability at all, so the embedded diagrams are never verbalized for grounding.
- **D.** The Azure Content Understanding skill, which handles content extraction and chunking in one skill and can also generate natural-language descriptions of embedded images, charts, and diagrams, so no separate verbalization skill is needed.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** The Azure Vision multimodal embeddings skill outputs a vector for similarity matching; a vector carries no natural-language description, so it can't supply the chart explanation the grounding step needs. Reference: <https://learn.microsoft.com/en-us/azure/search/multimodal-search-overview>
- **B.** The Document Layout skill produces a Markdown or text representation with image location metadata, but it does not turn a diagram's content into natural language, so an uncaptioned chart stays unexplained in the index. Reference: <https://learn.microsoft.com/en-us/azure/search/cognitive-search-skill-document-intelligence-layout>
- **C.** Document Extraction plus Text Split crack and chunk text and images, but neither skill interprets a picture into words, so charts and schematics that carry the meaning are left undescribed; the extraction comparison lists AI-generated image descriptions as unsupported for this skill. Reference: <https://learn.microsoft.com/en-us/azure/search/multimodal-search-overview>
- **D.** The Azure Content Understanding skill performs content extraction and chunking in a single skill, and it can generate AI-based natural-language descriptions of embedded images, charts, and diagrams, so a diagram's content is verbalized for grounding without adding a separate skill. References: <https://learn.microsoft.com/en-us/azure/search/cognitive-search-skill-content-understanding> and <https://learn.microsoft.com/en-us/azure/search/multimodal-search-overview>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAI-103%202f97198c%5D%20Your%20team%20ingests%20product-specification%20PDFs%20into%20an%20Azure%20A&exam=AI-103&question=2f97198c>)

</details>

## <a id="q-6e89b3a6"></a>Question 5 · ID 6e89b3a6

*Domain: Implement generative AI and agentic solutions*

Over the past month the average Time to Last Byte on Contoso's Foundry summarization deployment climbed by roughly half, while the Azure Monitor metric alert with dynamic thresholds on that metric never fired once. Users are complaining and a colleague is drafting a support case that asserts a platform regression. Before it is filed, you must establish whether the slowdown is explained by the workload itself rather than by the service. Which comparison settles the question?

- **A.** Chart Generated Completion Tokens for the deployment over the same window alongside Time to Last Byte.
- **B.** Chart Normalized Time to First Byte, which divides first-byte latency by prompt tokens and isolates service slowdowns.
- **C.** Raise the alert rule's threshold sensitivity to High and wait for the next increase to page.
- **D.** Chart Azure OpenAI Requests split by status code and read the absence of 429s as proof.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Total response time follows the documented relationship TTLT equals TTFT plus time between tokens multiplied by tokens generated, so an increase in Time to Last Byte is often fully explained by an increase in output tokens. Microsoft's diagnostic path is to chart the two together: if Time to Last Byte and generated tokens rise together the change is expected behavior rather than a regression, and only a latency rise without a token increase points to capacity pressure. Reference: <https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/latency>
- **B.** Normalized Time to First Byte is first-byte latency divided by prompt token count, and Microsoft states plainly that you should not use this metric for absolute latency diagnosis; it exists to compare first-token efficiency across prompts of different sizes. It also normalizes by input tokens, while the growth here would be driven by output tokens. Reference: <https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/latency>
- **C.** Retuning the alert answers a different question and probably will not work anyway: dynamic thresholds are good for detecting significant deviations as opposed to slowly evolving issues, and slow behavior changes probably won't trigger an alert. Waiting for a page also leaves the support case blocked on a signal that cannot attribute the slowdown. Reference: <https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/alerts-dynamic-thresholds>
- **D.** Splitting Azure OpenAI Requests by StatusCode does surface throttling, but that check belongs after the token comparison, not instead of it: capacity pressure is what you investigate when Time to Last Byte rises without a token-count increase. No 429s simply means calls were admitted, which is not evidence that the service got slower. References: <https://learn.microsoft.com/en-us/azure/foundry/openai/monitor-openai-reference> and <https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/latency>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAI-103%206e89b3a6%5D%20Over%20the%20past%20month%20the%20average%20Time%20to%20Last%20Byte%20on%20Contoso&exam=AI-103&question=6e89b3a6>)

</details>

## <a id="q-e3b6d8eb"></a>Question 6 · ID e3b6d8eb

*Domain: Plan and manage an Azure AI solution*

Your Foundry Agent Service procurement agent submits purchase orders through an Azure Functions tool. Its assigned guardrail includes a hate control at the tool call intervention point. During a live demo, an abusive supplier note pasted into the conversation trips that control while the agent is assembling the tool call. A stakeholder asks whether the agent simply records the detection and carries on with the order. What happens?

- **A.** The detection is recorded in the annotation response and the tool call still proceeds, because agents default to Annotate.
- **B.** The tool call is blocked, and the agent automatically retries it with the offending content removed.
- **C.** The tool call is not executed, and the agent stops functioning until another user input arrives.
- **D.** The tool call executes, and the guardrail scans the tool's response instead.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Annotate is not applicable to agents. The action applicability table shows Annotate and block as the only action agents support, so an agent-assigned control cannot degrade to log-only behavior and cannot let the proposed call through. Reference: <https://learn.microsoft.com/en-us/azure/foundry/guardrails/guardrails-overview>
- **B.** No automatic retry or redaction step is documented. When a control with the Annotate and block action is triggered, a message appears in the chat naming which risk was detected and at which intervention point, and recovery comes from the next user input rather than from the guardrail re-issuing a sanitized call. Reference: <https://learn.microsoft.com/en-us/azure/foundry/guardrails/how-to-create-guardrails>
- **C.** Microsoft's documented example for the tool call intervention point is a hate control with the Annotate and block action: every time the agent is about to execute a tool call, the proposed content being sent to the tool is scanned for hateful content, and if any is detected the tool call won't be executed and the agent stops functioning until there is another user input. Reference: <https://learn.microsoft.com/en-us/azure/foundry/guardrails/intervention-points>
- **D.** Tool response is a separate intervention point covering content a tool sends back, and it needs its own control, which this guardrail does not have. A tool call control fires on the proposed action before execution, so nothing reaches the response stage. Reference: <https://learn.microsoft.com/en-us/azure/foundry/guardrails/intervention-points>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAI-103%20e3b6d8eb%5D%20Your%20Foundry%20Agent%20Service%20procurement%20agent%20submits%20purchas&exam=AI-103&question=e3b6d8eb>)

</details>

## <a id="q-5532e55d"></a>Question 7 · ID 5532e55d

*Domain: Plan and manage an Azure AI solution*

Your Microsoft Foundry chat application concatenates retrieved web pages into the user message before calling a chat completion. You added an indirect attack control to the deployment's guardrail, but a planted injection inside one retrieved page is never flagged and the annotation reports detected as false on every request, while jailbreak attempts a tester types directly are still caught. What should you change in the way the application builds the request?

- **A.** Send the retrieved web page text as a separate assistant turn placed after the user's question in the message array.
- **B.** Wrap the retrieved web page text in the documented document delimiter tags and JSON-escape that content inside the user message.
- **C.** Split the retrieved web page text into smaller chunks and send one chat completion request per chunk.
- **D.** Move the retrieved web page text out of the user message and into the system message ahead of the instructions.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Detection follows the documented message layout: risks are evaluated on the latest user content, plus specific risks inside context documents that carry the document delimiter. An assistant turn is neither of those, so relocating the passages there removes them from the evaluated surface entirely rather than exposing them to the indirect attack classifier. Reference: <https://learn.microsoft.com/en-us/azure/foundry/guardrails/how-to-create-guardrails>
- **B.** Indirect attack detection does not scan the whole message blindly. Microsoft instructs you to identify the parts of the input that are a document, such as a retrieved website or email, with the documented document delimiter, and only then are indirect attacks and groundedness detection available on the tagged content. The page also requires the tagged document content to be JSON-escaped so the safety system parses it successfully. Untagged retrieved text is treated as ordinary user content, which is why only the typed jailbreak attempts trip a detection. Reference: <https://learn.microsoft.com/en-us/azure/foundry/guardrails/how-to-create-guardrails>
- **C.** Chunking addresses input length, which the documented Prompt Shields limitations treat as a separate constraint alongside language, region, and query rate. Smaller untagged chunks are still untagged, so each request repeats the same miss while multiplying calls and cost. Reference: <https://learn.microsoft.com/en-us/azure/ai-services/content-safety/concepts/jailbreak-detection>
- **D.** This moves untrusted content in the wrong direction. Microsoft's own trust model treats direct user and system prompts as the trusted layer that document content is deliberately marked below, so promoting third-party pages into the system message raises their authority over the model while still leaving them untagged and therefore unscanned. Reference: <https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/content-filter-prompt-shields>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAI-103%205532e55d%5D%20Your%20Microsoft%20Foundry%20chat%20application%20concatenates%20retriev&exam=AI-103&question=5532e55d>)

</details>

## <a id="q-3e16728b"></a>Question 8 · ID 3e16728b

*Domain: Implement computer vision solutions*

You are editing an approved product photo with the gpt-image-1 image edits endpoint in Azure OpenAI in Microsoft Foundry Models. Marketing needs the bottle's front label swapped for a new design, while the bottle shape, background, and studio lighting stay pixel-identical to the signed-off shot. You submit the original photo and an edit prompt. Which approach limits the model's repaint to only the label region and leaves every other pixel untouched?

- **A.** Supply a mask that paints the label area solid white and the surrounding pixels solid black, then upscale that mask to the model's output resolution before submitting the edit.
- **B.** Run Azure AI Vision Image Analysis to segment the label boundary, then have that service regenerate the replacement label inside the region.
- **C.** Supply a PNG mask the same size as the photo with only the label area fully transparent (alpha zero) and every other pixel left opaque.
- **D.** Pass the product photo to the Sora 2 remix operation and request that only the label region change while the rest stays fixed.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** This both inverts and resizes the mask. Editable area is marked by transparent pixels, not by painting white or black, so a solid label on a black field asks the model to keep the label and change everything else, and a mask scaled away from the source is invalid because it must share the input image's exact dimensions. Reference: <https://learn.microsoft.com/en-us/azure/foundry/openai/reference-preview>
- **B.** Azure AI Vision Image Analysis extracts insights such as captions, tags, objects, and OCR from an existing image; it does not synthesize or repaint pixels, so it cannot produce a new label, and its retired background-removal segmentation never edited image content. Reference: <https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/overview-image-analysis>
- **C.** On an edit call the mask's fully transparent pixels (alpha of zero) define the only region the model may repaint, and every opaque pixel is preserved unchanged; the mask must be a PNG matching the input image's dimensions. Making just the label transparent confines the edit there, so the signed-off bottle, background, and lighting survive. Reference: <https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/dall-e>
- **D.** Sora 2 remix edits a previously generated video by its video ID, holding the clip's layout while applying one change. It operates on generated video rather than a still photo sent to the image edits endpoint, so it cannot perform this masked still-image edit. Reference: <https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/video-generation>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAI-103%203e16728b%5D%20You%20are%20editing%20an%20approved%20product%20photo%20with%20the%20gpt-image&exam=AI-103&question=3e16728b>)

</details>

## <a id="q-37aed322"></a>Question 9 · ID 37aed322

*Domain: Plan and manage an Azure AI solution*

You are planning recurring AI Red Teaming Agent scans against a Foundry hosted agent that issues customer refunds. Your platform owner objects that adversarial probing will contaminate production conversation history and expose support staff to harmful prompt text in the saved results. You still need coverage that reflects how the agent behaves against production-like data stores and tools. How should you run the scans?

- **A.** Recreate the refund agent as a Foundry workflow agent and scan that copy, leaving the hosted agent untouched.
- **B.** Run the scans in a purple environment, a non-production environment configured with production-like resources, where cloud runs redact harmful inputs.
- **C.** Run the scans locally with the Azure AI Evaluation SDK, which is the only route that keeps agentic probing away from production.
- **D.** Point the scan at a model configuration for the same deployment instead, which still exercises the refund tool behavior.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** The AI Red Teaming Agent's supportability matrix lists Foundry workflow agents as not supported, alongside non-Foundry agents and function tool calls; the supported combinations are Foundry hosted prompt agents and container agents with Azure tool calls. Rebuilding the agent in an unsupported form makes it unscannable. Reference: <https://learn.microsoft.com/en-us/azure/foundry/concepts/ai-red-teaming-agent#supported-agents-and-tools>
- **B.** Microsoft's guidance for agentic red teaming is to run the exercises in a purple environment, a non-production environment configured with production-like resources, so you see how agents perform under realistic conditions without touching production. Two platform behaviors answer the rest of the objection: for cloud red teaming runs the harmful or adversarial inputs sent to your model or agent are redacted from the resulting red teaming results, and when a run targets a Foundry hosted agent it is a transient run, so harmful data isn't logged by the Foundry Agent Service and chat completions aren't stored. Reference: <https://learn.microsoft.com/en-us/azure/foundry/concepts/ai-red-teaming-agent#agentic-risks>
- **C.** This inverts the documented constraint. Agent-specific risk categories such as prohibited actions and sensitive data leakage are marked cloud only in the supported category table, because cloud red teaming is what provides the minimally sandboxed environment, so a local scan cannot cover the refund agent's tool behavior at all. Reference: <https://learn.microsoft.com/en-us/azure/foundry/concepts/ai-red-teaming-agent#supported-risk-categories>
- **D.** A model configuration target is what you pass when scanning a base model during model selection, sending prompts straight to a deployment. Agentic red teaming is different precisely because it also checks tool outputs for unsafe or risky behavior, so a model target never exercises the refund tools the objection concerns. Reference: <https://learn.microsoft.com/en-us/azure/foundry/how-to/develop/run-scans-ai-red-teaming-agent#supported-targets>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAI-103%2037aed322%5D%20You%20are%20planning%20recurring%20AI%20Red%20Teaming%20Agent%20scans%20agains&exam=AI-103&question=37aed322>)

</details>

## <a id="q-86b3860e"></a>Question 10 · ID 86b3860e

*Domain: Implement generative AI and agentic solutions*

During a design review for a Foundry agent that handles customer PII, a stakeholder proposes enabling GenAI message-content capture by default in every environment, including production, so the team always has full context when something breaks. You need to explain the primary risk of that setting and the one environment where it belongs before the change is approved. Which explanation is correct?

- **A.** Content capture writes user prompts and completions into the telemetry store, so it belongs in development and stays off in production.
- **B.** The setting only affects local console output, so enabling it everywhere is harmless and adds nothing to the store.
- **C.** It is safe in production because only users with the Reader role can read the captured content.
- **D.** The only risk is extra ingestion cost, so enable it everywhere and offset the volume by lowering the sampling rate and shortening the retention window.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** The message-content capture setting records prompt and completion text, which places user content, including any PII, into the telemetry store; Microsoft scopes it to development and debugging and directs teams to disable it in production to protect sensitive data. Reference: <https://learn.microsoft.com/en-us/azure/foundry/observability/how-to/trace-agent-framework>
- **B.** Content capture governs what is written into the telemetry store, not console output, and Microsoft warns to redact sensitive content before it appears in telemetry, so enabling it in production does persist prompts and completions. Reference: <https://learn.microsoft.com/en-us/azure/foundry/observability/how-to/trace-agent-setup>
- **C.** Access control limits who can query telemetry but does not change that sensitive content is written and stored; the documented control is to disable capture in production. Reference: <https://learn.microsoft.com/en-us/azure/foundry/observability/concepts/trace-data>
- **D.** The primary risk is persisting sensitive user content, not merely cost; sampling and retention reduce volume, but every retained trace still exposes the captured prompts and completions. Reference: <https://learn.microsoft.com/en-us/azure/foundry/observability/how-to/trace-agent-framework>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAI-103%2086b3860e%5D%20During%20a%20design%20review%20for%20a%20Foundry%20agent%20that%20handles%20cust&exam=AI-103&question=86b3860e>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Microsoft. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← Azure exams](../README.md) · [All exams](../../README.md)
