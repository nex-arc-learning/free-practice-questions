[← GCP exams](../README.md) · [All exams](../../README.md)

# GCP PCDOE: Professional DevOps Engineer — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [20 more free questions and the full practice exam](<https://nex-arc-learning.com/gcp/pcdoe>)

## <a id="q-f980c72b"></a>Question 1 · ID f980c72b

*Domain: Bootstrapping and maintaining a Google Cloud organization*

Your organization has two separate VPC Service Controls perimeters: one for the production environment and one for a data analytics environment. A data pipeline needs to read data from Cloud Storage in the production perimeter and write processed results to BigQuery in the analytics perimeter. You need to enable this data exchange while maintaining strong security boundaries. What should you do?

- **A.** Move both the Cloud Storage bucket and BigQuery dataset into a single unified perimeter to eliminate cross-perimeter communication requirements.
- **B.** Configure egress rules on the production perimeter and ingress rules on the analytics perimeter specifying the service accounts, services, and projects involved.
- **C.** Create a perimeter bridge between the production and analytics perimeters to allow bidirectional communication between all projects.
- **D.** Configure access levels in Access Context Manager to allow the data pipeline service account to bypass both perimeters based on its identity.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Incorrect. Combining environments that should be isolated defeats the purpose of having separate security perimeters for production and analytics workloads. Ingress and egress rules maintain isolation while enabling controlled data exchange. Reference: <https://cloud.google.com/vpc-service-controls/docs/ingress-egress-rules>
- **B.** Correct. Ingress and egress rules provide granular control for secure data exchange between perimeters. They allow you to specify the exact identities, services, methods, and projects involved in the data exchange, minimizing exfiltration risk. This approach is recommended over perimeter bridges. Reference: <https://cloud.google.com/vpc-service-controls/docs/ingress-egress-rules>
- **C.** Incorrect. While perimeter bridges enable communication between perimeters, they provide bidirectional access for all included projects, which is less secure than using ingress and egress rules with specific constraints. Google recommends using ingress and egress rules instead. Reference: <https://cloud.google.com/vpc-service-controls/docs/overview>
- **D.** Incorrect. Access levels only allow requests from outside a perimeter to access resources inside. They cannot enable requests from inside a perimeter to reach resources outside, which is needed for the egress side of this data flow. Reference: <https://cloud.google.com/vpc-service-controls/docs/use-access-levels>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPCDOE%20f980c72b%5D%20Your%20organization%20has%20two%20separate%20VPC%20Service%20Controls%20peri&exam=PCDOE&question=f980c72b>)

</details>

## <a id="q-f322d14f"></a>Question 2 · ID f322d14f

*Domain: Optimizing performance and cost*

Your organization runs E2 machine type instances across multiple regions with steady-state workloads. You notice that N2 instances receive sustained use discounts but want to understand why your E2 instances are not showing the same discount. You need to identify the reason and optimize costs for your E2 instances. What should you do?

- **A.** Wait longer because sustained use discounts for E2 instances only apply after 50% of the month usage.
- **B.** Purchase resource-based committed use discounts for E2 instances because E2 machine types are not eligible for sustained use discounts.
- **C.** Enable sustained use discounts in the billing settings because they are disabled by default for E2 machines.
- **D.** Move your projects to a different Cloud Billing account because SUDs only apply to the primary billing account.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Incorrect. E2 machine types are not eligible for sustained use discounts regardless of usage duration. The 25% of month threshold applies to eligible machine types like N1, N2, and N2D, but not E2. Reference: <https://cloud.google.com/compute/docs/sustained-use-discounts>
- **B.** Correct. E2 machine series does not offer sustained use discounts. However, E2 provides consistently low on-demand and committed-use pricing. To optimize costs for steady-state E2 workloads, you should purchase resource-based CUDs which offer up to 55% discount for 3-year commitments. Reference: <https://cloud.google.com/compute/docs/sustained-use-discounts>
- **C.** Incorrect. Sustained use discounts are automatically applied and cannot be enabled or disabled manually. E2 machines are simply not eligible for SUDs by design. Reference: <https://cloud.google.com/compute/docs/sustained-use-discounts>
- **D.** Incorrect. Sustained use discounts apply to all Self-serve Cloud Billing accounts automatically. The issue is that E2 machines are not eligible for SUDs, not a billing account configuration. Reference: <https://cloud.google.com/compute/docs/sustained-use-discounts>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPCDOE%20f322d14f%5D%20Your%20organization%20runs%20E2%20machine%20type%20instances%20across%20mult&exam=PCDOE&question=f322d14f>)

</details>

