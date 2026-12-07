[← GCP exams](../README.md) · [All exams](../../README.md)

# GCP GAIL: Generative AI Leader — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [20 more free questions and the full practice exam](<https://nex-arc-learning.com/gcp/gail>)

## <a id="q-e5afdbd8"></a>Question 1 · ID e5afdbd8

*Domain: Fundamentals of gen AI*

A customer-support SaaS company wants a Google model to better handle its product-specific terminology and resolution patterns by training it further on its own labeled archive of previously resolved support tickets. Which foundation model selection criterion is most relevant?

- **A.** Reliability — the dependability and consistency of the model's outputs.
- **B.** Context window — the quantity of text a model can process per prompt.
- **C.** Modality — the variety of data formats, like text and images, the model can accept and generate.
- **D.** Fine-tuning — further training a base model on an organization's labeled data.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Incorrect because reliability refers to producing dependable, consistent results, which does not describe adapting the model to product-specific language with the company's data. Reference: <https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/google-models>
- **B.** Incorrect because context window concerns how much text a model takes per prompt, not whether it can be specialized using proprietary training data. Reference: <https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/google-models>
- **C.** Incorrect because modality refers to supported data types and is unrelated to specializing the model on the company's own labeled ticket archive. Reference: <https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/capabilities/design-multimodal-prompts>
- **D.** Correct because fine-tuning is the criterion for further training a base model on an organization's own labeled data so it better handles specialized terminology, which precisely matches using the labeled ticket archive. Reference: <https://docs.cloud.google.com/vertex-ai/generative-ai/docs/model-reference/tuning>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BGAIL%20e5afdbd8%5D%20A%20customer-support%20SaaS%20company%20wants%20a%20Google%20model%20to%20bett&exam=GAIL&question=e5afdbd8>)

</details>

## <a id="q-0ff1a756"></a>Question 2 · ID 0ff1a756

*Domain: Fundamentals of gen AI*

A financial services firm has thousands of unstructured policy documents and PDF manuals. Employees waste time hunting through them for answers, so the company wants to build an internal assistant that lets staff ask natural-language questions and receive accurate answers grounded in those documents. Which Google Cloud offering should they use?

- **A.** Use Vertex AI Search to build a search application over the unstructured documents and return grounded, natural-language answers.
- **B.** Use Cloud Storage to build a search application over the unstructured documents and return grounded, natural-language answers.
- **C.** Use BigQuery to build a search application over the unstructured documents and return grounded, natural-language answers.
- **D.** Use the Document AI API to build a search application over the unstructured documents and return grounded, natural-language answers.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct because Vertex AI Search lets organizations build search and question-answering applications over unstructured content such as PDFs and manuals, returning relevant, grounded answers from the documents. This directly meets the firm's need. Reference: <https://cloud.google.com/generative-ai-app-builder/docs/create-datastore-ingest>
- **B.** Incorrect because Cloud Storage stores the unstructured document files but does not provide search or natural-language question-answering capabilities over their content on its own. Reference: <https://cloud.google.com/storage/docs/introduction>
- **C.** Incorrect because BigQuery is a data warehouse for analyzing structured data and is not designed to index unstructured PDFs and manuals to provide grounded natural-language answers. Reference: <https://cloud.google.com/bigquery/docs/introduction>
- **D.** Incorrect because the Document AI API parses documents and extracts fields into structured data, but it is not a search-and-answer engine for letting employees query a document collection conversationally. Reference: <https://cloud.google.com/document-ai/docs/overview>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BGAIL%200ff1a756%5D%20A%20financial%20services%20firm%20has%20thousands%20of%20unstructured%20poli&exam=GAIL&question=0ff1a756>)

</details>

## <a id="q-8cb7ce8e"></a>Question 3 · ID 8cb7ce8e

*Domain: Google Cloud's gen AI offerings*

A retail company wants to improve its customer service by allowing customers to submit photos of damaged products alongside their text descriptions. The customer service team needs an AI solution that can analyze both the image and the customer's written complaint to generate appropriate response recommendations. Which capability of the Gemini API should the company leverage?

