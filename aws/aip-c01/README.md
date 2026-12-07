[← AWS exams](../README.md) · [All exams](../../README.md)

# AWS AIP-C01: Generative AI Developer – Professional — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [20 more free questions and the full practice exam](<https://nex-arc-learning.com/aws/aip-c01>)

## <a id="q-f59fe0e1"></a>Question 1 · ID f59fe0e1

*Domain: Foundation Model Integration, Data Management, and Compliance*

A machine learning team is building an automated prompt evaluation pipeline using Amazon SageMaker Pipelines with FMEval to evaluate multiple foundation models before deployment. The team needs to automatically register a model to the SageMaker Model Registry only if the factual knowledge evaluation score exceeds a threshold of 0.7. If the evaluation score is below the threshold, the pipeline should fail with an error message. Which approach should the team use to implement this workflow?

- **A.** Use a SageMaker Pipelines Condition step to check the factual\_knowledge metric against the threshold. Configure the Condition step with 'Greater Than' as the test. Connect a Register Model step to the true branch and a Fail step to the false branch.
- **B.** Use Amazon CloudWatch alarms to monitor the factual\_knowledge metric. Configure the alarm to trigger an AWS Step Functions state machine that registers the model when the threshold is exceeded.
- **C.** Configure the FMEval evaluate method to raise an exception if the factual\_knowledge score is below the threshold. Wrap the evaluation in a try-except block in the Processing step to handle registration.
- **D.** Use an AWS Lambda function to call the FMEval API after evaluation completes. Configure the Lambda function to check the factual\_knowledge metric and call the SageMaker Model Registry API if the threshold is met.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct. SageMaker Pipelines supports Condition steps that can evaluate metrics and implement conditional logic. You can configure the Condition step to check if the factual\_knowledge evaluation score is greater than the threshold. If the condition evaluates to true, the pipeline proceeds to the Register Model step. If the condition evaluates to false, the pipeline executes the Fail step with an error message. This approach automates decision-making based on evaluation performance. Reference: <https://docs.aws.amazon.com/sagemaker/latest/dg/pipelines-overview.html>
- **B.** Incorrect. This approach adds unnecessary complexity by introducing external services for workflow orchestration. SageMaker Pipelines already provides native support for conditional execution with Condition steps, which can directly evaluate metrics and control the workflow without requiring CloudWatch alarms or Step Functions. Reference: <https://docs.aws.amazon.com/sagemaker/latest/dg/pipelines-overview.html>
- **C.** Incorrect. FMEval does not have built-in functionality to raise exceptions based on evaluation thresholds. The evaluate method returns EvalOutput objects containing scores, but the decision logic must be implemented separately. SageMaker Pipelines Condition steps are the appropriate mechanism for implementing threshold-based branching. Reference: <https://docs.aws.amazon.com/sagemaker/latest/dg/clarify-foundation-model-evaluate-auto-lib.html>
- **D.** Incorrect. While you could use Lambda functions for custom logic, this approach adds unnecessary complexity and operational overhead compared to using the native SageMaker Pipelines Condition step. SageMaker Pipelines provides built-in support for conditional execution based on evaluation metrics, which is the recommended approach for this use case. Reference: <https://docs.aws.amazon.com/sagemaker/latest/dg/build-and-manage-steps.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAIP-C01%20f59fe0e1%5D%20A%20machine%20learning%20team%20is%20building%20an%20automated%20prompt%20eval&exam=AIP-C01&question=f59fe0e1>)

</details>

## <a id="q-2d4cee90"></a>Question 2 · ID 2d4cee90

*Domain: Foundation Model Integration, Data Management, and Compliance*

A company is deploying a RAG application that uses Amazon Aurora PostgreSQL with the pgvector extension as a vector store. The application uses Amazon Bedrock Knowledge Bases and serves variable traffic throughout the day with occasional spikes during marketing campaigns. During peak periods, HNSW index builds for new embeddings must complete quickly to avoid affecting query performance. The company wants to minimize costs during off-peak hours while ensuring the database can scale rapidly when traffic increases. Which Aurora PostgreSQL configuration meets these requirements?

