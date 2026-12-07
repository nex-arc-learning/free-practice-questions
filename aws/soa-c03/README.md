[← AWS exams](../README.md) · [All exams](../../README.md)

# AWS SOA-C03: CloudOps Engineer – Associate — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [20 more free questions and the full practice exam](<https://nex-arc-learning.com/aws/soa-c03>)

## <a id="q-c34f58db"></a>Question 1 · ID c34f58db

*Domain: Networking and Content Delivery*

A company has an EC2 web server in a public subnet that suddenly became unreachable from the internet. A CloudOps engineer uses VPC Reachability Analyzer to analyze the path from the internet gateway to the EC2 instance on TCP port 443. The analysis shows the path is reachable. However, users still cannot connect. What should the engineer investigate next?

- **A.** Check if the operating system firewall on the EC2 instance is blocking incoming connections on port 443.
- **B.** Confirm that the route table for the public subnet has a route to the internet gateway.
- **C.** Verify that the security group associated with the EC2 instance has an inbound rule allowing HTTPS traffic.
- **D.** Check the network ACL rules for both inbound and outbound traffic on the subnet.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct. VPC Reachability Analyzer analyzes the network configuration at the AWS infrastructure level, including security groups, network ACLs, and route tables. It does not send actual packets or analyze the data plane. If Reachability Analyzer shows the path is reachable but users cannot connect, the issue is likely at the operating system level, such as a firewall like iptables or Windows Firewall, or the web server application itself not listening on the port. Reference: <https://docs.aws.amazon.com/vpc/latest/reachability/how-reachability-analyzer-works.html>
- **B.** Incorrect. If the route table did not have a route to the internet gateway, VPC Reachability Analyzer would have reported the path as not reachable. Since the analysis shows the path is reachable, the routing configuration is correct. The issue must be at a layer that Reachability Analyzer does not analyze. Reference: <https://docs.aws.amazon.com/vpc/latest/reachability/how-reachability-analyzer-works.html>
- **C.** Incorrect. If the security group did not allow HTTPS traffic, VPC Reachability Analyzer would have reported the path as not reachable with an ENI\_SG\_RULES\_MISMATCH explanation code. Since the analysis shows the path is reachable, the security group configuration is correct at the AWS level. The issue must be elsewhere. Reference: <https://docs.aws.amazon.com/vpc/latest/reachability/explanation-codes.html>
- **D.** Incorrect. If the network ACL were blocking traffic, VPC Reachability Analyzer would have identified it as the blocking component and reported the path as not reachable. Since the analysis shows the path is reachable, the network ACL configuration is not the issue. Reference: <https://docs.aws.amazon.com/vpc/latest/reachability/what-is-reachability-analyzer.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSOA-C03%20c34f58db%5D%20A%20company%20has%20an%20EC2%20web%20server%20in%20a%20public%20subnet%20that%20sudd&exam=SOA-C03&question=c34f58db>)

</details>

## <a id="q-fa227f9e"></a>Question 2 · ID fa227f9e

*Domain: Deployment, Provisioning, and Automation*

A company runs a database application on Amazon EC2 instances with multiple Amazon EBS volumes attached to each instance. A CloudOps engineer must configure Amazon Data Lifecycle Manager (DLM) to create crash-consistent snapshots of all volumes attached to each instance at the same point in time. The engineer must also ensure that application I/O operations are paused before snapshot creation and resumed afterward to maintain data consistency. Which configuration will meet these requirements?

