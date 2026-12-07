[← AWS exams](../README.md) · [All exams](../../README.md)

# AWS CLF-C02: Cloud Practitioner — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [20 more free questions and the full practice exam](<https://nex-arc-learning.com/aws/clf-c02>)

## <a id="q-bcba309e"></a>Question 1 · ID bcba309e

*Domain: Cloud Technology and Services*

A company archives large datasets that are retrieved only once or twice a year. On the rare occasion a dataset is needed, the team may require it back within minutes to a few hours. The company wants a low-cost archival storage class for this pattern. Which Amazon S3 storage class is MOST appropriate?

- **A.** Amazon S3 Glacier Deep Archive
- **B.** Amazon S3 Standard
- **C.** Amazon S3 Glacier Flexible Retrieval
- **D.** Amazon S3 Standard-Infrequent Access (S3 Standard-IA)

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Incorrect. S3 Glacier Deep Archive is the lowest-cost class for data accessed less than once a year, but its retrieval times are measured in many hours and cannot return data within minutes. Reference: <https://docs.aws.amazon.com/AmazonS3/latest/userguide/glacier-storage-classes.html>
- **B.** Incorrect. S3 Standard is built for frequently accessed data and is the most expensive option here, so it is not appropriate for data retrieved only once or twice a year. Reference: <https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-class-intro.html>
- **C.** Correct. S3 Glacier Flexible Retrieval is a low-cost archive class for data accessed once or twice a year, and it offers retrieval options ranging from minutes to several hours. Reference: <https://docs.aws.amazon.com/AmazonS3/latest/userguide/glacier-storage-classes.html>
- **D.** Incorrect. S3 Standard-IA is designed for infrequently accessed data that still requires immediate access, so it is more expensive than an archival class for data accessed only once or twice a year. Reference: <https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-class-intro.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BCLF-C02%20bcba309e%5D%20A%20company%20archives%20large%20datasets%20that%20are%20retrieved%20only%20on&exam=CLF-C02&question=bcba309e>)

</details>

## <a id="q-358208b1"></a>Question 2 · ID 358208b1

*Domain: Security and Compliance*

A security team is reviewing access controls for an Amazon RDS database deployment. They need to understand which security configurations are their responsibility versus AWS responsibility. Which combination of tasks is correctly assigned as the customer's responsibility?

- **A.** Configuring network isolation within VPCs and managing automatic failure detection mechanisms for RDS instances.
- **B.** Configuring security groups to control network access and using IAM policies to manage who can administer RDS resources.
- **C.** Implementing encryption algorithms in the RDS service and managing AWS KMS service availability across regions.
- **D.** Managing physical security of data centers and patching hypervisor software on database host servers.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Incorrect. While customers configure VPC network isolation, automatic failure detection is an AWS responsibility. Amazon RDS manages automatic failure detection and recovery for database instances as part of the managed service offering. Reference: <https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html>
- **B.** Correct. Customers are responsible for configuring AWS security groups to control IP addresses and EC2 instances that can connect to databases. Customers must also create IAM policies to determine who can manage RDS resources like creating, modifying, or deleting DB instances. Reference: <https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/UsingWithRDS.html>
- **C.** Incorrect. AWS implements and manages the encryption algorithms used by RDS, which uses the industry-standard AES-256 encryption. AWS is also responsible for KMS service availability. Customers choose to enable encryption and can select which KMS key to use. Reference: <https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Overview.Encryption.html>
- **D.** Incorrect. Physical security of data centers and hypervisor software patching are AWS responsibilities. Under the shared responsibility model, AWS manages the underlying infrastructure, including physical facilities and virtualization layer components. Reference: <https://aws.amazon.com/compliance/shared-responsibility-model/>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BCLF-C02%20358208b1%5D%20A%20security%20team%20is%20reviewing%20access%20controls%20for%20an%20Amazon%20R&exam=CLF-C02&question=358208b1>)

</details>

## <a id="q-3083c237"></a>Question 3 · ID 3083c237

*Domain: Security and Compliance*

A company is migrating from Amazon EC2-based applications to AWS Lambda. The operations team previously managed operating system patches on EC2 instances. How does the patching responsibility differ when using Lambda with managed runtimes compared to self-managed EC2 instances?

