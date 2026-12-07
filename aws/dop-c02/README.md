[← AWS exams](../README.md) · [All exams](../../README.md)

# AWS DOP-C02: DevOps Engineer – Professional — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [20 more free questions and the full practice exam](<https://nex-arc-learning.com/aws/dop-c02>)

## <a id="q-47a27df1"></a>Question 1 · ID 47a27df1

*Domain: Incident and Event Response*

A company runs a microservices application on Amazon EKS. The operations team notices that some pods are repeatedly restarting, causing intermittent application failures. The team needs to identify which pods have the highest restart counts to prioritize troubleshooting. CloudWatch Container Insights is already enabled on the cluster. Which CloudWatch Logs Insights query should the DevOps engineer use to identify the pods with the most container restarts?

- **A.** Query the /aws/eks/ClusterName/cluster log group using: STATS sum(restartCount) as total\_restarts by podName \| SORT total\_restarts DESC
- **B.** Query the /aws/containerinsights/ClusterName/performance log group using: STATS avg(number\_of\_container\_restarts) as avg\_restarts by PodName \| SORT avg\_restarts DESC
- **C.** Query the /aws/containerinsights/ClusterName/performance log group using: fields pod\_cpu\_utilization, pod\_memory\_utilization \| filter Type='Pod' \| SORT @<!-- -->timestamp DESC
- **D.** Query the /aws/containerinsights/ClusterName/application log group using: STATS count(\*) as restarts by PodName \| filter @<!-- -->message like /Restart/ \| SORT restarts DESC

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Incorrect. The /aws/eks/ClusterName/cluster log group contains EKS control plane logs, not Container Insights performance metrics. Container restart metrics are stored in the /aws/containerinsights/ClusterName/performance log group. Reference: <https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Container-Insights-view-metrics.html>
- **B.** Correct. Container Insights stores performance log events in the /aws/containerinsights/ClusterName/performance log group. This query aggregates the number\_of\_container\_restarts field by PodName and sorts in descending order to identify pods with the highest restart counts. Reference: <https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Container-Insights-view-metrics.html>
- **C.** Incorrect. This query retrieves CPU and memory utilization metrics but does not query for container restart information. To identify pods with high restart counts, you must query the number\_of\_container\_restarts field specifically. Reference: <https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Container-Insights-view-metrics.html>
- **D.** Incorrect. The application log group contains application logs, not performance metrics. The number\_of\_container\_restarts metric is stored in the performance log group as embedded metric format data. The /application log group would require different query patterns. Reference: <https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Container-Insights-view-metrics.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDOP-C02%2047a27df1%5D%20A%20company%20runs%20a%20microservices%20application%20on%20Amazon%20EKS.%20Th&exam=DOP-C02&question=47a27df1>)

</details>

## <a id="q-1ded8a04"></a>Question 2 · ID 1ded8a04

*Domain: Monitoring and Logging*

A company needs to implement a log retention strategy for their CloudWatch Logs log groups across multiple AWS accounts. The security team requires that all application logs be retained for exactly 2 years (731 days) to meet compliance requirements. A DevOps engineer is implementing automation using AWS Lambda and Amazon EventBridge to enforce retention policies. The engineer wants to automatically set retention on newly created log groups. What should the engineer configure?