- **A.** Create a DLM default policy for EBS-backed AMIs. Configure the policy with an extended retention period. Enable the setting to create snapshots of all attached volumes simultaneously.
- **B.** Create a DLM EBS snapshot policy that targets instances instead of volumes. Enable pre and post scripts for application-consistent snapshots using AWS Systems Manager documents to pause and resume I/O.
- **C.** Create separate DLM EBS snapshot policies for each volume attached to the instance. Configure all policies with identical schedules to synchronize snapshot creation. Use Amazon EventBridge rules to invoke Lambda functions that pause and resume I/O.
- **D.** Create a DLM EBS-backed AMI policy that targets the database instances. Configure the policy to deregister AMIs after the retention period. Enable encryption using a customer managed KMS key for the AMI snapshots.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Incorrect. DLM default policies do not support pre and post scripts for application-consistent backups. Default policies are designed to automatically back up resources without recent backups but lack advanced features like application-consistent snapshots. Custom EBS snapshot policies targeting instances with pre and post scripts are required for this use case. Reference: <https://docs.aws.amazon.com/ebs/latest/userguide/policy-differences.html>
- **B.** Correct. DLM supports creating multi-volume crash-consistent snapshots by targeting instances instead of individual volumes. This creates snapshots of all volumes attached to the instance at the same point in time. For application-consistent snapshots, you can enable pre and post scripts that use AWS Systems Manager (SSM) documents. The pre script pauses I/O and flushes buffers before snapshot creation, and the post script resumes I/O operations afterward. This ensures data consistency across all volumes. Reference: <https://docs.aws.amazon.com/ebs/latest/userguide/automate-app-consistent-backups.html>
- **C.** Incorrect. Creating separate policies for each volume does not guarantee crash-consistent snapshots because the policies might not execute at exactly the same time. Even with identical schedules, there is no coordination between policies. To create crash-consistent multi-volume snapshots, you must use a single policy that targets instances. Reference: <https://docs.aws.amazon.com/ebs/latest/userguide/snapshot-ami-policy.html>
- **D.** Incorrect. EBS-backed AMI policies create AMIs of the entire instance, which includes creating snapshots of all attached volumes. However, AMI policies do not support pre and post scripts for application-consistent backups. For application-consistent snapshots with I/O pause and resume operations, you must use an EBS snapshot policy with pre and post scripts enabled. Reference: <https://docs.aws.amazon.com/ebs/latest/userguide/ami-policy.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSOA-C03%20fa227f9e%5D%20A%20company%20runs%20a%20database%20application%20on%20Amazon%20EC2%20instance&exam=SOA-C03&question=fa227f9e>)

</details>

## <a id="q-bf787a9a"></a>Question 3 · ID bf787a9a

*Domain: Deployment, Provisioning, and Automation*

A company runs a containerized application on Amazon ECS. The application uses a container image with the 'latest' tag stored in Amazon ECR. Developers frequently push new images to the repository using the same 'latest' tag. The company wants running tasks to be replaced with tasks using the new container image without creating a new task definition revision each time. A CloudOps engineer needs to implement a solution to deploy the updated images. Which action will meet this requirement?

- **A.** Create a new task definition revision with the same image URI and update the service to use the new revision.
- **B.** Update the service with the forceNewDeployment option to trigger a new deployment using the existing task definition.
- **C.** Update the image URI in the existing task definition with the image digest instead of the tag and deploy the service.
- **D.** Manually stop each running task one by one to allow the ECS service scheduler to launch replacement tasks with the new image.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Incorrect. While creating a new task definition revision would trigger a deployment, it is not necessary when the image tag remains the same. This approach adds unnecessary task definition revisions. Using the forceNewDeployment option accomplishes the same result without creating additional task definition revisions. Reference: <https://docs.aws.amazon.com/AmazonECS/latest/APIReference/API_UpdateService.html>
- **B.** Correct. When the container image uses the same tag (such as latest) that is already in the existing task definition, you do not need to create a new revision of your task definition. You can update the service using the forceNewDeployment option. The new tasks launched by the deployment will pull the current image/tag combination from the repository when they start, ensuring the latest version of the image is deployed. Reference: <https://docs.aws.amazon.com/AmazonECS/latest/developerguide/update-service.html>
- **C.** Incorrect. Updating an existing task definition directly is not possible. Task definitions are immutable, and you must create a new revision to change any parameter. Additionally, using the image digest would not help with the requirement to deploy new images that use the same tag. The forceNewDeployment option is the correct approach for redeploying with updated images using the same tag. Reference: <https://docs.aws.amazon.com/AmazonECS/latest/developerguide/update-service-parameters.html>
- **D.** Incorrect. While manually stopping tasks would cause new tasks to be launched, this approach is operationally inefficient and could impact availability depending on the service configuration. The forceNewDeployment option provides a controlled deployment process that respects the deployment configuration settings. Reference: <https://docs.aws.amazon.com/AmazonECS/latest/developerguide/deployment-type-ecs.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSOA-C03%20bf787a9a%5D%20A%20company%20runs%20a%20containerized%20application%20on%20Amazon%20ECS.%20Th&exam=SOA-C03&question=bf787a9a>)

