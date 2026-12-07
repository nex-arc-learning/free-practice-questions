[← CompTIA exams](../README.md) · [All exams](../../README.md)

# CompTIA CAS-005: SecurityX — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [20 more free questions and the full practice exam](<https://nex-arc-learning.com/comptia/cas-005>)

## <a id="q-96a824d2"></a>Question 1 · ID 96a824d2

*Domain: Security architecture*

A security engineer is configuring the CASB component within a SASE deployment. The organization requires real-time inline session controls, including step-up multifactor authentication during anomalous activity, for users accessing corporate SaaS applications from both managed corporate laptops and unmanaged personal devices. Which of the following CASB deployment modes best meets this requirement?

- **A.** Forward proxy, which routes all user traffic through the CASB before reaching SaaS applications
- **B.** Log collection, which ingests firewall and proxy logs to analyze cloud application usage
- **C.** Reverse proxy, which intercepts user sessions at the application layer through login flow redirection
- **D.** API-based, which connects directly to SaaS provider APIs to scan stored data and audit events

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** A forward proxy CASB requires traffic to be explicitly routed through the proxy before reaching SaaS applications, typically requiring an endpoint agent or PAC file configuration on the user device. While forward proxy mode provides real-time inline controls for managed devices where the organization controls endpoint configuration, it cannot be reliably deployed on unmanaged personal devices without installing software, failing to meet the requirement for enforcement across both device types. Reference: <https://csrc.nist.gov/pubs/sp/1800/35/final>
- **B.** Log collection mode involves the CASB ingesting firewall, proxy, or SWG log data to discover cloud application usage patterns and provide shadow IT visibility through retroactive analysis. This deployment mode offers retrospective reporting and trend analysis only and cannot enforce real-time security controls, session management, or step-up authentication because it operates entirely on historical log data after access events have already been completed. Reference: <https://csrc.nist.gov/pubs/sp/1800/35/final>
- **C.** A reverse proxy CASB redirects user traffic through the security broker at the application layer by modifying the SaaS application login flow through the identity provider. Because it intercepts sessions at the application layer using URL redirection rather than requiring endpoint agents or device configuration, it works for both managed and unmanaged devices. This mode enables real-time inline session controls including step-up MFA, download restrictions, and activity monitoring regardless of device management status. Reference: <https://csrc.nist.gov/pubs/sp/1800/35/final>
- **D.** API-based CASB connects to cloud application APIs to scan data at rest, audit activity logs, and enforce compliance policies out-of-band. Because API mode operates asynchronously by querying the cloud provider APIs after events have already occurred, it cannot provide real-time inline session controls such as step-up MFA during suspicious user activity. API mode is complementary for data-at-rest governance but insufficient for the stated real-time enforcement requirements. Reference: <https://csrc.nist.gov/pubs/sp/1800/35/final>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BCAS-005%2096a824d2%5D%20A%20security%20engineer%20is%20configuring%20the%20CASB%20component%20within&exam=CAS-005&question=96a824d2>)

</details>

## <a id="q-5551ff03"></a>Question 2 · ID 5551ff03

*Domain: Security engineering*

A development team implements an API request authentication mechanism by concatenating a shared secret with request parameters and computing SHA-256 over the concatenated value to produce an authentication token. A security engineer reviews the design and determines that an attacker who intercepts a valid request could forge authentication tokens for modified requests without knowing the secret. Which of the following best explains this vulnerability and the appropriate remediation?

