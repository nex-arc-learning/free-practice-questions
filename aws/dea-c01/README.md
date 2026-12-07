[← AWS exams](../README.md) · [All exams](../../README.md)

# AWS DEA-C01: Data Engineer – Associate — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [20 more free questions and the full practice exam](<https://nex-arc-learning.com/aws/dea-c01>)

## <a id="q-22d9ac69"></a>Question 1 · ID 22d9ac69

*Domain: Data Ingestion and Transformation*

A data engineer is submitting a Spark application to an Amazon EMR cluster. The application needs to be highly available and continue running even if the machine submitting the job terminates. The driver program performs significant computation and needs 8GB of memory. Which spark-submit configuration should the data engineer use?

- **A.** Use --deploy-mode cluster with --driver-memory 8g to run the driver on the cluster and allocate sufficient memory for driver computations.
- **B.** Use --deploy-mode cluster with --executor-memory 8g to run the driver on the cluster with sufficient memory for computations.
- **C.** Use --master yarn-cluster with --conf spark.driver.memory=8g and rely on YARN to manage driver placement automatically.
- **D.** Use --deploy-mode client with --driver-memory 8g to keep the driver close to the data and allocate sufficient memory for driver computations.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct. In cluster mode, the driver runs inside the EMR cluster on the YARN ApplicationMaster, providing fault tolerance since the driver continues running even if the submitting machine terminates. The --driver-memory option in cluster mode allows you to specify the memory allocated to the driver program. Reference: <https://aws.amazon.com/blogs/big-data/submitting-user-applications-with-spark-submit/>
- **B.** Incorrect. The --executor-memory option configures memory for executor processes, not the driver. To allocate 8GB to the driver in cluster mode, you must use --driver-memory 8g. Executor memory is separate from driver memory configuration. Reference: <https://docs.aws.amazon.com/emr/latest/ReleaseGuide/emr-spark-submit-step.html>
- **C.** Incorrect. The --master yarn-cluster syntax is deprecated. Modern Spark uses --master yarn combined with --deploy-mode cluster. While spark.driver.memory configuration works, the preferred approach is using the --driver-memory flag directly with spark-submit. Reference: <https://docs.aws.amazon.com/emr/latest/ReleaseGuide/emr-spark-configure.html>
- **D.** Incorrect. In client mode, the driver runs on the machine that submitted the job (outside the cluster). If that machine terminates, the Spark application fails. Client mode does not provide the high availability required when the submitting machine might terminate. Reference: <https://aws.amazon.com/blogs/big-data/submitting-user-applications-with-spark-submit/>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDEA-C01%2022d9ac69%5D%20A%20data%20engineer%20is%20submitting%20a%20Spark%20application%20to%20an%20Amaz&exam=DEA-C01&question=22d9ac69>)

</details>

## <a id="q-c4a2bcff"></a>Question 2 · ID c4a2bcff

*Domain: Data Ingestion and Transformation*

A company runs an Amazon MWAA environment with Apache Airflow to orchestrate ETL workflows that submit long-running jobs to Amazon EMR and AWS Glue. Data engineers notice that worker slots are frequently exhausted because sensors and operators wait idle for these external jobs to complete. The team needs to optimize resource utilization without increasing the environment size. Which solution best addresses this requirement?

