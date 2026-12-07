[← AWS exams](../README.md) · [All exams](../../README.md)

# AWS MLA-C02: Machine Learning Engineer – Associate — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [20 more free questions and the full practice exam](<https://nex-arc-learning.com/aws/mla-c02>)

## <a id="q-6b4568c5"></a>Question 1 · ID 6b4568c5

*Domain: Operating, Monitoring, and Securing ML and AI Solutions*

A company's security team triages all vulnerability findings for EC2 instances, Lambda functions, and ECR images in Amazon Inspector. The ML team's GitHub repositories contain Python training code, third-party dependencies, and Terraform modules for SageMaker AI resources. The security team requires findings for this code and these modules in the same Amazon Inspector console. Which solution will meet these requirements?

- **A.** Activate Amazon Inspector Code Security and integrate it with the organization's GitHub repositories.
- **B.** Generate an SBOM of each GitHub repository directory and archive it in Amazon S3 for the security team.
- **C.** Turn on ECR enhanced scanning for the repositories that store training images.
- **D.** Enable Amazon Q Developer code reviews on the team's pull requests.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct. Amazon Inspector Code Security scans first-party code, third-party dependencies, and infrastructure as code for vulnerabilities and discovers repositories in GitHub and GitLab, so the findings appear in Amazon Inspector with the other workload findings. References: <https://docs.aws.amazon.com/inspector/latest/user/code-security-assessments.html>, <https://docs.aws.amazon.com/codeguru/latest/reviewer-ug/codeguru-reviewer-availability-change.html> and <https://docs.aws.amazon.com/inspector/latest/user/what-is-inspector.html>
- **B.** Incorrect. An archived SBOM is an inventory of components rather than a vulnerability assessment, and it does not evaluate first-party code or Terraform definitions. Reference: <https://docs.aws.amazon.com/inspector/latest/user/sbom-generator.html>
- **C.** Incorrect. Enhanced scanning assesses packages in built container images. It does not analyze first-party code or Terraform modules in GitHub. Reference: <https://docs.aws.amazon.com/AmazonECR/latest/userguide/image-scanning.html>
- **D.** Incorrect. Q Developer code reviews report issues in the IDE or in GitHub and GitLab pull requests. They do not place findings in the Amazon Inspector console that the security team uses. References: <https://docs.aws.amazon.com/amazonq/latest/qdeveloper-ug/code-reviews.html> and <https://docs.aws.amazon.com/amazonq/latest/qdeveloper-ug/github-code-reviews.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BMLA-C02%206b4568c5%5D%20A%20company's%20security%20team%20triages%20all%20vulnerability%20findings&exam=MLA-C02&question=6b4568c5>)

</details>

## <a id="q-1156be86"></a>Question 2 · ID 1156be86

*Domain: Operating, Monitoring, and Securing ML and AI Solutions*

An ML engineer must choose the instance type for a new SageMaker AI real-time endpoint that serves a PyTorch recommendation model. The endpoint must sustain 600 requests per minute with P95 model latency under 80 ms. A teammate suggests deploying on the instance type with the lowest hourly price and adding instances later if latency is too high. What should the ML engineer do first?