- **A.** SHA-256 is deterministic, producing identical output for identical input, enabling replay of captured authentication tokens; adding a cryptographic nonce to each request input resolves this issue
- **B.** SHA-256 produces a fixed 256-bit output that enables precomputed collision-based forgery; replacing SHA-256 with SHA3-512 and its longer output prevents collision attacks
- **C.** SHA-256 uses Merkle-Damgard construction that permits length extension attacks; replacing the scheme with HMAC-SHA-256 eliminates this vulnerability
- **D.** SHA-256 block processing leaks timing information about the secret length through observable computation differences; implementing constant-time SHA3-256 comparison functions prevents the side-channel attack

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** While replay is a legitimate concern for API authentication, the security engineer specifically identified that an attacker could forge tokens for modified requests, not simply replay captured ones. Nonces address replay attacks but do not prevent the length extension vulnerability inherent in directly hashing a concatenated secret and message using the Merkle-Damgard construction, which is the actual flaw identified. Reference: <https://csrc.nist.gov/pubs/fips/180-4/upd1/final>
- **B.** Collision resistance and output length are not the relevant vulnerability in this API authentication pattern. SHA-256 provides 128 bits of collision resistance, which remains computationally secure. The actual vulnerability is the length extension attack made possible by the Merkle-Damgard construction when a secret is naively concatenated with data, not insufficient output length or collision weakness in the hash function itself. Reference: <https://csrc.nist.gov/pubs/fips/202/final>
- **C.** SHA-256 and other SHA-2 family functions are based on the Merkle-Damgard construction, which processes input in sequential blocks and produces intermediate internal states. When a secret is simply prepended to a message and hashed, an attacker who knows the hash output and message length can extend the message and compute a valid hash without knowing the secret. HMAC construction prevents this by using inner and outer padding operations with the key. Reference: <https://csrc.nist.gov/pubs/fips/180-4/upd1/final> and <https://datatracker.ietf.org/doc/html/rfc2104>
- **D.** Timing side-channel attacks target implementation-specific behavior in comparison functions, not the fundamental design of the hash algorithm. The vulnerability described in the scenario is an architectural flaw in the authentication scheme design, where concatenation of a secret with SHA-256 input exposes the construction to length extension forgery, not a timing side-channel in the hash computation or comparison routine. Reference: <https://csrc.nist.gov/pubs/fips/202/final>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BCAS-005%205551ff03%5D%20A%20development%20team%20implements%20an%20API%20request%20authentication%20&exam=CAS-005&question=5551ff03>)

</details>

## <a id="q-01201351"></a>Question 3 · ID 01201351

*Domain: Security architecture*

A security engineer is configuring an API gateway to protect backend microservices. Each microservice endpoint requires different access permissions, and the engineer must ensure that API consumers can only invoke endpoints matching the permissions granted by the OAuth 2.0 identity provider. Which configuration approach best enforces this requirement?

- **A.** Configure mutual TLS between the gateway and all consumer applications with client certificate attributes mapped to specific microservice routing rules
- **B.** Configure JWT authorizers on each route with required OAuth 2.0 scopes corresponding to the permissions needed for each microservice endpoint
- **C.** Implement request throttling and rate limiting policies at the API gateway to restrict the volume and frequency of requests each consumer can make to each endpoint
- **D.** Issue unique API keys to each consumer application and configure gateway policies that map each key to specific permitted microservice endpoint paths

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Mutual TLS provides strong client authentication using X.509 certificates and secures the transport layer with bidirectional verification. However, mTLS does not carry OAuth 2.0 scope information or map directly to the fine-grained permission grants issued by the identity provider. Certificate-based routing can restrict which clients connect but lacks the dynamic, per-request authorization granularity that OAuth 2.0 scopes provide for endpoint-level access control. Reference: <https://csrc.nist.gov/pubs/sp/800/204/final>
- **B.** JWT authorizers validate the access token's signature, expiration, issuer, and audience claims, then enforce OAuth 2.0 scope-based access control on each API route. By configuring required scopes per route, the gateway ensures that only consumers holding tokens with the appropriate scope claims can invoke the corresponding microservice endpoint. This is the recommended best practice for protecting APIs with OAuth 2.0, as scopes directly map the identity provider's permission grants to API endpoint access decisions. Reference: <https://csrc.nist.gov/pubs/sp/800/204/final>
- **C.** Rate limiting and throttling control the volume and frequency of API requests, which is an availability and abuse-prevention measure rather than an authorization control. These policies do not enforce whether consumers are permitted to access specific endpoints based on identity provider grants. A consumer with no legitimate permission for a microservice endpoint could still invoke it if rate limiting is the only control applied at the gateway. Reference: <https://csrc.nist.gov/pubs/sp/800/204/final>
- **D.** API keys identify the calling application and can be used for usage tracking and rate limiting, but they do not carry user-level authorization claims or OAuth 2.0 scopes. API keys cannot enforce fine-grained, permission-based access control tied to an identity provider's authorization grants because they operate as static identifiers without embedded scope or role information. They are appropriate for metering consumption, not for access authorization decisions. Reference: <https://csrc.nist.gov/pubs/sp/800/204/final>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BCAS-005%2001201351%5D%20A%20security%20engineer%20is%20configuring%20an%20API%20gateway%20to%20protect&exam=CAS-005&question=01201351>)

