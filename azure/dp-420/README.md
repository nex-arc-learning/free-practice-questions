[← Azure exams](../README.md) · [All exams](../../README.md)

# Azure DP-420: Cosmos DB AI Developer Associate — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [20 more free questions and the full practice exam](<https://nex-arc-learning.com/azure/dp-420>)

## <a id="q-1608035e"></a>Question 1 · ID 1608035e

*Domain: Design and develop database solutions*

You have a Java application that uses Azure Cosmos DB Java SDK 4.70 in Direct mode against an account with a write region in East US and a read region in West US. The default consistency level is Session. Inventory reads in West US must return the freshest data committed in that region. No cross-region lag bound is needed, and reads must not wait on other regions. Which read consistency strategy should you use?

- **A.** EVENTUAL for availability
- **B.** GLOBAL\_STRONG for every read
- **C.** LATEST\_COMMITTED reads
- **D.** SESSION with user tokens

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** EVENTUAL maximizes availability and minimizes latency, but a read can come from a lagging replica and return stale data. References: <https://learn.microsoft.com/en-us/azure/cosmos-db/nosql/how-to-manage-consistency> and <https://learn.microsoft.com/en-us/azure/cosmos-db/consistency-levels>
- **B.** GLOBAL\_STRONG gives linearizable reads across all regions synchronously, which makes reads wait on other regions. Reference: <https://learn.microsoft.com/en-us/azure/cosmos-db/nosql/how-to-manage-consistency>
- **C.** LATEST\_COMMITTED performs quorum reads with barrier requests against the local region's replicas to return the freshest locally committed data. It needs Direct mode, which the Java SDK supports. References: <https://learn.microsoft.com/en-us/azure/cosmos-db/nosql/how-to-manage-consistency> and <https://learn.microsoft.com/en-us/azure/cosmos-db/nosql/sdk-connection-modes>
- **D.** SESSION gives read-your-writes and monotonic reads within a session, not the latest data committed by other writers. Reference: <https://learn.microsoft.com/en-us/azure/cosmos-db/nosql/how-to-manage-consistency>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDP-420%201608035e%5D%20You%20have%20a%20Java%20application%20that%20uses%20Azure%20Cosmos%20DB%20Java%20S&exam=DP-420&question=1608035e>)

</details>

## <a id="q-27d42112"></a>Question 2 · ID 27d42112

*Domain: Design and develop database solutions*

You have an Azure Cosmos DB for NoSQL container named orders that is partitioned by /customerId and stores both order items and customer items. Each order item has a customerRef property that holds the id of a customer item in the same logical partition. App1 must reject any new order whose customerRef doesn't match an existing customer item. You need to enforce the rule. What should you do?

- **A.** Define customerRef as a foreign key
- **B.** Configure a cascading delete on customer items
- **C.** Validate the customer in a stored procedure
- **D.** Add a unique key policy that includes customerRef

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** There's no concept of a foreign key constraint in Azure Cosmos DB, so links between items are effectively weak and the database doesn't verify them. Reference: <https://learn.microsoft.com/en-us/azure/cosmos-db/modeling-data>
- **B.** Azure Cosmos DB has no foreign key constraints, so the database neither verifies relationships between items nor acts on them; references are weak links that the application must maintain. Reference: <https://learn.microsoft.com/en-us/azure/cosmos-db/modeling-data>
- **C.** Azure Cosmos DB has no foreign key constraint and doesn't verify relationships between items. To make sure a referenced item exists, you check it in the application or with server-side triggers or stored procedures, which run atomically within one logical partition. References: <https://learn.microsoft.com/en-us/azure/cosmos-db/modeling-data> and <https://learn.microsoft.com/en-us/azure/cosmos-db/stored-procedures-triggers-udfs>
- **D.** A unique key policy ensures that values are unique within a logical partition. It would stop two orders from sharing a customerRef value rather than verify that the customer exists. Reference: <https://learn.microsoft.com/en-us/azure/cosmos-db/unique-keys>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDP-420%2027d42112%5D%20You%20have%20an%20Azure%20Cosmos%20DB%20for%20NoSQL%20container%20named%20orders&exam=DP-420&question=27d42112>)

</details>

## <a id="q-d85bb639"></a>Question 3 · ID d85bb639

*Domain: Design and develop database solutions*

You are designing an Azure Cosmos DB for NoSQL data model in which products and tags have a many-to-many relationship. A product has at most 10 tags, but one tag can apply to millions of products. The product page must read a product's tag IDs with one point read, and no item may contain an array that grows without bound. What should you store?