- **A.** Deploy Aurora Serverless v2 with minimum and maximum ACU both set to 32 to ensure consistent performance. Create multiple reader instances to handle traffic spikes.
- **B.** Deploy a provisioned Aurora PostgreSQL cluster with db.r6g.4xlarge instances. Configure Aurora Auto Scaling to add read replicas based on CPU utilization to handle traffic spikes.
- **C.** Deploy Aurora Serverless v2 with a minimum ACU of 0 to enable automatic pause during inactivity. Set the maximum ACU to 128 to handle peak workloads. Configure SecondsUntilAutoPause to 600 seconds.
- **D.** Deploy Aurora Serverless v2 with a minimum ACU of 4 and maximum ACU of 64. Set the scaling rate to accommodate rapid scale-up by ensuring the minimum capacity provides sufficient baseline memory for HNSW index operations.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Incorrect. Setting identical minimum and maximum ACU values disables the auto-scaling capability of Aurora Serverless v2. The capacity will remain fixed at 32 ACUs regardless of workload, which defeats the purpose of using serverless for variable workloads and does not optimize costs during off-peak hours. Reference: <https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2.setting-capacity.html>
- **B.** Incorrect. Provisioned instances cannot scale dynamically like Aurora Serverless v2. Aurora Auto Scaling adds or removes reader instances based on metrics but cannot scale individual instance capacity. For variable workloads with spikes, this approach results in overprovisioning during off-peak hours and slower response to sudden traffic increases compared to Aurora Serverless v2 fine-grained scaling. Reference: <https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2.how-it-works.html>
- **C.** Incorrect. While Aurora Serverless v2 supports scaling to 0 ACUs with automatic pause, this configuration introduces up to 15 seconds of resume latency when the first connection is requested. For a production RAG application that requires consistent response times, this cold-start delay is problematic. Additionally, scaling from 0 ACUs takes longer to reach high capacity because the scaling rate depends on current capacity. Reference: <https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2.setting-capacity.html>
- **D.** Correct. Aurora Serverless v2 scales faster when the current capacity is higher. Setting a minimum ACU of 4 provides 8 GiB of baseline memory, which supports efficient HNSW index operations while enabling faster scale-up during traffic spikes. The variable capacity range allows cost optimization during off-peak hours while accommodating peak demand. HNSW indexes are memory-intensive, and having adequate baseline capacity ensures index builds and queries perform consistently. Reference: <https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2.setting-capacity.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAIP-C01%202d4cee90%5D%20A%20company%20is%20deploying%20a%20RAG%20application%20that%20uses%20Amazon%20Au&exam=AIP-C01&question=2d4cee90>)

</details>

## <a id="q-b2111a1e"></a>Question 3 · ID b2111a1e

*Domain: Implementation and Integration*

A developer uses AWS CloudFormation to provision an Amazon Bedrock agent with one action group whose tool is backed by an AWS Lambda function. The agent and function deploy successfully, and the agent's trace shows it correctly decides to call the tool. However, the tool never executes, and the invocation fails with an access-denied error before the Lambda function runs. The same function works when invoked directly with a test event. The developer must allow the agent to invoke the function. Which action resolves the issue?

- **A.** Add a resource-based policy to the Lambda function that grants the Amazon Bedrock service principal permission to invoke the function for the agent.
- **B.** Update the agent's service role trust policy so that the Lambda service principal can assume the role before invoking the function.
- **C.** Grant the Lambda function's execution role permission to call the bedrock:InvokeAgent API so it can accept calls from the agent.
- **D.** Attach an identity-based IAM policy to the agent's service role that grants lambda:InvokeFunction on the target function, add bedrock:InvokeModel to the same role, and configure a VPC endpoint so the agent can reach the function privately within the account.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct. Amazon Bedrock invokes an action group's Lambda function on behalf of the agent, so the function needs a resource-based policy that allows the Bedrock service principal to invoke it. The console adds this automatically, but when provisioning with CloudFormation or the SDK the developer must add it explicitly, which resolves the access-denied error. Reference: <https://docs.aws.amazon.com/bedrock/latest/userguide/agents-action-add.html>
- **B.** Incorrect. The trust relationship runs in the wrong direction. Bedrock invokes the function; the Lambda service does not assume the agent's role. Editing the agent role's trust policy for the Lambda principal does not grant Bedrock permission to call the function. Reference: <https://docs.aws.amazon.com/bedrock/latest/userguide/agents-action-add.html>
- **C.** Incorrect. The function execution role governs what the function's own code can do after it runs, not whether Bedrock may invoke it. Granting InvokeAgent to the function is irrelevant to the agent-to-function authorization that is failing. Reference: <https://docs.aws.amazon.com/bedrock/latest/userguide/agents-action-add.html>
- **D.** Incorrect. The invocation is performed by the Bedrock service, which is authorized through the function's resource-based policy rather than the agent role's identity policy. Adding model permissions and a VPC endpoint addresses unrelated concerns and does not fix the access-denied error on the function call. Reference: <https://docs.aws.amazon.com/bedrock/latest/userguide/agents-action-add.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAIP-C01%20b2111a1e%5D%20A%20developer%20uses%20AWS%20CloudFormation%20to%20provision%20an%20Amazon%20B&exam=AIP-C01&question=b2111a1e>)

