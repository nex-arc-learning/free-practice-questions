[← AWS exams](../README.md) · [All exams](../../README.md)

# AWS SCS-C03: Security – Specialty — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [20 more free questions and the full practice exam](<https://nex-arc-learning.com/aws/scs-c03>)

## <a id="q-93132c5e"></a>Question 1 · ID 93132c5e

*Domain: Infrastructure Security*

A company has deployed a fleet of Amazon EC2 instances running a sensitive financial application. The security policy requires that all administrative sessions must be encrypted using customer-managed AWS KMS keys, and session logs must be encrypted at rest using a separate KMS key. The instances are managed using AWS Systems Manager Session Manager. A security engineer needs to configure Session Manager to meet these encryption requirements. What should the engineer do?

- **A.** Configure the SSM-SessionManagerRunShell document with a kmsKeyId parameter for session data encryption and configure the S3 bucket or CloudWatch log group with a separate KMS key for log encryption.
- **B.** Enable the cloudWatchEncryptionEnabled setting in Session Manager preferences, which automatically encrypts both session data in transit and log data at rest using the default AWS managed key.
- **C.** Enable HTTPS enforcement on the VPC endpoints for Systems Manager and configure the endpoint policy to require encryption using the customer-managed KMS key.
- **D.** Configure an AWS Certificate Manager private certificate for each instance and specify the certificate ARN in the Session Manager preferences for end-to-end encryption.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct. Session Manager supports two layers of encryption: in-transit encryption using a KMS key specified in the kmsKeyId parameter of the Session Manager preferences document, and encryption at rest for logs using KMS keys configured on the S3 bucket or CloudWatch log group. The instance profile must include kms:GenerateDataKey and kms:Decrypt permissions for the session encryption key. Reference: <https://docs.aws.amazon.com/systems-manager/latest/userguide/getting-started-create-preferences-cli.html>
- **B.** Incorrect. The cloudWatchEncryptionEnabled setting only controls whether session logs sent to CloudWatch are encrypted using the log group's KMS key. It does not encrypt session data in transit between the client and the managed node. A separate kmsKeyId must be configured for in-transit encryption of session data. Reference: <https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-logging-cloudwatch-logs.html>
- **C.** Incorrect. VPC endpoint policies control access to Systems Manager API operations but do not configure session encryption. Session Manager already uses TLS for communication with VPC endpoints. The kmsKeyId in Session Manager preferences is the correct mechanism to configure additional customer-managed KMS encryption for session data. Reference: <https://docs.aws.amazon.com/systems-manager/latest/userguide/getting-started-configure-preferences-cli.html>
- **D.** Incorrect. Session Manager does not use ACM certificates for session encryption. Session Manager uses TLS 1.3 by default for transport encryption, and you can configure an AWS KMS key in the Session Manager preferences document for additional encryption of session data. ACM certificates are not applicable to Session Manager encryption. Reference: <https://docs.aws.amazon.com/systems-manager/latest/userguide/data-protection.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSCS-C03%2093132c5e%5D%20A%20company%20has%20deployed%20a%20fleet%20of%20Amazon%20EC2%20instances%20runni&exam=SCS-C03&question=93132c5e>)

</details>

## <a id="q-3eefc5a9"></a>Question 2 · ID 3eefc5a9

*Domain: Infrastructure Security*

A company has deployed AWS Shield Advanced to protect their Amazon CloudFront distributions and Application Load Balancers. The security team wants the DDoS Response Team (DRT) to automatically contact them when a DDoS attack is detected and proactively apply mitigations. Which configuration is required to enable this capability?