- **A.** Configure the CloudWatch agent on all EC2 instances with the retention\_in\_days parameter set to 731 in the agent configuration file for automatic retention enforcement.
- **B.** Create an EventBridge rule that matches the CreateLogGroup API call event from CloudWatch Logs. Configure a Lambda function as the target to call the PutRetentionPolicy API with retentionInDays set to 730.
- **C.** Use AWS Config with the cw-loggroup-retention-period-check managed rule and configure automatic remediation to delete log groups that don't have the correct retention setting.
- **D.** Create an EventBridge rule that matches the CreateLogGroup API call event from CloudWatch Logs. Configure a Lambda function as the target to call the PutRetentionPolicy API with retentionInDays set to 731.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Incorrect. While the CloudWatch agent supports configuring log group retention in its configuration file, this approach only works for log groups created by the agent itself. It does not affect log groups created by other services like Lambda, API Gateway, or other AWS services. For comprehensive retention enforcement across all log groups, EventBridge automation with Lambda is more effective. Reference: <https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/Working-with-log-groups-and-streams.html>
- **B.** Incorrect. The value 730 is not a valid retention period for CloudWatch Logs. Valid retention periods are specific values including 1, 3, 5, 7, 14, 30, 60, 90, 120, 150, 180, 365, 400, 545, 731, 1096, 1827, 2192, 2557, 2922, 3288, and 3653 days. The closest valid value to 2 years is 731 days. Using an invalid value would cause the API call to fail. Reference: <https://docs.aws.amazon.com/AmazonCloudWatchLogs/latest/APIReference/API_PutRetentionPolicy.html>
- **C.** Incorrect. While the AWS Config rule cw-loggroup-retention-period-check can detect non-compliant log groups, automatically deleting log groups is not an appropriate remediation action. Deleting log groups would result in data loss. The correct remediation should be to apply the retention policy using PutRetentionPolicy, not delete the log group. Additionally, EventBridge with Lambda provides proactive enforcement at creation time. Reference: <https://docs.aws.amazon.com/config/latest/developerguide/cw-loggroup-retention-period-check.html>
- **D.** Correct. You can automate retention policy configuration by creating an EventBridge rule that triggers on CloudWatch Logs CreateLogGroup events. The Lambda function can then call the PutRetentionPolicy API with the retention period of 731 days, which is one of the valid retention values. By default, CloudWatch Logs stores log data indefinitely, so automation is needed to enforce retention policies on new log groups. Valid retention values include 731 days (approximately 2 years). Reference: <https://docs.aws.amazon.com/AmazonCloudWatchLogs/latest/APIReference/API_PutRetentionPolicy.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDOP-C02%201ded8a04%5D%20A%20company%20needs%20to%20implement%20a%20log%20retention%20strategy%20for%20th&exam=DOP-C02&question=1ded8a04>)

</details>

## <a id="q-b4a4a13d"></a>Question 3 · ID b4a4a13d

*Domain: Resilient Cloud Solutions*

A DevOps engineer is configuring Route 53 health checks for a web application that displays dynamic content. The engineer wants to ensure that Route 53 not only verifies that the web server is responding but also confirms that the application is serving correct content and not displaying error messages. The health check should fail if the application returns an error page even with an HTTP 200 status code. Which health check configuration meets these requirements?

