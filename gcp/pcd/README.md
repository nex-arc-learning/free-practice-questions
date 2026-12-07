[← GCP exams](../README.md) · [All exams](../../README.md)

# GCP PCD: Professional Cloud Developer — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [20 more free questions and the full practice exam](<https://nex-arc-learning.com/gcp/pcd>)

## <a id="q-5ea48fe5"></a>Question 1 · ID 5ea48fe5

*Domain: Integrating applications with Google Cloud services*

You are developing an application that frequently lists objects in a Cloud Storage bucket. After deployment to production, you observe that your request rate is approaching 5000 read requests per second. You want to ensure continued reliable operation while the bucket scales. What should you do?

- **A.** Enable hierarchical namespace on the bucket to bypass the initial QPS limits and allow unlimited read requests immediately.
- **B.** Ramp up your request rate gradually, no faster than doubling every 20 minutes, and implement retry logic with exponential backoff for 408 and 429 errors.
- **C.** Request a quota increase through the Google Cloud Console to immediately raise the read request limit beyond 5000 requests per second.
- **D.** Distribute objects across multiple buckets using consistent hashing to spread the read load and avoid hitting per-bucket rate limits.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Incorrect. While buckets with hierarchical namespace enabled offer up to 8 times higher initial QPS limits, they do not provide unlimited requests. The proper approach still involves gradual ramp-up and retry logic. Reference: <https://cloud.google.com/storage/docs/request-rate>
- **B.** Correct. Cloud Storage auto-scales based on request patterns, but the initial limit is approximately 5000 read requests per second. Google recommends ramping up gradually and retrying requests with exponential backoff when encountering 408 or 429 response codes. Reference: <https://cloud.google.com/storage/docs/request-rate>
- **C.** Incorrect. Cloud Storage rate limits are managed through auto-scaling rather than fixed quotas that can be increased. The service automatically scales capacity based on gradual traffic increases. Reference: <https://cloud.google.com/storage/docs/request-rate>
- **D.** Incorrect. While distributing across buckets can help with extremely high loads, this requires significant architectural changes and adds operational complexity. The recommended approach is to gradually ramp up requests to allow auto-scaling. Reference: <https://cloud.google.com/storage/docs/request-rate>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPCD%205ea48fe5%5D%20You%20are%20developing%20an%20application%20that%20frequently%20lists%20obje&exam=PCD&question=5ea48fe5>)

</details>

## <a id="q-e98a768e"></a>Question 2 · ID e98a768e

*Domain: Integrating applications with Google Cloud services*

Your GKE-based application reports custom health metrics using Prometheus format. You want to be notified when a critical service stops reporting its health metric for more than 15 minutes, indicating a potential outage. You need to configure the appropriate alerting policy. What should you do?

- **A.** Create a forecasted metric-value alerting policy that predicts when the health metric will drop to zero based on historical trends over a 15-minute forecast window.
- **B.** Create a metric-absence alerting policy that monitors the custom health metric, set the trigger absence time to 15 minutes, and ensure the policy has at least one successful metric data point after creation.
- **C.** Create a metric-threshold alerting policy that monitors the custom health metric, set the threshold to zero, and configure the retest window to 15 minutes.
- **D.** Create a log-based alerting policy that monitors application logs for error messages, configure a filter that matches 'health check failed' messages within a 15-minute window.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Incorrect. Forecasted alerting policies predict future metric values based on trends, but they don't detect the complete absence of metric data. When a service stops reporting entirely, forecast calculations cannot be performed. Metric-absence conditions are designed specifically for this use case. Reference: <https://cloud.google.com/monitoring/alerts/metric-forecast>
- **B.** Correct. A metric-absence alerting policy triggers when no data is received for a specified duration. Setting the trigger absence time to 15 minutes means the condition is met after 15 minutes of missing data. The policy requires at least one successful measurement after creation to establish a baseline. Reference: <https://cloud.google.com/monitoring/alerts/metric-absence>
- **C.** Incorrect. A metric-threshold policy compares metric values against a threshold. If the metric stops reporting entirely, a threshold condition cannot detect this absence because there are no values to compare. You need a metric-absence condition for this scenario. Reference: <https://cloud.google.com/monitoring/alerts/concepts-indepth>
- **D.** Incorrect. Log-based alerting policies detect specific log messages, not the absence of metrics. If the service stops completely, it may not generate logs either. A metric-absence alerting policy is the appropriate choice for detecting when metrics stop being reported. Reference: <https://cloud.google.com/logging/docs/alerting/log-based-alerts>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPCD%20e98a768e%5D%20Your%20GKE-based%20application%20reports%20custom%20health%20metrics%20usi&exam=PCD&question=e98a768e>)

