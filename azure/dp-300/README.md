[← Azure exams](../README.md) · [All exams](../../README.md)

# Azure DP-300: Database Administrator Associate — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [20 more free questions and the full practice exam](<https://nex-arc-learning.com/azure/dp-300>)

## <a id="q-bc71f3b7"></a>Question 1 · ID bc71f3b7

*Domain: Monitor, configure, and optimize database resources*

You have an Azure SQL Database named db1. After a firewall change, a branch office's clients can't connect for two hours, yet db1's Availability metric shows 100 percent for every minute because other clients connect successfully. You need to confirm the branch failures and identify their cause. What should you use?

- **A.** System Errors split by Error
- **B.** The Availability metric itself
- **C.** User Errors split by Error
- **D.** Successful Connections by client driver

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Failed Connections : System Errors is a separate database metric that counts failures caused by internal service errors; firewall blocks are user-correctable errors. References: <https://learn.microsoft.com/en-us/azure/azure-sql/database/monitoring-metrics-alerts> and <https://learn.microsoft.com/en-us/azure/azure-monitor/reference/supported-metrics/microsoft-sql-servers-databases-metrics>
- **B.** Availability reports 100 percent whenever at least one connection succeeds or all failures are user errors, so it can't show the branch office's blocked connections. Reference: <https://learn.microsoft.com/en-us/azure/azure-sql/database/monitoring-metrics-alerts>
- **C.** Availability is 100 percent for a minute if at least one connection succeeds, so it hides the branch failures; Failed Connections : User Errors counts user-correctable failures such as firewall blocks and can be split by the Error dimension. Reference: <https://learn.microsoft.com/en-us/azure/azure-sql/database/monitoring-metrics-alerts>
- **D.** Successful Connections counts connections that were established, so it can't show the attempts the firewall blocked; firewall issues are a common cause of connection errors to investigate. References: <https://learn.microsoft.com/en-us/azure/azure-sql/database/monitoring-metrics-alerts> and <https://learn.microsoft.com/en-us/azure/azure-sql/database/troubleshoot-common-errors-issues>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDP-300%20bc71f3b7%5D%20You%20have%20an%20Azure%20SQL%20Database%20named%20db1.%20After%20a%20firewall%20c&exam=DP-300&question=bc71f3b7>)

</details>

## <a id="q-109c462d"></a>Question 2 · ID 109c462d

*Domain: Implement a secure environment*

You have an Azure SQL logical server named SQL1. An App Service app named App1 uses virtual network integration with Subnet3 of VNet3, and Allow Azure services and resources to access this server is ON. You need to configure network access to meet the following requirements: - App1 must reach SQL1 at a private IP address. - SQL1 must accept no public endpoint connections. What should you do?

- **A.** Keep the setting; add a database-level IP rule
- **B.** Add a private endpoint; deny public access
- **C.** Turn the setting off; add App1's outbound IP rules
- **D.** Add a Subnet3 VNet rule; turn the setting off

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Allow Azure services admits Azure resources from any customer's subscription through the public endpoint, and IP rules are public endpoint allowances too. Reference: <https://learn.microsoft.com/en-us/azure/azure-sql/database/firewall-configure>
- **B.** A private endpoint gives SQL1 a private IP address that VNet-integrated services such as App Service web apps can use, and Deny public network access then allows only private endpoint connections, which also ends the Allow Azure services path. References: <https://learn.microsoft.com/en-us/azure/azure-sql/database/private-endpoint-overview> and <https://learn.microsoft.com/en-us/azure/azure-sql/database/connectivity-settings>
- **C.** IP firewall rules admit connections through the public endpoint, which the requirements forbid. References: <https://learn.microsoft.com/en-us/azure/azure-sql/database/firewall-configure> and <https://learn.microsoft.com/en-us/azure/azure-sql/database/connectivity-settings>
- **D.** A virtual network rule admits a service endpoint subnet at the public endpoint and doesn't give SQL1 a private IP address. References: <https://learn.microsoft.com/en-us/azure/azure-sql/database/vnet-service-endpoint-rule-overview> and <https://learn.microsoft.com/en-us/azure/azure-sql/database/private-endpoint-overview>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDP-300%20109c462d%5D%20You%20have%20an%20Azure%20SQL%20logical%20server%20named%20SQL1.%20An%20App%20Serv&exam=DP-300&question=109c462d>)

