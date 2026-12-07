[← Azure exams](../README.md) · [All exams](../../README.md)

# Azure DP-700: Fabric Data Engineer Associate — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [20 more free questions and the full practice exam](<https://nex-arc-learning.com/azure/dp-700>)

## <a id="q-5bf7893b"></a>Question 1 · ID 5bf7893b

*Domain: Monitor and optimize an analytics solution*

You have a Microsoft Fabric workspace that contains a lakehouse named Mixed6. Mixed6 contains one shortcut to an Amazon S3 bucket and one shortcut to a folder in a lakehouse in another workspace. The internal shortcut uses the default passthrough authentication. An analyst with access to Mixed6 reads the S3 shortcut successfully in a notebook, but the same notebook fails when it reads the internal shortcut. The analyst has no role in the workspace that holds the internal target. You need to explain the difference in behavior. What is the cause?

- **A.** The internal shortcut passes the analyst's identity to the target.
- **B.** The S3 shortcut is served from the workspace shortcut cache.
- **C.** The internal shortcut is missing the cloud connection it needs.
- **D.** The internal shortcut points at a Files folder instead of a Tables folder.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** For a same-tenant internal shortcut using the default passthrough model, OneLake uses the identity of the calling user to authorize access to the data, and this user must have permissions in the target location to read the data. External shortcuts such as S3 run on a delegated credential instead, so any user with access to the lakehouse reads through it - which is why one shortcut works and the other does not. Reference: <https://learn.microsoft.com/en-us/fabric/onelake/onelake-shortcuts>
- **B.** Caching only stores files that OneLake already read through the shortcut, and the cache is refreshed from the provider when the remote copy is newer. A cache hit cannot explain an authorization failure on a different shortcut. Reference: <https://learn.microsoft.com/en-us/fabric/onelake/onelake-shortcuts>
- **C.** The authentication table gives external multicloud shortcuts a delegated model only, while a same-tenant OneLake to OneLake shortcut defaults to passthrough and binds no connection. Its failure is a target permission, not a missing connection. Reference: <https://learn.microsoft.com/en-us/fabric/onelake/onelake-shortcut-security>
- **D.** Tables and Files differ only in where a shortcut may sit and whether the lakehouse registers it as a table; Files accepts shortcuts at any level of the hierarchy. Neither section changes how OneLake authorizes the read. Reference: <https://learn.microsoft.com/en-us/fabric/data-engineering/lakehouse-shortcuts>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDP-700%205bf7893b%5D%20You%20have%20a%20Microsoft%20Fabric%20workspace%20that%20contains%20a%20lakeho&exam=DP-700&question=5bf7893b>)

</details>

## <a id="q-cdde3b55"></a>Question 2 · ID cdde3b55

*Domain: Monitor and optimize an analytics solution*

You are the site reliability engineer for a Microsoft Fabric workspace. A scheduled notebook that runs on a custom pool with dynamic executor allocation enabled completes successfully every night and writes the expected rows. While reviewing driver logs, you notice that most executors end with ExecutorLostFailure entries and exit code 143 as each stage finishes. The support team wants to open a case with Microsoft. You need to decide how to respond to these log entries. What should you do?

- **A.** Turn off dynamic executor allocation for the custom pool.
- **B.** Take no action, because idle executors are released this way.
- **C.** Increase executor memory and memory overhead for the pool.
- **D.** Raise the network timeout and heartbeat interval for the session.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Dynamic allocation releases executors when the jobs are completed and when the application moves to an idle state, which is the behavior the log lines record. Disabling it to silence them would hold executors that the workload no longer needs. Reference: <https://learn.microsoft.com/en-us/fabric/data-engineering/spark-compute>
- **B.** Exit code 143 is a graceful termination signal, and Microsoft states that with dynamic allocation, the Fabric default, this code is often normal because Fabric scales down idle executors by sending it. The documented rule is that if all your executors exit with 143 and the job completes, you don't need to take any action. Reference: <https://learn.microsoft.com/en-us/fabric/data-engineering/troubleshoot-spark-memory-performance>
- **C.** Memory tuning addresses executor out-of-memory failures, which surface as exit code 137 when the container exceeds its memory limit rather than as a graceful termination. Nothing in a successful run with released idle executors matches that signature. Reference: <https://learn.microsoft.com/en-us/fabric/data-engineering/spark-best-practices-basics>
- **D.** Those settings are the documented response when executors exit with 143 during active work, where an executor is stuck in garbage collection or a heartbeat times out mid-stage. Here the exits coincide with stages finishing on a run that succeeds, which Microsoft tells you to investigate no further. Reference: <https://learn.microsoft.com/en-us/fabric/data-engineering/troubleshoot-spark-memory-performance>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDP-700%20cdde3b55%5D%20You%20are%20the%20site%20reliability%20engineer%20for%20a%20Microsoft%20Fabric&exam=DP-700&question=cdde3b55>)

