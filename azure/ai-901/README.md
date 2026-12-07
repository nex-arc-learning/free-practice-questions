[← Azure exams](../README.md) · [All exams](../../README.md)

# Azure AI-901: Azure AI Fundamentals — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [10 more free questions and the full practice exam](<https://nex-arc-learning.com/azure/ai-901>)

## <a id="q-79501692"></a>Question 1 · ID 79501692

*Domain: Implement AI solutions by using Microsoft Foundry*

Every call your Python application makes to a Foundry deployment through the Responses API returns 404 Not Found. The project endpoint in your code includes /api/projects/ followed by the project name, and the same credential works for other project calls. What should you check first?

- **A.** That the model behind the deployment supports the Responses API rather than only chat completions.
- **B.** That the value in the model parameter matches the deployment name shown in the Foundry portal.
- **C.** That the deployment's tokens-per-minute allocation has not been consumed by other deployments.
- **D.** That your account holds the role required to run inference on the Foundry resource.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Wrong because a deployment that cannot serve the Responses API returns 400 Model not supported, and the documented remedy is to call chat.completions.create instead. That is a different status code from the one the application receives. Reference: <https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/endpoints>
- **B.** Microsoft's troubleshooting guidance attributes 404 Not Found to a wrong endpoint or deployment name, and asks you to confirm both that the endpoint URL includes /api/projects/ with your project name and that the deployment name matches the portal. The stem already confirms the endpoint half, which leaves the name in the model parameter. Reference: <https://learn.microsoft.com/en-us/azure/foundry/foundry-models/how-to/generate-responses>
- **C.** Wrong because tokens-per-minute quota is assigned per region and per model and then allocated to each deployment as you create it. Exhausting it blocks new deployments and throttles traffic; it does not make an existing deployment unresolvable. Reference: <https://learn.microsoft.com/en-us/azure/foundry/foundry-models/how-to/deploy-foundry-models>
- **D.** Wrong because a missing or expired credential surfaces as 401 Unauthorized, with the documented fix of assigning the inference role on the resource. The stem also states the same credential succeeds on other project calls. Reference: <https://learn.microsoft.com/en-us/azure/foundry/foundry-models/how-to/generate-responses>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAI-901%2079501692%5D%20Every%20call%20your%20Python%20application%20makes%20to%20a%20Foundry%20deploy&exam=AI-901&question=79501692>)

</details>

## <a id="q-05990a8d"></a>Question 2 · ID 05990a8d

*Domain: Identify AI concepts and capabilities*

You must classify 500 short support tickets with a single Foundry chat model deployment. Pasting all 500 tickets into one prompt exceeds the model's context window. Each ticket needs its own one-line label in the reply. How should you structure the calls?

- **A.** Send the tickets in batches whose prompt tokens and expected labels together fit the model's context window.
- **B.** Ask the model to label only the tickets that fit, then resend the same full prompt for the rest.
- **C.** Request a higher tokens-per-minute quota for the deployment so that the single large prompt is admitted.
- **D.** Raise the requested output-token value for the one large request so that the 500 labels fit in the reply.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** The combined token count of the messages you send plus the requested output tokens must stay within the model's limit, and Microsoft states that it is your responsibility to keep the prompt and the completion inside that limit. Sizing each batch so its tickets and its labels fit together is the way to honor a budget that input and output share. Reference: <https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/chatgpt>
- **B.** Wrong because the oversized prompt is rejected before the model can act on any instruction inside it, and resending the identical prompt repeats the same oversized input. Reference: <https://learn.microsoft.com/en-us/agent-framework/journey/llm-fundamentals>
- **C.** Wrong because quota is throughput assigned per region, model, and deployment, while the context window is a fixed property of the model that bounds one request. More quota per minute does not widen one request's budget. Reference: <https://learn.microsoft.com/en-us/azure/developer/ai/gen-ai-concepts-considerations-developers>
- **D.** Wrong because the request already fails on its input size, and the requested output is added to that total rather than carved out of it. Asking for more generation makes the combined figure larger, not smaller. Reference: <https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/chatgpt>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAI-901%2005990a8d%5D%20You%20must%20classify%20500%20short%20support%20tickets%20with%20a%20single%20Fo&exam=AI-901&question=05990a8d>)

