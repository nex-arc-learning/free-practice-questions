[← AWS exams](../README.md) · [All exams](../../README.md)

# AWS SAP-C03: Solutions Architect – Professional — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [20 more free questions and the full practice exam](<https://nex-arc-learning.com/aws/sap-c03>)

## <a id="q-92db934c"></a>Question 1 · ID 92db934c

*Domain: Resilience, Migration, and Business Continuity*

A company runs an order-routing service on an Amazon EC2 Auto Scaling group behind an Application Load Balancer that has ARC zonal shift integration enabled. The group spans three Availability Zones in one AWS Region and runs 30 instances, 10 in each zone, which is exactly the capacity needed at peak. A new instance needs about 25 minutes to bootstrap. During a game day, operators started a zonal shift away from one zone at peak, and the remaining 20 instances were overloaded until scale-out finished. Regulations keep the workload in this Region. The service must serve peak load as soon as a zonal shift starts. Which solution will meet these requirements?

- **A.** Turn on cross-zone load balancing so that load balancer nodes in the healthy zones keep sending requests to targets in all three zones.
- **B.** Start the zonal shift and raise the desired capacity to 45 instances at the same moment, so that Auto Scaling adds the missing capacity in the two healthy zones.
- **C.** Set a 50 percent DNS failover threshold on the target group, keep 30 instances, and let the load balancer remove an impaired zone from DNS.
- **D.** Raise the group's minimum and desired capacity to 45 instances, 15 per zone, so that any two zones can serve peak load before a zonal shift starts.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** When a zonal shift starts on an Application Load Balancer with cross-zone load balancing enabled, all traffic to targets in the impacted zone is blocked. Cross-zone routing adds no instances, so 20 instances still carry peak load. References: <https://docs.aws.amazon.com/r53recovery/latest/dg/arc-zonal-shift.resource-types.app-load-balancers.html> and <https://docs.aws.amazon.com/r53recovery/latest/dg/route53-arc-best-practices.zonal-shifts.html>
- **B.** A zonal shift removes the shifted zone's capacity as soon as traffic moves. New instances need about 25 minutes to bootstrap, so the remaining 20 instances stay overloaded for that time. ARC requires prescaling before the shift instead of scaling during the event. References: <https://docs.aws.amazon.com/r53recovery/latest/dg/arc-zonal-shift.html> and <https://docs.aws.amazon.com/r53recovery/latest/dg/route53-arc-best-practices.zonal-shifts.html>
- **C.** DNS failover routes clients only to healthy zones, but the load balancer documentation says that you must have enough capacity in the remaining zones to absorb the extra traffic. With 30 instances, two zones still hold only 20 instances at peak. References: <https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-target-groups.html> and <https://docs.aws.amazon.com/r53recovery/latest/dg/route53-arc-best-practices.zonal-shifts.html>
- **D.** ARC states that you must prescale your application and have enough capacity before you start a zonal shift, and its best practices recommend headroom to serve peak traffic when one of three replicas is offline. With 15 instances per zone, the two remaining zones hold 30 instances immediately. Zonal shift moves traffic between zones in the same Region, so it fits the residency rule. References: <https://docs.aws.amazon.com/r53recovery/latest/dg/arc-zonal-shift.html> and <https://docs.aws.amazon.com/r53recovery/latest/dg/route53-arc-best-practices.zonal-shifts.html> and <https://docs.aws.amazon.com/r53recovery/latest/dg/arc-zonal-shift.resource-types.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSAP-C03%2092db934c%5D%20A%20company%20runs%20an%20order-routing%20service%20on%20an%20Amazon%20EC2%20Aut&exam=SAP-C03&question=92db934c>)

</details>

## <a id="q-f4c35083"></a>Question 2 · ID f4c35083

*Domain: Architecture Design and Implementation Built for the Cloud*