</details>

## <a id="q-d1b67bdb"></a>Question 3 · ID d1b67bdb

*Domain: Building and testing applications*

Your team runs automated integration tests in Cloud Build that occasionally produce flaky results. You want to configure your build to allow specific test steps to fail without failing the entire build, but only when the failure produces a specific exit code (exit code 3) that indicates a known flaky condition. How should you configure this in your cloudbuild.yaml?

- **A.** Set allowFailure: true on the test step to allow the step to fail without affecting the overall build status.
- **B.** Configure a Cloud Build notifier to filter builds that fail with exit code 3 and automatically retry them.
- **C.** Add the allowExitCodes field to the test step and specify \[3\] as the allowed exit code value.
- **D.** Wrap the test command in a shell script that catches exit code 3 and converts it to exit code 0 before returning.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Incorrect. The allowFailure field allows any failure regardless of exit code, which would mask genuine test failures. The allowExitCodes field provides more precise control over which specific exit codes are acceptable. Reference: <https://cloud.google.com/build/docs/build-config-file-schema>
- **B.** Incorrect. Cloud Build notifiers are used for sending notifications about build events, not for controlling build behavior or automatic retries based on exit codes. The allowExitCodes field is the correct approach for this scenario. Reference: <https://cloud.google.com/build/docs/build-config-file-schema>
- **C.** Correct. The allowExitCodes field allows you to specify that a build step failure can be ignored when that step returns a particular exit code. This enables fine-grained control over which specific failure types are acceptable. Reference: <https://cloud.google.com/build/docs/build-config-file-schema>
- **D.** Incorrect. While this workaround could function, it adds unnecessary complexity and obscures the actual test result. Cloud Build's native allowExitCodes field provides a cleaner, more maintainable solution for this scenario. Reference: <https://cloud.google.com/build/docs/build-config-file-schema>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPCD%20d1b67bdb%5D%20Your%20team%20runs%20automated%20integration%20tests%20in%20Cloud%20Build%20th&exam=PCD&question=d1b67bdb>)

</details>

## <a id="q-ff863268"></a>Question 4 · ID ff863268

*Domain: Designing highly scalable, available, and reliable cloud-native applications*

You are developing a CPU-intensive API using Cloud Run that processes image transformations. Your application is single-threaded due to a legacy library constraint, but you allocated 4 vCPUs per instance because the application requires 8 GiB of memory. During load testing, you notice that the application is not scaling properly despite high latency. Upon investigation, you see that average CPU utilization remains low even when requests are queuing. What should you do to improve the autoscaling behavior?

- **A.** Increase the maximum instances limit to allow Cloud Run to provision more instances during traffic spikes.
- **B.** Increase the request timeout setting to give instances more time to process requests before autoscaling.
- **C.** Enable instance-based billing to allocate CPU continuously and improve CPU utilization calculations for autoscaling.
- **D.** Lower the maximum concurrency setting to encourage scaling based on request throughput instead of CPU utilization.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Incorrect. Increasing max instances alone won't help because the autoscaler isn't triggering new instances due to the low average CPU utilization across all vCPUs. The underlying scaling metric issue must be addressed first. Reference: <https://cloud.google.com/run/docs/about-instance-autoscaling>
- **B.** Incorrect. Increasing request timeout doesn't address the autoscaling issue. The problem is that CPU-based autoscaling isn't triggering because the average CPU utilization across all vCPUs appears low despite one core being maxed out. Reference: <https://cloud.google.com/run/docs/configuring/request-timeout>
- **C.** Incorrect. Instance-based billing allocates CPU outside of request processing but doesn't change how CPU utilization is calculated across multiple vCPUs. The fundamental issue of single-threaded workload on multi-vCPU instances remains. Reference: <https://cloud.google.com/run/docs/configuring/billing-settings>
- **D.** Correct. When a single-threaded application runs on multi-vCPU instances, it may max out one vCPU core while others remain idle. The Cloud Run autoscaler measures average CPU utilization across all vCPUs, which can remain deceptively low. Lowering maximum concurrency becomes an important tool to force scaling based on request throughput rather than relying on CPU-based autoscaling. Reference: <https://cloud.google.com/run/docs/about-concurrency>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPCD%20ff863268%5D%20You%20are%20developing%20a%20CPU-intensive%20API%20using%20Cloud%20Run%20that%20&exam=PCD&question=ff863268>)