- **A.** Increase the celery.worker\_concurrency configuration parameter to allow each worker to handle more concurrent tasks while waiting for external jobs.
- **B.** Implement deferrable operators by setting deferrable=True on supported AWS operators, allowing tasks to release worker slots while the triggerer component monitors job completion.
- **C.** Configure sensors with mode='reschedule' to periodically release worker slots and reschedule the sensor task at fixed intervals until the condition is met.
- **D.** Split the long-running jobs into multiple smaller tasks within the DAG and use task pools to limit the number of concurrent tasks waiting for external systems.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Incorrect. Increasing worker\_concurrency allows more tasks per worker but does not solve the fundamental problem of idle tasks consuming slots while waiting. The tasks would still occupy slots even if there are more slots available, potentially leading to memory issues on workers. Reference: <https://docs.aws.amazon.com/mwaa/latest/userguide/what-is-mwaa.html>
- **B.** Correct. Deferrable operators can suspend themselves and free up worker slots while waiting for external jobs to complete. The triggerer component asynchronously monitors the deferred tasks and resumes them when conditions are met. This significantly improves resource utilization for long-running external jobs without needing additional workers. Reference: <https://aws.amazon.com/blogs/big-data/introducing-amazon-mwaa-support-for-apache-airflow-version-2-7-2-and-deferrable-operators/>
- **C.** Incorrect. While reschedule mode is better than the default poke mode for sensors, it only works at fixed intervals and still periodically consumes worker slots. Deferrable operators provide a more efficient solution by completely offloading the waiting to the triggerer component and only resuming when the condition is actually met. Reference: <https://aws.amazon.com/blogs/big-data/introducing-amazon-mwaa-support-for-apache-airflow-version-2-7-2-and-deferrable-operators/>
- **D.** Incorrect. Splitting jobs and using pools can help manage concurrency but does not address the core issue of idle tasks consuming worker slots while waiting. Pools limit parallelism but do not free resources when tasks are waiting idle for external systems to complete. Reference: <https://docs.aws.amazon.com/mwaa/latest/userguide/what-is-mwaa.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDEA-C01%20c4a2bcff%5D%20A%20company%20runs%20an%20Amazon%20MWAA%20environment%20with%20Apache%20Airflo&exam=DEA-C01&question=c4a2bcff>)

</details>

## <a id="q-0256f83b"></a>Question 3 · ID 0256f83b

*Domain: Data Security and Governance*

A financial services company uses AWS Glue ETL jobs to process transaction data containing phone numbers. The company requires the phone numbers to be partially masked for display in reports, showing only the last 4 digits while masking the rest with '\#' characters. The data engineer needs to implement this using AWS Glue Studio. Which configuration correctly implements this partial masking requirement?

- **A.** In the Detect PII transform, select PHONE\_NUMBER as the entity type. Choose REDACT as the action and specify '\#\#\#\#-\#\#\#-' as the replacement text to preserve the last 4 digits.
- **B.** In the Detect PII transform, select PHONE\_NUMBER as the entity type. Choose PARTIAL\_REDACT as the action and configure actionOptions with numRightCharsToExclude set to 4 and redactChar set to '\#'.
- **C.** In the Detect PII transform, select PHONE\_NUMBER as the entity type. Choose PARTIAL\_REDACT as the action and configure actionOptions with numLeftCharsToExclude set to 4 and redactChar set to '\#'.
- **D.** In the Detect PII transform, select PHONE\_NUMBER as the entity type. Choose SHA256\_HASH as the action and use a regex pattern to exclude the last 4 characters from hashing.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Incorrect. The REDACT action replaces the entire detected entity with the specified replacement text. It does not dynamically preserve portions of the original value based on position. Using a static replacement string would result in all phone numbers displaying the same masked value regardless of their actual last 4 digits. Reference: <https://docs.aws.amazon.com/glue/latest/dg/detect-PII.html>
- **B.** Correct. The PARTIAL\_REDACT action in AWS Glue allows masking of detected sensitive data while preserving specified portions. The numRightCharsToExclude parameter leaves the specified number of characters on the right side unmasked, and redactChar specifies the masking character. This configuration masks all characters except the last 4 digits, meeting the requirement. Reference: <https://docs.aws.amazon.com/glue/latest/dg/sensitive-data-fine-grained-actions.html>
- **C.** Incorrect. The numLeftCharsToExclude parameter preserves characters on the left side of the detected value, not the right side. This configuration would show the first 4 characters (typically the area code) instead of the last 4 digits, which does not meet the requirement to display only the last 4 digits. Reference: <https://docs.aws.amazon.com/glue/latest/dg/sensitive-data-fine-grained-actions.html>
- **D.** Incorrect. The SHA256\_HASH action hashes the entire detected entity value and does not support partial hashing or excluding characters. It replaces the sensitive data with a cryptographic hash of the complete value. Partial masking requires the PARTIAL\_REDACT action, not SHA256\_HASH. Reference: <https://docs.aws.amazon.com/glue/latest/dg/aws-glue-api-sensitive-data-example.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDEA-C01%200256f83b%5D%20A%20financial%20services%20company%20uses%20AWS%20Glue%20ETL%20jobs%20to%20proce&exam=DEA-C01&question=0256f83b>)

