[← Cisco exams](../README.md) · [All exams](../../README.md)

# Cisco 350-901: AUTOCOR – Network Automation Core — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [20 more free questions and the full practice exam](<https://nex-arc-learning.com/cisco/350-901>)

## <a id="q-10ab60bf"></a>Question 1 · ID 10ab60bf

*Domain: Network Automation*

A regional enterprise provisions VLANs, interface descriptions, and OSPF settings on roughly 300 Cisco IOS-XE switches by clicking through device web UIs, which yields inconsistent results and no audit trail. The team has solid Git and YAML skills and wants every change peer-reviewed, stored in source control, and safe to re-run so repeated executions converge the fleet to one intended state without creating duplicate configuration. Speed of initial delivery is secondary to long-term consistency and reviewability. Which automation approach best fits these requirements?

- **A.** Build a custom Python application from scratch to push the VLAN, interface, and OSPF changes over SSH.
- **B.** Continue using the per-device web UIs but add a shared change-log spreadsheet so operators can manually record and review every VLAN, interface, and OSPF edit before applying it consistently across all 300 switches.
- **C.** Adopt an Ansible IaC framework so configuration is declarative, version-controlled, and idempotent.
- **D.** Write per-device bash scripts that push CLI over SSH to each of the 300 switches.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** A bespoke application is over-engineered for standardized, repeatable config and adds unnecessary development and maintenance burden; the declarative, idempotent behavior wanted here is provided out of the box by an IaC framework. Reference: <https://developer.hashicorp.com/terraform/intro/use-cases>
- **B.** Manual GUI edits plus a spreadsheet provide no true version control, no idempotency, and no automated convergence; they simply document human actions and still scale poorly, leaving drift and inconsistency unsolved. Reference: <https://www.cisco.com/c/en/us/solutions/collateral/executive-perspectives/technology-perspectives/automate-network-infrastructure-code-wp.html>
- **C.** An IaC framework such as Ansible expresses intended state declaratively in files that live in Git, and its resource modules are idempotent, so re-running converges every switch to the same state without duplicate config. This directly satisfies consistency, reviewability, and re-runnability at fleet scale. Reference: <https://docs.ansible.com/ansible/latest/network/getting_started/basic_concepts.html>
- **D.** Per-device imperative scripts are not declarative or idempotent, so reruns can duplicate or conflict with existing config and offer no fleet-wide convergence guarantee. Reference: <https://docs.ansible.com/ansible/latest/network/getting_started/network_differences.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B350-901%2010ab60bf%5D%20A%20regional%20enterprise%20provisions%20VLANs%2C%20interface%20descriptio&exam=350-901&question=10ab60bf>)

</details>

## <a id="q-c42c2f56"></a>Question 2 · ID c42c2f56

*Domain: Network Automation*

A small branch-operations team must deploy a fixed catalog of standardized access-VLAN and switchport profiles to new sites managed by Cisco Catalyst Center. They need results within days, the staff have essentially no programming background, and every required change maps cleanly onto the controller's prebuilt template and workflow constructs. During review, an architect asks the team to state the primary tradeoff they accept by choosing the controller's low-code template and workflow builder instead of an Ansible or Terraform IaC framework. Which statement best captures that tradeoff?

- **A.** It guarantees declarative, Git-versioned, idempotent state management identical to Terraform, giving the team full source-control review workflows and cross-vendor state handling while writing no code and sacrificing none of the flexibility an IaC framework would otherwise provide.
- **B.** It delivers fast time-to-value with minimal coding skill, but constrains the team to the controller's prebuilt building blocks and reduces flexibility for custom logic.
- **C.** It provides unlimited flexibility for arbitrary multi-system orchestration without any code, so nothing is given up relative to a custom application.
- **D.** It removes the need for change validation, because the controller can never generate a configuration that drifts from the intended state.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Low-code builders do not provide Terraform-equivalent state files or cross-vendor IaC state management, and they do sacrifice flexibility; claiming no tradeoff misstates the model entirely. Reference: <https://developer.hashicorp.com/terraform/language/state/purpose>
- **B.** Low-code/no-code controller tooling maximizes speed and requires little skill, but you are limited to the vendor's prebuilt blocks and lose the flexibility an IaC framework or custom code would offer - the defining tradeoff. Reference: <https://developer.cisco.com/docs/catalyst-center/#!template-programmer>
- **C.** Low-code precisely trades flexibility for speed and simplicity; it cannot match a custom application for arbitrary multi-system logic. Reference: <https://docs.ansible.com/ansible/latest/network/getting_started/network_differences.html>
- **D.** No tool eliminates the need for validation; drift and misconfiguration remain possible, so this is not the tradeoff being accepted. Reference: <https://developer.cisco.com/docs/catalyst-center/#!template-programmer>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B350-901%20c42c2f56%5D%20A%20small%20branch-operations%20team%20must%20deploy%20a%20fixed%20catalog%20o&exam=350-901&question=c42c2f56>)

