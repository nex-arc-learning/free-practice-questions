[← CompTIA exams](../README.md) · [All exams](../../README.md)

# CompTIA DS0-002: DataSys+ — Free Practice Questions

10 sample questions from our full practice exam, with answers and explanations. [20 more free questions and the full practice exam](<https://nex-arc-learning.com/comptia/ds0-002>)

## <a id="q-6c4285b0"></a>Question 1

*Domain: Database Fundamentals*

A team repeatedly moves its growing database to a more powerful server. Which of the following eventually limits this approach?

- **A.** Cross-shard query cost
- **B.** Replica synchronization delay
- **C.** Number of shard keys
- **D.** Largest available hardware

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Queries across shards add latency and complexity when data is divided among servers. With scaling up, all data remains on one machine. Reference: <https://learn.microsoft.com/en-us/azure/architecture/patterns/sharding>
- **B.** A replication delay concerns copies of the data on other servers. It does not determine how powerful the main server can become. Reference: <https://www.mongodb.com/docs/manual/replication/>
- **C.** A shard key decides how data is distributed among several servers. A database that stays on one server does not use this mechanism. Reference: <https://www.mongodb.com/docs/manual/sharding/>
- **D.** Scaling up increases the capacity of one server. The hardware and the cloud configurations on the market set a practical maximum, after which the load has to be divided. Reference: <https://www.mongodb.com/docs/manual/sharding/>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDS0-002%206c4285b0%5D%20A%20team%20repeatedly%20moves%20its%20growing%20database%20to%20a%20more%20power&exam=DS0-002&question=6c4285b0>)

</details>

## <a id="q-d8706e28"></a>Question 2

*Domain: Database Fundamentals*

In PostgreSQL, a sales table holds one row per day. Each row should also show the total of all sales up to and including that day. Which of the following expressions returns this total?

- **A.** SUM(amount) OVER (ORDER BY amount)
- **B.** COUNT(\*) OVER (ORDER BY sale\_date)
- **C.** SUM(amount) with GROUP BY sale\_date
- **D.** SUM(amount) OVER (ORDER BY sale\_date)

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** This window adds the amounts from the smallest to the largest. The total would not follow the calendar. Reference: <https://www.postgresql.org/docs/current/tutorial-window.html>
- **B.** COUNT(\*) counts the rows up to the current date. It shows how many daily rows there are so far, not how much was sold. Reference: <https://www.postgresql.org/docs/current/functions-aggregate.html>
- **C.** GROUP BY returns one sum for each date. With one row per day, that is only the amount of the day itself. Reference: <https://www.postgresql.org/docs/current/queries-table-expressions.html>
- **D.** With ORDER BY in the window, the default frame runs from the first row to the current one. Each day's row therefore shows the sum of all amounts through that day. Reference: <https://www.postgresql.org/docs/current/functions-window.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDS0-002%20d8706e28%5D%20In%20PostgreSQL%2C%20a%20sales%20table%20holds%20one%20row%20per%20day.%20Each%20row&exam=DS0-002&question=d8706e28>)

</details>

## <a id="q-ea269338"></a>Question 3

*Domain: Database Deployment*

A company runs its databases at two public cloud providers and operates no infrastructure of its own. Which of the following terms best describes this environment?

- **A.** Hybrid deployment
- **B.** Private deployment
- **C.** On-premises deployment
- **D.** Multicloud deployment

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** The most common hybrid deployment connects a cloud with existing on-premises infrastructure. This company operates none. Reference: <https://docs.aws.amazon.com/whitepapers/latest/aws-overview/types-of-cloud-computing.html>
- **B.** A private cloud is provisioned for the exclusive use of one organization. The providers in the stem offer public clouds. Reference: <https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-145.pdf>
- **C.** An on-premises deployment runs on resources in the organization's own facility. All databases in the stem run at cloud providers. Reference: <https://docs.aws.amazon.com/whitepapers/latest/aws-overview/types-of-cloud-computing.html>
- **D.** Using the services of two public cloud providers is a multicloud deployment. No infrastructure outside the cloud is involved. Reference: <https://docs.cloud.google.com/architecture/hybrid-multicloud-patterns/drivers>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDS0-002%20ea269338%5D%20A%20company%20runs%20its%20databases%20at%20two%20public%20cloud%20providers%20a&exam=DS0-002&question=ea269338>)

</details>

## <a id="q-64780d8e"></a>Question 4

*Domain: Database Deployment*

An edit to a post in a distributed database is confirmed. Briefly, some replicas still return the old version, and later all return the new one. Which of the following does this describe?

- **A.** Serializable isolation
- **B.** Eventual consistency
- **C.** Strong consistency
- **D.** Referential integrity

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Serializable isolation gives concurrent transactions the same effect as running them one after another. It does not describe replicas that converge after a delay. Reference: <https://www.postgresql.org/docs/current/transaction-iso.html>
- **B.** The replicas may differ while the edit is still being propagated. Once it has reached all of them, every reader sees the same version. Reference: <https://aws.amazon.com/compare/the-difference-between-acid-and-base-database/>
- **C.** A strongly consistent read that starts after the edit was confirmed would already return the new version. Reference: <https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.ReadConsistency.html>
- **D.** Referential integrity requires that a reference points to an existing row. It does not describe when copies of a post match. Reference: <https://www.postgresql.org/docs/current/ddl-constraints.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDS0-002%2064780d8e%5D%20An%20edit%20to%20a%20post%20in%20a%20distributed%20database%20is%20confirmed.%20Br&exam=DS0-002&question=64780d8e>)

</details>

## <a id="q-def1233c"></a>Question 5

*Domain: Database Deployment*

Which of the following should be placed in front of a web tier to send requests for /reports and /orders to different server groups?

- **A.** DNS-based load balancer
- **B.** Layer 4 TCP load balancer
- **C.** Passthrough load balancer
- **D.** Layer 7 HTTP load balancer

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** It answers name queries with a suitable endpoint before the client connects. The path is not part of that name query. Reference: <https://learn.microsoft.com/en-us/azure/traffic-manager/traffic-manager-overview>
- **B.** A Layer 4 load balancer selects a target from protocol data such as addresses and ports. It does not evaluate the URL path. Reference: <https://docs.aws.amazon.com/elasticloadbalancing/latest/network/introduction.html>
- **C.** This type forwards the packets without ending the client connection. It does not read the path of an HTTP request. Reference: <https://docs.cloud.google.com/load-balancing/docs/choosing-load-balancer>
- **D.** A Layer 7 load balancer reads the HTTP request, so its rules can select a server group by the path in the URL. Reference: <https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDS0-002%20def1233c%5D%20Which%20of%20the%20following%20should%20be%20placed%20in%20front%20of%20a%20web%20ti&exam=DS0-002&question=def1233c>)