</details>

## <a id="q-7c713dc3"></a>Question 4 · ID 7c713dc3

*Domain: Data Operations and Support*

A retail analytics team creates calculated fields in Amazon QuickSight to analyze sales performance. The team needs to create a calculated field that shows profit margin calculated as (Revenue - Cost) / Revenue for each product. The dataset uses SPICE storage and contains 50 million rows. The team wants to optimize dashboard performance by reducing runtime calculations. How should the data engineer create this calculated field to achieve the best performance?

- **A.** Create the calculated field during the data preparation phase in the dataset editor using the formula (Revenue - Cost) / Revenue so that QuickSight materializes the result in SPICE.
- **B.** Create the calculated field in the analysis using the formula (Revenue - Cost) / Revenue and set the aggregation to average when adding it to visuals.
- **C.** Create the calculated field in the analysis using the formula sum(Revenue - Cost) / sum(Revenue) to aggregate the profit margin at the visual level.
- **D.** Create the calculated field in the data source using a SQL view before importing into QuickSight to compute the profit margin at the database level.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct. Calculated fields created during the data preparation phase that operate at the row level (scalar calculations without aggregation functions) are materialized and stored in SPICE. This precomputes the values during data ingestion rather than at query time, improving dashboard performance. The profit margin formula is a row-level calculation that qualifies for materialization. Reference: <https://docs.aws.amazon.com/quicksight/latest/user/adding-a-calculated-field-analysis.html>
- **B.** Incorrect. Calculated fields added in an analysis are only available in that analysis and are not shared across other analyses using the dataset. For best performance with a large SPICE dataset, the field should be created during data preparation so it can be materialized. Reference: <https://docs.aws.amazon.com/quicksight/latest/user/adding-a-calculated-field-analysis.html>
- **C.** Incorrect. Creating calculated fields in the analysis makes them available only in that specific analysis, not across all analyses using the dataset. Additionally, calculated fields with aggregation functions like sum() cannot be materialized in SPICE and are computed at runtime during visual rendering. Reference: <https://docs.aws.amazon.com/quicksight/latest/user/adding-a-calculated-field-analysis.html>
- **D.** Incorrect. While computing in the source database is valid, it requires maintaining database objects outside QuickSight and would require database access to modify calculations. Creating row-level calculated fields during data preparation in QuickSight achieves the same materialization benefit without external dependencies. Reference: <https://docs.aws.amazon.com/quicksight/latest/user/adding-a-calculated-field-analysis.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDEA-C01%207c713dc3%5D%20A%20retail%20analytics%20team%20creates%20calculated%20fields%20in%20Amazon%20&exam=DEA-C01&question=7c713dc3>)

</details>

## <a id="q-f1f13893"></a>Question 5 · ID f1f13893

*Domain: Data Store Management*

A company uses AWS Glue crawlers to automatically populate the AWS Glue Data Catalog with table schemas from data stored in Amazon S3. The data analytics team has manually refined the table schemas in the Data Catalog to improve data types and add meaningful column descriptions. The team wants to configure the crawler so that any new columns discovered in the source data are added to the table, but existing column definitions in the Data Catalog should never be modified. Which configuration should the data engineer apply to the crawler to meet these requirements?

- **A.** Set the crawler configuration with AddOrUpdateBehavior to MergeNewColumns in the CrawlerOutput Tables configuration.
- **B.** Set the SchemaChangePolicy UpdateBehavior to UPDATE\_IN\_DATABASE in the crawler configuration.
- **C.** Set the SchemaChangePolicy UpdateBehavior to LOG and configure Partitions with AddOrUpdateBehavior to InheritFromTable.
- **D.** Configure the crawler to use incremental crawls and set the recrawl policy to crawl new folders only.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct. The MergeNewColumns setting in the crawler output configuration ensures that new columns discovered during the crawl are added to the existing table definition, while existing column definitions remain unchanged. This preserves the manually refined schema while allowing schema evolution for new fields. Reference: <https://docs.aws.amazon.com/glue/latest/dg/crawler-schema-changes-prevent.html>
- **B.** Incorrect. Setting UpdateBehavior to UPDATE\_IN\_DATABASE causes the crawler to update the existing table definition when changes are detected, which would overwrite the manually refined column definitions. This does not meet the requirement to preserve existing column definitions. Reference: <https://docs.aws.amazon.com/glue/latest/dg/crawler-schema-changes-prevent.html>
- **C.** Incorrect. Setting UpdateBehavior to LOG prevents any schema changes from being applied, but it also prevents new columns from being added to the table. The InheritFromTable setting for partitions controls partition behavior, not schema updates. This solution does not add new columns as required. Reference: <https://docs.aws.amazon.com/glue/latest/dg/crawler-schema-changes-prevent.html>
- **D.** Incorrect. Incremental crawls and recrawl policies control which data files are scanned during a crawl, not how schema changes are handled. This configuration does not address the requirement to add new columns while preserving existing column definitions. Reference: <https://docs.aws.amazon.com/glue/latest/dg/crawler-configuration.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDEA-C01%20f1f13893%5D%20A%20company%20uses%20AWS%20Glue%20crawlers%20to%20automatically%20populate%20t&exam=DEA-C01&question=f1f13893>)