</details>

## <a id="q-ae0bf045"></a>Question 4 · ID ae0bf045

*Domain: Monitoring, Logging, Analysis, Remediation, and Performance Optimization*

A CloudOps engineer is investigating performance issues in an AWS Lambda function. The engineer notices that some invocations have significantly higher latency than others. The engineer enables X-Ray active tracing and examines the traces. The traces reveal that high-latency invocations have an Initialization subsegment, while normal-latency invocations do not. What is the cause of the performance difference?

- **A.** High-latency invocations required the Lambda service to download a new version of the function code. The Initialization subsegment represents code download time.
- **B.** High-latency invocations processed larger payloads that required additional memory allocation. The Initialization subsegment shows memory provisioning.
- **C.** High-latency invocations are cold starts where Lambda initializes a new execution environment. Normal-latency invocations reuse an existing warm environment.
- **D.** High-latency invocations failed on the first attempt and were automatically retried. The Initialization subsegment shows retry behavior.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Incorrect. Code download occurs as part of preparing the execution environment, which is covered by the AWS::Lambda segment. The Initialization subsegment specifically represents the init phase, which includes initializing extensions, initializing the runtime, and running the function's initialization code. Reference: <https://docs.aws.amazon.com/lambda/latest/dg/services-xray.html>
- **B.** Incorrect. Payload size and memory allocation during invocation do not cause an Initialization subsegment to appear. The Initialization subsegment only appears during cold starts when Lambda initializes a new execution environment. Memory is allocated when the execution environment is created, not based on payload size. Reference: <https://docs.aws.amazon.com/lambda/latest/dg/services-xray.html>
- **C.** Correct. The Initialization subsegment in X-Ray traces represents the init phase of the Lambda execution environment lifecycle. This subsegment only appears for cold starts when Lambda initializes a new execution environment. During cold starts, Lambda sets up the container, initializes extensions, initializes the runtime, and runs the function's initialization code. Invocations that reuse an existing warm environment skip this phase. Reference: <https://docs.aws.amazon.com/lambda/latest/dg/services-xray.html>
- **D.** Incorrect. The Initialization subsegment does not indicate retry behavior. Retries would appear as separate traces. The Initialization subsegment specifically represents the init phase of the Lambda execution environment lifecycle, which occurs during cold starts. Reference: <https://docs.aws.amazon.com/lambda/latest/dg/services-xray.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSOA-C03%20ae0bf045%5D%20A%20CloudOps%20engineer%20is%20investigating%20performance%20issues%20in%20a&exam=SOA-C03&question=ae0bf045>)

</details>

## <a id="q-31c0667d"></a>Question 5 · ID 31c0667d

*Domain: Networking and Content Delivery*

A CloudOps engineer is configuring a VPC with public and private subnets across two Availability Zones. The engineer creates an internet gateway and attaches it to the VPC. The engineer then creates separate route tables for public and private subnets. Which configuration will correctly enable internet access for resources in the public subnets while keeping private subnet resources isolated from direct internet access?