- **A.** Enable proactive engagement in Shield Advanced and associate Route 53 health checks with each protected resource to enable automatic DRT contact during detected events.
- **B.** Enable automatic application layer DDoS mitigation on the AWS WAF web ACLs associated with protected resources, which automatically notifies DRT when attacks exceed configured thresholds.
- **C.** Configure AWS Shield Advanced event notifications through Amazon EventBridge with a rule that triggers an AWS Lambda function to create a support case automatically during attacks.
- **D.** Enable proactive engagement in Shield Advanced and configure Amazon CloudWatch alarms for each protected resource with SNS notifications to the DRT email address.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct. Proactive engagement requires Route 53 health checks to be associated with protected resources. The health checks allow Shield Advanced to correlate detected DDoS events with actual application health impact, enabling DRT to proactively reach out during significant attacks. Reference: <https://docs.aws.amazon.com/waf/latest/developerguide/ddos-srt-proactive-engagement.html>
- **B.** Incorrect. Automatic application layer DDoS mitigation creates WAF rules automatically during attacks but does not enable proactive DRT engagement. Proactive engagement is a separate feature requiring explicit enablement and Route 53 health check associations. Reference: <https://docs.aws.amazon.com/waf/latest/developerguide/ddos-srt-proactive-engagement.html>
- **C.** Incorrect. While EventBridge can be used for Shield Advanced notifications, proactive engagement is a built-in feature that requires enabling the proactive engagement setting and associating Route 53 health checks with protected resources. A custom Lambda solution is not required. Reference: <https://docs.aws.amazon.com/waf/latest/developerguide/ddos-srt-proactive-engagement.html>
- **D.** Incorrect. Proactive engagement does not use CloudWatch alarms or SNS notifications to DRT. It requires Route 53 health checks to be associated with protected resources. The health checks enable Shield to determine when a detected event is impacting resource health. Reference: <https://docs.aws.amazon.com/waf/latest/developerguide/ddos-srt-proactive-engagement.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSCS-C03%203eefc5a9%5D%20A%20company%20has%20deployed%20AWS%20Shield%20Advanced%20to%20protect%20their%20&exam=SCS-C03&question=3eefc5a9>)

</details>

## <a id="q-6827668a"></a>Question 3 · ID 6827668a

*Domain: Security Foundations and Governance*

A security team is implementing permission guardrails using AWS Organizations SCPs. They want to prevent member accounts from leaving the organization and block the modification of AWS Config rules, while still allowing a specific IAM role named 'SecurityAuditRole' in each account to manage Config rules for compliance purposes. The team plans to attach this SCP to the organization root. Which SCP configuration correctly implements these requirements?

- **A.** Use NotAction in a Deny statement to exclude organizations:LeaveOrganization and config:\* actions, then attach an IAM policy to SecurityAuditRole granting config:\* permissions.
- **B.** Use an Allow statement that permits only iam:\* and ec2:\* actions, which implicitly denies organizations:LeaveOrganization and config modification actions for all principals.
- **C.** Use a Deny statement for organizations:LeaveOrganization and config:Delete\*/config:Put\*/config:Stop\* actions with a Condition using ArnNotLike for aws:PrincipalArn to exclude the SecurityAuditRole.
- **D.** Use a Deny statement for organizations:LeaveOrganization with no conditions, and create a separate Allow statement granting config:\* permissions to the SecurityAuditRole using the aws:PrincipalArn condition.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** This configuration is incorrect. Using NotAction in a Deny statement would deny everything except the specified actions, which is the opposite of the intended behavior. This would effectively deny access to all AWS services except organizations:LeaveOrganization and config:\* actions, blocking workloads from operating normally. The correct approach is to use explicit Deny with Action, not NotAction. Reference: <https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps_syntax.html>
- **B.** This configuration is incorrect for multiple reasons. Using an allow list that only permits IAM and EC2 would block access to all other AWS services needed for workloads, not just the specific actions to be restricted. Additionally, this approach does not provide a mechanism to allow the SecurityAuditRole to manage Config rules. Allow list strategies are also more difficult to maintain as new services emerge. Reference: <https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps_evaluation.html>
- **C.** This configuration correctly implements the requirements. The SCP uses explicit deny statements for both the organizations:LeaveOrganization action and the Config modification actions. The condition element with ArnNotLike for aws:PrincipalArn excludes the SecurityAuditRole from the deny, allowing that role to manage Config rules while preventing all other principals. This pattern of using deny statements with exceptions for specific roles is a recommended best practice for SCPs.
- **D.** This configuration is incorrect because SCPs do not grant permissions. Allow statements in SCPs only define the maximum available permissions but do not actually grant access. Even with an Allow statement for config:\* in an SCP, the SecurityAuditRole would still need IAM permissions to perform Config actions. The deny for Config modifications would still apply without proper exception conditions. Reference: <https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSCS-C03%206827668a%5D%20A%20security%20team%20is%20implementing%20permission%20guardrails%20using%20&exam=SCS-C03&question=6827668a>)