</details>

## <a id="q-e36d8da9"></a>Question 3 · ID e36d8da9

*Domain: Infrastructure as Code*

A raw Python requests client that already holds a valid CML token must confirm that every node in a lab has finished booting before it triggers pyATS tests, without using virl2\_client. Which REST approach returns the per-node operational state so the client can gate on it?

- **A.** Open a websocket to each node's console, screen-scrape the boot banner text, correlate each session to a node id, and mark the lab ready only after every console prints a login prompt, since node state is not exposed over the REST API.
- **B.** Send the GET to the node-state endpoint without the token, because state queries are unauthenticated, and treat an HTTP 200 as confirmation that all nodes have booted.
- **C.** Issue an authenticated GET to the lab's node-state endpoint with the token in the Authorization: Bearer header and proceed only once each node reports the BOOTED state.
- **D.** Re-POST to /authenticate in a loop and read the node states returned in each authentication response body until all nodes report BOOTED.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Node state is exposed over the REST API, so console screen-scraping is an unreliable and unnecessary workaround that adds parsing fragility instead of reading the authoritative state field. Reference: <https://developer.cisco.com/docs/modeling-labs/starting-stopping-and-wiping-nodes/>
- **B.** The CML API requires the token on state requests; an unauthenticated call returns 401, and a 200 on the collection would only mean the query succeeded, not that every node is BOOTED. Reference: <https://developer.cisco.com/docs/modeling-labs/overview-of-cml-2-x/>
- **C.** The CML REST API exposes node operational state through authenticated GET requests carrying the Bearer token; polling until each node reports BOOTED is the correct way to gate downstream tests on convergence. Reference: <https://developer.cisco.com/docs/modeling-labs/starting-stopping-and-wiping-nodes/>
- **D.** /authenticate only returns a session token; it does not return node state, so polling it yields no operational data and simply reissues tokens. Reference: <https://developer.cisco.com/codeexchange/github/repo/CiscoDevNet/virl2-client/>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B350-901%20e36d8da9%5D%20A%20raw%20Python%20requests%20client%20that%20already%20holds%20a%20valid%20CML%20&exam=350-901&question=e36d8da9>)

</details>

## <a id="q-d3ca0872"></a>Question 4 · ID d3ca0872

*Domain: Network Automation*

During pre-change review before a maintenance window, an engineer must preview the exact VLAN and interface configuration a playbook would apply to production IOS-XE switches, seeing the precise line-by-line delta, without altering any device. Which invocation satisfies both the no-change preview and the exact config diff requirement?

- **A.** Run the playbook with --syntax-check, which validates the play and simulates each task against the devices to display the configuration that would change.
- **B.** Run the playbook with --check and --diff so the resource modules compute and report the changes they would make and print the exact config delta without applying anything.
- **C.** Run the playbook with -vvvv verbose logging, which prints each device command before execution so the operator can cancel the run before any change commits.
- **D.** Run the playbook normally but wrap every configuration task in a block with an always section that captures a pre-change backup, then abort each task with a custom failed\_when so the tasks report their planned changes but never commit them to the devices.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** \--syntax-check only parses the playbook YAML for structural errors; it never connects to devices or computes a per-device configuration delta, so it cannot preview changes. Reference: <https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_checkmode.html>
- **B.** Check mode (--check) has modules calculate and report intended changes without pushing them, and --diff prints the exact configuration delta; used together they give a safe, precise preview before the maintenance window. Reference: <https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_checkmode.html>
- **C.** Verbose output does not prevent changes from applying and provides no structured diff; a normal verbose run still pushes configuration to the devices. Reference: <https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_checkmode.html>
- **D.** This over-engineered pattern still executes tasks and risks partial application; the supported, safe preview mechanism is check mode with diff, not manufactured failures around backup blocks. Reference: <https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_checkmode.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B350-901%20d3ca0872%5D%20During%20pre-change%20review%20before%20a%20maintenance%20window%2C%20an%20eng&exam=350-901&question=d3ca0872>)

