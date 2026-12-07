[← AWS exams](../README.md) · [All exams](../../README.md)

# AWS SAA-C03: Solutions Architect – Associate — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [20 more free questions and the full practice exam](<https://nex-arc-learning.com/aws/saa-c03>)

## <a id="q-da7bb429"></a>Question 1 · ID da7bb429

*Domain: Design Resilient Architectures*

A photo-sharing application stores user uploads in an Amazon S3 bucket. Each time an object is uploaded, a function must generate a thumbnail. The processing takes only a few seconds, occurs sporadically throughout the day, and the company wants to pay only when processing actually runs. Which compute option will meet these requirements MOST cost-effectively?

- **A.** Use an Amazon EC2 Auto Scaling group that processes uploads as they arrive.
- **B.** Use AWS Batch to schedule recurring jobs that scan the bucket for new objects.
- **C.** Use AWS Lambda invoked by Amazon S3 event notifications to generate the thumbnails.
- **D.** Use AWS Fargate tasks that run continuously and poll the S3 bucket for new objects.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Incorrect. An Auto Scaling group keeps at least one EC2 instance running and requires server management, so it is not the most cost-effective fit for brief, infrequent tasks. Reference: <https://docs.aws.amazon.com/autoscaling/ec2/userguide/auto-scaling-groups.html>
- **B.** Incorrect. AWS Batch is designed for batch jobs rather than near-real-time, event-driven processing of individual uploads, and scheduled scans add latency and cost. Reference: <https://docs.aws.amazon.com/batch/latest/userguide/what-is-batch.html>
- **C.** Correct. Lambda is event-driven, runs short stateless tasks, scales automatically, and charges only for the compute time used, which fits sporadic, few-second thumbnail generation. Reference: <https://docs.aws.amazon.com/lambda/latest/dg/with-s3.html>
- **D.** Incorrect. Continuously running Fargate tasks would incur cost during idle periods and represent over-provisioning for short, sporadic work. Reference: <https://docs.aws.amazon.com/AmazonECS/latest/developerguide/AWS_Fargate.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSAA-C03%20da7bb429%5D%20A%20photo-sharing%20application%20stores%20user%20uploads%20in%20an%20Amazon&exam=SAA-C03&question=da7bb429>)

</details>

## <a id="q-c65d0373"></a>Question 2 · ID c65d0373

*Domain: Design High-Performing Architectures*

A company uses Amazon Redshift for its data warehouse. The analytics team reports that queries joining a large fact table (500 million rows) with a small dimension table (5,000 rows) are performing slowly. Both tables currently use EVEN distribution. A solutions architect needs to optimize the query performance. Which combination of distribution styles should the solutions architect implement?

- **A.** Use ALL distribution for both the fact table and the dimension table to ensure all data is available on every node.
- **B.** Use EVEN distribution for the fact table and use KEY distribution for the dimension table on the join column.
- **C.** Use KEY distribution for the fact table on the join column and use ALL distribution for the dimension table.
- **D.** Use KEY distribution for both tables on different columns to spread data evenly across slices.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Incorrect. ALL distribution copies the entire table to every node. Applying this to a 500 million row fact table would consume enormous storage across all nodes and significantly increase data loading times. ALL distribution should only be used for small tables. Reference: <https://docs.aws.amazon.com/redshift/latest/dg/c_best-practices-best-dist-key.html>
- **B.** Incorrect. EVEN distribution for the fact table does not optimize for joins because matching rows are not co-located. KEY distribution on the small dimension table would spread its few rows across nodes without benefit. This would still require significant data redistribution during joins. Reference: <https://docs.aws.amazon.com/redshift/latest/dg/c_best-practices-best-dist-key.html>
- **C.** Correct. KEY distribution on the fact table's join column co-locates rows with the same join key on the same slice, reducing data movement. ALL distribution on the small dimension table replicates it to every node, eliminating the need for data redistribution during joins. This combination minimizes network traffic and improves join performance. Reference: <https://docs.aws.amazon.com/redshift/latest/dg/c_best-practices-best-dist-key.html>
- **D.** Incorrect. Using KEY distribution on different columns for joined tables would not co-locate matching rows on the same slices. This would result in data redistribution during joins, negating the performance benefit of KEY distribution. Reference: <https://docs.aws.amazon.com/redshift/latest/dg/c_best-practices-best-dist-key.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSAA-C03%20c65d0373%5D%20A%20company%20uses%20Amazon%20Redshift%20for%20its%20data%20warehouse.%20The%20a&exam=SAA-C03&question=c65d0373>)

