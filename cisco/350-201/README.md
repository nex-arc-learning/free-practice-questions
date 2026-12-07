[← Cisco exams](../README.md) · [All exams](../../README.md)

# Cisco 350-201: CBRCOR – Cybersecurity Core — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [10 more free questions and the full practice exam](<https://nex-arc-learning.com/cisco/350-201>)

## <a id="q-988360d5"></a>Question 1 · ID 988360d5

*Domain: Automation*

An automation script must obtain a fresh bearer token to call the Cisco XDR API. It POSTs grant\_type=client\_credentials to the /iroh/oauth2/token endpoint using HTTP Basic with the client\_id and client\_password. The server responds with HTTP 200 OK and a JSON body containing the keys access\_token, token\_type, expires\_in, and scope. Which interpretation correctly maps the 200 response to the token-lifecycle next step?

- **A.** The 200 response indicates the existing token has been refreshed in place; the original token will continue to work and no header change is needed
- **B.** The 200 means the request was accepted asynchronously; the script must poll a status URL until the token\_type field becomes 'Bearer'
- **C.** The credentials were accepted; extract the access\_token value and send it as 'Authorization: Bearer &lt;access\_token&gt;' on subsequent API calls until expires\_in elapses
- **D.** The 200 indicates only that the endpoint exists; the script must follow up with a separate GET to retrieve the access\_token

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** client\_credentials returns a brand-new access\_token each call; the previous token is not 'refreshed in place' and must be replaced in subsequent Authorization headers. Reference: <https://datatracker.ietf.org/doc/html/rfc6749#section-4.4>
- **B.** OAuth2 client\_credentials is synchronous; the access\_token is returned in the same 200 response, and token\_type is set immediately. Reference: <https://datatracker.ietf.org/doc/html/rfc6749#section-5.1>
- **C.** HTTP 200 from the OAuth2 token endpoint confirms successful client\_credentials authentication. The script reads the access\_token from the JSON body and uses it as a bearer token; expires\_in (in seconds) tells the script when it must refresh. Reference: <https://datatracker.ietf.org/doc/html/rfc6749#section-4.4.3>
- **D.** OAuth2 returns the token directly in the 200 response body of the token request; no follow-up call is required. The token endpoint is RFC 6749-compliant. Reference: <https://datatracker.ietf.org/doc/html/rfc6749#section-5.1>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B350-201%20988360d5%5D%20An%20automation%20script%20must%20obtain%20a%20fresh%20bearer%20token%20to%20cal&exam=350-201&question=988360d5>)

</details>

## <a id="q-97b68f6e"></a>Question 2 · ID 97b68f6e

*Domain: Automation*

A network team has legacy NetFlow v5 exporters and several Cisco Secure Firewalls that must feed both an on-prem Cisco Secure Network Analytics deployment and Cisco Security Analytics and Logging (SAL) SaaS for ML-based behavioral analytics. Which Cisco component is purpose-built to receive this heterogeneous telemetry, transform it, and replicate copies to multiple destinations including SAL and the SNA Flow Collectors?

- **A.** Cisco Identity Services Engine (ISE) Policy Service Node
- **B.** Cisco Telemetry Broker
- **C.** Cisco Cyber Vision Sensor
- **D.** Cisco Catalyst Center Assurance

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** ISE handles authentication, authorization, and posture; it does not normalize or replicate NetFlow/syslog telemetry to analytics back-ends. Reference: <https://www.cisco.com/c/en/us/products/security/identity-services-engine/ise-ds.html>
- **B.** Cisco Telemetry Broker (CTB) ingests heterogeneous telemetry (NetFlow, IPFIX, syslog, NSEL), transforms and filters it, and brokers copies to multiple destinations such as Secure Network Analytics Flow Collectors and SAL SaaS for downstream ML analytics. Reference: <https://www.cisco.com/c/en/us/products/security/telemetry-broker/index.html>
- **C.** Cyber Vision sensors provide passive OT/IoT asset visibility; they do not act as a telemetry-replication broker for SNA and SAL. Reference: <https://www.cisco.com/c/en/us/products/security/cyber-vision/index.html>
- **D.** Catalyst Center Assurance focuses on network operations telemetry for the Catalyst fabric; it is not a multi-destination broker for security analytics pipelines. Reference: <https://www.cisco.com/c/en/us/products/collateral/cloud-systems-management/dna-center/nb-06-dna-center-data-sheet-cte-en.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B350-201%2097b68f6e%5D%20A%20network%20team%20has%20legacy%20NetFlow%20v5%20exporters%20and%20several%20C&exam=350-201&question=97b68f6e>)

