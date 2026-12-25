[← Azure exams](../README.md) · [All exams](../../README.md)

# Azure DP-800: SQL AI Developer Associate — Free Practice Questions

10 sample questions from our full practice exam, with answers and explanations. [20 more free questions and the full practice exam](<https://nex-arc-learning.com/azure/dp-800>)

## <a id="q-945f531b"></a>Question 1

*Domain: Design and develop database solutions*

You have a SQL Server 2025 database that contains a table named dbo.Orders with a foreign key named FK\_Orders\_Customer. A nightly load disables the foreign key, inserts rows, and then runs ALTER TABLE dbo.Orders CHECK CONSTRAINT FK\_Orders\_Customer. All loaded rows comply with the foreign key. In sys.foreign\_keys, is\_disabled is 0 and is\_not\_trusted is 1, and execution plans no longer benefit from the foreign key. You need to enable the query optimizer to consider the foreign key again. Which statement should you run?

- **A.** ALTER TABLE dbo.Orders WITH CHECK CHECK CONSTRAINT FK\_Orders\_Customer;
- **B.** ALTER TABLE dbo.Orders WITH NOCHECK CHECK CONSTRAINT FK\_Orders\_Customer;
- **C.** ALTER TABLE dbo.Orders WITH CHECK NOCHECK CONSTRAINT FK\_Orders\_Customer;
- **D.** ALTER TABLE dbo.Orders CHECK CONSTRAINT FK\_Orders\_Customer;

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** WITH CHECK validates the existing rows while the constraint is enabled. Because all rows comply, the foreign key becomes trusted, and the query optimizer can consider it again. Reference: <https://learn.microsoft.com/en-us/sql/relational-databases/tables/disable-foreign-key-constraints-with-insert-and-update-statements?view=sql-server-ver17>
- **B.** WITH NOCHECK enables the constraint without validating the existing rows. The foreign key stays untrusted, so the optimizer still does not consider it. Reference: <https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-table-transact-sql?view=sql-server-ver17>
- **C.** NOCHECK CONSTRAINT disables the foreign key. Later changes are then no longer validated, and the key does not become trusted. Reference: <https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-table-transact-sql?view=sql-server-ver17>
- **D.** The nightly load already runs this statement. For a re-enabled constraint, WITH NOCHECK is assumed, so the existing rows are not validated and is\_not\_trusted stays 1. Reference: <https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-table-transact-sql?view=sql-server-ver17>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDP-800%20945f531b%5D%20You%20have%20a%20SQL%20Server%202025%20database%20that%20contains%20a%20table%20na&exam=DP-800&question=945f531b>)

</details>

## <a id="q-6284c8fb"></a>Question 2

*Domain: Design and develop database solutions*

You are designing a routine in an Azure SQL database. The routine receives a department ID and returns about 20 rows. It has to walk through approval rules in a WHILE loop, uses IF branches to decide which row to add next, and stores interim values in variables. The logic can't be written as one SELECT statement. The solution must meet the following requirements: accept the department ID as a parameter; allow reports to use the rows in the FROM clause and join them to other tables. Which object should you create?

- **A.** An inline table-valued function that contains the loop in a BEGIN and END block
- **B.** A multi-statement table-valued function that inserts the rows into its return table
- **C.** A stored procedure that collects the rows in a temporary table and selects them
- **D.** A view that selects the rows of all departments, filtered by each of the reports

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** An inline function has no function body. Its result is defined through a single SELECT statement, and the stated logic doesn't fit into one. Reference: <https://learn.microsoft.com/en-us/sql/t-sql/statements/create-function-transact-sql?view=sql-server-ver17>
- **B.** A multi-statement function has a body in which control-of-flow statements and variables are valid. It collects the rows in its return table, and queries can use it in the FROM clause. Reference: <https://learn.microsoft.com/en-us/sql/t-sql/statements/create-function-transact-sql?view=sql-server-ver17>
- **C.** A procedure can run the loop, but reports must use the rows in the FROM clause. Table-valued functions can be invoked there, and a procedure can't be named there like a table. Reference: <https://learn.microsoft.com/en-us/sql/t-sql/statements/create-function-transact-sql?view=sql-server-ver17>
- **D.** A view is defined by a SELECT statement and takes no parameter. It offers neither the loop nor the department ID as an argument. Reference: <https://learn.microsoft.com/en-us/sql/t-sql/statements/create-function-transact-sql?view=sql-server-ver17>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDP-800%206284c8fb%5D%20You%20are%20designing%20a%20routine%20in%20an%20Azure%20SQL%20database.%20The%20ro&exam=DP-800&question=6284c8fb>)

