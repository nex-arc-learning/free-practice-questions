[← Cisco exams](../README.md) · [All exams](../../README.md)

# Cisco 200-901: CCNA Automation — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [10 more free questions and the full practice exam](<https://nex-arc-learning.com/cisco/200-901>)

## <a id="q-cb7e4a1d"></a>Question 1 · ID cb7e4a1d

*Domain: Software Development and Design*

Which statement best distinguishes test-driven development from a traditional test-after approach when building an Ansible playbook validated by pyATS?

- **A.** TDD merges the playbook to the main branch and then asks reviewers to add pyATS tests later
- **B.** TDD writes a failing pyATS assertion first and then implements the playbook to satisfy it
- **C.** TDD relies on manual smoke tests executed by operators between Ansible Tower job runs
- **D.** TDD verifies the playbook only after the change has been deployed to the production fabric

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Adding tests after merge is a test-after, review-driven workflow; TDD requires the test to drive every change before code is written. Reference: <https://developer.cisco.com/docs/pyats/>
- **B.** TDD inverts the conventional order: the pyATS test that encodes the expected device state is authored and proven to fail before any playbook tasks exist, and the playbook is then written specifically to make that test pass. Reference: <https://developer.cisco.com/docs/pyats/>
- **C.** Manual smoke testing is neither automated nor test-first and does not satisfy the TDD discipline of executable failing tests preceding code.
- **D.** Post-deployment verification is test-after, not TDD; TDD requires the test to exist and fail before the implementation is written. Reference: <https://docs.ansible.com/ansible/latest/network/getting_started/first_inventory.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B200-901%20cb7e4a1d%5D%20Which%20statement%20best%20distinguishes%20test-driven%20development%20f&exam=200-901&question=cb7e4a1d>)

</details>

## <a id="q-b3499f69"></a>Question 2 · ID b3499f69

*Domain: Cisco Platforms and Development*

A network engineer wants to validate the impact of a service change in Cisco NSO before it is sent to any device. Which NSO operation should be used?

- **A.** request devices sync-from
- **B.** show configuration commit changes
- **C.** commit dry-run
- **D.** commit no-networking

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** 'devices sync-from' pulls the running configuration from devices into NSO's CDB; it does not show the effect of a pending change. Reference: <https://developer.cisco.com/docs/nso/guides/basic-operations/>
- **B.** 'show configuration' displays the candidate configuration itself, not the rendered per-device delta that NSO would push to the network. Reference: <https://developer.cisco.com/docs/nso/guides/basic-operations/>
- **C.** NSO's 'commit dry-run' computes the device-level configuration changes that would result from the candidate configuration and returns them (in native CLI, XML, or curly-brace format) without sending anything to the network, enabling pre-change validation. Reference: <https://developer.cisco.com/docs/nso/guides/basic-operations/>
- **D.** 'commit no-networking' commits the change to CDB and marks devices out-of-sync but does not preview what would have been pushed; it is used to update CDB without contacting devices, not for impact validation. Reference: <https://developer.cisco.com/docs/nso/guides/basic-operations/>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B200-901%20b3499f69%5D%20A%20network%20engineer%20wants%20to%20validate%20the%20impact%20of%20a%20service&exam=200-901&question=b3499f69>)

</details>

## <a id="q-901d535a"></a>Question 3 · ID 901d535a

*Domain: Understanding and Using APIs*

In the Cisco Meraki Dashboard, where does an administrator generate the API key required for the X-Cisco-Meraki-API-Key header used by Python scripts?

- **A.** Under the user's 'My profile' page after API access has been enabled for the organization
- **B.** Under Organization &gt; Configure &gt; General &gt; Dashboard API access
- **C.** By POSTing to `https://api.meraki.com/api/v1/auth/token` with administrator credentials
- **D.** Under Network-wide &gt; General &gt; API access tokens

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Meraki API keys are issued per-user, not per-organization or per-network. The administrator first enables API access under Organization &gt; Settings, then generates the key from their own 'My profile' page; the resulting 40-character key is then sent in the X-Cisco-Meraki-API-Key header. Reference: <https://developer.cisco.com/meraki/api-v1/authorization/>
- **B.** API access is enabled for the organization on this page, but the actual per-user API key is created from the user's own 'My profile' page, not from the organization settings. Reference: <https://developer.cisco.com/meraki/api-v1/authorization/>
- **C.** The Meraki Dashboard API does not expose a token-issuance endpoint; the API key is created manually in the dashboard UI and reused on each request, unlike Catalyst Center which exposes /dna/system/api/v1/auth/token. Reference: <https://developer.cisco.com/meraki/api-v1/authorization/>
- **D.** Meraki API keys are bound to a user account at the organization level, not generated per-network; there is no per-network token-generation page in the dashboard. Reference: <https://developer.cisco.com/meraki/api-v1/getting-started/>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B200-901%20901d535a%5D%20In%20the%20Cisco%20Meraki%20Dashboard%2C%20where%20does%20an%20administrator%20g&exam=200-901&question=901d535a>)