</details>

## <a id="q-bcdbcf3f"></a>Question 3 · ID bcdbcf3f

*Domain: Implement and manage an analytics solution*

Adventure Works has a Microsoft Fabric workspace named Workspace1 that contains several scheduled data pipelines. Each quarter an internal auditor must confirm the recurrence, the start and end dates, the time zone and the failure notification recipients of every schedule in Workspace1. Company policy states that the auditor must never be able to alter a schedule or a recipient list, and you must grant the least privilege that still permits the review. You need to decide what to grant the auditor. What should you grant?

- **A.** Edit permission on each scheduled pipeline.
- **B.** The Contributor role on Workspace1.
- **C.** The Viewer role on Workspace1.
- **D.** The Admin role on Workspace1.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Edit means the recipient can edit the item or its content, which is the item-level write right that opens the scheduler for changes. It exceeds a review requirement and would have to be granted item by item. Reference: <https://learn.microsoft.com/en-us/fabric/fundamentals/share-items>
- **B.** Contributor can view and modify all content in the workspace and is the level Microsoft names as sufficient to set up or modify a schedule and configure failure notifications. Granting it would leave the auditor able to change the very settings being audited. Reference: <https://learn.microsoft.com/en-us/fabric/fundamentals/roles-workspaces>
- **C.** Viewer can view all content in the workspace but can't modify it, and Microsoft states that users with only Viewer access can see existing schedules but can't make changes. That is precisely the read-only inspection the quarterly review needs, with no ability to alter a recurrence or a recipient. Reference: <https://learn.microsoft.com/en-us/fabric/fundamentals/job-scheduler>
- **D.** Admin can view, modify, share and manage all content in the workspace, including managing permissions, so it carries write access plus membership control. That is the widest role in the workspace and the furthest from least privilege. Reference: <https://learn.microsoft.com/en-us/fabric/security/permission-model>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDP-700%20bcdbcf3f%5D%20Adventure%20Works%20has%20a%20Microsoft%20Fabric%20workspace%20named%20Works&exam=DP-700&question=bcdbcf3f>)

</details>

## <a id="q-cef799c6"></a>Question 4 · ID cef799c6

*Domain: Ingest and transform data*

You have a Microsoft Fabric workspace that contains a warehouse named DW1 and a pipeline named Pipeline1. A Copy data activity in Pipeline1 loads a complete daily price list from a supplier into a table named staging.PriceList in DW1, and the copy runs for about 40 minutes. A Script activity then truncates a published table named dbo.PriceList and inserts the staged rows into it. The two activities are joined by an On completion dependency. Business users query dbo.PriceList all day, and on the mornings when the supplier feed fails they find the table empty. You need to prevent a failed run from emptying dbo.PriceList. What should you do?

