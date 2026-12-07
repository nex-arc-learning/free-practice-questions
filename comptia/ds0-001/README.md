[← CompTIA exams](../README.md) · [All exams](../../README.md)

# CompTIA DS0-001: DataSys+ — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [20 more free questions and the full practice exam](<https://nex-arc-learning.com/comptia/ds0-001>)

## <a id="q-f22d7fbc"></a>Question 1 · ID f22d7fbc

*Domain: Database deployment*

During a promotion, a migration script is interrupted midway by a dropped connection, leaving an environment in an unknown partial state. The team wants future migration scripts authored so that re-running them after such an interruption will neither fail nor create duplicate objects, supporting reliable reproducibility. Which characteristic should the migration scripts incorporate?

- **A.** Sequential version numbering alone, which by itself guarantees that any script can be safely executed repeatedly without side effects.
- **B.** Hard-coded DROP statements at the top of each script that remove all existing objects before recreating them on every execution.
- **C.** Conditional logic that first restores the environment from the latest full backup at the start of every run and then reapplies all pending schema changes from scratch each time.
- **D.** Idempotent statements that check whether each object already exists, producing the same result whether the script runs once or several times.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Version numbering controls ordering and tracks which scripts have run, but it does not make an individual script safe to re-execute; idempotency is a property of the statements themselves. Reference: <https://learn.microsoft.com/en-us/ef/core/managing-schemas/migrations/>
- **B.** Unconditional DROP-and-recreate destroys existing objects and any data they hold on each run, which is not safe re-execution and can cause data loss rather than idempotent behavior. Reference: <https://learn.microsoft.com/en-us/ef/core/managing-schemas/migrations/managing>
- **C.** Embedding a full restore in every migration run is destructive and impractical, discards committed data, and is far heavier than the targeted, repeatable behavior idempotent statements provide. Reference: <https://csrc.nist.gov/pubs/sp/800/34/r1/upd1/final>
- **D.** Idempotent migration scripts test for existing objects before acting, so re-running them after a partial failure safely converges on the intended state without errors or duplicates, supporting reproducible recovery. Reference: <https://learn.microsoft.com/en-us/ef/core/managing-schemas/migrations/applying>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDS0-001%20f22d7fbc%5D%20During%20a%20promotion%2C%20a%20migration%20script%20is%20interrupted%20midway&exam=DS0-001&question=f22d7fbc>)

</details>

## <a id="q-f582bdf6"></a>Question 2 · ID f582bdf6

*Domain: Data and database security*

Analysts can run ad hoc queries and export result sets to files that are uploaded to external collaboration tools. PANs are already tokenized in the core tables, but full card numbers occasionally appear in legacy free-text notes fields. The security team needs to detect and stop result sets and uploads that contain PAN data from leaving the network. Which of the following controls best addresses this requirement?

- **A.** Tokenize the legacy notes field so that any value exported from it contains only surrogate tokens rather than real card numbers
- **B.** Apply masking to all query interfaces so result sets reveal only the last four digits of any detected card number, and rely on analysts to manually remove sensitive content before uploading files to external collaboration tools
- **C.** Deploy content-inspection DLP rules that scan outbound exports, uploads, and network traffic for PAN patterns and block or quarantine any transfer containing card-number data
- **D.** Encrypt the notes column at rest so stored card numbers are unreadable, relying on the application to decrypt the values for authorized analysts

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Tokenizing one field reduces stored exposure there but provides no monitoring or control over the exfiltration channel itself; newly entered PANs or card numbers from other sources could still be exported and uploaded undetected. Reference: <https://docs-prv.pcisecuritystandards.org/Guidance%20Document/Tokenization/Tokenization-Product-Security-Guidelines.pdf>
- **B.** Masking is a display control and the manual-removal step depends on human diligence; it neither inspects outbound transfers nor automatically blocks PAN data leaving the network, leaving the exfiltration risk unaddressed. Reference: <https://learn.microsoft.com/en-us/sql/relational-databases/security/dynamic-data-masking>
- **C.** DLP performs content inspection on egress channels, recognizing PAN patterns in files and traffic regardless of which field they originated from, and blocking or quarantining the transfer — directly preventing exfiltration through the export and upload paths described. Reference: <https://learn.microsoft.com/en-us/purview/dlp-policy-design>
- **D.** Encryption at rest protects stored data, but once an authorized analyst decrypts and exports the values, no control inspects or blocks the outbound transfer, so it does not prevent leakage through the export channel. Reference: <https://csrc.nist.gov/pubs/sp/800/111/final>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDS0-001%20f582bdf6%5D%20Analysts%20can%20run%20ad%20hoc%20queries%20and%20export%20result%20sets%20to%20fi&exam=DS0-001&question=f582bdf6>)

