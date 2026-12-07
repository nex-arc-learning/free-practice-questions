[← GCP exams](../README.md) · [All exams](../../README.md)

# GCP PMLE: Professional ML Engineer — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [20 more free questions and the full practice exam](<https://nex-arc-learning.com/gcp/pmle>)

## <a id="q-59d48cb9"></a>Question 1 · ID 59d48cb9

*Domain: Monitoring AI solutions*

Your team runs the nightly skew comparison for three BigQuery ML models as a SQL query and keeps the result rows in a table. During incident calls the on-call engineer wants the interactive distribution charts and the run-over-run history that the platform-trained models already show in the Google Cloud console, and the team has said it will not take on a reporting layer of its own to get them. What should you do?

- **A.** Store each night's result rows in a table, and build a Data Studio report over that table with one page for each model.
- **B.** Register each of the three models with Agent Platform, and ask the skew function for the visualization links in its output.
- **C.** Copy the three models into the project that holds the platform-trained models, and rerun the nightly comparison there.
- **D.** Deploy each model to an online inference endpoint, and create a Model Monitoring job on each endpoint so that the console shows its feature histograms.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** A report built over the result rows is exactly the reporting layer the team declined to own, and it reproduces charts the overview says Agent Platform already provides for registered models. Reference: <https://docs.cloud.google.com/bigquery/docs/model-monitoring-overview>
- **B.** The BigQuery ML monitoring overview states that monitoring visualization can only be used with models registered with Agent Platform, and that an existing model can be registered with the ALTER MODEL statement. It lists interactive exploration of distributions and historical tracking of results as what those visualizations provide; the skew function returns the links through its visualization argument. References: <https://docs.cloud.google.com/bigquery/docs/model-monitoring-overview> and <https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-validate-data-skew>
- **C.** The overview conditions monitoring visualization on registration with Agent Platform, not on which project stores the model, so an unregistered copy returns no visualization link wherever it is run. Reference: <https://docs.cloud.google.com/bigquery/docs/model-monitoring-overview>
- **D.** Model Monitoring v1 is configured on Agent Platform endpoints, and its histograms are built from the inference requests logged at that endpoint. These models are compared by a nightly query in BigQuery, so this adds serving resources that produce no inferences. References: <https://docs.cloud.google.com/gemini-enterprise-agent-platform/machine-learning/model-monitoring/overview> and <https://docs.cloud.google.com/gemini-enterprise-agent-platform/machine-learning/model-monitoring/using-model-monitoring>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPMLE%2059d48cb9%5D%20Your%20team%20runs%20the%20nightly%20skew%20comparison%20for%20three%20BigQuer&exam=PMLE&question=59d48cb9>)

</details>

## <a id="q-753554a2"></a>Question 2 · ID 753554a2

*Domain: Architecting low-code AI solutions*

Your data science team is building a linear regression model using BigQuery ML to predict customer lifetime value. The model uses numerical features that need standardization and categorical features that should be crossed. You need to ensure the same preprocessing is automatically applied during prediction without additional code maintenance. What should you do?

- **A.** Use ML.STANDARD\_SCALER() and ML.FEATURE\_CROSS() in a WITH clause before the CREATE MODEL statement, then create a Cloud Run function to apply identical preprocessing before each ML.PREDICT call.
- **B.** Create a materialized view with preprocessed features using ML.STANDARD\_SCALER() and ML.FEATURE\_CROSS(), then train the model on the view and manually apply the same transformations before calling ML.PREDICT.
- **C.** Use the TRANSFORM clause in the CREATE MODEL statement with ML.STANDARD\_SCALER() OVER() for numerical features and ML.FEATURE\_CROSS() for categorical features, then use ML.PREDICT directly on raw data.
- **D.** Use BigQuery SQL STDDEV and AVG functions to manually standardize features in a subquery, combine categorical features using CONCAT, and include these in the CREATE MODEL SELECT statement for training.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Incorrect. Using preprocessing functions in a WITH clause does not capture the statistics within the model. A Cloud Run function adds unnecessary complexity and maintenance overhead, and may introduce inconsistencies between training and serving preprocessing. Reference: <https://docs.cloud.google.com/bigquery/docs/manual-preprocessing>
- **B.** Incorrect. While this approach works for training, it requires manual replication of preprocessing during prediction, which increases maintenance complexity and introduces risk of training-serving skew if transformations are not exactly replicated. Reference: <https://docs.cloud.google.com/bigquery/docs/bigqueryml-transform>
- **C.** Correct. The TRANSFORM clause ensures that preprocessing transformations defined during training are automatically applied during prediction. ML.STANDARD\_SCALER is an analytic function that requires OVER() clause, and statistics computed during training are automatically reused during prediction. This approach prevents training-serving skew while minimizing maintenance. Reference: <https://docs.cloud.google.com/bigquery/docs/bigqueryml-transform>
- **D.** Incorrect. Manual standardization in a subquery does not preserve the computed statistics for reuse during prediction. This approach requires recalculating statistics on new data or manually storing and applying the original statistics, increasing complexity and risk of errors. Reference: <https://docs.cloud.google.com/bigquery/docs/manual-preprocessing>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPMLE%20753554a2%5D%20Your%20data%20science%20team%20is%20building%20a%20linear%20regression%20model&exam=PMLE&question=753554a2>)