</details>

## <a id="q-26687bff"></a>Question 4 · ID 26687bff

*Domain: Network Fundamentals*

In a Cisco IOS XE router, a packet for destination 192.0.2.50 arrives on GigabitEthernet0/0/0 and the routing table shows the longest match via next hop 10.0.0.2 out GigabitEthernet0/0/1. Which statement describes the Layer 2 and Layer 3 fields after the router forwards the packet?

- **A.** Both the source and destination IP addresses are rewritten to those of the router's egress interface and the next hop; the MAC header is left unchanged.
- **B.** The destination MAC is rewritten to broadcast (ffff.ffff.ffff) and the IP TTL is unchanged so the next router can re-evaluate the path.
- **C.** The source IP and destination IP are unchanged; the source MAC becomes the router's Gi0/0/1 MAC and the destination MAC becomes the MAC of 10.0.0.2.
- **D.** The source and destination MAC addresses are preserved and only the destination IP is rewritten to the next-hop address (10.0.0.2).

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Routers do not rewrite Layer 3 source or destination IP addresses during normal forwarding; that behavior describes NAT, not routing. Layer 2 addresses, not IP addresses, are rewritten hop by hop. Reference: <https://datatracker.ietf.org/doc/html/rfc2328>
- **B.** Routed unicast traffic is never sent to the Layer 2 broadcast address; the next hop is resolved by ARP. Additionally, the IP TTL is decremented by one at each Layer 3 hop and the packet is discarded if TTL reaches zero. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipaddr_arp/configuration/xe-17/arp-xe-17-book/arp-config-arp.html>
- **C.** A router performs Layer 3 forwarding by leaving the IP source and destination addresses intact end to end and rewriting the Layer 2 header on each hop: source MAC is set to the egress interface MAC and destination MAC is set to the next-hop MAC resolved via ARP. Reference: <https://www.cisco.com/c/en/us/support/docs/ip/border-gateway-protocol-bgp/16448-arp-decode.html>
- **D.** Layer 3 forwarding does not preserve the original Layer 2 header, and the destination IP is not changed to the next-hop address; the next hop only determines where the Layer 2 frame is sent.

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B200-901%2026687bff%5D%20In%20a%20Cisco%20IOS%20XE%20router%2C%20a%20packet%20for%20destination%20192.0.2.5&exam=200-901&question=26687bff>)

</details>

## <a id="q-9bcaff10"></a>Question 5 · ID 9bcaff10

*Domain: Cisco Platforms and Development*

A Python script triggers a SDA provisioning intent API through the Catalyst Center SDK and then polls api.task.get\_task\_by\_id(task\_id) in a loop. Which condition on the returned task object indicates that the workflow completed successfully?

- **A.** The 'progress' field contains the literal string 'TASK\_MODIFY\_PUT'
- **B.** The HTTP status code of the get\_task\_by\_id call is 202 Accepted
- **C.** The 'startTime' field is greater than zero and 'rootId' equals 'taskId'
- **D.** The 'endTime' field is set and 'isError' is False

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** 'progress' carries free-form status text that varies by operation; matching a specific string is not a reliable completion check and TASK\_MODIFY\_PUT is not a standard completion marker. Reference: <https://developer.cisco.com/docs/catalyst-center/get-task-by-id/>
- **B.** get\_task\_by\_id returns 200 OK with the task body; 202 is returned by the original intent call that created the task, not by the polling call used to check its status. Reference: <https://developer.cisco.com/docs/catalyst-center/get-task-by-id/>
- **C.** 'startTime' is set as soon as the task begins, so it does not indicate completion; 'rootId' equaling 'taskId' merely means the task has no parent and says nothing about completion state. Reference: <https://developer.cisco.com/docs/catalyst-center/get-task-by-id/>
- **D.** A Catalyst Center task is still running while 'endTime' is absent; the task is finished when 'endTime' is populated, and success requires that 'isError' is False (a True value means the task ended in failure, with details in 'failureReason'). Reference: <https://developer.cisco.com/docs/catalyst-center/get-task-by-id/>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B200-901%209bcaff10%5D%20A%20Python%20script%20triggers%20a%20SDA%20provisioning%20intent%20API%20throu&exam=200-901&question=9bcaff10>)