- **A.** Configure the internet gateway with subnet-specific routing rules to allow traffic only from public subnets and deny traffic from private subnets automatically.
- **B.** Create a single route table with the internet gateway route and associate it with all subnets. Use security groups to block internet access for resources in private subnets.
- **C.** Associate the public subnet route tables with a route that has destination 0.0.0.0/0 and the internet gateway as target. Associate the private subnet route tables with only the local route for VPC traffic.
- **D.** Associate both public and private subnet route tables with a route to the internet gateway, but configure network ACLs on private subnets to deny all inbound traffic from 0.0.0.0/0.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Incorrect. Internet gateways do not have subnet-specific routing rules or configuration options. Internet gateways are simple VPC-level attachments that do not filter or route traffic themselves. Routing is controlled by route tables associated with each subnet, not by the internet gateway configuration. Reference: <https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Internet_Gateway.html>
- **B.** Incorrect. Using a single route table with an internet gateway route for all subnets would make all subnets public subnets. Security groups control instance-level traffic but do not change the fundamental routing. Resources in what should be private subnets would still have a route to the internet, violating the isolation requirement. Separate route tables are needed for public and private subnets. Reference: <https://docs.aws.amazon.com/vpc/latest/userguide/configure-subnets.html>
- **C.** Correct. To create a public subnet, you add a route with destination 0.0.0.0/0 pointing to the internet gateway. This allows resources with public IP addresses to communicate with the internet. Private subnets should not have a route to the internet gateway. The local route, which is automatically added to all route tables, enables communication within the VPC. This configuration keeps private subnet resources isolated from direct internet access. Reference: <https://docs.aws.amazon.com/vpc/latest/userguide/route-table-options.html>
- **D.** Incorrect. Adding a route to the internet gateway for private subnets would make them public subnets by definition, even with network ACL restrictions. The correct approach is to not add internet gateway routes to private subnet route tables. Network ACLs are stateless and add complexity without properly isolating the private subnets from internet access. Reference: <https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Internet_Gateway.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSOA-C03%2031c0667d%5D%20A%20CloudOps%20engineer%20is%20configuring%20a%20VPC%20with%20public%20and%20pri&exam=SOA-C03&question=31c0667d>)

</details>

## <a id="q-a616e197"></a>Question 6 · ID a616e197

*Domain: Reliability and Business Continuity*

A company runs an Amazon ECS service with multiple target tracking scaling policies configured. One policy tracks ECSServiceAverageCPUUtilization with a target of 70%, and another policy tracks ECSServiceAverageMemoryUtilization with a target of 60%. The current CPU utilization is 85% and memory utilization is 45%. What scaling action will ECS Service Auto Scaling perform?

- **A.** Service Auto Scaling will take no action because the memory utilization is below the target value. Both policies must agree on the scaling direction before any action is taken.
- **B.** Service Auto Scaling will calculate an average of both metrics and scale based on the combined utilization. The service will scale out because the average exceeds the overall threshold.
- **C.** Service Auto Scaling will scale out the service because the CPU utilization policy indicates that scale-out is required. When multiple target tracking policies exist, scale-out occurs if any policy is ready to scale out.
- **D.** Service Auto Scaling will scale in the service because the memory utilization is significantly below its target value. Memory optimization takes priority over CPU utilization.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Incorrect. Service Auto Scaling does not require all policies to agree for scale-out actions. It will scale out the service if any of the target tracking policies are ready to scale out. The intention of Service Auto Scaling is to always prioritize availability. Only scale-in actions require all policies to be ready. Reference: <https://docs.aws.amazon.com/AmazonECS/latest/developerguide/service-autoscaling-targettracking.html>
- **B.** Incorrect. Service Auto Scaling does not average metrics from multiple policies. Each target tracking policy operates independently. When any policy indicates that scale-out is needed (in this case, the CPU policy), Service Auto Scaling will scale out the service. The intention is to always prioritize availability. Reference: <https://docs.aws.amazon.com/AmazonECS/latest/developerguide/service-autoscaling-targettracking.html>
- **C.** Correct. When you have multiple target tracking scaling policies for an Amazon ECS service, Service Auto Scaling prioritizes availability. It will scale out the service if any of the target tracking policies are ready for scale out. In this scenario, CPU utilization is above the target (85% vs 70%), so the CPU policy triggers scale-out. Memory utilization is below target (45% vs 60%), but this does not prevent scale-out from occurring. Reference: <https://docs.aws.amazon.com/AmazonECS/latest/developerguide/service-autoscaling-targettracking.html>
- **D.** Incorrect. Service Auto Scaling will not scale in when any target tracking policy indicates scale-out is needed. With CPU utilization at 85% (above the 70% target), the CPU policy requires scale-out. Service Auto Scaling prioritizes availability and will scale in only if all target tracking policies are ready to scale in. Reference: <https://docs.aws.amazon.com/AmazonECS/latest/developerguide/service-autoscaling-targettracking.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSOA-C03%20a616e197%5D%20A%20company%20runs%20an%20Amazon%20ECS%20service%20with%20multiple%20target%20tr&exam=SOA-C03&question=a616e197>)