## <a id="q-22b01517"></a>Question 3 · ID 22b01517

*Domain: Applying site reliability engineering practices*

Your team has deployed a global external Application Load Balancer with serverless NEG backends pointing to Cloud Run services in multiple regions. You need to configure the load balancer to automatically redirect traffic away from a regional Cloud Run service that is returning HTTP 5xx errors due to a faulty deployment. You want to minimize manual intervention during incidents. What should you configure?

- **A.** Configure health checks on the serverless NEG backends to detect failing services and remove them from the load balancing pool.
- **B.** Configure a failover ratio on the backend service to trigger automatic failover to backup regional backends when errors increase.
- **C.** Enable outlier detection on the backend service with consecutiveErrors and enforcingConsecutiveErrors settings.
- **D.** Create a Cloud DNS failover routing policy with health checks to redirect traffic away from the unhealthy region during errors.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Incorrect. Health checks are not supported for serverless NEG backends. Outlier detection is the recommended approach for detecting unhealthy serverless resources. Reference: <https://cloud.google.com/load-balancing/docs/negs/serverless-neg-concepts>
- **B.** Incorrect. Failover ratio is a feature of passthrough Network Load Balancers with primary and backup backends, not Application Load Balancers with serverless NEGs. Reference: <https://cloud.google.com/load-balancing/docs/network/networklb-failover-overview>
- **C.** Correct. Outlier detection can automatically detect unhealthy endpoints by monitoring consecutive 5xx errors and temporarily eject them from the load-balancing pool. This enables automatic traffic redirection to healthy regions without manual intervention when serverless backends return errors. Reference: <https://cloud.google.com/load-balancing/docs/https/setup-global-ext-https-serverless>
- **D.** Incorrect. While DNS failover can help with load balancer-level failures, it does not detect application-level 5xx errors from Cloud Run services. Outlier detection on the backend service provides faster and more granular error detection. Reference: <https://cloud.google.com/load-balancing/docs/negs/serverless-neg-concepts>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPCDOE%2022b01517%5D%20Your%20team%20has%20deployed%20a%20global%20external%20Application%20Load%20Ba&exam=PCDOE&question=22b01517>)

</details>

## <a id="q-2ea1a36f"></a>Question 4 · ID 2ea1a36f

*Domain: Implementing observability practices and troubleshooting issues*

You are investigating latency issues in a GKE application instrumented with OpenTelemetry. Using Cloud Trace Explorer, you observe that the p99 latency is significantly higher than the p50 latency. You need to identify which specific operations are causing the tail latency. What should you do?

- **A.** Select the span duration heatmap, identify cells with outlier latencies, and examine the detailed trace waterfall to find the slow spans.
- **B.** Export all trace data to BigQuery and run SQL queries to calculate average span durations grouped by service.
- **C.** Create a Cloud Monitoring alert based on the mean latency threshold and review alert notifications for anomaly patterns.
- **D.** Use the span rate line chart to identify services with high traffic volume and focus optimization efforts there.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct. The Cloud Trace Explorer's span duration heatmap helps visualize latency distribution, and selecting outlier cells allows you to drill down into individual traces. The Gantt chart (waterfall view) shows each span's duration within a trace, helping identify which specific operations are taking the longest. Reference: <https://docs.cloud.google.com/trace/docs/finding-traces>
- **B.** Incorrect. While BigQuery export is useful for advanced analysis, calculating averages would mask the tail latency issues. The built-in Trace Explorer visualization with percentile charts and heatmaps is more appropriate for identifying outliers. Reference: <https://docs.cloud.google.com/trace/docs/finding-traces>
- **C.** Incorrect. Mean latency alerts are not effective for identifying tail latency issues because they don't capture the p99 outliers. The span duration heatmap and percentile charts in Trace Explorer provide better visibility into tail latency. Reference: <https://docs.cloud.google.com/trace/docs/finding-traces>
- **D.** Incorrect. High traffic volume does not necessarily correlate with tail latency issues. The span duration percentile chart shows p50/p90/p95/p99 trends, which directly reveals whether specific services have disproportionately high tail latency. Reference: <https://docs.cloud.google.com/trace/docs/finding-traces>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPCDOE%202ea1a36f%5D%20You%20are%20investigating%20latency%20issues%20in%20a%20GKE%20application%20in&exam=PCDOE&question=2ea1a36f>)

</details>

## <a id="q-5d582763"></a>Question 5 · ID 5d582763

*Domain: Bootstrapping and maintaining a Google Cloud organization*