- **A.** Multimodal prompts that include both text and images as inputs to generate contextual text responses.
- **B.** Using Imagen to generate synthetic images of product damage for training a separate classification model.
- **C.** Implementing a custom machine learning pipeline with AutoML Vision for image classification only.
- **D.** Deploying a separate Cloud Vision API instance to analyze images independently from the text processing.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct because the Gemini API supports multimodal prompt requests where you can use more than one modality, or type of input, in a prompt. This allows combining customer photos of damaged products with their text descriptions to generate appropriate response recommendations. Gemini models can understand and process text, images, and other data types simultaneously to provide comprehensive analysis. Reference: <https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/models/inference>
- **B.** Incorrect because Imagen is designed for generating images from text prompts, not for understanding and analyzing existing images alongside text input. The company needs to analyze customer-submitted photos, not create new images. Reference: <https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/models/inference>
- **C.** Incorrect because AutoML Vision is designed for specific image classification tasks and does not combine text understanding with image analysis in a single model. The Gemini API's multimodal capability provides this integrated functionality. Reference: <https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/models/inference>
- **D.** Incorrect because using separate APIs would not provide the integrated analysis needed to understand both the image and text context together. Gemini's multimodal capability can process both inputs simultaneously for better contextual understanding. Reference: <https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/models/inference>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BGAIL%208cb7ce8e%5D%20A%20retail%20company%20wants%20to%20improve%20its%20customer%20service%20by%20al&exam=GAIL&question=8cb7ce8e>)

</details>

## <a id="q-7cdc7b2c"></a>Question 4 · ID 7cdc7b2c

*Domain: Google Cloud's gen AI offerings*

A company has both a Google Workspace deployment and various business applications like Salesforce and SAP. They want to create custom AI agents that can automate workflows across all these systems while maintaining centralized governance, security, and compliance. Which Google Cloud offering should they choose?

- **A.** Gemini for Google Workspace
- **B.** Gemini Code Assist Enterprise
- **C.** Vertex AI Agent Builder
- **D.** Gemini Enterprise

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Incorrect because while Gemini for Google Workspace provides AI assistance within Workspace apps like Gmail, Docs, and Sheets, it does not natively connect to external business applications like Salesforce and SAP or provide the centralized agent governance capabilities that Gemini Enterprise offers for cross-platform workflow automation. Reference: <https://cloud.google.com/ai/gemini-for-work>
- **B.** Incorrect because Gemini Code Assist Enterprise is specifically designed for developer productivity with AI-powered coding assistance, code completion, and code customization based on private repositories. It is not designed for creating business workflow agents that connect to Salesforce, SAP, and other enterprise applications. Reference: <https://cloud.google.com/products/gemini/code-assist>
- **C.** Incorrect because while Vertex AI Agent Builder is a platform for building custom AI agents, Gemini Enterprise provides a more comprehensive solution specifically designed for enterprise-wide agent deployment with pre-built connectors to business applications, no-code agent creation tools, and centralized governance for all agents. Reference: <https://cloud.google.com/products/agent-builder>
- **D.** Correct because Gemini Enterprise is an advanced agentic platform that brings Google AI to every employee for every workflow. It securely connects to your company's data wherever it lives—in Google Workspace and Microsoft 365, business apps like Salesforce and SAP, or datastores like BigQuery—to give agents relevant context. It provides centralized visibility and control over all agents, permissions, and policies from a single platform, and helps meet security, compliance, and sovereignty requirements. Reference: <https://cloud.google.com/gemini-enterprise>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BGAIL%207cdc7b2c%5D%20A%20company%20has%20both%20a%20Google%20Workspace%20deployment%20and%20various&exam=GAIL&question=7cdc7b2c>)

</details>

## <a id="q-b006a31f"></a>Question 5 · ID b006a31f

*Domain: Google Cloud's gen AI offerings*

A field sales representative wants a free, ready-to-use conversational assistant on their phone to ask quick everyday questions and draft short messages between client visits, with no subscription and nothing to configure beforehand. Which Gemini offering best fits this need?

- **A.** Gemini Advanced, a paid subscription aimed at users who need Google's most capable models for especially complex and demanding work.
- **B.** The Gemini app, a no-cost conversational assistant that is ready to use right away for everyday questions and quick drafting.
- **C.** Gems, which first require the user to create and configure a customized assistant before it can help with a recurring task.
- **D.** Google Workspace with Gemini, which adds AI features inside paid productivity tools rather than offering a standalone free chat assistant.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Incorrect because Gemini Advanced is a paid plan targeted at complex, demanding workloads, which is more than the representative needs. The requirement is a free, simple assistant for quick questions, not premium model capability. Reference: <https://support.google.com/gemini/answer/14517446>
- **B.** Correct because the Gemini app provides immediate, no-cost conversational assistance for writing, planning, and quick everyday tasks without any setup. This matches the representative's need for fast, on-the-go help between visits with nothing to configure first. Reference: <https://support.google.com/gemini/answer/13275745>
- **C.** Incorrect because Gems must be set up and configured before use, which adds preparation the representative explicitly wants to avoid. They are suited to repeatable, specialized tasks rather than spontaneous everyday questions. Reference: <https://support.google.com/gemini/answer/15235603>
- **D.** Incorrect because Workspace with Gemini integrates AI into paid productivity applications rather than providing a free standalone conversational assistant. It does not match the request for a no-cost, ready-to-use chat tool. Reference: <https://support.google.com/a/answer/15756885>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BGAIL%20b006a31f%5D%20A%20field%20sales%20representative%20wants%20a%20free%2C%20ready-to-use%20conv&exam=GAIL&question=b006a31f>)