</details>

## <a id="q-64bcc6e4"></a>Question 7 · ID 64bcc6e4

*Domain: Reliability and Business Continuity*

A company runs a database workload on Amazon EC2 instances with multiple Amazon EBS volumes attached. A CloudOps engineer needs to implement an automated backup solution that creates snapshots of all volumes attached to each instance at the same time. The solution must ensure that the snapshots are coordinated and consistent across all attached volumes. Which solution will meet these requirements with the LEAST operational overhead?

- **A.** Create an Amazon DLM snapshot policy that targets individual volumes. Configure multiple schedules with the same start time to capture all volumes simultaneously.
- **B.** Create an AWS Lambda function that is invoked by an Amazon EventBridge scheduled rule. Configure the Lambda function to iterate through all instances and create snapshots of attached volumes.
- **C.** Create an Amazon DLM EBS-backed AMI policy that targets instances. Configure the AMI policy to create AMIs at regular intervals.
- **D.** Create an Amazon Data Lifecycle Manager (Amazon DLM) snapshot policy that targets instances. Configure the policy to use target tags that match the EC2 instances.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Incorrect. Creating a snapshot policy that targets individual volumes would create separate snapshots for each volume. Even with the same start time configured, these snapshots are not coordinated across volumes and are not guaranteed to be crash-consistent. This approach requires more complex tag management and does not ensure consistency across attached volumes. Reference: <https://docs.aws.amazon.com/ebs/latest/userguide/snapshot-ami-policy.html>
- **B.** Incorrect. Creating a custom Lambda function to create snapshots adds significant operational overhead. You must write, test, and maintain custom code. Additionally, this approach requires managing IAM permissions and does not provide the built-in crash-consistency features that Amazon DLM provides when targeting instances. Reference: <https://docs.aws.amazon.com/ebs/latest/userguide/snapshot-lifecycle.html>
- **C.** Incorrect. An EBS-backed AMI policy creates AMIs rather than snapshots. While AMIs include snapshots of attached volumes, AMIs are designed for creating standardized machine images, not for backup purposes. AMI policies have different retention behaviors and would create unnecessary AMI registrations. Snapshot policies targeting instances are the appropriate solution for backup requirements. Reference: <https://docs.aws.amazon.com/ebs/latest/userguide/ami-policy.html>
- **D.** Correct. When you create an Amazon DLM snapshot policy that targets instances, you can create crash-consistent snapshots for all EBS volumes attached to an instance. By selecting Instance as the target resource type, Amazon DLM creates multi-volume snapshots from the volumes attached to the instance targeted with the specified tags. This ensures that your data is coordinated and consistent across all the volumes that are attached to an instance. Reference: <https://docs.aws.amazon.com/ebs/latest/userguide/snapshot-ami-policy.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSOA-C03%2064bcc6e4%5D%20A%20company%20runs%20a%20database%20workload%20on%20Amazon%20EC2%20instances%20w&exam=SOA-C03&question=64bcc6e4>)

</details>

## <a id="q-39ad946c"></a>Question 8 · ID 39ad946c

*Domain: Monitoring, Logging, Analysis, Remediation, and Performance Optimization*

