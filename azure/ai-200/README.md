[← Azure exams](../README.md) · [All exams](../../README.md)

# Azure AI-200: Developing AI Cloud Solutions on Azure — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [20 more free questions and the full practice exam](<https://nex-arc-learning.com/azure/ai-200>)

## <a id="q-3e6f0c89"></a>Question 1 · ID 3e6f0c89

*Domain: Connect to and consume Azure services*

A Python function app must call an OCR library that requires a native system package and a specific font set installed in the operating system image. The team wants to keep using Azure Functions triggers and bindings and to control the exact image that the language worker runs in. Which deployment approach meets these requirements?

- **A.** Enable the Python worker extensions setting so the worker loads the native library from requirements.txt.
- **B.** Publish the app to a Premium plan, add a startup script as an app setting, and have it install the system package on each new instance.
- **C.** Build the app into a custom Linux container from the Functions Python base image and deploy that image.
- **D.** Publish the app with a remote build after adding the native system package to requirements.txt.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Python worker extensions are trusted PyPI packages that extend function load and invocation behavior inside the worker. Enabling them adds no OS-level libraries, and the extension itself still has to be installable by pip. Reference: <https://learn.microsoft.com/en-us/azure/azure-functions/functions-app-settings>
- **B.** The hosting plan changes scaling and cold-start behavior, not the contents of the managed Linux image. Microsoft lists custom container deployment as the required path for OS-level packages and system libraries, so owning the image is what makes the dependency reproducible across instances. Reference: <https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-python>
- **C.** Custom container deployment is the documented option when you need OS-level packages, custom Python builds, pinned runtimes, or other unsupported dependencies such as system libraries. Functions publishes language-specific Linux base images, so an image built from the Python base image keeps the host, the Python worker, and your triggers and bindings intact while you install the OCR package and fonts. Reference: <https://learn.microsoft.com/en-us/azure/azure-functions/functions-how-to-custom-container>
- **D.** requirements.txt drives pip, which installs Python packages into .python\_packages during the build. It cannot install an operating-system package or a font set into the managed image that hosts the language worker. Reference: <https://learn.microsoft.com/en-us/azure/azure-functions/python-build-options>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAI-200%203e6f0c89%5D%20A%20Python%20function%20app%20must%20call%20an%20OCR%20library%20that%20requires&exam=AI-200&question=3e6f0c89>)

</details>

## <a id="q-dc684743"></a>Question 2 · ID dc684743

*Domain: Connect to and consume Azure services*

Your team ships an Azure Functions app that processes claims. The same processing logic must run when a partner posts a claim to an HTTP endpoint and when a claim message lands on an Azure Service Bus queue, and the partner integrations cannot be modified. A developer proposes declaring both the HTTP trigger and the Service Bus trigger on one function. How should you implement this?

- **A.** Create one function that declares the HTTP trigger and then adds the Service Bus queue as a second trigger binding on it.
- **B.** Create two functions, one carrying the HTTP trigger and one carrying the Service Bus trigger, and have both call the same shared processing code.
- **C.** Create one HTTP-triggered function and add a Service Bus input binding that drains the queued claims on every incoming request.
- **D.** Create one Service Bus-triggered function and have the partner post each claim straight to the queue through its own REST endpoint.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Azure Functions allows exactly one trigger per function, so a second trigger binding cannot be attached. Only input and output bindings may be declared alongside that single trigger. Reference: <https://learn.microsoft.com/en-us/azure/azure-functions/functions-triggers-bindings>
- **B.** A trigger defines how a function is invoked, and a function must have exactly one trigger, so two invocation sources require two functions. Each function keeps its own trigger and delegates to shared code, which keeps the logic in one place. Reference: <https://learn.microsoft.com/en-us/azure/azure-functions/functions-triggers-bindings>
- **C.** Service Bus integrates with Functions as a trigger and as an output binding only, so there is no Service Bus input binding to declare. Queued claims would also wait until a partner happened to call the HTTP endpoint. Reference: <https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-service-bus>
- **D.** This removes the HTTP endpoint the partner already calls, and the scenario states that partner integrations cannot be modified. The app still needs an HTTP-triggered entry point. Reference: <https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-http-webhook>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAI-200%20dc684743%5D%20Your%20team%20ships%20an%20Azure%20Functions%20app%20that%20processes%20claims&exam=AI-200&question=dc684743>)

</details>

## <a id="q-582df64e"></a>Question 3 · ID 582df64e

*Domain: Secure, monitor, and troubleshoot Azure solutions*