</details>

## <a id="q-56e8100a"></a>Question 5 · ID 56e8100a

*Domain: Deploying applications*

Your company has a Cloud Run service that connects to a Cloud SQL instance in a VPC network through a Serverless VPC Access connector. The security team requires that all outbound traffic from the Cloud Run service must go through the VPC network to enforce firewall rules and use Cloud NAT for external API calls. How should you configure the Cloud Run service to meet this requirement?

- **A.** Configure VPC Service Controls to create a service perimeter that includes the Cloud Run service and requires egress rules.
- **B.** Configure the VPC egress setting to 'Route all traffic to the VPC' when deploying the Cloud Run service with the connector.
- **C.** Configure the VPC egress setting to 'Route only requests to private IPs to the VPC' and add static routes for external APIs.
- **D.** Create a Cloud Armor security policy and attach it to the Cloud Run service to control egress traffic.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Incorrect. While VPC Service Controls can restrict data exfiltration, they do not route traffic through the VPC network or enable Cloud NAT for external calls. Reference: <https://cloud.google.com/run/docs/configuring/vpc-connectors>
- **B.** Correct. Setting the egress to 'Route all traffic to the VPC' (ALL\_TRAFFIC) ensures that all outbound requests from the Cloud Run service are routed through the VPC network, where firewall rules and Cloud NAT can be applied. Reference: <https://cloud.google.com/run/docs/configuring/vpc-connectors>
- **C.** Incorrect. The 'private-ranges-only' egress setting only routes traffic to internal addresses through the VPC. External traffic bypasses the VPC and cannot be controlled by Cloud NAT or firewall rules. Reference: <https://cloud.google.com/run/docs/configuring/vpc-connectors>
- **D.** Incorrect. Cloud Armor protects services from incoming traffic and DoS attacks; it does not control egress traffic from Cloud Run to external destinations. Reference: <https://cloud.google.com/run/docs/configuring/vpc-connectors>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPCD%2056e8100a%5D%20Your%20company%20has%20a%20Cloud%20Run%20service%20that%20connects%20to%20a%20Clou&exam=PCD&question=56e8100a>)

</details>

## <a id="q-9bf70841"></a>Question 6 · ID 9bf70841

*Domain: Designing highly scalable, available, and reliable cloud-native applications*

Your organization uses VPC Service Controls to protect Cloud Storage and BigQuery services within a perimeter. Users within VMs in the perimeter's VPC network report they can access unsupported Google Cloud services like Cloud Shell, potentially creating data exfiltration paths. How should you address this security gap?

- **A.** Enable VPC accessible services and configure it to allow only restricted services. Configure DNS to point \*.googleapis.com to restricted.googleapis.com for VMs inside the perimeter.
- **B.** Create egress rules that explicitly deny access to unsupported services from identities within the perimeter to prevent data exfiltration through those services.
- **C.** Configure firewall rules on the VPC network to block outbound traffic to IP addresses associated with unsupported Google Cloud services like Cloud Shell.
- **D.** Add all unsupported services to the restricted services list in the perimeter configuration to block access to services like Cloud Shell from within the VPC.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct. VPC accessible services limits what services can be accessed from network endpoints inside the perimeter. Combined with the restricted VIP (restricted.googleapis.com), this blocks access to unsupported services that could be used for data exfiltration. Reference: <https://cloud.google.com/vpc-service-controls/docs/service-perimeters>
- **B.** Incorrect. Egress rules in VPC Service Controls are allow rules that permit access to external resources; they cannot be configured to deny access. VPC accessible services is the correct feature to limit service access from inside a perimeter. Reference: <https://cloud.google.com/vpc-service-controls/docs/service-perimeters>
- **C.** Incorrect. Google Cloud services share IP ranges, and services like Cloud Shell don't have dedicated IP ranges that can be blocked by firewall rules. VPC Service Controls and VPC accessible services are the appropriate mechanisms for this scenario. Reference: <https://cloud.google.com/vpc-service-controls/docs/service-perimeters>
- **D.** Incorrect. VPC Service Controls only allows adding supported services to the restricted services list. Attempting to restrict an unsupported service using gcloud or the Access Context Manager API will result in an error. Reference: <https://cloud.google.com/vpc-service-controls/docs/overview>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPCD%209bf70841%5D%20Your%20organization%20uses%20VPC%20Service%20Controls%20to%20protect%20Cloud&exam=PCD&question=9bf70841>)