- **A.** Tag IDs on each product item only
- **B.** ID arrays on both products and tags
- **C.** A link item per pair
- **D.** Product IDs on each tag

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Reference arrays work for many-to-many relationships when the collections stay bounded. Each product has at most 10 tags, so its tag IDs fit on the product, while an array of product IDs on a tag would grow without bound. Reference: <https://learn.microsoft.com/en-us/azure/cosmos-db/modeling-data>
- **B.** The tag-side array would grow without bound, which the guidance on unbounded, mutable arrays says to avoid. Reference: <https://learn.microsoft.com/en-us/azure/cosmos-db/modeling-data>
- **C.** Link items add at least two extra queries to load related data, so the product page couldn't read its tag IDs with one point read; point reads cost fewer RUs than queries. References: <https://learn.microsoft.com/en-us/azure/cosmos-db/modeling-data> and <https://learn.microsoft.com/en-us/azure/cosmos-db/request-units>
- **D.** A tag can apply to millions of products, so its array would be a mutable, growing collection that can reach the 2-MB maximum item size. References: <https://learn.microsoft.com/en-us/azure/cosmos-db/modeling-data> and <https://learn.microsoft.com/en-us/azure/cosmos-db/concepts-limits>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDP-420%20d85bb639%5D%20You%20are%20designing%20an%20Azure%20Cosmos%20DB%20for%20NoSQL%20data%20model%20in&exam=DP-420&question=d85bb639>)

</details>

## <a id="q-eae59288"></a>Question 4 · ID eae59288

*Domain: Design and develop database solutions*

You have a web application that runs on four virtual machines behind Azure Load Balancer, which distributes requests round-robin without session affinity. Each virtual machine has its own CosmosClient instance for an Azure Cosmos DB for NoSQL account that uses Session consistency. Users sometimes don't see a profile change that they just saved. You need to ensure that users read their own writes. What should you do?

- **A.** Set ConsistencyLevel.Strong on each request
- **B.** Share one CosmosClient object
- **C.** Change the default consistency to Eventual
- **D.** Flow the session token to later reads

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** The traditional ConsistencyLevel override can only relax the account's Session default, so it can't make the reads Strong. References: <https://learn.microsoft.com/en-us/azure/cosmos-db/nosql/how-to-manage-consistency> and <https://learn.microsoft.com/en-us/dotnet/api/microsoft.azure.cosmos.itemrequestoptions.consistencylevel>
- **B.** Each virtual machine runs its own process, so its CosmosClient instance and its session token cache can't be shared with another machine. Reference: <https://learn.microsoft.com/en-us/azure/cosmos-db/nosql/how-to-manage-consistency>
- **C.** Eventual consistency removes the read-your-writes guarantee that the users need. The fix is to pass the session token between the nodes. Reference: <https://learn.microsoft.com/en-us/azure/cosmos-db/consistency-levels>
- **D.** To make several web nodes participate in one session, send the session token from the write response to the client tier, for example in a cookie, and have it flow back to the web tier and the CosmosClient for later reads. References: <https://learn.microsoft.com/en-us/azure/cosmos-db/nosql/how-to-manage-consistency> and <https://learn.microsoft.com/en-us/dotnet/api/microsoft.azure.cosmos.itemrequestoptions.sessiontoken>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDP-420%20eae59288%5D%20You%20have%20a%20web%20application%20that%20runs%20on%20four%20virtual%20machine&exam=DP-420&question=eae59288>)

</details>

## <a id="q-4ee81737"></a>Question 5 · ID 4ee81737

*Domain: Secure, optimize, and deploy database solutions*

You are choosing one of four Microsoft Fabric workspaces as the fleet analytics destination for a fleet named fleet1. Each workspace uses OneLake as default storage. The destination must meet every documented prerequisite so that you can select it and an existing lakehouse on the Fleet analytics page. You need to choose the workspace. Which workspace should you choose?

- **A.** Lakehouse, but no capacity
- **B.** Trial capacity and a lakehouse
- **C.** A Pro license per user, but no capacity
- **D.** Trial capacity, no lakehouse created yet

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** A workspace without licensed or trial Fabric capacity doesn't meet the destination prerequisites, even when a lakehouse already exists. Reference: <https://learn.microsoft.com/en-us/azure/cosmos-db/how-to-enable-fleet-analytics>
- **B.** A Fabric destination needs a workspace with OneLake default storage that is backed by licensed or trial Fabric capacity, and you select an existing lakehouse in it from the Fleet analytics page. Reference: <https://learn.microsoft.com/en-us/azure/cosmos-db/how-to-enable-fleet-analytics>
- **C.** The prerequisite is that the workspace itself is backed by licensed or trial Fabric capacity. This workspace has no capacity assigned, so user licenses don't make it a valid destination. Reference: <https://learn.microsoft.com/en-us/azure/cosmos-db/how-to-enable-fleet-analytics>
- **D.** Capacity is in place, but configuration selects an existing OneLake lakehouse in the workspace. Without a lakehouse, there is nothing to select as the destination. Reference: <https://learn.microsoft.com/en-us/azure/cosmos-db/how-to-enable-fleet-analytics>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDP-420%204ee81737%5D%20You%20are%20choosing%20one%20of%20four%20Microsoft%20Fabric%20workspaces%20as%20&exam=DP-420&question=4ee81737>)