Two product teams keep their application secrets in one shared Azure key vault that uses the Azure RBAC permission model. Each team's Python service must be able to read only its own secrets, and neither team's operators should be able to reach the other team's material. You must follow Microsoft's Key Vault access guidance. What should you do?

- **A.** Keep the shared vault and add a vault access policy per team granting get and list on secrets alongside the roles.
- **B.** Assign each team's identity a secrets read role scoped to the individual secrets that the team owns.
- **C.** Create a separate key vault for each team and assign that team's identity the secrets read role at its own vault.
- **D.** Assign each team's identity the secrets read role at the resource group scope that contains the one shared vault instead.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Access policies are limited to assigning permissions at the key vault resource level, so they cannot express per-team isolation inside a shared vault, and the vault already uses the Azure RBAC permission model, under which access policy permissions are invalidated. References: <https://learn.microsoft.com/en-us/azure/key-vault/general/rbac-migration> and <https://learn.microsoft.com/en-us/azure/key-vault/general/rbac-guide>
- **B.** The RBAC guide answers this directly: object-scope assignments cannot provide isolation for application teams, because administrative operations such as network access control, monitoring, and object management still require vault-level permissions that expose information across teams. Assigning roles on individual secrets is also called out as not recommended. Reference: <https://learn.microsoft.com/en-us/azure/key-vault/general/rbac-guide>
- **C.** The Key Vault RBAC guide recommends a vault per application per environment with roles assigned at the key vault scope, and the security recommendations state that for secure isolation across application teams you use one Key Vault per application. A key vault is the security boundary, so splitting the vaults is what actually stops one team's operators from reaching the other's secrets. References: <https://learn.microsoft.com/en-us/azure/key-vault/general/rbac-guide> and <https://learn.microsoft.com/en-us/azure/key-vault/general/secure-key-vault>
- **D.** A role assignment made at resource group scope applies to every key vault in that group and to any new key vault created under the same scope, so it widens each team's reach instead of narrowing it. That scope is intended for infrastructure and security operators, not for isolating application teams. Reference: <https://learn.microsoft.com/en-us/azure/key-vault/general/rbac-migration>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAI-200%20582df64e%5D%20Two%20product%20teams%20keep%20their%20application%20secrets%20in%20one%20shar&exam=AI-200&question=582df64e>)

</details>

## <a id="q-5b56254d"></a>Question 4 · ID 5b56254d

*Domain: Develop containerized solutions on Azure*

Your pull request pipeline must confirm that a proposed change to the ingestion service Dockerfile still produces a working image. The check runs on every pull request, and the resulting image must never appear in a repository in the registry, because only images built from the main branch are allowed to be deployed. What should the pipeline do?

- **A.** Run the check as a multi-step task whose steps build the image and then push it to a staging repository.
- **B.** Queue a quick build with pushing suppressed, compiling the image for validation without publishing it.
- **C.** Queue a normal quick build, then delete the pushed image and its manifest from the repository once the check reports success.
- **D.** Queue a quick build that tags the image with the pull request number so reviewers can pull it.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** A multi-step task's push step publishes the built image to a container registry repository, so a staging repository is still a repository in the registry and the artifact appears exactly where it must not. Reference: <https://learn.microsoft.com/en-us/azure/container-registry/container-registry-tasks-multi-step>
- **B.** A quick build pushes by default, and --no-push turns that off. The CLI reference documents queuing a local context as a build without pushing it to the registry, which validates that the Dockerfile still compiles while leaving no artifact in any repository. Reference: <https://learn.microsoft.com/en-us/cli/azure/acr#az-acr-build>
- **C.** The image would still be published and briefly deployable on every pull request, and any failure of the cleanup step leaves an unapproved image behind. Suppressing the push avoids publishing it in the first place. Reference: <https://learn.microsoft.com/en-us/azure/container-registry/container-registry-tasks-overview>
- **D.** Tagging changes only the name under which the image is stored; the build still pushes the image to a repository in the registry, which the requirement explicitly forbids for non-main builds. Reference: <https://learn.microsoft.com/en-us/azure/container-registry/container-registry-tutorial-quick-task>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAI-200%205b56254d%5D%20Your%20pull%20request%20pipeline%20must%20confirm%20that%20a%20proposed%20chan&exam=AI-200&question=5b56254d>)

</details>

## <a id="q-ad2bb3e3"></a>Question 5 · ID ad2bb3e3

*Domain: Secure, monitor, and troubleshoot Azure solutions*

The front end of an AI assistant writes request telemetry to the AppRequests table, where every row carries an anonymous user id and the application role that served the request. A capacity review needs, for each role, how many separate users it served last week. The workspace holds hundreds of millions of rows and an approximate figure is acceptable. Which aggregation fits?