</details>

## <a id="q-c4c8dc0f"></a>Question 3 · ID c4c8dc0f

*Domain: Design High-Performing Architectures*

A company is running a data warehouse application on Amazon EC2 that performs large sequential read and write operations on cold data that is accessed approximately once per month. The workload does not require high IOPS or low latency. The company needs 8 TB of storage capacity and wants to minimize storage costs. Which Amazon EBS volume type is the MOST cost-effective for this workload?

- **A.** General Purpose SSD (gp3)
- **B.** Cold HDD (sc1)
- **C.** Throughput Optimized HDD (st1)
- **D.** General Purpose SSD (gp2)

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Incorrect. gp3 volumes are SSD-backed and optimized for workloads requiring balanced price and performance with IOPS as the primary attribute. For infrequently accessed data with large sequential I/O that does not require low latency, gp3 would be more expensive than HDD-backed options. Reference: <https://docs.aws.amazon.com/ebs/latest/userguide/general-purpose.html>
- **B.** Correct. sc1 volumes provide the lowest cost per GB of all EBS volume types and are designed for less frequently accessed workloads with large, cold datasets. For workloads with infrequent access patterns that perform large sequential I/O and do not require high IOPS or low latency, sc1 is the most cost-effective option. Reference: <https://docs.aws.amazon.com/ebs/latest/userguide/hdd-vols.html>
- **C.** Incorrect. While st1 is also HDD-backed and suitable for sequential workloads, it is designed for frequently accessed data. sc1 provides lower cost per GB and is more appropriate for data accessed only once per month. Reference: <https://docs.aws.amazon.com/ebs/latest/userguide/hdd-vols.html>
- **D.** Incorrect. gp2 volumes are SSD-backed and more expensive per GB than HDD options. For infrequently accessed cold data with sequential I/O patterns that do not require low latency or high IOPS, gp2 would not be cost-effective. Reference: <https://docs.aws.amazon.com/ebs/latest/userguide/general-purpose.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSAA-C03%20c4c8dc0f%5D%20A%20company%20is%20running%20a%20data%20warehouse%20application%20on%20Amazon%20&exam=SAA-C03&question=c4c8dc0f>)

</details>

## <a id="q-c96fdf9d"></a>Question 4 · ID c96fdf9d

*Domain: Design Secure Architectures*

A company stores application configuration data in AWS Systems Manager Parameter Store and database credentials in AWS Secrets Manager. The application development team wants to simplify their code by using a single API to retrieve both configuration data and database credentials. Which approach meets this requirement?

- **A.** Reference the Secrets Manager secrets from Parameter Store using the /aws/reference/secretsmanager/ prefix and retrieve all values using the Parameter Store GetParameter API.
- **B.** Store both configuration data and database credentials in Parameter Store SecureString parameters and use the GetParameters API for batch retrieval of all values.
- **C.** Create an AWS Lambda function that retrieves values from both services and exposes them through a single Amazon API Gateway endpoint for simplified application access.
- **D.** Store both configuration data and database credentials in AWS Secrets Manager and retrieve all values using the Secrets Manager GetSecretValue API for unified access.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct. Parameter Store is integrated with Secrets Manager so that you can retrieve Secrets Manager secrets when using other AWS services that already support references to Parameter Store parameters. By using the /aws/reference/secretsmanager/ prefix, you can retrieve secrets from Secrets Manager through the Parameter Store GetParameter API, providing a unified access pattern. Reference: <https://docs.aws.amazon.com/systems-manager/latest/userguide/integration-ps-secretsmanager.html>
- **B.** Incorrect. Parameter Store does not provide automatic rotation services for stored secrets. For database credentials that require rotation, AWS recommends using Secrets Manager. SecureString parameters are suitable for sensitive data but lack the rotation lifecycle management that Secrets Manager provides. Reference: <https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html>
- **C.** Incorrect. This approach introduces unnecessary complexity and additional components to manage. The native integration between Parameter Store and Secrets Manager allows applications to retrieve both configuration data and secrets using the Parameter Store API without custom code or additional infrastructure. Reference: <https://docs.aws.amazon.com/systems-manager/latest/userguide/integration-ps-secretsmanager.html>
- **D.** Incorrect. While this approach provides a single API, Secrets Manager is designed specifically for sensitive credentials and incurs additional costs compared to Parameter Store for non-sensitive configuration data. AWS recommends using Parameter Store for non-sensitive configuration data that doesn't require frequent rotation. Reference: <https://docs.aws.amazon.com/secretsmanager/latest/userguide/integrating_parameterstore.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSAA-C03%20c96fdf9d%5D%20A%20company%20stores%20application%20configuration%20data%20in%20AWS%20Syste&exam=SAA-C03&question=c96fdf9d>)

