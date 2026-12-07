[← Azure exams](../README.md) · [All exams](../../README.md)

# Azure AI-300: ML Operations Engineer Associate — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [20 more free questions and the full practice exam](<https://nex-arc-learning.com/azure/ai-300>)

## <a id="q-e291ac44"></a>Question 1 · ID e291ac44

*Domain: Design and implement a GenAIOps infrastructure*

Your team can consume a frontier chat model either as a Microsoft Foundry serverless (pay-as-you-go) API or by self-hosting it. Traffic is spiky and often near zero overnight, and the team wants to pay only for the tokens actually processed, avoid any charge while the model sits idle, and manage no dedicated compute. Which deployment option should you choose?

- **A.** Batch endpoint deployment
- **B.** Provisioned throughput deployment
- **C.** Managed compute deployment
- **D.** Serverless API deployment

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** A batch endpoint runs asynchronous scoring jobs over large files and has no low-latency requirement, so it can't serve interactive real-time chat traffic. It addresses throughput on bulk data, not the per-token, idle-cost concern described here. Reference: <https://learn.microsoft.com/en-us/azure/machine-learning/concept-endpoints-batch>
- **B.** Provisioned throughput reserves a fixed amount of model capacity billed as reserved units for predictable, sustained load; you pay for the reservation whether or not traffic arrives, so it doesn't meet the pay-only-for-tokens, zero-idle-cost requirement. Reference: <https://learn.microsoft.com/en-us/azure/foundry/concepts/managed-compute-overview>
- **C.** Managed compute hosts the model on dedicated compute in your subscription and bills you for compute uptime regardless of request volume, so an overnight-idle model keeps charging you for idle GPUs. It fits open and custom models with no serverless offering, not this cost goal. Reference: <https://learn.microsoft.com/en-us/azure/ai-foundry/concepts/deployments-overview>
- **D.** A serverless API deployment consumes the model as a pay-as-you-go API hosted in Microsoft-managed infrastructure, so you are billed per token and, once the endpoint is deleted, no further charges accrue; it also doesn't require compute quota from your subscription. That matches spiky, near-zero traffic where you want to pay only for tokens used. Reference: <https://learn.microsoft.com/en-us/azure/ai-foundry/how-to/deploy-models-serverless>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAI-300%20e291ac44%5D%20Your%20team%20can%20consume%20a%20frontier%20chat%20model%20either%20as%20a%20Micr&exam=AI-300&question=e291ac44>)

</details>

## <a id="q-1eaaad9d"></a>Question 2 · ID 1eaaad9d

*Domain: Implement machine learning model lifecycle and operations*

A model must generate predictions for a very large dataset split across thousands of files, and the team wants the work distributed across multiple compute nodes running in parallel so it finishes in a reasonable time, with no requirement for immediate responses. Which Azure Machine Learning inference option is designed to parallelize this file-based scoring across a compute cluster?

- **A.** A standard serverless deployment
- **B.** A batch endpoint model deployment
- **C.** A Kubernetes online endpoint deployment
- **D.** A managed online endpoint deployment

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Incorrect. A standard serverless deployment provides real-time inference for foundational catalog models; it isn't the mechanism for parallel bulk scoring of a large custom file dataset. Reference: <https://learn.microsoft.com/en-us/azure/machine-learning/concept-endpoints>
- **B.** Correct. A batch endpoint model deployment operationalizes inference at scale, and Azure Machine Learning automatically parallelizes the inferencing across multiple nodes in a compute cluster for large file-based data with no low-latency requirement. Reference: <https://learn.microsoft.com/en-us/azure/machine-learning/concept-endpoints-batch>
- **C.** Incorrect. A Kubernetes online endpoint deployment is also a real-time serving path on a self-managed cluster; it serves live requests rather than running parallel batch scoring over a file dataset. Reference: <https://learn.microsoft.com/en-us/azure/machine-learning/concept-endpoints>
- **D.** Incorrect. A managed online endpoint deployment is built for real-time, low-latency requests and scales on request load; it doesn't distribute a large file dataset across cluster nodes as a parallel asynchronous job. Reference: <https://learn.microsoft.com/en-us/azure/machine-learning/concept-endpoints-online>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAI-300%201eaaad9d%5D%20A%20model%20must%20generate%20predictions%20for%20a%20very%20large%20dataset%20s&exam=AI-300&question=1eaaad9d>)