</details>

## <a id="q-3ffe5792"></a>Question 3 · ID 3ffe5792

*Domain: Database management and maintenance*

A data warehouse table is loaded by nightly processes, and the team disabled automatic statistics updates to limit overhead. After months of incremental UPDATE operations that shifted the distribution of values in an indexed column, several reports now run with poor execution plans. A fragmentation check shows the relevant index is only 3 percent fragmented. The administrator must restore efficient plans using the least disruptive action. Which action is most appropriate?

- **A.** Reorganize the index online to compact its leaf-level pages and improve the execution plans.
- **B.** Lower the index fill factor so additional free space accommodates the shifted values.
- **C.** Update the statistics on the index so the optimizer reflects the changed data distribution.
- **D.** Rebuild the index offline to fully recreate its pages, regenerate statistics, and schedule a recurring weekly full rebuild job to prevent any future plan degradation across the reporting workload.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** At 3 percent fragmentation reorganizing is unnecessary and below the recommended threshold; it also does not update statistics, so it would not correct the optimizer's stale estimates. Reference: <https://learn.microsoft.com/en-us/sql/relational-databases/indexes/reorganize-and-rebuild-indexes>
- **B.** Adjusting fill factor only changes page free space for future writes and requires a rebuild to apply; it does not refresh statistics or fix the cardinality estimates driving the bad plans.
- **C.** With fragmentation at only 3 percent, the physical structure is healthy; the degraded plans stem from stale statistics caused by the distribution shift and disabled auto-update, so refreshing statistics is the targeted, least disruptive fix. Reference: <https://learn.microsoft.com/en-us/sql/relational-databases/statistics/statistics>
- **D.** An offline rebuild imposes downtime and is wasteful for a 3 percent fragmented index, and committing to recurring weekly rebuilds adds ongoing overhead well beyond what a simple statistics update requires. Reference: <https://learn.microsoft.com/en-us/sql/relational-databases/indexes/reorganize-and-rebuild-indexes>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDS0-001%203ffe5792%5D%20A%20data%20warehouse%20table%20is%20loaded%20by%20nightly%20processes%2C%20and%20t&exam=DS0-001&question=3ffe5792>)

</details>

## <a id="q-1258b54f"></a>Question 4 · ID 1258b54f

*Domain: Database deployment*

A NoSQL document database is scheduled to go live for a high-traffic mobile app. Operations has verified replication is healthy and that the app can open connections to each node. Leadership wants proof that when request volume spikes far above the projected peak of 8,000 concurrent connections, the cluster will reach a predictable saturation limit instead of cascading into an outage. Which validation activity should the DBA prioritize before approving go-live?

- **A.** Connectivity testing
- **B.** Stress testing
- **C.** Load testing
- **D.** Schema validation

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Connectivity testing confirms only that the application can reach and authenticate to each cluster node, which has already been verified; it imposes no load and cannot reveal a saturation threshold. Reference: <https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ConnectToInstance.html>
- **B.** Stress testing pushes request volume past the projected 8,000 concurrent connections to find the cluster's saturation point and confirm it fails predictably rather than cascading into an outage. It is the only listed activity that exposes the capacity limit under saturation. Reference: <https://learn.microsoft.com/en-us/azure/well-architected/performance-efficiency/performance-test>
- **C.** Load testing reproduces the projected peak to confirm acceptable performance under expected demand, but it deliberately avoids exceeding capacity and therefore cannot demonstrate how the cluster behaves when traffic surges well beyond the forecast. Reference: <https://docs.aws.amazon.com/wellarchitected/latest/framework/rel_testing_resiliency_test_non_functional.html>
- **D.** Schema validation checks that document structures and indexes conform to the intended data model, an organizational correctness check that provides no information about how the cluster responds to traffic far above its projected peak. Reference: <https://learn.microsoft.com/en-us/sql/ssdt/how-to-use-schema-compare-to-compare-different-database-definitions>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDS0-001%201258b54f%5D%20A%20NoSQL%20document%20database%20is%20scheduled%20to%20go%20live%20for%20a%20high&exam=DS0-001&question=1258b54f>)