</details>

## <a id="q-20222d64"></a>Question 4 · ID 20222d64

*Domain: Identity and Access Management*

A security architect is reviewing the SCP implementation for an AWS Organizations structure. The organization has SCPs attached at the root level that restrict certain high-risk actions. During testing, the architect discovers that the management account can still perform all restricted actions despite the SCPs being attached. What explains this behavior?

- **A.** The management account requires a separate SCP to be attached directly to the account, as root-level SCPs are not automatically inherited by the management account.
- **B.** The FullAWSAccess SCP attached to the management account overrides the deny policies attached at the root level of the organization.
- **C.** SCPs only apply to service-linked roles and do not restrict IAM users or custom IAM roles in any account including the management account.
- **D.** SCPs do not affect users or roles in the management account. They only affect the IAM users and roles in member accounts of the organization.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Incorrect. The reason the management account is unaffected is not due to inheritance issues. SCPs fundamentally do not apply to the management account by design, regardless of where they are attached. You cannot restrict the management account using SCPs. Reference: <https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html>
- **B.** Incorrect. While FullAWSAccess is attached to accounts by default, this is not why the management account is unrestricted. The management account is exempt from all SCP restrictions by design. SCPs cannot restrict permissions in the management account regardless of what policies are attached. Reference: <https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html>
- **C.** Incorrect. This is the opposite of actual behavior. SCPs affect IAM users and IAM roles in member accounts but do NOT affect service-linked roles. Service-linked roles are explicitly exempt from SCP restrictions because they enable AWS services to integrate with AWS Organizations. Reference: <https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html>
- **D.** Correct. By design, SCPs affect only the member accounts in an organization. SCPs do not affect users or roles in the management account, which means the management account retains full permissions regardless of any SCPs attached to the organization root or any OUs. This is a critical security consideration when designing AWS Organizations governance. Reference: <https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSCS-C03%2020222d64%5D%20A%20security%20architect%20is%20reviewing%20the%20SCP%20implementation%20for&exam=SCS-C03&question=20222d64>)

</details>

## <a id="q-a45fcd17"></a>Question 5 · ID a45fcd17

*Domain: Data Protection*

A security architect at a healthcare company wants to ensure that command-and-control traffic and gradient updates exchanged between the ML compute instances of an Amazon SageMaker AI distributed training job are encrypted on the wire. The architect launches the job by calling the CreateTrainingJob API and sets EnableNetworkIsolation to true, but does not set any other parameter. The job runs successfully. During an internal audit, the auditor reports that traffic between the training cluster nodes is still not encrypted. Which action will resolve this finding?