- **A.** AWS assumes responsibility for patching the operating system and managed runtimes, reducing the customer's operational burden
- **B.** Customers must use AWS Systems Manager Patch Manager to apply runtime patches to Lambda functions
- **C.** The patching responsibilities remain identical between Lambda and EC2 for compliance purposes
- **D.** Customers schedule maintenance windows for Lambda to apply security patches during low-traffic periods

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct. With Lambda, AWS handles managing and patching the underlying servers, operating systems, and networking. AWS manages the application platform where code runs, including patching and updating managed language runtimes. This shifts more responsibility to AWS compared to EC2 where customers patch guest operating systems.
- **B.** Incorrect. AWS Systems Manager Patch Manager is used for patching EC2 instances, not Lambda functions. AWS automatically manages runtime and OS patching for Lambda managed runtimes without customer intervention using patch management tools. Reference: <https://docs.aws.amazon.com/lambda/latest/dg/lambda-runtimes.html>
- **C.** Incorrect. The shared responsibility model differs significantly between Lambda and EC2. EC2 requires customers to manage guest OS patching, while Lambda shifts OS and runtime patching responsibilities to AWS. This difference is a key benefit of serverless computing. Reference: <https://aws.amazon.com/compliance/shared-responsibility-model/>
- **D.** Incorrect. Lambda does not require customers to schedule maintenance windows for patching. AWS automatically applies security patches and updates to managed runtimes without customer scheduling or intervention. Reference: <https://docs.aws.amazon.com/lambda/latest/dg/runtimes-update.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BCLF-C02%203083c237%5D%20A%20company%20is%20migrating%20from%20Amazon%20EC2-based%20applications%20to&exam=CLF-C02&question=3083c237>)

</details>

## <a id="q-cbc5aa35"></a>Question 4 · ID cbc5aa35

*Domain: Cloud Concepts*

A company needs to migrate 200 on-premises servers to AWS with minimal changes to the applications. The company wants to reduce the cutover time and automate the migration process. Which AWS service should the company use?

- **A.** AWS Application Migration Service
- **B.** AWS Transfer Family
- **C.** AWS DataSync
- **D.** AWS Database Migration Service (AWS DMS)

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct. AWS Application Migration Service (MGN) is a highly automated lift-and-shift (rehost) solution that simplifies, expedites, and reduces the cost of migrating applications to AWS. It automatically converts source servers from physical, virtual, or cloud infrastructure to run natively on AWS with minimal cutover windows measured in minutes. Reference: <https://docs.aws.amazon.com/mgn/latest/ug/what-is-application-migration-service.html>
- **B.** Incorrect. AWS Transfer Family is used for file transfer workflows using SFTP, FTPS, and FTP protocols. It does not provide server migration capabilities or automate the lift-and-shift process for on-premises servers to AWS. Reference: <https://docs.aws.amazon.com/transfer/latest/userguide/what-is-aws-transfer-family.html>
- **C.** Incorrect. AWS DataSync is a data transfer service that simplifies moving large amounts of data between on-premises storage and AWS storage services. It is not designed for migrating complete server workloads with their operating systems and applications. Reference: <https://docs.aws.amazon.com/datasync/latest/userguide/what-is-datasync.html>
- **D.** Incorrect. AWS DMS is designed specifically for migrating databases, not complete server workloads. While it supports database migration, it does not handle full server replication or application migration as required in this scenario. Reference: <https://docs.aws.amazon.com/dms/latest/userguide/Welcome.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BCLF-C02%20cbc5aa35%5D%20A%20company%20needs%20to%20migrate%20200%20on-premises%20servers%20to%20AWS%20wi&exam=CLF-C02&question=cbc5aa35>)

</details>

## <a id="q-8a7a8898"></a>Question 5 · ID 8a7a8898

*Domain: Cloud Technology and Services*

A developer updates an image file on an Amazon S3 origin that is used with an Amazon CloudFront distribution. Users continue to see the old version of the image when accessing the website. What explains this behavior?

- **A.** The CloudFront distribution must be recreated to serve updated content
- **B.** Amazon S3 replication delays prevent CloudFront from accessing new files
- **C.** CloudFront cannot detect changes to files stored in Amazon S3 buckets
- **D.** CloudFront edge locations are still serving the cached version before its TTL expires

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Incorrect. CloudFront distributions do not need to be recreated when origin content changes. The cached content will automatically refresh after the TTL expires, or you can use invalidation requests to remove content from edge caches before expiration. Reference: <https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Expiration.html>
- **B.** Incorrect. S3 replication is used for copying objects between buckets and does not affect how CloudFront serves cached content. The behavior is caused by edge locations serving cached content until the TTL expires. Reference: <https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Expiration.html>
- **C.** Incorrect. CloudFront can detect changes when it checks the origin after the cached content expires. The issue is that cached content at edge locations is served until the TTL expires, not that CloudFront cannot detect S3 changes. Reference: <https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Expiration.html>
- **D.** Correct. CloudFront typically serves a file from an edge location until the cache duration (TTL) passes and the file expires. By default, each file stays in an edge location for 24 hours before it expires. After expiration, CloudFront forwards the request to the origin to verify if the cache contains the latest version. Reference: <https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Expiration.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BCLF-C02%208a7a8898%5D%20A%20developer%20updates%20an%20image%20file%20on%20an%20Amazon%20S3%20origin%20tha&exam=CLF-C02&question=8a7a8898>)

