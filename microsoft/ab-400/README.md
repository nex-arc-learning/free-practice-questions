[← Microsoft exams](../README.md) · [All exams](../../README.md)

# Microsoft AB-400: Power Platform Developer Associate — Free Practice Questions

10 sample questions from our full practice exam, with answers and explanations. [20 more free questions and the full practice exam](<https://nex-arc-learning.com/microsoft/ab-400>)

## <a id="q-4a6c889a"></a>Question 1

*Domain: Build Microsoft Power Platform solutions*

A custom API shares an account row with User1. It sends a GrantAccess request that contains the correct user, the correct row, and ReadAccess as the access mask. The request succeeds, and User1 can open the account. A week later, an administrator replaces User1's security roles and moves User1 to another business unit. The share still exists, but User1 can no longer see the account. Other tables still open. You need to find the cause. What should you check first?

- **A.** Whether User1 is a member of the owning team
- **B.** Whether User1's roles still grant Read on accounts
- **C.** Whether User1 is in the business unit of the account
- **D.** Whether the access mask also has ShareAccess

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** The row can be shared with a user directly. Membership in a team that owns the account isn't needed for a share that names User1 as the principal. Reference: <https://learn.microsoft.com/en-us/power-apps/developer/data-platform/security-sharing-assigning>
- **B.** Sharing can't give a user rights that the user's roles don't allow for the type of table. If no role that User1 holds directly or through a team grants Read on accounts after the change, the shared account is no longer visible, although the share exists. Reference: <https://learn.microsoft.com/en-us/power-apps/developer/data-platform/security-sharing-assigning>
- **C.** Sharing exists for exceptions that ownership and business units don't cover. User1 doesn't have to belong to the business unit that owns the account, so the move doesn't end the share. Reference: <https://learn.microsoft.com/en-us/power-platform/admin/wp-security-cds>
- **D.** ReadAccess is the right that User1 needs to see the row. The Share right lets a user give the row to others, which isn't required here. Reference: <https://learn.microsoft.com/en-us/power-platform/admin/security-roles-privileges>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAB-400%204a6c889a%5D%20A%20custom%20API%20shares%20an%20account%20row%20with%20User1.%20It%20sends%20a%20Gr&exam=AB-400&question=4a6c889a>)

</details>

## <a id="q-d87d00f9"></a>Question 2

*Domain: Build Microsoft Power Platform solutions*

You have a published agent named LeaveAgent on the Microsoft Copilot harness. Its tool reads leave records from an HR service by using Agent author authentication, and the author can read the records of all employees. You connect LeaveAgent to HelpAgent, which uses the same harness and will be shared with every employee. In the HR service, each employee can access their own records. You need to limit the results to the records of the calling employee. What should you do?

- **A.** Share LeaveAgent separately with each employee.
- **B.** Add a privacy rule to the HelpAgent instructions.
- **C.** Set the LeaveAgent tool to User authentication.
- **D.** Leave LeaveAgent unshared with the employees.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** A share controls who can use the agent, and the parent can already invoke it. The tool would keep reading with the author's access to the records of all employees. Reference: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/add-agent-connected>
- **B.** An instruction doesn't change the credentials of the tool, which can still read all records. Strict limits on access shouldn't rely on instructions. Reference: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/guidance/autonomous-agents>
- **C.** With User authentication, the tool uses the connection of the calling employee. The HR service then returns the records that this employee is allowed to read. Reference: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/add-agent-connected>
- **D.** On this harness, users of the parent agent can invoke the connected agent without a separate share. The tool would still return data with the author's credentials. Reference: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/add-agent-connected>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAB-400%20d87d00f9%5D%20You%20have%20a%20published%20agent%20named%20LeaveAgent%20on%20the%20Microsoft&exam=AB-400&question=d87d00f9>)

</details>

## <a id="q-07995e47"></a>Question 3

*Domain: Extend the user experience*

A script on the account form of an online model-driven app calls Xrm.Navigation.openForm(options, formParameters) to open a new contact form, and options.entityName is contact. Column mappings between Account and Contact already exist and are maintained by makers. The new contact must take over the mapped values of the open account, and the script must not list any columns. The variable id contains the account's GUID. Which statement should you add?

- **A.** options.createFromEntity = { entityType: "account", id: id };
- **B.** options.relationship = { entityType: "account", id: id };
- **C.** formParameters.createFromEntity = { entityType: "account", id: id };
- **D.** options.entityId = id; options.entityName = "account";

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** The option createFromEntity designates the record that provides default values based on mapped columns. If makers change the mappings, the script stays the same. Reference: <https://learn.microsoft.com/en-us/power-apps/developer/model-driven-apps/clientapi/reference/xrm-navigation/openform>
- **B.** The relationship object describes a relationship with properties such as attributeName and relationshipType. It doesn't take a reference to a source record. Reference: <https://learn.microsoft.com/en-us/power-apps/developer/model-driven-apps/clientapi/reference/xrm-navigation/openform>
- **C.** The option createFromEntity belongs to entityFormOptions, the first argument. The second argument passes extra parameters to the form, and an invalid parameter there causes an error. Reference: <https://learn.microsoft.com/en-us/power-apps/developer/model-driven-apps/clientapi/reference/xrm-navigation/openform>
- **D.** These options open the form of the existing account. The scenario requires a form for a new contact with the mapped values. Reference: <https://learn.microsoft.com/en-us/power-apps/developer/model-driven-apps/clientapi/reference/xrm-navigation/openform>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAB-400%2007995e47%5D%20A%20script%20on%20the%20account%20form%20of%20an%20online%20model-driven%20app%20c&exam=AB-400&question=07995e47>)

</details>

## <a id="q-d65051b6"></a>Question 4

*Domain: Extend the user experience*

You fix a code component that is used on a form of a model-driven app. You raise the version in Solution.xml to 1.0.0.1, build the solution project with the Release configuration, and import the managed solution. The import succeeds, but the form still runs the old code. The control element in the manifest has version 1.0.0, as before. The next import will use solution version 1.0.0.2. What else should you change so that the update is detected?

- **A.** Set the version in Solution.xml to 1.1.0.0 instead.
- **B.** Set SolutionPackageType in the cdsproj file to Both.
- **C.** Set the version of the control element to 1.0.1.
- **D.** Set the build configuration of msbuild to Debug.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** A higher solution version already had no effect on the form. The version of the component in the manifest would still be 1.0.0. Reference: <https://learn.microsoft.com/en-us/power-apps/developer/component-framework/code-components-alm>
- **B.** SolutionPackageType decides which package types the build creates. The version of the component in the manifest would still be 1.0.0. Reference: <https://learn.microsoft.com/en-us/power-apps/developer/component-framework/code-components-alm>
- **C.** The component has its own version in the manifest, and an update is detected only if this version is higher than before. For a small fix, a higher patch part is enough. Reference: <https://learn.microsoft.com/en-us/power-apps/developer/component-framework/code-components-alm>
- **D.** The Debug configuration only creates a development build. An update of the component needs a higher version in its manifest. Reference: <https://learn.microsoft.com/en-us/power-apps/developer/component-framework/issues-and-workarounds>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAB-400%20d65051b6%5D%20You%20fix%20a%20code%20component%20that%20is%20used%20on%20a%20form%20of%20a%20model-d&exam=AB-400&question=d65051b6>)

</details>

## <a id="q-051af62e"></a>Question 5

*Domain: Extend the user experience*

You are developing a code app that adds a letter to a queue with the generated service of the Dataverse action AddToQueue. The CLI output lists the parameters Target: mscrm.crmbaseentity and SourceQueue?: mscrm.queue. The app passes the letter as Target and the current queue of the letter as SourceQueue. You need to add @<!-- -->odata.type to the object whose table the parameter type leaves open. Which parameter and value should you use?

- **A.** Parameter: Target; Value: Microsoft.Dynamics.CRM.queue
- **B.** Parameter: SourceQueue; Value: Microsoft.Dynamics.CRM.letter
- **C.** Parameter: Target; Value: Microsoft.Dynamics.CRM.letter
- **D.** Parameter: SourceQueue; Value: Microsoft.Dynamics.CRM.queue

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Target is the right parameter, but the value has to name the table of the object that the app passes. That object is a letter. Reference: <https://learn.microsoft.com/en-us/power-apps/developer/data-platform/webapi/use-web-api-actions>
- **B.** SourceQueue takes the queue in which the letter is now, and its type defines that table. The letter is passed as Target. Reference: <https://learn.microsoft.com/en-us/power-apps/developer/data-platform/webapi/use-web-api-actions>
- **C.** crmbaseentity doesn't define a table, so the object has to name it. The value is the namespace followed by the logical name of the table. Reference: <https://learn.microsoft.com/en-us/power-apps/developer/data-platform/webapi/use-web-api-actions>
- **D.** The type of SourceQueue is mscrm.queue, which already defines the table. The parameter type of Target leaves it open. Reference: <https://learn.microsoft.com/en-us/power-apps/developer/data-platform/webapi/use-web-api-actions>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAB-400%20051af62e%5D%20You%20are%20developing%20a%20code%20app%20that%20adds%20a%20letter%20to%20a%20queue%20&exam=AB-400&question=051af62e>)

</details>

## <a id="q-34f42a67"></a>Question 6

*Domain: Extend the user experience*

You develop a React code app with &lt;StrictMode&gt; at its root. An Effect with an empty dependency array contains only let sub = source.subscribe(onChange); where sub.unsubscribe() ends that subscription and returns nothing. In local development, two subscriptions stay active after the screen opens. While the screen is open, exactly one must be active. After the screen closes and the component is unmounted, none may remain. Which statement should you add as the last line of the Effect?

- **A.** return () =&gt; { sub = null; };
- **B.** return () =&gt; { onChange(null); };
- **C.** return () =&gt; sub.unsubscribe();
- **D.** return sub.unsubscribe();

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** This cleanup only discards the variable. The subscription in the source stays active, so both development subscriptions remain, even after the screen closes. Reference: <https://react.dev/learn/synchronizing-with-effects>
- **B.** This cleanup calls the handler, but it doesn't undo the subscribe call. The first subscription stays active beside the second one. Reference: <https://react.dev/learn/synchronizing-with-effects>
- **C.** The returned function is the cleanup of the Effect. It ends the subscription that the same setup created, both in the additional development cycle and when the screen closes. Reference: <https://react.dev/learn/synchronizing-with-effects>
- **D.** This statement calls unsubscribe at once during the setup instead of returning a cleanup function. No subscription would be active while the screen is open. Reference: <https://react.dev/learn/synchronizing-with-effects>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAB-400%2034f42a67%5D%20You%20develop%20a%20React%20code%20app%20with%20%3CStrictMode%3E%20at%20its%20root.%20&exam=AB-400&question=34f42a67>)

</details>

## <a id="q-68b943eb"></a>Question 7

*Domain: Extend Microsoft Power Platform*

In a development environment, you use the Plug-in Registration Tool to register a single plug-in assembly and one step. You add the assembly to an unmanaged solution named Solution1 and import Solution1 as a managed solution to a test environment. The assembly is present in the test environment, but the plug-in never runs. The same operation starts it in development. You need to correct this through the solution deployment. What should you do in the development environment?

- **A.** Add the registered step to Solution1, and deploy Solution1 again.
- **B.** Remove and add the assembly in Solution1, and deploy it again.
- **C.** Raise the assembly build number, and deploy Solution1 again.
- **D.** Register the step again with the tool, and deploy Solution1 again.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Step registrations are not added to the solution that includes the assembly. Each registered step has to be added separately, and without it nothing starts the plug-in in the test environment. Reference: <https://learn.microsoft.com/en-us/power-apps/developer/data-platform/register-plug-in>
- **B.** Steps do not follow the assembly into an unmanaged solution, no matter when the assembly is added. Solution1 would still contain the assembly without its step. Reference: <https://learn.microsoft.com/en-us/power-apps/developer/data-platform/register-plug-in>
- **C.** A new build number updates the assembly in the test environment and any steps that already exist there. No step was deployed, so the plug-in still would not start. Reference: <https://learn.microsoft.com/en-us/power-apps/developer/data-platform/register-plug-in>
- **D.** The Plug-in Registration Tool does not let you choose a solution for a step. The repeated registration would again be missing from Solution1. Reference: <https://learn.microsoft.com/en-us/power-apps/developer/data-platform/register-plug-in>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAB-400%2068b943eb%5D%20In%20a%20development%20environment%2C%20you%20use%20the%20Plug-in%20Registrati&exam=AB-400&question=68b943eb>)

</details>

## <a id="q-77c7aa6c"></a>Question 8

*Domain: Extend Microsoft Power Platform*

A client creates a contact with a POST request to the Dataverse Web API and stores the ID that it reads from the OData-EntityId response header. A developer adds Prefer: return=representation and <span>$</span>select=fullname because the client now needs the full name. The request returns 201 Created, but the client reports that the header is missing. The client must still receive the full name and must not send another request. What should you change in the client?

- **A.** Remove the Prefer header and read OData-EntityId.
- **B.** Read the @<!-- -->odata.etag value in the response body.
- **C.** Remove <span>$</span>select and read the OData-EntityId header.
- **D.** Read the contactid value in the response body.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** The header would be returned again, but the response would have no body. The client would no longer receive the full name. Reference: <https://learn.microsoft.com/en-us/power-apps/developer/data-platform/webapi/create-table-row>
- **B.** This value identifies the version of the row for conditional requests. It doesn't contain the ID of the contact. Reference: <https://learn.microsoft.com/en-us/power-apps/developer/data-platform/webapi/perform-conditional-operations-using-web-api>
- **C.** The preference causes the header to be missing, not <span>$</span>select. Without <span>$</span>select, the response only contains more columns. Reference: <https://learn.microsoft.com/en-us/power-apps/developer/data-platform/webapi/create-table-row>
- **D.** A create that returns a representation doesn't return the OData-EntityId header. The primary key is part of the returned row, so the client can take the ID from the body. Reference: <https://learn.microsoft.com/en-us/power-apps/developer/data-platform/webapi/create-table-row>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAB-400%2077c7aa6c%5D%20A%20client%20creates%20a%20contact%20with%20a%20POST%20request%20to%20the%20Datave&exam=AB-400&question=77c7aa6c>)

</details>

## <a id="q-f34f6218"></a>Question 9

*Domain: Extend Microsoft Power Platform*

A Microsoft Foundry agent must read the column definitions of Dataverse tables through the /api/mcp endpoint. Each request already gives the agent valid table references of the kind that a metadata search returns. The agent must not get access to tools that change tables or records. The tool is configured with allowed\_tools=\["describe\_table"\]. The connection and the agent instructions are correct, but the model never calls the tool. The server's tool list doesn't contain describe\_table. Which value should you use?

- **A.** allowed\_tools=\["fetch"\]
- **B.** allowed\_tools=\["list\_tables"\]
- **C.** allowed\_tools=\["update\_table"\]
- **D.** allowed\_tools=\["describe"\]

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** The tool fetch was removed from the Dataverse MCP server and replaced by describe. The configured name would again not match a tool that the server exposes. Reference: <https://learn.microsoft.com/en-us/power-apps/maker/data-platform/data-platform-mcp-faq>
- **B.** The Dataverse MCP server no longer exposes list\_tables, so this name can't match a tool either. The agent would still have no tool that returns the column definitions. Reference: <https://learn.microsoft.com/en-us/power-apps/maker/data-platform/data-platform-mcp-faq>
- **C.** The server exposes this tool, but it modifies the schema or metadata of an existing table. The agent must not get access to tools that change tables. Reference: <https://learn.microsoft.com/en-us/power-apps/maker/data-platform/data-platform-mcp>
- **D.** The names in allowed\_tools must match the tools that the server exposes. The tool describe replaces describe\_table. It uses the table references in the request to return the column definitions, and it doesn't write anything. Reference: <https://learn.microsoft.com/en-us/power-apps/maker/data-platform/data-platform-mcp>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAB-400%20f34f6218%5D%20A%20Microsoft%20Foundry%20agent%20must%20read%20the%20column%20definitions%20o&exam=AB-400&question=f34f6218>)

</details>

## <a id="q-bca1e684"></a>Question 10

*Domain: Build Microsoft Power Platform solutions*

A pipeline in a custom host deploys to Test and then to Production. The Production stage uses delegated deployment with an approval flow. The host offers all gated extensions. A second cloud flow must replace environment variable values in the deployment settings of each request before the approval begins, so that the approver sees the final values. You need to choose the extension for the Production stage and the event that starts the second flow. What should you configure?

- **A.** Extension: Pre-export Step Required; Trigger: OnDeploymentRequested
- **B.** Extension: Pre-approval Step Required; Trigger: OnApprovalStarted
- **C.** Extension: Pre-deployment Step Required; Trigger: OnPreDeploymentStarted
- **D.** Extension: Pre-approval Step Required; Trigger: OnPreApprovalStarted

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** The pre-export extension should be enabled only on the first stage of a pipeline, which is Test. The values must be replaced in requests for Production. Reference: <https://learn.microsoft.com/en-us/power-platform/alm/extend-pipelines>
- **B.** OnApprovalStarted belongs to the approval step, which comes after the pre-approval step. The values must be replaced before the approval begins. Reference: <https://learn.microsoft.com/en-us/power-platform/alm/extend-pipelines>
- **C.** The pre-deployment step runs after the approval, so the approver would decide before the values are replaced. Reference: <https://learn.microsoft.com/en-us/power-platform/alm/extend-pipelines>
- **D.** This extension inserts a step before a delegated deployment goes to approval. Its event includes the deployment settings, and the flow can update environment variable values before the approver decides. Reference: <https://learn.microsoft.com/en-us/power-platform/alm/extend-pipelines>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAB-400%20bca1e684%5D%20A%20pipeline%20in%20a%20custom%20host%20deploys%20to%20Test%20and%20then%20to%20Prod&exam=AB-400&question=bca1e684>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Microsoft. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← Microsoft exams](../README.md) · [All exams](../../README.md)
