[← AWS exams](../README.md) · [All exams](../../README.md)

# AWS AIF-C01: AI Practitioner — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [20 more free questions and the full practice exam](<https://nex-arc-learning.com/aws/aif-c01>)

## <a id="q-13d7a650"></a>Question 1 · ID 13d7a650

*Domain: Security, Compliance, and Governance for AI Solutions*

A healthcare company with 40 AWS accounts in AWS Organizations plans to process protected health information with Amazon Bedrock. Compliance requires every current and future member account to be covered by the Business Associate Addendum. What should the company do?

- **A.** Download a HIPAA certification from AWS Artifact
- **B.** Enable an AWS Config conformance pack for HIPAA rules
- **C.** Accept the BAA separately in each account
- **D.** Accept the BAA for the organization in Artifact

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** There is no HIPAA certification for a cloud provider. AWS aligns its HIPAA program with the BAA and HIPAA eligible services rather than issuing a certificate. Reference: <https://aws.amazon.com/compliance/hipaa-compliance/>
- **B.** A conformance pack evaluates resource configurations against rules. It does not create the legal agreement that HIPAA covered entities need with AWS. Reference: <https://docs.aws.amazon.com/config/latest/developerguide/conformance-packs.html>
- **C.** Accepting the BAA account by account covers only those accounts. New member accounts would not be covered until someone accepts it again, which misses the requirement for future accounts. Reference: <https://docs.aws.amazon.com/artifact/latest/ug/managing-agreements.html>
- **D.** With AWS Organizations, the company can accept an agreement such as the BAA in AWS Artifact on behalf of all accounts in the organization. Existing and subsequent member accounts are then covered automatically. References: <https://docs.aws.amazon.com/artifact/latest/ug/managing-agreements.html> and <https://aws.amazon.com/compliance/hipaa-compliance/>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAIF-C01%2013d7a650%5D%20A%20healthcare%20company%20with%2040%20AWS%20accounts%20in%20AWS%20Organizatio&exam=AIF-C01&question=13d7a650>)

</details>

## <a id="q-c9356674"></a>Question 2 · ID c9356674

*Domain: Applications of Foundation Models*

An analytics application already has its own code to run and log SQL queries. It needs Amazon Bedrock to turn users' natural-language questions into SQL for a structured data store, without retrieving data or generating a response. Which operation meets this requirement?

- **A.** The Retrieve operation alone
- **B.** The RetrieveAndGenerate operation
- **C.** A vector similarity query
- **D.** The GenerateQuery operation

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Retrieve returns results from the knowledge base. The application wants the SQL, not the retrieved data. References: <https://docs.aws.amazon.com/bedrock/latest/userguide/kb-how-retrieval.html> and <https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base-build-structured.html>
- **B.** RetrieveAndGenerate retrieves data and generates a natural-language response, which the application does not want. Reference: <https://docs.aws.amazon.com/bedrock/latest/userguide/kb-how-retrieval.html>
- **C.** Vector similarity compares embeddings of text. It does not produce SQL for a structured data store. Reference: <https://docs.aws.amazon.com/bedrock/latest/userguide/kb-how-it-works.html>
- **D.** GenerateQuery converts natural-language queries into SQL queries appropriate to the data source, and you can use it independently in your own workflow. References: <https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base-build-structured.html> and <https://docs.aws.amazon.com/bedrock/latest/APIReference/API_agent-runtime_GenerateQuery.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAIF-C01%20c9356674%5D%20An%20analytics%20application%20already%20has%20its%20own%20code%20to%20run%20and&exam=AIF-C01&question=c9356674>)

</details>

## <a id="q-6793ffac"></a>Question 3 · ID 6793ffac

*Domain: Applications of Foundation Models*

A designer using Amazon Nova Canvas writes 'a modern office with large windows' in the negativeText field of the request and writes only 'an image' in the main text prompt. The generated images rarely show an office. What is causing this result?