- **A.** Deploy on a GPU instance type, because GPU instances always meet latency targets for PyTorch models.
- **B.** Load test candidate instance types with Inference Recommender against the targets.
- **C.** Deploy on the lowest-priced instance type and add instances whenever latency alarms fire.
- **D.** Deploy on the instance type with the most vCPUs, because more compute always lowers cost per inference.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Incorrect. Whether a GPU instance is needed depends on the model and workload, and Inference Recommender exists to benchmark instance types and configurations before choosing. References: <https://docs.aws.amazon.com/sagemaker/latest/dg/inference-recommender.html> and <https://docs.aws.amazon.com/sagemaker/latest/dg/inference-recommender-recommendation-jobs.html>
- **B.** Correct. SageMaker Inference Recommender automates load testing across SageMaker AI ML instances and reports performance and cost metrics, such as ModelLatency, MaxInvocations, and CostPerInference, for each configuration. Comparing candidates against the latency and throughput targets avoids an instance that is cheap per hour but needs more instances or misses the latency requirement. References: <https://docs.aws.amazon.com/sagemaker/latest/dg/inference-recommender.html> and <https://docs.aws.amazon.com/sagemaker/latest/dg/inference-recommender-recommendation-jobs.html> and <https://docs.aws.amazon.com/sagemaker/latest/dg/inference-recommender-interpret-results.html>
- **C.** Incorrect. The lowest hourly price says nothing about how many requests one instance sustains or whether it meets P95 latency. Inference Recommender measures latency and throughput per configuration so that the choice is based on the workload. References: <https://docs.aws.amazon.com/sagemaker/latest/dg/inference-recommender.html> and <https://docs.aws.amazon.com/sagemaker/latest/dg/inference-recommender-interpret-results.html>
- **D.** Incorrect. A larger instance can cost more per hour without a matching gain in throughput for this model. Inference Recommender reports CostPerInference so that price performance is measured rather than assumed. References: <https://docs.aws.amazon.com/sagemaker/latest/dg/inference-recommender-interpret-results.html> and <https://docs.aws.amazon.com/sagemaker/latest/dg/inference-recommender.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BMLA-C02%201156be86%5D%20An%20ML%20engineer%20must%20choose%20the%20instance%20type%20for%20a%20new%20SageM&exam=MLA-C02&question=1156be86>)

</details>

## <a id="q-04134df8"></a>Question 3 · ID 04134df8

*Domain: Deployment and Orchestration of ML and AI Workflows*

A team deploys inference pods to an Amazon EKS managed node group. To pull from a private Amazon ECR repository, an engineer created a Kubernetes image pull secret from a token returned by ECR. New pods begin failing with authorization errors the next day, and the team wants no token rotation jobs. The security team prefers IAM-based access over stored credentials. What should the ML engineer do?

- **A.** Set the repository to mutable tags so that the token stays valid when new images are pushed to it.
- **B.** Create a CronJob that regenerates the pull secret with a new ECR token each night.
- **C.** Give the pods' service account an IRSA role with ECR read permissions, and keep the pull secret too.
- **D.** Grant the managed node group's IAM role ECR pull permissions, and remove the static pull secret.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Incorrect. Tag mutability controls tag overwrites; it has no effect on how long an ECR token is valid. Reference: <https://docs.aws.amazon.com/AmazonECR/latest/userguide/image-tag-mutability.html>
- **B.** Incorrect. A rotation job can work, but the team wants no token rotation jobs. Reference: <https://docs.aws.amazon.com/AmazonECR/latest/userguide/registry_auth.html>
- **C.** Incorrect. An IRSA role gives credentials to running application code, not to the node's image pull. Reference: <https://docs.aws.amazon.com/eks/latest/userguide/iam-roles-for-service-accounts.html>
- **D.** Correct. ECR authorization tokens are valid for a limited time, so a static secret expires. On managed nodes, the worker node IAM role is the documented way to pull from ECR, which removes the need to rotate tokens. References: <https://docs.aws.amazon.com/AmazonECR/latest/userguide/ECR_on_EKS.html> and <https://docs.aws.amazon.com/AmazonECR/latest/userguide/registry_auth.html> and <https://docs.aws.amazon.com/eks/latest/userguide/create-node-role.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BMLA-C02%2004134df8%5D%20A%20team%20deploys%20inference%20pods%20to%20an%20Amazon%20EKS%20managed%20node%20&exam=MLA-C02&question=04134df8>)

</details>

## <a id="q-342f5344"></a>Question 4 · ID 342f5344

*Domain: Deployment and Orchestration of ML and AI Workflows*

A company's Amazon Bedrock knowledge base indexes 50,000 PDF manuals from an Amazon S3 data source that uses a built-in chunking strategy and no custom transformation Lambda function. The company must add a new department attribute to every document's metadata so that queries can filter by department. The company wants to avoid embedding model charges for this change. Which solution will meet these requirements?