</details>

## <a id="q-4ee3f95e"></a>Question 4 · ID 4ee3f95e

*Domain: AI Safety, Security, and Governance*

A regulated lender runs a customer-facing assistant on Amazon Bedrock that uses Amazon Bedrock Guardrails with a denied-topics policy. Compliance policy requires that whenever the rate of guardrail interventions for denied topics rises abnormally, the application must automatically shift into a more restrictive configuration in near real time, without an engineer taking manual action and without standing up heavy custom infrastructure. The security team also wants the trigger to be event-driven rather than polled on a fixed schedule. Which solution implements this automated remediation workflow most effectively?

- **A.** Configure an Amazon EventBridge scheduled rule that runs every 15 minutes to invoke an AWS Lambda function that reads CloudWatch metrics and tightens the guardrail, relying on the fixed schedule rather than on threshold-based alarms.
- **B.** Enable Amazon Bedrock model invocation logging to Amazon S3 and schedule an hourly Amazon Athena query that counts interventions, then email the compliance team so they can manually tighten the guardrail configuration when counts rise.
- **C.** Publish the Amazon Bedrock Guardrails intervention metric to Amazon CloudWatch, create a CloudWatch alarm on that metric, and configure the alarm to notify an Amazon SNS topic that invokes an AWS Lambda function to apply the more restrictive configuration automatically.
- **D.** Capture every InvokeModel call with AWS CloudTrail data events, stream the events through Amazon Kinesis Data Firehose into Amazon OpenSearch Service, build an anomaly dashboard, and have an operator review the dashboard each shift to decide when to switch the assistant into a more restrictive mode.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Incorrect. A fixed 15-minute schedule introduces detection latency and is polling rather than event-driven. A spike could persist for many minutes before the next run reacts, which fails the near-real-time and event-driven requirements. Reference: <https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html>
- **B.** Incorrect. Model invocation logging to S3 with an hourly Athena query is a passive, delayed batch approach. It is neither near real time nor automated, because a human must act on the email before the configuration changes. Reference: <https://docs.aws.amazon.com/bedrock/latest/userguide/model-invocation-logging.html>
- **C.** Correct. Amazon Bedrock Guardrails emit CloudWatch metrics such as the number of invocations that intervened, broken down by policy type. A threshold or anomaly alarm on that metric can notify an SNS topic that invokes a Lambda function, which closes the loop with automated remediation in near real time and minimal custom infrastructure. Reference: <https://docs.aws.amazon.com/bedrock/latest/userguide/monitoring-guardrails-cw-metrics.html>
- **D.** Incorrect. CloudTrail records API activity metadata, not guardrail intervention decisions or content, so it cannot directly detect the intervention rate. The pipeline is also heavy and relies on manual operator review per shift, which is not automated remediation. Reference: <https://docs.aws.amazon.com/bedrock/latest/userguide/logging-using-cloudtrail.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAIP-C01%204ee3f95e%5D%20A%20regulated%20lender%20runs%20a%20customer-facing%20assistant%20on%20Amazo&exam=AIP-C01&question=4ee3f95e>)

</details>

## <a id="q-e26702c2"></a>Question 5 · ID e26702c2

*Domain: AI Safety, Security, and Governance*