A company runs an ecommerce application on Amazon RDS for MySQL with three read replicas behind an application-level read router. Right after a customer places an order, the application reads the order back to render a confirmation page, and some customers see a page that says their order does not exist. Catalog browsing generates most of the read traffic and must stay off the primary instance. The company wants to fix the confirmation problem without adding new database services. Which change will resolve the issue MOST effectively?

- **A.** Send the post-order confirmation read to the primary instance endpoint, and keep sending catalog browsing reads to the read replicas through the existing read router.
- **B.** Keep reading the confirmation from a read replica, retry on a different replica when the order is missing, and keep sending all catalog reads to the replicas.
- **C.** Add two more read replicas so that each replica serves less traffic, and keep reading the order confirmation from the least busy read replica through the existing router.
- **D.** Send every read, including catalog browsing and the post-order confirmation, to the primary instance endpoint, and keep the three read replicas only for disaster recovery.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** RDS copies updates to read replicas asynchronously, so a replica can briefly lack an order that was just committed. Reading the order back from the primary gives read-after-write consistency, while the stale-tolerant catalog reads stay on the replicas. References: <https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ReadRepl.html> and <https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ReadRepl.Monitoring.html>
- **B.** Every replica applies changes asynchronously and can lag behind the primary, as the ReplicaLag metric shows, so retrying on another replica can also return the stale result. Reference: <https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ReadRepl.Monitoring.html>
- **C.** More replicas spread the read load, but each new replica is still updated asynchronously, so a confirmation read on any replica can still miss a just-committed order. Reference: <https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ReadRepl.html>
- **D.** Read replicas can be promoted for disaster recovery, but this design moves all catalog browsing back onto the primary instance, which violates the requirement to keep that traffic off the primary. References: <https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ReadRepl.Promote.html> and <https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ReadRepl.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSAP-C03%20f4c35083%5D%20A%20company%20runs%20an%20ecommerce%20application%20on%20Amazon%20RDS%20for%20My&exam=SAP-C03&question=f4c35083>)

</details>

## <a id="q-ca418259"></a>Question 3 · ID ca418259

*Domain: Security, Compliance, and Governance*

A company runs an AI agent that proposes database schema changes. An AWS Step Functions Standard workflow sends each proposal to a review application through an Amazon SQS queue by using .waitForTaskToken, and the next state applies the change. When a reviewer rejects a proposal, the review application currently sends nothing, so the execution waits until the task times out. - A rejection must end the wait at once and must not apply the change. - The reviewer's comment must be included in a notice to the agent team. - Approvals must still apply the change. Which solution will meet these requirements with the LEAST operational overhead?

- **A.** Have the application call SendTaskFailure with a custom ChangeRejected error and the comment as cause, and add a Catch for ChangeRejected that routes to a notice state.
- **B.** Have the application call SendTaskFailure with a custom ChangeRejected error and the comment as the cause, and add a Retry for ChangeRejected with MaxAttempts set to 2 on the callback task.
- **C.** Have the application call SendTaskSuccess with the reviewer's comment as the task output, and add a Catch for States.TaskFailed on the callback task that routes to a notice state for the agent team.
- **D.** Have the application call SendTaskFailure with the error name States.ChangeRejected and the comment as the cause, and add a Catch for States.ChangeRejected that routes to a notice state.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** With the callback pattern, the external process calls SendTaskFailure to report that the task failed, and the call accepts an error name and a cause. A Catch field matches the custom error name and moves the execution to a fallback state, so the change state does not run, while approvals keep using SendTaskSuccess. References: <https://docs.aws.amazon.com/step-functions/latest/apireference/API_SendTaskFailure.html> and <https://docs.aws.amazon.com/step-functions/latest/dg/concepts-error-handling.html>
- **B.** A Retry runs the failed task again, so the rejected proposal goes back for review instead of reaching the agent team. Without a Catch, the error fails the execution when the retries are exhausted, and no notice with the comment is sent. References: <https://docs.aws.amazon.com/step-functions/latest/dg/concepts-error-handling.html> and <https://docs.aws.amazon.com/step-functions/latest/dg/connect-to-resource.html>
- **C.** SendTaskSuccess reports that the task succeeded, so no error is raised and the Catch never matches. The workflow moves on to the next state and applies the rejected change. References: <https://docs.aws.amazon.com/step-functions/latest/apireference/API_SendTaskSuccess.html> and <https://docs.aws.amazon.com/step-functions/latest/dg/concepts-error-handling.html>
- **D.** States can report errors with custom names, but custom error names cannot start with the States. prefix, which is reserved for predefined Step Functions errors. The custom error must use a name such as ChangeRejected. Reference: <https://docs.aws.amazon.com/step-functions/latest/dg/concepts-error-handling.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSAP-C03%20ca418259%5D%20A%20company%20runs%20an%20AI%20agent%20that%20proposes%20database%20schema%20cha&exam=SAP-C03&question=ca418259>)

