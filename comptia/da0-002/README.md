[← CompTIA exams](../README.md) · [All exams](../../README.md)

# CompTIA DA0-002: Data+ — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [20 more free questions and the full practice exam](<https://nex-arc-learning.com/comptia/da0-002>)

## <a id="q-d852728a"></a>Question 1 · ID d852728a

*Domain: Data Governance*

Which of the following BEST explains why ABAC is considered more effective than RBAC at enforcing the principle of least privilege for data access?

- **A.** ABAC creates a unique role for each user that is automatically tailored to their specific access needs.
- **B.** ABAC uses hierarchical role inheritance to automatically reduce permissions as users change departments.
- **C.** ABAC evaluates contextual and environmental conditions alongside user and resource attributes for fine-grained decisions.
- **D.** ABAC restricts all access by default and requires manual administrator approval before granting each request.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** ABAC does not create individual roles for each user. Instead, it uses policies that evaluate attributes and conditions to determine access dynamically. Creating unique roles per user would be characteristic of an RBAC role explosion problem, not an ABAC advantage. Reference: <https://csrc.nist.gov/projects/attribute-based-access-control>
- **B.** Hierarchical role inheritance is a feature of RBAC, not ABAC. In RBAC, higher-level roles can inherit permissions from lower-level roles. ABAC does not rely on role hierarchies but instead evaluates attributes and policies to determine access. Reference: <https://csrc.nist.gov/projects/attribute-based-access-control>
- **C.** ABAC considers multiple attribute categories including user attributes, resource attributes, and environmental conditions such as time and location. This enables granular, dynamic access decisions that closely match the exact permissions a user needs at a specific moment. Reference: <https://csrc.nist.gov/projects/attribute-based-access-control>
- **D.** ABAC does not require manual approval for each request. It automates access decisions by evaluating policies against attributes in real time. Requiring manual approval for every request would be impractical and is not a characteristic of ABAC systems. Reference: <https://csrc.nist.gov/projects/attribute-based-access-control>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDA0-002%20d852728a%5D%20Which%20of%20the%20following%20BEST%20explains%20why%20ABAC%20is%20considered%20&exam=DA0-002&question=d852728a>)

</details>

## <a id="q-0eb34392"></a>Question 2 · ID 0eb34392

*Domain: Data Concepts and Environments*

A data engineering team processes large datasets using Hadoop MapReduce but experiences slow processing times due to repeated disk operations between steps. Which of the following best explains how Apache Spark improves processing speed?

- **A.** It utilizes in-memory caching to reduce disk I/O between processing steps.
- **B.** It compresses data using columnar formats to minimize the total amount of query I/O.
- **C.** It separates compute resources from storage to allow each to scale on demand.
- **D.** It stores multiple replicas of data blocks across cluster nodes for parallel reads.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Apache Spark uses in-memory caching and optimized query execution for fast analytic queries. Unlike MapReduce, which reads data from disk, performs operations, and writes results back to disk at each step, Spark keeps intermediate data in memory to significantly reduce processing latency. Reference: <https://aws.amazon.com/what-is/apache-spark/>
- **B.** Columnar storage and data compression are optimization techniques used by cloud data warehouses like Amazon Redshift to reduce query I/O. These warehouse-specific techniques are not the primary mechanism by which Apache Spark achieves faster processing speeds compared to the Hadoop MapReduce framework. Reference: <https://docs.aws.amazon.com/redshift/latest/dg/c_columnar_storage_disk_mem_mgmnt.html>
- **C.** Separating compute from storage is an architectural feature of cloud data warehouses such as Snowflake and Amazon Redshift, not the primary speed advantage of Apache Spark over MapReduce. Spark improves processing speed through in-memory data processing rather than architectural separation of resources. Reference: <https://docs.snowflake.com/en/user-guide/intro-key-concepts>
- **D.** Replicating data blocks across multiple nodes is the fault tolerance strategy of Hadoop HDFS, which creates copies of each data block on different servers for redundancy. Apache Spark uses Resilient Distributed Datasets with lineage tracking for fault tolerance rather than block-level data replication. Reference: <https://hadoop.apache.org/docs/stable/hadoop-project-dist/hadoop-hdfs/HdfsDesign.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDA0-002%200eb34392%5D%20A%20data%20engineering%20team%20processes%20large%20datasets%20using%20Hadoo&exam=DA0-002&question=0eb34392>)