- **A.** Create a CloudWatch alarm that monitors the application's custom error metric. Create a Route 53 health check that monitors the CloudWatch alarm state. Configure the health check to consider the endpoint unhealthy when the alarm is in ALARM state.
- **B.** Create an HTTPS\_STR\_MATCH health check. Configure the health check to request a specific application page and specify a search string that appears in the response body only when the application is functioning correctly. Ensure the string appears within the first 5,120 bytes of the response body.
- **C.** Create a calculated health check that combines an HTTP health check and a TCP health check. Configure the calculated health check to report healthy only when both child health checks pass. This provides comprehensive validation of both network connectivity and HTTP response.
- **D.** Create an HTTP health check with a custom request interval of 10 seconds and a failure threshold of 1. Configure the health check to request the application page and verify that the HTTP status code is 200. This ensures rapid detection of any issues.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Incorrect. While CloudWatch-based health checks are useful for monitoring custom application metrics, they add complexity and introduce latency in detection compared to string matching health checks. The direct string matching approach is simpler and more appropriate when you need to verify that specific content appears in the HTTP response. CloudWatch-based checks are better suited for metrics that cannot be derived from HTTP responses. Reference: <https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/dns-failover-determining-health-of-endpoints.html>
- **B.** Correct. String matching health checks (HTTP\_STR\_MATCH or HTTPS\_STR\_MATCH) submit an HTTP/HTTPS request and search the first 5,120 bytes of the response body for a specified string. The endpoint is considered healthy only if the string is found. This allows verification that the application is serving expected content rather than just returning a 200 status code. This is useful for detecting scenarios where an application returns an error page with a 200 status code. Reference: <https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/health-checks-creating-values.html>
- **C.** Incorrect. Combining HTTP and TCP health checks does not address the requirement to verify response body content. Both checks would pass as long as the server responds with a valid HTTP status code and accepts TCP connections. Neither check type examines the actual content being served by the application. Reference: <https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/health-checks-types.html>
- **D.** Incorrect. A standard HTTP health check only verifies that the endpoint returns an HTTP status code between 200 and 399. It does not examine the response body content. If the application returns an error page with a 200 status code, the health check would still consider the endpoint healthy. String matching is required to verify response content. Reference: <https://docs.aws.amazon.com/Route53/latest/APIReference/API_HealthCheckConfig.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDOP-C02%20b4a4a13d%5D%20A%20DevOps%20engineer%20is%20configuring%20Route%2053%20health%20checks%20for%20&exam=DOP-C02&question=b4a4a13d>)

</details>

## <a id="q-747a2807"></a>Question 4 · ID 747a2807

*Domain: Security and Compliance*

A company uses AWS Security Hub with cross-Region aggregation enabled. The aggregation Region is us-east-1, and the linked Regions are us-west-2 and eu-west-1. A DevOps engineer needs to implement an automated response workflow that sends security group-related findings to a SIEM solution and triggers remediation actions. The solution must process findings from all Regions efficiently. Which approach should the DevOps engineer implement?

- **A.** Create a Security Hub automation rule in us-east-1 that matches security group-related findings and updates the workflow status to NOTIFIED. Configure Amazon EventBridge to forward all findings to the SIEM using an API destination, then create a separate scheduled Lambda function to poll Security Hub for unresolved findings and perform remediation.
- **B.** Create an Amazon EventBridge rule in us-east-1 that matches 'Security Hub Findings - Imported' events with filters for security group-related control IDs. Configure the rule to invoke an AWS Lambda function that sends findings to the SIEM and performs cross-Region remediation by making AWS SDK calls to the Region specified in the finding's Resources field.
- **C.** Create Amazon EventBridge rules in us-east-1, us-west-2, and eu-west-1 that each match security group-related Security Hub findings. Configure each rule to invoke a local Lambda function that sends findings to the SIEM and performs remediation within that Region.
- **D.** Create an Amazon EventBridge rule in us-east-1 that matches all Security Hub findings. Configure the rule to send events to an Amazon Kinesis Data Firehose delivery stream that filters for security group findings and delivers to Amazon S3. Use S3 event notifications to trigger a Lambda function for SIEM integration and remediation.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Incorrect. This approach is overly complex and introduces latency. Security Hub automation rules update finding fields but cannot directly forward findings to external systems. EventBridge rules with Lambda targets provide real-time processing. Polling with scheduled functions is less efficient than event-driven processing. Reference: <https://docs.aws.amazon.com/securityhub/latest/userguide/automation-rules.html>
- **B.** Correct. With cross-Region aggregation enabled, the aggregation Region (us-east-1) receives all findings from linked Regions through the EventBridge event feed. Creating a single EventBridge rule in the aggregation Region can process findings from all Regions. The Lambda function must extract the Region from the finding and make cross-Region SDK calls for remediation. Reference: <https://docs.aws.amazon.com/securityhub/latest/userguide/finding-aggregation.html>
- **C.** Incorrect. While this approach would work, it introduces unnecessary complexity and operational overhead. With cross-Region aggregation enabled, the EventBridge event feed in the aggregation Region includes findings from all linked Regions. A single EventBridge rule in the aggregation Region is more efficient. Reference: <https://docs.aws.amazon.com/securityhub/latest/userguide/finding-aggregation.html>
- **D.** Incorrect. This approach adds unnecessary complexity with Kinesis Data Firehose and S3 as intermediaries. Filtering should occur at the EventBridge rule level, not in Kinesis Data Firehose. Direct EventBridge to Lambda integration provides lower latency and simpler architecture for real-time remediation. Reference: <https://docs.aws.amazon.com/securityhub/latest/userguide/securityhub-cwe-all-findings.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDOP-C02%20747a2807%5D%20A%20company%20uses%20AWS%20Security%20Hub%20with%20cross-Region%20aggregatio&exam=DOP-C02&question=747a2807>)