You are deploying Config Connector on an existing GKE Standard cluster using the GKE add-on installation method. After enabling the add-on, the Config Connector controller pods are failing to start, and you see authentication errors in the logs. The cluster was created without Workload Identity Federation enabled. What should you do to resolve this issue?

- **A.** Create an IAM service account key, store it as a Kubernetes secret in the cnrm-system namespace, and configure Config Connector to use the secret.
- **B.** Enable Workload Identity Federation for GKE on the cluster only and restart the Config Connector pods using kubectl rollout restart.
- **C.** Enable Workload Identity Federation for GKE on the cluster and update all node pools to use GKE\_METADATA workload metadata mode.
- **D.** Switch to manual installation of Config Connector using the Kubernetes Operator to bypass the Workload Identity requirement.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Incorrect. The GKE add-on installation method requires Workload Identity Federation and does not support service account key-based authentication. Service account keys can only be used with manual installation on non-GKE Kubernetes distributions. Reference: <https://cloud.google.com/config-connector/docs/concepts/installation-types>
- **B.** Incorrect. Enabling Workload Identity on the cluster is necessary but insufficient. You must also enable Workload Identity on all node pools where Config Connector pods could run. Without updating node pools, the pods will continue to fail authentication. Reference: <https://cloud.google.com/config-connector/docs/how-to/install-upgrade-uninstall>
- **C.** Correct. The Config Connector add-on requires Workload Identity Federation for GKE to authenticate with Google Cloud APIs. When enabling Workload Identity on an existing cluster, you must also update all node pools since Config Connector could run on any of them, and existing node pools are not automatically updated. Reference: <https://cloud.google.com/config-connector/docs/how-to/install-upgrade-uninstall>
- **D.** Incorrect. Manual installation on GKE clusters also requires Workload Identity Federation for GKE for authentication. The recommended practice is to use Workload Identity rather than service account keys for security reasons. Reference: <https://cloud.google.com/config-connector/docs/concepts/installation-types>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPCDOE%205d582763%5D%20You%20are%20deploying%20Config%20Connector%20on%20an%20existing%20GKE%20Standa&exam=PCDOE&question=5d582763>)

</details>

## <a id="q-1a75f9f3"></a>Question 6 · ID 1a75f9f3

*Domain: Building and implementing CI/CD pipelines, including continuous testing, for application, infrastructure, and machine learning workloads*

You are implementing Binary Authorization for a new production GKE environment. Before enforcing the policy, you want to test it to identify any legitimate images that would be blocked without impacting current deployments. What should you do?

- **A.** Configure Binary Authorization with enforcement enabled and add all currently deployed images to admissionWhitelistPatterns to prevent disruption while testing new images.
- **B.** Create a duplicate GKE cluster in a separate project with Binary Authorization enforcement enabled, and mirror production traffic to test the policy impact.
- **C.** Set the policy enforcementMode to DRYRUN\_AUDIT\_LOG\_ONLY, which allows non-conformant images to deploy while logging policy violations to Cloud Audit Logs for analysis.
- **D.** Enable continuous validation (CV) without enforcement to monitor running Pods for policy conformance and generate reports without affecting future deployments.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Incorrect. This approach requires manually maintaining an allowlist and does not identify which new deployments would be blocked. Dry run mode automatically logs all policy violations without blocking deployments. Reference: <https://cloud.google.com/binary-authorization/docs/enabling-dry-run>
- **B.** Incorrect. This approach is complex and expensive. Dry run mode allows you to test the policy directly in production without blocking deployments, providing a simpler and more accurate assessment of policy impact. Reference: <https://cloud.google.com/binary-authorization/docs/enabling-dry-run>
- **C.** Correct. Dry run mode is an enforcement mode in a policy that allows non-conformant images to be deployed, but writes details about the deployment to Cloud Audit Logs. This allows you to test a policy in your production environment before it goes into effect. Reference: <https://cloud.google.com/binary-authorization/docs/enabling-dry-run>
- **D.** Incorrect. Continuous validation monitors running Pods but does not test deploy-time policy evaluation. Dry run mode specifically tests deploy-time enforcement by allowing deployments while logging violations. Reference: <https://cloud.google.com/binary-authorization/docs/overview-cv>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPCDOE%201a75f9f3%5D%20You%20are%20implementing%20Binary%20Authorization%20for%20a%20new%20producti&exam=PCDOE&question=1a75f9f3>)

</details>

## <a id="q-4d2f8c45"></a>Question 7 · ID 4d2f8c45

*Domain: Applying site reliability engineering practices*