</details>

## <a id="q-c7e8f691"></a>Question 3 · ID c7e8f691

*Domain: Visualization and Reporting*

A data analyst is building a report for the board of directors that summarizes the organization's financial performance. Which of the following approaches best reflects audience-appropriate content for this report?

- **A.** Data profiling output showing column-level statistics and null counts
- **B.** Raw line-item entries for every financial transaction in the period
- **C.** KPI cards showing aggregated metrics with trend indicators
- **D.** Detailed SQL queries showing how each financial metric was derived

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Data profiling output is a quality assessment tool used by data analysts to evaluate dataset completeness and accuracy. Including profiling statistics in a board report is inappropriate because it addresses data quality concerns rather than financial performance insights. Reference: <https://www.comptia.org/certifications/data>
- **B.** Line-item transaction data is far too granular for a board of directors audience. Executive-level reports should aggregate data to highlight key performance indicators and strategic trends rather than presenting individual transaction records. Reference: <https://www.comptia.org/certifications/data>
- **C.** For a board of directors audience, KPI cards with aggregated metrics and trend indicators provide the appropriate level of detail. Executive audiences need high-level summaries that communicate strategic performance at a glance without requiring them to interpret raw or granular operational data. Reference: <https://www.comptia.org/certifications/data>
- **D.** SQL queries are technical artifacts relevant to data analysts or database administrators. Including query syntax in a board report is inappropriate because it provides technical implementation details rather than business-focused insights the board needs for strategic decisions. Reference: <https://www.comptia.org/certifications/data>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDA0-002%20c7e8f691%5D%20A%20data%20analyst%20is%20building%20a%20report%20for%20the%20board%20of%20directo&exam=DA0-002&question=c7e8f691>)

</details>

## <a id="q-b00562fa"></a>Question 4 · ID b00562fa

*Domain: Visualization and Reporting*

A sales director requests a reporting solution that automatically reflects the most current data and allows users to interact with filters and explore trends independently. Which of the following report types best meets these requirements?

- **A.** Dynamic dashboard
- **B.** Static report
- **C.** Recurring report
- **D.** Ad-hoc report

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** A dynamic dashboard automatically updates as new data becomes available and includes interactive elements such as filters, drill-downs, and slicers that allow users to explore data independently. This makes it ideal for ongoing, interactive business monitoring. Reference: <https://www.comptia.org/certifications/data>
- **B.** A static report is a fixed snapshot of data captured at a specific point in time. It does not automatically update with new data or provide interactive elements for users to filter or explore trends, making it unsuitable for ongoing interactive exploration requirements. Reference: <https://www.comptia.org/certifications/data>
- **C.** A recurring report is a pre-built report automatically generated and delivered on a regular schedule such as daily or weekly. While it provides periodically updated data, it typically lacks the on-demand interactive exploration capabilities described in the scenario. Reference: <https://www.comptia.org/certifications/data>
- **D.** An ad-hoc report is a one-time report generated to answer a specific business question at a particular moment. While useful for targeted inquiries, it is not designed for ongoing automatically refreshed data exploration with persistent interactive features. Reference: <https://www.comptia.org/certifications/data>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDA0-002%20b00562fa%5D%20A%20sales%20director%20requests%20a%20reporting%20solution%20that%20automati&exam=DA0-002&question=b00562fa>)

</details>