- **A.** In the CreateTrainingJob request, set EnableInterContainerTrafficEncryption to true so that SageMaker AI uses TLS 1.2 for all inter-node communications inside the distributed training cluster.
- **B.** Attach the training job to a VPC by configuring the VpcConfig parameter and rely on the security group rules to encrypt the traffic between the cluster nodes.
- **C.** Provide a VolumeKmsKeyId in the ResourceConfig of the CreateTrainingJob request so that the AWS KMS key encrypts the traffic exchanged between the ML compute instances in the cluster.
- **D.** Set EnableNetworkIsolation to true and also configure a customer managed AWS KMS key in OutputDataConfig.KmsKeyId so that the model artifacts and inter-node traffic are both encrypted with the key.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct. EnableInterContainerTrafficEncryption is the parameter that causes SageMaker AI to encrypt all communication between the ML compute instances in a distributed training job by using TLS 1.2. EnableNetworkIsolation only blocks the training containers from making outbound network calls and does not encrypt cluster traffic. Reference: <https://docs.aws.amazon.com/sagemaker/latest/dg/train-encrypt.html>
- **B.** Incorrect. Attaching a SageMaker AI training job to a VPC controls which subnets and security groups the elastic network interfaces use, but security groups are stateful Layer 3/4 traffic filters and do not provide cryptographic protection for traffic between the cluster nodes. Reference: <https://docs.aws.amazon.com/sagemaker/latest/dg/train-vpc.html>
- **C.** Incorrect. VolumeKmsKeyId is used to encrypt the Amazon EBS storage volumes that are attached to the training instances at rest. It does not encrypt traffic on the network between the ML compute instances of a distributed training job. Reference: <https://docs.aws.amazon.com/sagemaker/latest/APIReference/API_ResourceConfig.html>
- **D.** Incorrect. OutputDataConfig.KmsKeyId encrypts the model artifacts that SageMaker AI uploads to Amazon S3 at the end of the job. Combined with EnableNetworkIsolation, it still does not encrypt the network traffic exchanged between ML compute instances during distributed training. Reference: <https://docs.aws.amazon.com/sagemaker/latest/APIReference/API_OutputDataConfig.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSCS-C03%20a45fcd17%5D%20A%20security%20architect%20at%20a%20healthcare%20company%20wants%20to%20ensure&exam=SCS-C03&question=a45fcd17>)

</details>

## <a id="q-d20c915a"></a>Question 6 · ID d20c915a

*Domain: Incident Response*

A security engineer receives an AWS Security Hub finding indicating that Amazon GuardDuty has detected suspicious runtime activity in an Amazon ECS task running on AWS Fargate. The task is using the awsvpc network mode. The engineer must immediately isolate the compromised task while preserving it for forensic analysis. Which action should the security engineer take to isolate the task?

- **A.** Terminate the underlying Fargate infrastructure by forcing a service redeployment to prevent further malicious activity.
- **B.** Modify the task's associated security group to deny all ingress and egress traffic by removing all existing rules and not adding any new rules.
- **C.** Stop the ECS task immediately using the StopTask API and create a new task from a clean container image to replace the compromised workload.
- **D.** Modify the network ACLs on the subnet where the task is running to block all traffic to and from the task's private IP address.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Incorrect. Fargate infrastructure is managed by AWS and cannot be directly terminated. Forcing a redeployment would replace tasks with new instances, destroying the evidence needed for forensic analysis. The task should be isolated, not replaced, to preserve the forensic state. Reference: <https://docs.aws.amazon.com/AmazonECS/latest/developerguide/security-tasks-containers.html>
- **B.** Correct. Tasks using awsvpc network mode have their own elastic network interface (ENI) with an associated security group. By modifying the security group to deny all traffic (removing all inbound and outbound rules), you can isolate the compromised task while keeping it running for forensic analysis. This severs all network connections to stop an active attack. Reference: <https://docs.aws.amazon.com/guardduty/latest/ug/compromised-ecs.html>
- **C.** Incorrect. While stopping the task would contain the threat, it would destroy the running process state and volatile memory needed for forensic analysis. The requirement specifies preserving the task for analysis, so isolation rather than termination is the appropriate first response. Reference: <https://docs.aws.amazon.com/AmazonECS/latest/APIReference/API_StopTask.html>
- **D.** Incorrect. While network ACLs can block traffic at the subnet level, they are stateless and would affect all resources in the subnet sharing that IP range. Security groups provide more granular control for task-level isolation when using awsvpc network mode. Additionally, modifying NACLs could impact other legitimate workloads. Reference: <https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task-networking-awsvpc.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSCS-C03%20d20c915a%5D%20A%20security%20engineer%20receives%20an%20AWS%20Security%20Hub%20finding%20ind&exam=SCS-C03&question=d20c915a>)

