[← GCP exams](../README.md) · [All exams](../../README.md)

# GCP PCDOE: Professional DevOps Engineer — Free Practice Questions

10 sample questions from our full practice exam, with answers and explanations. [20 more free questions and the full practice exam](<https://nex-arc-learning.com/gcp/pcdoe>)

## <a id="q-7f5926c4"></a>Question 1

*Domain: Establishing and bootstrapping foundational infrastructure and organizational governance*

Your private pool, HA VPN gateway, and Cloud Router are all in us-east1. The pool is peered with the VPC network that has the HA VPN tunnel to on-premises, and Cloud Router learns the on-premises 10.50.0.0/16 route through BGP. Builds time out when they connect to 10.50.4.20. The peering and the Cloud Router still use their default settings, and the on-premises firewall allows the pool's range. What should you do?

- **A.** Create static routes for 0.0.0.0/1 and 128.0.0.0/1 through the VPN tunnel, and export them to the private pool's peering.
- **B.** Enable --export-custom-routes on the servicenetworking-googleapis-com peering, and keep the Cloud Router's default advertisements.
- **C.** Add the pool's allocated range as a custom advertised route on the Cloud Router, and keep the peering's default route settings.
- **D.** Enable --export-custom-routes on the servicenetworking-googleapis-com peering, and add the pool's range as a Cloud Router custom advertised route.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Incorrect. HA VPN supports only dynamic (BGP) routing, so the proposed static routes cannot use this HA VPN tunnel as their next hop. The on-premises route that Cloud Router already learned should instead be exported over the servicenetworking-googleapis-com peering, and the pool's range still needs a custom advertisement to on-premises for the return path. References: <https://docs.cloud.google.com/network-connectivity/docs/vpn/concepts/choosing-networks-routing> and <https://docs.cloud.google.com/build/docs/private-pools/set-up-private-pool-to-use-in-vpc-network>
- **B.** Incorrect. Exporting custom routes gives the pool the forward route, but Cloud Router does not advertise the private pool's allocated range by default, so on-premises hosts have no return route to the build workers. Reference: <https://docs.cloud.google.com/build/docs/private-pools/set-up-private-pool-to-use-in-vpc-network>
- **C.** Incorrect. Advertising the pool range fixes only the return path. Without --export-custom-routes on the servicenetworking-googleapis-com peering, the pool does not receive the custom routes to on-premises destinations. Reference: <https://docs.cloud.google.com/build/docs/private-pools/set-up-private-pool-to-use-in-vpc-network>
- **D.** Correct. Traffic needs routes in both directions. Exporting custom routes on the servicenetworking-googleapis-com peering gives the pool the forward route to on-premises, and because Cloud Router does not advertise the pool's allocated range by default, you add it as a custom advertised route for the return path. Reference: <https://docs.cloud.google.com/build/docs/private-pools/set-up-private-pool-to-use-in-vpc-network>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPCDOE%207f5926c4%5D%20Your%20private%20pool%2C%20HA%20VPN%20gateway%2C%20and%20Cloud%20Router%20are%20all%20&exam=PCDOE&question=7f5926c4>)

</details>

## <a id="q-000ee70e"></a>Question 2

*Domain: Building, implementing, and maintaining CI/CD pipelines, including continuous testing, for application, infrastructure, and ML workloads*

Your GKE manifests reference images only by sha256 digest, which keeps rollouts reproducible. During incidents, on-call engineers cannot tell from a manifest which release version a Deployment runs. You need the version to be readable in the manifests while every Pod continues to pull exactly the pinned image. What should you do?

- **A.** Reference each image by its version tag only and set imagePullPolicy to IfNotPresent on every container.
- **B.** Reference each image by its version tag only and run a weekly job that compares those tags with the running digests.
- **C.** Reference each image as name:version@<!-- -->sha256:digest, combining the readable version tag with the pinned digest.
- **D.** Replace the digest with the latest tag and set imagePullPolicy to Always on every container in production.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Incorrect. IfNotPresent pulls the image only when a node does not already have it, so a node without a cached copy resolves the version tag at that moment. Because tags are mutable, those Pods can run a different image. References: <https://kubernetes.io/docs/concepts/containers/images/> and <https://docs.cloud.google.com/kubernetes-engine/docs/concepts/about-container-images>
- **B.** Incorrect. With tag references, Pods created after a tag moves can run a different image even when the Deployment is unchanged. A weekly comparison only detects that drift later; it does not keep Pods on the pinned image. Reference: <https://docs.cloud.google.com/kubernetes-engine/docs/concepts/about-container-images>
- **C.** Correct. Kubernetes accepts an image reference that has both a tag and a digest, and only the digest is used for pulling. Google notes that you can still add tags to images when you deploy by digest, so the version stays readable while the pinned image is unchanged. References: <https://kubernetes.io/docs/concepts/containers/images/> and <https://docs.cloud.google.com/kubernetes-engine/docs/concepts/about-container-images>
- **D.** Incorrect. Kubernetes advises avoiding the latest tag in production because it is harder to track which version runs and to roll back. Always also pulls whatever the tag points to at each container start. Reference: <https://kubernetes.io/docs/concepts/containers/images/>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPCDOE%20000ee70e%5D%20Your%20GKE%20manifests%20reference%20images%20only%20by%20sha256%20digest%2C%20w&exam=PCDOE&question=000ee70e>)

</details>

## <a id="q-0f79d3df"></a>Question 3

*Domain: Building, implementing, and maintaining CI/CD pipelines, including continuous testing, for application, infrastructure, and ML workloads*

Your team runs 40 public marketing sites on a global external Application Load Balancer. Each year, engineers buy certificates from a commercial CA and upload them to Certificate Manager as self-managed certificates, and two outages last year came from missed renewals. No regulation requires a particular CA. You must eliminate the renewal toil. What should you do?

- **A.** Replace the uploaded certificates with Google-managed certificates that use DNS authorization, served through the existing map.
- **B.** Create a certificate issuance config with a short lifetime and rotation window that references the existing self-managed certificates.
- **C.** Create log-based alerts on CLOSE\_TO\_EXPIRY certificate expiry logs and assign an on-call engineer to re-upload certificates.
- **D.** Move the certificates to Compute Engine self-managed SSL certificate resources attached directly to the target HTTPS proxy.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct. Certificate Manager automatically issues and renews Google-managed certificates, whereas self-managed certificates must be renewed manually, so moving the public sites to Google-managed certificates removes the renewal work. Reference: <https://docs.cloud.google.com/certificate-manager/docs/overview>
- **B.** Incorrect. A certificate issuance configuration references a CA Service pool to issue Google-managed certificates; it doesn't renew self-managed certificates that you uploaded. Reference: <https://docs.cloud.google.com/certificate-manager/docs/core-components>
- **C.** Incorrect. Expiry alerts warn you before a certificate expires, but self-managed certificates still have to be obtained and re-uploaded manually, so the renewal work remains. Reference: <https://docs.cloud.google.com/certificate-manager/docs/logs-metrics>
- **D.** Incorrect. Self-managed SSL certificates are certificates you obtain, provision, and renew yourself, so moving them to Compute Engine resources keeps the manual renewal work. Reference: <https://docs.cloud.google.com/load-balancing/docs/ssl-certificates/self-managed-certs>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPCDOE%200f79d3df%5D%20Your%20team%20runs%2040%20public%20marketing%20sites%20on%20a%20global%20externa&exam=PCDOE&question=0f79d3df>)

</details>

## <a id="q-1727813e"></a>Question 4

*Domain: Building, implementing, and maintaining CI/CD pipelines, including continuous testing, for application, infrastructure, and ML workloads*

Your default rule requires attestations, and your policy exempts us-central1-docker.pkg.dev/tools-prj/base/\* for shared base images. Images such as us-central1-docker.pkg.dev/tools-prj/base/python/runtime:3.12 are still rejected. You need every image anywhere below the base path to be exempt, but no image outside it. What should you do?

- **A.** Keep the base/\* namePattern and set globalPolicyEvaluationMode to ENABLE so that the nested images are trusted as well.
- **B.** Change the namePattern to us-central1-docker.pkg.dev/tools-prj/\*\* so that images in every repository of tools-prj match.
- **C.** Change the namePattern to us-central1-docker.pkg.dev/tools-prj/base/\*\* so that images in all nested paths below the base path also match.
- **D.** Change the namePattern to us-central1-docker.pkg.dev/tools-prj/base/\*/\* so that one more directory level below base matches.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Incorrect. globalPolicyEvaluationMode exempts only Google-maintained system images through the system policy; it does not change how your own patterns match. Reference: <https://docs.cloud.google.com/binary-authorization/docs/policy-yaml-reference>
- **B.** Incorrect. The slash after tools-prj anchors the match to that project, but placing \*\* at the project level exempts every repository path in tools-prj, so sibling repositories would be exempt along with the base path. Reference: <https://docs.cloud.google.com/binary-authorization/docs/policy-yaml-reference>
- **C.** Correct. The \* wildcard does not include nested directories below the wildcard, which is why base/python/runtime is rejected. The \*\* wildcard matches all paths that start with the same string, so base/\*\* covers every nested path below base without matching other paths. Reference: <https://docs.cloud.google.com/binary-authorization/docs/policy-yaml-reference>
- **D.** Incorrect. Wildcards are valid only at the end of a pattern, so a pattern with a wildcard in the middle is not valid. Reference: <https://docs.cloud.google.com/binary-authorization/docs/policy-yaml-reference>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPCDOE%201727813e%5D%20Your%20default%20rule%20requires%20attestations%2C%20and%20your%20policy%20exe&exam=PCDOE&question=1727813e>)

</details>

## <a id="q-68253e32"></a>Question 5

*Domain: Applying site reliability engineering practices*

Your team tracks a request-based availability SLO with a calendar-month compliance period. On day 12 the service dashboard showed 40% of the error budget remaining. A campaign then doubled traffic for three days with no new errors, and it now shows 55%. A colleague suspects a Cloud Monitoring defect. What should you do?

- **A.** Explain that Monitoring projects monthly traffic from the rate so far, so rising traffic raised the budget.
- **B.** Open a support case, because a calendar SLO's remaining error budget can only decrease until the next period begins.
- **C.** Explain that Monitoring lowered the SLO goal during the campaign to account for the much higher request volume.
- **D.** Explain that the early-month incident aged out of the compliance window, which returned that budget to the team.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** For a calendar request-based SLO, Monitoring cannot know the period's traffic in advance, so it extrapolates from the ratio of calls so far over elapsed time; when traffic rises, the remaining error budget can rise. Reference: <https://docs.cloud.google.com/stackdriver/docs/solutions/slo-monitoring>
- **B.** The remaining error budget does not only decrease: for calendar request-based SLOs with increasing traffic, and for rolling SLOs, it can rise. Reference: <https://docs.cloud.google.com/stackdriver/docs/solutions/slo-monitoring>
- **C.** The SLO goal is a fixed fraction of service that must be good, set in the ServiceLevelObjective; Monitoring does not change it based on traffic. Reference: <https://docs.cloud.google.com/monitoring/api/ref_v3/rest/v3/services.serviceLevelObjectives>
- **D.** Data ageing out of the window applies to rolling compliance periods. A calendar compliance period runs from a fixed calendar boundary and resets only at the next boundary. Reference: <https://docs.cloud.google.com/stackdriver/docs/solutions/slo-monitoring>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPCDOE%2068253e32%5D%20Your%20team%20tracks%20a%20request-based%20availability%20SLO%20with%20a%20cal&exam=PCDOE&question=68253e32>)

</details>

## <a id="q-d456b584"></a>Question 6

*Domain: Applying site reliability engineering practices*

Your managed instance group autoscales on CPU utilization with a 0.6 target. New VMs reach RUNNING quickly, but the application then spends about four minutes warming caches at nearly 100% CPU. After each scale-out, the autoscaler adds even more VMs than the load needs. The initialization period is 60 seconds. What should you do?

- **A.** Configure scale-in controls that limit how many VMs can be removed within a 30-minute trailing window.
- **B.** Raise the target CPU utilization to 0.9 so the warming VMs no longer push the average above target.
- **C.** Lengthen the stabilization period to 1,800 seconds so the autoscaler waits longer before acting on new VMs.
- **D.** Set the initialization period to about 240 seconds to match the application's measured startup time.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Incorrect. Scale-in controls limit how quickly the group can shrink from its peak size; they do not affect the scale-out decisions that are adding too many VMs. Reference: <https://docs.cloud.google.com/compute/docs/autoscaler>
- **B.** Incorrect. Google recommends against a target CPU utilization of 85% or higher when the application takes a long time to initialize on new VMs; the setting that keeps startup usage out of scale-out decisions is the initialization period. Reference: <https://docs.cloud.google.com/compute/docs/autoscaler/scaling-cpu>
- **C.** Incorrect. The stabilization period is used only for scale-in decisions; it does not stop startup utilization from driving extra scale-out. Reference: <https://docs.cloud.google.com/compute/docs/autoscaler>
- **D.** Correct. The initialization period should reflect how long the application takes to start, and for scale-out decisions the autoscaler ignores usage data from VMs that are still in that period. Extending it to the real startup time keeps cache-warming CPU out of scale-out decisions. References: <https://docs.cloud.google.com/compute/docs/autoscaler> and <https://docs.cloud.google.com/compute/docs/autoscaler/understanding-autoscaler-decisions>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPCDOE%20d456b584%5D%20Your%20managed%20instance%20group%20autoscales%20on%20CPU%20utilization%20wi&exam=PCDOE&question=d456b584>)

</details>

## <a id="q-4cdea2b3"></a>Question 7

*Domain: Applying site reliability engineering practices*

Your Cloud Run service returns HTTP 429 'no available instance' errors. Its instance count is flat at the service-level maximum instances setting of 50. The serving revision has no custom revision-level maximum, so it keeps the default maximum of 100. Your incident policy forbids creating a new revision until the investigation is complete. You need more capacity immediately. What should you do?

- **A.** Raise the revision-level maximum instances setting on the serving revision to 150 instances.
- **B.** Split traffic evenly between the serving revision and the previous one so that each scales separately.
- **C.** Raise the service-level maximum instances setting of the Cloud Run service from 50 to 80 instances right away.
- **D.** Raise the maximum concurrency per instance on the service so that each instance accepts more requests.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Incorrect. Revision-level settings take effect upon deployment of the revision, and the effective limit is the lesser of the revision-level and service-level maximums, so the service-level cap of 50 would still apply. Reference: <https://docs.cloud.google.com/run/docs/configuring/max-instances>
- **B.** Incorrect. With traffic splitting, the service-level maximum is divided across revisions in proportion to their traffic, so the split adds no instances while the service-level cap is reached. Reference: <https://docs.cloud.google.com/run/docs/configuring/max-instances>
- **C.** Correct. Service-level settings take effect immediately rather than upon deployment of a revision, and the effective limit is the lesser of the service-level and revision-level maximums, so a service-level cap of 80 under the revision default of 100 adds capacity without a new revision. Reference: <https://docs.cloud.google.com/run/docs/configuring/max-instances>
- **D.** Incorrect. Maximum concurrency is set on the revision template, and changing it there creates a new revision, which the incident policy forbids. Reference: <https://docs.cloud.google.com/run/docs/configuring/concurrency>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPCDOE%204cdea2b3%5D%20Your%20Cloud%20Run%20service%20returns%20HTTP%20429%20'no%20available%20instan&exam=PCDOE&question=4cdea2b3>)

</details>

## <a id="q-608c9ac9"></a>Question 8

*Domain: Implementing observability practices and troubleshooting issues*

Overnight, the managed instance group behind your batch service shrank from 12 VMs to 4. A teammate believes an engineer deleted the VMs, but you suspect autoscaling. The project has never changed its audit log or log routing settings. You need to confirm today which one happened, at no additional cost. What should you do?

- **A.** Enable Data Access audit logs for Compute Engine, and then query those logs for the VM removals.
- **B.** Query the project's Admin Activity and System Event audit logs for the overnight VM removals.
- **C.** Create a sink that routes audit logs to BigQuery, and then query the dataset for the VM removals.
- **D.** Query only the Admin Activity audit logs, since they record every configuration change to resources.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Incorrect. Data Access audit logs record reads of resource configuration or metadata and user-driven access to user-provided data, so they don't record an engineer deleting VMs or autoscaling removing them, regardless of any audit configuration the project inherits. Enabling them now also doesn't backfill last night's activity and can add log charges. Reference: <https://docs.cloud.google.com/logging/docs/audit>
- **B.** Correct. Admin Activity audit logs record user-driven API calls that modify resources, such as an engineer deleting VMs, while System Event audit logs record changes made by Google Cloud systems, for example VMs removed from a MIG by autoscaling. Both are always written and stored in the \_Required bucket, which Cloud Logging doesn't charge for. References: <https://docs.cloud.google.com/logging/docs/audit> and <https://cloud.google.com/products/observability/pricing>
- **C.** Incorrect. Log sinks can't retroactively route log entries received before the sink was created, so last night's entries would not reach BigQuery; the needed audit logs are already stored in the \_Required bucket. Reference: <https://docs.cloud.google.com/logging/docs/routing/overview>
- **D.** Incorrect. Admin Activity audit logs record user-driven actions. Automatic removals of VMs from a MIG by autoscaling are recorded as System Event audit logs, so this search could not confirm the autoscaling explanation. Reference: <https://docs.cloud.google.com/logging/docs/audit>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPCDOE%20608c9ac9%5D%20Overnight%2C%20the%20managed%20instance%20group%20behind%20your%20batch%20serv&exam=PCDOE&question=608c9ac9>)

</details>

## <a id="q-cfa25663"></a>Question 9

*Domain: Optimizing performance and cost*

A zonal managed instance group of eight report workers is neither autoscaled nor load balanced. A canary update is in progress: two instances use instance template workers-v9 and six use workers-v8. Active Assist shows a recommendation for the workers-v8 template to use a smaller machine type, and you want to apply it from the console. What should you do?

- **A.** Apply the recommendation now in Selective mode so that only newly created instances receive the cloned template.
- **B.** Roll back the canary until only workers-v8 is in use, confirm its recommendation is current, then apply it.
- **C.** Apply the recommendation now in Automatic mode with a low maximum unavailable value to limit worker disruption.
- **D.** Apply the recommendation to workers-v8 and workers-v9 together so both get the smaller machine type.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Incorrect. Selective mode only controls when instances pick up the new template, but the cloned template would still be a third template. A MIG can maintain at most two instance templates, so you cannot apply a recommendation while it maintains workers-v8 and workers-v9. Reference: <https://docs.cloud.google.com/compute/docs/instance-groups/apply-machine-type-recommendations-managed-instance-groups>
- **B.** Correct. When a MIG has two instance templates, Compute Engine provides a recommendation for each template, and applying one clones that template and rolls the clone out with the MIG updater. A MIG can maintain at most two templates, so you cannot apply a recommendation while it still maintains two others. Rolling back leaves workers-v8, the template this recommendation targets, as the only one. Recommendations are refreshed regularly from recent data, so confirm it is still listed before applying. Reference: <https://docs.cloud.google.com/compute/docs/instance-groups/apply-machine-type-recommendations-managed-instance-groups>
- **C.** Incorrect. Automatic mode with a conservative rollout controls how fast instances are replaced, but it does not remove the template limit: a MIG can maintain at most two instance templates, so the recommendation cannot be applied while two other templates are in use. Reference: <https://docs.cloud.google.com/compute/docs/instance-groups/apply-machine-type-recommendations-managed-instance-groups>
- **D.** Incorrect. MIG machine type recommendations can be applied for one instance template at a time, and not while the group still maintains two other templates, so both canary templates cannot be resized together. Reference: <https://docs.cloud.google.com/compute/docs/instance-groups/apply-machine-type-recommendations-managed-instance-groups>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPCDOE%20cfa25663%5D%20A%20zonal%20managed%20instance%20group%20of%20eight%20report%20workers%20is%20ne&exam=PCDOE&question=cfa25663>)

</details>

## <a id="q-67510f94"></a>Question 10

*Domain: Optimizing performance and cost*

Your ticket-triage service on Gemini 3.5 Flash sends about 1,500 tokens per request: a 1,200-token shared instruction block placed first, followed by the ticket text. Requests arrive seconds apart, yet the response metadata never reports any cached input tokens. You need to explain the missing caching discount to the finance team. What is the most likely cause?

- **A.** Implicit caching applies only to Provisioned Throughput traffic, so the pay-as-you-go requests never receive the discount.
- **B.** Implicit caching is off by default, so it must be enabled for the project before requests can hit it.
- **C.** The shared instruction block must be placed at the end of the prompt so that the ticket text forms the cached prefix.
- **D.** The prompts are smaller than the minimum number of tokens the model requires before content can be cached.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Implicit and explicit caching are supported with Provisioned Throughput, and caches work across traffic types, including pay-as-you-go. Reference: <https://docs.cloud.google.com/gemini/platform/models/capabilities/context-caching>
- **B.** All Google Cloud projects have implicit caching enabled by default, so the project does not need to turn it on. Reference: <https://docs.cloud.google.com/gemini/platform/models/capabilities/context-caching>
- **C.** Google recommends placing large and common content at the beginning of the prompt to increase implicit cache hits, which this service already does. Reference: <https://docs.cloud.google.com/gemini/platform/models/capabilities/context-caching>
- **D.** Context caching requires a minimum prompt size, for example 4,096 tokens for most Gemini 3 models and 6,144 for some, so a 1,500-token request receives no caching discount even with a well-ordered prefix. Reference: <https://docs.cloud.google.com/gemini/platform/models/capabilities/context-caching>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPCDOE%2067510f94%5D%20Your%20ticket-triage%20service%20on%20Gemini%203.5%20Flash%20sends%20about%201&exam=PCDOE&question=67510f94>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Google. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← GCP exams](../README.md) · [All exams](../../README.md)