</details>

## <a id="q-515615ff"></a>Question 5 · ID 515615ff

*Domain: Design Cost-Optimized Architectures*

A company runs a document management system on Amazon EC2 instances that stores files on Amazon EFS. Analysis shows that 85% of files are rarely accessed after the first month but must remain immediately available when requested. The remaining 15% of files are accessed daily. A solutions architect needs to reduce storage costs while maintaining immediate file accessibility. Which solution meets these requirements?

- **A.** Configure an EFS lifecycle policy with a Transition into IA setting of 30 days. Set Transition into Standard to On first access to move files back when accessed.
- **B.** Configure an EFS lifecycle policy with a Transition into Archive setting of 30 days. Set Transition into Standard to None to keep files in the Archive storage class.
- **C.** Configure an EFS lifecycle policy with a Transition into IA setting of 30 days. Set Transition into Standard to None to keep files in the IA storage class after access.
- **D.** Configure the EFS file system to use One Zone storage class with a lifecycle policy Transition into IA setting of 30 days and Transition into Standard to On first access.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Incorrect. While this configuration enables EFS Intelligent-Tiering and moves infrequently accessed files to IA, setting Transition into Standard to On first access would move files back to Standard storage whenever they are accessed. This could increase costs through repeated tiering charges if files are occasionally accessed but not daily, making it less cost-effective for this scenario. Reference: <https://docs.aws.amazon.com/efs/latest/ug/lifecycle-management-efs.html>
- **B.** Incorrect. Files cannot transition directly to Archive storage class without first transitioning to IA storage. The TransitionToArchive policy must be set to a value later than or equal to the TransitionToIA value. Additionally, Archive is optimized for files accessed a few times per year or less, not for files that must be immediately available. Reference: <https://docs.aws.amazon.com/efs/latest/ug/lifecycle-management-efs.html>
- **C.** Correct. This configuration automatically moves files that have not been accessed for 30 days to the EFS Infrequent Access (IA) storage class, which offers storage prices up to 95% lower than EFS Standard. Setting Transition into Standard to None keeps files in IA even when accessed, avoiding repeated tiering charges for occasional access patterns. Files remain immediately accessible in the IA storage class with low double-digit millisecond latencies. Reference: <https://docs.aws.amazon.com/efs/latest/ug/lifecycle-management-efs.html>
- **D.** Incorrect. While One Zone with IA lifecycle management can reduce costs, this option unnecessarily reduces availability by using single-AZ storage when the scenario does not indicate that reduced durability is acceptable. Additionally, using On first access would cause repeated tiering for occasionally accessed files. One Zone is best for workloads that do not require Multi-AZ resilience. Reference: <https://docs.aws.amazon.com/efs/latest/ug/storage-classes.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSAA-C03%20515615ff%5D%20A%20company%20runs%20a%20document%20management%20system%20on%20Amazon%20EC2%20in&exam=SAA-C03&question=515615ff>)

</details>

## <a id="q-0797279a"></a>Question 6 · ID 0797279a