A company runs a production Amazon Bedrock agent and already publishes a per-response confidence value to Amazon CloudWatch as a custom metric, derived from knowledge base retrieval scores. Operations wants to be automatically alerted when the proportion of low-confidence, uncertain responses suddenly rises, an early indicator of response drift or a degraded data source, without manually picking a fixed threshold that would generate false alarms as normal traffic patterns shift throughout the day. Which approach meets the requirement most efficiently?

- **A.** Apply CloudWatch anomaly detection to the confidence custom metric and configure an alarm that triggers when values fall outside the expected band, notifying operations through Amazon SNS.
- **B.** Create a static CloudWatch alarm on the confidence metric with a fixed threshold and a short evaluation period so that any single low-confidence response triggers a notification.
- **C.** Stream the confidence metric to an Amazon Managed Service for Prometheus workspace through an AWS Lambda exporter, build an Amazon Managed Grafana dashboard with a custom forecasting panel, and configure Grafana alerting rules that recompute a rolling baseline every hour to decide when uncertainty has risen abnormally.
- **D.** Enable Amazon Bedrock model invocation logging and schedule a daily Amazon CloudWatch Logs Insights query that counts low-confidence responses and emails the count to operations each morning.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct. CloudWatch anomaly detection builds a model of a metric's expected behavior and adapts to changing patterns, so an alarm based on the anomaly band flags abnormal drops in confidence without a hand-picked static threshold. Pairing it with SNS delivers automatic notifications, meeting the requirement efficiently. Reference: <https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Create_Anomaly_Detection_Alarm.html>
- **B.** Incorrect. A fixed threshold cannot adapt to normal shifts in traffic patterns and a short evaluation period firing on a single response produces frequent false alarms, which is exactly what the company wants to avoid. Reference: <https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html>
- **C.** Incorrect. Exporting to Prometheus and building custom forecasting and alerting in Grafana adds considerable infrastructure and maintenance for a capability CloudWatch anomaly detection already provides natively on the existing metric. Reference: <https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch_Anomaly_Detection.html>
- **D.** Incorrect. A once-daily batch query cannot provide the early, near-real-time alerting the company needs, and invocation logs do not contain the derived confidence metric. This delays detection of drift rather than surfacing it promptly. Reference: <https://docs.aws.amazon.com/bedrock/latest/userguide/model-invocation-logging.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAIP-C01%20e26702c2%5D%20A%20company%20runs%20a%20production%20Amazon%20Bedrock%20agent%20and%20already&exam=AIP-C01&question=e26702c2>)

</details>

## <a id="q-3ac00b8a"></a>Question 6 · ID 3ac00b8a

*Domain: Implementation and Integration*

A developer is building a Python service that calls the Amazon Bedrock Converse API through the AWS SDK. In testing, the service intermittently fails with throttling exceptions that are never retried, and it occasionally sends a Converse request with an incorrectly structured messages array that the API rejects. The developer wants assistance directly inside the IDE that recognizes these generative AI specific coding defects as the code is written, explains the likely cause, and proposes corrected code for both the SDK retry configuration and the malformed request shape. The developer wants to remediate the issues before deployment with the least effort. Which approach best meets these requirements?