</details>

## <a id="q-88c1875f"></a>Question 3 · ID 88c1875f

*Domain: Configure and manage automation of tasks*

You have a SQL Server on Azure Virtual Machines instance named SQLVM1. You disabled a schedule named Sched1, which is attached to a job named Job1. Job1 has no other schedules. The job history shows that Job1 ran yesterday. What is a possible cause?

- **A.** A disabled schedule still runs its first job
- **B.** Disabled schedules apply after an Agent restart
- **C.** An alert response or a user started Job1
- **D.** Schedules can be disabled only by using sp\_update\_job

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** When a job schedule is not enabled, the schedule is not enabled for any job that uses it, including the first job attached to it. Reference: <https://learn.microsoft.com/en-us/ssms/agent/create-and-attach-schedules-to-jobs>
- **B.** When a schedule is not enabled, it is not enabled for any job that uses it, and no restart is required for that state. Reference: <https://learn.microsoft.com/en-us/ssms/agent/create-and-attach-schedules-to-jobs>
- **C.** When a schedule is not enabled, the job can still run in response to an alert or when a user runs the job manually. The run\_requested\_source column in sp\_help\_jobactivity identifies schedule, alert, startup or user requests. References: <https://learn.microsoft.com/en-us/ssms/agent/create-and-attach-schedules-to-jobs> and <https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-help-jobactivity-transact-sql>
- **D.** Schedules have their own @<!-- -->enabled setting in sp\_update\_schedule. When it is 0, no jobs run on that schedule. Reference: <https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-update-schedule-transact-sql>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDP-300%2088c1875f%5D%20You%20have%20a%20SQL%20Server%20on%20Azure%20Virtual%20Machines%20instance%20nam&exam=DP-300&question=88c1875f>)

</details>

## <a id="q-49defb7f"></a>Question 4 · ID 49defb7f

*Domain: Implement a secure environment*

You have an Azure SQL Database named db1. An app named App3 uses Microsoft.Data.SqlClient to query a column encrypted with Always Encrypted. App3User holds both VIEW ANY key definition permissions, and App3's identity can use the column master key in its key vault. Queries return binary ciphertext, and parameterized inserts fail. You need App3 to work with plaintext values. What should you do?

- **A.** Grant ALTER ANY COLUMN MASTER KEY to App3
- **B.** Set Column Encryption Setting=Enabled
- **C.** Add the App3 user to the db\_datareader role
- **D.** Turn on TDE with a customer-managed key

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Key management permissions aren't needed to query encrypted columns; App3 already holds the permissions that querying requires. Reference: <https://learn.microsoft.com/en-us/sql/relational-databases/security/encryption/always-encrypted-database-engine>
- **B.** Always Encrypted is transparent only when the driver is enabled for it: the Always Encrypted-enabled driver encrypts parameters before sending them and decrypts query results, which SqlClient does when the connection string sets Column Encryption Setting=Enabled. References: <https://learn.microsoft.com/en-us/sql/relational-databases/security/encryption/always-encrypted-database-engine> and <https://learn.microsoft.com/en-us/sql/connect/ado-net/sql/sqlclient-support-always-encrypted>
- **C.** App3 can already read the column, because it receives ciphertext; the missing piece is client-side decryption by the driver. Reference: <https://learn.microsoft.com/en-us/sql/connect/ado-net/sql/sqlclient-support-always-encrypted>
- **D.** TDE encrypts data at rest on the server and doesn't decrypt Always Encrypted values for a client. Reference: <https://learn.microsoft.com/en-us/azure/azure-sql/database/transparent-data-encryption-tde-overview>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDP-300%2049defb7f%5D%20You%20have%20an%20Azure%20SQL%20Database%20named%20db1.%20An%20app%20named%20App3%20&exam=DP-300&question=49defb7f>)