</details>

## <a id="q-d8418c5c"></a>Question 3 · ID d8418c5c

*Domain: Implement machine learning model lifecycle and operations*

A university uses a trained binary classifier to shortlist scholarship applicants. Compute budget is tight and the model artifact is frozen, so retraining is not an option, yet a fairness review shows the selection rate differs across gender cohorts and must be brought into parity before the next admissions cycle. Which Fairlearn-based action should you take to close the gap?

- **A.** Deploy the model to an online endpoint and track its scoring metrics in Azure Monitor.
- **B.** Refit the model with Fairlearn's ExponentiatedGradient reduction, which reweights the data and retrains it.
- **C.** Run Fairlearn's GridSearch reduction to sweep reweightings and train a separate candidate model at each grid point.
- **D.** Apply Fairlearn's postprocessing ThresholdOptimizer to remap the existing model's predictions per group.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Deploying the model and tracking its scoring metrics in Azure Monitor only observes runtime behavior such as traffic and latency; it applies no fairness mitigation and does not even measure selection-rate disparity, so the gender gap stays open. Monitoring surfaces a problem but never closes it. Reference: <https://learn.microsoft.com/en-us/azure/machine-learning/how-to-monitor-online-endpoints>
- **B.** ExponentiatedGradient is a Fairlearn reduction algorithm that reweights the training data and generates retrained models. Because it retrains the estimator, it cannot be used when the model artifact is frozen and retraining is ruled out. Reference: <https://learn.microsoft.com/en-us/azure/machine-learning/concept-fairness-ml>
- **C.** GridSearch is also a Fairlearn reduction algorithm; it trains a separate candidate model for each point on a grid of reweightings, producing a set of retrained models. That retraining is exactly what the frozen-model, limited-compute constraints prohibit. Reference: <https://learn.microsoft.com/en-us/azure/machine-learning/concept-fairness-ml>
- **D.** ThresholdOptimizer is Fairlearn's post-processing algorithm; it takes the existing trained classifier and the sensitive feature and derives a transformation of the predictions to enforce the parity constraint. Its biggest advantage is that it does not need to retrain the model, so it brings the selection rate into parity under the frozen-model, no-retrain, limited-compute constraints. References: <https://learn.microsoft.com/en-us/azure/machine-learning/concept-fairness-ml> and <https://learn.microsoft.com/en-us/azure/machine-learning/concept-responsible-ai-dashboard>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAI-300%20d8418c5c%5D%20A%20university%20uses%20a%20trained%20binary%20classifier%20to%20shortlist%20s&exam=AI-300&question=d8418c5c>)

</details>

## <a id="q-807efab6"></a>Question 4 · ID 807efab6

*Domain: Implement machine learning model lifecycle and operations*

You send a sample request to a managed online deployment in Azure Machine Learning, and the endpoint returns HTTP 424 with a model error, meaning the scoring container itself returned a non-success response. The deployment provisioned successfully and traffic is routed to it, so you must find why the model code is failing on the request. What should you do?

- **A.** Open Azure Monitor and inspect the endpoint's requests-per-minute traffic metric for the failing window.
- **B.** Retrieve the deployment's container logs with get-logs and read the inference server output for the exception the scoring script raised.
- **C.** Move the deployment onto a larger virtual machine SKU so the model container has more compute for each request.
- **D.** Regenerate the endpoint's authentication keys and then resend the same sample request with the new key.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** The requests-per-minute metric reports call volume, not the exception text from the scoring script, so it cannot tell you why the model code returned an error. Reference: <https://learn.microsoft.com/en-us/azure/machine-learning/how-to-monitor-online-endpoints>
- **B.** A 424 model error means the container returned a non-200 response, which points to an error in the scoring script such as a bad import, a syntax error, or a failing method; get-logs returns the inference server console output where that exception is recorded, so it is how you find the cause. Reference: <https://learn.microsoft.com/en-us/azure/machine-learning/how-to-troubleshoot-online-endpoints>
- **C.** More compute addresses capacity and latency pressure, not a model error raised by the scoring code; scaling up would keep returning the same 424 on larger hardware. Reference: <https://learn.microsoft.com/en-us/azure/machine-learning/how-to-deploy-online-endpoints>
- **D.** Keys control authentication and would matter for a 401, not a 424 model error; rotating them does nothing about code that fails inside the container and could break existing clients. Reference: <https://learn.microsoft.com/en-us/cli/azure/ml/online-endpoint>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAI-300%20807efab6%5D%20You%20send%20a%20sample%20request%20to%20a%20managed%20online%20deployment%20in%20&exam=AI-300&question=807efab6>)