</details>

## <a id="q-645ca9a4"></a>Question 4 · ID 645ca9a4

*Domain: Security architecture*

A security architect is designing a SASE-based zero trust architecture for an organization that has eliminated its traditional network perimeter. According to NIST SP 800-207, the policy decision point (PDP) comprises two logical components. Which of the following correctly identifies these components and their respective roles?

- **A.** The policy engine authenticates subject identities using multi-factor credentials, and the policy information point correlates telemetry signals to generate risk scores for the enforcement layer.
- **B.** The policy administrator receives subject access requests directly from clients, and the policy engine configures network segments by issuing routing commands to the SD-WAN fabric.
- **C.** The policy enforcement point evaluates access requests against enterprise policies, and the policy administrator logs all access decisions for compliance audit reporting purposes.
- **D.** The policy engine evaluates access requests against enterprise policies, and the policy administrator executes those decisions by configuring the PEP to establish or terminate communication paths.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Incorrect. While the PE does consider identity information, authentication is performed by the identity management system, which is a supporting component providing input to the PE via policy information points. The PIP is not a decision-making component that generates risk scores for enforcement; it delivers telemetry and contextual data used by the PE to make informed access decisions. This option mischaracterizes the roles of both the PE and PIP within the NIST SP 800-207 architecture. Reference: <https://csrc.nist.gov/pubs/sp/800/207/final>
- **B.** Incorrect. The PA does not receive access requests directly from clients. According to NIST SP 800-207, subjects initiate access requests through the PEP, which then communicates with the PA. The PE evaluates access policies but does not issue routing commands to network infrastructure. While SD-WAN may serve as underlying transport in a SASE architecture, the PE's function is to render access decisions, not to configure network routing directly. Reference: <https://csrc.nist.gov/pubs/sp/800/207/final>
- **C.** Incorrect. The PEP does not evaluate access requests; it enforces the decisions made by the PDP. According to NIST SP 800-207, the PEP is a data plane component that guards the trust zone hosting enterprise resources by enabling, monitoring, and terminating connections based on commands received from the PA. Logging and audit are functions of supporting components, not the primary role of the PA. Assigning evaluation responsibilities to the PEP conflates enforcement with decision-making. Reference: <https://csrc.nist.gov/pubs/sp/800/207/final>
- **D.** Correct. Per NIST SP 800-207, the PDP consists of the policy engine (PE) and the policy administrator (PA). The PE is responsible for evaluating access requests against enterprise access policies using inputs from policy information points such as identity, device posture, and threat intelligence. The PA then executes the PE's decision by sending commands to the PEP to establish, maintain, or terminate the communication channel between the subject and the requested resource. In a SASE deployment, these logical functions are delivered as cloud-based services that enforce zero trust principles at scale. Reference: <https://csrc.nist.gov/pubs/sp/800/207/final>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BCAS-005%20645ca9a4%5D%20A%20security%20architect%20is%20designing%20a%20SASE-based%20zero%20trust%20ar&exam=CAS-005&question=645ca9a4>)

</details>

## <a id="q-a384665a"></a>Question 5 · ID a384665a

*Domain: Security operations*

A threat intelligence team at a financial sector ISAC determines that threat actor group 'FIN-DELTA' uses the attack pattern 'Spear-Phishing Attachment' for initial access. The team wants to share this intelligence through the ISAC's TAXII server. Which of the following correctly structures this intelligence using the STIX 2.1 graph model?