</details>

## <a id="q-34afbf78"></a>Question 7 · ID 34afbf78

*Domain: Detection*

A security engineer deployed a new AWS Lambda function that processes security events. After invoking the function multiple times, the engineer notices that no log entries appear in Amazon CloudWatch Logs. The Lambda function was created with an execution role that has an attached custom policy allowing logs:PutLogEvents action on the log group resource. What is the MOST likely cause of this logging issue?

- **A.** The Lambda execution role trust policy does not include cloudwatch.amazonaws.com as a trusted principal for the AssumeRole action.
- **B.** The Lambda function timeout is too short, preventing CloudWatch Logs from receiving the log data before the function terminates its execution context.
- **C.** The CloudWatch Logs service quota for the maximum number of log groups has been reached in the account, preventing new log group creation.
- **D.** The execution role is missing the logs:CreateLogGroup and logs:CreateLogStream permissions required to initialize the CloudWatch Logs resources before writing log events.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Incorrect. The Lambda execution role trust policy must specify lambda.amazonaws.com as the trusted principal, not cloudwatch.amazonaws.com. Lambda assumes the execution role to perform actions including writing to CloudWatch Logs. The issue is with the permission policy, not the trust policy. Reference: <https://docs.aws.amazon.com/lambda/latest/dg/lambda-intro-execution-role.html>
- **B.** Incorrect. Lambda function timeout does not prevent logs from being written to CloudWatch Logs. Lambda automatically captures and sends logs during function execution, and even if the function times out, any logs generated before the timeout are still delivered. Logs may take 5-10 minutes to appear, but timeout is not the cause here. Reference: <https://docs.aws.amazon.com/lambda/latest/dg/monitoring-cloudwatchlogs.html>
- **C.** Incorrect. While reaching the CloudWatch Logs service quota for log groups could theoretically prevent logging, this is uncommon and would generate specific error messages. The more likely cause given the scenario is missing IAM permissions. The default quota is 1,000,000 log groups per region. Reference: <https://docs.aws.amazon.com/lambda/latest/dg/monitoring-cloudwatchlogs.html>
- **D.** Correct. Lambda requires logs:CreateLogGroup, logs:CreateLogStream, and logs:PutLogEvents permissions to send logs to CloudWatch Logs. By default, Lambda automatically creates a log group named /aws/lambda/&lt;function-name&gt; when the function is first invoked. Without logs:CreateLogGroup and logs:CreateLogStream permissions, Lambda cannot create the necessary log group and log streams, so log events cannot be written even with logs:PutLogEvents permission. The AWSLambdaBasicExecutionRole managed policy includes all three required permissions. Reference: <https://docs.aws.amazon.com/lambda/latest/dg/monitoring-cloudwatchlogs.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSCS-C03%2034afbf78%5D%20A%20security%20engineer%20deployed%20a%20new%20AWS%20Lambda%20function%20that%20&exam=SCS-C03&question=34afbf78>)

</details>

## <a id="q-4044c521"></a>Question 8 · ID 4044c521

*Domain: Detection*

A security team is investigating a potential credential compromise after Amazon GuardDuty detected unusual API activity from an IAM role. The team needs to determine whether the IAM role has been used in impossible travel scenarios or has connected from known malicious IP addresses. The company has Amazon Detective enabled. Which Detective feature should the security team use to automatically analyze the IAM role for these indicators of compromise?