</details>

## <a id="q-3baec163"></a>Question 5 · ID 3baec163

*Domain: SDLC Automation*

A company has a centralized development AWS account where container images are built and pushed to Amazon ECR. The images need to be replicated to production accounts in multiple AWS Regions for deployment. The DevOps team wants to configure cross-account replication so that only images with the 'release-' prefix in the repository name are replicated to the production accounts. What configuration is required to implement this solution?

- **A.** In each production account, configure a replication rule to pull images from the development account with the 'release-' prefix filter. Grant the production accounts read access to the development account ECR repositories through repository policies.
- **B.** In the development account, configure a replication rule with the production account IDs and target Regions as destinations. Add a repository filter with 'release-' prefix and filterType 'PREFIX\_MATCH'. In each production account, create a registry permissions policy granting ecr:ReplicateImage and ecr:CreateRepository permissions to the development account.
- **C.** In the development account, configure a replication rule with the production account IDs and target Regions as destinations. Add a repository filter with 'release-' prefix and filterType 'PREFIX\_MATCH'. Create IAM roles in the development account with cross-account assume role permissions to the production accounts.
- **D.** In the development account, configure a replication rule with the production account IDs and target Regions as destinations. Use Amazon EventBridge to trigger an AWS Lambda function that copies images with 'release-' prefix to production accounts using docker pull and push commands.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Incorrect. ECR replication is configured in the source account, not the destination accounts. Replication is a push model where the source registry pushes images to destination registries based on configured rules. The destination accounts do not configure rules to pull images - they only need to grant permission to receive replicated images. Reference: <https://docs.aws.amazon.com/AmazonECR/latest/userguide/registry-settings-configure.html>
- **B.** Correct. Cross-account replication requires configuration in both source and destination accounts. The source account (development) configures the replication rules with destinations and repository filters using PREFIX\_MATCH to replicate only repositories matching the 'release-' prefix. The destination accounts (production) must configure registry permissions policies granting the source account permission to replicate images and create repositories. Reference: <https://docs.aws.amazon.com/AmazonECR/latest/userguide/replication.html>
- **C.** Incorrect. Cross-account ECR replication does not use IAM roles with cross-account assume role permissions. Instead, the destination accounts must configure registry permissions policies that explicitly allow the source account to replicate images. Amazon ECR creates a service-linked IAM role for the replication process, but this is managed automatically. Reference: <https://docs.aws.amazon.com/AmazonECR/latest/userguide/registry-permissions-create-replication.html>
- **D.** Incorrect. This approach is unnecessarily complex and does not use the native ECR replication feature. ECR provides built-in replication with repository prefix filters that handle the cross-Region and cross-account image copying automatically. Using EventBridge and Lambda with Docker commands adds operational overhead and is not the recommended approach. Reference: <https://docs.aws.amazon.com/AmazonECR/latest/userguide/replication.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDOP-C02%203baec163%5D%20A%20company%20has%20a%20centralized%20development%20AWS%20account%20where%20co&exam=DOP-C02&question=3baec163>)

</details>

## <a id="q-1d868728"></a>Question 6 · ID 1d868728

*Domain: SDLC Automation*

