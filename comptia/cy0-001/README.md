[← CompTIA exams](../README.md) · [All exams](../../README.md)

# CompTIA CY0-001: SecAI+ — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [20 more free questions and the full practice exam](<https://nex-arc-learning.com/comptia/cy0-001>)

## <a id="q-d97b77d8"></a>Question 1 · ID d97b77d8

*Domain: AI-assisted security*

An organization deploys an AI-driven NDR solution to detect command-and-control beaconing in encrypted network traffic. Which of the following AI capabilities is most critical for identifying C2 beaconing activity?

- **A.** Blocking all outbound HTTPS connections to external destinations not listed on an approved allowlist
- **B.** Decrypting all TLS sessions in real time to inspect application-layer payloads for known C2 command signatures
- **C.** Comparing encrypted packet payloads against a database of known malware file hash values
- **D.** Analyzing inter-request time delta patterns to detect regular communication intervals

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Blocking all outbound HTTPS traffic to unapproved destinations is an overly restrictive preventive control that would severely disrupt legitimate business operations. NDR platforms use AI to distinguish between normal and suspicious encrypted traffic patterns through behavioral modeling rather than applying blanket denial rules, which fail to balance security with operational requirements.
- **B.** Decrypting all TLS sessions requires deploying TLS interception infrastructure, which introduces significant performance overhead, privacy risks, and potential compliance violations. AI-driven NDR platforms are specifically designed to detect C2 beaconing through metadata and behavioral analysis of encrypted traffic without requiring payload decryption, making this approach unnecessary and counterproductive for the stated goal. Reference: <https://attack.mitre.org/techniques/T1071/>
- **C.** Comparing packet payloads against known malware hash values is a signature-based approach that is ineffective for encrypted traffic since the encryption transforms the payload into unreadable ciphertext. Additionally, hash-based detection cannot identify novel or previously unseen C2 malware variants. AI-driven behavioral analysis of traffic patterns is the appropriate method for detecting C2 beaconing in encrypted sessions. Reference: <https://attack.mitre.org/>
- **D.** Analyzing inter-request time delta patterns is the most critical AI capability for detecting C2 beaconing. C2 beaconing is characterized by network traffic from compromised hosts to adversary-controlled infrastructure occurring at regular, timed intervals. AI-driven NDR solutions use machine learning to analyze timing patterns such as inter-request time deltas and session frequency to identify this periodicity in traffic flows, even when the payload content is encrypted. This behavioral approach does not require decrypting traffic, making it highly effective for detecting covert C2 channels. Reference: <https://attack.mitre.org/techniques/T1567/>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BCY0-001%20d97b77d8%5D%20An%20organization%20deploys%20an%20AI-driven%20NDR%20solution%20to%20detect%20&exam=CY0-001&question=d97b77d8>)

</details>

## <a id="q-3561aefa"></a>Question 2 · ID 3561aefa

*Domain: Securing AI systems*

An enterprise is building a platform that allows multiple business units to access AI models through inference APIs. The security team must ensure each unit can only access approved models, that request payloads conform to expected formats, and that token usage is tracked per team. Which of the following architectural components best meets these requirements?

- **A.** A SIEM platform that collects and correlates all inference request logs for security anomalies
- **B.** A network load balancer that distributes inference requests across multiple model deployment replicas
- **C.** An API gateway positioned between consumer applications and the model endpoints
- **D.** A reverse proxy server that terminates TLS connections and caches model responses

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** A SIEM platform collects, correlates, and analyzes security events and logs for threat detection and incident response. While a SIEM provides valuable observability into API usage patterns, it operates passively on collected data and does not actively enforce access controls, validate request formats, or track token consumption inline as requests flow to the model endpoints.
- **B.** A network load balancer distributes incoming traffic across multiple backend instances to improve availability and performance through even workload distribution. While load balancers handle traffic routing and basic health checks, they do not provide the application-layer capabilities needed to validate request schemas, enforce per-team access policies, or track token consumption for AI-specific inference requests. Reference: <https://csrc.nist.gov/pubs/ai/100/2/e2025/final>
- **C.** An API gateway positioned between consumer applications and the model endpoints best meets these requirements. API gateways serve as centralized enforcement points that apply authentication, request schema validation, rate limiting, token usage tracking, and content safety policies to all traffic before it reaches the model. This centralized approach ensures consistent security controls across all business units without requiring modifications to the underlying AI models or individual consumer applications. Reference: <https://www.nist.gov/itl/ai-risk-management-framework>
- **D.** A reverse proxy can terminate TLS connections and cache responses to improve performance and offload encryption processing from backend services. However, standard reverse proxies are not purpose-built to provide AI-specific controls such as per-team token usage tracking, inference request schema validation, or granular model-level access policies that the security team requires for this platform. Reference: <https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BCY0-001%203561aefa%5D%20An%20enterprise%20is%20building%20a%20platform%20that%20allows%20multiple%20bu&exam=CY0-001&question=3561aefa>)