</details>

## <a id="q-1db1b4d4"></a>Question 3

*Domain: Design and develop database solutions*

You have an Azure SQL database. A recursive CTE named Org returns EmployeeID, ManagerID, and DepartmentID from dbo.Employee, starting with the chief executive. DepartmentID can be NULL, also for managers. The table dbo.Department has the columns DepartmentID, the primary key, and DepartmentName. You need to add DepartmentName to the result. The solution must keep all employees of the hierarchy, including employees without a department and the people who report to them. What should you do?

- **A.** Use LEFT JOIN to dbo.Department in the recursive member of the CTE Org.
- **B.** Use INNER JOIN to dbo.Department in the outer query that reads Org.
- **C.** Use INNER JOIN to dbo.Department in the recursive member of the CTE Org.
- **D.** Use LEFT JOIN to dbo.Department in the outer query that reads Org.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** LEFT, RIGHT, and FULL outer joins aren't allowed in the recursive member of a CTE. The statement fails, so neither the hierarchy nor the department names are returned. Reference: <https://learn.microsoft.com/en-us/sql/t-sql/queries/with-common-table-expression-transact-sql?view=sql-server-ver17>
- **B.** The join is allowed in this place, but it returns only employees whose DepartmentID matches a department. Employees with a NULL in DepartmentID would be lost, although all employees must be kept. Reference: <https://learn.microsoft.com/en-us/sql/t-sql/queries/with-common-table-expression-transact-sql?view=sql-server-ver17>
- **C.** INNER JOIN is allowed in the recursive member, but it drops employees without a department. The next iteration then can't reach the people who report to a dropped manager, so whole branches are missing. Reference: <https://learn.microsoft.com/en-us/sql/t-sql/queries/with-common-table-expression-transact-sql?view=sql-server-ver17>
- **D.** The outer query isn't subject to the restrictions of the recursive member, so an outer join is allowed there. It keeps each employee and returns NULL as DepartmentName if there is no department. Reference: <https://learn.microsoft.com/en-us/sql/t-sql/queries/with-common-table-expression-transact-sql?view=sql-server-ver17>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDP-800%201db1b4d4%5D%20You%20have%20an%20Azure%20SQL%20database.%20A%20recursive%20CTE%20named%20Org%20re&exam=DP-800&question=1db1b4d4>)

</details>

## <a id="q-3f29c854"></a>Question 4

*Domain: Design and develop database solutions*

You use Copilot Chat in Visual Studio Code to generate table scripts. The References section of a response lists your file .github/instructions/tsql.instructions.md. The file contains the rule "Use good names for constraints" and has the pattern "\*\*/\*.sql". The generated CREATE TABLE statement leaves the constraints unnamed, although your team names them in the form PK\_Table. You need Copilot to follow the convention more reliably. What should you do next?

- **A.** Add the file as an attachment and repeat the same task in a new chat.
- **B.** Move the file to the folder .github and repeat the task in a new chat.
- **C.** Change the pattern to "\*.sql" and repeat the task in a new chat.
- **D.** Rewrite the rule with the exact form of the names and repeat the task in a new chat.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** An attachment helps when a file is not included. This file already reached the request, as the References section shows, and its rule stays vague. Reference: <https://code.visualstudio.com/docs/agent-customization/custom-instructions>
- **B.** The file is listed under References, so it was found and included at its present location. The vague wording of the rule would stay the same. Reference: <https://code.visualstudio.com/docs/agent-customization/custom-instructions>
- **C.** The file was already included in this request, as the References section shows. A narrower pattern would leave the vague wording of the rule unchanged. Reference: <https://code.visualstudio.com/docs/agent-customization/custom-instructions>
- **D.** The References section shows that the file was included. If the result does not follow it, vague or contradictory rules should be checked and one rule clarified before the task is repeated. Reference: <https://code.visualstudio.com/docs/agent-customization/custom-instructions>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDP-800%203f29c854%5D%20You%20use%20Copilot%20Chat%20in%20Visual%20Studio%20Code%20to%20generate%20table&exam=DP-800&question=3f29c854>)