</details>

## <a id="q-819f3597"></a>Question 5 · ID 819f3597

*Domain: Implement generative AI quality assurance and observability*

Your team already generates benign evaluation data with the Simulator, which needs no Azure AI project. You now want to add a red-team safety dataset by running the AdversarialSimulator against your deployed assistant, and it relies on a service-hosted model to craft the attack prompts. Which prerequisite must you satisfy that the benign Simulator did not require?

- **A.** Provide an Azure AI Foundry project (azure\_ai\_project) for the AdversarialSimulator to run against
- **B.** Attach a custom content filter to the deployed assistant before running the simulator
- **C.** Create and populate an Azure AI Search index to supply the adversarial prompts
- **D.** Provision a fixed-size Azure Machine Learning compute cluster to run the model that generates the adversarial prompts

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Unlike the plain Simulator, which needs only a model configuration, the AdversarialSimulator is initialized with a project scope and requires an Azure AI Foundry project (azure\_ai\_project); the service-hosted adversarial model runs behind that project. References: <https://learn.microsoft.com/en-us/python/api/azure-ai-evaluation/azure.ai.evaluation.simulator.adversarialsimulator> and <https://learn.microsoft.com/en-us/python/api/azure-ai-evaluation/azure.ai.evaluation.simulator.simulator>
- **B.** A content filter moderates the assistant's prompts and completions; it is not a prerequisite for the AdversarialSimulator and does not enable adversarial data generation, so it does not address the requirement. Reference: <https://learn.microsoft.com/en-us/azure/ai-foundry/openai/how-to/content-filters>
- **C.** A search index is an optional grounding source for the benign Simulator; the AdversarialSimulator's attack prompts come from the service-hosted model, not from an index you build, so an index is not the missing prerequisite. Reference: <https://learn.microsoft.com/en-us/azure/ai-foundry/how-to/develop/simulator-interaction-data>
- **D.** The adversarial model is hosted by the Azure AI safety service, so you do not stand up your own compute cluster to run it; the actual prerequisite is a Foundry project, not managed compute. Reference: <https://learn.microsoft.com/en-us/azure/ai-foundry/how-to/develop/simulator-interaction-data>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAI-300%20819f3597%5D%20Your%20team%20already%20generates%20benign%20evaluation%20data%20with%20the%20&exam=AI-300&question=819f3597>)

</details>

## <a id="q-f7e1e1b1"></a>Question 6 · ID f7e1e1b1

*Domain: Optimize generative AI systems and model performance*

You are designing a RAG index in Azure AI Search that must hold tens of millions of document chunks. The vector storage budget is tight and p95 query latency must stay low, while moderate retrieval accuracy is acceptable. You want the lowest-footprint Azure OpenAI embedding model that still delivers current third-generation quality by default. Which embedding model should you choose?

- **A.** text-embedding-3-large
- **B.** text-embedding-3-large at its default 3,072 dimensions
- **C.** text-embedding-3-small
- **D.** text-embedding-ada-002

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** text-embedding-3-large defaults to 3,072 dimensions, doubling vector storage and slowing search, which is the opposite of the low-footprint, low-latency requirement. Reference: <https://learn.microsoft.com/en-us/azure/search/cognitive-search-skill-azure-openai-embedding>
- **B.** Using 3-large at its full 3,072 dimensions maximizes storage and query cost, directly conflicting with the tight-budget, low-latency constraint. Reference: <https://learn.microsoft.com/en-us/azure/search/cognitive-search-skill-azure-openai-embedding>
- **C.** text-embedding-3-small outputs 1,536 dimensions by default, half the footprint of 3-large's 3,072, while retaining third-generation quality and the option to truncate further, making it the lowest-footprint v3 choice for a tight storage and latency budget. References: <https://learn.microsoft.com/en-us/azure/search/cognitive-search-skill-azure-openai-embedding> and <https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/embeddings>
- **D.** text-embedding-ada-002 is also 1,536 dimensions but is the older generation with no dimensions parameter, so it cannot be truncated further and generally scores below 3-small at equal size. Reference: <https://learn.microsoft.com/en-us/azure/search/vector-search-how-to-truncate-dimensions>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAI-300%20f7e1e1b1%5D%20You%20are%20designing%20a%20RAG%20index%20in%20Azure%20AI%20Search%20that%20must%20h&exam=AI-300&question=f7e1e1b1>)