- **A.** Use the Detective finding groups feature to search for all findings related to the IAM role and manually correlate the geographic locations of API calls to identify impossible travel.
- **B.** Run a Detective Investigation on the IAM role to automatically analyze for indicators of compromise including impossible travel logins, associations with flagged IP addresses, and TTPs aligned to the MITRE ATT&amp;CK framework.
- **C.** Export the CloudTrail logs related to the IAM role to Amazon Security Lake and use Amazon Athena to query for impossible travel patterns by comparing geolocation timestamps.
- **D.** Navigate to the IAM role profile page in Detective and manually review the Newly observed geolocations panel to identify login attempts from unusual geographic locations.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Incorrect. While finding groups correlate related findings, they do not automatically analyze for indicators of compromise such as impossible travel or flagged IP addresses. Detective Investigation is the specific feature designed to automatically analyze IAM entities for these IoCs and generate investigation reports. Reference: <https://docs.aws.amazon.com/detective/latest/userguide/investigations-about.html>
- **B.** Correct. Detective Investigation uses machine learning models and threat intelligence to automatically analyze IAM users and IAM roles for indicators of compromise (IOC). It identifies impossible travel logins, associations with known bad IP addresses, and TTPs that map to the MITRE ATT&amp;CK framework. The investigation generates a report highlighting risks and anomalous behavior that indicates potential compromise. Reference: <https://docs.aws.amazon.com/detective/latest/userguide/investigations-about.html>
- **C.** Incorrect. This approach requires significant manual effort to write SQL queries and analyze results for impossible travel scenarios. Detective Investigation provides automated analysis that identifies impossible travel logins and other indicators of compromise without requiring custom query development. Reference: <https://docs.aws.amazon.com/detective/latest/userguide/investigations-about.html>
- **D.** Incorrect. While the IAM role profile page provides valuable information including geolocation data, this approach requires manual analysis to identify impossible travel scenarios or malicious IP addresses. Detective Investigation automates this analysis and provides a comprehensive report on indicators of compromise without requiring manual correlation. Reference: <https://docs.aws.amazon.com/detective/latest/userguide/investigations-about.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSCS-C03%204044c521%5D%20A%20security%20team%20is%20investigating%20a%20potential%20credential%20comp&exam=SCS-C03&question=4044c521>)

</details>

## <a id="q-20b1adc3"></a>Question 9 · ID 20b1adc3

*Domain: Data Protection*

A company stores sensitive financial documents in an Amazon S3 bucket encrypted with AWS KMS using a customer managed key (CMK). The company needs to serve these documents through Amazon CloudFront to global users while ensuring the S3 bucket remains private and the encryption at rest is maintained. The solution must allow CloudFront to decrypt and serve the content without exposing the bucket directly to the internet. Which solution meets these requirements?

- **A.** Configure CloudFront with an origin access control (OAC) that signs requests to S3. Update the S3 bucket policy to allow the CloudFront service principal to access the bucket. Add a statement to the KMS key policy granting the CloudFront service principal the kms:Decrypt permission.
- **B.** Configure CloudFront with an origin access identity (OAI). Update the S3 bucket policy to allow the OAI to access the bucket. Add a statement to the KMS key policy granting the OAI the kms:Decrypt permission.
- **C.** Create a Lambda@<!-- -->Edge function at the origin request event that signs requests with SigV4 using AWS credentials. Update the S3 bucket policy to allow the Lambda execution role to access the bucket and decrypt objects using the KMS key.
- **D.** Configure CloudFront with an origin access control (OAC) with the 'Do not sign requests' option. Make the S3 bucket public and rely on the KMS key policy to restrict access to the CloudFront service principal.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct. Origin access control (OAC) supports S3 buckets encrypted with SSE-KMS, unlike the legacy origin access identity (OAI). When you configure OAC with the 'Sign requests' option, CloudFront signs requests using SigV4 before sending them to S3. The KMS key policy must grant the CloudFront service principal (cloudfront.amazonaws.com) permission to decrypt objects. This ensures the bucket remains private while CloudFront can access and serve the encrypted content. Reference: <https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html>
- **B.** Incorrect. Origin access identity (OAI) does not support S3 server-side encryption with AWS KMS (SSE-KMS). OAI only supports SSE-S3 encryption. For buckets encrypted with SSE-KMS, you must use origin access control (OAC) which was launched to address this limitation. Reference: <https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html>
- **C.** Incorrect. While Lambda@<!-- -->Edge can be used to sign requests for SSE-KMS encrypted S3 buckets, this approach adds unnecessary complexity and latency when OAC provides native support for this use case. The OAC solution is simpler, more cost-effective, and is the AWS recommended approach for accessing SSE-KMS encrypted S3 origins. Reference: <https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html>
- **D.** Incorrect. The 'Do not sign requests' option does not provide authentication between CloudFront and S3. Making the S3 bucket public defeats the purpose of keeping the bucket private and secure. SSE-KMS requires signed requests to decrypt objects, so this configuration would fail to serve the encrypted content. Reference: <https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSCS-C03%2020b1adc3%5D%20A%20company%20stores%20sensitive%20financial%20documents%20in%20an%20Amazon%20&exam=SCS-C03&question=20b1adc3>)

