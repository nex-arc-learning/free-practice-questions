[← CompTIA exams](../README.md) · [All exams](../../README.md)

# CompTIA CV0-004: Cloud+ — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [20 more free questions and the full practice exam](<https://nex-arc-learning.com/comptia/cv0-004>)

## <a id="q-87563ce0"></a>Question 1 · ID 87563ce0

*Domain: Security*

A development team needs a protocol that provides user identity verification through ID tokens and delegated access to cloud APIs through access tokens for a new web application. Which of the following protocols meets both requirements?

- **A.** OAuth 2.0 authorization framework
- **B.** SAML 2.0 federation protocol
- **C.** LDAP directory access protocol
- **D.** OpenID Connect (OIDC)

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** OAuth 2.0 provides delegated authorization through access tokens but does not include an authentication layer for verifying user identity. OpenID Connect was specifically created to add identity verification capabilities on top of the OAuth 2.0 framework to address this limitation. Reference: <https://csrc.nist.gov/pubs/sp/800/210/final>
- **B.** SAML 2.0 provides authentication and attribute assertions using XML but is not designed for lightweight delegated API access through access tokens. SAML is optimized for browser-based SSO rather than the modern token-based API authorization patterns needed by web applications.
- **C.** LDAP is used for querying and modifying directory services such as user accounts and group memberships. It does not provide web-based single sign-on, token-based identity verification, or delegated API authorization capabilities required by cloud web applications.
- **D.** OpenID Connect is an authentication protocol built on top of OAuth 2.0 that provides user identity verification through ID tokens and delegated API authorization through access tokens. OIDC combines both capabilities into a single protocol, making it ideal for modern cloud web applications. Reference: <https://openid.net/developers/specs/> Reference: <https://csrc.nist.gov/pubs/sp/800/63/3/final>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BCV0-004%2087563ce0%5D%20A%20development%20team%20needs%20a%20protocol%20that%20provides%20user%20ident&exam=CV0-004&question=87563ce0>)

</details>

## <a id="q-23f0012b"></a>Question 2 · ID 23f0012b

*Domain: Operations*

An organization subject to SOC 2 compliance must demonstrate to auditors that backup recoverability is regularly validated. Which of the following should the cloud administrator implement to provide the required evidence?

- **A.** Configure cross-region replication for all backup vaults to ensure geographic redundancy
- **B.** Enable audit reports that document restore test completion times and validation results
- **C.** Increase the backup retention period to store recovery points for a minimum of seven years
- **D.** Implement immutable vault locks on all backup vaults to prevent any unauthorized data deletion

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Cross-region replication distributes backup copies geographically to improve disaster recovery posture but does not demonstrate that backups have been successfully restored and validated. Geographic redundancy addresses availability, not proof of recoverability. Reference: <https://csrc.nist.gov/pubs/sp/800/53/r5/final>
- **B.** SOC 2 requires documented evidence that controls operate effectively, including backup recoverability validation. Audit reports capturing restore test completion times and validation results provide the specific evidence auditors need to verify that backups are regularly tested and recoverable. Reference: <https://csrc.nist.gov/pubs/sp/800/34/r1/final>
- **C.** Extended retention ensures recovery points remain available longer but does not prove those backups can be successfully restored. Auditors need evidence of tested recoverability, not merely evidence that backups exist and are retained per lifecycle policy. Reference: <https://csrc.nist.gov/pubs/sp/800/184/final>
- **D.** Immutable vault locks protect backups from unauthorized deletion or modification, which supports data protection policies. However, vault immutability alone does not demonstrate that backup data has been successfully restored and validated as compliance auditors require.

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BCV0-004%2023f0012b%5D%20An%20organization%20subject%20to%20SOC%202%20compliance%20must%20demonstrate&exam=CV0-004&question=23f0012b>)

</details>

## <a id="q-f5572574"></a>Question 3 · ID f5572574

*Domain: Cloud architecture*

A cloud engineer modifies application source code that is copied into a Docker image using a COPY instruction in the Dockerfile. When the engineer rebuilds the image, which of the following describes the impact on the Docker build cache?