- **A.** Add a Fail activity that runs after the Script activity in Pipeline1.
- **B.** Enable retries on the Copy data activity in Pipeline1.
- **C.** Connect the Script activity by using an On success dependency.
- **D.** Increase the write batch timeout on the Copy data activity.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** The Fail activity causes pipeline execution to fail with a customized error message and error code, and it is typically placed inside an If Condition branch or after an activity that might produce an error condition. Positioned after the Script activity it can only report the problem once dbo.PriceList has already been truncated, so users still meet the empty table. Reference: <https://learn.microsoft.com/en-us/fabric/data-factory/fail-activity>
- **B.** Enable retries makes the activity retry automatically if it fails, with a retry count and an interval between attempts, and it is aimed at transient errors such as network timeouts or temporary service unavailability. When the supplier feed is genuinely unavailable, every attempt fails, the activity finishes as failed, and the On completion path still starts the truncate. Reference: <https://learn.microsoft.com/en-us/fabric/data-factory/activity-overview>
- **C.** Each dependency line on the pipeline canvas carries a condition that decides when the downstream activity runs. On completion runs the downstream activity when the upstream activity completes, regardless of outcome, which is why the Script activity truncates dbo.PriceList even after the supplier copy fails. On success runs it only when the upstream activity succeeds, so the published table is replaced only once staging.PriceList actually holds the new day's data. Reference: <https://learn.microsoft.com/en-us/fabric/data-factory/pipeline-canvas-experience>
- **D.** Write batch timeout is the wait time for the batch insert operation to finish before it times out when the activity writes into the warehouse, expressed as a timespan and defaulting to 30 minutes. It governs how patient the copy is while loading staging.PriceList and has no bearing on whether the downstream Script activity runs after a failure. Reference: <https://learn.microsoft.com/en-us/fabric/data-factory/connector-data-warehouse-copy-activity>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDP-700%20cef799c6%5D%20You%20have%20a%20Microsoft%20Fabric%20workspace%20that%20contains%20a%20wareho&exam=DP-700&question=cef799c6>)

</details>

## <a id="q-c0f00a9c"></a>Question 5 · ID c0f00a9c

*Domain: Monitor and optimize an analytics solution*

You have a Microsoft Fabric workspace that contains 20 scheduled items. A data analyst holds the Read permission on those items through item sharing and holds no workspace role. The analyst opens the Schedule failures page in the monitoring hub, can see every item and its current recipients in the Notification details pane, but cannot select Remove notifications for an item that the platform team decommissioned last week. What is the reason?

- **A.** Only a workspace administrator can remove notification recipients.
- **B.** The Schedule failures page cannot remove notifications.
- **C.** Notifications can be removed only from the item's own schedule pane.
- **D.** Removing notifications requires Write permission on the item.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** The documented editing bar is at least the Contributor role in the workspace, or Write permission on the item, so Contributors and Members can remove notifications too. Item sharing also grants the Edit permission on a single item to someone who holds no workspace role at all, which an Admin-only rule would exclude. References: <https://learn.microsoft.com/en-us/fabric/fundamentals/job-scheduler> and <https://learn.microsoft.com/en-us/fabric/fundamentals/share-items>
- **B.** Removal is one of its documented actions: you select an item, open the Notification details pane, and select Remove notifications to stop receiving failure notifications for that item entirely. The analyst sees the pane precisely because view permission is enough to reach it. Reference: <https://learn.microsoft.com/en-us/fabric/admin/monitoring-hub>
- **C.** Both surfaces support removal: the Notification details pane exposes Edit recipients and Remove notifications, and the job scheduler pane edits the same configuration. The blocked control here is a permission outcome rather than a missing capability of the page. Reference: <https://learn.microsoft.com/en-us/fabric/admin/monitoring-hub>
- **D.** The Schedule failures page separates visibility from editing: you can see failure notifications for any scheduled item you have permission to view, but to configure new notifications, edit recipients, or remove notifications you must have at least the Contributor role in the workspace or Write permission on the item. Read alone satisfies only the first half. Reference: <https://learn.microsoft.com/en-us/fabric/admin/monitoring-hub>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDP-700%20c0f00a9c%5D%20You%20have%20a%20Microsoft%20Fabric%20workspace%20that%20contains%2020%20sched&exam=DP-700&question=c0f00a9c>)

</details>

## <a id="q-37fec0b6"></a>Question 6 · ID 37fec0b6

*Domain: Implement and manage an analytics solution*