Your organization has a critical production service with a 99.9% availability SLO over a 30-day rolling compliance period. After a recent incident, your team has consumed 80% of the error budget with 20 days remaining in the window. The development team wants to deploy a new feature that historically has caused minor service disruptions during rollout. Following Google-recommended SRE practices, what should you do?

- **A.** Postpone the feature deployment until the error budget recovers or accept reduced velocity by implementing smaller, safer changes until the service returns to SLO compliance.
- **B.** Deploy the feature to production immediately and use Cloud Monitoring to closely watch metrics, rolling back only if errors exceed a threshold during the deployment.
- **C.** Create a new SLO with a lower availability target to accommodate the deployment, then restore the original SLO after the release stabilizes.
- **D.** Proceed with the feature deployment since 20% of the error budget still remains and features increase user happiness, which offsets reliability concerns.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct. When the error budget is close to depleted, taking risky actions like deploying new updates might result in violating the SLO. Google recommends using the error budget to help manage deployment decisions, slowing or stopping releases when the service is close to or in violation of its SLO. This aligns the incentives of development velocity with reliability goals. Reference: <https://cloud.google.com/stackdriver/docs/solutions/slo-monitoring>
- **B.** Incorrect. This reactive approach ignores the depleted error budget state and risks violating the SLO. SRE practices recommend proactive decision-making based on error budget status, not reactive responses after problems occur. Reference: <https://cloud.google.com/blog/products/devops-sre/good-housekeeping-error-budgetscre-life-lessons>
- **C.** Incorrect. Temporarily lowering SLOs to accommodate risky deployments defeats the purpose of SLOs and violates SRE principles. SLOs should represent the reliability threshold meaningful to users, not be adjusted for operational convenience. Reference: <https://cloud.google.com/service-mesh/docs/observability/design-slo>
- **D.** Incorrect. With only 20% error budget remaining and 20 days left in the compliance period, the margin for error is extremely thin. A deployment that historically causes disruptions would likely exhaust the remaining budget and violate the SLO. Reference: <https://cloud.google.com/stackdriver/docs/solutions/slo-monitoring>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPCDOE%204d2f8c45%5D%20Your%20organization%20has%20a%20critical%20production%20service%20with%20a%209&exam=PCDOE&question=4d2f8c45>)

</details>

## <a id="q-f99b5e36"></a>Question 8 · ID f99b5e36

*Domain: Implementing observability practices and troubleshooting issues*

Your organization wants to centralize security logs while preventing them from being stored in individual project \_Default buckets to reduce costs and maintain a single source of truth. You need the logs to only be accessible from the central security project. What should you do?

- **A.** Create an intercepting aggregated sink at the organization level with an inclusion filter for security logs, routing to a central project that reroutes logs to a central bucket.
- **B.** Add exclusion filters to the \_Default sink in each project to exclude security logs and create a separate aggregated sink to route them centrally.
- **C.** Create a non-intercepting aggregated sink at the organization level with an inclusion filter for security logs, routing to a central log bucket.
- **D.** Configure Default resource settings at the organization level to disable the \_Default sink for all projects, then create project-level sinks in each project.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct. An intercepting aggregated sink prevents matched log entries from being routed to sinks in child resources (except \_Required sinks). The destination must be a Google Cloud project where the sinks in that project reroute the logs to their final destination. This ensures logs are only stored centrally. Reference: <https://cloud.google.com/logging/docs/export/aggregated_sinks_overview>
- **B.** Incorrect. While technically possible, this approach requires modifying the \_Default sink in every project individually, which is not scalable or manageable across a large organization. An intercepting aggregated sink handles this centrally. Reference: <https://cloud.google.com/logging/docs/export/aggregated_sinks>
- **C.** Incorrect. A non-intercepting aggregated sink does not prevent logs from also being routed to the \_Default sinks in the child projects. The logs would be stored in both the central bucket and individual project buckets. Reference: <https://cloud.google.com/logging/docs/export/aggregated_sinks_overview>
- **D.** Incorrect. While disabling the \_Default sink through Default resource settings is possible, this affects all logs, not just security logs. It also requires managing individual sinks in each project, which is not scalable. Reference: <https://cloud.google.com/logging/docs/routing/overview>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPCDOE%20f99b5e36%5D%20Your%20organization%20wants%20to%20centralize%20security%20logs%20while%20pr&exam=PCDOE&question=f99b5e36>)

</details>

## <a id="q-435afb20"></a>Question 9 · ID 435afb20

*Domain: Building and implementing CI/CD pipelines, including continuous testing, for application, infrastructure, and machine learning workloads*

Your team is implementing Binary Authorization for a multi-environment GKE deployment. You have development, staging, and production clusters. You want to enforce strict attestation requirements for production but allow more flexibility for development clusters. You need to configure this using a single Binary Authorization policy. What should you do?