A CloudOps engineer is troubleshooting a performance issue on an RDS for PostgreSQL database. The engineer needs to identify which database processes are consuming the most memory and CPU on the underlying operating system. The solution must show real-time process-level metrics. Which approach will meet these requirements?

- **A.** Use Amazon CloudWatch to view the ProcessesRunning metric and set up a dashboard to monitor process counts over time.
- **B.** Connect to the RDS instance and run operating system commands like top or ps to view process-level metrics.
- **C.** Enable Performance Insights on the RDS instance. Filter the DBLoad metric by host to view process-level memory and CPU consumption.
- **D.** Enable Enhanced Monitoring on the RDS instance. View the OS Process List in the RDS console to see CPU% and MEM% for each process.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Incorrect. CloudWatch collects RDS metrics from the hypervisor layer, not from an agent on the instance. CloudWatch does not provide process-level details like individual CPU% and MEM% for each process. Enhanced Monitoring with its Process List view is the correct tool for real-time process-level metrics.
- **B.** Incorrect. RDS is a managed database service, and you do not have SSH access to the underlying operating system. You cannot run OS-level commands directly on the RDS instance. Enhanced Monitoring provides the OS-level visibility that would otherwise require direct system access. Reference: <https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_Monitoring.OS.html>
- **C.** Incorrect. Performance Insights measures database load as average active sessions (AAS) and can be sliced by dimensions like SQL statements, hosts, and users. Performance Insights does not show OS process-level metrics like memory and CPU percentages. Enhanced Monitoring is required for OS-level process metrics. Reference: <https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_PerfInsights.Overview.ActiveSessions.html>
- **D.** Correct. Enhanced Monitoring provides an operating system process list with details for the processes running on your DB instance. The Process List view shows RDS child processes and their resource consumption, including CPU% and MEM% for each process. The console displays a maximum of 100 processes and threads, showing the top CPU consuming and memory consuming processes. This helps identify which processes are having the greatest impact on performance. Reference: <https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_Monitoring.OS.Viewing.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSOA-C03%2039ad946c%5D%20A%20CloudOps%20engineer%20is%20troubleshooting%20a%20performance%20issue%20o&exam=SOA-C03&question=39ad946c>)

</details>

## <a id="q-b48be614"></a>Question 9 · ID b48be614

*Domain: Security and Compliance*

A company uses Amazon CloudFront to deliver content for a web application. The company is experiencing an HTTP flood attack that is overwhelming the origin servers. A CloudOps engineer must implement a solution to automatically block source IP addresses that send more than 1000 requests within a 5-minute period. Which solution will meet this requirement?

- **A.** Configure CloudFront origin shield with request throttling enabled. Set the maximum concurrent connections to limit traffic from individual IP addresses.
- **B.** Enable AWS Shield Advanced on the CloudFront distribution. Configure automatic application layer DDoS mitigation with a request threshold of 1000 requests.
- **C.** Create an AWS Lambda function that analyzes CloudFront access logs every 5 minutes. Configure the function to update an AWS WAF IP set to block IP addresses that exceed 1000 requests.
- **D.** Create an AWS WAF rate-based rule with a limit of 1000 requests. Associate the rule with a web ACL and attach the web ACL to the CloudFront distribution.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Incorrect. CloudFront origin shield is a centralized caching layer that helps reduce the load on origins by consolidating requests. Origin shield does not provide IP-based rate limiting or request throttling capabilities. Origin shield is designed for caching efficiency, not DDoS protection or blocking malicious IP addresses. Reference: <https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/origin-shield.html>
- **B.** Incorrect. AWS Shield Advanced provides enhanced DDoS protection and automatic application layer mitigation capabilities. However, Shield Advanced automatic mitigation does not allow you to configure specific request thresholds like 1000 requests per 5 minutes. The automatic mitigation creates rules based on detected attack patterns, not predefined thresholds. Additionally, Shield Advanced requires a paid subscription. Reference: <https://docs.aws.amazon.com/waf/latest/developerguide/ddos-overview.html>
- **C.** Incorrect. You can create a Lambda function to analyze CloudFront access logs and update AWS WAF IP sets. However, this solution introduces latency because CloudFront access logs are not delivered in real time. Additionally, this approach requires managing custom code and infrastructure. AWS WAF rate-based rules provide this functionality natively with automatic blocking and unblocking of IP addresses. Reference: <https://docs.aws.amazon.com/waf/latest/developerguide/waf-rule-statement-type-rate-based.html>
- **D.** Correct. Rate-based rules in AWS WAF count incoming requests and automatically block source IP addresses when they exceed the configured threshold within a specified evaluation window. The default evaluation window is 5 minutes. When configured with a limit of 1000 requests, the rule will automatically block IP addresses that exceed this threshold, protecting the origin servers from HTTP flood attacks. This solution requires no manual intervention and integrates natively with CloudFront distributions. Reference: <https://docs.aws.amazon.com/waf/latest/developerguide/waf-rule-statement-type-rate-based.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSOA-C03%20b48be614%5D%20A%20company%20uses%20Amazon%20CloudFront%20to%20deliver%20content%20for%20a%20we&exam=SOA-C03&question=b48be614>)