</details>

## <a id="q-28fcc5fd"></a>Question 6

*Domain: Database Management and Maintenance*

Server A normally runs at 85 percent CPU and server B at 20 percent. Both servers now show 85 percent. Which of the following deviates from its baseline and should be investigated?

- **A.** Neither server
- **B.** Only server B
- **C.** Both servers
- **D.** Only server A

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** This would be right if server B normally used this much CPU too. Its usage is about four times as high as usual. Reference: <https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_BestPractices.html>
- **B.** The value of 85 percent is normal for server A but far above the usual 20 percent of server B. Only server B deviates from its baseline. Reference: <https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_BestPractices.html>
- **C.** The same reading has to be compared with the baseline of each server. For server A there is no deviation. Reference: <https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_BestPractices.html>
- **D.** Server A runs at its usual level. High CPU usage can be appropriate if it is expected for the workload. Reference: <https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_BestPractices.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDS0-002%2028fcc5fd%5D%20Server%20A%20normally%20runs%20at%2085%20percent%20CPU%20and%20server%20B%20at%2020%20&exam=DS0-002&question=28fcc5fd>)

</details>

## <a id="q-4566e3b2"></a>Question 7

*Domain: Database Management and Maintenance*

To save time, a team filters routine entries out of its daily database log report. Which of the following should happen to these entries in the original log during its retention period?

- **A.** They are deleted soon
- **B.** They remain unchanged
- **C.** They are merged into counts
- **D.** They are overwritten

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Routine entries can explain other entries in a later investigation. Deleting them early removes this context. Reference: <https://nvlpubs.nist.gov/nistpubs/legacy/sp/nistspecialpublication800-92.pdf>
- **B.** Filtering limits what is analyzed and does not alter the original log. The filtered entries may be needed later for context or for trend analysis. Reference: <https://nvlpubs.nist.gov/nistpubs/legacy/sp/nistspecialpublication800-92.pdf>
- **C.** Aggregation replaces similar entries with one entry and a count. In the original log, this would remove details that may be needed later. Reference: <https://nvlpubs.nist.gov/nistpubs/legacy/sp/nistspecialpublication800-92.pdf>
- **D.** Overwriting is an option for a full log of low priority. It is not a consequence of filtering a report. Reference: <https://nvlpubs.nist.gov/nistpubs/legacy/sp/nistspecialpublication800-92.pdf>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDS0-002%204566e3b2%5D%20To%20save%20time%2C%20a%20team%20filters%20routine%20entries%20out%20of%20its%20dail&exam=DS0-002&question=4566e3b2>)