</details>

## <a id="q-f977196b"></a>Question 4 · ID f977196b

*Domain: Architecture Design and Implementation Built for the Cloud*

A company uses a transit gateway to connect 40 spoke VPCs to a central inspection VPC. The inspection VPC hosts AWS Network Firewall endpoints in two Availability Zones, and the transit gateway route table for spoke attachments sends all inter-VPC traffic to the inspection VPC attachment. Spoke workloads run in both Availability Zones. Users report that some TCP connections between spoke VPCs in different Availability Zones hang after the first packets, while connections within one zone work. Firewall logs show stateful drops for packets that do not belong to a known flow. Which solution will resolve the issue with the LEAST operational overhead?

- **A.** Enable appliance mode on the transit gateway attachment for the inspection VPC, and keep the existing transit gateway route tables and VPC route tables unchanged.
- **B.** Enable route propagation from the spoke attachments to the inspection route table, and keep appliance mode disabled on the inspection VPC's attachment.
- **C.** Enable appliance mode on each spoke VPC's transit gateway attachment, and keep the inspection VPC attachment and the existing route tables unchanged.
- **D.** Create a separate transit gateway route table for each Availability Zone, associate each spoke attachment by zone, and point each table to the firewall endpoint in its own zone.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Appliance mode on the attachment of the VPC that hosts a stateful appliance makes the transit gateway use the same Availability Zone in that VPC for the lifetime of a flow between a source and destination. Without it, the two directions of an inter-zone flow can reach firewall endpoints in different zones, and each stateful endpoint sees only half of the flow and drops it. Asymmetric paths also reduce performance. References: <https://docs.aws.amazon.com/vpc/latest/tgw/tgw-vpc-attachments.html> and <https://docs.aws.amazon.com/vpc/latest/tgw/how-transit-gateways-work.html> and <https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/security-group-connection-tracking.html>
- **B.** Route propagation lets the transit gateway learn the spoke CIDRs, but by itself it does not pin a flow to one Availability Zone in the inspection VPC. Appliance mode on the inspection VPC attachment is the setting that keeps both directions of a flow on the same zone. References: <https://docs.aws.amazon.com/vpc/latest/tgw/tgw-vpc-attachments.html> and <https://docs.aws.amazon.com/network-firewall/latest/developerguide/route-tables.html>
- **C.** Appliance mode must be enabled on the VPC attachment in which the stateful appliance is located, which is the inspection VPC. Enabling it on the 40 spoke attachments does not keep both directions of a flow on one firewall zone and adds work. References: <https://docs.aws.amazon.com/vpc/latest/tgw/tgw-vpc-attachments.html> and <https://docs.aws.amazon.com/vpc/latest/tgw/how-transit-gateways-work.html>
- **D.** Each transit gateway attachment can be associated with only one route table, and a spoke VPC attachment covers all of its enabled Availability Zones, so spoke traffic cannot be split into per-zone route tables. Appliance mode on the inspection VPC attachment keeps both directions of each flow in one appliance zone. References: <https://docs.aws.amazon.com/vpc/latest/tgw/how-transit-gateways-work.html> and <https://docs.aws.amazon.com/vpc/latest/tgw/tgw-vpc-attachments.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSAP-C03%20f977196b%5D%20A%20company%20uses%20a%20transit%20gateway%20to%20connect%2040%20spoke%20VPCs%20to&exam=SAP-C03&question=f977196b>)