Contoso, Ltd. plans to put a Microsoft Fabric workspace under source control by using Fabric Git integration. The workspace contains notebooks, data pipelines, and a lakehouse whose Delta tables hold two years of curated sales data. Management asks for a recovery plan that covers both the definitions of the workspace items and the curated table data, and the plan must use Git integration for everything that Git integration can cover. You need to recommend the recovery plan. What should you recommend?

- **A.** Version the item definitions in Git and treat Git as the data backup.
- **B.** Use the workspace recycle bin as the only recovery mechanism.
- **C.** Version the item definitions in Git and protect the lakehouse table data separately.
- **D.** Commit the lakehouse to Git so that its Delta tables are versioned.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** The repository never receives the data, so it cannot serve as its backup. Microsoft states that Git Integration re-creates item definitions only and does not restore item data, and contrasts that with the recycle bin, which restores both the definition and the data. Reference: <https://learn.microsoft.com/en-us/fabric/cicd/git-integration/git-integration-process>
- **B.** The recycle bin recovers a deleted item and its data, but it is a per-deletion safety net rather than a version history. Git integration is the documented way to back up and version work and revert to previous stages, so dropping it forfeits the definition history management asked for. References: <https://learn.microsoft.com/en-us/fabric/cicd/git-integration/intro-to-git-integration> and <https://learn.microsoft.com/en-us/fabric/cicd/git-integration/git-integration-process>
- **C.** Git integration lets developers back up and version their work and revert to previous stages, but its scope is item definitions: Microsoft states that Git integration re-creates item definitions only and does not restore item data, and the lakehouse tracking guidance states that only metadata is tracked and that git operations never overwrite data in tables or files. Table data therefore needs its own protection mechanism. References: <https://learn.microsoft.com/en-us/fabric/cicd/git-integration/git-integration-process> and <https://learn.microsoft.com/en-us/fabric/data-engineering/lakehouse-git-deployment-pipelines>
- **D.** Committing a lakehouse serializes its metadata to a JSON representation covering the display name, description, logical GUID, SQL analytics endpoint metadata, and shortcuts. The tracking table lists Tables (Delta and non-Delta) as not tracked, with data always preserved rather than versioned. Reference: <https://learn.microsoft.com/en-us/fabric/data-engineering/lakehouse-git-deployment-pipelines>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDP-700%2037fec0b6%5D%20Contoso%2C%20Ltd.%20plans%20to%20put%20a%20Microsoft%20Fabric%20workspace%20unde&exam=DP-700&question=37fec0b6>)

</details>

## <a id="q-d23cf67c"></a>Question 7 · ID d23cf67c

*Domain: Ingest and transform data*

Litware, Inc. mirrors a Snowflake database that contains 300 tables into a Microsoft Fabric workspace, and the team chose to mirror the whole database. Since the mirror started, Snowflake virtual warehouse credits and Fabric capacity consumption have both risen sharply. Only 20 of the tables feed the reports that the analytics team publishes, and the rest are staging and audit tables. Those 20 tables must keep receiving changes continuously, and the Snowflake compute that mirroring causes must fall. What should you do?

- **A.** Set a replication window so the mirror runs twice daily
- **B.** Point the mirror at a dedicated Snowflake virtual warehouse
- **C.** Replace the mirror with a nightly Copy job that reloads all tables
- **D.** Reconfigure the mirror to replicate only the 20 report tables

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Mirroring does not currently support scheduling or replication windows, because the replicator continuously polls for changes, so there is no window setting to apply. Even if there were, pausing replication would break the requirement that the report tables receive changes continuously. Reference: <https://learn.microsoft.com/en-us/fabric/mirroring/snowflake>
- **B.** Microsoft recommends the opposite: instead of creating a dedicated warehouse for mirroring, configure mirroring to use the same warehouse that your applications already use, because that avoids unnecessary warehouse wake-up and auto-suspend cycles. A dedicated warehouse adds those cycles while every one of the 300 tables keeps producing change reads. Reference: <https://learn.microsoft.com/en-us/fabric/mirroring/snowflake>
- **C.** In full copy mode a Copy job copies all data from source to destination on every run, so a nightly job over 300 tables reads more from Snowflake than incremental mirroring does, and it leaves the report tables a day stale rather than continuously current. Reference: <https://learn.microsoft.com/en-us/fabric/data-factory/what-is-copy-job>
- **D.** Microsoft's cost guidance for Snowflake mirroring is explicit: mirror only the tables you need, because mirroring an entire database can cause unexpectedly high Snowflake consumption and Fabric capacity spikes, so you start by selecting only the tables required for your analytics scenarios and add tables later as needed. Narrowing the selection leaves those 20 tables replicating continuously while the staging tables stop generating change reads. References: <https://learn.microsoft.com/en-us/fabric/mirroring/snowflake> and <https://learn.microsoft.com/en-us/fabric/mirroring/overview>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDP-700%20d23cf67c%5D%20Litware%2C%20Inc.%20mirrors%20a%20Snowflake%20database%20that%20contains%20300&exam=DP-700&question=d23cf67c>)