</details>

## <a id="q-300e72bf"></a>Question 3 · ID 300e72bf

*Domain: Implement AI solutions by using Microsoft Foundry*

Your finance team writes support notes that refer to bank account numbers by the in-house abbreviation BAN. Text PII detection returns no entity for those values, although it detects the same numbers in notes that spell the term out in full. What should you configure on the request?

- **A.** Add BAN to the request's piiCategories list so it is returned as a category.
- **B.** Add BAN to the value exclusion list so the abbreviation is treated as financial data.
- **C.** Define BAN as an entity synonym that maps to the bank account number entity type.
- **D.** Disable strict entity validation so the abbreviated values pass the service's checks.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** piiCategories selects among the service's predefined entity categories, whose names are fixed and documented. It cannot introduce a category named after a token from your own vocabulary. Reference: <https://learn.microsoft.com/en-us/azure/ai-services/language-service/personally-identifiable-information/concepts/entity-categories>
- **B.** The value exclusion policy names values that should stay undetected and unredacted, such as the terms a police department wants left visible. It suppresses output rather than adding detections. Reference: <https://learn.microsoft.com/en-us/azure/ai-services/language-service/personally-identifiable-information/how-to/adapt-to-domain-pii>
- **C.** The entitySynonyms feature exists for exactly this case: it lets you define custom synonyms for a supported entity type so the prebuilt model recognizes specialized, informal, or abbreviated vocabulary it does not understand by default. Microsoft's own example maps the abbreviation BAN onto the international bank account number type, with the synonym's language specified. Reference: <https://learn.microsoft.com/en-us/azure/ai-services/language-service/personally-identifiable-information/how-to/adapt-to-domain-pii>
- **D.** Entity validation checks detected values for integrity to limit false positives and can be switched off for latency-sensitive workloads. It never teaches the model new vocabulary, so the abbreviation still maps to no entity type. Reference: <https://learn.microsoft.com/en-us/azure/ai-services/language-service/personally-identifiable-information/how-to/redact-text-pii>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAI-901%20300e72bf%5D%20Your%20finance%20team%20writes%20support%20notes%20that%20refer%20to%20bank%20ac&exam=AI-901&question=300e72bf>)

</details>

## <a id="q-b1bce14a"></a>Question 4 · ID b1bce14a

*Domain: Identify AI concepts and capabilities*

A gaming community lets members upload screenshots and fan artwork to public galleries. Before a picture appears in a gallery, the platform must flag imagery that shows violence or sexual content, and moderators want a rating per category so that borderline pictures can be handled differently from extreme ones. Which Azure AI Content Safety capability should the upload pipeline call?

- **A.** Call the Prompt Shields API on each uploaded picture and block the submissions it flags.
- **B.** Add the unwanted material to a blocklist and reject each submission that the blocklist matches.
- **C.** Call the Analyze image API on each uploaded picture and route the submission on the returned ratings.
- **D.** Call the groundedness detection API on each uploaded picture and block the submissions it flags.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Wrong because Prompt Shields scans text for the risk of a user input attack on a large language model, and its documented input limit is a prompt of characters plus supporting documents. It defends a model against jailbreak prompts and inspects no image content. Reference: <https://learn.microsoft.com/en-us/azure/ai-services/content-safety/overview>
- **B.** Wrong because blocklists customize text moderation: you upload your own list of blocklist items, which are terms matched against submitted text alongside the built-in categories. A gallery upload carries artwork rather than wording, so there is nothing for a term list to match. Reference: <https://learn.microsoft.com/en-us/azure/ai-services/content-safety/how-to/use-blocklist>
- **C.** The Analyze image API scans images for sexual content, violence, hate, and self-harm with multi-severity levels. Content Safety applies the same four harm categories to text and images, and every flagged category comes back with a severity rating that indicates how serious the flagged content is, which is what lets moderators separate borderline uploads from extreme ones. References: <https://learn.microsoft.com/en-us/azure/ai-services/content-safety/concepts/harm-categories> and <https://learn.microsoft.com/en-us/azure/ai-services/content-safety/overview>
- **D.** Wrong because groundedness detection checks whether the text responses of large language models are grounded in the source materials that users supply, working from grounding sources and a query. It audits generated wording against sources and has no harm categories for pictures. Reference: <https://learn.microsoft.com/en-us/azure/ai-services/content-safety/overview>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAI-901%20b1bce14a%5D%20A%20gaming%20community%20lets%20members%20upload%20screenshots%20and%20fan%20a&exam=AI-901&question=b1bce14a>)