</details>

## <a id="q-0a4899c5"></a>Question 3 · ID 0a4899c5

*Domain: Securing AI systems*

An organization's AI classification model returns full probability distributions across all output classes with every prediction. The security team needs to mitigate the risk of membership inference attacks that exploit these detailed confidence score outputs at runtime. Which of the following controls best addresses this risk?

- **A.** Deploying the model inside a hardware-based confidential computing enclave environment
- **B.** Implementing role-based access controls on the model's API endpoint resources
- **C.** Applying differential privacy noise to the model's output confidence scores
- **D.** Encrypting the API communication channel using TLS 1.3 encryption protocols

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Confidential computing enclaves protect data during processing by isolating computations in a trusted execution environment. While this prevents unauthorized access to the model and data in memory, it does not change the information content of the model's predictions returned to the caller. A user querying the model through an authorized API would still receive detailed confidence scores, which can be exploited for membership inference regardless of the computation environment. Reference: <https://owasp.org/www-project-machine-learning-security-top-10/docs/ML04_2023-Membership_Inference_Attack>
- **B.** Role-based access controls restrict which users can access the model API, but they do not change what information the model reveals in its responses. A legitimate, authorized user with valid credentials can still perform a membership inference attack by analyzing the detailed confidence scores returned from the model. Access control addresses authorization but does not mitigate the privacy leakage inherent in overly detailed model outputs. Reference: <https://owasp.org/www-project-machine-learning-security-top-10/docs/ML04_2023-Membership_Inference_Attack>
- **C.** Applying differential privacy noise to output confidence scores is the best control for this risk. Membership inference attacks exploit the difference in confidence scores between data that was in the training set and data that was not. By adding calibrated noise through differential privacy mechanisms, the model's outputs are obfuscated enough to prevent attackers from reliably distinguishing members from non-members, while still maintaining useful prediction accuracy. Reference: <https://owasp.org/www-project-machine-learning-security-top-10/docs/ML04_2023-Membership_Inference_Attack>
- **D.** Encrypting the API channel with TLS 1.3 protects the confidentiality of data in transit between the client and the server. However, TLS encryption does not alter the content of the model's predictions. A legitimate authenticated user conducting a membership inference attack would still receive the same detailed confidence scores after decrypting the response, leaving the vulnerability fully intact. Transport security does not address inference-layer privacy attacks. Reference: <https://owasp.org/www-project-machine-learning-security-top-10/docs/ML04_2023-Membership_Inference_Attack>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BCY0-001%200a4899c5%5D%20An%20organization's%20AI%20classification%20model%20returns%20full%20proba&exam=CY0-001&question=0a4899c5>)

</details>

## <a id="q-92dee5f5"></a>Question 4 · ID 92dee5f5

*Domain: Basic AI concepts related to cybersecurity*

A security team wants to shift its operations from reactive incident response to proactive defense posture management. Which of the following AI-driven capabilities in a threat intelligence platform (TIP) best supports this transition?

