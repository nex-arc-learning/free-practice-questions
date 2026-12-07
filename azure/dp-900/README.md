[← Azure exams](../README.md) · [All exams](../../README.md)

# Azure DP-900: Data Fundamentals — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [20 more free questions and the full practice exam](<https://nex-arc-learning.com/azure/dp-900>)

## <a id="q-29b00c22"></a>Question 1 · ID 29b00c22

*Domain: Describe core data concepts*

Before sales data can be analyzed in Microsoft Fabric, someone must cleanse the incoming records by removing duplicate entries and correcting inconsistent values as part of the ingestion process. Which data role is responsible for this work?

- **A.** Data analyst
- **B.** Business analyst
- **C.** Data engineer
- **D.** Database administrator

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** A data analyst works with data that has already been prepared, focusing on modeling and visualization rather than cleansing and transforming raw ingested records. Reference: <https://learn.microsoft.com/en-us/training/modules/explore-roles-responsibilities-world-of-data/>
- **B.** A business analyst interprets results to inform business decisions and does not build the technical data ingestion and cleansing processes. Reference: <https://learn.microsoft.com/en-us/training/modules/understand-data-roles-services-products/>
- **C.** A data engineer designs and implements the pipelines that ingest, cleanse, and transform data so it is ready for downstream analysis in a platform such as Microsoft Fabric. Reference: <https://learn.microsoft.com/en-us/fabric/get-started/microsoft-fabric-overview>
- **D.** A database administrator manages the availability, security, and performance of databases, but does not build the ingestion processes that cleanse incoming data.

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDP-900%2029b00c22%5D%20Before%20sales%20data%20can%20be%20analyzed%20in%20Microsoft%20Fabric%2C%20someo&exam=DP-900&question=29b00c22>)

</details>

## <a id="q-60e802c8"></a>Question 2 · ID 60e802c8

*Domain: Describe core data concepts*

Your company needs to deploy a database solution for processing high volumes of customer orders, updating inventory in real-time, and maintaining referential integrity between related tables. Which type of workload does this scenario represent?

- **A.** Online Analytical Processing (OLAP)
- **B.** Stream processing
- **C.** Batch processing
- **D.** Online Transaction Processing (OLTP)

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** OLAP workloads are designed for complex analytical queries across large volumes of historical data. Real-time order processing with referential integrity is not a typical OLAP scenario. Reference: <https://learn.microsoft.com/en-us/azure/architecture/data-guide/relational-data/online-transaction-processing>
- **B.** Stream processing handles continuous data flows from sources like IoT devices. Order processing with referential integrity and inventory management requires structured transactional handling. Reference: <https://learn.microsoft.com/en-us/azure/architecture/data-guide/relational-data/online-transaction-processing>
- **C.** Batch processing handles large volumes of data at scheduled intervals, not in real-time. Processing customer orders immediately as they arrive requires transactional processing, not batch operations. Reference: <https://learn.microsoft.com/en-us/azure/architecture/data-guide/relational-data/online-transaction-processing>
- **D.** OLTP workloads process and store business transactions efficiently, making them immediately available in a consistent way. Order processing with real-time updates and referential integrity are classic characteristics of transactional workloads. Reference: <https://learn.microsoft.com/en-us/azure/architecture/data-guide/relational-data/online-transaction-processing>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDP-900%2060e802c8%5D%20Your%20company%20needs%20to%20deploy%20a%20database%20solution%20for%20process&exam=DP-900&question=60e802c8>)

</details>

## <a id="q-05f83901"></a>Question 3 · ID 05f83901

*Domain: Describe considerations for working with non-relational data on Azure*

A developer wants to store device readings as entities identified by a partition key and a row key for fast lookups in a non-relational store. Which Azure service meets this requirement?