</details>

## <a id="q-c8d67b0f"></a>Question 5 · ID c8d67b0f

*Domain: Implement AI solutions by using Microsoft Foundry*

A Python app holds one TextAnalyticsClient for Azure Language in Foundry Tools and submits volunteer feedback notes to recognize\_entities. The notes arrive in many languages, and the source system records no language for them. Each note must be filed under its language and analyzed with that language. What should the app do?

- **A.** Send the notes to recognize\_entities once per common language code and keep whichever run returns more entities.
- **B.** Set the language argument on recognize\_entities to the code that most of the notes use.
- **C.** Call detect\_language with the notes on that client, then pass each returned code as the note's language.
- **D.** Read each note's language from the tags that come back with its recognized entities.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Wrong because the number of entities returned is not evidence of the language a note is written in; a run made with the wrong code can still return entities. The documented pattern is to state which supported language the text is in, not to infer it from output volume. Reference: <https://learn.microsoft.com/en-us/azure/ai-services/language-service/named-entity-recognition/how-to-call>
- **B.** Wrong because that argument applies one code to the whole batch, and only a language carried on an individual document overrides it. Notes in other languages would be analyzed under the wrong code, and the app would still hold no language value to file them by. Reference: <https://learn.microsoft.com/en-us/python/api/azure-ai-textanalytics/azure.ai.textanalytics.textanalyticsclient?view=azure-python>
- **C.** detect\_language accepts the same documents list on the same client and returns, for each document, the main language with its readable name, ISO 639-1 code and confidence score. The app stores that code as the note's language and supplies it on the recognize\_entities call for the same note. References: <https://learn.microsoft.com/en-us/python/api/overview/azure/ai-textanalytics-readme?view=azure-python> and <https://learn.microsoft.com/en-us/azure/ai-services/language-service/language-detection/overview>
- **D.** Wrong because NER returns type, tags and metadata per entity, and a tag expresses that entity's place in the type hierarchy with a confidence score, such as Seattle carrying City, GPE and Location. No tag reports the language of the document. Reference: <https://learn.microsoft.com/en-us/azure/ai-services/language-service/named-entity-recognition/how-to-call>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAI-901%20c8d67b0f%5D%20A%20Python%20app%20holds%20one%20TextAnalyticsClient%20for%20Azure%20Languag&exam=AI-901&question=c8d67b0f>)

</details>

## <a id="q-91f00492"></a>Question 6 · ID 91f00492

*Domain: Identify AI concepts and capabilities*

An existing photo-sharing app shows a description under a picture as soon as the user finishes uploading it, inside the same web request that handled the upload. Its existing integration calls Analyze Image in Azure Vision in Foundry Tools with the Caption feature. What should the developer expect from that call?

- **A.** A webhook has to be registered first so that the service can post the description back when the analysis completes.
- **B.** The analysis comes back in the response to the same request that sent the picture.
- **C.** An operation identifier comes back, and the app polls that operation until the analysis finishes.
- **D.** The result is written to an output storage container that the app reads after the analysis finishes.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** No callback endpoint takes part in an Analyze Image call. The description is returned on the request itself, and a failure surfaces immediately as a non-success HTTP status code that the client library raises as an exception. Reference: <https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/how-to/call-analyze-image-40>
- **B.** The Analyze call is synchronous and blocks execution until the service returns the results or an error occurs, so the caption is available in the response to that request. Version 4.0 deliberately unified the visual features, Read included, into one synchronous API to give callers insights in a single call. Image Analysis 4.0 is deprecated and retires on September 25, 2028; existing customers should plan migration using <https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/migration-options>. Reference: <https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/how-to/call-analyze-image-40>
- **C.** Polling an operation identifier is the pattern for services that analyze content asynchronously. Image Analysis 4.0 was built the other way round, offering the Read engine and the other features in one synchronous API, so no identifier is issued for the caller to poll. Reference: <https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/overview-image-analysis>
- **D.** The service writes nothing to storage on the caller's behalf. The analysis is returned as JSON in the response body, where the caption is read from the captionResult section of that payload, so there is no container for the app to poll or read. Reference: <https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/concept-describe-images-40>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAI-901%2091f00492%5D%20An%20existing%20photo-sharing%20app%20shows%20a%20description%20under%20a%20pi&exam=AI-901&question=91f00492>)