</details>

## <a id="q-6a2b2176"></a>Question 5 · ID 6a2b2176

*Domain: Operations*

A monitoring script calls an SD-WAN vManage REST endpoint by IP address over HTTPS. requests raises ssl.SSLCertVerificationError: hostname '10.20.30.40' doesn't match, even though the controller's certificate is signed by a CA already present in the client trust store. Which explanation identifies the failing layer and its cause?

- **A.** The failure is at the data layer - the request body encoding does not match what vManage expects for this endpoint, causing a schema validation error that is surfaced to the client as an SSL exception.
- **B.** The failure is at the connectivity layer - the IP address is unreachable, so the TLS session cannot be established at all.
- **C.** The failure is at the TLS layer - the certificate is trusted, but its subject/SAN does not match the IP used to connect, causing a hostname mismatch.
- **D.** The failure is at the authentication layer - the certificate is being rejected because the API session token has not yet been supplied.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Data-layer problems surface as 400/422 responses or RESTCONF error-tags after a successful handshake, never as ssl.SSLCertVerificationError; body encoding has no bearing on certificate validation. Reference: <https://datatracker.ietf.org/doc/html/rfc8040#section-7>
- **B.** An unreachable host produces ConnectTimeout or ConnectionError, not a certificate verification error; the SSLError proves the TCP connection and TLS handshake progressed far enough to inspect the certificate, so connectivity is not the failing layer. Reference: <https://requests.readthedocs.io/en/latest/user/quickstart/#errors-and-exceptions>
- **C.** This is a TLS-layer certificate error: the chain validates against a trusted CA, but verification also checks that the connection target matches the certificate's Common Name or Subject Alternative Name; connecting by an IP absent from the SAN triggers a hostname mismatch, which is a form of CERTIFICATE\_VERIFY\_FAILED. Reference: <https://requests.readthedocs.io/en/latest/user/advanced/#ssl-cert-verification>
- **D.** Authentication (401/403) occurs after the TLS handshake completes and is unrelated to certificate hostname checks; a token is never evaluated when the handshake itself fails on certificate verification. Reference: <https://datatracker.ietf.org/doc/html/rfc7235#section-3.1>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B350-901%206a2b2176%5D%20A%20monitoring%20script%20calls%20an%20SD-WAN%20vManage%20REST%20endpoint%20by&exam=350-901&question=6a2b2176>)

</details>

## <a id="q-012cc32e"></a>Question 6 · ID 012cc32e

*Domain: Infrastructure as Code*

An engineer wants a GitLab CE pipeline to import a CML lab whose IOSv routers boot already carrying baseline management and OSPF configuration, so the pre-validation stage needs no separate post-boot push step. The team maintains the lab exclusively as a single version-controlled topology file, and re-importing that file on any CML controller must reproduce both wiring and configuration identically. How should the baseline configuration be delivered?

- **A.** Store the configuration in a separate Ansible group\_vars file and rely on CML to auto-discover and inject it during lab import.
- **B.** Snapshot a previously configured lab as a custom node image so the configuration is baked into the node's disk.
- **C.** Embed each node's day-0 configuration inside its node entry in the exported topology YAML so CML injects it when the node boots.
- **D.** Add a dedicated DHCP and TFTP server node to the topology, cable it to every router's console line, and have each node retrieve its configuration over TFTP during ROMMON before the lab reaches BOOTED, tracking success per node through the API.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** CML does not read external Ansible variable files during import; startup configuration must live in the node definition of the topology YAML. This design breaks the single-file reproducibility the team requires. Reference: <https://developer.cisco.com/docs/modeling-labs/configuring-nodes/>
- **B.** Baking config into an image makes it opaque and non-declarative, defeating version control of the topology; changes would require rebuilding images rather than editing YAML. Reference: <https://developer.cisco.com/docs/modeling-labs/creating-a-new-node-definition/>
- **C.** A CML lab is defined and exported as a YAML topology of nodes and links, and each node entry can carry a startup (day-0) configuration that CML pushes into the node as it boots. Keeping the config in the topology file preserves a single declarative source that recreates wiring and config together. Reference: <https://developer.cisco.com/docs/modeling-labs/importing-labs/>
- **D.** This over-engineered flow adds nodes and console cabling CML does not need; day-0 configuration is injected natively from the topology YAML, and consoles are not a config-transfer path. Reference: <https://developer.cisco.com/docs/modeling-labs/node-configuration-files/>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B350-901%20012cc32e%5D%20An%20engineer%20wants%20a%20GitLab%20CE%20pipeline%20to%20import%20a%20CML%20lab%20w&exam=350-901&question=012cc32e>)