</details>

## <a id="q-2e35e60d"></a>Question 5

*Domain: Secure, optimize, and deploy database solutions*

You have an Azure SQL database that contains a table named dbo.Project. User1 left a project team. A member of the db\_owner role runs REVOKE SELECT ON OBJECT::dbo.Project FROM User1; and the statement fails. In sys.database\_permissions, the only entry for User1 on the table shows the permission SELECT with the state GRANT\_WITH\_GRANT\_OPTION. User1 granted SELECT on the table to two colleagues. You need to identify why the REVOKE statement fails. What is the cause?

- **A.** The statement does not specify CASCADE for a permission held with the grant option.
- **B.** The statement must be replaced by DENY, which works without the CASCADE keyword.
- **C.** The statement must be run by User1, who granted the permission to the colleagues.
- **D.** The statement removes a permission that User1 received through membership in a role.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** REVOKE fails without CASCADE when the principal was granted the permission WITH GRANT OPTION. The state in the catalog view shows that this applies to User1. Reference: <https://learn.microsoft.com/en-us/sql/t-sql/statements/revoke-transact-sql?view=sql-server-ver17>
- **B.** DENY has the same condition. It also fails without CASCADE if the principal was granted the permission WITH GRANT OPTION. Reference: <https://learn.microsoft.com/en-us/sql/t-sql/statements/deny-transact-sql?view=sql-server-ver17>
- **C.** A member of db\_owner has CONTROL on the database and can revoke permissions on any securable in it. Reference: <https://learn.microsoft.com/en-us/sql/t-sql/statements/revoke-transact-sql?view=sql-server-ver17>
- **D.** The catalog view lists the entry for User1 on the table. The permission was therefore granted to User1 directly. Reference: <https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-database-permissions-transact-sql?view=sql-server-ver17>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDP-800%202e35e60d%5D%20You%20have%20an%20Azure%20SQL%20database%20that%20contains%20a%20table%20named%20d&exam=DP-800&question=2e35e60d>)

</details>

## <a id="q-0a21426c"></a>Question 6

*Domain: Secure, optimize, and deploy database solutions*

You have an Azure SQL database that contains a stored procedure named dbo.Procedure1. Sessions call the procedure in autocommit mode, and the procedure starts no transaction. Its first statement is EXEC @<!-- -->rc = sp\_getapplock @<!-- -->Resource = 'Job1', @<!-- -->LockMode = 'Exclusive';. Each call returns -999, although no other session uses the resource name Job1. You need the lock request to succeed. The solution must meet the following requirements: keep the default lock owner; release the lock automatically when the protected work is committed or rolled back. What should you do?

- **A.** Add @<!-- -->LockTimeout = 60000 to the lock request and stay in autocommit mode.
- **B.** Add @<!-- -->LockOwner = 'Session' to the lock request and stay in autocommit mode.
- **C.** Add @<!-- -->DbPrincipal = 'dbo' to the lock request and call it as a db\_owner member.
- **D.** Run BEGIN TRANSACTION before the lock request and COMMIT after the protected work.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** The value -999 reports a parameter validation or other call error, not a lock that another session holds. A longer wait does not supply the transaction that the default owner Transaction needs. Reference: <https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-getapplock-transact-sql?view=sql-server-ver17>
- **B.** With the owner Session the call needs no transaction, but the default owner is then no longer used. The lock would also stay until it is released explicitly or the session logs out, not until a commit or rollback. Reference: <https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-getapplock-transact-sql?view=sql-server-ver17>
- **C.** This parameter sets which principal may acquire the lock. The lock owner is still Transaction and the session is still in autocommit mode, so the condition for the call is not met. Reference: <https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-getapplock-transact-sql?view=sql-server-ver17>
- **D.** The default lock owner is Transaction, and with this owner sp\_getapplock must be executed from within a transaction. An explicit transaction around the call meets this condition, and its commit or rollback releases the lock. Reference: <https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-getapplock-transact-sql?view=sql-server-ver17>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDP-800%200a21426c%5D%20You%20have%20an%20Azure%20SQL%20database%20that%20contains%20a%20stored%20proced&exam=DP-800&question=0a21426c>)

</details>

## <a id="q-450410c1"></a>Question 7

*Domain: Secure, optimize, and deploy database solutions*