</details>

## <a id="q-5824e742"></a>Question 6 · ID 5824e742

*Domain: Data Security and Governance*

A company is implementing cross-account access for an Amazon Kinesis Data Streams consumer application. The Kinesis data stream with server-side encryption using a customer-managed KMS key exists in Account A. A KCL consumer application in Account B needs to read from the stream using enhanced fan-out with private connectivity through a VPC endpoint. The data engineer must configure the authentication and authorization correctly. Which combination of configurations is required for this scenario?

- **A.** In Account A, create an IAM role that trusts Account B and attach Kinesis permissions. In Account B, create a VPC endpoint for Kinesis and configure the endpoint policy to allow access to the stream in Account A. The KCL application assumes the role from Account A for all operations.
- **B.** In Account A, attach a resource-based policy to the data stream granting wildcard (\*) principal access to kinesis:SubscribeToShard. In Account B, create an IAM role with kinesis:RegisterStreamConsumer and kinesis:GetRecords permissions, and configure the VPC endpoint to allow these actions.
- **C.** In Account A, attach a resource-based policy to the data stream granting Account B access to stream and consumer actions. Update the KMS key policy to allow Account B to use the key for decryption. In Account B, create an IAM role with permissions to assume a role in Account A or with cross-account Kinesis and KMS permissions, plus DynamoDB and CloudWatch permissions for KCL.
- **D.** In Account A, enable AWS managed KMS key encryption on the stream and create a resource-based policy granting Account B full kinesis:\* permissions on the stream. In Account B, configure the VPC endpoint with a policy that allows the KCL application to access the stream and create an IAM role with Kinesis permissions only.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Incorrect. While IAM role assumption is one method for cross-account access, this configuration is incomplete. The KCL application needs DynamoDB and CloudWatch permissions in Account B for checkpointing and metrics, which should not require cross-account role assumption. Additionally, server-side encryption with a customer-managed KMS key requires KMS key policy updates that are not addressed in this solution. Reference: <https://docs.aws.amazon.com/streams/latest/dev/controlling-access.html>
- **B.** Incorrect. Resource-based policies on Kinesis Data Streams do not support wildcard (\*) principals to prevent broad access from being granted. Enhanced fan-out access requires a policy on both the data stream ARN and the consumer ARN, and the KMS key policy must be updated for decryption. The IAM role also needs DynamoDB and CloudWatch permissions for KCL functionality. Reference: <https://docs.aws.amazon.com/streams/latest/dev/controlling-access.html>
- **C.** Correct. Cross-account access to Kinesis Data Streams with enhanced fan-out requires a resource-based policy on the data stream that grants the consuming account access to both the stream ARN and consumer ARN. When server-side encryption with a customer-managed KMS key is enabled, the KMS key policy must allow the cross-account principal to decrypt data. The consumer account needs an IAM role with appropriate permissions, and KCL requires DynamoDB and CloudWatch permissions in the consumer account for lease management and metrics. Reference: <https://docs.aws.amazon.com/streams/latest/dev/controlling-access.html>
- **D.** Incorrect. If the stream uses server-side encryption with an AWS managed KMS key (aws/kinesis), you cannot share access via resource policy because the managed key cannot be shared cross-account. You must switch to a customer-managed KMS key. Additionally, granting kinesis:\* is overly permissive, and the IAM role in Account B must include DynamoDB and CloudWatch permissions for KCL operations. Reference: <https://docs.aws.amazon.com/streams/latest/dev/controlling-access.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDEA-C01%205824e742%5D%20A%20company%20is%20implementing%20cross-account%20access%20for%20an%20Amazon&exam=DEA-C01&question=5824e742>)