</details>

## <a id="q-3275249c"></a>Question 3 · ID 3275249c

*Domain: Techniques*

A SOC director is preparing a board update to justify SOAR automation funding. The director uses Cisco Secure Network Analytics alarm timestamps (alarm-fired time vs analyst-acknowledged/closed time) to compute mean time to detect (MTTD) and mean time to respond (MTTR) over the last quarter. MTTD averages 4 minutes, but MTTR averages 19 hours. Which metric-driven message most accurately justifies the SOAR investment to leadership?

- **A.** An MTTD of 4 minutes indicates the SIEM correlation engine is broken, and a SOAR platform will replace the SIEM and rebuild all correlation rules from scratch
- **B.** Both MTTD and MTTR are within target, so the funding should instead be redirected to deploying additional NetFlow exporters and increasing flow retention to seven years for compliance
- **C.** An MTTR of 19 hours indicates flow telemetry must be retained longer; the SOAR investment will provide the cold-storage tier required for that extended retention
- **D.** Detection latency is low; response time is the dominant cost, so SOAR playbooks that auto-enrich, triage, and contain alarms will reduce MTTR with the largest measurable impact

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** A 4-minute MTTD is excellent and indicates correlation is working; SOAR orchestrates across a SIEM rather than replacing it, so this misreads both the metric and the SOAR/SIEM relationship.
- **B.** An MTTR of 19 hours is not within target for most SOC programs and a SOAR justification cannot be redirected to telemetry expansion without addressing the response gap shown in the data. Reference: <https://csrc.nist.gov/pubs/sp/800/61/r2/final>
- **C.** Long MTTR reflects analyst response capacity, not flow-retention duration, and SOAR is not a storage tier; the narrative confuses workflow automation with telemetry archival. Reference: <https://csrc.nist.gov/pubs/sp/800/61/r2/final>
- **D.** Stealthwatch alarm-fired and acknowledged timestamps directly yield MTTD and MTTR, and the data shows the bottleneck is response, not detection. SOAR's core value (orchestration, automated enrichment, and containment playbooks) targets exactly that gap, making this the metric-aligned executive narrative the 350-201 exam expects. Reference: <https://www.cisco.com/c/en/us/products/security/security-orchestration-automation-response.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B350-201%203275249c%5D%20A%20SOC%20director%20is%20preparing%20a%20board%20update%20to%20justify%20SOAR%20a&exam=350-201&question=3275249c>)

</details>

## <a id="q-bde4aa58"></a>Question 4 · ID bde4aa58

*Domain: Techniques*

Pre-deployment policy for Cisco Umbrella applied to staging instances built from a hardened image must prevent any DNS resolution to domains classified as Command and Control Callbacks, Malware, and Newly Seen Domains, while still surfacing each blocked attempt to the SOC. Which Umbrella configuration accomplishes this?

- **A.** Add the threats to the Content Categories list and set the action to Allow with logging
- **B.** Apply the Default policy without modification because it already blocks all Security Categories at maximum sensitivity
- **C.** Disable the Intelligent Proxy and rely solely on a custom destination list of known-bad FQDNs
- **D.** Enable the relevant Security Categories in the policy with the action set to Block, with logging enabled so blocks appear in Activity Search

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Content Categories cover acceptable-use topics (gambling, social media, etc.), not threat categories; allowing them would not block C2 or malware domains. Reference: <https://docs.umbrella.com/deployment-umbrella/docs/content-categories>
- **B.** The Default policy does not enable every Security Category by default; categories such as Newly Seen Domains must be explicitly enabled to block. Reference: <https://docs.umbrella.com/deployment-umbrella/docs/manage-policies>
- **C.** Static destination lists cannot keep pace with C2 and Newly Seen Domains, and disabling the Intelligent Proxy reduces, not increases, threat coverage.
- **D.** Security Categories (Malware, C2 Callbacks, Newly Seen Domains, etc.) are the threat-oriented categories Umbrella enforces; setting them to Block with logging both stops the resolution and exposes attempts in Activity Search/reports. Reference: <https://www.cisco.com/c/en/us/products/security/umbrella/index.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B350-201%20bde4aa58%5D%20Pre-deployment%20policy%20for%20Cisco%20Umbrella%20applied%20to%20staging%20&exam=350-201&question=bde4aa58>)