</details>

## <a id="q-6b68e53d"></a>Question 7 · ID 6b68e53d

*Domain: Implement AI solutions by using Microsoft Foundry*

A compliance reviewer asks where Content Understanding processes the documents that your Python app submits by URL. The app calls begin\_analyze with an analyzer id and an inputs list only, and no location option is configured anywhere in the code. What should you tell the reviewer?

- **A.** In the resource's data zone, because the resource's geography sets that boundary
- **B.** In any Azure datacenter worldwide, because the processing location defaults to global
- **C.** In the datacenter hosting the mapped model deployment, because the analyzer calls it there
- **D.** In the resource's own region only, because the service endpoint fixes where work runs

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** dataZone is one of the three selectable processing location values, not the behaviour that applies when none is chosen. A request stays inside the resource's data zone only when the call asks for that value. Reference: <https://learn.microsoft.com/en-us/python/api/azure-ai-contentunderstanding/azure.ai.contentunderstanding.contentunderstandingclient?view=azure-python>
- **B.** processingLocation is an optional parameter whose documented default is global, and the global value states that data may be processed in any Azure data center globally. With nothing set on the client or the call, that default governs every submission the app makes. Reference: <https://learn.microsoft.com/en-us/rest/api/contentunderstanding/content-analyzers/analyze?view=rest-contentunderstanding-2025-11-01>
- **C.** Content Understanding does call the Foundry model deployments mapped in the resource defaults for generative work, but that mapping chooses which model runs, not the locations in which the service may process the submitted content. Reference: <https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/concepts/models-deployments>
- **D.** The endpoint routes the request to the Foundry resource but does not confine where the content may be processed. Holding processing to the resource's own geography requires setting processing\_location to geography explicitly. Reference: <https://learn.microsoft.com/en-us/rest/api/contentunderstanding/content-analyzers/analyze-binary?view=rest-contentunderstanding-2025-11-01>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAI-901%206b68e53d%5D%20A%20compliance%20reviewer%20asks%20where%20Content%20Understanding%20proce&exam=AI-901&question=6b68e53d>)

</details>

## <a id="q-6b1ee3b2"></a>Question 8 · ID 6b1ee3b2

*Domain: Implement AI solutions by using Microsoft Foundry*

A colleague published a prompt agent named support-triage in your Microsoft Foundry project. You are adding a lightweight Python script that invokes the published agent through the Responses API. The script sends the user's question and an agent reference on every call. Which identifier does that agent reference carry?

- **A.** A GUID agent identifier that Foundry generates for each agent
- **B.** The agent name stored in the project, optionally with a version
- **C.** The project display name, the resource group, and the agent's creation date
- **D.** The name of the model deployment that the agent definition uses

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Wrong because the documentation states that agents no longer have a GUID called AgentID; they are addressed by name and version instead. Building a lookup around a generated GUID leaves the request with no value that the agent reference schema accepts. Reference: <https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/runtime-components>
- **B.** Foundry stores agents as named, versioned assets, and the runtime article states that agents are identified by agent name and agent version. The Python sample passes an agent\_reference whose fields are the reference type and the agent name, with the version optional, so the name is what selects the stored definition. Reference: <https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/runtime-components>
- **C.** Wrong because the project is already fixed by the endpoint URL, which has the form <https://your-resource.services.ai.azure.com/api/projects/your-project-name>. Portal metadata such as a resource group or a creation date never appears in the request body. Reference: <https://learn.microsoft.com/en-us/python/api/overview/azure/ai-projects-readme>
- **D.** Wrong because a deployment name routes the request straight to a model deployment. The agent reference exists so that the request selects the stored definition, which supplies the model together with the instructions and tools the colleague configured. Reference: <https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/azure-functions>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAI-901%206b1ee3b2%5D%20A%20colleague%20published%20a%20prompt%20agent%20named%20support-triage%20in&exam=AI-901&question=6b1ee3b2>)