</details>

## <a id="q-31a6ce82"></a>Question 6 · ID 31a6ce82

*Domain: Understanding and Using APIs*

A long-running Python script repeatedly calls Cisco Catalyst Center REST APIs using a previously obtained X-Auth-Token. After roughly an hour, all calls begin returning a specific HTTP status. Which status code indicates the token has expired and a new one must be obtained?

- **A.** 403 Forbidden
- **B.** 401 Unauthorized
- **C.** 440 Login Timeout
- **D.** 408 Request Timeout

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** 403 indicates the authenticated principal is recognized but lacks the role-based permission to access the resource; it does not signal token expiration on Catalyst Center. Reference: <https://datatracker.ietf.org/doc/html/rfc7231#section-6.5.3>
- **B.** Catalyst Center tokens expire after a fixed lifetime (one hour by default). Once expired, subsequent calls that include the stale X-Auth-Token return 401 Unauthorized; the client must re-authenticate against /dna/system/api/v1/auth/token to obtain a fresh token and resume. Reference: <https://developer.cisco.com/docs/catalyst-center/authentication/>
- **C.** 440 is a non-standard status used by some Microsoft IIS deployments and is not returned by the Catalyst Center REST API for token expiration. Reference: <https://datatracker.ietf.org/doc/html/rfc7231#section-6.5.1>
- **D.** 408 indicates the server closed the connection because the client did not send the request within the server's idle timeout; it is unrelated to token lifetime. Reference: <https://datatracker.ietf.org/doc/html/rfc7231#section-6.5.7>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B200-901%2031a6ce82%5D%20A%20long-running%20Python%20script%20repeatedly%20calls%20Cisco%20Catalyst&exam=200-901&question=31a6ce82>)

</details>

## <a id="q-17a97dc8"></a>Question 7 · ID 17a97dc8

*Domain: Infrastructure and Automation*

Which language is used to write Ansible playbooks?

- **A.** Python source code modules
- **B.** HashiCorp Configuration Language (HCL)
- **C.** JSON with embedded Jinja2 expressions
- **D.** YAML

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Ansible modules can be written in Python, but the playbooks that invoke those modules are YAML documents, not Python scripts. Reference: <https://docs.ansible.com/ansible/latest/dev_guide/developing_modules_general.html>
- **B.** HCL is the declarative language used by Terraform to define resources and providers; Ansible does not use HCL for its playbooks. Reference: <https://developer.hashicorp.com/terraform/language/syntax/configuration>
- **C.** Ansible supports Jinja2 templating inside variables, but playbooks are written in YAML, not JSON, as the primary serialization format. Reference: <https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_templating.html>
- **D.** Ansible playbooks are authored in YAML, which describes plays, tasks, and module parameters in a human-readable structured format that the Ansible engine parses at runtime. Reference: <https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_intro.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B200-901%2017a97dc8%5D%20Which%20language%20is%20used%20to%20write%20Ansible%20playbooks%3F&exam=200-901&question=17a97dc8>)

</details>

## <a id="q-ab9cd16a"></a>Question 8 · ID ab9cd16a

*Domain: Infrastructure and Automation*

A sequence diagram of a Meraki location analytics pipeline shows: (1) Engineer -&gt; Receiver App: deploy with configured 'validator' string and 'secret', (2) Meraki Cloud -&gt; Receiver: GET /receiver, (3) Receiver -&gt; Meraki Cloud: 200 OK with body containing the validator string, (4) Meraki Cloud -&gt; Receiver: POST /receiver every \~1 minute with JSON {'secret': '...', 'type': 'DevicesSeen', 'data': {...}}, (5) Receiver -&gt; Meraki Cloud: 200 OK. Which workflow does this represent?

- **A.** A standard webhook alert subscription where the receiver replies with an HMAC signature in the body of a GET request.
- **B.** The Meraki scanning API handshake where the cloud verifies receiver ownership via a GET validator response before streaming location data via POST.
- **C.** A Meraki action-batch polling loop where the cloud notifies the receiver of long-running configuration jobs.
- **D.** An OAuth 2.0 authorization-code grant where the cloud retrieves an access token from the receiver before posting telemetry.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Webhook alerts do not use a GET handshake with a validator string; their integrity is verified using the X-Cisco-Meraki-Webhook-Signature header on POST payloads. Reference: <https://documentation.meraki.com/Platform_Management/Dashboard_Administration/Operate_and_Maintain/How-Tos/Webhooks>
- **B.** Before forwarding location telemetry, the Meraki cloud performs a one-time GET to the receiver URL expecting the configured validator string in the body; once verified, it pushes periodic POST callbacks containing the data and the shared secret.
- **C.** Action batches are pulled by clients via GET /organizations/{id}/actionBatches/{id}; the cloud does not POST status updates to a receiver and there is no GET validator handshake. Reference: <https://developer.cisco.com/meraki/api-v1/create-organization-action-batch/>
- **D.** OAuth grants exchange codes and tokens against an identity provider, not a validator string echoed by the application receiver. Reference: <https://developer.cisco.com/meraki/api-v1/oauth-overview/>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B200-901%20ab9cd16a%5D%20A%20sequence%20diagram%20of%20a%20Meraki%20location%20analytics%20pipeline%20s&exam=200-901&question=ab9cd16a>)