</details>

## <a id="q-cfc09b74"></a>Question 8 · ID cfc09b74

*Domain: Monitor and optimize an analytics solution*

You have a Microsoft Fabric workspace named WS1 that contains a Dataflow Gen2 named DF2 that reads a supplier web service and writes a lakehouse table. Refreshes of DF2 now take 52 minutes, and the business wants that window shortened. You parsed the detailed refresh log records for the slowest run. The five longest records are all web request actions whose KernelCpu and UserCpu values are 0, and every compilation action finishes in under a second. A colleague proposes moving WS1 to a larger capacity. What should you do?

- **A.** Move WS1 to a larger capacity and rerun the scheduled refresh
- **B.** Raise the refresh schedule to run DF2 more often
- **C.** Review the Activities statistics for bytes and rows read
- **D.** Pursue the supplier service response times with its owner

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** More compute cannot recover time that no processor consumed. Power Query separates total processor time from elapsed duration, and these records report processor time of zero while the clock ran, so the constraint sits outside the engine. Reference: <https://learn.microsoft.com/en-us/power-query/query-diagnostics>
- **B.** Each dataflow is limited to a documented number of refreshes in a 24-hour rolling window, and bursts of refreshes can trigger throttling and rejected requests. Running the same work more often does not shorten any single run. Reference: <https://learn.microsoft.com/en-us/fabric/data-factory/dataflow-gen2-refresh>
- **C.** Activity statistics report the endpoints contacted and the volume the connector processed as bytes read, rows read, bytes written and rows written. They quantify data moved rather than showing where the elapsed time of the refresh went. Reference: <https://learn.microsoft.com/en-us/fabric/data-factory/dataflows-gen2-monitor>
- **D.** The log field reference states that a CPU value of 0 is common for actions that wait on input or output, and the longest records here are web request actions. The elapsed time is therefore spent waiting for the supplier service to respond, so the response times of that service are what must change. Reference: <https://learn.microsoft.com/en-us/fabric/data-factory/dataflow-gen2-detailed-refresh-logs>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDP-700%20cfc09b74%5D%20You%20have%20a%20Microsoft%20Fabric%20workspace%20named%20WS1%20that%20contain&exam=DP-700&question=cfc09b74>)

</details>

## <a id="q-22a0e9d8"></a>Question 9 · ID 22a0e9d8

*Domain: Ingest and transform data*

You have a Microsoft Fabric eventstream named Stream1 that receives events from several gateway devices whose system clocks differ from one another by a couple of seconds. A SQL operator specifies TIMESTAMP BY on the payload's event time and aggregates the events into windows. Every event reaches the eventstream promptly, but inside each window the events coming from different gateways are processed in the wrong sequence, and the team accepts a small additional output delay in order to correct that sequence. What should you configure?