- **A.** Azure Cosmos DB for Apache Gremlin
- **B.** Azure Blob storage
- **C.** Azure Table storage
- **D.** Azure Files

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Azure Cosmos DB for Apache Gremlin is a graph database for highly connected data with nodes and edges, not a simple key/value entity store. Reference: <https://learn.microsoft.com/en-us/azure/cosmos-db/gremlin/introduction>
- **B.** Azure Blob storage stores objects in containers and addresses them by blob name, not by a combination of partition and row keys for entity records. Reference: <https://learn.microsoft.com/en-us/azure/storage/blobs/storage-blobs-introduction>
- **C.** Azure Table storage organizes entities using a partition key and a row key that together uniquely identify each entity, enabling fast key-based retrieval of non-relational data. Reference: <https://learn.microsoft.com/en-us/azure/storage/tables/table-storage-overview>
- **D.** Azure Files provides shared file storage over SMB and NFS and does not identify data by partition and row keys. Reference: <https://learn.microsoft.com/en-us/azure/storage/files/storage-files-introduction>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDP-900%2005f83901%5D%20A%20developer%20wants%20to%20store%20device%20readings%20as%20entities%20ident&exam=DP-900&question=05f83901>)

</details>

## <a id="q-802c1615"></a>Question 4 · ID 802c1615

*Domain: Identify considerations for relational data on Azure*

A database administrator needs to ensure that orders cannot reference customers who do not exist in the Customers table. Which constraint type should be implemented in Azure SQL Managed Instance to enforce this requirement?

- **A.** A primary key constraint on the CustomerID column in the Orders table.
- **B.** A foreign key constraint on the Orders table referencing the Customers table.
- **C.** A DEFAULT constraint on the CustomerID column in the Orders table.
- **D.** A CHECK constraint on the Orders table to validate customer values.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** A primary key constraint enforces uniqueness within a single table but does not validate that values exist in another table. Primary keys ensure entity integrity, not referential integrity between tables. Reference: <https://learn.microsoft.com/en-us/sql/relational-databases/tables/primary-and-foreign-key-constraints>
- **B.** A foreign key constraint establishes and enforces a link between tables to control data that can be stored. When a non-NULL value is entered into a foreign key column, the value must exist in the referenced column, preventing references to non-existent records. Reference: <https://learn.microsoft.com/en-us/sql/relational-databases/tables/create-foreign-key-relationships>
- **C.** DEFAULT constraints provide a default value when no value is specified during an insert operation. They do not validate that values exist in referenced tables or enforce relationships between tables. Reference: <https://learn.microsoft.com/en-us/sql/relational-databases/tables/primary-and-foreign-key-constraints>
- **D.** CHECK constraints validate data based on logical expressions within a single table but cannot reference columns in other tables. They cannot enforce referential integrity between the Orders and Customers tables. Reference: <https://learn.microsoft.com/en-us/sql/relational-databases/tables/primary-and-foreign-key-constraints>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDP-900%20802c1615%5D%20A%20database%20administrator%20needs%20to%20ensure%20that%20orders%20cannot%20&exam=DP-900&question=802c1615>)

</details>

## <a id="q-930a5075"></a>Question 5 · ID 930a5075

*Domain: Describe core data concepts*

How is Azure Data Lake Storage Gen2 implemented within the Azure platform?

- **A.** as an add-on feature within Azure SQL Database
- **B.** as a set of capabilities enabled on an Azure Blob Storage account
- **C.** as a premium tier within Azure Cosmos DB databases
- **D.** as a standalone Azure service separate from Azure Storage

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Azure SQL Database is a relational database service. Data Lake Storage Gen2 is a file-based storage solution built on Azure Blob Storage for big data analytics workloads. Reference: <https://learn.microsoft.com/en-us/azure/storage/blobs/data-lake-storage-introduction>
- **B.** Azure Data Lake Storage Gen2 is not a dedicated service or account type. It is implemented as a set of capabilities that you unlock by enabling the hierarchical namespace setting on an Azure Blob Storage account within Azure Storage. Reference: <https://learn.microsoft.com/en-us/azure/storage/blobs/data-lake-storage-introduction>
- **C.** Azure Cosmos DB is a globally distributed NoSQL database service with different APIs. Data Lake Storage Gen2 is part of Azure Storage, not Azure Cosmos DB. Reference: <https://learn.microsoft.com/en-us/azure/storage/blobs/data-lake-storage-introduction>
- **D.** Data Lake Storage Gen2 is not a standalone service. It is built on Azure Blob Storage and shares the same infrastructure, providing both object storage and file system capabilities together. Reference: <https://learn.microsoft.com/en-us/azure/storage/blobs/data-lake-storage-introduction>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDP-900%20930a5075%5D%20How%20is%20Azure%20Data%20Lake%20Storage%20Gen2%20implemented%20within%20the%20A&exam=DP-900&question=930a5075>)