- **A.** Aggregate with dcount() over the user-id column, grouped by the application-role column, which returns an estimated distinct-user count for each role.
- **B.** Aggregate with count() over the retained rows, grouped by the application-role column, which returns the number of stored request records.
- **C.** Aggregate with dcount() over the application-role column, grouped by the user-id column, which returns a role count for each user.
- **D.** Apply distinct to the user-id and application-role columns, which returns every pair of values that occurs in the week.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** dcount() calculates an estimate of the number of distinct values a scalar expression takes in the summary group and is used together with summarize. It is built for cardinality on huge sets, trading exactness for performance, which the review allows. Reference: <https://learn.microsoft.com/en-us/kusto/query/dcount-aggregation-function>
- **B.** count() counts the records per summarization group, so a user who sent a thousand requests contributes a thousand to the figure; that is request volume, not user count. Reference: <https://learn.microsoft.com/en-us/kusto/query/count-aggregation-function>
- **C.** Swapping the arguments inverts the question: the group key becomes the user, so the output is one row per user with the number of roles that user touched. Reference: <https://learn.microsoft.com/en-us/kusto/query/summarize-operator>
- **D.** distinct produces the distinct combinations of the provided columns, so it returns one row per user-and-role pair and those rows would still have to be counted. Reference: <https://learn.microsoft.com/en-us/kusto/query/distinct-operator>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAI-200%20ad2bb3e3%5D%20The%20front%20end%20of%20an%20AI%20assistant%20writes%20request%20telemetry%20to&exam=AI-200&question=ad2bb3e3>)

</details>

## <a id="q-3af96d57"></a>Question 6 · ID 3af96d57

*Domain: Develop AI solutions by using Azure data management services*

You mirror an Azure Database for PostgreSQL flexible server database into Microsoft Fabric so analysts can query an AI request-log table from OneLake. The table is large and grows continuously, has no primary key and no unique index, and the mirroring status reports that full row identity is being used. Replication overhead and WAL usage on the server must stay low. What should you do?

- **A.** Declare the log table's request identifier column as its PRIMARY KEY.
- **B.** Create a plain non-unique B-tree index on the log table's identifier column.
- **C.** Set the log table's REPLICA IDENTITY to FULL so mirroring keeps every column.
- **D.** Raise azure\_cdc.max\_snapshot\_workers so the initial snapshot runs more workers.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** A table is mirrorable without a penalty when it has a primary key or a unique, non-nullable, nonpartial index; with neither, mirroring falls back to replica identity FULL, which Microsoft states significantly affects overall replication performance and WAL utilization and advises against for tables of nontrivial size. Declaring the identifier as the PRIMARY KEY makes PostgreSQL create the enforcing unique index automatically, so the row identity exists with no second index object to maintain. References: <https://learn.microsoft.com/en-us/azure/postgresql/integration/concepts-fabric-mirroring> and <https://www.postgresql.org/docs/current/indexes-unique.html>
- **B.** Mirroring accepts a primary key or a unique, non-nullable, nonpartial index as the row identity, and a non-unique index is neither, so the status keeps reporting full row identity while the extra index still has to be maintained on every insert. Reference: <https://learn.microsoft.com/en-us/azure/postgresql/integration/concepts-fabric-mirroring>
- **C.** Replica identity FULL makes the entire row the key, and PostgreSQL states it should be used only as a fallback when no other solution is possible. It is already what mirroring applied to this table, so declaring it explicitly preserves the very WAL and replication cost the requirement rules out. Reference: <https://www.postgresql.org/docs/current/logical-replication-publication.html>
- **D.** That parameter caps the worker processes used while the initial snapshot is created, and raising it consumes more server resources. It gives the table no row identity, so the continuing WAL and replication overhead of full row identity survives the snapshot. Reference: <https://learn.microsoft.com/en-us/azure/postgresql/integration/concepts-fabric-mirroring>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAI-200%203af96d57%5D%20You%20mirror%20an%20Azure%20Database%20for%20PostgreSQL%20flexible%20server%20&exam=AI-200&question=3af96d57>)

</details>

## <a id="q-2f20a0a3"></a>Question 7 · ID 2f20a0a3

*Domain: Develop containerized solutions on Azure*

Your organization upgrades an AKS cluster that hosts a document-processing API from legacy Microsoft Entra integration to managed Microsoft Entra integration. After the upgrade completes, developers report that kubectl commands that worked yesterday now fail to authenticate, although the cluster is healthy and their Entra group membership is unchanged. You need to restore their access. What should you do?