</details>

## <a id="q-983157bd"></a>Question 6 · ID 983157bd

*Domain: Security and Compliance*

A company enabled MFA for their AWS account root user. The security team wants to ensure IAM users are also protected by MFA. Which statement accurately describes the relationship between root user MFA and IAM user MFA?

- **A.** IAM users share MFA devices registered to the root user
- **B.** MFA for IAM users is managed through the root user console
- **C.** IAM users have separate MFA configurations from the root user
- **D.** Enabling MFA for root user automatically enables it for IAM users

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Incorrect. IAM users cannot share MFA devices with the root user. Each user must type a valid code from their own registered device, and codes from another user's device cannot be used for authentication. Reference: <https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_mfa.html>
- **B.** Incorrect. While IAM administrators can enable MFA for IAM users, the configuration is separate from the root user's MFA setup. IAM users can also manage their own MFA devices if granted the appropriate permissions. Reference: <https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_mfa.html>
- **C.** Correct. When MFA is enabled for the root user, it affects only the root user credentials. IAM users in the account are distinct identities with their own credentials, and each identity has its own MFA configuration. MFA must be enabled separately for each IAM user. Reference: <https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_mfa.html>
- **D.** Incorrect. Enabling MFA for the root user does not automatically enable MFA for IAM users. Each IAM user has their own identity and credentials, requiring separate MFA configuration for each user. Reference: <https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_mfa.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BCLF-C02%20983157bd%5D%20A%20company%20enabled%20MFA%20for%20their%20AWS%20account%20root%20user.%20The%20s&exam=CLF-C02&question=983157bd>)

</details>

## <a id="q-e9ac8795"></a>Question 7 · ID e9ac8795

*Domain: Cloud Concepts*

An online retailer's web application experiences large, unpredictable traffic spikes during flash sales and is quiet overnight. The company uses AWS Auto Scaling to automatically add capacity when demand rises and remove it when demand falls. Which AWS Cloud advantage does this approach demonstrate?

- **A.** Disaster recovery
- **B.** Fault tolerance
- **C.** Elasticity
- **D.** Agility

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Incorrect. Disaster recovery focuses on restoring a workload after a major outage or event. Scaling capacity up and down to follow demand is a description of elasticity, not disaster recovery. Reference: <https://docs.aws.amazon.com/whitepapers/latest/disaster-recovery-workloads-on-aws/disaster-recovery-options-in-the-cloud.html>
- **B.** Incorrect. Fault tolerance is the ability of a workload to keep operating when individual components fail. Auto Scaling here is matching capacity to demand, not maintaining operation despite a component failure. Reference: <https://docs.aws.amazon.com/whitepapers/latest/aws-fault-isolation-boundaries/availability-zones.html>
- **C.** Correct. Elasticity is the ability to acquire resources as you need them and release them when you no longer need them. AWS Auto Scaling automatically adjusts capacity to match changing demand, which is exactly what elasticity describes. Reference: <https://docs.aws.amazon.com/whitepapers/latest/aws-overview/six-advantages-of-cloud-computing.html>
- **D.** Incorrect. Agility refers to being able to experiment, develop, and bring new ideas to market quickly. Automatically matching capacity to demand describes elasticity rather than the speed of innovation that agility provides. Reference: <https://docs.aws.amazon.com/whitepapers/latest/aws-overview/six-advantages-of-cloud-computing.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BCLF-C02%20e9ac8795%5D%20An%20online%20retailer's%20web%20application%20experiences%20large%2C%20unpr&exam=CLF-C02&question=e9ac8795>)

</details>

## <a id="q-221907fb"></a>Question 8 · ID 221907fb

*Domain: Cloud Technology and Services*

A company records customer service phone calls and wants to automatically convert the audio recordings into written text so analysts can review them. Which AWS service will meet this requirement?

