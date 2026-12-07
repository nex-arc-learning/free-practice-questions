[← Microsoft exams](../README.md) · [All exams](../../README.md)

# Microsoft AB-731: AI Transformation Leader — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [20 more free questions and the full practice exam](<https://nex-arc-learning.com/microsoft/ab-731>)

## <a id="q-a5640a95"></a>Question 1 · ID a5640a95

*Domain: Identify benefits capabilities and opportunities for Microsoft's AI apps and services*

You lead the digital innovation team at Northwind Traders and need to add AI capabilities to three business processes: extracting text and tables from supplier invoices, enabling employees to search product documentation using natural language, and generating marketing copy for seasonal campaigns. You want to minimize custom development. Which approach best aligns with Microsoft's recommendation for leveraging Azure AI capabilities?

- **A.** Build three separate custom machine learning models from scratch because pre-built Azure AI services cannot be customized enough to handle real business scenarios in production environments.
- **B.** Use Azure AI Document Intelligence for invoice extraction, Azure AI Search for product documentation search, and Azure OpenAI Service for marketing content generation.
- **C.** Deploy a single Azure AI Vision service to handle all three tasks because computer vision models can process both visual and textual content across documents, search indexes, and marketing materials.
- **D.** Use Azure OpenAI Service for all three tasks because a single large language model can handle document extraction, search, and content generation equally well without needing specialized services.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Incorrect. Pre-built Azure AI services are production-ready and many support customization and fine-tuning without building from scratch. Microsoft recommends starting with pre-built services and customizing only when the specific use case requires capabilities beyond what they provide. Reference: <https://learn.microsoft.com/en-us/azure/architecture/data-guide/technology-choices/ai-services>
- **B.** Correct. Each Azure AI service is purpose-built for a specific task type. Document Intelligence excels at structured data extraction from documents, AI Search provides natural language search across content, and Azure OpenAI generates text content. This approach leverages pre-built capabilities and minimizes custom development. Reference: <https://learn.microsoft.com/en-us/azure/architecture/data-guide/technology-choices/ai-services>
- **C.** Incorrect. Azure AI Vision is optimized for image analysis tasks, not document data extraction, enterprise search, or text generation. Each requirement maps to a different specialized Azure AI service with distinct capabilities suited to the specific task. Reference: <https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/scenarios/ai/platform/resource-selection>
- **D.** Incorrect. While large language models have broad capabilities, purpose-built services like Document Intelligence and AI Search offer specialized features, higher accuracy for their respective tasks, and built-in optimizations. Microsoft recommends matching the right service to each business need. Reference: <https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/scenarios/ai/platform/resource-selection>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAB-731%20a5640a95%5D%20You%20lead%20the%20digital%20innovation%20team%20at%20Northwind%20Traders%20an&exam=AB-731&question=a5640a95>)

</details>

## <a id="q-298be941"></a>Question 2 · ID 298be941

*Domain: Identify benefits capabilities and opportunities for Microsoft's AI apps and services*

You are the chief of staff at Contoso. A colleague proposes using the Analyst agent to produce a qualitative strategic narrative that pulls together insights from meeting notes, internal documents, and external industry developments. You believe a different agent is the better fit. Which agent should be used and why?

- **A.** Researcher, because qualitative synthesis across documents and external industry information is its strength, whereas Analyst is purpose-built for quantitative analysis of data.
- **B.** Analyst, because Researcher is restricted to numerical computation and cannot incorporate external industry information into a report.
- **C.** Researcher, because Analyst cannot read meeting notes or documents at all and is limited to generating charts from numerical inputs.
- **D.** Analyst, because narrative synthesis of documents and external developments is exactly what its data science reasoning is optimized to deliver.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct. Researcher is designed for multi-step research that synthesizes work content and external information into a narrative, while Analyst is optimized for quantitative data analysis. The qualitative synthesis task fits Researcher. Reference: <https://learn.microsoft.com/en-us/copilot/microsoft-365/researcher-agent>
- **B.** Incorrect. This reverses the agents. Researcher incorporates external industry information into research outputs, while Analyst handles numerical analysis of provided data.
- **C.** Incorrect. Although Researcher is the right choice, the reasoning is inaccurate; Analyst is not strictly limited to charts from numbers. The real distinction is quantitative analysis versus research synthesis. Reference: <https://learn.microsoft.com/en-us/copilot/microsoft-365/researcher-agent>
- **D.** Incorrect. Analyst's data science reasoning is optimized for analyzing data, not for qualitative narrative synthesis across documents and external developments. That is the Researcher's focus. Reference: <https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/agents-overview>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAB-731%20298be941%5D%20You%20are%20the%20chief%20of%20staff%20at%20Contoso.%20A%20colleague%20proposes%20&exam=AB-731&question=298be941>)