</details>

## <a id="q-7661e589"></a>Question 6 · ID 7661e589

*Domain: Secure, optimize, and deploy database solutions*

You have an Azure Cosmos DB for NoSQL account named account1 that uses continuous backup. During a storage incident, the Azure Storage backup media for one region is unavailable for 20 minutes while App1 continues writing to container1. You need to identify what happens to the mutations made during that period. What should you identify?

- **A.** They persist locally and are flushed later
- **B.** They make App1 writes fail until the media returns
- **C.** They are captured by the next periodic full backup
- **D.** They are skipped by the backup

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** If the Azure Storage backup media is down or unavailable, mutations are persisted locally until it is available and are then flushed to prevent loss of fidelity. References: <https://learn.microsoft.com/en-us/azure/cosmos-db/continuous-backup-restore-introduction> and <https://learn.microsoft.com/en-us/azure/cosmos-db/provision-account-continuous-backup>
- **B.** Backup is asynchronous, so writes don't wait for the backup media. References: <https://learn.microsoft.com/en-us/azure/cosmos-db/continuous-backup-restore-introduction> and <https://learn.microsoft.com/en-us/azure/cosmos-db/get-latest-restore-timestamp>
- **C.** The account uses continuous mode; periodic full backups don't apply. Reference: <https://learn.microsoft.com/en-us/azure/cosmos-db/periodic-backup-restore-introduction>
- **D.** Mutations aren't skipped; they're held locally and flushed when the media returns. Reference: <https://learn.microsoft.com/en-us/azure/cosmos-db/continuous-backup-restore-introduction>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDP-420%207661e589%5D%20You%20have%20an%20Azure%20Cosmos%20DB%20for%20NoSQL%20account%20named%20account1&exam=DP-420&question=7661e589>)

</details>

## <a id="q-87aa7411"></a>Question 7 · ID 87aa7411

*Domain: Secure, optimize, and deploy database solutions*

You have an Azure Cosmos DB for NoSQL account named account1 that runs only in East US with zone redundancy enabled. A disaster recovery plan states that account1 can recover writes from a complete East US regional outage because its replicas span availability zones. You need to identify the correct change to meet the plan. What should you do?

- **A.** Increase the provisioned RU/s
- **B.** Add a region to account1
- **C.** Enable zone redundancy twice
- **D.** Rely on zone redundancy only

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** More throughput doesn't protect against the loss of the region. Reference: <https://learn.microsoft.com/en-us/azure/reliability/reliability-cosmos-db-nosql>
- **B.** Zone redundancy protects against a zone failure within a region, not an entire regional outage, so another account region is required for regional outage tolerance. References: <https://learn.microsoft.com/en-us/azure/cosmos-db/high-availability> and <https://learn.microsoft.com/en-us/azure/cosmos-db/enable-zone-redundancy>
- **C.** Zone redundancy is a per-region setting, and repeating it doesn't add a region. Reference: <https://learn.microsoft.com/en-us/azure/cosmos-db/enable-zone-redundancy>
- **D.** Zone-redundant replicas are all in East US and can't survive a full regional outage. Reference: <https://learn.microsoft.com/en-us/azure/cosmos-db/high-availability>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDP-420%2087aa7411%5D%20You%20have%20an%20Azure%20Cosmos%20DB%20for%20NoSQL%20account%20named%20account1&exam=DP-420&question=87aa7411>)

</details>

## <a id="q-a88f8787"></a>Question 8 · ID a88f8787

*Domain: Implement AI and analytics capabilities in database solutions*

You have an Azure Cosmos DB for NoSQL account named account1 with vector search enabled. Six months ago, you enabled vector indexing and search on a container named legacy for a pilot. The pilot has ended, and a manager asks you to turn the vector search capability off for that container while keeping its data. What should you identify?