- **A.** Use CloudWatch Logs Insights to query the application logs after deployment, identify the throttling and validation errors, and manually rewrite the SDK retry settings and request structure.
- **B.** Use Amazon Q Developer in the IDE to provide inline suggestions and inline chat that identify the retry misconfiguration and the malformed Converse request, and to propose corrected code.
- **C.** Build an AWS Step Functions test harness that replays synthetic Converse requests under load, captures throttling and validation failures in an Amazon DynamoDB table, and generates a report that engineers review to manually correct the SDK retry settings and message structure.
- **D.** Enable AWS X-Ray tracing to capture the failed Converse calls as faulted subsegments, then inspect the trace timeline to determine the corrected retry configuration and request structure.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Incorrect. Logs Insights analyzes logs after the code is deployed and running, which does not provide in-IDE remediation as the code is written. The developer would still have to diagnose and rewrite the code manually, increasing effort. Reference: <https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/AnalyzingLogData.html>
- **B.** Correct. Amazon Q Developer integrates with the IDE to generate inline suggestions and answer inline questions about code as it is written. It can recognize generative AI specific defects such as missing retry configuration and an incorrectly shaped Converse request, and propose corrected code before deployment. Reference: <https://docs.aws.amazon.com/amazonq/latest/qdeveloper-ug/inline-suggestions.html>
- **C.** Incorrect. Constructing a synthetic load harness with Step Functions and a DynamoDB failure store is a heavyweight effort that surfaces failures but still requires manual code correction. It does not deliver the low-effort, in-IDE recognition and remediation that the requirement calls for. Reference: <https://docs.aws.amazon.com/step-functions/latest/dg/concepts-states.html>
- **D.** Incorrect. X-Ray can show that calls faulted and where time was spent, but it does not analyze source code or propose corrected SDK configuration and request shapes. It does not provide the in-IDE coding assistance the developer needs. Reference: <https://docs.aws.amazon.com/xray/latest/devguide/xray-concepts.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAIP-C01%203ac00b8a%5D%20A%20developer%20is%20building%20a%20Python%20service%20that%20calls%20the%20Amaz&exam=AIP-C01&question=3ac00b8a>)

</details>

## <a id="q-ffa7c7f3"></a>Question 7 · ID ffa7c7f3

*Domain: Implementation and Integration*

A healthcare company is building an Amazon Bedrock Agent that helps patients schedule appointments. The agent uses an action group with an OpenAPI schema that defines multiple API operations including getAvailableSlots, bookAppointment, and cancelAppointment. All operations are handled by a single AWS Lambda function. During testing, the company notices that when the agent invokes getAvailableSlots, the Lambda function does not correctly identify which API operation was requested. How should the developer structure the Lambda function to properly handle multiple API operations from the same action group?

- **A.** Parse the apiPath and httpMethod fields from the input event to identify the requested API operation and route to the appropriate logic.
- **B.** Configure Amazon API Gateway in front of the Lambda function to route requests based on the API path.
- **C.** Create separate Lambda functions for each API operation and configure the action group to route to different functions.
- **D.** Use the operationId field from the OpenAPI schema to create distinct Lambda function aliases for each operation.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct. When an action group is defined with an OpenAPI schema, Amazon Bedrock sends the apiPath and httpMethod fields in the input event to the Lambda function. Since a Lambda function can only receive an input event and return a response for one API operation at a time, the developer should write the function to parse these fields and route to the appropriate business logic based on the API operation. Reference: <https://docs.aws.amazon.com/bedrock/latest/userguide/agents-lambda.html>
- **B.** Incorrect. Amazon Bedrock Agents invoke the Lambda function directly without using API Gateway as an intermediary. The Lambda function receives the apiPath and httpMethod in the input event and must implement routing logic internally to handle different API operations. Reference: <https://docs.aws.amazon.com/bedrock/latest/userguide/agents-lambda.html>
- **C.** Incorrect. An action group can contain up to 11 API operations, but you can only configure one Lambda function per action group. The Lambda function must handle all API operations defined in the action group's OpenAPI schema by examining the apiPath and httpMethod fields. Reference: <https://docs.aws.amazon.com/bedrock/latest/userguide/agents-lambda.html>
- **D.** Incorrect. Lambda function aliases are used for versioning and traffic shifting, not for routing different API operations. A single Lambda function handles all API operations in an action group, and the function must parse the apiPath and httpMethod from the input event to determine which operation to execute. Reference: <https://docs.aws.amazon.com/bedrock/latest/userguide/agents-lambda.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAIP-C01%20ffa7c7f3%5D%20A%20healthcare%20company%20is%20building%20an%20Amazon%20Bedrock%20Agent%20tha&exam=AIP-C01&question=ffa7c7f3>)

</details>

## <a id="q-5a6020c8"></a>Question 8 · ID 5a6020c8

*Domain: Foundation Model Integration, Data Management, and Compliance*

A company uses Amazon Bedrock Provisioned Throughput for its generative AI application. A GenAI developer creates a Provisioned Throughput using the CreateProvisionedModelThroughput API and needs to deploy the application as soon as the Provisioned Throughput is ready. The developer needs to programmatically verify when the Provisioned Throughput can be used for inference. Which approach should the developer use?