- **A.** Add a custom transformation Lambda function that injects the attribute during the next sync.
- **B.** Re-upload every PDF together with its new metadata file, and then sync the data source.
- **C.** Create a new knowledge base that reads the updated metadata, and move queries to it.
- **D.** Update only the .metadata.json files, and then sync the data source.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Incorrect. A custom transformation Lambda function injects custom logic, such as chunk-level metadata, into ingestion, and the metadata-only optimization applies only when the data source does not use one. References: <https://docs.aws.amazon.com/bedrock/latest/userguide/kb-custom-transformation.html> and <https://docs.aws.amazon.com/bedrock/latest/userguide/kb-data-source-sync-ingest.html>
- **B.** Incorrect. The metadata-only optimization applies only when no content files are changed. Rewriting the PDFs makes the sync treat them as changed documents, which are re-parsed, re-chunked, and re-embedded. Reference: <https://docs.aws.amazon.com/bedrock/latest/userguide/kb-data-source-sync-ingest.html>
- **C.** Incorrect. A new knowledge base has to ingest and embed all 50,000 documents from scratch, which incurs exactly the embedding charges the company wants to avoid. Reference: <https://docs.aws.amazon.com/bedrock/latest/userguide/kb-data-source-sync-ingest.html>
- **D.** Correct. When only metadata.json files change, the associated content files are not CSV files, and no custom transformation Lambda function is used, Amazon Bedrock retrieves the existing vector embeddings, merges the new metadata, and writes them back without calling the embedding model. The metadata file must share the source file's name with .metadata.json appended. References: <https://docs.aws.amazon.com/bedrock/latest/userguide/kb-data-source-sync-ingest.html> and <https://docs.aws.amazon.com/bedrock/latest/userguide/s3-data-source-connector.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BMLA-C02%20342f5344%5D%20A%20company's%20Amazon%20Bedrock%20knowledge%20base%20indexes%2050%2C000%20PDF&exam=MLA-C02&question=342f5344>)

</details>

## <a id="q-f3e79819"></a>Question 5 · ID f3e79819

*Domain: Operating, Monitoring, and Securing ML and AI Solutions*

An existing SageMaker Model Monitor customer plans to add each fraud outcome to the matching record in the endpoint's data capture files in Amazon S3, so that the model quality job can read the labels from the capture files. Investigations finish days after each prediction. The ML engineer must set up label delivery so that the labels can be merged with the predictions. What should the ML engineer do?

- **A.** Upload labels as JSON Lines to a separate Ground Truth location set in the job.
- **B.** Embed each outcome in a later invocation request so that data capture records it.
- **C.** Upload the labels as a CSV file next to the capture files under the same S3 prefix.
- **D.** Append each fraud outcome to its matching record inside the endpoint's data capture files.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct. Model quality monitoring merges captured data with Ground Truth labels that you store in an Amazon S3 location. Labels are saved in JSON Lines format under a time-based path, not embedded in the capture files. References: <https://docs.aws.amazon.com/sagemaker/latest/dg/model-monitor-model-quality-merge.html> and <https://docs.aws.amazon.com/sagemaker/latest/dg/model-monitor-model-quality.html>
- **B.** Incorrect. Data capture records requests and predictions. Labels must be uploaded to the Ground Truth location for the merge. References: <https://docs.aws.amazon.com/sagemaker/latest/dg/model-monitor.html> and <https://docs.aws.amazon.com/sagemaker/latest/dg/model-monitor-model-quality-merge.html>
- **C.** Incorrect. Ground Truth data must be saved in JSON Lines format in the Ground Truth location. Reference: <https://docs.aws.amazon.com/sagemaker/latest/dg/model-monitor-model-quality-merge.html>
- **D.** Incorrect. The model quality job reads labels from the configured Ground Truth location, not from fields added to the capture files. Reference: <https://docs.aws.amazon.com/sagemaker/latest/dg/model-monitor-model-quality-merge.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BMLA-C02%20f3e79819%5D%20An%20existing%20SageMaker%20Model%20Monitor%20customer%20plans%20to%20add%20ea&exam=MLA-C02&question=f3e79819>)