- **A.** A campaign SDO containing references to both the threat actor and the attack pattern within its object\_refs property
- **B.** An indicator SDO with a STIX pattern matching spear-phishing characteristics and external\_references to the actor
- **C.** A threat-actor SDO and an attack-pattern SDO linked by a relationship SRO with relationship\_type 'uses'
- **D.** An intrusion-set SDO with attack pattern details as a custom extension and the threat actor as created\_by\_ref

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** A Campaign SDO represents a grouping of adversarial activities conducted over a period of time, not a general container for associating threat actors with attack patterns. The object\_refs property belongs to container-type SDOs like Reports and Groupings, not Campaign objects. Expressing the threat-actor-to-attack-pattern relationship requires a dedicated Relationship SRO with the appropriate relationship\_type. Reference: <https://docs.oasis-open.org/cti/stix/v2.1/os/stix-v2.1-os.html>
- **B.** An Indicator SDO defines a detection pattern for identifying observables in security telemetry, not a relationship between a threat actor and their tactics. The external\_references property links to external documentation or databases like MITRE ATT&amp;CK or CVE entries, not for establishing relationships between STIX objects. The graph model requires Relationship SROs for object associations. Reference: <https://docs.oasis-open.org/cti/stix/v2.1/os/stix-v2.1-os.html>
- **C.** STIX 2.1 uses a graph-based model where STIX Domain Objects (SDOs) representing cyber threat concepts are connected through STIX Relationship Objects (SROs). A Relationship SRO defines directional links between two objects using source\_ref, target\_ref, and relationship\_type properties. The 'uses' relationship type between a threat-actor SDO and an attack-pattern SDO is a standard named relationship defined in the STIX 2.1 specification for expressing adversary behaviors. Reference: <https://docs.oasis-open.org/cti/stix/v2.1/os/stix-v2.1-os.html>
- **D.** The created\_by\_ref property is reserved for referencing the Identity SDO of the organization or individual that created the STIX object, not a threat actor. Using it to reference a threat actor violates STIX 2.1 specification semantics. Attack pattern details should be represented as a separate attack-pattern SDO connected through a Relationship SRO, not embedded as custom extensions. Reference: <https://docs.oasis-open.org/cti/stix/v2.1/os/stix-v2.1-os.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BCAS-005%20a384665a%5D%20A%20threat%20intelligence%20team%20at%20a%20financial%20sector%20ISAC%20determ&exam=CAS-005&question=a384665a>)

</details>

## <a id="q-ffca3e10"></a>Question 6 · ID ffca3e10

*Domain: Security operations*

A threat hunter is writing a YARA rule to detect a malware family's decryption routine in collected binary samples. The routine consistently begins with hex bytes 8B 45 and ends with C6 45 FF 15, but the number of intervening bytes between these anchor patterns varies between 2 and 4 bytes across different samples. Which of the following YARA hex string definitions correctly accommodates this variable-length gap in the decryption routine?

- **A.** <span>$</span>decrypt = { 8B 45 ?? ?? C6 45 FF 15 }
- **B.** <span>$</span>decrypt = { 8B 45 \[2\] C6 45 FF 15 }
- **C.** <span>$</span>decrypt = { 8B 45 \[-\] C6 45 FF 15 }
- **D.** <span>$</span>decrypt = { 8B 45 \[2-4\] C6 45 FF 15 }

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Using ?? ?? provides exactly two single-byte wildcards, creating a fixed 2-byte gap between the anchor patterns. While this correctly matches samples where the intervening gap is exactly 2 bytes, it fails to detect variants where the gap is 3 or 4 bytes long, reducing overall detection coverage for the malware family and missing a significant portion of the samples the hunter needs to identify. Reference: <https://yara.readthedocs.io/en/stable/writingrules.html#hexadecimal-strings>
- **B.** The \[2\] syntax defines a fixed jump of exactly 2 bytes between the patterns, making it functionally identical to the ?? ?? wildcard approach. This only detects samples where the gap is precisely 2 bytes and misses variants with 3- or 4-byte gaps. The correct syntax for specifying a variable-length range requires both minimum and maximum values separated by a hyphen within the brackets, such as \[2-4\]. Reference: <https://yara.readthedocs.io/en/stable/writingrules.html#hexadecimal-strings>
- **C.** The \[-\] syntax creates an unbounded jump that matches any number of bytes between the anchor patterns, from zero bytes to the entire remaining file length. This is excessively permissive and would match any file containing both hex sequences regardless of their proximity, generating substantial false positives from coincidental occurrences of these common byte sequences at arbitrary distances in unrelated files. Reference: <https://yara.readthedocs.io/en/stable/writingrules.html#hexadecimal-strings>
- **D.** The \[2-4\] syntax in YARA hex strings defines a jump that matches any sequence of 2, 3, or 4 bytes between the surrounding anchor patterns. This correctly accommodates the variability described where the gap ranges from 2 to 4 bytes across different malware samples. YARA jumps with range syntax are specifically designed for matching variable-length binary patterns and provide both a minimum and maximum bound to maintain detection precision while allowing flexibility. Reference: <https://yara.readthedocs.io/en/stable/writingrules.html#hexadecimal-strings>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BCAS-005%20ffca3e10%5D%20A%20threat%20hunter%20is%20writing%20a%20YARA%20rule%20to%20detect%20a%20malware%20f&exam=CAS-005&question=ffca3e10>)