## <a id="q-f92db06c"></a>Question 5 · ID f92db06c

*Domain: Data Acquisition and Preparation*

A data analyst has a Sales table with columns: SalesRepID, Region, and Amount. The analyst needs to create a report showing total sales per region sorted from the highest total to the lowest. Which of the following queries should the analyst use?

- **A.** SELECT Region, SUM(Amount) AS TotalSales FROM Sales GROUP BY Region SORT BY TotalSales DESC
- **B.** SELECT Region, SUM(Amount) AS TotalSales FROM Sales ORDER BY TotalSales DESC GROUP BY Region
- **C.** SELECT Region, SUM(Amount) AS TotalSales FROM Sales GROUP BY Region ORDER BY Amount DESC
- **D.** SELECT Region, SUM(Amount) AS TotalSales FROM Sales GROUP BY Region ORDER BY TotalSales DESC

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** SORT BY is not a valid SQL keyword for ordering query result sets. The correct SQL keyword for arranging output rows in a specified sequence is ORDER BY. Using SORT BY would cause the database engine to return a syntax error because the keyword is not recognized. Reference: <https://www.comptia.org/certifications/data>
- **B.** In standard SQL syntax, the GROUP BY clause must appear before the ORDER BY clause. The required clause order is SELECT, FROM, WHERE, GROUP BY, HAVING, ORDER BY. Placing ORDER BY before GROUP BY violates this sequence and would produce a syntax error in the database. Reference: <https://www.comptia.org/certifications/data>
- **C.** The column Amount is not part of the GROUP BY clause and is not wrapped in an aggregate function within the ORDER BY clause. Referencing a non-grouped, non-aggregated column in ORDER BY when GROUP BY is active would produce an error in most database systems. The alias TotalSales should be used. Reference: <https://www.comptia.org/certifications/data>
- **D.** This query groups rows by Region, calculates the sum of Amount for each group using the SUM() aggregate function, and sorts the results in descending order using the column alias TotalSales. The DESC keyword ensures the highest totals appear first in the output. The clause order follows correct SQL syntax. Reference: <https://www.comptia.org/certifications/data>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDA0-002%20f92db06c%5D%20A%20data%20analyst%20has%20a%20Sales%20table%20with%20columns%3A%20SalesRepID%2C%20R&exam=DA0-002&question=f92db06c>)

</details>

## <a id="q-33f38360"></a>Question 6 · ID 33f38360

*Domain: Data Analysis*

A data analyst needs to show the executive team how monthly revenue has trended over the past fiscal year using a Tableau dashboard. The executives prefer quick visual summaries over detailed data. Which of the following visualization types is the most appropriate?

- **A.** Bubble chart
- **B.** Pivot table
- **C.** Box plot
- **D.** Line chart

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** A bubble chart shows relationships among three variables using horizontal position, vertical position, and circle size. While visually engaging, it is designed for multi-variable correlation analysis rather than for displaying sequential time-series revenue trends. Reference: <https://www.comptia.org/certifications/data>
- **B.** A pivot table summarizes data in a grid format with rows, columns, and aggregated values for cross-tabulation. While useful for detailed numerical analysis, it presents information in a tabular format that is harder for executives to quickly interpret as a visual trend. Reference: <https://www.comptia.org/certifications/data>
- **C.** A box plot displays statistical distribution through quartiles, showing the median, interquartile range, and potential outliers. It is designed for analyzing data variability and spread, not for visualizing sequential directional trends across time periods. Reference: <https://www.comptia.org/certifications/data>
- **D.** A line chart connects data points along a continuous time axis and is the standard visualization for displaying trends over sequential periods. It provides executives with an intuitive visual summary of how monthly revenue has progressed throughout the fiscal year. Reference: <https://www.comptia.org/certifications/data>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDA0-002%2033f38360%5D%20A%20data%20analyst%20needs%20to%20show%20the%20executive%20team%20how%20monthly%20&exam=DA0-002&question=33f38360>)