</details>

## <a id="q-ed0a42fd"></a>Question 9 · ID ed0a42fd

*Domain: Identify AI concepts and capabilities*

A legal team's Content Understanding analyzer processes service agreements. One required field is the agreement end date, which is never written on the page but follows from the stated start date and the term length. Which field method should you choose?

- **A.** An extract field combined with a routine in your application that computes the end date after every analyze call.
- **B.** A classify field, which returns one option from the predefined list of categories it declares.
- **C.** A generate field, which returns a value the model infers from the content it has analyzed.
- **D.** An extract field, which returns a value found directly in the document content.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** This pushes reasoning back into your own code, which is the build-your-own pattern Microsoft contrasts with the managed service's built-in reasoning, validation, and enrichment. The analyzer already supports inferred fields, and the extract half still has no printed value to read. Reference: <https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/choosing-right-ai-tool>
- **B.** Classify selects a value from a fixed set of categories and pairs with an enumeration of permitted options. A calculated calendar date has an unbounded range of possible values, so it cannot be enumerated. Reference: <https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/concepts/analyzer-reference>
- **C.** Microsoft gives this exact case for unstructured documents: Content Understanding can infer fields not explicitly present in the document, such as deriving a contract end date from a start date and duration. Generate produces values freely from the content and is documented as best for fields requiring interpretation. Reference: <https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/choosing-right-ai-tool>
- **D.** Extract captures values as they appear in the content and is intended for literal text extraction from a specific location. A date that appears nowhere on the page gives it nothing to capture. Reference: <https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/overview>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAI-901%20ed0a42fd%5D%20A%20legal%20team's%20Content%20Understanding%20analyzer%20processes%20serv&exam=AI-901&question=ed0a42fd>)

</details>

## <a id="q-037d5b50"></a>Question 10 · ID 037d5b50

*Domain: Implement AI solutions by using Microsoft Foundry*

A hotel concierge desktop tool uses the Speech SDK for Python to capture one short spoken request from a guest. The single-shot recognition call has completed, and the reason on the returned result shows that speech was recognized. What should the tool read to display the guest's words?

- **A.** Read the properties collection of the recognition result.
- **B.** Read the result\_id property of the recognition result.
- **C.** Read the offset value of the recognition result.
- **D.** Read the text property of the recognition result.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** The properties attribute returns other result values as a dictionary indexed by property id, which serves diagnostic and service settings. The recognized words are exposed directly by the result's text attribute, not through that collection. Reference: <https://learn.microsoft.com/en-us/azure/ai-services/speech-service/get-started-speech-to-text?pivots=programming-language-python>
- **B.** The result id is a unique identifier for one recognition result, useful for correlating log entries and events. It is an opaque identifier rather than the transcript of the utterance. Reference: <https://learn.microsoft.com/en-us/python/api/azure-cognitiveservices-speech/azure.cognitiveservices.speech.speechrecognitionresult?view=azure-python>
- **C.** The offset reports where the recognized speech begins inside the audio, expressed in ticks of one hundred nanoseconds. It locates the utterance and carries none of its words. Reference: <https://learn.microsoft.com/en-us/python/api/azure-cognitiveservices-speech/azure.cognitiveservices.speech.speechrecognitionresult?view=azure-python>
- **D.** The result's text attribute holds the normalized text that the speech recognition engine generated from the recognized input, which is what the tool displays. The documented Python flow prints that property in the branch where the reason reports recognized speech. Reference: <https://learn.microsoft.com/en-us/azure/ai-services/speech-service/how-to-recognize-speech?pivots=programming-language-python>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAI-901%20037d5b50%5D%20A%20hotel%20concierge%20desktop%20tool%20uses%20the%20Speech%20SDK%20for%20Pytho&exam=AI-901&question=037d5b50>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Microsoft. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← Azure exams](../README.md) · [All exams](../../README.md)