- **A.** Implementing role-based access controls to restrict analyst access to classified intelligence feeds
- **B.** Forecasting emerging threats by analyzing patterns and trends across historical intelligence data
- **C.** Deploying the TIP in a high-availability configuration to ensure platform uptime during outages
- **D.** Generating weekly summary reports of previously resolved security incidents for management review

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Role-based access controls are an important security governance measure for managing who can view sensitive intelligence data, but they do not contribute to proactive defense posture management. Access controls protect the confidentiality of intelligence data rather than providing the predictive threat analysis capabilities needed to shift security operations from a reactive to a proactive model. Reference: <https://www.cisa.gov/ai>
- **B.** Forecasting emerging threats through pattern and trend analysis is the correct answer. AI-driven predictive analysis in a TIP uses machine learning to identify patterns across historical threat intelligence data, enabling security teams to anticipate likely future attacks and proactively strengthen defenses before threats materialize. This predictive capability is the key AI function that transitions organizations from reacting to incidents after they occur to managing their defense posture against emerging threats. Reference: <https://attack.mitre.org/>
- **C.** Deploying the TIP in a high-availability configuration addresses platform resilience and service availability, not proactive defense posture management. While ensuring the TIP remains operational during outages is important for continuity, high availability is an infrastructure concern that does not provide the predictive intelligence analysis capabilities needed to anticipate emerging threats and adjust defenses proactively.
- **D.** Generating summary reports of resolved incidents is a retrospective reporting function, not a proactive defense capability. While historical reports provide awareness of past events, they describe what has already happened rather than predicting what will happen next. Proactive defense posture management requires forward-looking intelligence that enables teams to anticipate and prepare for threats before they occur, which is a function of AI-driven predictive analysis. Reference: <https://csrc.nist.gov/pubs/sp/800/61/r2/final>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BCY0-001%2092dee5f5%5D%20A%20security%20team%20wants%20to%20shift%20its%20operations%20from%20reactive%20&exam=CY0-001&question=92dee5f5>)

</details>

## <a id="q-8758cdc3"></a>Question 5 · ID 8758cdc3

*Domain: Basic AI concepts related to cybersecurity*

A cybersecurity vendor builds a deep learning-based malware classifier that processes raw executable bytes and automatically discovers meaningful patterns without manual analysis. Which of the following best describes this capability of deep learning?

- **A.** Pattern matching against a predefined set of known threat signatures
- **B.** Automatic feature extraction through hierarchical layers
- **C.** Reinforcement-based reward optimization of detection rules
- **D.** Dimensionality reduction through statistical sampling methods

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Signature-based pattern matching compares inputs against a database of known threat signatures and requires manual creation and maintenance of those signatures. The scenario explicitly describes a system that discovers features automatically without manual analysis, which is fundamentally different from signature-based approaches that rely entirely on human-defined patterns. Reference: <https://owasp.org/www-project-machine-learning-security-top-10/>
- **B.** Deep learning models automatically extract meaningful features from raw data through successive layers of processing. Each layer learns increasingly abstract representations, from basic byte patterns at lower layers to complex behavioral indicators at higher layers, eliminating the need for manual feature engineering and allowing the model to discover optimal malware classification features on its own. Reference: <https://www.comptia.org/en-us/certifications/secai/>
- **C.** Reinforcement learning optimizes actions based on reward and penalty signals from an environment. The scenario describes a model that processes raw data and learns features automatically during training, which is characteristic of deep learning hierarchical feature extraction, not the trial-and-error reward-based optimization process used in reinforcement learning approaches. Reference: <https://www.nist.gov/itl/ai-risk-management-framework>
- **D.** Dimensionality reduction techniques such as PCA reduce the number of features in a dataset using statistical methods. While deep learning models may internally reduce dimensionality, the key capability described is the automatic discovery and learning of meaningful features from raw data, which is distinct from statistical methods that simply summarize existing features.

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BCY0-001%208758cdc3%5D%20A%20cybersecurity%20vendor%20builds%20a%20deep%20learning-based%20malware%20&exam=CY0-001&question=8758cdc3>)

</details>

## <a id="q-cf367380"></a>Question 6 · ID cf367380

*Domain: AI-assisted security*