</details>

## <a id="q-c00ed925"></a>Question 3 · ID c00ed925

*Domain: Scaling prototypes into ML models*

You are developing a deep learning model in an Agent Platform Workbench instance for image classification. Your current instance uses an e2-standard-4 machine type without GPU, but training is taking too long. You need to add a GPU to accelerate training while keeping costs manageable. What should you do?

- **A.** Stop the instance, attach an NVIDIA T4 GPU to the existing e2-standard-4 machine type, and restart the instance.
- **B.** Stop the instance, change the machine type to n1-standard-4 with an NVIDIA T4 GPU attached, and restart the instance.
- **C.** Configure the instance metadata to enable automatic GPU attachment on next boot by setting accelerator-type to NVIDIA\_TESLA\_T4.
- **D.** Change the machine type from e2-standard-4 to g2-standard-4 while the instance is running to take advantage of the built-in L4 GPU.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Incorrect because E2 machine types do not support GPU attachments. Only N1, A2, or G2 machine types can be used with GPUs. You would need to change the machine type to N1 to attach a GPU. Reference: <https://docs.cloud.google.com/compute/docs/gpus>
- **B.** Correct because N1 machine types support GPU attachments in Agent Platform Workbench. The NVIDIA T4 is a cost-effective GPU for training workloads. You must stop the instance to modify hardware configuration, then restart after making changes. Reference: <https://docs.cloud.google.com/gemini-enterprise-agent-platform/notebooks/workbench/instances/change-machine-type>
- **C.** Incorrect because GPU configuration cannot be enabled through metadata alone. GPU attachment requires changing the machine type to a GPU-compatible type like N1 and explicitly configuring the accelerator through the Notebooks API or console. Reference: <https://docs.cloud.google.com/gemini-enterprise-agent-platform/notebooks/workbench/instances/change-machine-type>
- **D.** Incorrect because you cannot change between G2 and non-G2 machine types on an existing instance. Additionally, machine type changes require the instance to be stopped first. Reference: <https://docs.cloud.google.com/gemini-enterprise-agent-platform/notebooks/workbench/instances/change-machine-type>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPMLE%20c00ed925%5D%20You%20are%20developing%20a%20deep%20learning%20model%20in%20an%20Agent%20Platfor&exam=PMLE&question=c00ed925>)

</details>

## <a id="q-51e5bf9d"></a>Question 4 · ID 51e5bf9d

*Domain: Serving and scaling models*

You are designing an event-driven ML inference pipeline where images uploaded to Cloud Storage should be classified and the results stored in BigQuery. The classification model is 200 MB and classification takes approximately 2 seconds per image. The upload volume varies significantly, with bursts of up to 100 images per minute during peak times and periods of no uploads lasting hours. You want to build a scalable, cost-effective solution with minimal operational overhead. What should you do?