</details>

## <a id="q-fc834f19"></a>Question 7 · ID fc834f19

*Domain: Data Ingestion and Transformation*

A data engineer is developing an AWS Glue ETL job to process semi-structured JSON data from an Amazon S3 bucket. The source data contains inconsistent field types where a 'customer\_id' field appears as both string and integer values across different records. When the data engineer attempts to convert the DynamicFrame to a Spark DataFrame for further processing, the job fails due to schema conflicts. The data engineer needs to standardize the 'customer\_id' field to long type while preserving records that cannot be cast. Which approach should the data engineer implement to meet these requirements?

- **A.** Use the resolveChoice transform with the 'cast:long' option on the 'customer\_id' field before converting to a DataFrame. Records that cannot be cast will have null values in that field.
- **B.** Use the Relationalize transform to flatten the data structure and automatically resolve the type conflicts in the 'customer\_id' field.
- **C.** Use the ApplyMapping transform to cast the 'customer\_id' field from choice type directly to long type in a single mapping operation.
- **D.** Use a Spark DataFrame with inferSchema set to 'true' and let Spark automatically determine the most appropriate data type for the 'customer\_id' field.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct. The resolveChoice transform in AWS Glue DynamicFrames handles choice types where a field can contain multiple data types. Using 'cast:long' will attempt to convert all values to long type, and values that cannot be converted will become null values, preserving all records while standardizing the data type. This allows the subsequent DataFrame conversion to succeed with a consistent schema. Reference: <https://docs.aws.amazon.com/glue/latest/dg/aws-glue-api-crawler-pyspark-transforms-ResolveChoice.html>
- **B.** Incorrect. The Relationalize transform is designed to flatten nested structures and pivot arrays into separate tables that can be joined together. It does not resolve choice types or handle type inconsistencies within a single field. This transform is useful for converting hierarchical data to relational format but is not the appropriate solution for type conflicts. Reference: <https://docs.aws.amazon.com/glue/latest/dg/aws-glue-api-crawler-pyspark-transforms-Relationalize.html>
- **C.** Incorrect. The ApplyMapping transform is used to rename fields, change data types, and select subsets of fields. However, it requires specifying the source type in the mapping tuple. When dealing with choice types where a field has multiple potential types, ApplyMapping cannot directly handle the ambiguity. The resolveChoice transform must be used first to resolve the choice type before applying mappings. Reference: <https://docs.aws.amazon.com/glue/latest/dg/aws-glue-api-crawler-pyspark-transforms-ApplyMapping.html>
- **D.** Incorrect. When Spark infers schema and encounters mixed types, it typically defaults to the most general type (usually string) rather than attempting to cast values. This approach does not address the underlying inconsistency and may result in losing numeric precision. Additionally, DataFrame schema inference requires two passes over the data which can be expensive for large datasets. Reference: <https://docs.aws.amazon.com/glue/latest/dg/aws-glue-api-crawler-pyspark-extensions-dynamic-frame.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDEA-C01%20fc834f19%5D%20A%20data%20engineer%20is%20developing%20an%20AWS%20Glue%20ETL%20job%20to%20process&exam=DEA-C01&question=fc834f19>)

</details>

## <a id="q-640650b3"></a>Question 8 · ID 640650b3

*Domain: Data Operations and Support*

A data engineer is building an automated CI/CD pipeline for deploying Apache Avro schemas to AWS Glue Schema Registry. Before registering a new schema version, the pipeline must validate that the Avro schema definition is syntactically correct without affecting the existing schemas in the registry. The validation should fail fast if the schema has syntax errors. Which AWS Glue Schema Registry API should the data engineer use to meet this requirement?