</details>

## <a id="q-7d6f6be3"></a>Question 5 · ID 7d6f6be3

*Domain: Monitor, configure, and optimize database resources*

You have a SQL Server 2022 database at compatibility level 160 with Query Store in READ\_WRITE mode. Several short, frequently repeated queries run in parallel and spend more time coordinating threads than working. You need the engine to test lower parallelism for those queries and keep only verified improvements. What should you enable?

- **A.** DOP\_FEEDBACK = ON
- **B.** CE\_FEEDBACK = ON
- **C.** PARAMETER\_SNIFFING = OFF
- **D.** ROW\_MODE\_MEMORY\_GRANT\_FEEDBACK = ON

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** DOP feedback identifies parallelism inefficiencies for repeating queries and lowers the DOP for the next execution, keeping only verified feedback. It isn't enabled by default in SQL Server 2022; you enable the DOP\_FEEDBACK database scoped configuration, and Query Store must be in read write state. References: <https://learn.microsoft.com/en-us/sql/relational-databases/performance/intelligent-query-processing-degree-parallelism-feedback> and <https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-database-scoped-configuration-transact-sql>
- **B.** CE feedback adjusts cardinality estimation model assumptions when estimates are wrong. It doesn't adjust the degree of parallelism. Reference: <https://learn.microsoft.com/en-us/sql/relational-databases/performance/intelligent-query-processing-cardinality-estimation-feedback>
- **C.** Turning off parameter sniffing makes the optimizer use average density. It doesn't test lower DOP values. Reference: <https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-database-scoped-configuration-transact-sql>
- **D.** Memory grant feedback learns memory grant sizes. It doesn't change the degree of parallelism. Reference: <https://learn.microsoft.com/en-us/sql/relational-databases/performance/intelligent-query-processing-memory-grant-feedback>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDP-300%207d6f6be3%5D%20You%20have%20a%20SQL%20Server%202022%20database%20at%20compatibility%20level%201&exam=DP-300&question=7d6f6be3>)

</details>

## <a id="q-2cd69e23"></a>Question 6 · ID 2cd69e23

*Domain: Configure and manage automation of tasks*

You are scripting the creation of an Azure SQL Managed Instance named SQLMI2 by using az sql mi create. The script passes --subnet MISubnet, which is the subnet's name rather than its resource ID, and the subnet is in the virtual network VNet1. Validation fails. What should you do?

- **A.** Run az sql mi update after creation.
- **B.** Add --vnet-name VNet1 to the command.
- **C.** Add --location to match the VNet.
- **D.** Add --instance-pool-name with the VNet name.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** az sql mi update modifies an existing instance; the create command still needs a resolvable subnet before the instance can exist. Reference: <https://learn.microsoft.com/en-us/cli/azure/sql/mi>
- **B.** \--subnet accepts the name or ID of the subnet; if a subnet name is provided, --vnet-name must also be provided so the instance can be placed in that subnet. Reference: <https://learn.microsoft.com/en-us/cli/azure/sql/mi>
- **C.** The location doesn't resolve a subnet name; a subnet given by name requires --vnet-name, or you can pass the subnet's resource ID. References: <https://learn.microsoft.com/en-us/cli/azure/sql/mi> and <https://learn.microsoft.com/en-us/azure/templates/microsoft.sql/managedinstances>
- **D.** \--instance-pool-name places the instance in an instance pool; it doesn't identify the virtual network that contains the subnet. References: <https://learn.microsoft.com/en-us/cli/azure/sql/mi> and <https://learn.microsoft.com/en-us/powershell/module/az.sql/new-azsqlinstance>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDP-300%202cd69e23%5D%20You%20are%20scripting%20the%20creation%20of%20an%20Azure%20SQL%20Managed%20Insta&exam=DP-300&question=2cd69e23>)

</details>

## <a id="q-4bce6869"></a>Question 7 · ID 4bce6869

*Domain: Plan and implement data platform resources*