</details>

## <a id="q-86b04fc0"></a>Question 7 · ID 86b04fc0

*Domain: Data Concepts and Environments*

A company needs a database to ingest real-time data from thousands of IoT sensors. The data volume is unpredictable and the system must scale by adding servers rather than upgrading existing hardware. Which of the following is a key reason to select a non-relational database?

- **A.** It links data between tables using primary and foreign key constraints
- **B.** It guarantees ACID compliance for all database transactions
- **C.** It requires a predefined schema to validate all incoming records
- **D.** It supports horizontal scaling by distributing data across nodes

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Using primary and foreign key constraints to link data between tables is a core feature of relational databases that enforces referential integrity. Non-relational databases do not typically use foreign key relationships to connect data across collections. Reference: <https://aws.amazon.com/compare/the-difference-between-relational-and-non-relational-databases/>
- **B.** Guaranteeing strict ACID compliance for all transactions is a defining characteristic of relational databases. Non-relational databases typically follow the BASE model, prioritizing availability and partition tolerance over strict transactional consistency. Reference: <https://aws.amazon.com/compare/the-difference-between-acid-and-base-database/>
- **C.** Requiring a predefined schema is a characteristic of relational databases, which enforce fixed column definitions and data types before data can be stored. Non-relational databases use flexible schemas and do not impose this constraint, making this incorrect as a reason to select NoSQL. Reference: <https://aws.amazon.com/relational-database/>
- **D.** Non-relational databases are designed to scale out horizontally by partitioning and distributing data across multiple servers. This enables organizations to handle unpredictable and rapidly growing data volumes by adding more nodes to the cluster rather than upgrading a single server. Reference: <https://aws.amazon.com/compare/the-difference-between-relational-and-non-relational-databases/>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDA0-002%2086b04fc0%5D%20A%20company%20needs%20a%20database%20to%20ingest%20real-time%20data%20from%20tho&exam=DA0-002&question=86b04fc0>)

</details>

## <a id="q-0362ef7b"></a>Question 8 · ID 0362ef7b

*Domain: Data Analysis*

A data analyst is structuring a PowerPoint presentation to communicate inventory analysis findings to department managers. Which of the following best describes the recommended narrative structure for the data story?

- **A.** An executive summary followed by raw data tables and a detailed methodology appendix
- **B.** A beginning with context, a middle presenting evidence, and a conclusion driving action
- **C.** A chronological walkthrough of every data transformation step taken during the analysis
- **D.** An introductory agenda slide, standalone charts with no narrative, and a contact slide

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** This structure resembles a formal research paper rather than a narrative data story. Providing raw data tables and a methodology appendix may overwhelm department managers who need clear, actionable insights rather than technical documentation about how the analysis was performed. Reference: <https://www.comptia.org/certifications/data>
- **B.** An effective data story requires a beginning, middle, and conclusion. The beginning establishes context around the problem or question, the middle presents supporting data and evidence through visuals, and the conclusion provides a clear call to action. This narrative arc guides the audience logically toward informed decisions. Reference: <https://www.comptia.org/certifications/data>
- **C.** Presenting a step-by-step walkthrough of data preparation focuses on how the analysis was conducted rather than what the results mean. This approach lacks a narrative arc and does not help managers understand the business implications or recommended next steps. Reference: <https://www.comptia.org/certifications/data>
- **D.** Standalone charts without a connecting narrative leave the audience to interpret the data independently. Without context explaining why the data matters and a conclusion guiding next steps, the audience may misinterpret the findings or fail to act on them. Reference: <https://www.comptia.org/certifications/data>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDA0-002%200362ef7b%5D%20A%20data%20analyst%20is%20structuring%20a%20PowerPoint%20presentation%20to%20c&exam=DA0-002&question=0362ef7b>)

</details>

## <a id="q-2ff04c1d"></a>Question 9 · ID 2ff04c1d