</details>

## <a id="q-5aa14d80"></a>Question 7 · ID 5aa14d80

*Domain: Design and implement an MLOps infrastructure*

A new engineer wants to run a standard training job on a Microsoft-provided PyTorch runtime exactly as Azure Machine Learning ships it. They do not need to change anything about the packages and do not want to author, build, or register any environment of their own. What is the simplest supported way to use the curated runtime in the job?

- **A.** Clone the curated environment into a new custom one before referencing it
- **B.** Rebuild the curated environment from its Dockerfile and register it as a new custom environment first
- **C.** Copy the curated environment's packages into a conda file and build a custom environment
- **D.** Reference the curated environment directly by its name and version from the job

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Cloning a curated environment into a custom one is only needed when you must change its definition, because any change to a curated environment creates a custom environment; since nothing needs changing here, cloning just creates an extra asset to manage. Reference: <https://learn.microsoft.com/en-us/azure/machine-learning/concept-environments>
- **B.** Rebuilding the image from its Dockerfile and registering a new custom environment recreates work Microsoft already did and produces a custom image whose patching becomes your responsibility, which is unnecessary when the curated environment can be referenced as is. Reference: <https://learn.microsoft.com/en-us/azure/machine-learning/concept-vulnerability-management>
- **C.** Copying the packages into your own conda file yields a separate custom environment that you must author and maintain, not the maintained curated one, adding effort the scenario explicitly rules out. Reference: <https://learn.microsoft.com/en-us/azure/machine-learning/how-to-manage-environments-v2>
- **D.** You can use curated environments out of the box for training or deployment by referencing a specific version (or the latest version) of the environment, with no need to author, build, or register anything of your own. That is the simplest supported way to run on the runtime as shipped. Reference: <https://learn.microsoft.com/en-us/azure/machine-learning/how-to-manage-environments-v2>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAI-300%205aa14d80%5D%20A%20new%20engineer%20wants%20to%20run%20a%20standard%20training%20job%20on%20a%20Mic&exam=AI-300&question=5aa14d80>)

</details>

## <a id="q-c7be68b2"></a>Question 8 · ID c7be68b2

*Domain: Design and implement a GenAIOps infrastructure*

Your platform team runs several Microsoft Foundry resources across development, test, and production, and wants all of them to authenticate to a shared Azure Key Vault by using one identity with a single, consistent set of role assignments. The compute behind these resources is recreated often, but the identity and its permissions must stay stable. Which identity approach should you use?

- **A.** Enable a separate system-assigned managed identity on every resource and re-grant the same Key Vault roles each time a resource is recreated.
- **B.** Create one user-assigned managed identity and attach it to each Foundry resource that needs the shared access.
- **C.** Issue a separate API key for each resource and reuse a copy of that key across the other environments.
- **D.** Store a Key Vault secret and distribute the same secret value to each resource's own configuration file.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** A system-assigned managed identity cannot be shared; it is bound one-to-one to a single resource and is deleted with it, so you would maintain and re-grant separate identities and permissions for every resource, breaking the single consistent set of assignments. Reference: <https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/overview>
- **B.** A user-assigned managed identity is a standalone Azure resource with an independent lifecycle that can be attached to multiple resources, so one identity and one set of role assignments serve all environments and survive compute recreation. It is the recommended type for workloads that span several resources and share a single identity. Reference: <https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/overview>
- **C.** An API key is a shared secret scoped to one resource and cannot be governed by consistent per-identity RBAC across environments, so reusing it defeats centralized, stable permissions. Reference: <https://learn.microsoft.com/en-us/azure/foundry/concepts/authentication-authorization-foundry>
- **D.** A distributed secret is a stored credential that must be rotated and copied to each resource, reintroducing the credential-management burden managed identities remove. Reference: <https://learn.microsoft.com/en-us/azure/foundry-classic/openai/how-to/managed-identity>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAI-300%20c7be68b2%5D%20Your%20platform%20team%20runs%20several%20Microsoft%20Foundry%20resources%20&exam=AI-300&question=c7be68b2>)