</details>

## <a id="q-f3a5cf33"></a>Question 6 · ID f3a5cf33

*Domain: Describe an analytics workload on Azure*

You must store large quantities of unstructured images and video as objects to serve as the foundation of an analytics data lake. Which Azure storage service should you use?

- **A.** Azure SQL Database
- **B.** Azure Files
- **C.** Azure Blob storage
- **D.** Azure Table storage

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Azure SQL Database is a relational database service for structured data and is not designed to store large quantities of unstructured images and video as objects. Reference: <https://learn.microsoft.com/en-us/azure/azure-sql/database/sql-database-paas-overview>
- **B.** Azure Files provides managed file shares accessed through SMB and NFS for mounting to machines, rather than object storage that forms the basis of an analytics data lake. Reference: <https://learn.microsoft.com/en-us/azure/storage/files/storage-files-introduction>
- **C.** Azure Blob storage is object storage optimized for massive amounts of unstructured data such as images and video, and it provides the foundation for building an analytics data lake. Reference: <https://learn.microsoft.com/en-us/azure/storage/blobs/storage-blobs-introduction>
- **D.** Azure Table storage holds structured NoSQL key/value data and is not intended for storing large unstructured objects such as images and video. Reference: <https://learn.microsoft.com/en-us/azure/storage/tables/table-storage-overview>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDP-900%20f3a5cf33%5D%20You%20must%20store%20large%20quantities%20of%20unstructured%20images%20and%20v&exam=DP-900&question=f3a5cf33>)

</details>

## <a id="q-b6a5b788"></a>Question 7 · ID b6a5b788

*Domain: Describe an analytics workload on Azure*

In Microsoft Fabric, which OneLake feature lets you reference data stored in an external location such as Azure Data Lake Storage Gen2 without physically copying or duplicating the data?

- **A.** dataflows
- **B.** data pipelines
- **C.** semantic models
- **D.** shortcuts

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Dataflows perform self-service data transformation using Power Query and load the results into a destination, so they transform and persist data rather than reference it without copying. Reference: <https://learn.microsoft.com/en-us/fabric/data-factory/data-factory-overview>
- **B.** Data pipelines orchestrate and copy data between sources and destinations as part of an ingestion process, which means they physically move data rather than reference it in place. Reference: <https://learn.microsoft.com/en-us/fabric/data-factory/pipeline-landing-page>
- **C.** A semantic model is a metadata layer of tables, relationships, and measures used for reporting, not a mechanism for referencing external storage locations in OneLake. Reference: <https://learn.microsoft.com/en-us/fabric/data-warehouse/semantic-models>
- **D.** OneLake shortcuts are references that point to data stored in other locations, including external storage, so the data can be used in Fabric without being copied or moved. Reference: <https://learn.microsoft.com/en-us/fabric/onelake/onelake-shortcuts>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDP-900%20b6a5b788%5D%20In%20Microsoft%20Fabric%2C%20which%20OneLake%20feature%20lets%20you%20referenc&exam=DP-900&question=b6a5b788>)

</details>

## <a id="q-dbf95e76"></a>Question 8 · ID dbf95e76

*Domain: Describe considerations for working with non-relational data on Azure*

What is a key benefit of enabling hierarchical namespace in Azure Data Lake Storage Gen2?

- **A.** Directory operations like rename and delete become single atomic operations.
- **B.** Storage account capacity limits are automatically increased.
- **C.** Data is automatically replicated to multiple geographic regions.
- **D.** Files are automatically compressed to reduce storage costs.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** With a hierarchical namespace enabled, operations such as renaming or deleting a directory become single atomic metadata operations. There is no need to enumerate and process all objects that share the name prefix, which significantly improves performance for analytics workloads. Reference: <https://learn.microsoft.com/en-us/azure/storage/blobs/data-lake-storage-namespace>
- **B.** Azure Data Lake Storage Gen2 already supports virtually unlimited storage capacity regardless of the hierarchical namespace setting. The benefit of the hierarchical namespace is enabling file system semantics and atomic directory operations, not increasing capacity limits. Reference: <https://learn.microsoft.com/en-us/azure/storage/blobs/data-lake-storage-namespace>
- **C.** Geographic replication is configured through redundancy options like GRS, not by enabling hierarchical namespace. The hierarchical namespace specifically enables file system semantics and atomic directory operations, not data replication features. Reference: <https://learn.microsoft.com/en-us/azure/storage/blobs/data-lake-storage-namespace>
- **D.** Enabling hierarchical namespace does not automatically compress files. File compression must be handled separately by applications or data processing pipelines. The hierarchical namespace provides directory structure and atomic operations, not data compression. Reference: <https://learn.microsoft.com/en-us/azure/storage/blobs/data-lake-storage-namespace>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDP-900%20dbf95e76%5D%20What%20is%20a%20key%20benefit%20of%20enabling%20hierarchical%20namespace%20in%20&exam=DP-900&question=dbf95e76>)