</details>

## <a id="q-b5252249"></a>Question 3 · ID b5252249

*Domain: Identify benefits capabilities and opportunities for Microsoft's AI apps and services*

You are a project director at Northwind Traders managing multiple concurrent projects. At the end of each day, you need to flag important emails from project stakeholders and archive completed project threads. Your team asks how Copilot in Outlook can help with this daily inbox management task. What capability best addresses this need?

- **A.** Use natural language commands in Copilot Chat to perform triage actions such as flagging, archiving, and pinning emails based on criteria like sender or project name.
- **B.** Copilot in Outlook can only summarize and draft emails; inbox management actions like flagging, archiving, and pinning must be performed manually or through traditional Outlook rules.
- **C.** Create a custom agent in Microsoft Copilot Studio, because Copilot in Outlook does not include any built-in capability to flag, archive, or organize existing emails in the inbox.
- **D.** Use the Prioritize feature to automatically flag and archive all emails at the end of each day, because Prioritize handles both incoming triage and outgoing email organization workflows.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct. Copilot in Outlook supports email triage actions through natural language commands. Users can issue prompts like 'Flag all unread emails from my manager' or 'Archive all emails related to a project' directly in Copilot Chat to manage multiple messages efficiently. Reference: <https://support.microsoft.com/en-US/Outlook/triage-email-with-microsoft-365-copilot-in-outlook>
- **B.** Incorrect. Copilot in Outlook supports email triage actions through natural language commands in Copilot Chat. Users can flag, archive, pin, and mark emails as read or unread by typing simple requests without manual processing or rule creation. Reference: <https://support.microsoft.com/en-US/Outlook/frequently-asked-questions-about-copilot-in-outlook>
- **C.** Incorrect. Copilot in Outlook includes built-in email triage capabilities accessible through natural language commands in Copilot Chat. A custom Copilot Studio agent is not required for standard inbox management actions like flagging and archiving emails. Reference: <https://support.microsoft.com/en-US/Outlook/triage-email-with-microsoft-365-copilot-in-outlook>
- **D.** Incorrect. The Prioritize feature assigns importance indicators to incoming emails but does not perform actions like flagging or archiving. Email triage actions such as flagging and archiving are performed through natural language commands in Copilot Chat. Reference: <https://support.microsoft.com/en-US/Outlook/copilot-outlook/prioritize-my-inbox>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAB-731%20b5252249%5D%20You%20are%20a%20project%20director%20at%20Northwind%20Traders%20managing%20mul&exam=AB-731&question=b5252249>)

</details>

## <a id="q-47c9cd86"></a>Question 4 · ID 47c9cd86

*Domain: Identify the business value of generative AI solutions*

You are the finance director at Fabrikam reviewing Azure OpenAI Service costs. The AI team explains that the service charges for both input tokens and output tokens. A project manager proposes adding the instruction 'respond in a concise bulleted list of no more than five items' to prompts for a report summarization service that currently generates lengthy paragraph responses. What cost impact does this prompt engineering change have?