</details>

## <a id="q-c0dfbf3d"></a>Question 6 · ID c0dfbf3d

*Domain: Fundamentals of gen AI*

An advertising agency wants to create cinematic short video clips for a brand campaign by describing scenes in natural language, avoiding the cost of filming. They need a Google foundation model that generates high-quality video directly from text prompts. Which model should they use?

- **A.** Use Veo to generate high-quality, cinematic video clips directly from descriptive text prompts for the campaign.
- **B.** Use Gemma to generate the promotional videos, because this open model is optimized for text-to-video synthesis.
- **C.** Use Gemini to produce the video advertisements, because its main function is rendering cinematic footage from text prompts.
- **D.** Use Imagen to create the cinematic video clips, because it specializes in generating motion video directly from text.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct because Veo is Google's video generation model that produces high-quality, cinematic video from text prompts, making it the right fit for generating ad footage from scene descriptions. Reference: <https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/video/overview>
- **B.** Incorrect because Gemma is a lightweight open text model with no text-to-video generation capability. Reference: <https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/open-models/use-gemma>
- **C.** Incorrect because Gemini is a multimodal reasoning model and is not designed as a text-to-video generation model for cinematic footage. Reference: <https://docs.cloud.google.com/gemini-enterprise-agent-platform/models>
- **D.** Incorrect because Imagen specializes in generating and editing still images from text and does not produce motion video. Reference: <https://cloud.google.com/vertex-ai/generative-ai/docs/image/overview>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BGAIL%20c0dfbf3d%5D%20An%20advertising%20agency%20wants%20to%20create%20cinematic%20short%20video%20&exam=GAIL&question=c0dfbf3d>)

</details>

## <a id="q-6b3564a2"></a>Question 7 · ID 6b3564a2

*Domain: Techniques to improve gen AI model output*

A public health agency wants its citizen-facing generative AI assistant to provide answers based on current publicly available information from across the web, such as ongoing advisories and widely reported public developments. Which Google Cloud grounding offering should they choose?

- **A.** Grounding with Google Search, which connects the model to up-to-date public information drawn from across the web.
- **B.** AutoML, used to train a custom model on the agency's historical advisory records.
- **C.** Vertex AI Search, which grounds responses in the agency's own first-party documents and internal data stores.
- **D.** A third-party dataset licensed from an external public-records data vendor.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct because the agency needs broadly available, current public facts rather than internal records. Grounding with Google Search anchors responses to world knowledge and timely public web information, which suits citizen-facing questions about ongoing public developments. Reference: <https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/grounding/grounding-with-google-search>
- **B.** Incorrect because AutoML builds custom models from existing data and does not anchor responses to current public web information, so it does not address the need for up-to-date public facts. Reference: <https://cloud.google.com/vertex-ai/docs/beginner/beginners-guide>
- **C.** Incorrect because Vertex AI Search anchors answers to the organization's own internal content, which would not capture the constantly updated public web information the agency wants to surface to citizens. Reference: <https://cloud.google.com/generative-ai-app-builder/docs/grounded-gen>
- **D.** Incorrect because a licensed third-party dataset is a fixed external source and is not designed to deliver the current, openly available public web information this scenario requires. Reference: <https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/grounding/overview>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BGAIL%206b3564a2%5D%20A%20public%20health%20agency%20wants%20its%20citizen-facing%20generative%20A&exam=GAIL&question=6b3564a2>)

</details>

## <a id="q-9b0b534d"></a>Question 8 · ID 9b0b534d

*Domain: Techniques to improve gen AI model output*

A boutique law-tech startup adopts a general-purpose foundation model from Vertex AI Model Garden to answer questions about a highly specialized area of maritime insurance law. The model produces shallow, incomplete answers because this niche subject was barely represented in its training data. Which foundation model limitation does this scenario best illustrate?

- **A.** Data dependency
- **B.** Edge cases
- **C.** Hallucination
- **D.** Knowledge cutoff

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct because a foundation model's quality depends on the coverage and quality of its training data; when a specialized domain is underrepresented, the model produces shallow or incomplete answers. This is precisely the data dependency limitation, and practices such as fine-tuning or grounding in domain documents would address it. Reference: <https://cloud.google.com/vertex-ai/docs/generative-ai/learn/model-garden>
- **B.** Incorrect because edge cases refer to rare or unusual inputs that fall outside typical scenarios. The problem here is an entire specialized domain being thinly represented in training data, which points to data dependency rather than isolated unusual queries. Reference: <https://cloud.google.com/vertex-ai/generative-ai/docs/model-reference/tuning>
- **C.** Incorrect because hallucination means confidently generating fabricated or false information. Here the model gives thin but not invented answers, reflecting a gap in training coverage rather than the manufacture of false facts. Reference: <https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/responsible-ai>
- **D.** Incorrect because knowledge cutoff is a time-based limitation where the model lacks information about events after its training date. The scenario is about a niche topic poorly covered in training, not about recent events the model missed. Reference: <https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/grounding/grounding-with-google-search>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BGAIL%209b0b534d%5D%20A%20boutique%20law-tech%20startup%20adopts%20a%20general-purpose%20foundat&exam=GAIL&question=9b0b534d>)