</details>

## <a id="q-a0f16dc0"></a>Question 7 · ID a0f16dc0

*Domain: Deploying applications*

You are developing a Cloud Run service that needs to access API keys stored in Secret Manager. The API keys are rotated regularly, and you want the running application to use updated secrets without requiring a new deployment. What is the recommended approach?

- **A.** Store the secret in Memorystore for Redis and poll for changes from your application code periodically.
- **B.** Configure a Cloud Scheduler job to trigger redeployment of the Cloud Run service whenever the secret is rotated.
- **C.** Expose the secret as an environment variable with the latest alias. Environment variables automatically refresh when secrets are rotated.
- **D.** Mount the secret as a volume and read the secret value from the file at runtime. Cloud Run fetches the latest secret value when reading the mounted volume.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Incorrect. This adds unnecessary infrastructure complexity. Secret Manager with volume mounts natively supports secret rotation. Memorystore is designed for caching application data, not for managing secrets. Reference: <https://cloud.google.com/run/docs/configuring/services/secrets>
- **B.** Incorrect. While this would eventually update the secrets, it requires unnecessary redeployments and adds operational complexity. Mounting secrets as volumes allows automatic refresh without redeployment. Reference: <https://cloud.google.com/run/docs/configuring/services/secrets>
- **C.** Incorrect. Environment variables are resolved at instance startup time, not at runtime. Once the instance starts, the environment variable value does not change until a new instance starts. Volume mounts should be used for secrets that need to be refreshed during runtime. Reference: <https://cloud.google.com/run/docs/configuring/services/secrets>
- **D.** Correct. When you mount secrets as a volume, Cloud Run makes the secret available as files. When reading a volume, Cloud Run always fetches the secret value from Secret Manager. This method works well with secret rotation as the application can read updated values without redeployment. Reference: <https://cloud.google.com/run/docs/configuring/services/secrets>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPCD%20a0f16dc0%5D%20You%20are%20developing%20a%20Cloud%20Run%20service%20that%20needs%20to%20access%20&exam=PCD&question=a0f16dc0>)

</details>

## <a id="q-7b871db4"></a>Question 8 · ID 7b871db4

*Domain: Building and testing applications*

Your Cloud Build pipeline reads a secret from Secret Manager during a build step. To meet a new compliance requirement, your security team needs assurance that the secret payload is never written to build logs, build history, or persistent disks on the build worker. Which approach should you use?

- **A.** Use the env field of the build step to set the environment variable to the literal secret value, and rely on the default service account encryption to protect it at rest.
- **B.** Pass the secret value as a user-defined substitution variable on the build trigger, and reference it with <span>$</span>\_SECRET inside the build step's args field.
- **C.** Store the secret in Cloud Storage with object-level encryption using a Cloud KMS key. Download the object in a build step, read its contents into an environment variable, and delete the local file before the step exits.
- **D.** Reference the secret using the availableSecrets field and the secretEnv attribute in the build step. Avoid printing the environment variable inside any script executed by the step.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Incorrect because values placed in the env field are stored in the cloudbuild.yaml file as plaintext and are visible in build history. Sensitive values must be retrieved from Secret Manager at runtime. Reference: <https://cloud.google.com/build/docs/build-config-file-schema>
- **B.** Incorrect because user-defined substitutions are stored in the trigger configuration and may appear in the build history and logs. They are not encrypted and are unsuitable for storing sensitive values. Reference: <https://cloud.google.com/build/docs/configuring-builds/substitute-variable-values>
- **C.** Incorrect because the plaintext secret is written to the build worker's local disk during download, which violates the requirement that the payload never touches persistent disks. Secret Manager's availableSecrets injection avoids writing to disk. Reference: <https://cloud.google.com/build/docs/securing-builds/use-secrets>
- **D.** Correct because secrets referenced through availableSecrets and exposed via secretEnv are injected as environment variables at runtime and are scrubbed from the build log output, and they are not persisted in build history. The remaining risk is the build script itself echoing the value, which the developer controls. Reference: <https://cloud.google.com/build/docs/securing-builds/use-secrets>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPCD%207b871db4%5D%20Your%20Cloud%20Build%20pipeline%20reads%20a%20secret%20from%20Secret%20Manager&exam=PCD&question=7b871db4>)

</details>