</details>

## <a id="q-8941b63e"></a>Question 5 · ID 8941b63e

*Domain: Architecture Design and Implementation Built for the Cloud*

A company sells access to a pricing data API that is implemented with AWS Lambda functions to about 40 partner organizations. Partner applications must authenticate with the company's existing Amazon Cognito user pool. Contracts define a monthly request quota and a request rate for each partner tier, and the product team must be able to identify each partner's consumption against its tier. Many partners request the same product prices repeatedly, and the company wants to reduce Lambda invocations for those repeated GET requests. Which solution will meet these requirements?

- **A.** Create a REST API with a Cognito user pool authorizer, give each partner an API key in a tiered usage plan with throttling and quotas, and enable stage caching for the GET methods.
- **B.** Create an HTTP API with a JWT authorizer for the Cognito user pool, configure route-level throttling for each partner tier, and enable response caching on the default stage.
- **C.** Create an HTTP API with a JWT authorizer for the Cognito user pool, create an API key for each partner, add the keys to tiered usage plans with quotas, and enable response caching on the stage.
- **D.** Create a REST API that requires an API key on every method as the only access control, add the keys to tiered usage plans with throttling and quotas, and enable stage caching for the GET methods.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** API keys and per-client usage plan throttling and quotas are REST API features, as is response caching. A usage plan uses API keys to identify clients and applies throttling and quota limits per key, while AWS recommends Cognito user pools, IAM, or Lambda authorizers rather than API keys for access control. Stage caching serves repeated GET responses from the cache instead of calling the endpoint. References: <https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-vs-rest.html> and <https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-api-usage-plans.html> and <https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-caching.html>
- **B.** An HTTP API supports JWT authorizers with Amazon Cognito, but the feature comparison lists API keys, per-client rate limiting, per-client usage throttling, and caching as REST API features that HTTP APIs do not provide. Per-partner quotas and cached GET responses therefore cannot be configured this way. References: <https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-vs-rest.html> and <https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-jwt-authorizer.html>
- **C.** Usage plans and API keys are documented for REST APIs, and the REST versus HTTP comparison marks API keys, per-client usage throttling, and caching as unavailable for HTTP APIs. The JWT authorizer is valid for an HTTP API, but the quota and caching requirements are not met. References: <https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-vs-rest.html> and <https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-api-usage-plans.html>
- **D.** AWS advises against using API keys for authentication or authorization, because a valid key for one API in a usage plan grants access to all APIs in that plan, and recommends an IAM role, a Lambda authorizer, or a Cognito user pool instead. This design also ignores the requirement to authenticate partners with the existing user pool. References: <https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-api-usage-plans.html> and <https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-caching.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSAP-C03%208941b63e%5D%20A%20company%20sells%20access%20to%20a%20pricing%20data%20API%20that%20is%20impleme&exam=SAP-C03&question=8941b63e>)

</details>

## <a id="q-40b20995"></a>Question 6 · ID 40b20995

*Domain: Operational Excellence and Automation*

A healthcare technology company is adding a generative AI feature that drafts patient discharge summaries. An AWS CodePipeline pipeline promotes new prompt templates and candidate Amazon Bedrock models to production. Before each promotion, the release board needs evidence that the summaries are clinically appropriate for the company's own case types. The solution must meet these requirements: - Licensed clinicians on staff must rate the suitability of each summary. - The prompts must reflect real discharge scenarios that the company maintains. - The current model and one challenger model must be compared side by side. Which solution will meet these requirements?