- **A.** It reduces output token consumption by instructing the model to generate shorter, structured responses, directly lowering the per-request cost.
- **B.** It eliminates all output token charges because Azure OpenAI waives output billing when the prompt contains explicit response format specifications.
- **C.** It only affects the visual formatting of the response but does not change the output token count because the model determines token volume independently of prompt instructions.
- **D.** It increases overall costs because adding format instructions to the prompt consumes additional input tokens while the model ignores output length constraints entirely.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct. Azure OpenAI charges for both input and output tokens. By specifying a concise output format, the model generates fewer output tokens per response. Since output tokens often cost more per unit than input tokens, controlling response length through prompt instructions is an effective cost optimization strategy. Reference: <https://learn.microsoft.com/en-us/azure/ai-services/openai/concepts/prompt-engineering>
- **B.** Incorrect. Azure OpenAI always charges for output tokens regardless of whether the prompt includes format instructions. The benefit of format constraints is reducing the volume of output tokens generated, not eliminating the charge for them. Reference: <https://azure.microsoft.com/en-us/pricing/details/azure-openai/>
- **C.** Incorrect. Prompt instructions directly influence the length and structure of model outputs. Specifying concise formats and item limits causes the model to generate fewer tokens in its response, which reduces the output token count and associated cost. Reference: <https://learn.microsoft.com/en-us/azure/ai-services/openai/concepts/prompt-engineering>
- **D.** Incorrect. While the added instruction slightly increases input tokens, the reduction in output tokens typically far outweighs this small increase. Models generally follow output format instructions, and the net effect is a decrease in total token consumption and cost per request. Reference: <https://learn.microsoft.com/en-us/azure/ai-foundry/openai/how-to/manage-costs>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAB-731%2047c9cd86%5D%20You%20are%20the%20finance%20director%20at%20Fabrikam%20reviewing%20Azure%20Ope&exam=AB-731&question=47c9cd86>)

</details>

## <a id="q-42bf8a05"></a>Question 5 · ID 42bf8a05

*Domain: Identify benefits capabilities and opportunities for Microsoft's AI apps and services*

You are the Chief Strategy Officer at Northwind Traders preparing a recommendation for the board on entering a new region. You need an output the board can trust and verify before a high-stakes decision. Why is Researcher in Copilot a better choice than standard Copilot chat for this deliverable?

- **A.** Researcher is better because it guarantees that every conclusion is factually correct, which removes the need for any human review of the analysis before the board reaches its final decision.
- **B.** Either tool is equally suitable, because both produce exactly the same depth of analysis and the only real difference is that Researcher formats its output using a slightly different font and layout.
- **C.** Researcher produces a structured, source-cited report that organizes findings and shows where the information came from, so board members can verify the analysis before making a high-stakes decision.
- **D.** Standard Copilot chat is the better choice here because it always attaches verified citations to every response, while Researcher provides only unsourced summaries that are optimized purely for speed.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Incorrect. No generative AI tool guarantees factual correctness or removes the need for human review. Researcher supports verification by citing sources, but the user remains responsible for reviewing the output. Reference: <https://learn.microsoft.com/en-us/microsoft-365/copilot/researcher-agent>
- **B.** Incorrect. The tools are not equivalent. Researcher performs deeper, multi-step analysis and produces source-cited reports, whereas standard chat handles quicker tasks; the difference is far more than formatting. Reference: <https://learn.microsoft.com/en-us/microsoft-365/copilot/researcher-agent>
- **C.** Correct. Researcher delivers comprehensive, source-cited reports with organized sections, which lets decision-makers verify findings and share them with confidence. This verifiability is especially valuable for high-stakes strategic decisions. Reference: <https://learn.microsoft.com/en-us/microsoft-365/copilot/researcher-agent>
- **D.** Incorrect. This reverses the capabilities. Researcher is the experience designed to deliver structured, source-cited reports, while standard chat is optimized for fast everyday responses rather than in-depth, cited analysis. Reference: <https://learn.microsoft.com/en-us/microsoft-365/copilot/researcher-agent>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAB-731%2042bf8a05%5D%20You%20are%20the%20Chief%20Strategy%20Officer%20at%20Northwind%20Traders%20prep&exam=AB-731&question=42bf8a05>)