- **A.** Call ListProvisionedModelThroughputs with a status filter of Active to confirm the Provisioned Throughput is ready.
- **B.** Call DescribeModel with the provisioned model ARN to verify the provisioning state is complete.
- **C.** Call InvokeModel with the provisioned model ARN and catch ThrottlingException to determine if the model is ready.
- **D.** Call GetProvisionedModelThroughput and check that the status field returns InService before invoking the model.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Incorrect. The ListProvisionedModelThroughputs API accepts a statusEquals filter parameter, but the valid status values are Creating, InService, Updating, and Failed. There is no 'Active' status. To verify readiness, you should use GetProvisionedModelThroughput and check for InService status. Reference: <https://docs.aws.amazon.com/bedrock/latest/APIReference/API_ListProvisionedModelThroughputs.html>
- **B.** Incorrect. DescribeModel is not the correct API for checking Provisioned Throughput status. Provisioned Throughput has its own dedicated API operations. To check when a Provisioned Throughput is ready for use, you should use GetProvisionedModelThroughput and verify the status is InService. Reference: <https://docs.aws.amazon.com/bedrock/latest/userguide/prov-thru-manage.html>
- **C.** Incorrect. Attempting to invoke a model that is still in Creating status will result in errors, but using error handling as the primary mechanism to determine readiness is not a recommended pattern. The correct approach is to poll GetProvisionedModelThroughput and verify that the status is InService before attempting inference. This provides clear status information without unnecessary failed API calls. Reference: <https://docs.aws.amazon.com/bedrock/latest/userguide/prov-thru-purchase.html>
- **D.** Correct. After creating a Provisioned Throughput, you must wait for it to be ready before using it for inference. The GetProvisionedModelThroughput API returns the current status of the Provisioned Throughput. Valid status values include Creating, InService, Updating, and Failed. The status must be InService before you can use the provisioned model for inference. If creation fails, the status will be Failed and the response will contain a failureMessage explaining the issue. Reference: <https://docs.aws.amazon.com/bedrock/latest/APIReference/API_GetProvisionedModelThroughput.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAIP-C01%205a6020c8%5D%20A%20company%20uses%20Amazon%20Bedrock%20Provisioned%20Throughput%20for%20its&exam=AIP-C01&question=5a6020c8>)

</details>

## <a id="q-2f01cbb3"></a>Question 9 · ID 2f01cbb3

*Domain: Operational Efficiency and Optimization for GenAI Applications*

A SaaS company runs a customer support assistant on Amazon Bedrock. Production traffic is mixed: most queries are simple and a smaller model in the Anthropic Claude family answers them with acceptable quality, but a meaningful minority are complex and need a larger Claude model to preserve answer quality. The company wants to cut inference cost without degrading quality on hard queries. The team requires a single integration endpoint and wants to avoid building, training, and maintaining its own classification logic, routing rules, or a separate Lambda classifier. The SLA tolerates a small amount of added routing latency. Which approach meets these requirements in the MOST operationally efficient and cost-effective way?

- **A.** Configure Amazon Bedrock Intelligent Prompt Routing to route each request between the smaller and larger Claude models based on predicted response quality, and expose the router as a single endpoint.
- **B.** Build an AWS Lambda classifier that scores incoming query complexity by using a trained model, maintain a routing rules table in Amazon DynamoDB, expose the logic behind Amazon API Gateway, and forward each request to either the smaller or larger Claude model based on the computed score.
- **C.** Purchase Provisioned Throughput for the larger Claude model and route every query, simple and complex, to that model to guarantee consistent quality.
- **D.** Use on-demand pricing and always invoke the smaller Claude model, applying a longer, more detailed prompt template to compensate for the lower capability on complex queries.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct. Amazon Bedrock Intelligent Prompt Routing provides a single managed endpoint that dynamically routes each request to the most suitable model within the same family based on predicted response quality. This approach sends simple queries to the smaller, cheaper model and complex queries to the larger model without the company building or maintaining its own classifier or routing rules. Reference: <https://docs.aws.amazon.com/bedrock/latest/userguide/prompt-routing.html>
- **B.** Incorrect. This custom solution can route by complexity, but it requires the company to build, train, and continuously maintain its own classifier, rules table, and API layer. The scenario explicitly requires avoiding custom classification logic and minimizing operational burden, so this introduces unnecessary overhead. Reference: <https://docs.aws.amazon.com/bedrock/latest/userguide/prompt-routing.html>
- **C.** Incorrect. Sending all traffic to the larger model wastes spend on simple queries that the smaller model handles well, and committing Provisioned Throughput for steady predictable volume does not address the goal of reducing cost on simple queries. This degrades cost efficiency rather than improving it. Reference: <https://docs.aws.amazon.com/bedrock/latest/userguide/prov-throughput.html>
- **D.** Incorrect. Forcing the smaller model to handle complex queries, even with elaborate prompts, sacrifices answer quality on the hard minority of queries that genuinely need a larger model. This violates the requirement to preserve quality on complex queries. Reference: <https://docs.aws.amazon.com/bedrock/latest/userguide/prompt-routing.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAIP-C01%202f01cbb3%5D%20A%20SaaS%20company%20runs%20a%20customer%20support%20assistant%20on%20Amazon%20B&exam=AIP-C01&question=2f01cbb3>)