- **A.** Use the RegisterSchemaVersion API with a dry-run parameter to validate the schema before committing the registration.
- **B.** Use the CheckSchemaVersionValidity API to validate the schema syntax without performing compatibility checks or registering the schema.
- **C.** Use the GetSchemaByDefinition API to check if the schema definition matches an existing registered schema.
- **D.** Use the CreateSchema API with compatibility mode set to NONE to validate the schema structure.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Incorrect. The RegisterSchemaVersion API does not support a dry-run parameter. This API will actually register the schema version if the definition is valid and passes compatibility checks, which does not meet the requirement of validation without affecting existing schemas. Reference: <https://docs.aws.amazon.com/glue/latest/webapi/API_RegisterSchemaVersion.html>
- **B.** Correct. The CheckSchemaVersionValidity API validates the supplied schema definition for syntactic correctness using the specified DataFormat (AVRO, JSON, or PROTOBUF). This API has no side effects - it simply validates the schema without registering it or performing compatibility checks against existing versions. This is ideal for CI/CD pipelines to validate schemas before attempting registration. Reference: <https://docs.aws.amazon.com/glue/latest/webapi/API_CheckSchemaVersionValidity.html>
- **C.** Incorrect. The GetSchemaByDefinition API retrieves a schema by its definition and is used to find if a schema already exists. It does not validate schema syntax for new definitions that are not yet registered, and would return an error if the schema does not exist in the registry. Reference: <https://docs.aws.amazon.com/glue/latest/dg/aws-glue-api-schema-registry-api.html>
- **D.** Incorrect. The CreateSchema API would create a new schema in the registry, not just validate it. This would affect the existing registry by adding a new schema, which does not meet the requirement of validating without side effects. Reference: <https://docs.aws.amazon.com/glue/latest/dg/aws-glue-api-schema-registry-api.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDEA-C01%20640650b3%5D%20A%20data%20engineer%20is%20building%20an%20automated%20CI%2FCD%20pipeline%20for%20&exam=DEA-C01&question=640650b3>)

</details>

## <a id="q-4b94ee49"></a>Question 9 · ID 4b94ee49

*Domain: Data Store Management*

A healthcare company stores patient data in a data lake on Amazon S3. The company uses AWS Lake Formation to manage access controls. A data engineer must implement a solution that allows medical researchers to access patient records only from specific geographic regions. Additionally, researchers should never see social security numbers or birth dates in any query results. The solution must support audit requirements and scale efficiently across hundreds of tables. Which Lake Formation feature should the data engineer use to meet these requirements?

- **A.** Configure AWS Glue Data Catalog resource policies that specify row-level and column-level restrictions based on the researcher's identity and the data classification tags.
- **B.** Create data filters in Lake Formation that combine row filter expressions based on the region column and column exclusion lists for sensitive fields, then grant SELECT permission with the data filters applied to the researcher role.
- **C.** Create multiple copies of each table with region-specific data and restricted columns, then grant Lake Formation SELECT permissions on the appropriate table copies to each researcher role.
- **D.** Create IAM policies with conditional statements that filter data based on region and deny access to columns containing sensitive data, then attach these policies to the researcher IAM role.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Incorrect. AWS Glue Data Catalog resource policies control access to Data Catalog resources at the metadata level but do not provide row-level or column-level data filtering capabilities. Data filters in Lake Formation are specifically designed for this purpose and integrate with services like Amazon Athena and Amazon Redshift to enforce filtering. Reference: <https://docs.aws.amazon.com/lake-formation/latest/dg/data-filtering.html>
- **B.** Correct. Lake Formation data filters provide cell-level security by combining row filtering and column filtering. You can create a data filter with a row filter expression (e.g., region='US-EAST') and specify excluded columns (like social security number and birth date). When you grant SELECT permission with a data filter applied, users can only access the rows and columns permitted by the filter. This approach meets both the regional access and column restriction requirements with centralized management. Reference: <https://docs.aws.amazon.com/lake-formation/latest/dg/data-filtering.html>
- **C.** Incorrect. Creating multiple table copies would lead to data duplication, increased storage costs, and complex maintenance. Lake Formation data filters allow you to define different access patterns on a single table without copying data. Data filters are designed specifically to avoid the need for data duplication while providing fine-grained access control. Reference: <https://docs.aws.amazon.com/lake-formation/latest/dg/data-filtering.html>
- **D.** Incorrect. IAM policies cannot perform row-level or column-level filtering of data within tables. IAM policies control access to AWS resources and API actions but cannot filter data content within Data Catalog resources. Lake Formation permissions with data filters are required for this type of fine-grained access control. Reference: <https://docs.aws.amazon.com/lake-formation/latest/dg/data-filtering.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDEA-C01%204b94ee49%5D%20A%20healthcare%20company%20stores%20patient%20data%20in%20a%20data%20lake%20on%20A&exam=DEA-C01&question=4b94ee49>)