- **A.** Create separate Binary Authorization policies for each environment and apply them to the respective project containing each cluster.
- **B.** Configure the default rule with evaluationMode set to ALWAYS\_DENY and set globalPolicyEvaluationMode to ENABLE for all non-production clusters.
- **C.** Configure the default rule with evaluationMode set to REQUIRE\_ATTESTATION and add all development and staging cluster names to the admissionWhitelistPatterns.
- **D.** Configure the default rule with evaluationMode set to ALWAYS\_ALLOW, and add cluster-specific rules for production clusters with evaluationMode set to REQUIRE\_ATTESTATION and the required attestors.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Incorrect. Each Google Cloud project can have only one Binary Authorization policy. You cannot create multiple policies in a single project. The correct approach is to use cluster-specific rules within a single policy. Reference: <https://cloud.google.com/binary-authorization/docs/key-concepts>
- **B.** Incorrect. The globalPolicyEvaluationMode setting controls whether Google-maintained system images are exempted from the policy. It does not differentiate between production and non-production clusters. Cluster-specific rules are needed for this requirement. Reference: <https://cloud.google.com/binary-authorization/docs/key-concepts>
- **C.** Incorrect. The admissionWhitelistPatterns field is used to exempt specific container images from policy rules, not to exempt clusters. Cluster-specific rules should be used to define different policies for different clusters. Reference: <https://cloud.google.com/binary-authorization/docs/configuring-policy-cli>
- **D.** Correct. Binary Authorization supports cluster-specific rules that override the default rule. The clusterAdmissionRules allow you to specify different policies per cluster using the format CLUSTER\_LOCATION.CLUSTER\_NAME. Production clusters can require attestations while development clusters use the more permissive default rule. Reference: <https://cloud.google.com/binary-authorization/docs/policy-yaml-reference>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPCDOE%20435afb20%5D%20Your%20team%20is%20implementing%20Binary%20Authorization%20for%20a%20multi-e&exam=PCDOE&question=435afb20>)

</details>

## <a id="q-677217ae"></a>Question 10 · ID 677217ae

*Domain: Implementing observability practices and troubleshooting issues*

Your Cloud Run application uses OpenTelemetry for distributed tracing and exports traces to Cloud Trace. You want to ensure that when a parent service samples a trace, all downstream services also sample that trace to maintain trace completeness. You need to configure the sampling strategy. What should you do?

- **A.** Set the TRACE\_SAMPLING\_RATIO environment variable to 1.0 on all Cloud Run services to enable 100% sampling across all services.
- **B.** Configure OpenTelemetry to use the ParentBased sampler to ensure that the parent sampling decision stored in the sampled flag is respected by downstream components.
- **C.** Configure Cloud Run to automatically propagate the X-Cloud-Trace-Context header which forces all downstream services to sample the trace.
- **D.** Enable tail-based sampling in Cloud Trace to collect all spans after the trace is complete and make sampling decisions based on the full trace data.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Incorrect. There is no standard TRACE\_SAMPLING\_RATIO environment variable for Cloud Run. Additionally, setting 100% sampling everywhere ignores the parent's sampling decision and may result in excessive costs. Using the ParentBased sampler is the recommended approach. Reference: <https://cloud.google.com/trace/docs/trace-sampling>
- **B.** Correct. When using OpenTelemetry for instrumentation, you can use the ParentBased sampler to ensure that the parent sampled flag in the trace context is respected. This ensures that when a parent service decides to sample a trace, downstream services also sample their spans, maintaining trace completeness. Reference: <https://cloud.google.com/trace/docs/setup>
- **C.** Incorrect. While the X-Cloud-Trace-Context header can include sampling hints, services make their own sampling decisions. To ensure downstream components respect the parent sampling flag, you need to configure your instrumentation (such as OpenTelemetry with ParentBased sampler) appropriately. Reference: <https://cloud.google.com/trace/docs/trace-sampling>
- **D.** Incorrect. Cloud Trace does not support tail-based sampling directly. Sampling decisions must be made in the components that send data to Cloud Trace. If tail-based sampling is required, you must use an intermediary like the OpenTelemetry Collector with the Tail Sampling Processor. Reference: <https://cloud.google.com/trace/docs/trace-sampling>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPCDOE%20677217ae%5D%20Your%20Cloud%20Run%20application%20uses%20OpenTelemetry%20for%20distribute&exam=PCDOE&question=677217ae>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Google. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← GCP exams](../README.md) · [All exams](../../README.md)