A DevOps engineer manages a critical application on Amazon EKS that must maintain high availability during node upgrades and voluntary disruptions. The application runs as a Deployment with 6 replicas spread across multiple nodes. The engineer wants to ensure that at least 4 pods remain running during any voluntary disruption event, such as node draining during a managed node group upgrade. Which Kubernetes resource should the engineer configure to enforce this availability requirement?

- **A.** Configure the Deployment spec with replicas set to 6 and minReadySeconds set to 60 to ensure pods are stable before old pods are terminated.
- **B.** Set the Deployment strategy to RollingUpdate with maxUnavailable set to 2 to limit pods that can be unavailable during updates.
- **C.** Configure pod anti-affinity rules to spread pods across different nodes, ensuring that node failures affect only a subset of replicas.
- **D.** Create a PodDisruptionBudget with minAvailable set to 4 and a selector matching the application pods.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Incorrect. The minReadySeconds field specifies how long a newly created pod should be ready without crashing before it is considered available. This affects rolling update timing but does not control how many pods must remain available during voluntary disruptions like node drains. minReadySeconds does not prevent pod evictions during node maintenance. Reference: <https://kubernetes.io/docs/concepts/workloads/controllers/deployment/>
- **B.** Incorrect. The maxUnavailable setting in the Deployment strategy only controls the rolling update behavior initiated by changes to the Deployment spec (like image updates). It does not control pod availability during voluntary disruptions such as node draining. Node drain operations are not governed by Deployment rolling update settings; they are controlled by PodDisruptionBudgets. Reference: <https://kubernetes.io/docs/concepts/workloads/controllers/deployment/>
- **C.** Incorrect. While pod anti-affinity rules help spread pods across nodes for resilience against node failures, they do not prevent or control pod evictions during voluntary disruptions. Anti-affinity affects pod scheduling decisions but does not enforce minimum availability requirements during node drain operations. A PodDisruptionBudget is required to control the pace of voluntary evictions. Reference: <https://kubernetes.io/docs/tasks/run-application/configure-pdb/>
- **D.** Correct. A PodDisruptionBudget (PDB) limits the number of pods that can be simultaneously unavailable during voluntary disruptions such as node drains, cluster upgrades, or autoscaling operations. By setting minAvailable to 4 with a selector matching the application pods, the PDB ensures that Kubernetes will not allow voluntary disruptions that would reduce the available pods below 4. During EKS managed node group upgrades, nodes are drained while respecting PodDisruptionBudgets, ensuring application availability. Reference: <https://kubernetes.io/docs/tasks/run-application/configure-pdb/>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDOP-C02%201d868728%5D%20A%20DevOps%20engineer%20manages%20a%20critical%20application%20on%20Amazon%20E&exam=DOP-C02&question=1d868728>)

</details>

## <a id="q-eb777222"></a>Question 7 · ID eb777222

*Domain: Resilient Cloud Solutions*

A company runs a mission-critical application with an Amazon RDS for MySQL Multi-AZ DB instance deployment in us-east-1. The company needs to implement a cross-region disaster recovery strategy to meet an RTO of 30 minutes and an RPO of 15 minutes. The DR strategy must minimize data loss during a regional outage and allow the operations team to manually initiate failover when needed. The solution must also minimize ongoing infrastructure costs. Which solution meets these requirements?