A SOC team receives thousands of daily alerts from disconnected endpoint, email, and identity security tools, causing analysts to miss high-priority threats. Which of the following describes how an AI-augmented XDR platform best addresses this operational challenge?

- **A.** Routing all alerts into a ticketing system for sequential manual analyst review
- **B.** Increasing SOC analyst headcount to ensure each individual alert is reviewed
- **C.** Suppressing all alerts rated below high severity to reduce total alert volume
- **D.** Grouping related signals into unified incidents through AI-driven cross-domain correlation

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Routing alerts to a ticketing system organizes the workflow but does not reduce the volume of alerts or help analysts understand which alerts are related. Sequential manual review of thousands of daily alerts is unsustainable and does not provide the AI-driven correlation needed to identify multi-domain attack patterns. This approach addresses tracking but not the analytical challenge of connecting related signals. Reference: <https://owasp.org/www-project-machine-learning-security-top-10/>
- **B.** Increasing analyst headcount is a staffing decision that does not scale effectively against growing alert volumes. Without AI-driven correlation to group related alerts and prioritize incidents, additional analysts would still be reviewing individual disconnected alerts without cross-domain context. The fundamental problem is analytical, not a resource limitation that can be solved by adding more manual reviewers.
- **C.** Suppressing all alerts below a certain severity threshold arbitrarily eliminates visibility into potentially important signals. Attackers often generate low-severity individual alerts that only become significant when correlated together into an attack chain. Blanket suppression based on individual alert severity creates detection blind spots and does not address the root cause of alert fatigue, which is the lack of cross-domain context and correlation. Reference: <https://www.nist.gov/itl/ai-risk-management-framework>
- **D.** Grouping related signals into unified incidents is correct. An XDR platform uses a cross-domain correlation engine and AI to connect alerts across endpoints, networks, email, and cloud environments. By implementing correlation rules that group related signals into incidents, XDR reduces noise while highlighting high-priority cyberthreats. This approach surfaces the full attack story rather than presenting thousands of isolated alerts, enabling analysts to focus on actual threats. Reference: <https://www.comptia.org/en-us/certifications/secai/>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BCY0-001%20cf367380%5D%20A%20SOC%20team%20receives%20thousands%20of%20daily%20alerts%20from%20disconnec&exam=CY0-001&question=cf367380>)

</details>

## <a id="q-17b37672"></a>Question 7 · ID 17b37672

*Domain: AI governance, risk, and compliance*

A European bank deploys a third-party AI system for automated creditworthiness assessments. The compliance team must identify the bank's obligations as a deployer of a high-risk AI system under the EU AI Act. Which obligation specifically applies to the deployer in this scenario?

- **A.** Assigning trained personnel for human oversight and retaining system-generated logs for the required retention period
- **B.** Registering the AI system in the Commission-maintained EU AI database by providing the system's identity, version, intended purpose, and deployment details
- **C.** Conducting the formal conformity assessment and affixing the CE marking on the AI system before the bank's initial deployment
- **D.** Creating and maintaining the AI model's technical documentation including training data details, model architecture, and testing methodology

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct. Under Article 26 of the EU AI Act, deployers of high-risk AI systems must assign appropriately trained personnel with the authority needed to exercise human oversight and retain automatically generated logs for at least six months. These deployer obligations apply regardless of whether the third-party provider has completed its own conformity activities. For creditworthiness deployments, the deployer must also complete a Fundamental Rights Impact Assessment under Article 27. Reference: <https://eur-lex.europa.eu/eli/reg/2024/1689/oj>
- **B.** Incorrect. Registering the high-risk AI system in the EU AI database under Article 49 is primarily the provider's obligation. Providers must complete registration before market placement, providing the system's identity, version, intended purpose, and affected populations. While deployers have certain registration obligations for specific contexts, the comprehensive system registration responsibility rests with the provider of the high-risk AI system. Reference: <https://eur-lex.europa.eu/eli/reg/2024/1689/oj>
- **C.** Incorrect. Conducting the conformity assessment and affixing the CE marking are obligations of the provider, not the deployer, under the EU AI Act. The provider who develops or places the high-risk AI system on the market is responsible for completing conformity assessment procedures under Article 43 and obtaining CE marking. The deployer's obligations under Article 26 focus on operating the system according to provider instructions, implementing human oversight, and retaining logs. Reference: <https://eur-lex.europa.eu/eli/reg/2024/1689/oj>
- **D.** Incorrect. Developing and maintaining technical documentation is a provider obligation, not a deployer obligation. Under the EU AI Act, providers of high-risk AI systems must create and maintain technical documentation per Annex IV requirements covering the model's design, training data, and testing processes. The bank as a deployer is not required to produce this documentation but must operate the system according to the provider's instructions and fulfill deployer-specific duties. Reference: <https://eur-lex.europa.eu/eli/reg/2024/1689/oj>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BCY0-001%2017b37672%5D%20A%20European%20bank%20deploys%20a%20third-party%20AI%20system%20for%20automate&exam=CY0-001&question=17b37672>)