## <a id="q-0867a760"></a>Question 9 · ID 0867a760

*Domain: Designing highly scalable, available, and reliable cloud-native applications*

You are operating a social media analytics platform using Cloud Bigtable. Your row key design uses user\_id as the prefix. After launching a marketing campaign, you discover that a few celebrity accounts receive significantly more traffic than other users, causing elevated P99 latencies. You need to resolve this performance issue while maintaining the ability to query data by user. What should you do?

- **A.** Configure garbage collection policies to retain fewer versions of data for celebrity user rows to reduce storage and access overhead.
- **B.** Enable autoscaling on the Bigtable cluster to automatically add nodes when traffic increases from celebrity accounts.
- **C.** Create separate Bigtable tables for celebrity users to isolate their traffic from regular users.
- **D.** Implement key salting by prepending a computed hash prefix to the row key, distributing traffic for highly active rows across multiple tablets.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Incorrect. Garbage collection policies control data retention and storage, not read/write performance. Hotspotting is caused by concentrated access patterns in the row key space, which garbage collection does not address. Reference: <https://cloud.google.com/bigtable/docs/schema-design>
- **B.** Incorrect. Autoscaling is not the correct solution for resolving hotspotting. Hot tablets are caused by uneven access patterns in the row key space, and adding more nodes does not solve this problem. Google recommends reviewing row key and schema design for hotspot issues. Reference: <https://cloud.google.com/blog/products/databases/dive-deep-into-bigtable-autoscaling-and-how-it-optimizes-costs>
- **C.** Incorrect. Creating separate tables for different users is not a recommended practice. Bigtable performs better with consolidated datasets in single tables, and sending requests to many tables increases backend connection overhead. Reference: <https://cloud.google.com/bigtable/docs/schema-design>
- **D.** Correct. Key salting prepends an additional value (salt) to the row key, creating multiple physical rows for one logical row. This distributes the throughput across multiple tablets and nodes, reducing hotspots from highly active users like celebrity accounts. Reference: <https://cloud.google.com/blog/products/databases/cloud-bigtable-schema-optimization-key-salting/>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPCD%200867a760%5D%20You%20are%20operating%20a%20social%20media%20analytics%20platform%20using%20Cl&exam=PCD&question=0867a760>)

</details>

## <a id="q-164080af"></a>Question 10 · ID 164080af

*Domain: Deploying applications*

Your HorizontalPodAutoscaler on a GKE Standard cluster correctly scales a Deployment out toward its maxReplicas during traffic spikes. However, many of the new Pods remain in a Pending state with FailedScheduling events indicating insufficient CPU on the existing nodes. You need the cluster to provide capacity for the additional Pods automatically. What should you do?

- **A.** Lower the CPU resource requests on the Deployment's containers so that more Pods can be packed onto the existing nodes during traffic spikes.
- **B.** Enable cluster autoscaler on the node pool so that nodes are added automatically when Pods cannot be scheduled due to insufficient resources.
- **C.** Reduce the maxReplicas value in the HorizontalPodAutoscaler so that the Deployment never requests more Pods than the current nodes can schedule.
- **D.** Create a second HorizontalPodAutoscaler that targets the same Deployment using memory utilization so that the combined autoscalers distribute Pods more evenly across the available nodes and avoid the Pending state.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Incorrect because reducing requests below actual needs causes CPU contention and degraded performance, and it does not address sustained capacity needs. Reference: <https://cloud.google.com/kubernetes-engine/docs/concepts/cluster-autoscaler>
- **B.** Correct because the HPA only adjusts Pod counts; the cluster autoscaler adds nodes when Pods are unschedulable, providing the capacity needed for scaled-out Pods. Reference: <https://cloud.google.com/kubernetes-engine/docs/concepts/cluster-autoscaler>
- **C.** Incorrect because capping replicas to fit current nodes limits the application's ability to handle load rather than supplying the required capacity. Reference: <https://cloud.google.com/kubernetes-engine/docs/concepts/cluster-autoscaler>
- **D.** Incorrect because multiple HPAs on one Deployment cause conflicting scaling decisions and still do not add node capacity to schedule Pending Pods. Reference: <https://cloud.google.com/kubernetes-engine/docs/concepts/cluster-autoscaler>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPCD%20164080af%5D%20Your%20HorizontalPodAutoscaler%20on%20a%20GKE%20Standard%20cluster%20corre&exam=PCD&question=164080af>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Google. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← GCP exams](../README.md) · [All exams](../../README.md)