</details>

## <a id="q-3a280bad"></a>Question 5 · ID 3a280bad

*Domain: Database fundamentals*

A DBA suspects that a Hibernate-based application is generating an excessive number of SQL queries that degrade database server performance. Which of the following Hibernate configuration approaches would best help quantify the total number of queries and identify the source of the problem?

- **A.** Increasing hibernate.jdbc.batch\_size to reduce the total number of roundtrips for write operations
- **B.** Enabling hibernate.generate\_statistics to collect query counts and session metrics
- **C.** Configuring hibernate.hbm2ddl.auto to validate the database schema against entity mappings
- **D.** Setting hibernate.format\_sql to true to improve the readability of generated SQL statements

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** The hibernate.jdbc.batch\_size property groups multiple INSERT, UPDATE, or DELETE statements into batches for more efficient execution of write operations. While this improves write performance by reducing roundtrips, it does not help identify or quantify excessive SELECT query counts that characterize N+1 read problems. Reference: <https://docs.jboss.org/hibernate/orm/6.4/userguide/html_single/Hibernate_User_Guide.html>
- **B.** Setting hibernate.generate\_statistics to true enables Hibernate's internal statistics engine, which tracks metrics such as the total number of SQL statements executed, entity load counts, collection fetch counts, and cache hit ratios. These metrics help pinpoint whether N+1 queries or other patterns are causing excessive database load. Reference: <https://docs.jboss.org/hibernate/orm/6.4/userguide/html_single/Hibernate_User_Guide.html> and <https://www.comptia.org/certifications/datasys>
- **C.** The hibernate.hbm2ddl.auto property controls schema generation behavior such as creating, updating, or validating database tables at application startup. Setting it to 'validate' checks that entity mappings match the existing database schema but does not monitor runtime query execution counts or collect performance data. Reference: <https://docs.jboss.org/hibernate/orm/6.4/userguide/html_single/Hibernate_User_Guide.html>
- **D.** The hibernate.format\_sql property adds formatting such as indentation and line breaks to logged SQL statements for easier visual inspection. While this helps with reading individual queries, it does not collect or report aggregate query execution counts or provide quantitative performance metrics for analysis. Reference: <https://docs.jboss.org/hibernate/orm/6.4/userguide/html_single/Hibernate_User_Guide.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDS0-001%203a280bad%5D%20A%20DBA%20suspects%20that%20a%20Hibernate-based%20application%20is%20generat&exam=DS0-001&question=3a280bad>)

</details>

## <a id="q-48b758c2"></a>Question 6 · ID 48b758c2

*Domain: Business continuity*

A high-change OLTP database must meet a 10-minute recovery point objective and a strict recovery time objective that demands the fastest possible restore. The nightly maintenance window and backup storage are both generous, so backup size is not a limiting factor. The administrator is finalizing the backup design. Which combination best satisfies both the tight restore-time and the short data-loss requirements?

- **A.** Use the full recovery model with periodic full and differential backups plus transaction log backups every few minutes, so a restore applies few files and the recent logs limit data loss.
- **B.** Use the simple recovery model with hourly full backups and frequent differential backups throughout the day, accepting that the database can be restored only to the most recent backup but gaining very fast restores because no transaction logs must be replayed.
- **C.** Use the full recovery model with nightly full backups followed by a long chain of incremental backups plus transaction log backups every few minutes.
- **D.** Use the simple recovery model with a nightly full backup and transaction log backups every few minutes to satisfy the short recovery point objective.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** The full recovery model enables frequent log backups that bound data loss to the log interval, meeting the short RPO. Pairing the full with a differential keeps the restore to a full, one differential, and recent logs — the fewest files — which best satisfies the tight RTO. Reference: <https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/recovery-models-sql-server>
- **B.** Simple recovery offers no log backups, so the best achievable RPO is the gap to the last data backup — far short of 10 minutes — and hourly fulls plus frequent differentials only approximate, never guarantee, the objective while wasting resources. Reference: <https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/recovery-models-sql-server>
- **C.** Frequent log backups would meet the RPO, but recovering through a long ordered chain of incrementals adds many restore steps and lengthens restore time, conflicting with the requirement for the fastest possible restore. Reference: <https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/full-database-backups-sql-server>
- **D.** This is technically impossible: the simple recovery model does not permit transaction log backups because the log is automatically truncated. Without log backups the design cannot achieve a 10-minute RPO. Reference: <https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/recovery-models-sql-server>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDS0-001%2048b758c2%5D%20A%20high-change%20OLTP%20database%20must%20meet%20a%2010-minute%20recovery%20p&exam=DS0-001&question=48b758c2>)