</details>

## <a id="q-cdbb46b8"></a>Question 10 · ID cdbb46b8

*Domain: Security and Compliance*

A company uses Amazon RDS Proxy to pool and share database connections for an Amazon Aurora MySQL database. The company wants to implement automatic credential rotation for the application database user by using AWS Secrets Manager. Which rotation strategy should the CloudOps engineer configure to meet this requirement?

- **A.** Configure a custom Lambda rotation function to implement a multi-user rotation strategy with connection pooling support.
- **B.** Configure managed rotation by enabling the Manage master credentials in AWS Secrets Manager option on the Aurora cluster.
- **C.** Configure the alternating users rotation strategy. Create a superuser secret with admin credentials to clone the application user during rotation.
- **D.** Configure the single user rotation strategy. Associate the Lambda rotation function with the same VPC and security group as the database.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Incorrect. A custom multi-user rotation strategy is not required for RDS Proxy. RDS Proxy supports the standard single user rotation strategy that Secrets Manager provides. Creating a custom rotation function adds unnecessary complexity. The single user rotation strategy works correctly with RDS Proxy for application credential rotation. Reference: <https://docs.aws.amazon.com/secretsmanager/latest/userguide/rotate-secrets_turn-on-for-db.html>
- **B.** Incorrect. Managed rotation for RDS master credentials is designed specifically for master user passwords, not application database user credentials. Application users require Lambda-based rotation with the single user or alternating users strategy. Additionally, managed rotation manages the master user password, which is different from application-level database users. Reference: <https://docs.aws.amazon.com/secretsmanager/latest/userguide/rotate-secrets_managed.html>
- **C.** Incorrect. Amazon RDS Proxy does not support the alternating users rotation strategy. The alternating users strategy creates a second cloned user and alternates between them during rotation. This approach is not compatible with RDS Proxy. You must use the single user rotation strategy when using RDS Proxy. Reference: <https://docs.aws.amazon.com/secretsmanager/latest/userguide/rotate-secrets_turn-on-for-db.html>
- **D.** Correct. Amazon RDS Proxy does not support the alternating users rotation strategy. When using RDS Proxy, you must use the single user rotation strategy, which updates the credentials for one user in one secret. The single user strategy changes the password for the database user directly, and RDS Proxy will obtain the new credentials from the updated secret. Reference: <https://docs.aws.amazon.com/secretsmanager/latest/userguide/rotate-secrets_turn-on-for-db.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSOA-C03%20cdbb46b8%5D%20A%20company%20uses%20Amazon%20RDS%20Proxy%20to%20pool%20and%20share%20database%20c&exam=SOA-C03&question=cdbb46b8>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Amazon Web Services. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← AWS exams](../README.md) · [All exams](../../README.md)