</details>

## <a id="q-c49c5de7"></a>Question 6 · ID c49c5de7

*Domain: Data Preparation for ML and AI*

An ML engineer is creating an Amazon Bedrock knowledge base over HR policy documents. Amazon Nova Lite generates the answers. To reduce the number of models in the design, a teammate proposes selecting Nova Lite as the knowledge base's embeddings model as well. Retrieval must find chunks that are semantically similar to each employee question. What should the ML engineer do?

- **A.** Select Nova Lite as the embeddings model and keep it as the model that generates the final answers.
- **B.** Select Nova Lite as the embeddings model and set its temperature low so that its numeric output stays stable.
- **C.** Select an embeddings model such as Titan Text Embeddings V2 for the knowledge base, and keep Nova Lite for generating the answers.
- **D.** Skip the embeddings model and let the vector store convert each question into a vector during the search.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Nova Lite returns generated messages rather than embedding vectors, so it cannot provide the vectors that the knowledge base writes to the vector index and compares at query time. References: <https://docs.aws.amazon.com/bedrock/latest/userguide/conversation-inference.html> and <https://docs.aws.amazon.com/bedrock/latest/userguide/kb-how-it-works.html>
- **B.** Temperature only changes how deterministic the generated text is. A text model's response is still not an embedding vector, whatever the temperature. References: <https://docs.aws.amazon.com/bedrock/latest/userguide/inference-parameters.html> and <https://docs.aws.amazon.com/bedrock/latest/userguide/kb-how-it-works.html>
- **C.** A knowledge base converts each chunk and each query into vectors with an embedding model and compares them to find semantically similar chunks; a separate text model then generates the response from the retrieved context. Titan Text Embeddings V2 outputs those vectors, while Nova Lite produces generated text. References: <https://docs.aws.amazon.com/bedrock/latest/userguide/kb-how-it-works.html> and <https://docs.aws.amazon.com/bedrock/latest/userguide/titan-embedding-models.html>
- **D.** In a knowledge base, an embedding model converts the user's query to a vector before the vector index is searched. The vector store compares vectors; it does not replace the embedding model. References: <https://docs.aws.amazon.com/bedrock/latest/userguide/kb-how-it-works.html> and <https://docs.aws.amazon.com/bedrock/latest/userguide/titan-embedding-models.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BMLA-C02%20c49c5de7%5D%20An%20ML%20engineer%20is%20creating%20an%20Amazon%20Bedrock%20knowledge%20base%20&exam=MLA-C02&question=c49c5de7>)

</details>

## <a id="q-074eee86"></a>Question 7 · ID 074eee86

*Domain: ML Model and Foundation Model (FM) Development*

A platform team deploys ML models only through an automated CI/CD pipeline that runs Python code; engineers do not use Amazon SageMaker Studio. The team wants to start a new text summarization service from a JumpStart foundation model instead of training one. The pipeline must deploy the model without any manual console steps. Which solution will meet these requirements?