- **A.** Deploy a Cloud Run function with a Cloud Storage trigger that loads the model in global scope, configure 2GB memory, and set concurrency to handle multiple requests per instance.
- **B.** Create a Dataflow streaming pipeline that monitors the Cloud Storage bucket and processes images using a custom DoFn that loads the model and performs classification.
- **C.** Deploy a Cloud Run function triggered by Cloud Storage events that sends each image to a Gemini Enterprise Agent Platform endpoint for classification, storing results in BigQuery.
- **D.** Create a Pub/Sub topic that receives notifications from Cloud Storage, and deploy the classification model on a Compute Engine managed instance group that scales based on Pub/Sub queue depth.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct because Cloud Run functions with Cloud Storage triggers provide automatic event-driven invocation without manual infrastructure management. Loading the model in global scope and using concurrency (available in 2nd gen) allows a single instance to handle multiple concurrent requests efficiently, reducing cold starts and costs. Reference: <https://docs.cloud.google.com/run/docs/triggering/storage-triggers>
- **B.** Incorrect because Dataflow streaming pipelines have minimum costs for always-running workers, making them less cost-effective for workloads with long periods of no activity. Cloud Run functions scale to zero and only charge for actual invocations. Reference: <https://docs.cloud.google.com/run/docs/triggering/storage-triggers>
- **C.** Incorrect because this adds unnecessary complexity and cost by using both Cloud Run functions and Gemini Enterprise Agent Platform endpoints. For a 200 MB model, Cloud Run functions can handle the inference directly without the additional network latency and cost of calling a separate endpoint. Reference: <https://docs.cloud.google.com/run/docs/triggering/storage-triggers>
- **D.** Incorrect because using a managed instance group adds significant operational overhead compared to Cloud Run functions. Managing VM scaling, health checks, and instance lifecycle requires more effort than serverless alternatives for this event-driven workload. Reference: <https://docs.cloud.google.com/run/docs/triggering/storage-triggers>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPMLE%2051e5bf9d%5D%20You%20are%20designing%20an%20event-driven%20ML%20inference%20pipeline%20wher&exam=PMLE&question=51e5bf9d>)

</details>

## <a id="q-e8e7f839"></a>Question 5 · ID e8e7f839

*Domain: Collaborating within and across teams to manage data and models*

An engineer reports that JupyterLab on a GPU-backed Agent Platform Workbench instance returns errors and will not open. On the instance's Health tab, the Docker service and the Docker reverse proxy agent both report a failure while the Jupyter API reports healthy. The instance holds conda environments and notebooks that exist nowhere else, and the support case you opened asks for the instance's logs and its installed package inventory. What should you do?

- **A.** Connect to the instance over SSH, run its built-in diagnostic tool with the repair option, and send the archive to support.
- **B.** Open the instance's Monitoring tab, read its custom JupyterLab metrics, and send those charts to the support case.
- **C.** Upgrade the instance's environment so that a newer image reinstalls the failed core services, and start the instance afterwards.
- **D.** Restore the instance's data disk from its most recent snapshot, and open JupyterLab again once the replacement disk has been attached.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** The health-monitoring page documents a built-in diagnostic tool that verifies the four core services, checks whether the boot and data disks are used beyond an 85% threshold, collects the /var/log logs and Docker status, and runs pip freeze and conda list, compressing everything into a .tar.gz file. The same page lists a repair option that tries to restore failed core services status, and the troubleshooting guide points at the same tool for collecting a diagnostic file. References: <https://docs.cloud.google.com/gemini-enterprise-agent-platform/notebooks/workbench/instances/monitor-health> and <https://docs.cloud.google.com/gemini-enterprise-agent-platform/machine-learning/general/troubleshooting-workbench>
- **B.** Those metrics only exist if the instance was created with custom metric reporting enabled, and the page describes them as JupyterLab counters. They contain none of the service logs or package inventory the case asks for. Reference: <https://docs.cloud.google.com/gemini-enterprise-agent-platform/notebooks/workbench/instances/monitor-health>
- **C.** The upgrade page states that Workbench can only upgrade instances while they are running, that the upgrade replaces the boot disk, and that backward compatibility isn't guaranteed and you should copy your data first. It is a version change, not a diagnostic step. Reference: <https://docs.cloud.google.com/gemini-enterprise-agent-platform/notebooks/workbench/instances/upgrade>
- **D.** The snapshot page states that restoring deletes the existing data disk, builds a new one from the snapshot and attaches it, which discards work that exists nowhere else. It also targets the data disk, while the Docker service and its reverse proxy agent run from the boot disk image. References: <https://docs.cloud.google.com/gemini-enterprise-agent-platform/notebooks/workbench/instances/restore-snapshot> and <https://docs.cloud.google.com/gemini-enterprise-agent-platform/notebooks/workbench/instances/upgrade>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPMLE%20e8e7f839%5D%20An%20engineer%20reports%20that%20JupyterLab%20on%20a%20GPU-backed%20Agent%20Pl&exam=PMLE&question=e8e7f839>)

</details>

## <a id="q-df855e72"></a>Question 6 · ID df855e72

*Domain: Scaling prototypes into ML models*

