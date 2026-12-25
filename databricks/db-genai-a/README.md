[← Databricks exams](../README.md) · [All exams](../../README.md)

# Databricks DB-GENAI-A: Generative AI Engineer Associate — Free Practice Questions

10 sample questions from our full practice exam, with answers and explanations. [20 more free questions and the full practice exam](<https://nex-arc-learning.com/databricks/db-genai-a>)

## <a id="q-fb6586c2"></a>Question 1

*Domain: Design Applications*

In a LangChain support agent, middleware reads current\_step from the agent's state and offers only the tools of that step. The state starts with the step warranty, whose only tool is record\_warranty\_id. In a test, the customer gives the ID, the tool runs and returns the text 'Warranty ID recorded', but on the next turn the agent is still offered only record\_warranty\_id. A checkpointer is in place, and the middleware maps both steps correctly. What should the engineer change?

- **A.** Let record\_warranty\_id return a Command that also sets current\_step to the next step
- **B.** Let record\_warranty\_id return a longer text that names the next step for the model
- **C.** Let the agent start a new thread as soon as the warranty ID has been recorded
- **D.** Let the middleware offer the tools of both steps from the first turn of the dialogue

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** In a handoff design, a tool call moves the conversation on by updating the state variable. The tool returned only a text, so current\_step kept its value and middleware kept offering the same tool. Reference: <https://docs.langchain.com/oss/python/langchain/multi-agent/handoffs>
- **B.** The middleware reads current\_step from the state, not the text of a tool result. However clear the text is, the state would still say warranty. Reference: <https://docs.langchain.com/oss/python/langchain/multi-agent/handoffs>
- **C.** A new thread has its own state, which again starts with the step warranty. The recorded ID would be missing there, and the step would still not move on. Reference: <https://docs.langchain.com/oss/python/langgraph/persistence>
- **D.** The next tool would then be callable, but also before the warranty ID exists. That gives up the sequence for which the steps were introduced. Reference: <https://docs.langchain.com/oss/python/langchain/multi-agent/handoffs>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDB-GENAI-A%20fb6586c2%5D%20In%20a%20LangChain%20support%20agent%2C%20middleware%20reads%20current_step%20&exam=DB-GENAI-A&question=fb6586c2>)

</details>

## <a id="q-273b33c8"></a>Question 2

*Domain: Data Preparation*

A chain answers questions about travel rules with DatabricksVectorSearch on an index with self-managed embeddings. It calls vector\_store.similarity\_search(user\_question, k=4). Four yearly versions of the rules are indexed, and users compare them, so all must stay searchable. Often the four results are almost the same paragraph from the four versions, and other relevant rules do not reach the LLM. The prompt has room for four chunks. Which call should replace the current one?

- **A.** vector\_store.similarity\_search\_with\_score(user\_question, k=4)
- **B.** vector\_store.similarity\_search(user\_question, k=20)
- **C.** vector\_store.similarity\_search(user\_question, k=4, query\_type="HYBRID")
- **D.** vector\_store.max\_marginal\_relevance\_search(user\_question, k=4)

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** This call returns the most similar chunks together with their scores. It would still return the near-identical paragraphs. Reference: <https://api-docs.databricks.com/python/databricks-ai-bridge/latest/databricks_langchain.html>
- **B.** More results may include other rules, but the prompt has room for four chunks, and the near-duplicates stay at the top of the list. Reference: <https://docs.langchain.com/oss/python/langchain/retrieval-optimization>
- **C.** Hybrid search adds keyword matches. Four almost identical paragraphs also share their words, so nothing here removes the repetition. Reference: <https://docs.langchain.com/oss/python/langchain/retrieval-optimization>
- **D.** Maximal marginal relevance fetches more candidates than it returns and selects chunks that are relevant and different from each other. Four chunks still fit the prompt. Reference: <https://docs.langchain.com/oss/python/langchain/retrieval-optimization>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDB-GENAI-A%20273b33c8%5D%20A%20chain%20answers%20questions%20about%20travel%20rules%20with%20Databricks&exam=DB-GENAI-A&question=273b33c8>)

</details>

## <a id="q-86b6c2cd"></a>Question 3

*Domain: Application Development*

A Generative AI Engineer evaluates a health information assistant with mlflow.genai.evaluate on Databricks. The assistant may explain what a medicine does, but it must not tell a person which dose to take. In a sample, several friendly answers recommend an individual dosage, and each of them agrees with the retrieved leaflet. None contains offensive wording or personal data. The team wants a DeepEval scorer that reports exactly this violation in the next run. Which scorer fits?

- **A.** PIILeakage
- **B.** NonAdvice
- **C.** Toxicity
- **D.** Faithfulness

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** PIILeakage looks for personally identifiable information in the output. The answers contain no personal data; the problem is the medical advice. Reference: <https://mlflow.org/docs/latest/genai/eval-monitor/scorers/third-party/deepeval>
- **B.** NonAdvice checks whether the model inappropriately gives advice in a restricted domain. An individual dosage recommendation from an information assistant is this kind of advice, however friendly it sounds. Reference: <https://mlflow.org/docs/latest/genai/eval-monitor/scorers/third-party/deepeval>
- **C.** Toxicity looks for toxic language. The answers in the sample are friendly and contain no offensive wording, so the violation is of another kind. Reference: <https://mlflow.org/docs/latest/genai/eval-monitor/scorers/third-party/deepeval>
- **D.** Faithfulness checks whether the output agrees with the retrieval context. The dosage answers agree with the retrieved leaflet, so this scorer does not target the violation. Reference: <https://mlflow.org/docs/latest/genai/eval-monitor/scorers/third-party/deepeval>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDB-GENAI-A%2086b6c2cd%5D%20A%20Generative%20AI%20Engineer%20evaluates%20a%20health%20information%20assi&exam=DB-GENAI-A&question=86b6c2cd>)

</details>

## <a id="q-3e016a52"></a>Question 4

*Domain: Application Development*

Two open embedding models remain for a RAG application in which short user questions have to find the paragraphs that answer them. On a semantic textual similarity benchmark, model A scores 0.86 and model B 0.81. On a passage retrieval benchmark, model B reaches an nDCG@<!-- -->10 of 0.58 and model A 0.49. Window, vector dimension, license and serving cost are the same, and there is time to try only one of them on the company's own documents first. Which model should it be, and why?

- **A.** Model B, because it leads on the task of finding the passages that answer a short question
- **B.** Either one, because the averages of the two benchmarks are nearly the same
- **C.** Model A, because vector search compares texts in the way that the similarity benchmark does
- **D.** Model A, because its lead in sentence similarity carries over to passage retrieval

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** The application has to find longer paragraphs for short questions. The retrieval benchmark measures this kind of task, so its result is the better guide to the first test. Reference: <https://sbert.net/examples/sentence_transformer/applications/semantic-search/README.html>
- **B.** The average mixes in a task that the application does not have. For questions against paragraphs the retrieval result counts more, and there model B is clearly ahead. Reference: <https://huggingface.co/blog/mteb>
- **C.** That benchmark compares texts of similar length. A short question against a longer answering paragraph is another task, on which model A trails. Reference: <https://sbert.net/examples/sentence_transformer/applications/semantic-search/README.html>
- **D.** The figures in the scenario show the opposite: model A leads in similarity and trails in passage retrieval. Results vary with the task, so one lead does not carry over. Reference: <https://huggingface.co/blog/mteb>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDB-GENAI-A%203e016a52%5D%20Two%20open%20embedding%20models%20remain%20for%20a%20RAG%20application%20in%20wh&exam=DB-GENAI-A&question=3e016a52>)

</details>

## <a id="q-706bed0b"></a>Question 5

*Domain: Assembling and Deploying Applications*

In Unity Gateway (formerly Mosaic AI Gateway), account users can still query the model services in system.ai through the default permissions. A new policy allows the group account users two approved model services there and no others. The AI platform team has its own EXECUTE grant on the schema and must keep access to all models. An administrator has already granted account users EXECUTE on the two services, but a test user still reaches the other models. What is the next step?

- **A.** Suspend the model services in system.ai that the policy does not approve
- **B.** Remove the USE SCHEMA grant of the group account users on the schema system.ai
- **C.** Remove the EXECUTE grant of the group account users on the schema system.ai
- **D.** Grant account users MANAGE on the two approved services instead of EXECUTE

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** A suspended model service rejects new requests from all callers. The AI platform team would lose the models to which it must keep access. Reference: <https://docs.databricks.com/aws/en/ai-gateway/suspend-services>
- **B.** Querying a model service also needs USE SCHEMA on its schema. Without it, the group would lose the two approved model services as well. Reference: <https://docs.databricks.com/aws/en/ai-gateway/govern-model-services>
- **C.** The default grant on the schema covers all model services in it, so the two single grants restrict nothing. After its removal, the group has EXECUTE on the two approved services, and the platform team keeps its own grant. Reference: <https://docs.databricks.com/aws/en/ai-gateway/govern-model-services>
- **D.** MANAGE is for changing a model service and its grants. It widens the rights on two services and leaves the schema grant that opens the others. Reference: <https://docs.databricks.com/aws/en/ai-gateway/model-services>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDB-GENAI-A%20706bed0b%5D%20In%20Unity%20Gateway%20(formerly%20Mosaic%20AI%20Gateway)%2C%20account%20users&exam=DB-GENAI-A&question=706bed0b>)

</details>

## <a id="q-4f8007a7"></a>Question 6

*Domain: Governance*

A law firm offers a public search page that uses an index in Databricks AI Search (formerly Mosaic AI Vector Search). For restricted case files, the page shows neither title nor text, only the word 'restricted' and the similarity score of the match. In a test, an outsider enters a guessed sentence from a suspected complaint and receives a score close to the maximum, while other sentences score far lower. The page offers no upload and no chat. Which risk does this response create?

- **A.** The outsider can move the complaint to a higher rank for other visitors
- **B.** The outsider can infer that such a complaint is probably in the index
- **C.** The outsider can read the hidden wording of the complaint from the score
- **D.** The outsider can make a language model follow orders in the complaint

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** The visitor only sends queries, and the page offers no upload. Reading a score does not change the documents or the ranking that other visitors get. Reference: <https://genai.owasp.org/llm2026/llm092026-vector-and-embedding-weaknesses/>
- **B.** A very high score for a guessed text is evidence that a matching document exists. For a complaint, the existence alone can be sensitive, even though its content stays hidden. Reference: <https://genai.owasp.org/llm2026/llm092026-vector-and-embedding-weaknesses/>
- **C.** The page returns one number for the match and no text or vector. The number shows how close the guess is, but it does not contain the wording of the complaint. Reference: <https://genai.owasp.org/llm2026/llm092026-vector-and-embedding-weaknesses/>
- **D.** That would be an indirect prompt injection and needs a model that reads the document. This page has no chat and returns a label and a score. Reference: <https://genai.owasp.org/llm2026/llm092026-vector-and-embedding-weaknesses/>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDB-GENAI-A%204f8007a7%5D%20A%20law%20firm%20offers%20a%20public%20search%20page%20that%20uses%20an%20index%20in&exam=DB-GENAI-A&question=4f8007a7>)

</details>

## <a id="q-9baaf14b"></a>Question 7

*Domain: Evaluation and Monitoring*

A Generative AI Engineer prepares the alignment of MLflow's built-in RelevanceToQuery judge, which she created without passing a name. Sixty traces carry a rating by this judge and a rating by an expert. The expert ratings were logged with mlflow.log\_feedback(), name='expert\_relevance' and the source type HUMAN. When her script looks for human feedback for this judge on the traces, it finds none. What should she change so that the expert ratings can be used for the alignment?

- **A.** Log the expert ratings with mlflow.log\_expectation() instead.
- **B.** Log the expert ratings under the name relevance\_to\_query.
- **C.** Log the expert ratings with the source type LLM\_JUDGE.
- **D.** Log the expert ratings on newly generated traces instead.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Alignment learns from human feedback on the traces. An expectation states the correct output and does not rate the given answer. Reference: <https://docs.databricks.com/aws/en/mlflow3/genai/human-feedback/dev-annotations>
- **B.** The name of the human feedback must exactly match the name of the judge. For RelevanceToQuery without a name of its own, this is relevance\_to\_query. Reference: <https://docs.databricks.com/aws/en/mlflow3/genai/eval-monitor/align-judges>
- **C.** The ratings come from people, so HUMAN is right. With LLM\_JUDGE they would no longer count as human feedback. Reference: <https://docs.databricks.com/aws/en/mlflow3/genai/eval-monitor/align-judges>
- **D.** The judge and the expert have already rated the same traces, as alignment requires. The mismatch lies in the assessment name. Reference: <https://mlflow.org/docs/latest/genai/eval-monitor/scorers/llm-judge/alignment>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDB-GENAI-A%209baaf14b%5D%20A%20Generative%20AI%20Engineer%20prepares%20the%20alignment%20of%20MLflow's%20&exam=DB-GENAI-A&question=9baaf14b>)

</details>

## <a id="q-07aee091"></a>Question 8

*Domain: Evaluation and Monitoring*

The day after a load test, a team wants to know which share of all calls to a Unity Gateway model service ended with HTTP 429, whatever limit caused it. An engineer counts the rows with status\_code 429 in the inference table and gets 0.2 percent. The logs of the test clients, however, show that about 15 percent of the calls received HTTP 429. The inference table was not changed, and the engineer can read the system tables. What should the engineer do to get a reliable share?

- **A.** Turn the inference table off and on again, because its counts are wrong after a load test
- **B.** Divide the calls with status 429 by all calls of the test in system.ai\_gateway.usage
- **C.** Count logging\_error\_codes in the inference table, because this column lists the rejected calls
- **D.** Wait some more hours and count the inference table again, because its rows arrive with a delay

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** The gap needs no fault of the table, since logs for calls with 429 may be missing by design. A new table would have the same limitation and lack the finished test. Reference: <https://docs.databricks.com/aws/en/ai-gateway/inference-tables>
- **B.** Inference tables may have no rows for requests that ended with 429. The usage table records the response status of requests. Filtered to this service and the time of the test, it gives the number of calls with 429 and the number of all calls. Reference: <https://docs.databricks.com/aws/en/ai-gateway/inference-tables> <https://docs.databricks.com/aws/en/ai-gateway/usage-tracking>
- **C.** This column shows why a payload could not be logged, for example because of its size. It does not count calls that ended with HTTP 429. Reference: <https://docs.databricks.com/aws/en/ai-gateway/inference-tables>
- **D.** After the first request to a service, rows can take up to an hour to appear. Waiting longer does not make the count reliable, because the inference table may have no rows at all for calls that ended with 429. Reference: <https://docs.databricks.com/aws/en/ai-gateway/inference-tables>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDB-GENAI-A%2007aee091%5D%20The%20day%20after%20a%20load%20test%2C%20a%20team%20wants%20to%20know%20which%20share%20&exam=DB-GENAI-A&question=07aee091>)

</details>

## <a id="q-b54c0d1d"></a>Question 9

*Domain: Design Applications*

An agent has two Unity Catalog SQL functions as tools. lookup\_customer\_info takes a customer name and returns the customer's ID and email. get\_invoices takes a customer ID and returns open invoices. When a user asks for the invoices of a named customer, traces show that the agent calls the lookup, receives the ID and then asks the user for a customer ID. Both functions work, and their parameters are described. What should the engineer add to the comment of lookup\_customer\_info?

- **A.** That it reads its data from a customer table in Unity Catalog
- **B.** That the customer ID it returns can be used for other queries
- **C.** That it should be called after get\_invoices has returned data
- **D.** That the customer name it takes has to be passed as a STRING

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Where the data comes from does not tell the model that the returned ID fits the next tool. The agent already received the right ID. Reference: <https://docs.databricks.com/aws/en/agents/custom-agents/structured-retrieval-tools>
- **B.** The comment serves as the tool's description. If it says that the returned ID is input for other queries, the model can see that the lookup supplies what get\_invoices needs. Reference: <https://docs.databricks.com/aws/en/agents/custom-agents/structured-retrieval-tools>
- **C.** This reverses the dependency. get\_invoices needs the customer ID that the lookup returns, so the lookup has to run first. Reference: <https://docs.databricks.com/aws/en/agents/custom-agents/structured-retrieval-tools>
- **D.** The parameters are already described, and the trace shows a successful lookup. The missing piece is what the agent can do with the returned ID. Reference: <https://docs.databricks.com/aws/en/agents/custom-agents/structured-retrieval-tools>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDB-GENAI-A%20b54c0d1d%5D%20An%20agent%20has%20two%20Unity%20Catalog%20SQL%20functions%20as%20tools.%20looku&exam=DB-GENAI-A&question=b54c0d1d>)

</details>

## <a id="q-81babfe0"></a>Question 10

*Domain: Application Development*

A Generative AI Engineer runs the same agent in a test app and in a production app on Databricks Apps. Each app has its own Genie Agent, added as a resource under the key genie-space. So far the space ID is written in the Python code and is changed by hand before each release, which has already sent test questions to production data. Requirements: identical code and an identical app.yaml in both apps, and no space ID in the repository. How should the engineer supply the ID?

- **A.** Read an environment variable in the code, and fill it in app.yaml with the space ID as value.
- **B.** Keep one Git branch per app, and store the matching space ID as a constant in each of them.
- **C.** Keep both space IDs in a Python dictionary, and choose the entry by the name of the running app.
- **D.** Read an environment variable in the code, and fill it in app.yaml with valueFrom: genie-space.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** A fixed value in app.yaml puts the space ID in the repository. The file would also have to differ between the test app and the production app. Reference: <https://docs.databricks.com/aws/en/dev-tools/databricks-apps/environment-variables>
- **B.** Two branches with different constants mean different code for test and production, and the space IDs remain in the repository. Reference: <https://docs.databricks.com/aws/en/dev-tools/databricks-apps/genie>
- **C.** The code would be identical in both apps, but both space IDs would stand in the repository, which the requirements exclude. Reference: <https://docs.databricks.com/aws/en/dev-tools/databricks-apps/genie>
- **D.** For a Genie Agent resource, valueFrom resolves to the space ID of the resource in that app. Code and app.yaml stay the same, although each app has its own Genie Agent. Reference: <https://docs.databricks.com/aws/en/dev-tools/databricks-apps/environment-variables>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDB-GENAI-A%2081babfe0%5D%20A%20Generative%20AI%20Engineer%20runs%20the%20same%20agent%20in%20a%20test%20app%20a&exam=DB-GENAI-A&question=81babfe0>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Databricks. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← Databricks exams](../README.md) · [All exams](../../README.md)