- **A.** The main text must use negation words alongside negativeText
- **B.** negativeText needs at least 1,024 characters before it applies
- **C.** negativeText takes effect only when a guardrail is also attached
- **D.** The desired scene belongs in text, not in negativeText

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** AWS advises avoiding negating words such as 'no', 'not' and 'without' in both the text and negativeText values. Reference: <https://docs.aws.amazon.com/nova/latest/userguide/image-gen-req-resp-structure.html>
- **B.** The negativeText value must be 1 to 1,024 characters long, so 1,024 is the maximum length rather than a minimum. Reference: <https://docs.aws.amazon.com/nova/latest/userguide/image-gen-req-resp-structure.html>
- **C.** negativeText is an optional parameter of the image generation request; guardrails are separate safeguards that filter undesirable content. References: <https://docs.aws.amazon.com/nova/latest/userguide/image-gen-req-resp-structure.html> and <https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails.html>
- **D.** In Amazon Nova Canvas requests, the text field is the text prompt used to generate the image, and negativeText is a text prompt that defines what not to include. Negative prompts exclude objects or style characteristics. References: <https://docs.aws.amazon.com/nova/latest/userguide/image-gen-req-resp-structure.html> and <https://docs.aws.amazon.com/nova/latest/userguide/prompting-image-negative.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAIF-C01%206793ffac%5D%20A%20designer%20using%20Amazon%20Nova%20Canvas%20writes%20'a%20modern%20office%20&exam=AIF-C01&question=6793ffac>)

</details>

## <a id="q-e0042405"></a>Question 4 · ID e0042405

*Domain: Applications of Foundation Models*

A company wants to use Amazon Bedrock LLM-as-a-judge evaluation to score responses from a model that it hosts outside Amazon Bedrock, without moving or importing that model into Bedrock. How can the company do this?

- **A.** Deploy the model on Bedrock first
- **B.** Fine-tune a Bedrock model first
- **C.** Bring its own responses
- **D.** Use a human evaluation job

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Moving the model is unnecessary, because Bedrock can evaluate supplied response data directly. Reference: <https://docs.aws.amazon.com/bedrock/latest/userguide/evaluation-judge.html>
- **B.** Fine-tuning a different model does not evaluate the externally hosted model's responses. Reference: <https://docs.aws.amazon.com/bedrock/latest/userguide/evaluation-judge.html>
- **C.** You can evaluate a non-Amazon Bedrock model by providing your own inference response data in the prompt dataset; Bedrock then skips the model invoke step and directly evaluates the data you supply. Reference: <https://docs.aws.amazon.com/bedrock/latest/userguide/evaluation-judge.html>
- **D.** A human evaluation job uses workers to rate responses instead of an LLM judge, so it does not meet the requirement. Reference: <https://docs.aws.amazon.com/bedrock/latest/userguide/evaluation.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAIF-C01%20e0042405%5D%20A%20company%20wants%20to%20use%20Amazon%20Bedrock%20LLM-as-a-judge%20evaluat&exam=AIF-C01&question=e0042405>)

</details>

## <a id="q-d2525ebc"></a>Question 5 · ID d2525ebc

*Domain: Fundamentals of GenAI*

A business case for an agentic AI claims system counts 6,000 released staff hours as a cash saving from lower overtime. The same case also counts those 6,000 hours as the value of staff redeployed to fraud reviews. What should the analyst change?

- **A.** Value the hours at a higher loaded rate
- **B.** Remove both benefits from the business case entirely
- **C.** Keep both benefits to show the full value
- **D.** Count each released hour in only one benefit

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** A different hourly rate changes the size of each benefit but still counts the same hours twice. Fully loaded hourly rates are part of an accurate cost baseline, not a fix for double-counting. References: <https://docs.aws.amazon.com/prescriptive-guidance/latest/agentic-ai-economics/assessing-costs.html> and <https://aws.amazon.com/blogs/machine-learning/beyond-hours-saved-building-the-business-case-for-agentic-automation/>
- **B.** Removing both understates the case. Released capacity has value when spending falls or when the capacity is redirected to a named, measurable outcome, so each hour still counts once. Success measurement tracks both cost savings and strategic value improvements. References: <https://aws.amazon.com/blogs/machine-learning/beyond-hours-saved-building-the-business-case-for-agentic-automation/> and <https://docs.aws.amazon.com/prescriptive-guidance/latest/agentic-ai-economics/measuring-success.html>
- **C.** Keeping both counts the same 6,000 hours twice, which overstates the value. Each released hour belongs in either the cash cost reduction or the redeployed value. Reference: <https://aws.amazon.com/blogs/machine-learning/beyond-hours-saved-building-the-business-case-for-agentic-automation/>
- **D.** For each released hour, count redeployed value or a cash cost reduction, not both. Assigning each benefit to one value pool keeps double-counting out of the business case. Reference: <https://aws.amazon.com/blogs/machine-learning/beyond-hours-saved-building-the-business-case-for-agentic-automation/>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAIF-C01%20d2525ebc%5D%20A%20business%20case%20for%20an%20agentic%20AI%20claims%20system%20counts%206%2C000&exam=AIF-C01&question=d2525ebc>)

</details>

## <a id="q-d0c3ef63"></a>Question 6 · ID d0c3ef63

*Domain: Guidelines for Responsible AI*