- **A.** Recreate the Kubernetes Role and RoleBinding objects that map the developers' Entra group to the namespaces they use.
- **B.** Have every developer download the cluster credentials again so that the kubeconfig content changed by the upgrade is merged locally.
- **C.** Have every developer sign out of the Azure CLI and sign in again so that a fresh Microsoft Entra access token is issued.
- **D.** Add the developers' Entra group to the cluster's Entra admin group object IDs so that the upgraded integration takes effect.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Role and RoleBinding objects live in the cluster and are untouched by the integration upgrade. Recreating them addresses authorization, while the developers are failing at authentication. Reference: <https://learn.microsoft.com/en-us/azure/aks/kubernetes-rbac-entra-id>
- **B.** Microsoft documents that migrating a cluster to managed Microsoft Entra integration changes the kubeconfig content and that you must run the credential download again to merge the new credentials. Until then each workstation presents an entry that describes the retired integration. Reference: <https://learn.microsoft.com/en-us/azure/aks/entra-id-control-plane-authentication>
- **C.** A new CLI sign-in refreshes the Azure Resource Manager session, but kubectl authenticates through the exec-plugin configuration stored in kubeconfig, which still describes the pre-upgrade integration. Reference: <https://learn.microsoft.com/en-us/azure/aks/kubelogin-authentication>
- **D.** Admin group object IDs grant cluster administrator rights to a group. Authorization was never the problem, so this over-privileges the developers and leaves the stale kubeconfig entry in place. Reference: <https://learn.microsoft.com/en-us/azure/aks/entra-id-control-plane-authentication>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAI-200%202f20a0a3%5D%20Your%20organization%20upgrades%20an%20AKS%20cluster%20that%20hosts%20a%20docum&exam=AI-200&question=2f20a0a3>)

</details>

## <a id="q-15423c3a"></a>Question 8 · ID 15423c3a

*Domain: Develop AI solutions by using Azure data management services*

You implement a semantic cache for a Python chat API on Azure Managed Redis. For each incoming prompt the service must return every cached entry whose embedding lies within a fixed maximum distance of the prompt embedding; how many entries qualify is unknown in advance and is sometimes none at all. Each returned entry must also expose its distance value for logging. What should you do?

- **A.** Issue a vector range query with the maximum distance as the radius and read each match's distance from the field the reply carries.
- **B.** Issue a vector range query on the embedding field whose EPSILON parameter carries the maximum distance so the engine bounds each match by it.
- **C.** Issue a vector range query on the embedding field that passes the maximum distance as the radius and yields the distance into a named field returned with each match.
- **D.** Issue a KNN query whose filter expression bounds the distance alias by the maximum so only entries inside it reach the reply.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** There is no default distance field name in range queries: unlike a KNN clause, whose distance is published as a default field, a range clause exposes the distance only when the query yields it into a named field. The reply therefore carries the qualifying entries with no value the service can log. References: <https://redis.io/docs/latest/develop/ai/search-and-query/vectors/> and <https://redis.io/docs/latest/commands/ft.search/>
- **B.** EPSILON is a relative factor that sets the boundaries in which a range query may search: candidates whose distance from the query vector is radius times one plus EPSILON are potentially scanned, so it trades run time for recall. The radius is the argument that states the maximum distance a match may have. Reference: <https://redis.io/docs/latest/develop/ai/search-and-query/vectors/>
- **C.** A vector range query filters the index by a radius that expresses how similar results must be, which is the documented form for cases where you do not know how many neighbors exist. Range queries have no default distance field, so yielding the distance into a named field is what exposes it for logging. Reference: <https://redis.io/docs/latest/develop/ai/search-and-query/vectors/>
- **D.** The filter that precedes a KNN clause selects documents from the index's text, tag, numeric, geospatial and vector attributes before the vector search runs, so it cannot read a distance that the same clause has yet to produce. A KNN clause also returns the number of neighbors it names rather than everything inside a radius. Reference: <https://redis.io/docs/latest/develop/ai/search-and-query/vectors/>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAI-200%2015423c3a%5D%20You%20implement%20a%20semantic%20cache%20for%20a%20Python%20chat%20API%20on%20Azur&exam=AI-200&question=15423c3a>)

</details>

## <a id="q-ea1b75fa"></a>Question 9 · ID ea1b75fa

*Domain: Connect to and consume Azure services*

Your deployment pipeline creates an Event Grid event subscription that sends Blob Created events to a Python function. Before delivering events, Event Grid sends a subscription validation event to the endpoint. The pipeline runs unattended, so nobody can complete a manual step, and the team does not want to write code that answers the validation event. Which approach should you take?