You have a scheduled workflow that runs SqlPackage /Action:Extract with /p:ExtractTarget=SchemaObjectType against an Azure SQL database and commits the resulting .sql files to Git. An administrator runs GRANT SELECT ON SCHEMA::Sales TO Role1 directly in the database. The next run succeeds, but the files contain no trace of the grant. You need permissions to appear in the extracted files. The folder structure must remain the same. What should you add to the command?

- **A.** /p:IgnoreUserLoginMappings=True
- **B.** /p:IgnorePermissions=False
- **C.** /p:ExtractUsageProperties=True
- **D.** /p:VerifyExtraction=True

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** This property concerns the relationships between users and logins. A permission on the Sales schema for Role1 is not such a relationship and stays missing. Reference: <https://learn.microsoft.com/en-us/sql/tools/sqlpackage/sqlpackage-extract?view=sql-server-ver17>
- **B.** Extract ignores permissions by default, because IgnorePermissions is True for this action. With False, permissions are extracted, so the grant can appear as a difference in the files. Reference: <https://learn.microsoft.com/en-us/sql/tools/sqlpackage/sqlpackage-extract?view=sql-server-ver17>
- **C.** This property extracts usage information such as the row count of tables and the size of indexes. It has no effect on the permissions in the extracted schema. Reference: <https://learn.microsoft.com/en-us/sql/tools/sqlpackage/sqlpackage-extract?view=sql-server-ver17>
- **D.** VerifyExtraction specifies whether the extracted schema model is verified. It does not add the permissions that the extraction ignores. Reference: <https://learn.microsoft.com/en-us/sql/tools/sqlpackage/sqlpackage-extract?view=sql-server-ver17>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDP-800%20450410c1%5D%20You%20have%20a%20scheduled%20workflow%20that%20runs%20SqlPackage%20%2FAction%3AE&exam=DP-800&question=450410c1>)

</details>

## <a id="q-a2962dd3"></a>Question 8

*Domain: Secure, optimize, and deploy database solutions*

You have an Azure SQL table named dbo.Item with the columns item\_id, item\_name (nvarchar) and item\_price (decimal). A Data API builder entity named Item is based on the table and contains "mappings": { "item\_name": "name", "item\_price": "price" }. A REST client needs the items whose name is exactly Lamp and whose price is below 20. The role of the client may read all fields, and the entity is available under its default path. Which query parameter should the client send?

- **A.** <span>$</span>filter=item\_name eq 'Lamp' and item\_price lt 20
- **B.** <span>$</span>filter=name eq Lamp and price lt 20
- **C.** <span>$</span>filter=name eq 'Lamp' and price lt 20
- **D.** <span>$</span>filter=name eq 'Lamp' and item\_price lt 20

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** These are the column names of the table. The entity exposes both columns under other names, and the filter has to use the mapped names. Reference: <https://learn.microsoft.com/en-us/azure/data-api-builder/troubleshooting/rest>
- **B.** The mapped names are right, but the text value is not enclosed in single quotes. String values in <span>$</span>filter need them. Reference: <https://learn.microsoft.com/en-us/azure/data-api-builder/troubleshooting/rest>
- **C.** With mappings, the filter has to use the exposed names name and price. The text value stands in single quotes, and the number does not. Reference: <https://learn.microsoft.com/en-us/azure/data-api-builder/troubleshooting/rest>
- **D.** The first condition is right. The second one uses the column name item\_price, although the entity exposes this column as price. Reference: <https://learn.microsoft.com/en-us/azure/data-api-builder/troubleshooting/rest>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDP-800%20a2962dd3%5D%20You%20have%20an%20Azure%20SQL%20table%20named%20dbo.Item%20with%20the%20columns%20&exam=DP-800&question=a2962dd3>)

</details>

## <a id="q-d73adf72"></a>Question 9

*Domain: Implement AI capabilities in database solutions*

You have a SQL Server 2025 instance that contains two databases. Database1 was restored from a backup of a SQL Server 2022 instance, and Database2 was created on the new instance. The same SELECT statement with AI\_GENERATE\_CHUNKS works in Database2 but fails in Database1 with an error that the function can't be found. You are a member of the sysadmin role, and the database scoped configurations of both databases are identical. The applications of Database1 have been tested with all supported settings. Which statement should you run to make the function available in Database1?