</details>

## <a id="q-94993e2b"></a>Question 7 · ID 94993e2b

*Domain: Database fundamentals*

An application uses an ORM to load Customer entities and their related Order records. Monitoring shows that for every customer returned by a list operation, the ORM issues a separate follow-up query to fetch that customer's orders, producing hundreds of small round-trips and high database server load. The team wants to retrieve customers together with their orders while minimizing the number of generated queries. Which approach best meets this requirement?

- **A.** Configure eager loading so the ORM retrieves customers and their related orders together in a single join query.
- **B.** Keep lazy loading enabled but raise the connection pool size and add more database server memory so the many individual order queries each complete faster and the overall volume of round-trips becomes less noticeable.
- **C.** Disable change tracking on the ORM context so each order query returns its results more quickly.
- **D.** Switch the entities to a table-per-hierarchy mapping so orders are stored in the same table as customers.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Eager loading instructs the ORM to fetch related entities in the same query as the parent, typically by generating a join. This collapses the many per-customer follow-up queries into one statement, eliminating the N+1 round-trip pattern and reducing server load during list operations. Reference: <https://learn.microsoft.com/en-us/ef/core/querying/related-data/eager>
- **B.** This leaves the N+1 query pattern in place and only attempts to make each of the many queries faster; the root cause is the number of generated queries, which extra memory and connections do not reduce, so the server still processes hundreds of statements. Reference: <https://learn.microsoft.com/en-us/ef/core/performance/modeling-for-performance>
- **C.** Disabling change tracking can reduce per-query overhead for read-only work, but it does not change how many queries the ORM issues. The N+1 pattern of one follow-up query per customer remains, so the round-trip volume and server load are unchanged. Reference: <https://learn.microsoft.com/en-us/ef/core/querying/related-data/eager>
- **D.** Table-per-hierarchy is an inheritance mapping for subtypes of one class, not a way to model a parent-child relationship between distinct Customer and Order entities; merging unrelated entities into one table is incorrect and would not resolve the N+1 query behavior. Reference: <https://learn.microsoft.com/en-us/ef/core/modeling/inheritance>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDS0-001%2094993e2b%5D%20An%20application%20uses%20an%20ORM%20to%20load%20Customer%20entities%20and%20the&exam=DS0-001&question=94993e2b>)

</details>

## <a id="q-60d462a9"></a>Question 8 · ID 60d462a9

*Domain: Data and database security*

A database administrator needs to provide SELECT and INSERT access on the Invoices table to all members of the accounting department. Which of the following approaches best implements Role-Based Access Control?

- **A.** Create a separate database role for each accounting user and grant SELECT and INSERT to each role
- **B.** Create a database role, grant SELECT and INSERT on Invoices to the role, and add each accounting user to the role
- **C.** Grant SELECT and INSERT on the Invoices table to the public database role for universal access
- **D.** Grant SELECT and INSERT on Invoices directly to each accounting user account without using roles

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Creating a separate role for each individual user defeats the purpose of RBAC, which groups users with shared job functions into common roles. This approach provides no centralization benefit and results in the same administrative overhead as granting permissions directly to each user. Reference: <https://csrc.nist.gov/projects/role-based-access-control>
- **B.** In RBAC, permissions are assigned to roles representing job functions, and users are added to roles to inherit those permissions. This approach centralizes permission management, simplifies administration when staff changes occur, and follows the NIST RBAC model where all access is mediated through roles. Reference: <https://csrc.nist.gov/projects/role-based-access-control>
- **C.** Granting permissions to the public role makes them available to every database user, not just accounting personnel. This violates the principle of least privilege by providing unnecessary access to users who do not require it for their job function. Reference: <https://learn.microsoft.com/en-us/sql/relational-databases/security/authentication-access/database-level-roles>
- **D.** Granting permissions directly to individual user accounts bypasses role-based management and significantly increases administrative overhead. This approach does not follow RBAC because permissions are not organized through roles based on job functions, making auditing and maintenance more difficult. Reference: <https://learn.microsoft.com/en-us/sql/relational-databases/security/authentication-access/database-level-roles>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDS0-001%2060d462a9%5D%20A%20database%20administrator%20needs%20to%20provide%20SELECT%20and%20INSERT%20&exam=DS0-001&question=60d462a9>)