*Domain: Design Cost-Optimized Architectures*

A company has multiple Amazon RDS for MySQL databases in the same AWS Region with varying instance sizes in the db.r5 instance family. The company purchased Reserved Instances for db.r5.xlarge instances but now needs to scale some databases to db.r5.2xlarge instances. The solutions architect needs to ensure the Reserved Instance discounts continue to apply after the scaling operation. What should the solutions architect do?

- **A.** Contact AWS Support to transfer the Reserved Instance capacity from db.r5.xlarge to db.r5.2xlarge instances.
- **B.** Purchase new Reserved Instances for db.r5.2xlarge instances and sell the existing db.r5.xlarge Reserved Instances on the Reserved Instance Marketplace.
- **C.** Scale the databases as needed because RDS Reserved Instances for MySQL provide size flexibility within the same instance family and Region.
- **D.** Modify the existing Reserved Instances to change the instance class from db.r5.xlarge to db.r5.2xlarge before scaling the databases.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Incorrect. Contacting AWS Support to transfer capacity is not required. RDS Reserved Instances for MySQL automatically provide size flexibility within the instance family, and the billing system applies discounts based on normalized units across all instance sizes in the family. Reference: <https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_WorkingWithReservedDBInstances.html>
- **B.** Incorrect. This approach is unnecessary because RDS Reserved Instances for MySQL offer size flexibility within the instance family. The existing Reserved Instance discounts will automatically apply to the larger instance sizes using normalized units. Reference: <https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_WorkingWithReservedDBInstances.html>
- **C.** Correct. Amazon RDS Reserved Instances for MySQL provide instance size flexibility, meaning the discounted rate automatically applies to usage of any size within the same DB instance family using the same database engine in the same Region. The Reserved Instance discount is applied based on normalized units, allowing seamless scaling within the instance family. Reference: <https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_WorkingWithReservedDBInstances.html>
- **D.** Incorrect. RDS Reserved Instances cannot be modified to change the instance class after purchase. However, this action is unnecessary because MySQL RDS Reserved Instances provide automatic size flexibility within the same instance family. Reference: <https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_WorkingWithReservedDBInstances.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSAA-C03%200797279a%5D%20A%20company%20has%20multiple%20Amazon%20RDS%20for%20MySQL%20databases%20in%20the&exam=SAA-C03&question=0797279a>)

</details>

## <a id="q-9fc969e2"></a>Question 7 · ID 9fc969e2

*Domain: Design Secure Architectures*

A company deploys a containerized web application on Amazon ECS with AWS Fargate behind an Application Load Balancer. Users reach the application through the company's custom domain over HTTPS, and the security team requires AWS to manage and automatically renew the public certificate presented to clients so that it never expires unexpectedly. Which AWS service should the solutions architect use to meet this requirement?

- **A.** Use AWS WAF to terminate TLS at the load balancer by supplying a managed public certificate.
- **B.** Use AWS Key Management Service (AWS KMS) to generate a data key and attach it to the load balancer HTTPS listener.
- **C.** Use AWS Certificate Manager (ACM) to provision the public certificate and attach it to the load balancer HTTPS listener.
- **D.** Use AWS Systems Manager Parameter Store to hold an imported certificate and renew it on the listener automatically.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Incorrect. AWS WAF inspects and filters web requests to protect against threats such as SQL injection. It does not supply TLS certificates or terminate HTTPS connections at the load balancer. Reference: <https://docs.aws.amazon.com/waf/latest/developerguide/what-is-aws-waf.html>
- **B.** Incorrect. KMS generates and manages encryption keys for data at rest and envelope encryption. It does not produce TLS certificates and cannot be attached to an HTTPS listener to encrypt traffic in transit. Reference: <https://docs.aws.amazon.com/kms/latest/developerguide/overview.html>
- **C.** Correct. ACM provisions public TLS certificates, integrates with the Application Load Balancer HTTPS listener, and renews eligible certificates automatically, which prevents unexpected expiration for the custom domain. Reference: <https://docs.aws.amazon.com/acm/latest/userguide/managed-renewal.html>
- **D.** Incorrect. Parameter Store holds configuration data and secrets, but it does not issue public TLS certificates or automatically renew certificates on a load balancer listener. Reference: <https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSAA-C03%209fc969e2%5D%20A%20company%20deploys%20a%20containerized%20web%20application%20on%20Amazon%20&exam=SAA-C03&question=9fc969e2>)