</details>

## <a id="q-f3fccbc8"></a>Question 6 · ID f3fccbc8

*Domain: Identify an implementation and adoption strategy for Microsoft's AI apps and services*

You are the Chief Transformation Officer at Fabrikam assembling an AI adoption team. The team currently includes an executive sponsor, IT staff, and a change management lead, but the proposed Copilot use cases feel disconnected from how employees actually work day to day. Which addition to the team would best address this gap?

- **A.** Include additional IT administrators who can configure more Copilot settings and tenant policies so that a larger number of features are enabled for every department at once.
- **B.** Include a group of senior executives who can approve budgets quickly so that any Copilot use case proposed by IT can move into production without further review.
- **C.** Include external technology vendors who can demonstrate generic Copilot capabilities and recommend the use cases that have proven most popular across their other clients.
- **D.** Include representatives from individual business units who understand departmental workflows and can identify and prioritize high-value, realistic Copilot use cases for their teams.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Incorrect. Enabling more features does not make use cases relevant to how employees work. The gap is the absence of business-domain knowledge on the team, which requires business unit representation rather than more IT configuration. Reference: <https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/strategy/define-your-team>
- **B.** Incorrect. Fast budget approval does not ensure that use cases reflect real work, and removing review introduces risk. The team needs business unit perspective to source relevant scenarios, not just faster funding decisions. Reference: <https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/strategy/define-your-team>
- **C.** Incorrect. Generic vendor recommendations are not grounded in Fabrikam's specific workflows. Identifying realistic, high-value scenarios requires internal employees who understand the organization's actual processes. Reference: <https://learn.microsoft.com/en-us/training/modules/explore-microsoft-adoption-framework/>
- **D.** Correct. Business unit representatives bring frontline knowledge of real workflows, ensuring use cases are practical and relevant. Their cross-functional input is essential for prioritizing scenarios that deliver genuine value to each department. Reference: <https://learn.microsoft.com/en-us/training/paths/explore-how-drive-adoption-microsoft-copilot-m365/>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAB-731%20f3fccbc8%5D%20You%20are%20the%20Chief%20Transformation%20Officer%20at%20Fabrikam%20assembl&exam=AB-731&question=f3fccbc8>)

</details>

## <a id="q-a9ac4bb8"></a>Question 7 · ID a9ac4bb8

*Domain: Identify the business value of generative AI solutions*

You are the VP of Technology at Contoso and your engineering team has built an AI assistant using a foundation model with a lengthy system prompt containing dozens of few-shot examples for formatting customer responses. As more edge cases are added, the system prompt has grown significantly, increasing both token costs and response latency. What training approach should you recommend to address this issue?

- **A.** Replace the current model with a larger foundation model that has a bigger context window, because larger models can process longer system prompts more efficiently at scale.
- **B.** Remove all few-shot examples from the system prompt and rely entirely on the base model's general knowledge, because a well-trained foundation model does not need examples.
- **C.** Increase the number of deployed model instances to process requests in parallel, which distributes the token cost across multiple deployments and reduces per-request latency.
- **D.** Fine-tune the foundation model on the expected input-output examples so the behavior is embedded in the model, reducing the need for lengthy system prompts.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Incorrect. A larger context window accommodates longer prompts but does not reduce token costs or latency. The prompt length still increases per-request costs. Fine-tuning addresses the root cause by embedding behavior into the model so fewer prompt tokens are needed. Reference: <https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/choose-ai-model>
- **B.** Incorrect. Removing all examples without fine-tuning would likely degrade output quality, especially for edge cases the base model does not handle well. Fine-tuning is the recommended approach to reduce prompt length while maintaining output quality. Reference: <https://learn.microsoft.com/en-us/azure/ai-foundry/concepts/fine-tuning-overview>
- **C.** Incorrect. Adding instances does not reduce per-request token costs or prompt length. Each instance still processes the full prompt, so costs per interaction remain the same. Fine-tuning directly addresses the issue by reducing the tokens needed in each request. Reference: <https://learn.microsoft.com/en-us/azure/ai-foundry/openai/how-to/fine-tuning-cost-management>
- **D.** Correct. Fine-tuning lets you embed expected output patterns directly into the model by training on representative examples. This eliminates the need to include many examples in each prompt, which reduces token consumption per request and improves response latency. Reference: <https://learn.microsoft.com/en-us/azure/ai-services/openai/concepts/fine-tuning-considerations>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAB-731%20a9ac4bb8%5D%20You%20are%20the%20VP%20of%20Technology%20at%20Contoso%20and%20your%20engineering&exam=AB-731&question=a9ac4bb8>)