- **A.** EXECUTE sp\_configure 'external rest endpoint enabled', 1;
- **B.** ALTER DATABASE Database1 SET COMPATIBILITY\_LEVEL = 170;
- **C.** ALTER DATABASE Database1 SET COMPATIBILITY\_LEVEL = 160;
- **D.** ALTER DATABASE SCOPED CONFIGURATION SET PREVIEW\_FEATURES = ON;

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** This server option is a prerequisite of calls to an external model, for example with AI\_GENERATE\_EMBEDDINGS. AI\_GENERATE\_CHUNKS already works in Database2 on the same instance, so a server option isn't the cause. Reference: <https://learn.microsoft.com/en-us/sql/t-sql/functions/ai-generate-embeddings-transact-sql?view=sql-server-ver17> <https://learn.microsoft.com/en-us/sql/t-sql/functions/ai-generate-chunks-transact-sql?view=sql-server-ver17>
- **B.** A restored database keeps its compatibility level, which is at most 160 for a database from SQL Server 2022. Below level 170 the Database Engine doesn't find AI\_GENERATE\_CHUNKS, so the level has to be raised. Reference: <https://learn.microsoft.com/en-us/sql/t-sql/functions/ai-generate-chunks-transact-sql?view=sql-server-ver17> <https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-database-transact-sql-compatibility-level?view=sql-server-ver17>
- **C.** AI\_GENERATE\_CHUNKS requires at least level 170. Level 160 belongs to SQL Server 2022, and at this level the function still can't be found. Reference: <https://learn.microsoft.com/en-us/sql/t-sql/functions/ai-generate-chunks-transact-sql?view=sql-server-ver17> <https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-database-transact-sql-compatibility-level?view=sql-server-ver17>
- **D.** The function works in Database2 with identical database scoped configurations, so this option isn't the cause. The availability of AI\_GENERATE\_CHUNKS depends on the compatibility level, which this statement doesn't change. Reference: <https://learn.microsoft.com/en-us/sql/t-sql/functions/ai-generate-chunks-transact-sql?view=sql-server-ver17>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDP-800%20d73adf72%5D%20You%20have%20a%20SQL%20Server%202025%20instance%20that%20contains%20two%20databa&exam=DP-800&question=d73adf72>)

</details>

## <a id="q-4c8bbfa6"></a>Question 10

*Domain: Implement AI capabilities in database solutions*

The keyword branch and the vector branch of a hybrid search in an Azure SQL database each return ProductID and the contribution 1.0/(60+rnk). A common table expression combines the branches by using UNION, and the outer query calculates SUM(contribution) with GROUP BY ProductID. Product 5 is at position 1 in both lists, but its score is 1/61. Products with two different positions have the expected scores. You need to correct the score of product 5. What should you do?

- **A.** Replace UNION with UNION ALL in the common table expression.
- **B.** Replace SUM with MAX in the outer query of the search.
- **C.** Add the Contribution column to the GROUP BY clause of the outer query.
- **D.** Replace UNION with INTERSECT in the common table expression.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Both branches return the same row for product 5, and UNION removes duplicates before SUM runs. UNION ALL keeps both rows, so the score becomes 2/61. Reference: <https://learn.microsoft.com/en-us/sql/t-sql/language-elements/set-operators-union-transact-sql?view=sql-server-ver17>
- **B.** MAX returns the larger of the contributions, which is 1/61 for product 5. Products found by both searches would also lose their second contribution. Reference: <https://devblogs.microsoft.com/azure-sql/sql-decomposition/>
- **C.** Grouping happens after UNION has removed the second row, so product 5 stays at 1/61. Products with two different contributions would also be split into two groups. Reference: <https://learn.microsoft.com/en-us/sql/t-sql/language-elements/set-operators-union-transact-sql?view=sql-server-ver17>
- **D.** INTERSECT returns the distinct rows that both branches output. Products with different positions or in only one list would disappear, and product 5 would still have one row. Reference: <https://learn.microsoft.com/en-us/sql/t-sql/language-elements/set-operators-except-and-intersect-transact-sql?view=sql-server-ver17>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDP-800%204c8bbfa6%5D%20The%20keyword%20branch%20and%20the%20vector%20branch%20of%20a%20hybrid%20search%20&exam=DP-800&question=4c8bbfa6>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Microsoft. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← Azure exams](../README.md) · [All exams](../../README.md)