</details>

## <a id="q-8e32eaaa"></a>Question 8 · ID 8e32eaaa

*Domain: Design Secure Architectures*

A company runs a multi-tier web application with an Amazon CloudFront distribution in front of an Application Load Balancer. The security team wants to implement defense-in-depth protection using AWS WAF. They need to protect against common web exploits at the edge while ensuring that any requests bypassing CloudFront are also filtered at the regional level. What is the recommended approach to meet this requirement?

- **A.** Create a single regional web ACL in the us-east-1 Region and associate it with both the CloudFront distribution and the Application Load Balancer to maintain consistent security policies.
- **B.** Use AWS Firewall Manager to create a single security policy that deploys identical web ACL rules to both CloudFront and ALB. Configure the policy scope to include all Regions where resources exist.
- **C.** Create a global web ACL in the us-east-1 Region and associate it with the CloudFront distribution. Create a separate regional web ACL in the ALB Region and associate it with the ALB. Use similar managed rule groups in both web ACLs.
- **D.** Subscribe to AWS Shield Advanced and enable the automatic application layer DDoS mitigation feature. Shield Advanced will automatically create and manage web ACLs for both CloudFront and ALB.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Incorrect. A web ACL associated with CloudFront cannot be associated with regional resources like ALB. CloudFront requires a web ACL with global scope (us-east-1), while ALB requires a regional web ACL in the same Region as the ALB. Each resource type needs its own web ACL. Reference: <https://docs.aws.amazon.com/waf/latest/developerguide/classic-web-acl-associating-cloudfront-distribution.html>
- **B.** Incorrect. While Firewall Manager can manage WAF policies across accounts and resources, it still creates separate web ACLs for CloudFront (global) and regional resources. A single policy cannot deploy the exact same web ACL to both resource types due to scope differences. Reference: <https://docs.aws.amazon.com/waf/latest/developerguide/what-is-aws-waf.html>
- **C.** Correct. CloudFront requires a web ACL created in the us-east-1 Region (global scope), while ALB requires a regional web ACL in the same Region as the ALB. Creating separate web ACLs for each resource type provides defense-in-depth by filtering traffic at both the edge and regional layers. Reference: <https://docs.aws.amazon.com/waf/latest/APIReference/Welcome.html>
- **D.** Incorrect. While Shield Advanced provides DDoS protection and integrates with AWS WAF, it does not automatically create web ACLs for all resources. Web ACLs still need to be created and associated manually or through Firewall Manager policies. Shield Advanced adds a rule group to existing web ACLs. Reference: <https://docs.aws.amazon.com/waf/latest/developerguide/ddos-advanced-summary-capabilities.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSAA-C03%208e32eaaa%5D%20A%20company%20runs%20a%20multi-tier%20web%20application%20with%20an%20Amazon%20C&exam=SAA-C03&question=8e32eaaa>)

</details>

## <a id="q-059ea667"></a>Question 9 · ID 059ea667

*Domain: Design Resilient Architectures*

A company runs an internal reporting application on Amazon EC2 instances backed by an Amazon Aurora MySQL DB cluster in a single AWS Region. The application is not business critical, and management has approved a recovery time objective (RTO) of 18 hours and a recovery point objective (RPO) of 6 hours. The company wants to spend as little as possible to maintain a disaster recovery (DR) site in a second Region. Which solution will meet these requirements MOST cost-effectively?