</details>

## <a id="q-ddf15216"></a>Question 7 · ID ddf15216

*Domain: Security engineering*

A company uses a CI/CD pipeline to build and deploy containerized applications to a cloud environment. The security team requires automated vulnerability scanning of container images using cloud provider APIs, with the ability to block deployment of images containing critical vulnerabilities. Which of the following best addresses this requirement?

- **A.** Integrate cloud API calls into the CI/CD pipeline to invoke the container scanning service and configure the pipeline to halt when critical vulnerabilities are returned
- **B.** Implement a cloud-based web application firewall in front of the container registry that inspects image layer metadata during upload and blocks images exceeding a predefined maximum total layer size to prevent bloated or suspicious container images
- **C.** Configure the container orchestrator to perform periodic runtime vulnerability scans on all running containers, automatically quarantine pods containing critical vulnerability findings, and redeploy affected workloads from the last known clean image stored in the registry
- **D.** Deploy a generative AI model that reviews container Dockerfile instructions for insecure coding patterns and autonomously generates corrected Dockerfiles before the build stage

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Integrating cloud scanning API calls directly into the CI/CD pipeline enables shift-left security by evaluating container images during the build process before they reach production. When the scanning service API returns critical vulnerability findings, the pipeline automatically halts, preventing vulnerable images from being pushed to the registry or deployed. This provides a preventive control that blocks vulnerable containers from advancing through the deployment pipeline, addressing both stated requirements. Reference: <https://csrc.nist.gov/pubs/sp/800/190/final>
- **B.** A web application firewall inspects HTTP traffic for application-layer attacks but is not designed to perform container image vulnerability scanning. Blocking images based on layer size does not identify known software vulnerabilities such as CVEs within the image content. Image size is not a reliable security indicator, as small images can contain critical vulnerabilities while large images may be fully patched and secure. Reference: <https://csrc.nist.gov/pubs/sp/800/190/final>
- **C.** Runtime vulnerability scanning by the orchestrator is a detective control that identifies vulnerabilities only after containers are deployed and running in production. The quarantine and redeployment cycle introduces a window of exposure where vulnerable containers serve production traffic before detection occurs. This approach does not block deployment of vulnerable images at build time, which is the stated requirement, and relies on reactive remediation rather than prevention. Reference: <https://csrc.nist.gov/pubs/sp/800/190/final>
- **D.** Reviewing Dockerfile instructions for insecure patterns is a static analysis function that does not perform vulnerability scanning of the resulting container image. Known vulnerabilities exist in base images, libraries, and dependencies that cannot be detected by analyzing Dockerfile syntax alone. This approach does not use cloud provider scanning APIs to identify CVEs in the software packages included in the built container image. Reference: <https://csrc.nist.gov/pubs/sp/800/190/final>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BCAS-005%20ddf15216%5D%20A%20company%20uses%20a%20CI%2FCD%20pipeline%20to%20build%20and%20deploy%20containe&exam=CAS-005&question=ddf15216>)

</details>

## <a id="q-1588fe79"></a>Question 8 · ID 1588fe79

*Domain: Security engineering*

A security architect is designing an enterprise PKI to support certificate-based authentication for a zero trust initiative. The architect proposes a two-tier hierarchy with a standalone root CA and an enterprise subordinate issuing CA. The root CA will be kept completely disconnected from all networks. Which of the following is the primary security justification for this design?