- **A.** Set the third VectorDistance argument to false
- **B.** Disable it from the account Features page
- **C.** It can't be disabled on that container
- **D.** Remove the vectorIndexes entry to disable it

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** That argument only chooses between index use and brute force for a query; it doesn't change the container. References: <https://learn.microsoft.com/en-us/cosmos-db/query/vectordistance> and <https://learn.microsoft.com/en-us/azure/cosmos-db/vector-search>
- **B.** The Features page enables the account capability; vector search enabled on a container can't be disabled. References: <https://learn.microsoft.com/en-us/azure/cosmos-db/vector-search> and <https://learn.microsoft.com/en-us/azure/cosmos-db/how-to-dotnet-vector-index-query>
- **C.** Once vector indexing and search are enabled on a container, it can't be disabled; this is a documented current limitation. References: <https://learn.microsoft.com/en-us/azure/cosmos-db/vector-search> and <https://learn.microsoft.com/en-us/azure/cosmos-db/index-policy>
- **D.** Index entries can be dropped, but vector search, once enabled on a container, can't be disabled. References: <https://learn.microsoft.com/en-us/azure/cosmos-db/vector-search> and <https://learn.microsoft.com/en-us/azure/cosmos-db/index-policy>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDP-420%20a88f8787%5D%20You%20have%20an%20Azure%20Cosmos%20DB%20for%20NoSQL%20account%20named%20account1&exam=DP-420&question=a88f8787>)

</details>

## <a id="q-3df861d0"></a>Question 9 · ID 3df861d0

*Domain: Implement AI and analytics capabilities in database solutions*

You have an Azure Cosmos DB for NoSQL account named account1 that hosts a container named kb for a RAG chatbot. To save storage, an engineer proposes dropping the /text property from each chunk item and keeping only /embedding, /title and /sourceUrl, because vector search uses only the embedding. You need to explain why /text must stay in each item. What should you identify?

- **A.** The language model decodes text back from the vectors
- **B.** Vector indexes require a text property in every stored item
- **C.** Vectors can't be stored without text
- **D.** The text, not the vector, grounds the model's answer

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Retrieved records are supplied to the model as input; the original chunk text, not the vector, is what passes to the model as grounding data. References: <https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/rag/rag-generate-embeddings> and <https://learn.microsoft.com/en-us/azure/cosmos-db/vector-database>
- **B.** Vector indexes are defined on the vector path in the indexing policy, and a vector embedding policy describes only vector properties. References: <https://learn.microsoft.com/en-us/azure/cosmos-db/vector-search> and <https://learn.microsoft.com/en-us/azure/cosmos-db/index-policy>
- **C.** A vector policy describes a vector path by its data type, dimensions and distance function; no text property is required to store vectors. References: <https://learn.microsoft.com/en-us/azure/cosmos-db/vector-search> and <https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/rag/rag-generate-embeddings>
- **D.** The embedding is used to find semantically relevant chunks, but it is the original text of those chunks that passes to the language model as grounding data. References: <https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/rag/rag-generate-embeddings> and <https://learn.microsoft.com/en-us/azure/cosmos-db/vector-database>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDP-420%203df861d0%5D%20You%20have%20an%20Azure%20Cosmos%20DB%20for%20NoSQL%20account%20named%20account1&exam=DP-420&question=3df861d0>)

</details>

## <a id="q-6889542a"></a>Question 10 · ID 6889542a

*Domain: Design and develop database solutions*

You have an Azure Cosmos DB for NoSQL account named account1. A container named orders is read by a latest version change feed processor. A notification function must react only when an order's status is changed to shipped, and must ignore every other create and update to the same items. The account doesn't use continuous backup. You need to implement the selection. What should you do?

- **A.** Query the feed with a WHERE clause
- **B.** Set an operation filter on the builder
- **C.** Add a marker and filter in code
- **D.** Read in all versions and deletes mode

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Change feed reads use a feed iterator, not a SQL query, and latest version mode can't be filtered by operation. References: <https://learn.microsoft.com/en-us/azure/cosmos-db/change-feed-pull-model> and <https://learn.microsoft.com/en-us/azure/cosmos-db/change-feed-modes>
- **B.** The latest version change feed has no filter for a specific type of operation. Reference: <https://learn.microsoft.com/en-us/azure/cosmos-db/change-feed-modes>
- **C.** You can't filter the latest version feed for a specific type of operation; add a soft marker to the item and filter on it while processing changes. References: <https://learn.microsoft.com/en-us/azure/cosmos-db/change-feed-modes> and <https://learn.microsoft.com/en-us/azure/cosmos-db/change-feed-processor>
- **D.** That mode requires continuous backup, which the account doesn't use. References: <https://learn.microsoft.com/en-us/azure/cosmos-db/change-feed-modes> and <https://learn.microsoft.com/en-us/azure/cosmos-db/change-feed>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDP-420%206889542a%5D%20You%20have%20an%20Azure%20Cosmos%20DB%20for%20NoSQL%20account%20named%20account1&exam=DP-420&question=6889542a>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Microsoft. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← Azure exams](../README.md) · [All exams](../../README.md)
