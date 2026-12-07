[← Cisco exams](../README.md) · [All exams](../../README.md)

# Cisco 810-110: AITECH – AI Technical Practitioner — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [10 more free questions and the full practice exam](<https://nex-arc-learning.com/cisco/810-110>)

## <a id="q-9353b67f"></a>Question 1 · ID 9353b67f

*Domain: Data Research and Analysis*

An analyst removes the protected attribute of ethnicity from a dataset before running AI-assisted analysis, yet the model's outputs still differ sharply by group because ZIP code and product history correlate strongly with ethnicity. Which consideration best explains this persistent fairness risk?

- **A.** Correlated proxy variables can indirectly encode protected attributes
- **B.** Deleting the sensitive column fully removes bias from the workflow
- **C.** Enlarging the dataset will automatically neutralize the group differences
- **D.** Lowering the model temperature will reduce the demographic disparity

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Even after a protected attribute is dropped, features that correlate with it act as proxies and can reintroduce group-based bias into AI-assisted conclusions, so fairness must be assessed on outcomes rather than on the mere absence of the sensitive field. Reference: <https://www.cisco.com/c/en/us/about/trust-center/responsible-ai.html>
- **B.** Removing the protected attribute does not eliminate bias when correlated proxy features remain, so this assumption leaves disparate outcomes undetected and unaddressed. Reference: <https://www.nist.gov/itl/ai-risk-management-framework>
- **C.** Adding more records does not resolve structural correlations between proxy features and protected groups; larger biased data can entrench the disparity rather than remove it. Reference: <https://www.cisco.com/c/en/us/about/trust-center/responsible-ai.html>
- **D.** Temperature controls output randomness during generation and has no bearing on whether proxy features encode protected attributes in the analysis. Reference: <https://docs.anthropic.com/en/api/messages>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B810-110%209353b67f%5D%20An%20analyst%20removes%20the%20protected%20attribute%20of%20ethnicity%20from&exam=810-110&question=9353b67f>)

</details>

## <a id="q-2113824c"></a>Question 2 · ID 2113824c

*Domain: Prompt Engineering*

A network architect uses the Cisco AI Assistant in Webex to summarize a 40-page security policy document. The initial output is accurate but too generic. The architect then asks, 'Now rewrite the summary focusing only on access-control implications for remote workers,' followed by 'Add three bullet points on exception-handling procedures.' Which prompt-engineering technique is the architect applying?

- **A.** Retrieval-augmented prompting with embeddings
- **B.** Role-based prompting with persona assignment
- **C.** Zero-shot prompting with constraints only
- **D.** Iterative prompting to progressively refine output

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** RAG adds retrieved context from a vector store to a prompt; it is not the technique being demonstrated by successive follow-up instructions. Reference: <https://www.cisco.com/site/us/en/learn/training-certifications/exams/aitech.html>
- **B.** Role prompting assigns an identity such as 'senior security engineer' but does not by itself explain the multi-turn refinement observed here.
- **C.** Zero-shot prompting provides a single instruction without examples or follow-ups; it does not describe the multi-turn refinement shown in the scenario. Reference: <https://help.webex.com/en-us/article/nk8k6ff/Cisco-AI-Assistant-in-Webex>
- **D.** Iterative prompting issues successive follow-up prompts that narrow scope and add detail to a prior response, which is exactly the refinement pattern described for shaping policy summaries in Cisco AI Assistant. Reference: <https://www.cisco.com/site/us/en/learn/training-certifications/exams/aitech.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B810-110%202113824c%5D%20A%20network%20architect%20uses%20the%20Cisco%20AI%20Assistant%20in%20Webex%20to%20&exam=810-110&question=2113824c>)

</details>

## <a id="q-35c77362"></a>Question 3 · ID 35c77362

*Domain: Generative AI Models*

A bank uses Cisco Webex CCAI to power a customer-facing virtual agent. Leadership is concerned about hallucinated answers that could misstate fees or regulatory disclosures. Which benefit of the RAG pipeline most directly mitigates this risk?