</details>

## <a id="q-5b9a9a7d"></a>Question 8

*Domain: Database Management and Maintenance*

A PostgreSQL column has received a new default value. Selected existing rows must now take this default. Which of the following should the administrator use?

- **A.** ALTER COLUMN with SET DEFAULT
- **B.** UPDATE with DEFAULT keyword
- **C.** SELECT with COALESCE function
- **D.** INSERT with DEFAULT keyword

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** SET DEFAULT changes the value used by future INSERT commands. It does not affect rows that are already in the table. Reference: <https://www.postgresql.org/docs/current/ddl-alter.html>
- **B.** UPDATE can set a column to DEFAULT, and a WHERE clause limits the change to the selected rows. This stores the current default in rows that already exist. Reference: <https://www.postgresql.org/docs/current/sql-update.html>
- **C.** COALESCE replaces NULL with another value in the query result. It does not change what is stored in the rows. Reference: <https://www.postgresql.org/docs/current/functions-conditional.html>
- **D.** INSERT can also use the keyword DEFAULT, but it adds new rows. The selected rows already exist and must be changed. Reference: <https://www.postgresql.org/docs/current/sql-insert.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDS0-002%205b9a9a7d%5D%20A%20PostgreSQL%20column%20has%20received%20a%20new%20default%20value.%20Select&exam=DS0-002&question=5b9a9a7d>)

</details>

## <a id="q-23b6333f"></a>Question 9

*Domain: Data and Database Security*

A hard-coded database password, not known to be exposed outside the code, was moved to a secrets manager and rotated. Which of the following needs to retrieve it for normal application logins?

- **A.** All application developers
- **B.** Database backup operators
- **C.** Role used by the application
- **D.** Every database account

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Developers can change the code without knowing the production password. Access for all of them would violate least privilege. Reference: <https://docs.aws.amazon.com/secretsmanager/latest/userguide/best-practices.html>
- **B.** Backup operators work with their own permissions. They do not need the password of the application. Reference: <https://docs.aws.amazon.com/secretsmanager/latest/userguide/best-practices.html>
- **C.** The application assumes this role and reads the current password when it logs in. The role needs read permission for this secret only. A rotation function has its own permissions. Reference: <https://docs.aws.amazon.com/secretsmanager/latest/userguide/hardcoded-db-creds.html>
- **D.** Access for all accounts would expose the password widely again. Access to secrets should follow least privilege. Reference: <https://docs.aws.amazon.com/secretsmanager/latest/userguide/best-practices.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDS0-002%2023b6333f%5D%20A%20hard-coded%20database%20password%2C%20not%20known%20to%20be%20exposed%20outs&exam=DS0-002&question=23b6333f>)

</details>

## <a id="q-ba761c5f"></a>Question 10

*Domain: Data and Database Security*

A company has no further purpose for its identifiable customer rows but still wants regional sales figures. Which of the following may it keep under the GDPR?

- **A.** Pseudonymized rows
- **B.** Anonymous totals
- **C.** Encrypted customer rows
- **D.** Rows without surnames

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Data that can be linked to a person with additional information still concerns an identifiable person. It stays under the storage limitation principle. Reference: <https://gdpr-info.eu/recitals/no-26/>
- **B.** The data protection principles do not apply to anonymous information. Totals that no longer identify anyone may stay after the customer rows have been erased. Reference: <https://gdpr-info.eu/recitals/no-26/>
- **C.** Encryption is a security measure for personal data. With the key, the rows still identify customers, so the storage limit continues to apply. Reference: <https://gdpr-info.eu/art-32-gdpr/>
- **D.** Removing one field does not make a row anonymous. A customer can remain identifiable through other details, such as an address or a customer number. Reference: <https://gdpr-info.eu/recitals/no-26/>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDS0-002%20ba761c5f%5D%20A%20company%20has%20no%20further%20purpose%20for%20its%20identifiable%20custom&exam=DS0-002&question=ba761c5f>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by CompTIA. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← CompTIA exams](../README.md) · [All exams](../../README.md)