Your team trains on a 32-host TPU v6e slice that is recreated from the Google-managed Ubuntu TPU image at the start of every run. A startup script then installs several gigabytes of Python packages and one compiled data-loading library on each host, which adds roughly twelve minutes before the first training step. A transient package-index failure occasionally leaves a single host on a different package set than its peers. You want every host to reach the first step quickly and identically. What should you do?

- **A.** Build a custom TPU OS image that carries the packages and the compiled library, and configure the TPU agents and drivers inside it.
- **B.** Keep the Google-managed image, and wrap the package installation in a retry loop inside the startup script so that a failed package index is retried on the host.
- **C.** Enlarge the boot disk on each TPU VM so that the package installation completes without competing for space with the runtime.
- **D.** Provision the slice from the Google-managed image published for an earlier TPU generation, and pin the package versions on top of it.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** The TPU OS images page lists pre-loading custom software and libraries to reduce VM startup time as a documented reason to use a custom OS image on Compute Engine, which removes both the per-run installation and its dependence on a package index. That page also sets out the shared responsibility model for custom images: installing and configuring the TPU agents and drivers, plus compatibility and performance testing, become your responsibility rather than Google's. Reference: <https://docs.cloud.google.com/tpu/docs/tpu-os-images>
- **B.** Retrying narrows the window in which one host ends up on a different package set, but it keeps the installation inside every run, so the twelve minutes of startup work stay. The TPU OS images page instead points at a custom image for exactly this case, because pre-loading the software is what reduces VM startup time. Reference: <https://docs.cloud.google.com/tpu/docs/tpu-os-images>
- **C.** The storage options page describes the TPU VM boot disk as holding the operating system, TPU drivers, and libraries, and it presents resizing or adding disks as the answer to running out of space rather than to a slow start. Nothing on that page ties boot disk capacity to how long a startup-time package installation takes or to whether a package index responds. Reference: <https://docs.cloud.google.com/tpu/docs/storage-options>
- **D.** The Google-managed images are published per TPU version, with one Ubuntu image family listed for TPU7x and a different one for v6e, v5p, and v5e, and the image family and its image project are named when the TPU VM is created. An image family built for another generation is therefore not the image for this slice, and pinning versions on top of it leaves the installation and its twelve-minute cost in the startup path. References: <https://docs.cloud.google.com/tpu/docs/tpu-os-images> and <https://docs.cloud.google.com/tpu/docs/create-instance-compute>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPMLE%20df855e72%5D%20Your%20team%20trains%20on%20a%2032-host%20TPU%20v6e%20slice%20that%20is%20recreate&exam=PMLE&question=df855e72>)

</details>

## <a id="q-aae5e832"></a>Question 7 · ID aae5e832

*Domain: Serving and scaling models*

Your team serves an open-weights language model from vLLM replicas on a GPU node pool in a GKE Standard cluster. The Deployment came from a manifest that GKE Inference Quickstart generated, and each replica downloads roughly 120 GiB of weights from Hugging Face when its container starts. The GPU nodes were created with the default boot disk. Every replica downloads for several minutes and is then evicted, and the kubelet records that the node was low on ephemeral-storage. What should you do?

- **A.** Set the manifest's model cache directory to a path in the node's RAM-backed shared memory, so that the weights are held in memory rather than in the node's ephemeral storage.
- **B.** Turn on the cluster's capacity buffer feature so that spare GPU nodes are provisioned ahead of demand, which gives an evicted replica a node that still has room for its download.
- **C.** Declare an ephemeral-storage request on the inference container, so that the scheduler only places a replica on a node that can hold the download.
- **D.** Add a pod disruption budget that keeps a minimum number of replicas available, so that a replica is not removed while its download is still running.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** GKE Inference Quickstart documents this exact eviction: the model is cached on the node's boot disk, which is a form of ephemeral storage, whenever the generated manifest does not point the cache at a directory in the node's RAM, and the kubelet then evicts the Pod to reclaim ephemeral storage. The documented remedy is to use RAM for model caching by setting the cache directory to the node's shared-memory path. Reference: <https://docs.cloud.google.com/kubernetes-engine/docs/how-to/machine-learning/inference/inference-quickstart>
- **B.** Incorrect because capacity buffers proactively declare active or standby spare capacity to cut Pod startup latency, so every fresh node they provide carries the same default boot disk and reproduces the eviction; the feature is also a pre-GA offering rather than a supported fix. Reference: <https://docs.cloud.google.com/kubernetes-engine/docs/concepts/capacity-buffer>
- **C.** Incorrect because every node in this pool carries the default boot disk, which GKE documents as leaving well under the size of these weights once the reserved system overhead is taken out, so no node can satisfy such a request and the replicas simply stay unscheduled. Reference: <https://docs.cloud.google.com/kubernetes-engine/docs/how-to/machine-learning/inference/inference-quickstart>
- **D.** Incorrect because a disruption budget constrains the cluster autoscaler when it considers deleting a node, as GKE states in its scale-down rules, and it does not govern a kubelet that is reclaiming ephemeral storage on the node the replica is already running on. Reference: <https://docs.cloud.google.com/kubernetes-engine/docs/concepts/cluster-autoscaler>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPMLE%20aae5e832%5D%20Your%20team%20serves%20an%20open-weights%20language%20model%20from%20vLLM%20re&exam=PMLE&question=aae5e832>)