- **A.** Allowing the root CA to use a hardware security module that requires air-gapped operation to meet FIPS 140-2 Level 3 validated configuration requirements
- **B.** Protecting the root CA private key from network-based compromise, since its compromise would invalidate the entire certificate hierarchy
- **C.** Preventing the root CA from automatically processing enrollment requests through network-accessible protocols, which limits uncontrolled certificate issuance
- **D.** Ensuring the root CA can generate OCSP responses in an isolated environment to provide tamper-proof revocation status for all end-entity certificates

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** While HSMs are strongly recommended for protecting CA private keys, HSMs do not require air-gapped or offline environments to operate or to achieve FIPS 140-2 validation at any level. HSMs function effectively in both online and offline CA deployments. The decision to keep the root CA offline is driven by the need to protect the PKI trust anchor private key from network-based threats, not by HSM operational requirements or FIPS compliance mandates.
- **B.** In a two-tier PKI hierarchy, the root CA serves as the trust anchor whose self-signed certificate validates all subordinate CAs and end-entity certificates. Keeping the root CA offline and disconnected from all networks ensures that its private key is insulated from network-based attacks. If the root CA private key were compromised, all certificates issued throughout the entire hierarchy would be untrusted, requiring a complete PKI rebuild. This is the foundational security justification for offline root CA deployments across enterprise PKI architectures. Reference: <https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2012-r2-and-2012/dn786436(v=ws.11)>
- **C.** A standalone root CA does not use automated enrollment protocols such as auto-enrollment or SCEP regardless of its network connectivity status. In a properly designed two-tier hierarchy, the root CA only issues certificates to subordinate CAs, not directly to end entities. All end-entity certificate enrollment for users and devices is handled exclusively by the online enterprise issuing CA, making network-based enrollment irrelevant to the root CA.
- **D.** Root CAs do not generate OCSP responses for end-entity certificates. OCSP responders are deployed alongside or near the issuing CA that issued the certificates being validated. In a two-tier hierarchy, the root CA's operational role is limited to issuing certificates to subordinate CAs and periodically signing its own CRL. The OCSP infrastructure operates entirely independently of whether the root CA is online or offline. Reference: <https://datatracker.ietf.org/doc/html/rfc6960> Reference: <https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2012-r2-and-2012/dn786436(v=ws.11)>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BCAS-005%201588fe79%5D%20A%20security%20architect%20is%20designing%20an%20enterprise%20PKI%20to%20suppo&exam=CAS-005&question=1588fe79>)

</details>

## <a id="q-ba17fa13"></a>Question 9 · ID ba17fa13

*Domain: Governance, risk, and compliance*

A federal agency currently reauthorizes all moderate-impact systems on a three-year cycle. The CISO proposes transitioning to ongoing authorization to achieve near real-time risk management. According to NIST SP 800-37 Rev. 2 and SP 800-137, which of the following is a prerequisite for implementing ongoing authorization?

- **A.** The system must have a current authorization to operate and the organization must have a mature ISCM program that monitors all implemented security controls
- **B.** The authorizing official must first grant a formal waiver of the three-year reauthorization requirement and delegate ongoing risk acceptance responsibilities to the system owner
- **C.** All security controls must be assessed exclusively through automated scanning tools, and vulnerability remediation must be completed within 72 hours of any discovery across all systems
- **D.** The organization must complete a full reassessment of all security controls across every moderate-impact system within 90 days prior to initiating the ongoing authorization process for those systems

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** According to NIST supplemental guidance on ongoing authorization and NIST SP 800-137, transitioning to ongoing authorization requires two key conditions: the system must have received an initial authorization to operate from the authorizing official as a result of a complete zero-base review, and the organization must have an effective Information Security Continuous Monitoring program in place that monitors all implemented security controls with appropriate rigor and frequency to support near real-time risk management decisions by the authorizing official. Reference: <https://csrc.nist.gov/pubs/sp/800/37/r2/final> and <https://csrc.nist.gov/pubs/sp/800/137/final>
- **B.** Ongoing authorization does not require a waiver of reauthorization requirements, nor does it involve delegating risk acceptance to the system owner. Under ongoing authorization, the authorizing official remains responsible and accountable for understanding and accepting risk. Ongoing authorization replaces point-in-time reauthorization with a continuous process where the authorizing official receives sufficient security-related information to make ongoing risk determination and acceptance decisions without a fixed termination date. Reference: <https://csrc.nist.gov/pubs/sp/800/37/r2/final>
- **C.** Ongoing authorization does not require that all security controls be assessed exclusively through automated tools. NIST SP 800-137 acknowledges that continuous monitoring requires both automated and manual assessment methods, since management and operational controls often cannot be evaluated by automated tools alone. Additionally, a rigid 72-hour remediation window is not a stated prerequisite for ongoing authorization; assessment frequencies and remediation timelines are determined by organizational risk tolerance and the continuous monitoring strategy. Reference: <https://csrc.nist.gov/pubs/sp/800/137/final>
- **D.** While a complete initial assessment is necessary for the initial authorization to operate, there is no specific 90-day reassessment prerequisite for transitioning to ongoing authorization. The key prerequisite is an established and mature ISCM program that continuously monitors control effectiveness at appropriate frequencies, not a one-time reassessment performed within an arbitrary timeframe. Ongoing authorization relies on continuous security-related information flow rather than periodic point-in-time assessments. Reference: <https://csrc.nist.gov/pubs/sp/800/137/final>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BCAS-005%20ba17fa13%5D%20A%20federal%20agency%20currently%20reauthorizes%20all%20moderate-impact%20&exam=CAS-005&question=ba17fa13>)