- **A.** Create an RDS Multi-AZ DB instance in us-west-2 with continuous replication from the primary using AWS Database Migration Service (DMS). Configure DMS for ongoing change data capture. During a disaster, stop DMS and promote the secondary instance.
- **B.** Configure AWS Backup with cross-region copy to us-west-2. Set up hourly backup schedules. During a disaster, restore the latest backup to a new RDS instance in us-west-2. Enable Multi-AZ after the instance is available.
- **C.** Create a cross-region read replica of the RDS instance in us-west-2. Monitor the ReplicaLag CloudWatch metric with an alarm. During a disaster, manually promote the read replica to a standalone DB instance. After promotion, enable Multi-AZ on the new primary instance.
- **D.** Migrate the database to Amazon Aurora MySQL with an Aurora Global Database spanning us-east-1 and us-west-2. During a disaster, use the managed failover operation to promote the secondary cluster to primary.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Incorrect. This approach adds complexity and cost by requiring DMS infrastructure in addition to the target RDS instance. DMS continuous replication introduces operational overhead and potential latency. A native cross-region read replica provides similar RPO with simpler management and lower cost. Reference: <https://docs.aws.amazon.com/dms/latest/userguide/Welcome.html>
- **B.** Incorrect. Hourly backups would result in up to one hour of potential data loss, exceeding the 15-minute RPO requirement. Additionally, restoring from backup takes longer than promoting a read replica, which could impact the 30-minute RTO depending on database size. Reference: <https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_WorkingWithAutomatedBackups.html>
- **C.** Correct. Cross-region read replicas use asynchronous replication with typical lag measured in seconds to minutes, meeting the 15-minute RPO requirement. Manual promotion allows controlled failover, meeting the manual initiation requirement. The RTO of 30 minutes is achievable since promotion typically takes a few minutes. After promotion, enabling Multi-AZ provides high availability in the new region. This approach is cost-effective as you only pay for the replica instance. Reference: <https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ReadRepl.XRgn.html>
- **D.** Incorrect. While Aurora Global Database provides excellent RPO (typically 1 second) and RTO (less than 1 minute), it requires migration from RDS for MySQL and incurs higher ongoing costs for the global database infrastructure. The scenario specifically mentions minimizing ongoing infrastructure costs. Reference: <https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-global-database.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDOP-C02%20eb777222%5D%20A%20company%20runs%20a%20mission-critical%20application%20with%20an%20Amazon&exam=DOP-C02&question=eb777222>)

</details>

## <a id="q-44bbb9a3"></a>Question 8 · ID 44bbb9a3

*Domain: Configuration Management and IaC*

A company uses AWS Control Tower to manage multiple AWS accounts in AWS Organizations. The DevOps team needs to automate account onboarding workflows that trigger when new accounts are created. The workflow must configure IAM roles, VPC networking, and security baselines in each new account. The solution must automatically start the onboarding workflow when Control Tower completes account provisioning. Which solution meets these requirements?

- **A.** Create an Amazon EventBridge rule that matches the AWS Control Tower CreateManagedAccount lifecycle event with a Succeeded status. Configure the rule to target an AWS Step Functions state machine that orchestrates the account configuration tasks using Lambda functions.
- **B.** Create an AWS CloudTrail log trail with an Amazon EventBridge rule that matches the organizations:CreateAccount API call. Configure the rule to target an AWS Lambda function that calls a Step Functions state machine using the StartExecution API.
- **C.** Create an Amazon S3 bucket trigger that monitors for new account configuration files. Configure the S3 event to invoke an AWS Lambda function that starts a Step Functions state machine using the StartExecution API for account onboarding.
- **D.** Create an AWS Config rule that evaluates when new accounts are added to the organization. Configure an automatic remediation action to invoke an AWS Lambda function that starts a Step Functions state machine for account configuration.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct. AWS Control Tower lifecycle events, including CreateManagedAccount, are delivered to EventBridge when Control Tower actions complete. Creating an EventBridge rule that matches the lifecycle event with a Succeeded status and targets a Step Functions state machine provides an automated, event-driven workflow that triggers only after the account is successfully created. Step Functions orchestrates the configuration tasks using Lambda functions. Reference: <https://docs.aws.amazon.com/controltower/latest/userguide/lifecycle-events.html>
- **B.** Incorrect. While CloudTrail can capture the organizations:CreateAccount API call, this event is asynchronous and fires when the API is called, not when account creation is complete. Control Tower's Account Factory takes up to 25 minutes to fully provision an account. Using the CreateManagedAccount lifecycle event ensures the workflow triggers only after provisioning is complete. Reference: <https://docs.aws.amazon.com/controltower/latest/userguide/lifecycle-events.html>
- **C.** Incorrect. This approach requires a manual step to upload configuration files to S3 and does not automatically detect when Control Tower creates new accounts. The CreateManagedAccount lifecycle event from Control Tower provides native integration with EventBridge for automatic detection of completed account provisioning. Reference: <https://docs.aws.amazon.com/controltower/latest/userguide/lifecycle-events.html>
- **D.** Incorrect. AWS Config rules evaluate resource compliance but are not designed to detect new account creation events in real-time. Control Tower lifecycle events delivered to EventBridge provide immediate notification when account provisioning completes successfully, making them the appropriate trigger for onboarding workflows. Reference: <https://docs.aws.amazon.com/controltower/latest/userguide/lifecycle-events.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDOP-C02%2044bbb9a3%5D%20A%20company%20uses%20AWS%20Control%20Tower%20to%20manage%20multiple%20AWS%20acco&exam=DOP-C02&question=44bbb9a3>)