You manage a vCore-based elastic pool with 20 vCores. To guarantee resources for each tenant, you plan to set the per-database minimum to 2 vCores. You need to determine how many databases the pool will be able to hold after the change. What determines the maximum number of databases?

- **A.** Always 500 databases per pool
- **B.** Total pool vCores divided by the per-database min
- **C.** The pool's storage divided by 1 GB
- **D.** Pool vCores divided by the per-database max

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** A pool has a maximum number of databases, but a per-database minimum above 0 lowers the number that fits because each database reserves its minimum. References: <https://learn.microsoft.com/en-us/azure/azure-sql/database/resource-limits-vcore-elastic-pools> and <https://learn.microsoft.com/en-us/azure/azure-sql/database/elastic-pool-overview>
- **B.** A per-database minimum above 0 reserves resources for every database, which limits how many databases can be added. With a 2-vCore minimum in a 20-vCore pool, you can't add more than 10 databases. References: <https://learn.microsoft.com/en-us/azure/azure-sql/database/resource-limits-vcore-elastic-pools> and <https://learn.microsoft.com/en-us/azure/azure-sql/database/elastic-pool-overview> and <https://learn.microsoft.com/en-us/azure/azure-sql/database/elastic-pool-manage>
- **C.** Pool storage limits the total data size of member databases, but the reserved minimum vCores determine how many databases can be added in this case. Reference: <https://learn.microsoft.com/en-us/azure/azure-sql/database/resource-limits-vcore-elastic-pools>
- **D.** The maximum caps how much one database can use; databases can share the pool up to that cap. It's the reserved minimum that limits the database count. References: <https://learn.microsoft.com/en-us/azure/azure-sql/database/resource-limits-vcore-elastic-pools> and <https://learn.microsoft.com/en-us/azure/azure-sql/database/elastic-pool-overview>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDP-300%204bce6869%5D%20You%20manage%20a%20vCore-based%20elastic%20pool%20with%2020%20vCores.%20To%20gua&exam=DP-300&question=4bce6869>)

</details>

## <a id="q-abcbc5d6"></a>Question 8 · ID abcbc5d6

*Domain: Plan and configure a high availability and disaster recovery (HA/DR) environment*

You have a SQL Server database named db1 that uses the full recovery model and has an unbroken chain of log backups. msdb.dbo.suspect\_pages lists over 900 damaged pages, all in one data file whose disk logs hardware errors. Other files are on healthy disks. You need to recover the damaged data onto healthy storage while restoring as little of db1 as you can. What should you do?

- **A.** Restore that file to a new disk
- **B.** Restore each damaged page in place
- **C.** Restore the entire database WITH MOVE
- **D.** Run DBCC CHECKDB with REPAIR\_REBUILD

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Page restore targets isolated damaged pages. When many pages in one file are damaged, and especially when they point to a failing device, Microsoft recommends restoring the file, possibly to another location, and then repairing the device. A file restore restores only that file, not the whole database. References: <https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/restore-pages-sql-server> and <https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/file-restores-full-recovery-model> and <https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/restore-a-database-to-a-new-location-sql-server>
- **B.** Page restore is for isolated pages; with more than a few damaged pages in a file, restoring the whole file is generally more efficient. Restoring the pages in place also keeps the data on the failing disk. References: <https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/restore-pages-sql-server> and <https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/file-restores-full-recovery-model>
- **C.** Restoring the whole database to new locations would work but restores far more than the single damaged file. A file restore recovers only the damaged file and can relocate it. References: <https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/file-restores-full-recovery-model> and <https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/restore-a-database-to-a-new-location-sql-server>
- **D.** REPAIR\_REBUILD performs only repairs that have no possibility of data loss, such as rebuilding indexes, and requires single-user mode. It doesn't restore damaged data pages from backup or move them off the failing disk. References: <https://learn.microsoft.com/en-us/sql/t-sql/database-console-commands/dbcc-checkdb-transact-sql> and <https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/restore-pages-sql-server>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDP-300%20abcbc5d6%5D%20You%20have%20a%20SQL%20Server%20database%20named%20db1%20that%20uses%20the%20full%20&exam=DP-300&question=abcbc5d6>)