</details>

## <a id="q-50a5cb26"></a>Question 8 · ID 50a5cb26

*Domain: Securing AI systems*

A security analyst performs robustness testing on an AI anomaly detection model by generating adversarial inputs using known attack methods. Which of the following metrics is most appropriate for quantifying the model's resilience to adversarial manipulation?

- **A.** Attack success rate against the generated adversarial examples
- **B.** Mean time to recover from adversarial input processing failures
- **C.** Latency of the model's feature extraction pipeline during adversarial input testing
- **D.** Total number of training epochs completed during model development

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct. Attack success rate (ASR) is the standard metric for evaluating model robustness against adversarial inputs. ASR measures the percentage of adversarial examples that successfully fool the model into producing incorrect predictions. A lower ASR indicates higher model robustness. This metric directly quantifies the effectiveness of adversarial inputs against the model and is widely used in robustness evaluation testing. Reference: <https://csrc.nist.gov/pubs/ai/100/2/e2023/final>
- **B.** Incorrect. Mean time to recover (MTTR) is an incident response metric measuring how quickly a system restores normal operations after a failure or disruption. MTTR does not measure a model's ability to correctly classify adversarial inputs and is not applicable to model robustness evaluation. Robustness evaluation requires metrics that assess prediction accuracy under adversarial conditions.
- **C.** Incorrect. Feature extraction latency measures the processing speed of the model's computational pipeline, which is an operational performance metric. It does not assess whether the model correctly classifies inputs when confronted with adversarial perturbations. Robustness evaluation requires metrics that capture the model's classification accuracy under adversarial conditions rather than its processing speed. Reference: <https://csrc.nist.gov/pubs/ai/100/2/e2023/final>
- **D.** Incorrect. Training epoch count indicates how many times the model iterated through the training dataset during development. While relevant to training configuration and convergence, epoch count does not measure how resistant the model is to adversarial manipulation at inference time. A model may complete many training epochs and still remain vulnerable to adversarial perturbations. Reference: <https://csrc.nist.gov/pubs/ai/100/2/e2023/final>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BCY0-001%2050a5cb26%5D%20A%20security%20analyst%20performs%20robustness%20testing%20on%20an%20AI%20anom&exam=CY0-001&question=50a5cb26>)

</details>

## <a id="q-2f3ac1b8"></a>Question 9 · ID 2f3ac1b8

*Domain: Securing AI systems*

A healthcare organization deploys an AI diagnostic model through a prediction API. The inference runtime monitoring system detects that a single consumer account is submitting queries at 50 times the established behavioral baseline with input features being systematically varied in small increments. Which of the following attacks is MOST likely being attempted?