- **A.** Amazon Transcribe
- **B.** Amazon Comprehend
- **C.** Amazon Polly
- **D.** Amazon Translate

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct. Amazon Transcribe uses machine learning to convert speech in audio files into written text. This capability is well suited for generating text transcripts of recorded customer service calls. Reference: <https://docs.aws.amazon.com/transcribe/latest/dg/what-is.html>
- **B.** Incorrect. Amazon Comprehend uses machine learning to find insights and relationships in text, such as sentiment and key phrases. It does not convert spoken audio into written text. Reference: <https://docs.aws.amazon.com/comprehend/latest/dg/what-is.html>
- **C.** Incorrect. Amazon Polly converts written text into lifelike speech. It performs the opposite task of what is described and cannot turn audio recordings into text. Reference: <https://docs.aws.amazon.com/polly/latest/dg/what-is.html>
- **D.** Incorrect. Amazon Translate provides machine translation of text from one language to another language. It does not convert audio recordings into text. Reference: <https://docs.aws.amazon.com/translate/latest/dg/what-is.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BCLF-C02%20221907fb%5D%20A%20company%20records%20customer%20service%20phone%20calls%20and%20wants%20to%20&exam=CLF-C02&question=221907fb>)

</details>

## <a id="q-6ae27c4e"></a>Question 9 · ID 6ae27c4e

*Domain: Cloud Technology and Services*

An operations team currently builds its environments by manually clicking through the console, which has led to inconsistent results and human error. The team wants to define its infrastructure as code so future deployments are repeatable and changes can be tracked and rolled back. Which AWS service supports this goal?

- **A.** AWS Management Console
- **B.** AWS CloudFormation
- **C.** AWS Trusted Advisor
- **D.** AWS Health Dashboard

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Incorrect. The console is the manual, point-and-click approach the team is trying to move away from; it does not provide code-based, version-controlled, repeatable provisioning. Reference: <https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/cloudformation-overview.html>
- **B.** Correct. CloudFormation treats infrastructure as code, so you can use version control with your templates to track exactly what changed and revert to a previous version when needed, enabling repeatable deployments. Reference: <https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html>
- **C.** Incorrect. Trusted Advisor offers best-practice recommendations across cost, performance, and security. It does not define infrastructure as code or provide repeatable provisioning. Reference: <https://docs.aws.amazon.com/awssupport/latest/user/trusted-advisor.html>
- **D.** Incorrect. The AWS Health Dashboard provides visibility into events that may affect your AWS resources and services. It does not provision infrastructure or support infrastructure as code. Reference: <https://docs.aws.amazon.com/health/latest/ug/aws-health-dashboard-status.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BCLF-C02%206ae27c4e%5D%20An%20operations%20team%20currently%20builds%20its%20environments%20by%20manu&exam=CLF-C02&question=6ae27c4e>)

</details>

## <a id="q-61a7526b"></a>Question 10 · ID 61a7526b

*Domain: Billing, Pricing, and Support*

An enterprise has negotiated custom pricing and contract terms directly with a third-party software vendor. The company wants to complete the purchase through one channel that places the cost on its AWS bill. Which AWS offering supports this requirement?

- **A.** AWS Marketplace
- **B.** AWS Cost Explorer
- **C.** AWS Pricing Calculator
- **D.** AWS License Manager

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct. AWS Marketplace supports custom, negotiated purchases between a buyer and a software vendor, and the resulting charges are consolidated onto the customer's AWS bill for streamlined procurement. Reference: <https://docs.aws.amazon.com/marketplace/latest/buyerguide/buyer-paying-for-products.html>
- **B.** Incorrect. AWS Cost Explorer helps customers visualize and analyze their AWS costs and usage over time. It is an analysis tool and cannot be used to procure third-party software. Reference: <https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html>
- **C.** Incorrect. AWS Pricing Calculator helps customers estimate the cost of AWS services before deployment. It does not process purchases of third-party software or place vendor charges on the AWS bill. Reference: <https://docs.aws.amazon.com/pricing-calculator/latest/userguide/what-is-pricing-calculator.html>
- **D.** Incorrect. AWS License Manager helps customers track and manage software licenses against agreed terms across AWS and on-premises environments. It does not serve as a purchasing channel for third-party software. Reference: <https://docs.aws.amazon.com/license-manager/latest/userguide/license-manager.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BCLF-C02%2061a7526b%5D%20An%20enterprise%20has%20negotiated%20custom%20pricing%20and%20contract%20ter&exam=CLF-C02&question=61a7526b>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Amazon Web Services. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← AWS exams](../README.md) · [All exams](../../README.md)