</details>

## <a id="q-f1106743"></a>Question 8 · ID f1106743

*Domain: Collaborating within and across teams to manage data and models*

You are building a Dataflow pipeline to preprocess raw transaction data stored in Cloud Storage for machine learning model training. The pipeline needs to join the transaction data with a 500 MB lookup table containing product category mappings that will be used multiple times throughout the pipeline for different transformation steps. You want to minimize shuffle operations and optimize pipeline performance. What should you do?

- **A.** Store the product category mappings in Cloud Bigtable and make external service calls from each DoFn transform that requires the lookup data.
- **B.** Use a side input to load the lookup table and reference it from multiple ParDo transforms throughout the pipeline for the join operations.
- **C.** Use CoGroupByKey transforms at each point in the pipeline where the transaction data needs to be joined with the product category mappings.
- **D.** Create separate batch pipelines for each transformation step that requires the product category mappings, writing intermediate results to Cloud Storage between steps.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Incorrect. While external lookups to Bigtable can be useful for very large or frequently changing data, for a 500 MB static lookup table that fits in memory, this approach adds unnecessary latency and complexity compared to using side inputs. Reference: <https://docs.cloud.google.com/dataflow/docs/guides/pipeline-best-practices>
- **B.** Correct. Side inputs provide a flexible way to solve common data processing problems such as data enrichment and keyed lookups. For lookup data that fits in memory and is used multiple times in the pipeline, creating a single side input that can be reused by multiple ParDo transforms is recommended instead of using multiple CoGroupByKey transforms. Reference: <https://docs.cloud.google.com/dataflow/docs/guides/pipeline-best-practices>
- **C.** Incorrect. Using multiple CoGroupByKey transforms for the same join operation increases shuffle operations and pipeline complexity. CoGroupByKey is more appropriate when joining large datasets that exceed worker memory, not for reusable lookups under 1GB. Reference: <https://docs.cloud.google.com/dataflow/docs/guides/pipeline-best-practices>
- **D.** Incorrect. Splitting a pipeline into multiple separate pipelines for the same transformation workflow adds significant overhead and complexity. This approach increases cost due to additional I/O operations and pipeline management overhead. Reference: <https://docs.cloud.google.com/dataflow/docs/guides/pipeline-best-practices>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPMLE%20f1106743%5D%20You%20are%20building%20a%20Dataflow%20pipeline%20to%20preprocess%20raw%20trans&exam=PMLE&question=f1106743>)

</details>

## <a id="q-10130494"></a>Question 9 · ID 10130494

*Domain: Automating and orchestrating ML pipelines*

Your Agent Platform Pipelines training run finishes with a model upload task and an evaluation report task. A colleague already added the Google Cloud Pipeline Components email notification task as the pipeline's exit handler, and the on-call rota receives a message from it every time the run ends. Only the training task sits inside the exit handler's body, because the upload and report tasks were written months later and were appended after it. Last week the upload task failed, the message the rota received still reported the run as succeeded, and the gap was found the next morning. What should you do?