</details>

## <a id="q-58d97e61"></a>Question 10 · ID 58d97e61

*Domain: Identity and Access Management*

A developer is using role chaining to access resources in a production AWS account. The developer first assumes RoleA using their IAM user credentials, then uses RoleA's temporary credentials to assume RoleB in the production account. The developer attempts to set the DurationSeconds parameter to 7200 seconds (2 hours) when assuming RoleB, but the AssumeRole call fails. What is causing this failure?

- **A.** The trust policy on RoleB must include a condition allowing sessions longer than one hour, and this condition is missing from the current trust policy configuration.
- **B.** RoleA does not have permission to request extended session durations when assuming other roles, requiring an additional sts:SetSessionDuration permission in RoleA's policy.
- **C.** Role chaining limits the session duration to a maximum of one hour, and providing a DurationSeconds value greater than 3600 seconds when using role chaining causes the operation to fail.
- **D.** The maximum session duration setting on RoleB is configured to only one hour, which overrides the DurationSeconds parameter specified in the AssumeRole request.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Incorrect. Trust policies do not have conditions that control session duration limits for role chaining. The one-hour limit for role chaining is enforced by AWS STS regardless of the trust policy configuration. No trust policy modification can extend the session duration when using role chaining. Reference: <https://docs.aws.amazon.com/STS/latest/APIReference/API_AssumeRole.html>
- **B.** Incorrect. There is no sts:SetSessionDuration permission in IAM. The failure occurs because role chaining has an inherent one-hour maximum session duration limit enforced by AWS STS. This cannot be overridden by adding permissions to the calling role's policy. Reference: <https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_manage-assume.html>
- **C.** Correct. Role chaining limits your AWS CLI or AWS API role session to a maximum of one hour. When you use the AssumeRole API operation to assume a role with role chaining, you can specify the duration of your role session with the DurationSeconds parameter. However, if you assume a role using role chaining and provide a DurationSeconds parameter value greater than one hour (3600 seconds), the operation fails. This limitation applies regardless of the maximum session duration setting configured on the role. Reference: <https://docs.aws.amazon.com/STS/latest/APIReference/API_AssumeRole.html>
- **D.** Incorrect. While the maximum session duration setting does limit how long a session can be requested, the specific cause of failure in role chaining scenarios is different. Role chaining has a hardcoded one-hour limit that cannot be increased by changing the role's maximum session duration setting. The operation fails specifically because role chaining enforces a one-hour maximum. Reference: <https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_manage-assume.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSCS-C03%2058d97e61%5D%20A%20developer%20is%20using%20role%20chaining%20to%20access%20resources%20in%20a%20&exam=SCS-C03&question=58d97e61>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Amazon Web Services. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← AWS exams](../README.md) · [All exams](../../README.md)