- **A.** Responses are grounded in retrieved passages from vetted enterprise documents
- **B.** The LLM is retrained on every new customer call transcript in real time
- **C.** The virtual agent uses a larger context window than standard models
- **D.** The virtual agent randomly samples multiple answers and returns the longest

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** By constraining the LLM to generate answers conditioned on retrieved, authoritative source passages, RAG reduces fabrication and enables citation-backed responses for regulated content such as fees and disclosures. Reference: <https://www.cisco.com/c/en/us/products/contact-center/webex-contact-center/ai.html>
- **B.** Real-time retraining on call transcripts is neither performed nor advisable; it introduces privacy and quality risks and is not how CCAI ensures answer accuracy. Reference: <https://trustportal.cisco.com/c/r/ctp/trust-portal.html>
- **C.** A larger context window alone does not improve factual accuracy; without retrieval grounding, the model can still hallucinate regardless of window size. Reference: <https://www.cisco.com/c/en/us/solutions/artificial-intelligence/ai-readiness.html>
- **D.** Randomly selecting the longest answer has no correlation with factual correctness and can actually amplify inaccurate content.

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B810-110%2035c77362%5D%20A%20bank%20uses%20Cisco%20Webex%20CCAI%20to%20power%20a%20customer-facing%20virt&exam=810-110&question=35c77362>)

</details>

## <a id="q-27a20d10"></a>Question 4 · ID 27a20d10

*Domain: Agentic AI*

A governed agentic workflow uses MCP tools that can send customer emails and modify CRM records. The security team must prevent the model from autonomously executing these high-impact actions without oversight. Which MCP-aligned control most directly limits unauthorized agent actions?

- **A.** Raise the model temperature so the agent behaves more cautiously when deciding to call tools
- **B.** Lengthen each tool description with warnings that discourage misuse of the email and CRM functions
- **C.** Reclassify the email and CRM tools as resources so their execution is approved automatically by the client
- **D.** Require explicit user consent and approval before each tool invocation is executed

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Temperature affects output randomness in generation and has no bearing on whether tool execution is authorized or approved. Reference: <https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/overview>
- **B.** Descriptive warnings are advisory text the model may ignore; they do not enforce an approval boundary against unauthorized execution. Reference: <https://genai.owasp.org/llmrisk/llm01-prompt-injection/>
- **C.** Converting actions to resources misrepresents their nature, and resources are read-only data, so this would either break functionality or hide the action behind an inappropriate primitive rather than gating it. Reference: <https://modelcontextprotocol.io/specification/2025-06-18/server/resources>
- **D.** MCP guidance treats tools as model-controlled functions that can run real actions, and it mandates explicit user consent before any tool runs, which inserts an authorization gate that prevents autonomous high-impact execution. Reference: <https://modelcontextprotocol.io/specification/2025-06-18/basic/security_best_practices>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B810-110%2027a20d10%5D%20A%20governed%20agentic%20workflow%20uses%20MCP%20tools%20that%20can%20send%20cus&exam=810-110&question=27a20d10>)

</details>

## <a id="q-c5438714"></a>Question 5 · ID c5438714

*Domain: Development and Workflow Automation*

A compliance team must be able to demonstrate, during an audit, who used the corporate AI coding assistant, what data was submitted, and whether any proprietary content was exposed. Which capability best supports this governance requirement?

- **A.** Larger context windows for richer prompts
- **B.** Higher temperature settings for varied responses
- **C.** Chained prompting across multiple steps
- **D.** Centralized audit logging and usage monitoring

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Expanding the context window changes how much input the model processes but creates no audit trail for governance or compliance review.
- **B.** Temperature affects generation randomness and produces no records of who used the tool or what data was submitted. Reference: <https://genai.owasp.org/llmrisk/llm022025-sensitive-information-disclosure/>
- **C.** Chained prompting structures complex tasks but does not record usage or evidence of data handling for auditors. Reference: <https://genai.owasp.org/llmrisk/llm052025-improper-output-handling/>
- **D.** Capturing detailed logs of users, prompts, and outputs gives auditors the traceability needed to investigate potential data exposure and demonstrate compliance, a core observability and governance control. Reference: <https://www.nist.gov/itl/ai-risk-management-framework>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B810-110%20c5438714%5D%20A%20compliance%20team%20must%20be%20able%20to%20demonstrate%2C%20during%20an%20aud&exam=810-110&question=c5438714>)

</details>

## <a id="q-938b3817"></a>Question 6 · ID 938b3817

*Domain: Agentic AI*

An enterprise is onboarding Cisco AI Defense via Security Cloud Control and wants a clear mapping of capabilities to paradigms so their governance team can assign owners. Which pairing correctly matches a Cisco AI Defense capability to the appropriate AI paradigm?