</details>

## <a id="q-8ddaca49"></a>Question 5 · ID 8ddaca49

*Domain: Techniques*

A messaging engineer is configuring Cisco Secure Email Gateway to use Talos-driven sender intelligence so that mail from low-reputation IPs is rejected at SMTP conversation time, while mail from neutral-reputation IPs is throttled and content-scanned. Which Talos data point should the engineer bind these mail-flow policies to?

- **A.** The web URL category (e.g., 'Business and Industry') Talos assigns to the sending domain
- **B.** The IP Reputation (SBRS) score that Talos computes for the sending mail server
- **C.** The CVSS vector string Talos has assigned to the most recent CVE for the sending MTA software
- **D.** The Snort SID that Talos has published for the sending domain

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Web URL category is consumed by Secure Web Appliance/Umbrella for HTTP/S policy, not by Email Gateway for SMTP connection acceptance. Reference: <https://talosintelligence.com/reputation_center>
- **B.** Talos publishes a numeric IP Reputation score (historically branded SenderBase Reputation Score, SBRS) for sending mail servers. Cisco Secure Email Gateway maps SBRS ranges to mail-flow policies (BLOCKED, THROTTLED, ACCEPTED, TRUSTED), enabling reputation-based connection-time decisions before content inspection.
- **C.** CVSS vectors describe vulnerability severity, not whether a given IP is currently sending malicious mail; mail-flow policy is reputation-based. Reference: <https://www.first.org/cvss/specification-document>
- **D.** Snort SIDs identify IPS rules for in-band traffic inspection, not SMTP-time sender reputation classification at an email gateway. Reference: <https://www.snort.org/rule_docs>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B350-201%208ddaca49%5D%20A%20messaging%20engineer%20is%20configuring%20Cisco%20Secure%20Email%20Gatew&exam=350-201&question=8ddaca49>)

</details>

## <a id="q-13c9ff44"></a>Question 6 · ID 13c9ff44

*Domain: Processes*

After dynamic analysis completes in Cisco Secure Malware Analytics, an analyst must (1) share findings with other SOC teammates for human review and (2) feed the extracted IOCs into a SOAR playbook that programmatically updates blocklists. Which output options are most appropriate for these two purposes, respectively?

- **A.** A printed PDF for human review, and an HTML report scraped by the SOAR playbook to extract IOCs from the sample's analysis page
- **B.** A screen recording exported from the Glovebox for human review, and a CSV email export of indicators for SOAR ingestion into the playbook
- **C.** A raw PCAP attached to the case for human review, and a YARA rule auto-published by Threat Grid for SOAR consumption in blocklisting
- **D.** A shareable sample-report URL (permalink) for human review, and the JSON report retrieved via the Threat Grid API for SOAR automation

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Scraping rendered HTML is fragile and unsupported when a structured JSON API is available; SOAR platforms should consume the official API.
- **B.** Glovebox recordings are useful for understanding interactive runs but are not the standard collaboration artifact, and emailed CSVs are not the supported programmatic interface for SOAR consumption. Reference: <https://www.cisco.com/c/en/us/td/docs/security/threat_grid/admin-guide/v2-12/b_threat-grid-admin-guide.html>
- **C.** PCAPs are evidence artifacts, not summaries fit for SOC review, and Threat Grid does not auto-publish YARA rules to SOAR for blocklisting; blocklists are built from extracted indicators. Reference: <https://www.cisco.com/c/en/us/products/security/threat-grid/index.html>
- **D.** Threat Grid produces a permalinked sample report viewable by other authorized users (ideal for SOC review) and exposes the same analysis as machine-readable JSON via /samples/{id}/analysis.json, which SOAR platforms parse to extract IOCs. Reference: <https://www.cisco.com/c/en/us/td/docs/security/threat_grid/api-docs/threat-grid-api.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B350-201%2013c9ff44%5D%20After%20dynamic%20analysis%20completes%20in%20Cisco%20Secure%20Malware%20Ana&exam=350-201&question=13c9ff44>)