</details>

## <a id="q-a57b2f19"></a>Question 10 · ID a57b2f19

*Domain: Governance, risk, and compliance*

A payment processor migrates its cardholder data environment to an IaaS cloud platform. The cloud provider holds a PCI DSS Level 1 Attestation of Compliance (AoC) and an ISO/IEC 27017:2015 certification. The compliance officer plans to leverage the provider's compliance documentation to streamline the next PCI DSS assessment. Under the shared responsibility model, which of the following correctly describes the organization's compliance obligation?

- **A.** The organization must validate its own controls for customer-managed workloads and continuously monitor the provider's ongoing compliance status for provider-managed controls.
- **B.** The organization must engage its own QSA to independently re-assess all provider-managed infrastructure controls as part of the customer's own PCI DSS compliance assessment process.
- **C.** The provider's ISO/IEC 27017 certification eliminates the need for separate PCI DSS validation because ISO cloud security controls supersede payment industry-specific compliance standards.
- **D.** The organization can substitute the provider's AoC for its own assessment since the infrastructure hosting the CDE has already been independently validated by a qualified security assessor.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Under the PCI SSC Cloud Computing Guidelines, the allocation of responsibility for managing security controls does not exempt a customer from ensuring cardholder data is properly secured. The provider's AoC validates only the provider-managed controls within its assessed scope, such as physical security and hypervisor management. The organization remains responsible for validating its own controls over CDE application configuration, data handling, access management, and audit logging. ISO/IEC 27017 similarly emphasizes that both cloud service providers and cloud service customers must understand their shared security roles. Reference: <https://www.pcisecuritystandards.org/document_library/> and <https://www.iso.org/standard/43757.html>
- **B.** The customer's QSA does not need to re-assess controls that the provider has already validated in its own AoC. The PCI SSC Cloud Computing Guidelines allow customers to rely on a provider's AoC as evidence for provider-managed controls without requiring duplicative assessment. The customer's QSA must verify that the provider's AoC is current, covers the relevant services used, and addresses applicable PCI DSS requirements, but does not re-assess the provider's validated controls. Reference: <https://www.pcisecuritystandards.org/document_library/>
- **C.** ISO/IEC 27017 and PCI DSS are complementary but independent compliance frameworks addressing different requirements. ISO/IEC 27017 provides cloud-specific information security controls supplementing ISO/IEC 27002, while PCI DSS addresses specific requirements for protecting cardholder data during storage, processing, and transmission. Neither framework supersedes the other, and organizations must comply with both independently when applicable to their environment. Reference: <https://www.iso.org/standard/43757.html>
- **D.** A provider's AoC covers only the controls within the provider's validated scope and cannot be substituted for the customer's own PCI DSS assessment. The PCI SSC Cloud Computing Guidelines explicitly state that delegating operational responsibility does not exempt the customer from ensuring cardholder data is properly secured. The customer must undergo its own assessment covering application-level controls, data security, access management, and monitoring that the provider's AoC does not address for customer-managed components. Reference: <https://www.pcisecuritystandards.org/document_library/>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BCAS-005%20a57b2f19%5D%20A%20payment%20processor%20migrates%20its%20cardholder%20data%20environment&exam=CAS-005&question=a57b2f19>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by CompTIA. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← CompTIA exams](../README.md) · [All exams](../../README.md)