- **A.** The build cache is preserved entirely and source changes are applied as an incremental patch.
- **B.** The entire image is rebuilt from the base layer regardless of where the change occurred.
- **C.** Only the COPY layer is rebuilt while all other layers continue to use the cache.
- **D.** The COPY layer and all subsequent layers in the Dockerfile are rebuilt.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Docker does not apply incremental patches to cached layers. When input to a layer changes, the layer is fully rebuilt rather than patched. Additionally, this invalidation cascades to all downstream layers, requiring them to rebuild as well. There is no partial or incremental update mechanism in the standard Docker build cache. Reference: <https://docs.docker.com/build/cache/>
- **B.** Docker does not rebuild the entire image when a single layer changes. Layers before the modified layer remain cached and are reused. Only the changed layer and all layers after it are rebuilt. This behavior is why ordering Dockerfile instructions from least to most frequently changing is a best practice. Reference: <https://docs.docker.com/build/building/best-practices/>
- **C.** Docker's layer caching mechanism does not allow downstream layers to use cached versions when an earlier layer has changed. Once a layer is invalidated, every subsequent layer is also invalidated and must be rebuilt, even if those layers would produce identical results. Reference: <https://docs.docker.com/build/cache/>
- **D.** Docker's build cache tracks changes at each layer. When a layer is invalidated due to changed input files, all layers that follow it must also be rebuilt because they may depend on the output of the modified layer. This cascading invalidation ensures build consistency but means that instructions placed after a frequently changing layer cannot benefit from caching. Reference: <https://docs.docker.com/build/cache/>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BCV0-004%20f5572574%5D%20A%20cloud%20engineer%20modifies%20application%20source%20code%20that%20is%20co&exam=CV0-004&question=f5572574>)

</details>

## <a id="q-785af6d2"></a>Question 4 · ID 785af6d2

*Domain: Deployment*

A company manages cloud VMs across development, staging, and production environments using Ansible. The engineer needs to apply different configuration variables depending on the target environment. Which of the following is the most appropriate inventory approach?

- **A.** Create a separate Ansible control node dedicated to each environment
- **B.** Use Ansible vault to encrypt all variable files regardless of environment
- **C.** Define host groups per environment and assign group-specific variables
- **D.** Write individual playbooks with environment values hardcoded into each task

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Deploying separate control nodes for each environment adds infrastructure complexity and management overhead. A single control node with properly structured inventory groups and group variables can efficiently manage multiple environments. Reference: <https://docs.ansible.com/ansible/latest/tips_tricks/ansible_tips_tricks.html>
- **B.** Ansible Vault encrypts sensitive data but does not differentiate configurations by environment. While vault can protect secrets within group variable files, the environment separation itself requires properly defined inventory host groups. Reference: <https://docs.ansible.com/ansible/latest/vault_guide/index.html>
- **C.** Ansible inventory supports organizing hosts into groups and assigning group-level variables through group\_vars directories. This allows a single playbook to apply environment-specific configurations based on which host group is targeted during execution. Reference: <https://docs.ansible.com/ansible/latest/inventory_guide/intro_inventory.html>
- **D.** Hardcoding environment-specific values into separate playbooks duplicates code and increases maintenance effort. Using inventory group variables with a single reusable playbook is the recommended Ansible best practice for managing environment differences. Reference: <https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_intro.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BCV0-004%20785af6d2%5D%20A%20company%20manages%20cloud%20VMs%20across%20development%2C%20staging%2C%20and&exam=CV0-004&question=785af6d2>)

</details>

## <a id="q-19392439"></a>Question 5 · ID 19392439

*Domain: Deployment*

A cloud administrator needs to provision persistent storage for a transactional database running on a cloud-hosted virtual machine. The workload requires consistent low latency and high IOPS performance. Which of the following cloud storage types should the administrator select?

- **A.** File storage with an NFS-based shared filesystem
- **B.** Object storage with an infrequent access tier
- **C.** Block storage with SSD-backed volumes
- **D.** Object storage with a standard access tier

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** NFS-based file storage introduces network protocol overhead that adds latency compared to direct block-level access. While file storage supports shared access, it does not provide the lowest latency I/O path required by high-IOPS transactional databases. Reference: <https://aws.amazon.com/compare/the-difference-between-block-file-object-storage/>
- **B.** Infrequent access storage tiers are optimized for low-cost archival with higher retrieval latency and per-request retrieval charges. This tier is designed for rarely accessed data and is fundamentally incompatible with the high IOPS needs of transactional databases. Reference: <https://cloud.google.com/discover/object-vs-block-vs-file-storage>
- **C.** Block storage provides direct low-level access to storage blocks with minimal protocol overhead. SSD-backed block volumes deliver the consistent low latency and high IOPS that transactional database workloads require for read-write intensive operations. Reference: <https://cloud.google.com/discover/object-vs-block-vs-file-storage>
- **D.** Object storage is designed for unstructured data accessed via API calls and uses a flat namespace with rich metadata. It introduces higher latency than block storage and is not suitable for transactional databases requiring direct disk-level I/O operations. Reference: <https://cloud.google.com/discover/object-vs-block-vs-file-storage>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BCV0-004%2019392439%5D%20A%20cloud%20administrator%20needs%20to%20provision%20persistent%20storage%20&exam=CV0-004&question=19392439>)