- **A.** Configure the subscription to deliver in the CloudEvents v1.0 schema and answer the abuse-protection request from the function.
- **B.** Bind the function with an HTTP trigger and echo the validation code back in a synchronous response.
- **C.** Bind the function with the Event Grid trigger and let the Azure infrastructure complete the validation handshake.
- **D.** Bind the function with an HTTP trigger and finish the manual handshake by opening the validation URL.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Choosing the CloudEvents schema replaces the Event Grid validation event with the CloudEvents abuse-protection handshake over HTTP OPTIONS, in which the target must return the allowed-origin headers. The endpoint still has to implement handshake logic, so the code the team wanted to avoid simply changes shape. Reference: <https://learn.microsoft.com/en-us/azure/event-grid/end-point-validation-cloud-events-schema>
- **B.** The documentation states that any other endpoint type, such as an HTTP trigger based Azure function, must participate in the handshake, returning the validationCode in a validationResponse with HTTP 200. That is exactly the validation code the team does not want to write and maintain. Reference: <https://learn.microsoft.com/en-us/azure/event-grid/end-point-validation-event-grid-events-schema>
- **C.** Event Grid requires proof of endpoint ownership before it delivers events, but the documentation lists Azure Functions with an Event Grid trigger among the endpoint types for which the Azure infrastructure handles that validation automatically. The trigger then runs the function once for each event delivered by the subscription. References: <https://learn.microsoft.com/en-us/azure/event-grid/end-point-validation-event-grid-events-schema> and <https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-event-grid-trigger>
- **D.** The manual handshake requires someone to issue a GET to the validationUrl while the subscription sits in AwaitingManualAction, and the provisioning state fails if that does not happen in time. An unattended pipeline has nobody to perform that step. Reference: <https://learn.microsoft.com/en-us/azure/event-grid/end-point-validation-event-grid-events-schema>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAI-200%20ea1b75fa%5D%20Your%20deployment%20pipeline%20creates%20an%20Event%20Grid%20event%20subscri&exam=AI-200&question=ea1b75fa>)

</details>

## <a id="q-feaa3563"></a>Question 10 · ID feaa3563

*Domain: Develop AI solutions by using Azure data management services*

Your team builds a Python service on Azure Cosmos DB for NoSQL that matches free-text laboratory requests against a controlled vocabulary of roughly 450 approved test names, each stored as a 384-dimension embedding. An accreditation rule requires that the returned top match is provably the closest vector in the container and never an approximation, and the search must still be served by a vector index. Which index type should you define?

- **A.** Define a quantizedFlat vector index on the vocabulary path, which scans compressed copies of the stored vectors instead.
- **B.** Define a flat vector index on the vocabulary path, which scans every candidate exactly and accepts 384 dimensions under its ceiling.
- **C.** Define a diskANN vector index on the vocabulary path, which searches a graph of approximate neighbors instead.
- **D.** Define a diskANN vector index and raise the search list size multiplier at query time to widen the candidate list.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** quantizedFlat compresses vectors before storing them on the index, so although the search is still brute force its accuracy might be slightly less than 100%. Anything short of guaranteed exactness fails the accreditation rule. Reference: <https://learn.microsoft.com/en-us/cosmos-db/index-vector-data>
- **B.** Vector searches with a flat index are brute-force searches that produce 100% accuracy or recall, so the engine is guaranteed to find the most similar vectors in the dataset, which is what a provable top match requires. The flat type is limited to 505 dimensions, and 384-dimension vectors sit inside that limit, so the accreditation requirement and the dimension constraint are both satisfied. Reference: <https://learn.microsoft.com/en-us/azure/cosmos-db/index-policy>
- **C.** diskANN is an approximate nearest neighbors index, and the docs state its accuracy might be lower than quantizedFlat or flat, so it cannot guarantee the true closest vector. Reference: <https://learn.microsoft.com/en-us/azure/cosmos-db/how-to-manage-indexing-policy>
- **D.** A larger searchListSizeMultiplier improves DiskANN recall at the expense of more RUs and latency, but it only enlarges an approximate candidate list; it never converts an ANN graph search into a guaranteed exact result. Reference: <https://learn.microsoft.com/en-us/azure/cosmos-db/gen-ai/vector-search-performance-tips>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAI-200%20feaa3563%5D%20Your%20team%20builds%20a%20Python%20service%20on%20Azure%20Cosmos%20DB%20for%20NoS&exam=AI-200&question=feaa3563>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Microsoft. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← Azure exams](../README.md) · [All exams](../../README.md)