- **A.** Create an Amazon Bedrock automatic model evaluation job that uses a custom prompt dataset of representative discharge scenarios, and promote the model that has the higher summarization accuracy score.
- **B.** Create Amazon CloudWatch alarms on the AWS/Bedrock InvocationLatency and error metrics for both models, and promote the challenger when its latency stays below the current model's latency for one week.
- **C.** Create an Amazon Bedrock model evaluation job that uses human workers, store a custom prompt dataset of representative discharge scenarios in Amazon S3, and assign a work team of staff clinicians to rate both models.
- **D.** Create an Amazon Bedrock automatic model evaluation job for the text summarization task type that uses the built-in Gigaword dataset and reports accuracy, robustness, and toxicity scores for both the current model and the challenger model.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** An automatic job can use a custom prompt dataset, but the selected model performs inference and Amazon Bedrock computes the metrics for the chosen task type. Having clinicians rate suitability requires a human-based job with a work team. References: <https://docs.aws.amazon.com/bedrock/latest/userguide/model-evaluation-jobs-management-create.html> and <https://docs.aws.amazon.com/bedrock/latest/userguide/model-evaluation-type-human.html>
- **B.** InvocationLatency measures the time from when a request is sent to when the last token is received. It describes responsiveness of the deployed model, not whether a discharge summary is clinically appropriate, so it cannot serve as the acceptance test for answer quality. Reference: <https://docs.aws.amazon.com/bedrock/latest/userguide/monitoring-runtime-metrics.html>
- **C.** Human-based evaluation jobs rate or compare responses from up to two foundation models, use a custom prompt dataset stored in Amazon S3, and use a work team that can consist of the company's employees or subject-matter experts. This satisfies clinician judgment, representative prompts, and a two-model comparison. References: <https://docs.aws.amazon.com/bedrock/latest/userguide/model-evaluation-type-human.html> and <https://docs.aws.amazon.com/bedrock/latest/userguide/human-worker-evaluations.html>
- **D.** Automatic jobs compute metrics such as BERTScore-based accuracy, robustness, and toxicity, and the built-in Gigaword dataset consists of news article headlines. No clinician rates suitability, and the prompts do not reflect the company's discharge cases. References: <https://docs.aws.amazon.com/bedrock/latest/userguide/model-evaluation-tasks.html> and <https://docs.aws.amazon.com/bedrock/latest/userguide/model-evaluation-prompt-datasets.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSAP-C03%2040b20995%5D%20A%20healthcare%20technology%20company%20is%20adding%20a%20generative%20AI%20fe&exam=SAP-C03&question=40b20995>)

</details>

## <a id="q-cfe66bfe"></a>Question 7 · ID cfe66bfe

*Domain: Operational Excellence and Automation*

A company runs 60 Amazon ECS services across several workload accounts. Every service uses the rolling update controller with the deployment circuit breaker and rollback enabled. The central operations team must be notified within minutes whenever a service deployment fails, including deployments that stall because no earlier deployment is COMPLETED, so that an engineer can take manual action. The company wants an event-driven approach that does not poll the Amazon ECS API. Which solution will meet these requirements with the LEAST operational overhead?