- **A.** Autonomous inventory of AI models and agents across distributed clouds to agentic AI; drafting of policy narratives that map findings to MITRE ATLAS to generative AI
- **B.** Algorithmic red teaming to generative AI; drafting of quarterly executive summaries to agentic AI
- **C.** Real-time guardrail enforcement against prompt injection to generative AI; autonomous closed-loop response to adversarial attacks to generative AI
- **D.** Scanning third-party models for backdoors and tool-poisoning to generative AI; inventorying MCP servers to generative AI

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Continuous autonomous inventory and classification of AI assets is an agentic, tool-using task, while producing policy narratives and standards-aligned write-ups is generative content creation, matching how the platform is structured. Reference: <https://www.cisco.com/site/us/en/products/security/ai-defense/index.html>
- **B.** Algorithmic red teaming is autonomous adversarial probing (agentic), and quarterly executive summaries are generative content, so both halves of this pairing are wrong. Reference: <https://www.cisco.com/site/us/en/products/security/ai-defense/index.html>
- **C.** Both runtime guardrail enforcement and closed-loop adversarial response are autonomous agentic functions, so labeling them as generative AI is incorrect. Reference: <https://www.cisco.com/site/us/en/products/security/ai-defense/index.html>
- **D.** Supply-chain scanning of models and MCP servers and asset inventory are autonomous, policy-driven agentic capabilities rather than generative content tasks. Reference: <https://www.cisco.com/site/us/en/products/security/ai-defense/index.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B810-110%20938b3817%5D%20An%20enterprise%20is%20onboarding%20Cisco%20AI%20Defense%20via%20Security%20Cl&exam=810-110&question=938b3817>)

</details>

## <a id="q-cc3a004c"></a>Question 7 · ID cc3a004c

*Domain: Development and Workflow Automation*

A team is preparing to integrate third-party models and MCP servers from public repositories into their application. They need to block malicious AI supply-chain assets such as model backdoors, unsafe pickle files, and tool-poisoning attacks before the assets enter the build pipeline. Which Cisco AI Defense capability directly addresses this need?

- **A.** Algorithmic red teaming of the application endpoint
- **B.** Runtime detection of sensitive data leakage
- **C.** Continuous discovery of shadow AI usage
- **D.** Programmatic scanning of third-party AI assets

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Red teaming probes a deployed model's behavior for content and safety risks but is not the mechanism used to inspect downloaded artifacts for embedded supply-chain threats. Reference: <https://www.cisco.com/site/us/en/products/security/ai-defense/index.html>
- **B.** Runtime leakage detection inspects live inference traffic, not model artifacts imported into the build pipeline.
- **C.** Discovery reveals which AI assets exist across the environment but does not analyze artifact internals for malicious code or backdoors. Reference: <https://www.cisco.com/site/us/en/products/security/ai-defense/index.html>
- **D.** Cisco AI Defense programmatically scans third-party models, repositories, and MCP servers to proactively block malicious assets such as model backdoors, pickle files that execute on deserialization, tool-poisoning attacks, and rug-pull attacks. Reference: <https://www.cisco.com/site/us/en/products/security/ai-defense/index.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B810-110%20cc3a004c%5D%20A%20team%20is%20preparing%20to%20integrate%20third-party%20models%20and%20MCP%20&exam=810-110&question=cc3a004c>)

</details>

## <a id="q-2e96bb95"></a>Question 8 · ID 2e96bb95

*Domain: Prompt Engineering*

A network engineer is drafting a prompt for the Cisco Catalyst Center AI Assistant to generate VLAN provisioning recommendations for a branch site. The engineer wants the assistant to act strictly as an assurance-focused advisor and avoid suggesting changes outside the approved site scope. Which prompt construction best enforces this role-scoped behavior?