</details>

## <a id="q-e400e7ba"></a>Question 6 · ID e400e7ba

*Domain: Operations*

A cloud administrator deploys Prometheus to monitor application performance in a cloud environment. After deployment no metrics are being collected. The administrator confirms the application exposes metrics at an HTTP endpoint but the Prometheus scrape\_configs section does not include the application target. Which of the following explains why no metrics are being collected?

- **A.** The application must install a Prometheus push agent to send metrics to the server periodically.
- **B.** The application must register itself with Prometheus through a service discovery sidecar proxy.
- **C.** Prometheus uses a pull model and requires configured target endpoints to scrape.
- **D.** Prometheus requires a message broker between itself and all monitored application endpoints.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Prometheus does not require push agents on monitored targets to send metrics. Its primary collection method is pull-based, where the Prometheus server scrapes HTTP endpoints exposed by targets at configured scrape intervals. Reference: <https://prometheus.io/docs/introduction/overview/>
- **B.** While Prometheus supports various service discovery mechanisms, a sidecar proxy is not required for registration. The root cause here is the missing scrape\_configs entry; Prometheus needs either static targets or a configured discovery mechanism to locate endpoints. Reference: <https://prometheus.io/docs/introduction/overview/>
- **C.** Prometheus collects metrics using a pull-based model where the server periodically sends HTTP requests to configured target endpoints. Without the application listed in scrape\_configs, Prometheus has no targets to pull metrics from and cannot discover them automatically without explicit configuration. Reference: <https://prometheus.io/docs/introduction/overview/>
- **D.** Prometheus does not use message brokers or intermediary queuing services for metric collection. It directly scrapes HTTP endpoints on monitored targets using its pull-based model at the defined scrape intervals. Reference: <https://prometheus.io/docs/introduction/overview/>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BCV0-004%20e400e7ba%5D%20A%20cloud%20administrator%20deploys%20Prometheus%20to%20monitor%20applicat&exam=CV0-004&question=e400e7ba>)

</details>

## <a id="q-2363e05d"></a>Question 7 · ID 2363e05d

*Domain: DevOps fundamentals*

A cloud engineer deploys a Kubernetes pod containing an application container and a sidecar container for log collection. The sidecar needs to receive data from the application container over a network port. Which of the following correctly describes how these two containers communicate within the pod?

- **A.** They share the same network namespace and communicate over localhost
- **B.** They exchange data through the Kubernetes API server acting as a network intermediary
- **C.** Each container receives a separate pod IP address and communicates over the cluster network
- **D.** They require a ClusterIP Service to route network traffic between them

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** All containers within a Kubernetes pod share the same network namespace, including the IP address and port space, allowing them to reach each other via localhost without requiring any external networking configuration or Service resources. Reference: <https://kubernetes.io/docs/concepts/workloads/pods/>
- **B.** The Kubernetes API server manages cluster state and resource definitions; it does not relay network traffic between containers. Co-located containers communicate directly through their shared network namespace without any intermediary. Reference: <https://kubernetes.io/docs/concepts/workloads/pods/>
- **C.** Containers within the same pod do not receive separate IP addresses; they share a single pod IP address and use localhost for inter-container communication since they operate within a shared network namespace. Reference: <https://kubernetes.io/docs/concepts/workloads/pods/>
- **D.** A ClusterIP Service provides discovery and load balancing between pods in a cluster, not between containers within the same pod; co-located containers already share networking and do not need a Service for intra-pod communication. Reference: <https://kubernetes.io/docs/concepts/services-networking/service/>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BCV0-004%202363e05d%5D%20A%20cloud%20engineer%20deploys%20a%20Kubernetes%20pod%20containing%20an%20appl&exam=CV0-004&question=2363e05d>)

</details>

## <a id="q-3b3ce768"></a>Question 8 · ID 3b3ce768

*Domain: Cloud architecture*

A cloud administrator provisions a relational database using a managed Database as a Service (DBaaS) offering. Under the shared responsibility model, which of the following remains the customer's responsibility?