- **A.** Make the upload task and the report task depend on the notification task's output, so the notification is produced only after both of them have finished.
- **B.** Give the upload task a retry count with a growing delay, so the failure is retried before the run finishes and the rota is told about it.
- **C.** Create the pipeline job with the fail-fast failure policy, so the run stops scheduling tasks as soon as the upload task fails and the message goes out sooner.
- **D.** Move the upload task and the report task inside the exit handler's body, so the message reports the status of every task the run performs.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** The exit handler's task is the one that runs when the pipeline exits, so ordering ordinary pipeline tasks after it inverts that relationship. Pipeline tasks are sequenced by routing one task's outputs into the next task's inputs, and building a dependency on the exit task does not make the exit report cover them. Reference: <https://docs.cloud.google.com/gemini-enterprise-agent-platform/machine-learning/pipelines/introduction>
- **B.** Retry settings control how many further attempts a failed task gets and how long the pipeline waits between them. The status the notification carries comes from the tasks inside the exit handler's body, so an upload that fails on every attempt still ends with a message reporting success. Reference: <https://docs.cloud.google.com/gemini-enterprise-agent-platform/machine-learning/pipelines/configure-retries> Reference: <https://docs.cloud.google.com/gemini-enterprise-agent-platform/machine-learning/pipelines/email-notifications>
- **C.** The failure policy governs whether the pipeline keeps scheduling new tasks after a failure, while what the notification reports on is the set of tasks wrapped in the exit handler's body. The message would therefore still be produced from the training task alone and would still read as succeeded. Reference: <https://docs.cloud.google.com/gemini-enterprise-agent-platform/machine-learning/pipelines/configure-failure-policy> Reference: <https://docs.cloud.google.com/gemini-enterprise-agent-platform/machine-learning/pipelines/email-notifications>
- **D.** The documented meaning of putting tasks in the body of the exit handler is that the notification component reports the status of those tasks when the pipeline exits, and the page gives the failing case directly: if a task within the exit handler's contents fails, the notification reports the status as failed. Tasks outside that body are therefore outside what the message describes, so bringing them inside is what makes a failed upload reach the rota. Reference: <https://docs.cloud.google.com/gemini-enterprise-agent-platform/machine-learning/pipelines/email-notifications>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPMLE%2010130494%5D%20Your%20Agent%20Platform%20Pipelines%20training%20run%20finishes%20with%20a%20m&exam=PMLE&question=10130494>)

</details>

## <a id="q-186fc3f2"></a>Question 10 · ID 186fc3f2

*Domain: Automating and orchestrating ML pipelines*

You are configuring a Cloud Build pipeline that will build ML training containers, push them to Artifact Registry, and trigger Agent Platform custom training jobs. Following the principle of least privilege, you need to configure the appropriate service account permissions. The Cloud Build service account currently has only the default permissions. Which additional IAM roles should you grant to the Cloud Build service account?

- **A.** Grant Cloud Build Service Account role and AI Platform Admin role for comprehensive ML pipeline access.
- **B.** Grant Project Editor role to ensure the service account has all necessary permissions for building and training.
- **C.** Grant Artifact Registry Writer role for pushing images and Agent Platform User role for submitting training jobs.
- **D.** Grant Storage Admin role for container storage and Compute Engine Admin role for training compute resources.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Incorrect because the Cloud Build Service Account role is for the Cloud Build service account itself and does not grant permissions to external services. AI Platform Admin is overly permissive and includes permissions beyond what is needed for submitting training jobs. Reference: <https://docs.cloud.google.com/build/docs/iam-roles-permissions>
- **B.** Incorrect because the Project Editor role is overly permissive and violates the principle of least privilege. It grants broad access to many resources beyond what is needed for this specific pipeline, increasing security risk. Reference: <https://docs.cloud.google.com/build/docs/cloud-build-service-account>
- **C.** Correct because the Artifact Registry Writer role provides the minimum permissions needed to push container images to Artifact Registry, and the Agent Platform User role includes permissions to create and manage Gemini Enterprise Agent Platform training jobs. This follows the principle of least privilege by granting only the permissions necessary for the specific tasks. Reference: <https://docs.cloud.google.com/build/docs/securing-builds/configure-access-for-cloud-build-service-account> and <https://docs.cloud.google.com/gemini-enterprise-agent-platform/machine-learning/general/access-control>
- **D.** Incorrect because these roles do not provide the correct permissions for Artifact Registry or Gemini Enterprise Agent Platform operations. Artifact Registry uses its own IAM roles separate from Cloud Storage, and Gemini Enterprise Agent Platform training requires Gemini Enterprise Agent Platform-specific roles rather than Compute Engine Admin. Reference: <https://docs.cloud.google.com/artifact-registry/docs/access-control>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPMLE%20186fc3f2%5D%20You%20are%20configuring%20a%20Cloud%20Build%20pipeline%20that%20will%20build%20M&exam=PMLE&question=186fc3f2>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Google. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← GCP exams](../README.md) · [All exams](../../README.md)