- **A.** A larger window size on the GROUP BY clause.
- **B.** A hopping window whose hop is shorter than the gateway clock difference.
- **C.** A session window with a two-second timeout on the GROUP BY.
- **D.** An out of order tolerance that buffers and reorders the events.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Window size decides only the width of each interval, and Microsoft notes that a tumbling window emits "a single event based on the aggregate function used with a timestamp equal to the window end time". A wider interval collects more events but performs no reordering of the events inside it, so the sequencing problem the team reported survives. Reference: <https://learn.microsoft.com/en-us/stream-analytics-query/tumbling-window-azure-stream-analytics>
- **B.** A hopping window models "scheduled overlapping windows" through a window size and a hop size, so shortening the hop only emits results more often and counts each event in several windows. Microsoft attributes clock skew between producers to the event ordering policies rather than to the window shape. Reference: <https://learn.microsoft.com/en-us/stream-analytics-query/hopping-window-azure-stream-analytics>
- **C.** Session windows exist to "group events that arrive at similar times, filtering out periods of time where there is no data", extending while events keep arriving within the timeout. They change how events are grouped, not the order in which the runtime processes them, and they would also replace the fixed reporting intervals the aggregate currently produces. Reference: <https://learn.microsoft.com/en-us/stream-analytics-query/session-window-azure-stream-analytics>
- **D.** Microsoft states that "the Out of Order Policy allows to reorder events by timestamp when they arrive within the defined tolerance window", and that "when setting an out of order policy greater than zero, Stream Analytics buffers events up to that window and reorder them using the user defined timestamp before applying the temporal transformation. Because of the buffering, the side effect is the output is delayed by the same amount of time." That is the accepted trade-off here. Reference: <https://learn.microsoft.com/en-us/stream-analytics-query/time-skew-policies-azure-stream-analytics>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDP-700%2022a0e9d8%5D%20You%20have%20a%20Microsoft%20Fabric%20eventstream%20named%20Stream1%20that%20r&exam=DP-700&question=22a0e9d8>)

</details>

## <a id="q-4aeacf7c"></a>Question 10 · ID 4aeacf7c

*Domain: Implement and manage an analytics solution*

You have a Microsoft Fabric workspace that contains a warehouse named SupplyDW. SupplyDW was built entirely in the Fabric portal and now contains about 200 tables, views, and stored procedures, none of which are in source control. You must produce a database project in Visual Studio Code whose files contain the current definitions of those objects, organized by schema and object type, so that the team can commit them and continue development locally. What should you do in the Database Projects pane?

- **A.** Export the warehouse to a bacpac and import it
- **B.** Publish an empty project to the warehouse to generate the definitions
- **C.** Register the warehouse as a data-tier application
- **D.** Use Create Project From Database against the warehouse connection

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Export produces a .bacpac, whose primary use case is moving or archiving a database because it encapsulates the schema and the data, and import creates a new database from it. Neither operation yields a set of per-object .sql files in a SQL project, which is what the team needs to commit and edit. Reference: <https://learn.microsoft.com/en-us/sql/tools/sql-database-projects/concepts/data-tier-applications/overview>
- **B.** Publishing deploys the project's model toward the target and does not extract warehouse objects into local .sql files. If DropObjectsNotInSource is enabled, target-only objects can also be dropped, so an empty project is unsafe as an extraction method. Reference: <https://learn.microsoft.com/en-us/fabric/data-warehouse/develop-warehouse-project>
- **C.** Registration stores a representation of the current state of the database schema in system metadata; it produces no project folder and no object files on the workstation. The operation that writes a database's schema out for local development is extraction into a project or a dacpac. Reference: <https://learn.microsoft.com/en-us/sql/tools/sql-database-projects/concepts/data-tier-applications/overview>
- **D.** Microsoft's option for an existing warehouse is to select the options button in the Database Projects pane and choose Create Project From Database, pick the warehouse connection profile, and select the Schema/Object Type folder structure, after which Visual Studio Code extracts the project files and reports that the extract succeeded. Creating a project from a connected database is a documented feature of the extension. References: <https://learn.microsoft.com/en-us/fabric/data-warehouse/develop-warehouse-project> and <https://learn.microsoft.com/en-us/sql/tools/visual-studio-code-extensions/sql-database-projects/sql-database-projects-extension>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDP-700%204aeacf7c%5D%20You%20have%20a%20Microsoft%20Fabric%20workspace%20that%20contains%20a%20wareho&exam=DP-700&question=4aeacf7c>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Microsoft. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← Azure exams](../README.md) · [All exams](../../README.md)