- **A.** Create an Amazon EventBridge rule in each account that matches ECS Deployment State Change events with an eventName of SERVICE\_DEPLOYMENT\_IN\_PROGRESS and notifies the team.
- **B.** Create an Amazon EventBridge rule in each account that matches ECS Deployment State Change events with an eventName of SERVICE\_DEPLOYMENT\_FAILED and notifies the team.
- **C.** Schedule an AWS Lambda function every 5 minutes that describes the services in each account and alerts the team when a deployment shows a FAILED state.
- **D.** Configure Amazon SNS notification triggers on a CodeDeploy deployment group for each ECS service so that the team receives deployment failure notices.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** SERVICE\_DEPLOYMENT\_IN\_PROGRESS is sent for both initial deployments and rollback deployments. It does not identify a failed deployment, so the team would be alerted for every normal release. Reference: <https://docs.aws.amazon.com/AmazonECS/latest/developerguide/ecs_service_deployment_events.html>
- **B.** Amazon ECS sends a service deployment state change event to EventBridge when a deployment changes state, and AWS recommends a rule with an eventName of SERVICE\_DEPLOYMENT\_FAILED so that you can take manual action. The failed event is sent for services that have the deployment circuit breaker turned on. References: <https://docs.aws.amazon.com/AmazonECS/latest/developerguide/deployment-circuit-breaker.html> and <https://docs.aws.amazon.com/AmazonECS/latest/developerguide/ecs_service_deployment_events.html>
- **C.** A scheduled function polls the ECS API, which the company wants to avoid, and adds code to maintain in every account. Amazon ECS already publishes deployment state change events to EventBridge. Reference: <https://docs.aws.amazon.com/AmazonECS/latest/developerguide/ecs_service_deployment_events.html>
- **D.** SNS notification triggers are a CodeDeploy deployment group option. These services use the ECS rolling update controller, which the deployment circuit breaker requires, so CodeDeploy does not run their deployments. References: <https://docs.aws.amazon.com/codedeploy/latest/userguide/deployment-groups-create-blue-green.html> and <https://docs.aws.amazon.com/AmazonECS/latest/developerguide/deployment-circuit-breaker.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSAP-C03%20cfe66bfe%5D%20A%20company%20runs%2060%20Amazon%20ECS%20services%20across%20several%20workloa&exam=SAP-C03&question=cfe66bfe>)

</details>

## <a id="q-9fc3da9b"></a>Question 8 · ID 9fc3da9b

*Domain: Cost-Optimized Architecture Design*

A company runs an API on Amazon EKS across three Availability Zones and set trafficDistribution to PreferClose on its backend Service to cut inter-AZ charges. About 70% of the frontend traffic originates in one zone, so the backend pods in that zone are now overloaded. A single Horizontal Pod Autoscaler manages the backend Deployment, and Karpenter adds nodes in the other two zones when the HPA scales out. The company wants to keep the same-zone preference and avoid paying for idle capacity. Which solution will meet these requirements MOST cost-effectively?

- **A.** Split the backend into one Deployment per Availability Zone, each with its own HPA, and keep PreferClose on the Service so each zone scales for its own load.
- **B.** Increase the minimum replica count of the single HPA so that every zone always has enough backend pods to absorb the peak load from the busiest zone.
- **C.** Remove trafficDistribution from the backend Service so kube-proxy spreads requests evenly across all backend endpoints, and keep the single HPA.
- **D.** Set internalTrafficPolicy to Local on the backend Service, and run the backend as a DaemonSet so every node, including nodes in the busy zone, receives its own backend pod.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** With a same-zone preference, endpoints in a busy zone can become overloaded, and a single HPA scales pods across zones, so Karpenter provisions nodes in unaffected zones. Separate per-zone Deployments with their own HPAs scale independently, and topology spread constraints help keep the workload distributed. References: <https://docs.aws.amazon.com/eks/latest/best-practices/cost-opt-networking.html> and <https://kubernetes.io/docs/reference/networking/virtual-ips/> and <https://kubernetes.io/docs/concepts/scheduling-eviction/topology-spread-constraints/>
- **B.** Raising the minimum for one multi-zone HPA adds pods in all zones, so the two quieter zones run idle capacity. The extra pods in those zones do not relieve the busy zone's endpoints. References: <https://docs.aws.amazon.com/eks/latest/best-practices/cost-opt-networking.html> and <https://kubernetes.io/docs/concepts/scheduling-eviction/topology-spread-constraints/>
- **C.** Even distribution relieves the busy zone but reintroduces the inter-AZ data transfer that the company wanted to remove. The requirement is to keep the same-zone preference. References: <https://docs.aws.amazon.com/eks/latest/best-practices/cost-opt-networking.html> and <https://kubernetes.io/docs/reference/networking/virtual-ips/>
- **D.** A Local internal traffic policy uses only node-local endpoints and drops traffic when none exist, and a DaemonSet sizes the backend by node count instead of load. This creates node-level hotspots and does not scale with demand. References: <https://kubernetes.io/docs/concepts/services-networking/service-traffic-policy/> and <https://docs.aws.amazon.com/eks/latest/best-practices/cost-opt-networking.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSAP-C03%209fc3da9b%5D%20A%20company%20runs%20an%20API%20on%20Amazon%20EKS%20across%20three%20Availabilit&exam=SAP-C03&question=9fc3da9b>)