- **A.** Write a summarization model in a TensorFlow script and train it in script mode from the pipeline.
- **B.** Use the SageMaker Python SDK in the pipeline to deploy the JumpStart foundation model to a SageMaker AI endpoint.
- **C.** Open the JumpStart model card in Studio and choose Deploy for each pipeline release.
- **D.** Train the built-in Sequence-to-Sequence algorithm on summarization data and deploy it from the pipeline.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Incorrect. A framework script means implementing and training a model, which AWS rates as more effort than starting from a pretrained JumpStart model. Reference: <https://docs.aws.amazon.com/sagemaker/latest/dg/algorithms-choose.html>
- **B.** Correct. All JumpStart foundation models are available to use programmatically with the SageMaker Python SDK, so the pipeline can deploy the model without Studio. JumpStart offers foundation models for use cases such as summarization. References: <https://docs.aws.amazon.com/sagemaker/latest/dg/jumpstart-foundation-models.html> and <https://docs.aws.amazon.com/sagemaker/latest/dg/jumpstart-foundation-models-use.html>
- **C.** Incorrect. Deploying from the Studio model card is a manual console workflow, which the pipeline must avoid; JumpStart models can also be deployed with the SageMaker Python SDK. References: <https://docs.aws.amazon.com/sagemaker/latest/dg/studio-jumpstart.html> and <https://docs.aws.amazon.com/sagemaker/latest/dg/jumpstart-foundation-models-use.html>
- **D.** Incorrect. The built-in Sequence-to-Sequence algorithm requires training a new model, which the team wants to avoid when a pretrained foundation model fits the task. References: <https://docs.aws.amazon.com/sagemaker/latest/dg/seq-2-seq.html> and <https://docs.aws.amazon.com/sagemaker/latest/dg/algorithms-choose.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BMLA-C02%20074eee86%5D%20A%20platform%20team%20deploys%20ML%20models%20only%20through%20an%20automated%20&exam=MLA-C02&question=074eee86>)

</details>

## <a id="q-c816e415"></a>Question 8 · ID c816e415

*Domain: ML Model and Foundation Model (FM) Development*

An ML engineer fine-tunes a language model in SageMaker AI that is too large for one GPU, so the job uses model parallelism to split each copy of the model across the 8 GPUs of one instance. Training works but is too slow for the project deadline. The engineer can add up to 3 more identical instances and wants to use them to process more training data in each step. What should the engineer do?

- **A.** Move the job to Managed Spot Training so that it runs on lower-cost capacity before the deadline.
- **B.** Lower the batch size to 1 so that each step finishes faster on the single model-parallel instance.
- **C.** Keep model parallelism inside each instance and add data parallelism across the 4 instances.
- **D.** Replace model parallelism with data parallelism so that each of the 32 GPUs holds a full model copy.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Incorrect. Managed Spot Training reduces cost and can add waits for capacity. It does not add parallel data processing or speed up each step. References: <https://docs.aws.amazon.com/sagemaker/latest/dg/model-managed-spot-training.html> and <https://docs.aws.amazon.com/sagemaker/latest/dg/distributed-training.html>
- **B.** Incorrect. A smaller batch processes less data per step and leaves the 3 extra instances unused, which is the opposite of the stated requirement. References: <https://docs.aws.amazon.com/sagemaker/latest/dg/distributed-training.html> and <https://docs.aws.amazon.com/sagemaker/latest/dg/model-parallel-v2.html>
- **C.** Correct. Model parallelism solves the placement problem, and data parallelism across instances adds model replicas that each process different batches. SageMaker AI supports combining the two as hybrid model and data parallelism. References: <https://docs.aws.amazon.com/sagemaker/latest/dg/distributed-training.html> and <https://docs.aws.amazon.com/sagemaker/latest/dg/model-parallel-v2.html> and <https://docs.aws.amazon.com/sagemaker/latest/dg/distributed-training-options.html>
- **D.** Incorrect. The model does not fit on one GPU, and a data-parallel replica keeps the full per-device memory requirement, so each GPU would run out of memory. References: <https://docs.aws.amazon.com/sagemaker/latest/dg/distributed-training.html> and <https://docs.aws.amazon.com/sagemaker/latest/dg/data-parallel.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BMLA-C02%20c816e415%5D%20An%20ML%20engineer%20fine-tunes%20a%20language%20model%20in%20SageMaker%20AI%20t&exam=MLA-C02&question=c816e415>)

</details>

## <a id="q-7d1615d8"></a>Question 9 · ID 7d1615d8

*Domain: Data Preparation for ML and AI*

A batch feature job consumes an Amazon MSK topic once a month with a fixed consumer group ID. Between runs, the group has no active consumers. Although topic retention is 60 days, each run starts from the reset position instead of where the previous run stopped, so data is reprocessed or skipped. The cluster uses default offset settings. What should an ML engineer change?