An HR screening model rejects qualified applicants with career gaps far more often than other applicants, and most of those rejected are caregivers. A team is mapping each risk to an AWS responsible AI dimension. Which dimension does this risk belong to?

- **A.** Fairness across stakeholder groups
- **B.** Veracity of generated outputs
- **C.** Controllability of system behavior
- **D.** Transparency about the use of AI

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** In the AWS responsible AI dimensions, fairness means considering impacts on different groups of stakeholders, such as a group that is rejected more often. References: <https://docs.aws.amazon.com/wellarchitected/latest/generative-ai-lens/responsible-ai.html> and <https://docs.aws.amazon.com/wellarchitected/latest/responsible-ai-lens/rairc03-bp02.html>
- **B.** Veracity and robustness concern achieving correct outputs, even with unexpected or adversarial inputs, rather than unequal impact on a group. Reference: <https://docs.aws.amazon.com/wellarchitected/latest/generative-ai-lens/responsible-ai.html>
- **C.** Controllability is about mechanisms to monitor and steer behavior; it does not name the harm of disparate rejections. References: <https://docs.aws.amazon.com/wellarchitected/latest/generative-ai-lens/responsible-ai.html> and <https://docs.aws.amazon.com/wellarchitected/latest/responsible-ai-lens/rairc03-bp07.html>
- **D.** Transparency enables stakeholders to make informed choices about engaging with an AI system, which is a different dimension addressed through a transparency strategy. References: <https://docs.aws.amazon.com/wellarchitected/latest/generative-ai-lens/responsible-ai.html> and <https://docs.aws.amazon.com/wellarchitected/latest/responsible-ai-lens/raigt01-bp01.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAIF-C01%20d0c3ef63%5D%20An%20HR%20screening%20model%20rejects%20qualified%20applicants%20with%20care&exam=AIF-C01&question=d0c3ef63>)

</details>

## <a id="q-14c85d2d"></a>Question 7 · ID 14c85d2d

*Domain: Fundamentals of GenAI*

A developer is reviewing how a transformer-based LLM processes the sentence "The server crashed because it overheated." The model must determine that "it" refers to "the server." Which mechanism makes this possible?

- **A.** Positional encoding vectors
- **B.** Convolutional filter layers
- **C.** Self-attention layers
- **D.** Recurrent hidden states

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Positional encoding adds token order information because attention has no inherent sense of position; it does not decide which earlier word a token refers to. References: <https://docs.aws.amazon.com/prescriptive-guidance/latest/gen-ai-inference-architecture-and-best-practices-on-aws/how-ai-inference-works.html> and <https://aws.amazon.com/what-is/transformers-in-artificial-intelligence/>
- **B.** Convolutional filters capture local patterns in grid-like data such as images; they are the defining mechanism of CNNs, not transformers. Reference: <https://aws.amazon.com/what-is/transformers-in-artificial-intelligence/>
- **C.** Self-attention lets a transformer weigh the importance of different parts of the input sequence when processing each element, so the model can link "it" to "the server." References: <https://docs.aws.amazon.com/prescriptive-guidance/latest/gen-ai-inference-architecture-and-best-practices-on-aws/how-ai-inference-works.html> and <https://aws.amazon.com/what-is/transformers-in-artificial-intelligence/> and <https://aws.amazon.com/what-is/generative-ai/>
- **D.** A recurrent hidden state belongs to RNNs, which process one element at a time; transformers use self-attention, which eliminates the need for recurrence. Reference: <https://aws.amazon.com/what-is/transformers-in-artificial-intelligence/>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAIF-C01%2014c85d2d%5D%20A%20developer%20is%20reviewing%20how%20a%20transformer-based%20LLM%20process&exam=AIF-C01&question=14c85d2d>)

</details>

## <a id="q-1c7d8f33"></a>Question 8 · ID 1c7d8f33

*Domain: Fundamentals of AI and ML*

A machine learning lead explains experiment tracking to a new team member. The team uses managed MLflow on Amazon SageMaker AI to manage its iterative training work. What does experiment tracking record so that results can be compared and reproduced?