</details>

## <a id="q-4f3ebf39"></a>Question 9 · ID 4f3ebf39

*Domain: Plan and implement data platform resources*

You have two databases named SalesDb and RefDb in Azure SQL Database. A report uses three-part names to join SalesDb tables to RefDb tables. Company policy requires the databases to remain in Azure SQL Database. You need the report to query RefDb from SalesDb. What should you use?

- **A.** Service Broker
- **B.** Elastic query
- **C.** One elastic pool
- **D.** A linked server

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Service Broker is a messaging feature that Azure SQL Database doesn't support, and it doesn't provide cross-database queries. Reference: <https://learn.microsoft.com/en-us/azure/azure-sql/database/features-comparison>
- **B.** Azure SQL Database doesn't support cross-database or three-part-name queries and refers you to elastic queries, which let a T-SQL query span multiple databases. References: <https://learn.microsoft.com/en-us/azure/azure-sql/database/features-comparison> and <https://learn.microsoft.com/en-us/azure/azure-sql/database/elastic-query-overview>
- **C.** Placing both databases in an elastic pool shares compute and storage resources but doesn't enable three-part-name queries between them. References: <https://learn.microsoft.com/en-us/azure/azure-sql/database/elastic-pool-overview> and <https://learn.microsoft.com/en-us/azure/azure-sql/database/features-comparison>
- **D.** Linked servers aren't supported in Azure SQL Database; the feature comparison points to elastic query instead. References: <https://learn.microsoft.com/en-us/azure/azure-sql/database/features-comparison> and <https://learn.microsoft.com/en-us/azure/azure-sql/database/elastic-query-overview>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDP-300%204f3ebf39%5D%20You%20have%20two%20databases%20named%20SalesDb%20and%20RefDb%20in%20Azure%20SQL%20&exam=DP-300&question=4f3ebf39>)

</details>

## <a id="q-ef56bbcf"></a>Question 10 · ID ef56bbcf

*Domain: Plan and configure a high availability and disaster recovery (HA/DR) environment*

db14 runs in an availability group on SQL Server VMs. It uses the FULL recovery model, with log backups every 10 minutes. At 14:32, a developer ran an UPDATE without a WHERE clause on dbo.Rates, and the change has reached every secondary replica. Rate changes made earlier today up to 14:31 must be preserved, and users must keep using db14. What should you do?

- **A.** Restore db14 in place to 14:31
- **B.** Restore a copy of db14 to 14:31 with STOPAT
- **C.** Restore this morning's full backup alone
- **D.** Restore a copy to 14:33 by using STOPAT

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Restoring over db14 makes the production database unavailable to users during the restore. Reference: <https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/restore-a-sql-server-database-to-a-point-in-time-full-recovery-model>
- **B.** Under the full recovery model, you can restore a database to a point in time from its full and log backups. Restore them as a new database with STOPAT set to 14:31; the new database holds the pre-update rates while db14 stays in use. References: <https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/restore-a-sql-server-database-to-a-point-in-time-full-recovery-model> and <https://learn.microsoft.com/en-us/sql/t-sql/statements/restore-statements-transact-sql>
- **C.** A point-in-time restore applies log backups after the full backup; the full backup alone doesn't contain the rate changes made after it was taken. Reference: <https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/restore-a-sql-server-database-to-a-point-in-time-full-recovery-model>
- **D.** STOPAT restores the database to the state it was in as of the specified time, so a 14:33 target includes the 14:32 update. Reference: <https://learn.microsoft.com/en-us/sql/t-sql/statements/restore-statements-arguments-transact-sql>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDP-300%20ef56bbcf%5D%20db14%20runs%20in%20an%20availability%20group%20on%20SQL%20Server%20VMs.%20It%20use&exam=DP-300&question=ef56bbcf>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Microsoft. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← Azure exams](../README.md) · [All exams](../../README.md)