- **A.** Applying security patches and version updates to the database engine
- **B.** Managing and maintaining the host operating system for the database
- **C.** Provisioning and maintaining the underlying physical storage hardware
- **D.** Configuring database access controls and user permissions

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** In a managed DBaaS, the cloud provider automatically handles patching and updating the database engine software, removing this operational task from the customer entirely. Reference: <https://learn.microsoft.com/en-us/azure/security/fundamentals/shared-responsibility>
- **B.** With a managed DBaaS, the cloud provider is responsible for maintaining the underlying operating system, including all OS-level patching and configuration on the database host. Reference: <https://learn.microsoft.com/en-us/azure/security/fundamentals/shared-responsibility>
- **C.** Physical infrastructure provisioning and maintenance is always the cloud provider's responsibility regardless of whether the customer uses an IaaS, PaaS (DBaaS), or SaaS service model. Reference: <https://learn.microsoft.com/en-us/azure/security/fundamentals/shared-responsibility>
- **D.** Under the shared responsibility model, even when using a fully managed DBaaS (PaaS), the customer retains responsibility for configuring identity and access management, managing user permissions, and protecting data. The provider manages infrastructure, OS, and database engine maintenance. Reference: <https://learn.microsoft.com/en-us/azure/security/fundamentals/shared-responsibility>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BCV0-004%203b3ce768%5D%20A%20cloud%20administrator%20provisions%20a%20relational%20database%20using&exam=CV0-004&question=3b3ce768>)

</details>

## <a id="q-e6df723a"></a>Question 9 · ID e6df723a

*Domain: Troubleshooting*

After a cloud administrator accidentally destroys a customer-managed encryption key in the key management service, users report they cannot access any objects in the associated storage bucket. Which of the following accurately describes the impact of this action?

- **A.** The bucket automatically generates a replacement encryption key with the same identifier to maintain access.
- **B.** The objects automatically re-encrypt using the provider's default managed key after a standard grace period.
- **C.** The encrypted objects become permanently inaccessible since destroyed key material cannot be recovered.
- **D.** The objects revert to an unencrypted state, allowing anyone with bucket-level read permissions to access them.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Key management services do not automatically generate replacement keys with the same cryptographic material. Each key version contains unique material that cannot be reproduced, so a destroyed key cannot be replaced even if a new key with the same name is created. Reference: <https://csrc.nist.gov/publications/detail/sp/800-209/final>
- **B.** Objects encrypted with a customer-managed key do not automatically re-encrypt with provider-managed keys. There is no fallback mechanism or grace period that transitions objects to a different encryption key when the original CMEK is destroyed. Reference: <https://csrc.nist.gov/publications/detail/sp/800-209/final>
- **C.** When a customer-managed encryption key is destroyed, the key material is permanently deleted. Any objects encrypted with that key become permanently inaccessible because decryption requires the original key material. This irreversible action is sometimes intentionally used for crypto-shredding to ensure data cannot be recovered. Reference: <https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final>
- **D.** Objects do not revert to an unencrypted state when their encryption key is destroyed. The data remains encrypted on disk but cannot be decrypted, resulting in permanent inaccessibility rather than data exposure through loss of encryption. Reference: <https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BCV0-004%20e6df723a%5D%20After%20a%20cloud%20administrator%20accidentally%20destroys%20a%20customer&exam=CV0-004&question=e6df723a>)

</details>

## <a id="q-d1366f77"></a>Question 10 · ID d1366f77

*Domain: Security*

Several cloud resources in a production environment no longer comply with the organization's security baseline. An investigation reveals that administrators applied emergency fixes and ad-hoc modifications directly through the cloud console over several months. Which of the following best describes this security concern?

- **A.** Shadow IT
- **B.** Privilege escalation
- **C.** Configuration drift
- **D.** Resource sprawl

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Shadow IT refers to the use of unauthorized cloud services or applications provisioned without IT department approval, not to authorized administrators making direct manual changes to existing approved resources in the production environment.
- **B.** Privilege escalation involves a user gaining higher access levels than originally authorized through exploitation of vulnerabilities or misconfigurations, not the gradual divergence of resource configurations from their security baselines. Reference: <https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final>
- **C.** Configuration drift occurs when cloud resource configurations gradually deviate from established security baselines due to manual changes, emergency fixes, and unauthorized modifications applied outside of standard change management and IaC processes. Reference: <https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final> Reference: <https://csrc.nist.gov/pubs/sp/800/63/3/final>
- **D.** Resource sprawl describes the uncontrolled growth of underutilized or forgotten cloud resources that increases the attack surface, not the deviation of existing resource configurations from established security baselines.

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BCV0-004%20d1366f77%5D%20Several%20cloud%20resources%20in%20a%20production%20environment%20no%20longe&exam=CV0-004&question=d1366f77>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by CompTIA. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← CompTIA exams](../README.md) · [All exams](../../README.md)