</details>

## <a id="q-7e39663c"></a>Question 7 · ID 7e39663c

*Domain: Processes*

A database server in Cisco Secure Network Analytics generates these alarms in order: 'Suspect Data Hoarding' followed by 'Suspect Data Loss' to an external IP. Cisco Threat Intelligence Director flags the destination IP on a feed only two hours after the data loss event. Which interpretation of this sequence is most accurate for kill-chain narrative reconstruction?

- **A.** The sequence indicates Reconnaissance because data was being collected internally before being moved
- **B.** Without a concurrent TID hit at the time of the flow, the data loss alarm should be dismissed as a false positive event
- **C.** Suspect Data Loss is an internal-only metric in Stealthwatch and does not reflect external exfiltration
- **D.** Actions on Objectives (exfiltration); the late TID hit reflects feed lag and should be retroactively correlated to the timeline

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Reconnaissance is attacker information gathering before compromise; internal data accumulation by an already-active attacker followed by outbound transfer is exfiltration, not reconnaissance. Reference: <https://www.lockheedmartin.com/en-us/capabilities/cyber/cyber-kill-chain.html>
- **B.** Stealthwatch behavioral alarms are independent of TID; absence of an immediate TID match does not invalidate a behavioral exfiltration finding and should not be discarded. Reference: <https://www.cisco.com/c/en/us/products/collateral/security/stealthwatch/at-a-glance-c45-739851.html>
- **C.** Suspect Data Loss specifically tracks abnormally large outbound transfers from an inside host to an outside destination, which is exfiltration evidence.
- **D.** Data Hoarding followed by Data Loss to an external endpoint indicates staging then exfiltration, which is Actions on Objectives. TID feeds are time-shifted intelligence; analysts should retroactively enrich prior flow records when a feed update arrives. Reference: <https://www.cisco.com/c/en/us/td/docs/security/firepower/630/configuration/guide/fpmc-config-guide-v63/cisco_threat_intelligence_director__tid_.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B350-201%207e39663c%5D%20A%20database%20server%20in%20Cisco%20Secure%20Network%20Analytics%20generate&exam=350-201&question=7e39663c>)

</details>

## <a id="q-db10eadb"></a>Question 8 · ID db10eadb

*Domain: Processes*

While documenting detective controls in a threat model, an analyst maps each Cisco Talos campaign advisory to the corresponding Snort SIDs and ClamAV signatures Talos publishes alongside it. What role do these signatures play within the threat model?

- **A.** They serve as compensating preventive controls that fully replace patching obligations for the underlying vulnerabilities the campaign exploits
- **B.** They define the asset inventory boundaries used to scope the threat model and identify trust boundaries between architectural zones
- **C.** They operationalize the campaign's IOCs and TTPs as network and host detective controls deployable across the SOC stack
- **D.** They quantify residual risk so analysts can compute CVSS environmental scores for each documented technique referenced in the entry

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Detection signatures do not remediate the underlying vulnerability; patching remains required, and signatures are detective rather than preventive. Reference: <https://csrc.nist.gov/pubs/sp/800/40/r4/final>
- **B.** Asset and trust-boundary definition is performed during model decomposition and is unrelated to detection signatures. Reference: <https://csrc.nist.gov/publications/detail/sp/800-154/draft>
- **C.** Talos releases Snort and ClamAV coverage with its advisories so defenders can immediately deploy network and endpoint detections that map to the documented IOCs and behaviors, fulfilling the detective-control role in the threat model. Reference: <https://blog.talosintelligence.com/>
- **D.** Signatures do not produce CVSS environmental metrics; CVSS scoring is independent of detection content. Reference: <https://www.first.org/cvss/v3.1/specification-document>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B350-201%20db10eadb%5D%20While%20documenting%20detective%20controls%20in%20a%20threat%20model%2C%20an%20a&exam=350-201&question=db10eadb>)