</details>

## <a id="q-aad4fd69"></a>Question 9 · ID aad4fd69

*Domain: Security, Compliance, and Governance*

A European insurance company uses AWS Organizations. For data residency, an SCP on the workloads OU denies every action when aws:RequestedRegion is not eu-west-1. The SCP's NotAction element exempts only cloudfront:\*, iam:\*, organizations:\*, route53:\*, and support:\*. A claims portal runs behind an internet-facing Application Load Balancer (ALB) in eu-west-1. Its HTTPS listener uses a DNS-validated public AWS Certificate Manager (ACM) certificate for portal.example.com, and the validation CNAME record remains in Route 53. The company is adding an Amazon CloudFront distribution with portal.example.com as an alternate domain name and an HTTPS Only origin protocol policy. A viewer certificate request in us-east-1 failed with an explicit deny. The SCP must keep blocking compute, storage, and database actions in all other Regions. Which solution will meet these requirements with the LEAST operational overhead?

- **A.** Add us-east-1 to the aws:RequestedRegion values in the SCP, request a DNS-validated public certificate for portal.example.com in us-east-1, and select it as the distribution's viewer certificate.
- **B.** Add acm:\* to the SCP's NotAction list, request a public certificate for portal.example.com in us-east-1 with DNS validation, and select it as the distribution's viewer certificate.
- **C.** Keep the SCP unchanged, buy a certificate for portal.example.com from a third-party CA, upload it to IAM with a /cloudfront/ path, and select it as the viewer certificate, renewing it by hand.
- **D.** Keep the SCP unchanged, request a second DNS-validated public ACM certificate for portal.example.com in eu-west-1, and select that certificate as the viewer certificate of the new distribution.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** The viewer certificate does belong in us-east-1, because CloudFront uses ACM certificates only from that Region. However, a Deny statement with an aws:RequestedRegion condition applies only to requests outside the listed Regions, so listing us-east-1 stops the SCP from blocking any action there, including compute, storage, and database actions. The AWS Control Tower Region deny control instead exempts specific services such as acm:\* in its NotAction element and keeps the Regional deny in force. References: <https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/cnames-and-https-requirements.html> and <https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_examples_aws_deny-requested-region.html> and <https://docs.aws.amazon.com/controltower/latest/controlreference/primary-region-deny-policy.html>
- **B.** To use an ACM certificate for HTTPS between viewers and CloudFront, the certificate must be requested or imported in us-east-1, while a load balancer origin can keep a certificate in any Region, so the existing eu-west-1 certificate continues to protect the HTTPS Only origin connection. A policy that uses the NotAction element with the Deny effect explicitly denies access to all of the actions not listed in the statement when aws:RequestedRegion is outside the specified Regions, which is why the ACM request in us-east-1 failed. The AWS Control Tower Region deny control lists acm:\* in its NotAction element, so exempting ACM actions is an established pattern that leaves the deny in force for compute, storage, and database actions in other Regions. Because the CNAME validation token works for any Region and the record remains in place, ACM can issue the us-east-1 certificate without repeating validation and renews it automatically while it is in use. References: <https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/cnames-and-https-requirements.html> and <https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_examples_aws_deny-requested-region.html> and <https://docs.aws.amazon.com/controltower/latest/controlreference/primary-region-deny-policy.html> and <https://docs.aws.amazon.com/acm/latest/userguide/dns-validation.html>
- **C.** IAM actions are exempt from this SCP, and CloudFront can use an IAM server certificate whose path begins with /cloudfront, so this design can work. However, IAM requires a certificate from an external provider, and AWS recommends IAM as a certificate manager only in Regions that ACM does not support. CloudFront recommends a public ACM certificate, and a DNS-validated ACM certificate renews automatically while it is in use and its CNAME record remains in place, so the purchase and manual renewal add recurring overhead. References: <https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_server-certs.html> and <https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/cnames-and-https-requirements.html> and <https://docs.aws.amazon.com/acm/latest/userguide/dns-validation.html>
- **D.** CloudFront can use an ACM certificate for viewer HTTPS only when the certificate is requested or imported in us-east-1, so an eu-west-1 certificate cannot be selected for the distribution. ACM certificates are Regional resources and cannot be copied between Regions. The existing validation CNAME record would let ACM issue another eu-west-1 certificate without repeating validation, but its Region still leaves it unusable for viewers. References: <https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/cnames-and-https-requirements.html> and <https://docs.aws.amazon.com/acm/latest/userguide/acm-overview.html> and <https://docs.aws.amazon.com/acm/latest/userguide/dns-validation.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSAP-C03%20aad4fd69%5D%20A%20European%20insurance%20company%20uses%20AWS%20Organizations.%20For%20dat&exam=SAP-C03&question=aad4fd69>)