</details>

## <a id="q-81414e2e"></a>Question 9 · ID 81414e2e

*Domain: Describe an analytics workload on Azure*

In Azure Stream Analytics, which language do you use to define the transformations and aggregations that are applied to streaming data?

- **A.** Apache Spark Structured Streaming
- **B.** Kusto Query Language
- **C.** a SQL-based query language
- **D.** Data Analysis Expressions

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Spark Structured Streaming is used in Azure Databricks and Microsoft Fabric notebooks, not to author Azure Stream Analytics queries. Reference: <https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/>
- **B.** Kusto Query Language (KQL) is used to query data in Azure Data Explorer and Microsoft Fabric eventhouses, not to define Azure Stream Analytics jobs. Reference: <https://learn.microsoft.com/en-us/azure/data-explorer/kusto/query/index>
- **C.** Azure Stream Analytics jobs are written in a SQL-based query language that is a subset of Transact-SQL, allowing you to filter, project, and aggregate streaming events with familiar SQL syntax. Reference: <https://learn.microsoft.com/en-us/azure/stream-analytics/stream-analytics-stream-analytics-query-patterns>
- **D.** Data Analysis Expressions (DAX) is a formula language used in Power BI and Analysis Services data models for calculations, not for Azure Stream Analytics jobs. Reference: <https://learn.microsoft.com/en-us/dax/dax-overview>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDP-900%2081414e2e%5D%20In%20Azure%20Stream%20Analytics%2C%20which%20language%20do%20you%20use%20to%20defi&exam=DP-900&question=81414e2e>)

</details>

## <a id="q-edf7cb2e"></a>Question 10 · ID edf7cb2e

*Domain: Identify considerations for relational data on Azure*

An organization needs to run SQL Server with a specific older version and edition that is no longer offered as a managed service, while controlling exactly when updates are applied. Which Azure deployment model meets these requirements?

- **A.** SQL Server on Azure Virtual Machines
- **B.** Azure SQL Managed Instance
- **C.** Azure Database for MariaDB
- **D.** Azure SQL Database serverless

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** SQL Server on Azure Virtual Machines lets you choose specific SQL Server versions and editions and gives you control over when operating system and SQL Server updates are applied, fulfilling these requirements. Reference: <https://learn.microsoft.com/en-us/azure/azure-sql/virtual-machines/windows/sql-server-on-azure-vm-iaas-what-is-overview>
- **B.** Azure SQL Managed Instance is evergreen and always runs the latest stable engine version, so it does not let you pin an older SQL Server version or control update timing at the OS level. Reference: <https://learn.microsoft.com/en-us/azure/azure-sql/managed-instance/sql-managed-instance-paas-overview>
- **C.** Azure Database for MariaDB is a managed open-source service that does not run the SQL Server engine and therefore cannot host a specific SQL Server version or edition. Reference: <https://learn.microsoft.com/en-us/azure/mariadb/overview>
- **D.** Azure SQL Database serverless is a PaaS compute tier that is automatically updated by Microsoft and does not allow you to select an older engine version or control patching. Reference: <https://learn.microsoft.com/en-us/azure/azure-sql/database/serverless-tier-overview>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDP-900%20edf7cb2e%5D%20An%20organization%20needs%20to%20run%20SQL%20Server%20with%20a%20specific%20olde&exam=DP-900&question=edf7cb2e>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Microsoft. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← Azure exams](../README.md) · [All exams](../../README.md)