- **A.** Paste the entire running configuration of every device and ask for 'anything interesting'
- **B.** Define a system role as 'Catalyst Center assurance advisor for Branch-SJC only' with explicit scope and output constraints
- **C.** Set temperature to the maximum value and remove all system instructions
- **D.** Ask an open-ended question such as 'What should I configure on the network today?' and let the model decide

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Dumping raw configs without a role, scope, or task statement wastes context-window tokens and gives the model no guidance on what recommendations are acceptable.
- **B.** Assigning a specific role ('assurance advisor'), naming the target scope (Branch-SJC), and adding output constraints bounds the model's response space so it acts within the engineer's intent-based policy and does not drift into other sites or functions. Reference: <https://www.cisco.com/c/en/us/td/docs/cloud-systems-management/network-automation-and-management/catalyst-center/ai-assistant/user-guide.html>
- **C.** Removing instructions and maximizing randomness directly undermines role-scoping and consistency, which is the opposite of constraint-bound prompting. Reference: <https://www.cisco.com/c/en/us/solutions/artificial-intelligence/responsible-ai-framework.html>
- **D.** Open-ended prompts without role or scope invite drift and hallucination because no constraints bound the site, device, or intent. Reference: <https://www.cisco.com/c/en/us/solutions/artificial-intelligence/responsible-ai-framework.html> Reference: <https://www.cisco.com/c/en/us/td/docs/cloud-systems-management/network-automation-and-management/catalyst-center/ai-assistant/user-guide.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B810-110%202e96bb95%5D%20A%20network%20engineer%20is%20drafting%20a%20prompt%20for%20the%20Cisco%20Cataly&exam=810-110&question=2e96bb95>)

</details>

## <a id="q-7e7d6822"></a>Question 9 · ID 7e7d6822

*Domain: Generative AI Models*

A Webex AI product manager is evaluating two candidate multimodal models on Hugging Face to add visual document understanding (VQA over PDFs and screenshots) to the Webex AI Assistant. Before running any integration work, which criterion on the Hugging Face model card should be validated first to determine whether the model can be used in a commercial Webex feature?

- **A.** License terms of the model
- **B.** Number of downloads in the last month
- **C.** Repository README formatting style
- **D.** Default inference widget language

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Hugging Face model cards publish license information for every model, and licenses range from permissive commercial-use (for example, Apache 2.0, MIT) to research-only; validating the license first prevents downstream rework when a model cannot legally be shipped in a commercial Webex feature. Reference: <https://huggingface.co/docs/hub/model-cards-components>
- **B.** Download counts indicate community popularity but do not grant any legal right to use the model commercially, so they are not a gating criterion for selection. Reference: <https://huggingface.co/docs/hub/models-the-hub>
- **C.** README formatting affects readability of documentation but is unrelated to capability, legality, or fitness of the model for a Webex document intelligence feature. Reference: <https://huggingface.co/docs/hub/model-cards>
- **D.** The inference widget language is a UI convenience on the Hub page and has no bearing on whether the model is suitable or licensed for Webex production use. Reference: <https://huggingface.co/docs/hub/models-widgets>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B810-110%207e7d6822%5D%20A%20Webex%20AI%20product%20manager%20is%20evaluating%20two%20candidate%20multi&exam=810-110&question=7e7d6822>)

</details>

## <a id="q-a20233e6"></a>Question 10 · ID a20233e6

*Domain: Ethics and Security*

An administrator uses the Cisco AI Assistant for Duo to retrieve information about recent admin activity and device registrations. Which control most directly enforces accountability over what the assistant can return?

- **A.** The assistant bypasses RBAC so administrators can troubleshoot any tenant quickly
- **B.** The assistant returns anonymized results so identities are never exposed to administrators
- **C.** The assistant honors the administrator's existing role-based permissions when returning data
- **D.** The assistant caches all responses locally on the admin workstation for later review

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Bypassing RBAC would break tenant isolation and the accountability model; the AI Assistant explicitly enforces, rather than bypasses, administrator permissions. Reference: <https://duo.com/docs/ai-assistant>
- **B.** Anonymizing all results would defeat the troubleshooting use case and is not how Duo's AI Assistant enforces access boundaries. Reference: <https://duo.com/docs/ai-assistant>
- **C.** The Cisco AI Assistant for Duo respects administrator permissions so that users only access data they are authorized to see, which anchors accountability to the existing RBAC model. Reference: <https://duo.com/docs/ai-assistant>
- **D.** Local caching does not govern what data may be retrieved and is not the mechanism that enforces authorized access. Reference: <https://duo.com/docs/>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B810-110%20a20233e6%5D%20An%20administrator%20uses%20the%20Cisco%20AI%20Assistant%20for%20Duo%20to%20retr&exam=810-110&question=a20233e6>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Cisco. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← Cisco exams](../README.md) · [All exams](../../README.md)