</details>

## <a id="q-f1c7947f"></a>Question 7 · ID f1c7947f

*Domain: Infrastructure as Code*

A team runs Ansible for switch configuration and Terraform for firewall policy. Today, device inventory and IP data are duplicated in Ansible group\_vars and again in Terraform variable files, and the two drift apart. The team wants intended state defined exactly once. How should the single-source-of-truth pattern be applied so both tools stay consistent?

- **A.** Define the intended inventory and IP data once in an authoritative SoT and have both Ansible and Terraform read it at run time via dynamic inventory and a data source.
- **B.** Designate the Ansible group\_vars as authoritative and have Terraform periodically import a copy, since Ansible is edited more often than Terraform.
- **C.** Keep the Ansible group\_vars and Terraform variable files as they are but add a scheduled diff-and-merge script that copies changes from whichever file was edited most recently into the other, emailing the team a report whenever the two variable sets are reconciled.
- **D.** Let each tool keep its own copy of the data but require engineers to update both files in the same commit so they never diverge.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Intended state should be defined once in an authoritative SoT and consumed by every tool; Ansible pulls it through a dynamic inventory plugin and Terraform through a data source, so both render from the same authoritative data and cannot drift apart. Reference: <https://docs.ansible.com/ansible/latest/collections/netbox/netbox/nb_inventory_inventory.html>
- **B.** Designating Ansible group\_vars as authoritative and importing copies into Terraform still keeps two stores of the same data, and 'edited more often' is not a valid basis for authority; the SoT should be a purpose-built datastore. Reference: <https://git-scm.com/docs>
- **C.** Keeping separate group\_vars and Terraform variable files and copying changes between them with a most-recently-edited merge script maintains two competing copies of intended state, so the data can conflict between runs and the merge can propagate a wrong value into both tools. Reference: <https://docs.netbox.dev/en/stable/>
- **D.** Requiring engineers to update both files in one commit relies on human discipline and still stores intended state twice, so a single missed edit reintroduces divergence.

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B350-901%20f1c7947f%5D%20A%20team%20runs%20Ansible%20for%20switch%20configuration%20and%20Terraform%20f&exam=350-901&question=f1c7947f>)

</details>

## <a id="q-bd7defda"></a>Question 8 · ID bd7defda

*Domain: AI in Automation*

An AI agent returns a RESTCONF JSON body to add an OSPF area to a Cisco IOS-XE router and states in its explanation that the payload is 'valid and production-ready.' Before enacting, an engineer must determine whether the recommendation is actually accurate. Which action establishes accuracy against ground truth?

- **A.** Validate the body against the device's YANG data model and, after applying it in a lab, confirm the OSPF operational state matches the intended design.
- **B.** Parse the model's natural-language explanation for the phrases 'RFC 8040 compliant' and 'idempotent,' cross-reference them against the changelog the assistant appended, and if every required feature is mentioned somewhere in the generated commentary, mark the recommendation accurate and schedule the production deployment.
- **C.** Accept the recommendation because the model rated its own output as valid and production-ready.
- **D.** Submit the same request to a second LLM and treat a matching JSON body as confirmation of accuracy.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Accuracy is measured against ground truth, the authoritative YANG model plus the real device operational state, not the model's own assertion. Schema validation and confirming resulting state against intent establish correctness. Reference: <https://developer.cisco.com/docs/modeling-labs/>
- **B.** Inspecting the model's own commentary is a self-assessment, not verification against ground truth; a confidently-wrong model can describe an incorrect payload using all the right words. Reference: <https://genai.owasp.org/llmrisk/llm092025-misinformation/>
- **C.** A model's assertion about its own correctness is not evidence; accuracy must be measured against ground truth such as the YANG model and device state. Reference: <https://genai.owasp.org/llmrisk/llm092025-misinformation/>
- **D.** Two models can share biases and agree on the same incorrect payload, so matching output is not validation against ground truth. Reference: <https://genai.owasp.org/llmrisk/llm092025-misinformation/>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B350-901%20bd7defda%5D%20An%20AI%20agent%20returns%20a%20RESTCONF%20JSON%20body%20to%20add%20an%20OSPF%20area&exam=350-901&question=bd7defda>)