- **A.** Each run's data, parameters, metrics, and resulting artifacts
- **B.** Only the final model file that is chosen for production
- **C.** The live endpoint latency and error rates in production
- **D.** The approval status of each deployed model version

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Experimentation involves combinations of data, algorithms, and parameters, and MLflow experiment tracking organizes and compares these runs and their metrics; full traceability connects results to the specific code, data, or parameters that produced them. References: <https://docs.aws.amazon.com/sagemaker/latest/dg/mlflow.html> and <https://docs.aws.amazon.com/wellarchitected/latest/machine-learning-lens/mlrel03-bp01.md>
- **B.** Keeping only the final model loses the configurations behind each result, which is what reproducibility and comparison require. Reference: <https://docs.aws.amazon.com/wellarchitected/latest/machine-learning-lens/mlrel03-bp01.md>
- **C.** Endpoint latency and errors are operational metrics collected by monitoring services, not the training run records of experiment tracking. Reference: <https://docs.aws.amazon.com/bedrock/latest/userguide/monitoring-runtime-metrics.html>
- **D.** Approval status for model versions is recorded in a model registry, which is distinct from tracking experiment runs. Reference: <https://docs.aws.amazon.com/sagemaker/latest/dg/model-registry.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAIF-C01%201c7d8f33%5D%20A%20machine%20learning%20lead%20explains%20experiment%20tracking%20to%20a%20ne&exam=AIF-C01&question=1c7d8f33>)

</details>

## <a id="q-63244bba"></a>Question 9 · ID 63244bba

*Domain: Fundamentals of AI and ML*

Business analysts at an insurer must clean, transform, and featurize claims data before a model is trained. The analysts do not write code and want to build the preparation steps in a visual interface. Which AWS capability will meet these requirements?

- **A.** Amazon SageMaker Processing jobs
- **B.** SageMaker hyperparameter tuning jobs
- **C.** Data Wrangler in Amazon SageMaker Canvas
- **D.** Amazon SageMaker Model Registry

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** SageMaker Processing runs data processing and feature engineering tasks on managed infrastructure, but data scientists supply scripts and create the jobs through the API or AWS CLI, which requires code. Reference: <https://docs.aws.amazon.com/sagemaker/latest/dg/processing-job.html>
- **B.** Automatic model tuning runs many training jobs over hyperparameter ranges and chooses the best model by a selected metric; it tunes training rather than preparing data. Reference: <https://docs.aws.amazon.com/sagemaker/latest/dg/automatic-model-tuning.html>
- **C.** Data Wrangler in Amazon SageMaker Canvas prepares, featurizes, and analyzes data with little to no coding, including data cleaning and featurization transforms such as categorical encoding. Reference: <https://docs.aws.amazon.com/sagemaker/latest/dg/canvas-data-prep.html>
- **D.** SageMaker Model Registry catalogs trained models as versions in model groups and associates metadata with them, rather than preparing training data. Reference: <https://docs.aws.amazon.com/sagemaker/latest/dg/model-registry.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAIF-C01%2063244bba%5D%20Business%20analysts%20at%20an%20insurer%20must%20clean%2C%20transform%2C%20and%20f&exam=AIF-C01&question=63244bba>)

</details>

## <a id="q-89d0cdf6"></a>Question 10 · ID 89d0cdf6

*Domain: Guidelines for Responsible AI*

A chatbot model achieved a low toxicity score in an Amazon Bedrock automatic evaluation on a built-in dataset. The product lead proposes skipping runtime safeguards because the evaluation proved the model is safe. What is the BEST response?

- **A.** Replace the evaluation with CloudTrail logs
- **B.** Scores don't guarantee safe outputs
- **C.** Agree, because the score proves safety
- **D.** Agree, once a human evaluation also passes

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** CloudTrail records who made a request to Amazon Bedrock and when. It does not measure or filter harmful content. Reference: <https://docs.aws.amazon.com/bedrock/latest/userguide/logging-using-cloudtrail.html>
- **B.** A low toxicity value shows that the model is not producing large amounts of toxic content on the evaluated prompts. AWS recommends that customers assess performance on their own content for each use case, and Amazon Bedrock Guardrails still helps filter toxic responses at runtime. References: <https://docs.aws.amazon.com/bedrock/latest/userguide/model-evaluation-report-programmatic.html> and <https://docs.aws.amazon.com/ai/responsible-ai/nova-micro-lite-pro/overview.html> and <https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails.html>
- **C.** The toxicity metric is computed on the evaluated responses, so it cannot prove that every future output is safe. Reference: <https://docs.aws.amazon.com/bedrock/latest/userguide/model-evaluation-report-programmatic.html>
- **D.** Human evaluation also measures a sample of responses. AWS recommends assessing performance on your own content for each use case, and runtime safeguards such as Amazon Bedrock Guardrails still filter harmful content. References: <https://docs.aws.amazon.com/ai/responsible-ai/nova-micro-lite-pro/overview.html> and <https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAIF-C01%2089d0cdf6%5D%20A%20chatbot%20model%20achieved%20a%20low%20toxicity%20score%20in%20an%20Amazon%20B&exam=AIF-C01&question=89d0cdf6>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Amazon Web Services. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← AWS exams](../README.md) · [All exams](../../README.md)