</details>

## <a id="q-d8875069"></a>Question 9 · ID d8875069

*Domain: Business strategies for a successful gen AI solution*

A bank is evaluating a gen AI solution to help assess loan applications. The model would be trained on years of historical lending decisions, but leadership recognizes that those past decisions reflect patterns that disadvantaged certain demographic groups. What is the most important business implication the bank should consider before deployment?

- **A.** The model may learn and perpetuate the historical bias in the data, producing unfair outcomes for affected groups and exposing the bank to reputational and regulatory risk.
- **B.** Bias in the training data is beneficial because it ensures the model faithfully mirrors the bank's real-world historical approval rates for consistency.
- **C.** The presence of bias only affects internal accuracy metrics and therefore has no meaningful bearing on compliance obligations or customer trust.
- **D.** The model will automatically neutralize the historical bias because generative AI is designed to generalize beyond the specific examples in its training data.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct because a model trained on biased historical data tends to reproduce and even amplify those patterns, leading to unfair treatment of certain groups. For a regulated industry like lending, this creates significant reputational, legal, and responsible AI compliance risks that must be addressed before deployment. Reference: <https://docs.cloud.google.com/gemini-enterprise-agent-platform/machine-learning/training/overview>
- **B.** Incorrect because faithfully reproducing discriminatory historical patterns is precisely the harm to avoid. Mirroring biased approval rates would entrench unfair outcomes rather than support responsible deployment. Reference: <https://cloud.google.com/architecture/framework/security/use-ai-securely-and-responsibly>
- **C.** Incorrect because biased outcomes directly affect fairness, customer trust, and regulatory compliance, not just accuracy scores. Treating bias as a purely technical metric understates its business consequences.
- **D.** Incorrect because generative models do not automatically correct bias; they reflect the patterns present in their training data. Assuming the model will self-correct ignores a well-documented data quality risk. Reference: <https://docs.cloud.google.com/gemini-enterprise-agent-platform>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BGAIL%20d8875069%5D%20A%20bank%20is%20evaluating%20a%20gen%20AI%20solution%20to%20help%20assess%20loan%20a&exam=GAIL&question=d8875069>)

</details>

## <a id="q-c65fa253"></a>Question 10 · ID c65fa253

*Domain: Business strategies for a successful gen AI solution*

An e-commerce company's customer experience director wants to deploy a 24/7 virtual agent that resolves common shopping and order questions through the website, mobile app, and phone line, reducing wait times without hiring more staff. Which Google Cloud offering best fits this need?

- **A.** Gemini for Google Workspace, to enhance employee productivity inside Workspace apps.
- **B.** Agent Assist, to give live human support representatives real-time suggestions during calls.
- **C.** Conversational Agents, to automate customer self-service across web, app, and phone.
- **D.** Conversational Insights, to analyze contact center conversations for quality trends.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Incorrect because Gemini for Google Workspace enhances internal employee productivity inside apps like Gmail and Docs and is not designed to power customer-facing virtual agents across a website, app, and phone line. Reference: <https://knowledge.workspace.google.com/admin/generative-ai/workspace-with-gemini/google-workspace-with-gemini?visit_id=639201296789821936-1343642860&rd=1>
- **B.** Incorrect because Agent Assist supports live human representatives with real-time suggestions during interactions rather than providing the fully automated self-service virtual agent needed to resolve common customer questions on its own. Reference: <https://docs.cloud.google.com/dialogflow/cx/docs>
- **C.** Correct because Conversational Agents, part of Google Cloud's Customer Engagement Suite, let businesses build and deploy virtual agents that handle customer conversations across web, mobile, and voice channels, providing 24/7 self-service for common questions. This directly addresses the director's goal of reducing wait times without adding staff. Reference: <https://cloud.google.com/dialogflow/cx/docs/concept/agent>
- **D.** Incorrect because Conversational Insights analyzes contact center conversation data to surface trends and quality metrics; it does not deploy the interactive virtual agent needed to answer customers in real time.

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BGAIL%20c65fa253%5D%20An%20e-commerce%20company's%20customer%20experience%20director%20wants%20t&exam=GAIL&question=c65fa253>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Google. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← GCP exams](../README.md) · [All exams](../../README.md)