- **A.** Raise the topic's log retention again, because the committed offsets are stored with the topic's records.
- **B.** Raise the replication factor of the offsets topic so that the group's offsets are never discarded.
- **C.** Use a new consumer group ID for each run so that every run starts with a fresh committed position.
- **D.** Raise offsets.retention.minutes so that the empty group's committed offsets outlive the gap between monthly runs.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Incorrect. The records are already kept for 60 days. Committed offsets of an empty group expire under a separate setting. Reference: <https://docs.aws.amazon.com/msk/latest/developerguide/msk-configuration-properties.html>
- **B.** Incorrect. Replication protects the offsets topic against broker loss. It does not change how long offsets of an empty group are kept. Reference: <https://docs.aws.amazon.com/msk/latest/developerguide/msk-configuration-properties.html>
- **C.** Incorrect. A new group has no committed offsets, so every run starts from the reset position. Reference: <https://docs.aws.amazon.com/lambda/latest/dg/kafka-consumer-group-id.html>
- **D.** Correct. After a consumer group loses all its consumers, Kafka keeps its committed offsets only for the offsets.retention.minutes period. If the gap between runs is longer, the offsets are discarded and the group restarts from its reset position. References: <https://docs.aws.amazon.com/msk/latest/developerguide/msk-configuration-properties.html> and <https://docs.aws.amazon.com/lambda/latest/dg/kafka-consumer-group-id.html> and <https://docs.aws.amazon.com/msk/latest/developerguide/msk-replicator-bidirectional-offset-sync.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BMLA-C02%207d1615d8%5D%20A%20batch%20feature%20job%20consumes%20an%20Amazon%20MSK%20topic%20once%20a%20mont&exam=MLA-C02&question=7d1615d8>)

</details>

## <a id="q-34f969a2"></a>Question 10 · ID 34f969a2

*Domain: Data Preparation for ML and AI*

An ML engineer extracts the main content from internal web pages for a retrieval corpus. The pages contain parameter tables, numbered procedures, and code samples. After all HTML tags are stripped, table cells run together into one line, list numbering is lost, and code is merged into paragraphs. Answers that rely on tables are now poor. How should the engineer change the extraction?

- **A.** Drop every table and code block from the corpus so that only prose paragraphs remain in the passages.
- **B.** Keep stripping every tag and add the page title before each passage to give the text context.
- **C.** Convert tables, lists, and code blocks into a markdown representation while removing tags, styles, and scripts.
- **D.** Keep the full HTML of every page, including scripts and styles, so that tables and lists keep their original structure.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Incorrect. Removing tables and code discards the content that the answers depend on, which makes retrieval worse. Reference: <https://aws.amazon.com/blogs/machine-learning/an-introduction-to-preparing-your-own-dataset-for-llm-training/>
- **B.** Incorrect. A title does not restore the table cells, list order, or code boundaries that tag stripping removed. Reference: <https://aws.amazon.com/blogs/machine-learning/an-introduction-to-preparing-your-own-dataset-for-llm-training/>
- **C.** Correct. Preparing HTML should remove markup, inline CSS, and JavaScript, but structured objects such as lists, tables, and code blocks should be translated into markdown so that their structure is preserved in text. A parser that only outputs plain text loses table structure, and structured sections help chunking respect logical boundaries. References: <https://aws.amazon.com/blogs/machine-learning/an-introduction-to-preparing-your-own-dataset-for-llm-training/> and <https://docs.aws.amazon.com/bedrock/latest/userguide/kb-advanced-parsing.html> and <https://docs.aws.amazon.com/bedrock/latest/userguide/kb-chunking.html>
- **D.** Incorrect. Scripts and styles are non-text data that add noise. Markdown keeps the structure without the markup. Reference: <https://aws.amazon.com/blogs/machine-learning/an-introduction-to-preparing-your-own-dataset-for-llm-training/>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BMLA-C02%2034f969a2%5D%20An%20ML%20engineer%20extracts%20the%20main%20content%20from%20internal%20web%20p&exam=MLA-C02&question=34f969a2>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Amazon Web Services. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← AWS exams](../README.md) · [All exams](../../README.md)