</details>

## <a id="q-d10e7171"></a>Question 9 · ID d10e7171

*Domain: Database management and maintenance*

A web application begins generating timeout errors during peak hours with the message: 'The timeout period elapsed prior to obtaining a connection from the pool. All pooled connections were in use and max pool size was reached.' Which of the following is the most likely cause of this error?

- **A.** The database server storage subsystem lacks sufficient IOPS to process the authentication handshake for each incoming connection request
- **B.** Application code is not closing database connections after use, causing the pool to fill with leaked connections
- **C.** The TLS encryption configuration on the database server is incompatible with the connection pool settings defined in the application
- **D.** The database server firewall is intermittently blocking inbound connections from the application during periods of peak traffic

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Insufficient storage IOPS would cause slow query execution and potentially server-side connection timeouts, but the error message specifically references the client-side connection pool being exhausted. This indicates a client connection management problem rather than a server-side storage performance bottleneck. Reference: <https://learn.microsoft.com/en-us/dotnet/framework/data/adonet/sql-server-connection-pooling>
- **B.** When application code opens database connections but fails to explicitly close or dispose of them, those connections remain checked out of the pool indefinitely. As more connections leak, the pool reaches its maximum size and new requests time out waiting for an available connection. The recommended permanent fix is ensuring all connections are properly closed after use. Reference: <https://learn.microsoft.com/en-us/dotnet/framework/data/adonet/sql-server-connection-pooling>
- **C.** TLS encryption mismatches would cause connection establishment failures or SSL handshake errors during the initial connection attempt rather than pool exhaustion timeouts. Encryption issues prevent new connections from being created rather than causing all existing pooled connections to become unavailable. Reference: <https://learn.microsoft.com/en-us/dotnet/framework/data/adonet/sql-server-connection-pooling>
- **D.** A firewall blocking connections would produce network-level errors such as connection refused or host unreachable rather than a pool exhaustion timeout. The error message specifically indicates that all pooled connections are in use, pointing to a client-side connection management issue rather than a network access control problem. Reference: <https://learn.microsoft.com/en-us/dotnet/framework/data/adonet/sql-server-connection-pooling>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDS0-001%20d10e7171%5D%20A%20web%20application%20begins%20generating%20timeout%20errors%20during%20pe&exam=DS0-001&question=d10e7171>)

</details>

## <a id="q-6f076fa8"></a>Question 10 · ID 6f076fa8

*Domain: Database management and maintenance*

A database administrator executes an ALTER TABLE statement to add a new nullable column to a production table. Which of the following actions should the administrator take next to maintain documentation accuracy?

- **A.** Increase the frequency of differential database backup operations
- **B.** Rebuild all table indexes to accommodate the schema change
- **C.** Reconfigure the database authentication method and access controls
- **D.** Update the data dictionary with the new column details

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Adjusting backup frequency is a business continuity decision based on data change rates and recovery objectives. Adding a single column does not inherently change the organization's recovery requirements and does not address the need to document the schema modification. Reference: <https://www.comptia.org/certifications/datasys>
- **B.** Rebuilding indexes is a performance maintenance task triggered by index fragmentation, not a required documentation step after adding a column. Existing indexes are unaffected unless the new column is explicitly added to an index definition, and this action does not address documentation accuracy. Reference: <https://www.comptia.org/certifications/datasys>
- **C.** Authentication and access control configuration manages who can connect to the database and with what privileges. A schema change that adds a new column does not require modifications to authentication methods or login credentials and is unrelated to documentation maintenance. Reference: <https://www.comptia.org/certifications/datasys>
- **D.** When a schema change such as adding a new column is applied, the data dictionary must be updated to reflect the column's name, data type, nullability, default value, and business purpose. Maintaining the data dictionary after every schema modification ensures it remains an accurate metadata reference for all database stakeholders. Reference: <https://www.comptia.org/certifications/datasys>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDS0-001%206f076fa8%5D%20A%20database%20administrator%20executes%20an%20ALTER%20TABLE%20statement%20t&exam=DS0-001&question=6f076fa8>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by CompTIA. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← CompTIA exams](../README.md) · [All exams](../../README.md)