</details>

## <a id="q-8aac41b3"></a>Question 10 · ID 8aac41b3

*Domain: Testing, Validation, and Troubleshooting*

A GenAI application uses a Lambda function to invoke Amazon Bedrock models through a VPC endpoint. The function is configured with a 300-second timeout. During testing, some invocations fail with 'Task timed out after 300.00 seconds' errors while others complete successfully. CloudWatch Logs show that the function reaches the Bedrock API call but never receives a response. X-Ray traces show the AWS::Lambda::Function segment with a long duration, but no downstream service calls are visible. The VPC has a security group allowing outbound HTTPS traffic. What is the MOST likely cause of the timeout?

- **A.** The Amazon Bedrock model is experiencing throttling due to exceeding service quotas, causing the API call to hang indefinitely.
- **B.** The VPC endpoint for Amazon Bedrock is missing or the route table for the Lambda function's subnet does not have a route to the VPC endpoint.
- **C.** The Lambda function's IAM execution role is missing the bedrock:InvokeModel permission, causing the API call to fail silently.
- **D.** The X-Ray SDK is not properly configured in the Lambda function, preventing visibility into the Bedrock API call subsegments.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Incorrect. Bedrock throttling returns a ThrottlingException error with a 429 status code rather than hanging indefinitely. The symptoms show no response at all, which indicates a network connectivity issue. Throttling would be visible in X-Ray as a failed downstream call with an error response. Reference: <https://docs.aws.amazon.com/bedrock/latest/userguide/troubleshooting-api-error-codes.html>
- **B.** Correct. When a Lambda function in a VPC cannot reach the Bedrock service, the API call hangs until timeout. The symptoms describe network connectivity issues: the function reaches the API call code but receives no response. X-Ray shows no downstream service calls because the request never reaches Bedrock. VPC-connected Lambda functions require either a NAT gateway for internet access or VPC endpoints for AWS services. A missing VPC endpoint or incorrect route table configuration prevents the Lambda function from reaching Bedrock. Reference: <https://docs.aws.amazon.com/lambda/latest/dg/configuration-vpc.html>
- **C.** Incorrect. Missing IAM permissions result in an AccessDeniedException error that would be logged and visible in CloudWatch Logs. The symptom described is a hanging call with no response, not a permission error. IAM authorization failures happen after the network connection is established and return an error response immediately. Reference: <https://docs.aws.amazon.com/bedrock/latest/userguide/security-iam.html>
- **D.** Incorrect. While improper X-Ray SDK configuration could limit trace visibility, the root cause of the timeout is a network connectivity issue, not an observability gap. The function failing to receive any response from Bedrock indicates a fundamental connectivity problem. Additionally, Lambda automatically creates segments for function invocations without requiring the SDK. Reference: <https://docs.aws.amazon.com/lambda/latest/dg/services-xray.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAIP-C01%208aac41b3%5D%20A%20GenAI%20application%20uses%20a%20Lambda%20function%20to%20invoke%20Amazon%20&exam=AIP-C01&question=8aac41b3>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Amazon Web Services. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← AWS exams](../README.md) · [All exams](../../README.md)