</details>

## <a id="q-31c7f7e2"></a>Question 9 · ID 31c7f7e2

*Domain: Design and implement an MLOps infrastructure*

An Azure Machine Learning workflow checks out the repository and then runs azure/login with OpenID Connect. The job already declares contents: read so the checkout step can read the code, but the login step still fails because GitHub does not issue an OIDC token. Which additional job permission must you declare so azure/login can obtain the token?

- **A.** id-token: write
- **B.** id-token: read
- **C.** contents: write
- **D.** actions: read

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Repository checkout only needs contents: read; obtaining the OIDC token additionally requires id-token: write, which the sample workflows declare alongside contents: read. Granting it lets GitHub issue the token azure/login exchanges for Azure access. Reference: <https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/deploy-github-actions>
- **B.** The OIDC token requires write access to the id-token permission; id-token: read does not let the job fetch the token, which is why the documented workflows set id-token: write. Reference: <https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/deploy-github-actions>
- **C.** Raising contents from read to write grants the ability to modify repository files; it still does not authorize GitHub to issue an OIDC identity token, so the login continues to fail. Reference: <https://learn.microsoft.com/en-us/azure/developer/github/connect-from-azure-openid-connect>
- **D.** actions: read grants read access to workflow run metadata; it has nothing to do with issuing an OIDC token for Azure federation, so azure/login still cannot obtain a token. Reference: <https://learn.microsoft.com/en-us/entra/workload-id/workload-identity-federation>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAI-300%2031c7f7e2%5D%20An%20Azure%20Machine%20Learning%20workflow%20checks%20out%20the%20repository&exam=AI-300&question=31c7f7e2>)

</details>

## <a id="q-5ee90dc5"></a>Question 10 · ID 5ee90dc5

*Domain: Design and implement a GenAIOps infrastructure*

A developer already holds the Contributor role on a Microsoft Foundry resource but receives 403 errors when creating an agent and calling a deployed model in a project. You determine the failure is a missing data-plane permission rather than a control-plane one. You must grant the least-privilege role that adds the required data-plane access so the developer can build and run inference. Which role should you assign?

- **A.** Foundry User
- **B.** Foundry Account Owner
- **C.** Azure AI Developer
- **D.** Reader

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Creating or updating an agent and running model inference are data-plane (dataActions) operations that Owner and Contributor alone do not grant. Foundry User adds the project data-plane actions, so assigning it resolves the 403 with the least additional privilege. Reference: <https://learn.microsoft.com/en-us/azure/foundry/concepts/administrator-guide>
- **B.** Foundry Account Owner adds full control-plane resource management but does not include the data-plane build-and-develop actions. Because the missing permission is data-plane, assigning Account Owner would not clear the 403. Reference: <https://learn.microsoft.com/en-us/azure/foundry/concepts/rbac-foundry>
- **C.** The Azure AI Developer role applies to Azure Machine Learning workspaces and Foundry hubs, not Foundry projects or hosted agents, so it does not grant the data-plane access this project requires. Reference: <https://learn.microsoft.com/en-us/azure/foundry/concepts/rbac-foundry>
- **D.** Reader grants only control-plane read access and no dataActions, so it cannot supply the missing data-plane permission and the 403 errors would persist. Reference: <https://learn.microsoft.com/en-us/azure/foundry/concepts/authentication-authorization-foundry>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAI-300%205ee90dc5%5D%20A%20developer%20already%20holds%20the%20Contributor%20role%20on%20a%20Microsof&exam=AI-300&question=5ee90dc5>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Microsoft. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← Azure exams](../README.md) · [All exams](../../README.md)