- **A.** Provision a full-scale copy of the EC2 instances and Aurora cluster in the second Region and actively serve user traffic from both Regions at the same time.
- **B.** Use AWS Backup to schedule backups of the EC2 instances and the Aurora cluster and copy them to the second Region. Restore the resources in that Region only when a disaster occurs.
- **C.** Replicate the Aurora cluster to the second Region and keep a reduced fleet of EC2 instances running continuously behind a load balancer so traffic can be served immediately.
- **D.** Continuously replicate Aurora data to the second Region and prepare EC2 AMIs there, but keep all application instances turned off until a failover is required.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Incorrect. This describes a multi-site active-active strategy, which provides near-zero RTO and RPO but is the most expensive option. It far exceeds the modest recovery objectives and contradicts the goal of minimizing cost. Reference: <https://docs.aws.amazon.com/whitepapers/latest/disaster-recovery-workloads-on-aws/disaster-recovery-options-in-the-cloud.html>
- **B.** Correct. The 18-hour RTO and 6-hour RPO are generous enough for a backup and restore strategy, which is the lowest-cost DR approach because no compute or database resources run in the DR Region until a disaster is declared. AWS Backup can centrally schedule backups of both the EC2 instances and the Aurora cluster and copy them to a second Region. Reference: <https://docs.aws.amazon.com/whitepapers/latest/disaster-recovery-workloads-on-aws/disaster-recovery-options-in-the-cloud.html>
- **C.** Incorrect. This describes a warm standby strategy, which keeps scaled-down resources always running and therefore costs more than necessary for an 18-hour RTO. A warm standby is appropriate when the RTO is measured in minutes, not hours. Reference: <https://docs.aws.amazon.com/whitepapers/latest/disaster-recovery-workloads-on-aws/disaster-recovery-options-in-the-cloud.html>
- **D.** Incorrect. This describes a pilot light strategy, which continuously runs the replicated database and so costs more than backup and restore. It is suited to an RTO of tens of minutes, which is unnecessary given the approved 18-hour RTO. Reference: <https://docs.aws.amazon.com/whitepapers/latest/disaster-recovery-workloads-on-aws/disaster-recovery-options-in-the-cloud.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSAA-C03%20059ea667%5D%20A%20company%20runs%20an%20internal%20reporting%20application%20on%20Amazon%20E&exam=SAA-C03&question=059ea667>)

</details>

## <a id="q-70fe93e4"></a>Question 10 · ID 70fe93e4

*Domain: Design Resilient Architectures*

A financial services company runs a critical production database on Amazon RDS for MySQL with Multi-AZ deployment in a single AWS Region. During a recent Availability Zone failure, the application experienced connection errors for approximately 90 seconds before resuming normal operations. The company wants to reduce application downtime during future failover events. Which approach should a solutions architect recommend to minimize connection disruption during failover?

- **A.** Increase the storage IOPS for the RDS instance to improve failover performance and reduce switchover time.
- **B.** Convert the RDS instance to a Single-AZ deployment with automated backups enabled for faster recovery.
- **C.** Add multiple read replicas across different Availability Zones to automatically handle failover traffic.
- **D.** Configure the application to use Amazon RDS Proxy in front of the Multi-AZ RDS database instance.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Incorrect. Increasing storage IOPS improves read/write performance but does not directly reduce failover time. Failover time is primarily affected by DNS propagation and database recovery, not storage performance. Reference: <https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.html>
- **B.** Incorrect. A Single-AZ deployment does not provide automatic failover capability. If the instance fails, it must be manually recovered from a backup, which takes significantly longer than Multi-AZ failover. This approach reduces availability rather than improving it. Reference: <https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.html>
- **C.** Incorrect. Read replicas do not automatically handle failover for write traffic. Read replicas use asynchronous replication and require manual promotion to become a primary instance. They complement Multi-AZ but do not replace its automatic failover functionality. Reference: <https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ReadRepl.html>
- **D.** Correct. RDS Proxy continuously monitors both the primary and standby instances, allowing it to bypass DNS propagation delays during failover. RDS Proxy eliminates the typical 35 seconds of DNS propagation delay and provides faster failover response for client applications, reducing overall downtime during failover events. Reference: <https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/rds-proxy.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSAA-C03%2070fe93e4%5D%20A%20financial%20services%20company%20runs%20a%20critical%20production%20data&exam=SAA-C03&question=70fe93e4>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Amazon Web Services. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← AWS exams](../README.md) · [All exams](../../README.md)