</details>

## <a id="q-9c8a091d"></a>Question 9 · ID 9c8a091d

*Domain: Software Development and Design*

A developer is evaluating how XML, JSON, and YAML represent the hierarchy of a Cisco Catalyst Center site tree (Area -&gt; Building -&gt; Floor) for use in a Python automation script. Which statement accurately describes how each format conveys hierarchy?

- **A.** All three formats represent hierarchy as flattened key=value pairs joined by dot notation.
- **B.** XML and YAML use indentation to define hierarchy, while JSON uses tab characters exclusively.
- **C.** JSON nests objects using braces, YAML nests using indentation, and XML nests using opening and closing element tags.
- **D.** JSON, YAML, and XML all rely on opening and closing tag pairs to express nested structures.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Dot-notation flattening is not part of the XML, JSON, or YAML specifications; each format provides native nested structures rather than flattened keys. Reference: <https://yaml.org/spec/1.2.2/>
- **B.** XML hierarchy is defined by tag nesting, not by indentation; XML indentation is purely cosmetic, and JSON does not require tabs to be valid. Reference: <https://www.w3.org/TR/xml/#sec-logical-struct>
- **C.** JSON uses { } to delimit object members and \[ \] for arrays, YAML expresses parent/child relationships through consistent indentation levels, and XML wraps child elements between matching &lt;tag&gt; and &lt;/tag&gt; markers. Reference: <https://datatracker.ietf.org/doc/html/rfc8259#section-4>
- **D.** Only XML uses tag pairs; JSON uses braces/brackets and YAML uses indentation, so the three formats do not share a common tag-pair model. Reference: <https://www.w3.org/TR/xml/#sec-logical-struct>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B200-901%209c8a091d%5D%20A%20developer%20is%20evaluating%20how%20XML%2C%20JSON%2C%20and%20YAML%20represent%20&exam=200-901&question=9c8a091d>)

</details>

## <a id="q-710b3dbe"></a>Question 10 · ID 710b3dbe

*Domain: Application Deployment and Security*

A DevOps team maintains a single Docker image of an edge agent that must run on both Cisco IR1101 routers (ARM64) and Cisco Catalyst 9300 switches (x86\_64). They want one image tag in their registry that each device can pull and run natively. Which Docker capability addresses this requirement?

- **A.** Build a multi-platform image with docker buildx and push it under one manifest list
- **B.** Distribute the image as a tar archive and let docker load select the architecture
- **C.** Tag the x86 image and rely on QEMU emulation at runtime on every device
- **D.** Use the FROM scratch base so the image becomes architecture-independent

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** docker buildx produces a manifest list (also called a multi-arch index) that maps one tag to per-architecture image variants; each Cisco device pulls the variant matching its CPU, removing the need to maintain separate tags for ARM and x86 edge platforms. Reference: <https://docs.docker.com/build/building/multi-platform/>
- **B.** docker load imports the exact image stored in the tar; it has no logic to pick a different architecture, so a single-arch tar cannot serve both ARM and x86 devices. Reference: <https://docs.docker.com/reference/cli/docker/image/load/>
- **C.** Running an x86 image under emulation on ARM devices like the IR1101 is unsupported in IOx and would impose unacceptable CPU overhead for edge workloads. Reference: <https://www.cisco.com/c/en/us/support/docs/routers/1101-industrial-integrated-services-router/214383-build-and-deploy-a-docker-iox-package-fo.html>
- **D.** FROM scratch only removes the base layer; the compiled binaries it contains are still built for a specific CPU architecture and will not run on a different one. Reference: <https://docs.docker.com/reference/dockerfile/#from>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B200-901%20710b3dbe%5D%20A%20DevOps%20team%20maintains%20a%20single%20Docker%20image%20of%20an%20edge%20age&exam=200-901&question=710b3dbe>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Cisco. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← Cisco exams](../README.md) · [All exams](../../README.md)