</details>

## <a id="q-6e4700c4"></a>Question 9 · ID 6e4700c4

*Domain: AI in Automation*

A team migrating a hand-rolled MCP server to FastMCP asks how the framework discovers which Python functions to expose as tools, resources, and prompts to the AI agent. They expect to maintain a manifest file listing endpoints. Which statement correctly describes how FastMCP registers capabilities?

- **A.** Developers subclass FastMCP and override handle\_request to route each incoming tool call to the correct method based on the requested URI.
- **B.** FastMCP reads a manifest.json that enumerates each tool name, its parameters, and its handler path.
- **C.** Tools are registered by calling mcp.add\_tool\_definition() for each function while also appending a matching schema entry to a capabilities YAML loaded at startup for validation.
- **D.** FastMCP registers capabilities through runtime decorators such as @<!-- -->mcp.tool, with no manifest file to maintain.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** FastMCP handles MCP protocol framing and routing internally, so there is no handle\_request method to override and tools are not addressed by URI; registration is decorator-based. Reference: <https://gofastmcp.com/servers/tools>
- **B.** FastMCP does not use a manifest file; capability registration is performed entirely by decorators evaluated when the module is imported, so maintaining a manifest.json is unnecessary and unsupported. Reference: <https://gofastmcp.com/servers/tools>
- **C.** FastMCP derives the schema automatically from type hints and needs no external capabilities YAML; the framework uses decorators rather than an add\_tool\_definition call paired with a separate schema file. Reference: <https://gofastmcp.com/servers/tools>
- **D.** FastMCP discovers capabilities by scanning functions decorated at runtime, for example @<!-- -->mcp.tool, and builds the tool metadata from the signature and docstring; there is no manifest.json to author and no request-handler subclass to override. Reference: <https://gofastmcp.com/servers/tools>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B350-901%206e4700c4%5D%20A%20team%20migrating%20a%20hand-rolled%20MCP%20server%20to%20FastMCP%20asks%20ho&exam=350-901&question=6e4700c4>)

</details>

## <a id="q-cf14e03d"></a>Question 10 · ID cf14e03d

*Domain: Operations*

A telemetry-collection tool runs a pool of parallel workers pulling data from a REST API. Under load, many requests return HTTP 429 Too Many Requests carrying a Retry-After header, while a portion of requests still succeed with 200. The tool currently aborts the entire run on the first 429 it encounters. Which correction aligns with the meaning of the status code?

- **A.** Retry each 429 immediately without any delay so the run completes in the shortest possible time.
- **B.** Treat the 429 as rate limiting: pause for the interval in the Retry-After header, apply backoff, and reduce worker concurrency before resuming instead of aborting the run.
- **C.** Treat the 429 as an authentication failure by re-authenticating and rotating each worker's token, then open additional parallel connections so the backlog of requests is cleared as quickly as possible after the credentials are refreshed.
- **D.** Treat the 429 as a server crash or outage and fail the workers over to a backup server so requests bypass the failing node.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Retrying immediately ignores the Retry-After header and worsens throttling, often extending the penalty window; the server explicitly asked the client to wait. Reference: <https://datatracker.ietf.org/doc/html/rfc7231#section-7.1.3>
- **B.** HTTP 429 Too Many Requests indicates the client exceeded the API rate limit; the correct behavior is to wait for the Retry-After interval, back off, and lower concurrency before resuming rather than aborting. Reference: <https://datatracker.ietf.org/doc/html/rfc6585#section-4>
- **C.** A 429 is not an authentication failure, so rotating tokens and opening more parallel connections only increases request volume, guarantees further 429 responses, and can escalate the throttle into a longer ban. Reference: <https://datatracker.ietf.org/doc/html/rfc7235#section-3.1>
- **D.** A 429 is not a server crash or outage - those surface as 5xx codes; failing over does not remove the rate limit, which is enforced per client or credential. Reference: <https://datatracker.ietf.org/doc/html/rfc7231#section-6.6.4>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B350-901%20cf14e03d%5D%20A%20telemetry-collection%20tool%20runs%20a%20pool%20of%20parallel%20workers%20&exam=350-901&question=cf14e03d>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Cisco. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← Cisco exams](../README.md) · [All exams](../../README.md)