- **A.** Data poisoning attack
- **B.** Adversarial evasion attack
- **C.** Membership inference attack
- **D.** Model inversion attack

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Data poisoning attack is incorrect. Data poisoning targets the integrity of the model's training data to manipulate its learned behavior and occurs during the training phase, not at inference time through API queries. The scenario describes activity against a deployed model through its prediction API, which is strictly an inference-time operation. An attacker cannot conduct data poisoning by submitting prediction queries to a model that is already trained and deployed in production. Reference: <https://owasp.org/www-project-machine-learning-security-top-10/> and <https://csrc.nist.gov/pubs/ai/100/2/e2025/final>
- **B.** Adversarial evasion attack is incorrect. Adversarial evasion attacks craft carefully perturbed inputs designed to cause the model to misclassify data at inference time. The attacker's goal in evasion is to bypass the model's detection or classification capabilities, not to extract private information from it. The scenario describes an information-gathering pattern where the attacker collects model responses across systematically varied inputs to reconstruct data, which aligns with model inversion rather than evasion. Reference: <https://owasp.org/www-project-machine-learning-security-top-10/> and <https://csrc.nist.gov/pubs/ai/100/2/e2025/final>
- **C.** Membership inference attack is incorrect. Membership inference attacks aim to determine whether a specific data record was included in the model's training set, typically by analyzing the model's confidence scores for that targeted record. These attacks do not characteristically involve systematically varying input features in small increments across many queries. Instead, they focus on observing the model's prediction confidence for specific known data points and comparing responses between members and non-members of the training set. Reference: <https://owasp.org/www-project-machine-learning-security-top-10/> and <https://csrc.nist.gov/pubs/ai/100/2/e2025/final>
- **D.** Model inversion attack is correct. Model inversion attacks use systematic querying with varied inputs to reconstruct sensitive training data attributes from the model's predictions. The pattern of a single consumer rapidly submitting queries with incrementally modified input features is characteristic of an attacker probing the model to reverse-engineer private training data. Runtime inference monitoring that tracks query patterns against established behavioral baselines is a critical defense for detecting this type of privacy attack at the inference layer. Reference: <https://owasp.org/www-project-machine-learning-security-top-10/> and <https://csrc.nist.gov/pubs/ai/100/2/e2025/final>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BCY0-001%202f3ac1b8%5D%20A%20healthcare%20organization%20deploys%20an%20AI%20diagnostic%20model%20thr&exam=CY0-001&question=2f3ac1b8>)

</details>

## <a id="q-184df38d"></a>Question 10 · ID 184df38d

*Domain: AI governance, risk, and compliance*

An organization needs to ensure that only reviewed and approved AI models are deployed to production through its MLOps workflow. Which of the following controls best enforces this governance requirement?

- **A.** Encrypting all model weights using hardware security modules before any deployment
- **B.** Implementing network segmentation between model training and production environments
- **C.** A model registry with mandatory approval workflows and version tracking
- **D.** Restricting all model development to a single approved machine learning framework

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Encrypting model weights with hardware security modules protects model intellectual property and prevents unauthorized extraction or tampering with model parameters. However, encryption does not enforce review and approval governance. A model could be encrypted and deployed to production without ever undergoing a formal governance approval workflow or review process. Reference: <https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final>
- **B.** Network segmentation between training and production environments provides infrastructure isolation that limits lateral movement and unauthorized access between environments. While segmentation strengthens security boundaries, it does not enforce the model review and approval governance required. Models could still be deployed without formal review if no approval workflow exists.
- **C.** A model registry with mandatory approval workflows is the correct answer. The model registry provides a centralized governance mechanism that requires formal review and sign-off before models can be promoted to production. Combined with version tracking, it maintains a complete audit trail of all approvals and rejections, ensuring that only authorized models are deployed while supporting accountability and compliance requirements. Reference: <https://csrc.nist.gov/pubs/sp/800/207/final>
- **D.** Restricting development to a single ML framework limits tooling choices but does not enforce governance over which specific models are approved for production deployment. Even within a standardized framework, models could bypass review processes and be deployed without authorization. The governance gap concerns approval workflows and oversight, not framework standardization. Reference: <https://csrc.nist.gov/pubs/sp/800/218/a/final>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BCY0-001%20184df38d%5D%20An%20organization%20needs%20to%20ensure%20that%20only%20reviewed%20and%20appro&exam=CY0-001&question=184df38d>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by CompTIA. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← CompTIA exams](../README.md) · [All exams](../../README.md)