</details>

## <a id="q-959b61d7"></a>Question 9 · ID 959b61d7

*Domain: Configuration Management and IaC*

A DevOps engineer is implementing a policy enforcement mechanism for an organization's AWS CDK applications. The organization requires that all Amazon S3 buckets must have versioning enabled and all Amazon RDS instances must have deletion protection enabled. The policy must prevent deployment of non-compliant resources. The solution must allow the DevOps engineer to define these rules once and apply them to multiple CDK stacks. Which approach should the DevOps engineer use to meet these requirements?

- **A.** Create custom AWS CDK Aspects that implement the IAspect interface with a visit method. In the visit method, check if constructs are CfnBucket or CfnDBInstance types and verify the required properties. Use Annotations.of(node).addError() to fail synthesis for non-compliant resources. Apply the aspects using Aspects.of(stack).add().
- **B.** Create L3 constructs that extend the S3 Bucket and RDS Instance classes. Override the constructor to set versioning and deletion protection as required properties. Distribute the constructs to all development teams to replace standard CDK constructs.
- **C.** Create AWS CloudFormation hooks to validate S3 bucket versioning and RDS deletion protection settings. Configure the hooks to run before resource creation in all accounts. Include the hooks as dependencies in the CDK application's cdk.json file to enforce the policy.
- **D.** Create AWS Config rules to detect S3 buckets without versioning and RDS instances without deletion protection. Configure automatic remediation actions. Add the Config rules to a CDK stack and deploy them to all accounts before application deployment.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct. CDK Aspects implement the IAspect interface and use the visitor pattern to traverse all constructs in a given scope. The visit method is called during the Prepare phase of the CDK lifecycle, and using Annotations.of(node).addError() will cause the synthesis to fail and prevent deployment of non-compliant resources. This approach allows reusable policy definitions across multiple stacks. Reference: <https://docs.aws.amazon.com/cdk/v2/guide/aspects.html>
- **B.** Incorrect. Creating L3 constructs that enforce specific properties is a valid approach for standardization, but it requires developers to explicitly use the custom constructs instead of standard ones. This approach does not prevent developers from using the standard constructs without the enforced properties. Aspects provide automatic enforcement regardless of which constructs developers use. Reference: <https://docs.aws.amazon.com/prescriptive-guidance/latest/aws-cdk-layers/layer-3.html>
- **C.** Incorrect. CloudFormation hooks operate after CDK synthesis and are configured at the account level, not within the CDK application. They require separate deployment and management outside of the CDK code. While hooks can prevent non-compliant deployments, they do not provide the programmatic, reusable approach within CDK that Aspects provide. Reference: <https://docs.aws.amazon.com/cloudformation-cli/latest/hooks-userguide/what-is-cloudformation-hooks.html>
- **D.** Incorrect. AWS Config rules provide detective controls that evaluate resources after they are created, not preventive controls during CDK synthesis. While Config can remediate non-compliant resources, it allows non-compliant resources to be initially deployed. CDK Aspects provide shift-left validation that prevents non-compliant resources before deployment. Reference: <https://docs.aws.amazon.com/config/latest/developerguide/evaluate-config.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDOP-C02%20959b61d7%5D%20A%20DevOps%20engineer%20is%20implementing%20a%20policy%20enforcement%20mecha&exam=DOP-C02&question=959b61d7>)