</details>

## <a id="q-77271a56"></a>Question 10 · ID 77271a56

*Domain: Cost-Optimized Architecture Design*

A company's Region-deny SCP denies all actions when aws:RequestedRegion is not us-east-1 or us-west-2. An application team in us-east-1 moves to an Amazon Bedrock global cross-Region inference profile to reduce token costs. The team grants its role the three IAM statements that global routing requires. Requests now fail with an explicit deny from the SCP. The security team requires that all other services stay restricted to the two approved Regions. Which solution will meet these requirements with the LEAST change to the SCP?

- **A.** Add unspecified to the list of approved aws:RequestedRegion values in the Region-deny SCP.
- **B.** Add every commercial Region that global routing can use to the approved Region list in the SCP.
- **C.** Grant the role the foundation model ARN in each destination Region, and keep the SCP unchanged.
- **D.** Detach the Region-deny SCP, and enforce the two approved Regions with IAM permissions boundaries.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** For global cross-Region inference, Amazon Bedrock evaluates the Region-agnostic global foundation model, and aws:RequestedRegion is unspecified for that evaluation. A Region-deny SCP that lists only real Regions denies it. AWS documents adding unspecified to the approved values so that global routing works, while calls to other services still carry their real Region and stay limited to us-east-1 and us-west-2. References: <https://docs.aws.amazon.com/bedrock/latest/userguide/global-cross-region-inference.html> and <https://docs.aws.amazon.com/bedrock/latest/userguide/cross-region-inference.html> and <https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html>
- **B.** The global model evaluation carries unspecified, not a destination Region name, so adding Regions does not stop the deny. Opening every commercial Region in a deny-all SCP also lets every other service run in those Regions, which breaks the requirement. References: <https://docs.aws.amazon.com/bedrock/latest/userguide/global-cross-region-inference.html> and <https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html>
- **C.** An explicit deny in an SCP overrides allows in identity-based policies. The role already has the global statements, and the SCP still denies the unspecified evaluation, so more IAM grants cannot fix the failures. References: <https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html> and <https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html> and <https://docs.aws.amazon.com/bedrock/latest/userguide/global-cross-region-inference.html>
- **D.** Detaching the SCP removes the organization-wide Region control and replaces one policy change with boundaries on every role. That is a large change, and accounts lose the guardrail until every boundary is in place. References: <https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html> and <https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSAP-C03%2077271a56%5D%20A%20company's%20Region-deny%20SCP%20denies%20all%20actions%20when%20aws%3ARequ&exam=SAP-C03&question=77271a56>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Amazon Web Services. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← AWS exams](../README.md) · [All exams](../../README.md)