</details>

## <a id="q-795ac4af"></a>Question 8 · ID 795ac4af

*Domain: Identify an implementation and adoption strategy for Microsoft's AI apps and services*

You are the IT director at Northwind Traders, where roughly 800 retail floor staff occasionally need a general-purpose AI chat tool for web-grounded questions but almost never work inside Word, Excel, or Outlook. Leadership wants to avoid unnecessary spending. Which Copilot licensing approach best fits these occasional, lightweight needs?

- **A.** Configure pay-as-you-go consumption billing through Azure so each retail staff member is charged a per-message fee every time they use the general web chat experience.
- **B.** Provide Microsoft 365 Copilot Chat, which is included at no additional cost with eligible Microsoft 365 subscriptions, for their occasional web-grounded chat needs and avoid purchasing paid per-user licenses for this group.
- **C.** Purchase a paid per-user Microsoft 365 Copilot license for every retail floor staff member so all 800 have identical access, even though most of them will rarely open the assistant.
- **D.** Decline to give retail floor staff any AI access, because Microsoft AI chat experiences are only available to users who hold a paid per-user Copilot subscription.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Incorrect. The web-grounded Copilot Chat experience is included at no extra cost; pay-as-you-go billing applies to consumption of custom agents, not basic chat. Charging per message for general chat is unnecessary here. Reference: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/billing-licensing-overview>
- **B.** Correct. Microsoft 365 Copilot Chat offers free, web-grounded chat for users who have an eligible Microsoft 365 subscription. For staff who only need occasional general-purpose chat and rarely use Office apps, the included tier meets the need without the cost of paid per-user Copilot licenses. Reference: <https://learn.microsoft.com/en-us/microsoft-365/copilot/microsoft-365-copilot-overview>
- **C.** Incorrect. Buying paid per-user licenses for users with only occasional, lightweight needs wastes budget. Per-user subscriptions are best reserved for users who work heavily inside Microsoft 365 apps every day. Reference: <https://learn.microsoft.com/en-us/copilot/microsoft-365/microsoft-365-copilot-licensing>
- **D.** Incorrect. A free, included chat tier exists for eligible Microsoft 365 subscribers, so denying access is unwarranted. Lightweight chat needs can be met without any paid Copilot license.

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAB-731%20795ac4af%5D%20You%20are%20the%20IT%20director%20at%20Northwind%20Traders%2C%20where%20roughly%20&exam=AB-731&question=795ac4af>)

</details>

## <a id="q-d4e5e493"></a>Question 9 · ID d4e5e493

*Domain: Identify the business value of generative AI solutions*

Your organization, Adventure Works, is deploying a generative AI assistant for customer support agents. The team is concerned that the AI model may generate fabricated responses that do not reflect actual company policies. A technical advisor recommends implementing retrieval-augmented generation (RAG) with Azure AI Search to ground the model's responses. What best describes how Azure AI Search contributes to grounding in a RAG architecture?