*Domain: Data Governance*

A data analyst should only be able to query sensitive financial datasets during business hours, from a corporate network, and while assigned to an active audit project. Which of the following access control models BEST supports enforcing all of these conditions simultaneously?

- **A.** Discretionary access control (DAC)
- **B.** Attribute-based access control (ABAC)
- **C.** Access control lists (ACLs)
- **D.** Role-based access control (RBAC)

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** DAC allows resource owners to grant access to other users at their discretion. It does not provide a mechanism for enforcing dynamic conditions such as business hours or network location as part of an automated access decision. Reference: <https://csrc.nist.gov/projects/attribute-based-access-control>
- **B.** ABAC evaluates attributes of the user, the resource, and the environment to make dynamic authorization decisions. Conditions such as time of access, network location, and project assignment are evaluated together in real time, making ABAC ideal for enforcing multiple contextual factors simultaneously. Reference: <https://csrc.nist.gov/projects/attribute-based-access-control>
- **C.** ACLs define specific permissions for individual users or groups on specific resources. They do not natively incorporate evaluation of environmental attributes such as time of day or geographic location as part of the access control decision. Reference: <https://csrc.nist.gov/projects/attribute-based-access-control>
- **D.** RBAC assigns permissions based on predefined roles aligned with job functions. While effective for static access needs, RBAC does not natively evaluate dynamic environmental conditions such as time of day or network location without creating numerous additional roles. Reference: <https://csrc.nist.gov/projects/role-based-access-control>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDA0-002%202ff04c1d%5D%20A%20data%20analyst%20should%20only%20be%20able%20to%20query%20sensitive%20financ&exam=DA0-002&question=2ff04c1d>)

</details>

## <a id="q-9ff6a6da"></a>Question 10 · ID 9ff6a6da

*Domain: Data Acquisition and Preparation*

A data analyst creates a histogram of daily temperatures recorded by a sensor over one year and notices that the bin at exactly 0 degrees has an unusually tall bar compared to adjacent bins. Which of the following data quality issues should the analyst investigate?

- **A.** An incorrect bin width setting distorting the frequency display
- **B.** Default values substituted for missing sensor readings
- **C.** A bimodal distribution caused by seasonal temperature changes
- **D.** Outlier temperatures recorded during unusual weather events

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Incorrect bin width can affect how data is grouped and displayed in a histogram, potentially making some bars appear taller or shorter. However, an isolated spike at a single round value like 0 degrees that dramatically exceeds adjacent bins is more indicative of a data quality problem than a binning configuration issue. Reference: <https://www.comptia.org/certifications/data>
- **B.** An unusually tall bar at exactly 0 degrees in a temperature histogram is a common indicator that missing or failed sensor readings were recorded as a default value of zero. During data exploration, histograms can reveal such placeholder values as unexpected spikes at specific values, alerting the analyst to clean the affected records. Reference: <https://www.comptia.org/certifications/data>
- **C.** A bimodal distribution would appear as two distinct peaks in the histogram corresponding to different temperature ranges across seasons. A single isolated spike at exactly 0 degrees that is disproportionately tall compared to adjacent bins is more characteristic of a data entry issue than a natural seasonal pattern. Reference: <https://www.comptia.org/certifications/data>
- **D.** Outlier temperatures typically appear as isolated bars at the extreme ends of a histogram, far from the main distribution of values. A spike at exactly 0 degrees that dramatically exceeds surrounding bins is more consistent with a data quality issue such as default value substitution rather than genuine extreme weather. Reference: <https://www.comptia.org/certifications/data>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDA0-002%209ff6a6da%5D%20A%20data%20analyst%20creates%20a%20histogram%20of%20daily%20temperatures%20rec&exam=DA0-002&question=9ff6a6da>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by CompTIA. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← CompTIA exams](../README.md) · [All exams](../../README.md)