</details>

## <a id="q-582abde0"></a>Question 10 · ID 582abde0

*Domain: Security and Compliance*

A company is implementing AWS IAM Identity Center to provide federated access to multiple AWS accounts for its workforce. The company has 15 different job functions, each requiring different levels of access to AWS services. The company wants to minimize the number of permission sets while ensuring that users can access only the resources they need. The session duration must be limited to 4 hours for security compliance. Which approach should the company use to configure permission sets?

- **A.** Create predefined permission sets using AWS managed policies for job functions. Configure each permission set with the closest matching job function policy. Set the session duration to 4 hours. Assign multiple predefined permission sets to users when a single job function policy does not match exactly.
- **B.** Create IAM roles directly in each AWS account with the required permissions for each job function. Configure the roles with trust policies for IAM Identity Center. Set the maximum session duration to 4 hours in the IAM role configuration in each account.
- **C.** Create custom permission sets with inline policies only to maintain full control over permissions. Avoid using AWS managed policies or customer managed policies to prevent unexpected permission changes. Set the session duration to 4 hours. Assign permission sets to individual users based on their job function.
- **D.** Create custom permission sets for each job function. Include AWS managed policies, customer managed policies, and inline policies as needed to define the required permissions. Set the session duration to 4 hours for each permission set. Assign permission sets to groups that correspond to job functions.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Incorrect. While predefined permission sets are useful, they only allow you to select a single AWS managed policy. For 15 different job functions with specific access requirements, predefined permission sets are unlikely to match exactly. Assigning multiple permission sets to users to compensate for mismatched permissions would result in users having broader access than needed, violating least privilege principles. Reference: <https://docs.aws.amazon.com/singlesignon/latest/userguide/howtocreatepermissionset.html>
- **B.** Incorrect. Creating IAM roles directly in accounts bypasses IAM Identity Center's permission set functionality. Permission sets are specifically designed to simplify multi-account permission management by acting as templates that IAM Identity Center uses to create and manage IAM roles in accounts automatically. Managing roles directly in accounts significantly increases operational overhead. Reference: <https://docs.aws.amazon.com/singlesignon/latest/userguide/permissionsetsconcept.html>
- **C.** Incorrect. Using only inline policies is not a best practice. AWS managed policies are maintained by AWS and updated when new services or features are released. A combination of policy types provides flexibility and reduces maintenance burden. Additionally, assigning permission sets to individual users rather than groups increases administrative overhead and makes it harder to manage permissions at scale. Reference: <https://docs.aws.amazon.com/singlesignon/latest/userguide/permissionsetcustom.html>
- **D.** Correct. Custom permission sets allow you to combine multiple policy types including AWS managed policies, customer managed policies, inline policies, and permissions boundaries. You can set session duration between 1 and 12 hours. Assigning permission sets to groups rather than individual users simplifies management and follows the best practice of granting access through group membership. This approach minimizes permission sets by creating one per job function. Reference: <https://docs.aws.amazon.com/singlesignon/latest/userguide/permissionsetcustom.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDOP-C02%20582abde0%5D%20A%20company%20is%20implementing%20AWS%20IAM%20Identity%20Center%20to%20provide&exam=DOP-C02&question=582abde0>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Amazon Web Services. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← AWS exams](../README.md) · [All exams](../../README.md)