- **A.** Azure AI Search replaces the language model entirely by generating customer support responses directly from pre-written answer templates stored in the search index without any generative AI involvement.
- **B.** Azure AI Search directly modifies the language model's internal parameters to prevent it from generating any content that is not found in the company's indexed document library.
- **C.** Azure AI Search retrieves relevant content from indexed company data and provides it as context to the language model, so responses are based on actual organizational information.
- **D.** Azure AI Search monitors the language model's outputs in real time and automatically blocks any response that contains information not found in an indexed document before it reaches the user.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Incorrect. Azure AI Search is a retrieval engine, not a generative model. In RAG, Azure AI Search provides relevant documents to the language model, which then generates natural language responses. Both components work together in the architecture. Reference: <https://learn.microsoft.com/en-us/azure/search/retrieval-augmented-generation-overview>
- **B.** Incorrect. Azure AI Search does not modify the language model's parameters. In a RAG architecture, the search service retrieves relevant documents and provides them as input context to the model. The model itself remains unchanged; it uses the retrieved content to formulate grounded responses. Reference: <https://learn.microsoft.com/en-us/azure/search/retrieval-augmented-generation-overview>
- **C.** Correct. In a RAG architecture, Azure AI Search acts as the retrieval layer that finds and returns relevant content from the organization's indexed knowledge base. This content is then passed as grounding data to the language model, which uses it to formulate responses anchored in factual, company-specific information rather than relying solely on its training data. Reference: <https://learn.microsoft.com/en-us/azure/search/retrieval-augmented-generation-overview>
- **D.** Incorrect. Azure AI Search operates on the retrieval side of the RAG architecture, not as a real-time output filter. It provides relevant grounding data before the language model generates a response. It does not intercept or block model outputs after generation. Reference: <https://learn.microsoft.com/en-us/azure/search/retrieval-augmented-generation-overview>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAB-731%20d4e5e493%5D%20Your%20organization%2C%20Adventure%20Works%2C%20is%20deploying%20a%20generativ&exam=AB-731&question=d4e5e493>)

</details>

## <a id="q-9e9240c2"></a>Question 10 · ID 9e9240c2

*Domain: Identify the business value of generative AI solutions*

You are the CDO at Adventure Works evaluating a proposal to fine-tune a model so it produces product descriptions in your brand's distinctive voice. Before approving the project, you ask what prerequisite most determines whether fine-tuning will succeed. What is the most accurate response?

- **A.** Fine-tuning depends primarily on disabling the base model's general knowledge, because the brand voice can only emerge once the pretrained capabilities are fully removed.
- **B.** Fine-tuning depends on having a high-quality, representative dataset that matches the target task, because poor or unrepresentative training data leads to biased or unreliable outputs.
- **C.** Fine-tuning depends mainly on selecting the single largest available model, because output quality is determined by model size rather than by the data used to train it.
- **D.** Fine-tuning depends only on the volume of training examples, because any sufficiently large dataset will produce strong results regardless of its accuracy or consistency.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Incorrect. Fine-tuning builds on the base model's general capabilities rather than removing them. The model retains its broad knowledge while adapting to the brand voice through quality training data. Reference: <https://learn.microsoft.com/en-us/azure/foundry-classic/concepts/fine-tuning-overview>
- **B.** Correct. The quality and representativeness of training data is the primary determinant of fine-tuning success. Data that is accurate, consistent, and diverse enough to cover real scenarios produces reliable results, while poor data leads to overfitting, underfitting, or bias. Reference: <https://learn.microsoft.com/en-us/azure/foundry-classic/concepts/fine-tuning-overview>
- **C.** Incorrect. A larger base model does not compensate for poor training data. The representativeness and quality of the fine-tuning dataset is the decisive factor for output quality, not model size alone. Reference: <https://learn.microsoft.com/en-us/azure/foundry-classic/concepts/fine-tuning-overview>
- **D.** Incorrect. Volume alone does not ensure success; low-quality or inconsistent data degrades results even in large quantities. A smaller set of high-quality data is more valuable than a large set of poor data. Reference: <https://learn.microsoft.com/en-us/azure/foundry-classic/concepts/fine-tuning-overview>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAB-731%209e9240c2%5D%20You%20are%20the%20CDO%20at%20Adventure%20Works%20evaluating%20a%20proposal%20to%20&exam=AB-731&question=9e9240c2>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Microsoft. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← Microsoft exams](../README.md) · [All exams](../../README.md)