</details>

## <a id="q-a53da87c"></a>Question 9 · ID a53da87c

*Domain: Fundamentals*

A SOC manager observes that one /24 server VLAN has produced zero Cisco Secure Network Analytics alarms in 90 days while every other equivalent VLAN averages 40-60 alarms per month. Before claiming the silent VLAN as 'low risk' in the next IR plan revision, what should the manager conclude from this metric pattern?

- **A.** The alarm engine is functioning correctly and the segment can be downgraded to quarterly review in the IR plan
- **B.** The VLAN should be removed from monitoring scope to reduce SOC noise, since it generates no actionable signal
- **C.** The host-group policy should be deleted because zero alarms means the policy thresholds are correctly tuned
- **D.** The absence of alarms more likely indicates a telemetry coverage gap that should be validated before drawing risk conclusions

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Downgrading review cadence based on a likely coverage gap propagates the error into the incident response plan. Reference: <https://csrc.nist.gov/publications/detail/sp/800-137/final>
- **B.** Removing an unverified-silent segment from scope institutionalizes the blind spot rather than resolving it. Reference: <https://csrc.nist.gov/pubs/sp/800/61/r2/final>
- **C.** Deleting the host group eliminates the very construct needed to confirm whether telemetry is reaching Secure Network Analytics.
- **D.** A statistically anomalous absence of alarms in an otherwise comparable segment typically signals that NetFlow exporters, host-group membership, or sensor placement is missing for that VLAN, and the gap must be confirmed before any retrospective metric is trusted. Reference: <https://www.cisco.com/c/en/us/products/collateral/security/stealthwatch/at-a-glance-c45-742275.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B350-201%20a53da87c%5D%20A%20SOC%20manager%20observes%20that%20one%20%2F24%20server%20VLAN%20has%20produced&exam=350-201&question=a53da87c>)

</details>

## <a id="q-36cf34e3"></a>Question 10 · ID 36cf34e3

*Domain: Fundamentals*

A SOC director reviews Cisco XDR Control Center metrics and notes that mean MTTR is 8 hours while median MTTR is 1.5 hours for the same reporting period. Which interpretation best explains the gap and indicates the appropriate next step?

- **A.** A small number of complex, long-running incidents are skewing the mean upward; the team should report both statistics and investigate the outlier incidents for systemic delays
- **B.** Mean and median always match for properly recorded incidents; the divergence shows that XDR clock synchronization with integrated sources has failed
- **C.** The median is incorrect because XDR derives MTTR exclusively from the mean; the divergence indicates a dashboard data-integrity issue that should be opened with TAC
- **D.** Because mean exceeds median, most incidents are missing SLA; the team should focus first on closing the median-time incidents to bring the mean down

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** A large mean-vs-median gap indicates a right-skewed distribution driven by a few outliers. Investigating those outliers (rather than the typical case) is where process improvement will yield the greatest reduction in MTTR. Reference: <https://www.cisco.com/c/en/us/products/security/xdr/index.html>
- **B.** Mean and median match only for symmetric distributions; SOC response times are typically right-skewed, so divergence is expected and not a clock-sync indicator. Reference: <https://www.cisco.com/c/en/us/products/security/xdr/index.html>
- **C.** XDR computes both statistics independently from the same incident records; a divergence between mean and median is a normal property of skewed distributions, not a defect.
- **D.** When mean exceeds median, more than half of incidents are below the mean; the way to reduce the mean is to address the long-tail outliers, not the typical incidents. Reference: <https://www.cisco.com/site/us/en/products/security/xdr/index.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B350-201%2036cf34e3%5D%20A%20SOC%20director%20reviews%20Cisco%20XDR%20Control%20Center%20metrics%20and%20&exam=350-201&question=36cf34e3>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Cisco. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← Cisco exams](../README.md) · [All exams](../../README.md)