</details>

## <a id="q-2c220a16"></a>Question 10 · ID 2c220a16

*Domain: Data Store Management*

A company has an Amazon S3 bucket that stores financial records. The compliance team requires that data be retained in S3 Glacier Flexible Retrieval for exactly 90 days before being transitioned to S3 Glacier Deep Archive for long-term retention. A data engineer attempts to create a single lifecycle rule that transitions objects from S3 Standard to S3 Glacier Flexible Retrieval after 30 days, and then from S3 Glacier Flexible Retrieval to S3 Glacier Deep Archive after 90 days from object creation. The rule configuration fails validation. What is the cause of this failure and what should the data engineer do to meet the requirements?

- **A.** Objects must be stored in S3 Standard-IA before transitioning to any Glacier storage class. Add an intermediate transition to S3 Standard-IA after 30 days.
- **B.** S3 Glacier Flexible Retrieval has a 90-day minimum storage duration. The transition to Deep Archive must occur at least 120 days after object creation. Modify the rule to transition to Deep Archive after 120 days or later.
- **C.** S3 Glacier Deep Archive has a 180-day minimum storage duration requirement. The transition to Deep Archive must be scheduled at least 180 days after the S3 Glacier Flexible Retrieval transition.
- **D.** S3 Lifecycle rules cannot include multiple transition actions in a single rule. Create two separate lifecycle rules to handle each transition.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Incorrect. There is no requirement to transition objects to S3 Standard-IA before transitioning to Glacier storage classes. Amazon S3 supports direct transitions from S3 Standard to any Glacier storage class (S3 Glacier Instant Retrieval, S3 Glacier Flexible Retrieval, or S3 Glacier Deep Archive). The validation failure is due to violating the 90-day minimum storage duration for S3 Glacier Flexible Retrieval. Reference: <https://docs.aws.amazon.com/AmazonS3/latest/userguide/lifecycle-transition-general-considerations.html>
- **B.** Correct. Amazon S3 storage classes have minimum storage duration requirements. S3 Glacier Flexible Retrieval has a 90-day minimum storage duration. You cannot create a single Lifecycle rule that transitions objects from one storage class to another before the minimum storage duration period has passed. Since objects transition to S3 Glacier Flexible Retrieval at day 30, they must remain there for at least 90 days, meaning the earliest transition to S3 Glacier Deep Archive can occur is day 120 (30 + 90). If you transition earlier, you will be charged for the remainder of the minimum duration period. Reference: <https://docs.aws.amazon.com/AmazonS3/latest/userguide/lifecycle-transition-general-considerations.html>
- **C.** Incorrect. While S3 Glacier Deep Archive does have a 180-day minimum storage duration, this refers to how long objects must remain in Deep Archive before deletion or transition to avoid early deletion charges. The validation failure is caused by the S3 Glacier Flexible Retrieval minimum storage duration of 90 days, which prevents transitioning objects out of that storage class before 90 days have elapsed from when they entered it. Reference: <https://docs.aws.amazon.com/AmazonS3/latest/userguide/glacier-storage-classes.html>
- **D.** Incorrect. S3 Lifecycle rules can include multiple transition actions in a single rule, allowing you to tier down storage classes over an object's lifetime. The validation failure is not due to having multiple transitions in one rule, but rather due to attempting to transition objects out of S3 Glacier Flexible Retrieval before its 90-day minimum storage duration has passed. A single rule with properly timed transitions would work. Reference: <https://docs.aws.amazon.com/AmazonS3/latest/userguide/lifecycle-configuration-examples.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDEA-C01%202c220a16%5D%20A%20company%20has%20an%20Amazon%20S3%20bucket%20that%20stores%20financial%20reco&exam=DEA-C01&question=2c220a16>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Amazon Web Services. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← AWS exams](../README.md) · [All exams](../../README.md)
