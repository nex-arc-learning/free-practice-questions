[← Cisco exams](../README.md) · [All exams](../../README.md)

# Cisco 300-710: SNCF – Firepower — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [10 more free questions and the full practice exam](<https://nex-arc-learning.com/cisco/300-710>)

## <a id="q-646a4a3f"></a>Question 1 · ID 646a4a3f

*Domain: Deployment*

An enterprise must inspect east-west traffic among dozens of application subnets spread across multiple spoke VPCs in AWS. The solution must integrate with the cloud's native load distribution, scale the FTDv fleet elastically, and avoid editing return route tables on every subnet. Which deployment pattern best satisfies these cloud routing constraints?

- **A.** A dedicated FTDv deployed in transparent firewall mode inside every spoke VPC, bridging each pair of application subnets at Layer 2 and relying on spanning tree to maintain redundant inspection paths
- **B.** A centralized security VPC hosting an auto-scaled FTDv fleet behind a Gateway Load Balancer, with Gateway Load Balancer endpoints steering spoke traffic for inspection
- **C.** A single FTDv per subnet in routed mode with static return routes added manually to each subnet route table
- **D.** Host-based agents on each workload forwarding mirrored traffic to a passive FTDv for analysis

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Transparent Layer 2 bridging and spanning tree are on-premises constructs that the cloud SDN fabric does not support; FTDv in public cloud uses routed mode, so this pattern is invalid. Reference: <https://www.cisco.com/c/en/us/td/docs/security/firepower/quick_start/aws/ftdv-aws-gsg/ftdv-aws-deploy.html>
- **B.** A centralized security VPC with an auto-scaled FTDv fleet behind a GWLB, fronted by GWLB endpoints in each spoke, integrates native load distribution and uses flow tracking to keep return traffic symmetric, eliminating manual per-subnet route management. Reference: <https://www.cisco.com/c/en/us/td/docs/security/firepower/quick_start/aws/ftdv-aws-gsg/ftdv-aws-gwlb.html>
- **C.** Deploying one FTDv per subnet with manual static return routes violates the requirement to avoid editing return route tables and does not scale elastically across dozens of subnets. Reference: <https://docs.aws.amazon.com/elasticloadbalancing/latest/gateway/introduction.html>
- **D.** Host-based mirroring to a passive FTDv provides detection only, not inline enforcement, and does not integrate with the cloud's native load distribution for scalable east-west inspection. Reference: <https://docs.aws.amazon.com/elasticloadbalancing/latest/gateway/getting-started.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-710%20646a4a3f%5D%20An%20enterprise%20must%20inspect%20east-west%20traffic%20among%20dozens%20of&exam=300-710&question=646a4a3f>)

</details>

## <a id="q-fa8cb83e"></a>Question 2 · ID fa8cb83e

*Domain: Deployment*

A network engineer deploys a Cisco FTD device with two interfaces configured in an inline set with Tap Mode enabled. A user reports that a known malicious file traversed the device and was not blocked, even though the intrusion policy contains a rule set to drop the matching traffic. What explains this behavior?

- **A.** Strict TCP Enforcement was disabled, allowing the malicious flow to bypass inspection
- **B.** In Tap Mode the device inspects a copy of the traffic and cannot drop or modify the original packets
- **C.** The intrusion policy must be applied directly to the inline set rather than the access control policy
- **D.** Hardware bypass automatically engaged because Snort was overloaded

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Strict TCP Enforcement controls how out-of-state TCP packets are handled. Disabling it does not cause file or intrusion drops to be ignored.
- **B.** When an inline set is configured with Tap Mode, the FTD forwards original packets through the inline pair without modification and inspects only a copy. Drop actions in the intrusion policy generate would have dropped events but cannot affect the live traffic. Reference: <https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/management-center/device-config/740/management-center-device-config-74/interfaces-settings-inline-sets.html>
- **C.** Intrusion policies are always invoked from access control rules and are not assigned directly to inline sets. The lack of enforcement in this scenario is unrelated to where the policy is applied. Reference: <https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/management-center/device-config/740/management-center-device-config-74/access-control-policies.html> Reference: <https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/management-center/device-config/740/management-center-device-config-74/interfaces-settings-inline-sets.html>
- **D.** Hardware bypass only engages on supported FTD platforms when the device is powered down or fails, not because of Snort load. The reported behavior matches Tap Mode operation, not bypass.

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-710%20fa8cb83e%5D%20A%20network%20engineer%20deploys%20a%20Cisco%20FTD%20device%20with%20two%20inter&exam=300-710&question=fa8cb83e>)

</details>

## <a id="q-739dc3c5"></a>Question 3 · ID 739dc3c5

*Domain: Deployment*

A colleague proposes scaling out by deploying several standalone Firepower 9300 devices and using ECMP on the adjacent routers to spread traffic across them instead of building a cluster. The stated requirement is a single logical firewall that load-shares connections and shares connection state so any device can fail without dropping established flows. Why does the ECMP-only approach fail to meet this requirement?

- **A.** ECMP cannot be configured on FTD devices at all, so the adjacent routers would have no way to balance traffic among the firewalls
- **B.** ECMP forces all traffic through one primary firewall at a time, providing redundancy but no aggregate throughput increase
- **C.** ECMP distributes packets across independent firewalls that do not share connection state, so a device failure or an asymmetric path causes the flows that device was handling to be dropped
- **D.** ECMP produces a single logical firewall identical to a cluster but additionally requires the routers to run a first-hop redundancy protocol and synchronize their routing tables so that connection state is replicated between the firewalls on each routing update

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** FTD and adjacent routers do support ECMP for load distribution; the reason the design falls short is the lack of shared state and a single logical device, not an inability to configure ECMP. Reference: <https://www.cisco.com/c/en/us/td/docs/security/firepower/640/configuration/guide/fpmc-config-guide-v64/clustering_for_the_firepower_threat_defense.html>
- **B.** ECMP actively spreads traffic across multiple equal-cost next hops rather than pinning it to one device; its shortcoming here is the absence of state sharing, not a lack of load distribution. Reference: <https://www.cisco.com/c/en/us/td/docs/security/firepower/640/configuration/guide/fpmc-config-guide-v64/clustering_for_the_firepower_threat_defense.html>
- **C.** ECMP only spreads routed traffic across separate, unsynchronized firewalls; without shared flow state and a single logical device, a member failure or asymmetric forwarding breaks existing connections, which is exactly what clustering is designed to prevent. Reference: <https://www.cisco.com/c/en/us/td/docs/security/firepower/640/configuration/guide/fpmc-config-guide-v64/clustering_for_the_firepower_threat_defense.html>
- **D.** ECMP does not create one logical firewall, and routers cannot replicate firewall connection state through routing updates or FHRP; state sharing is a clustering function, not a routing-protocol behavior. Reference: <https://www.cisco.com/c/en/us/td/docs/security/firepower/640/configuration/guide/fpmc-config-guide-v64/clustering_for_the_firepower_threat_defense.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-710%20739dc3c5%5D%20A%20colleague%20proposes%20scaling%20out%20by%20deploying%20several%20standa&exam=300-710&question=739dc3c5>)

</details>

## <a id="q-912ea36f"></a>Question 4 · ID 912ea36f

*Domain: Configuration*

An engineer configured a Decrypt - Resign rule in the SSL policy of Cisco Secure Firewall Management Center, but internal users now receive browser certificate warnings when visiting HTTPS sites. What must be done to eliminate these warnings?

- **A.** Add the destination server certificates as Trusted CA objects in FMC
- **B.** Distribute the internal CA certificate used by the SSL rule to client trust stores
- **C.** Change the SSL rule action to Decrypt - Known Key for the affected sites
- **D.** Enable the Replace Key Only option on the Decrypt - Resign rule

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Trusted CA objects govern how the FTD validates upstream server certificates. They have no effect on the certificate that the FTD presents to clients during resign. Reference: <https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/management-center/device-config/740/management-center-device-config-74/reusable-objects.html>
- **B.** With Decrypt - Resign the FTD generates a new server certificate signed by the configured internal CA. Browsers display warnings unless that internal CA certificate is installed as a trusted root in each client's certificate store, typically via Group Policy or MDM. Reference: <https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/management-center/device-config/740/management-center-device-config-74/encrypted-traffic-ssl-rules.html>
- **C.** Decrypt - Known Key requires possession of each destination server's private key, which is impossible for arbitrary external HTTPS sites. It does not address client trust of resigned certificates. Reference: <https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/management-center/device-config/740/management-center-device-config-74/encrypted-traffic-ssl-rules.html>
- **D.** There is no 'Replace Key Only' option for resign rules. The rule offers a checkbox to replace the key only if the certificate is self-signed, which does not address trust warnings on CA-signed certificates.

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-710%20912ea36f%5D%20An%20engineer%20configured%20a%20Decrypt%20-%20Resign%20rule%20in%20the%20SSL%20po&exam=300-710&question=912ea36f>)

</details>

## <a id="q-80ffca74"></a>Question 5 · ID 80ffca74

*Domain: Management and Troubleshooting*

An analyst is reviewing the FMC Connection Events table and notices that a large percentage of allowed connections are matching the Access Control Policy default action rather than any explicit rule. Which conclusion best describes this finding from a policy gap perspective?

- **A.** The Security Intelligence feed is failing to populate, forcing all traffic through the default action
- **B.** The connection events are being misclassified because the default action does not appear in connection logs
- **C.** The default action is functioning correctly because all unmatched traffic must hit it, so no policy change is required
- **D.** Explicit rules are missing or misordered, allowing traffic to fall through to the default action without classification or deep inspection

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Security Intelligence operates before the rule set evaluation and only blocks or monitors specific known-bad indicators. An SI feed failure does not push traffic to the ACP default action; it would simply reduce SI hits in the events table.
- **B.** The default action does appear in connection events when logging is enabled on it, and the AccessControlRuleName field is populated with 'Default Action'. The events are accurate, not misclassified.
- **C.** While unmatched traffic does hit the default action by design, a high percentage of business traffic falling through indicates rules are not adequately scoped. This is a classic policy gap, not normal behavior, and should drive rule tuning. Reference: <https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/management-center/device-config/740/management-center-device-config-74/access-policies.html> Reference: <https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/management-center/device-config/740/management-center-device-config-74/access-control-security-intelligence.html>
- **D.** When traffic consistently matches the default action, it indicates the rule set does not classify or inspect that traffic explicitly. The default action typically performs limited inspection (often Network Discovery only) compared to an Allow rule with associated intrusion or file policies, exposing a visibility and policy gap that should be closed by adding targeted rules. Reference: <https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/management-center/device-config/740/management-center-device-config-74/access-policies.html> Reference: <https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/management-center/admin/740/management-center-admin-74/events-conn.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-710%2080ffca74%5D%20An%20analyst%20is%20reviewing%20the%20FMC%20Connection%20Events%20table%20and%20&exam=300-710&question=80ffca74>)

</details>

## <a id="q-24e7482f"></a>Question 6 · ID 24e7482f

*Domain: Management and Troubleshooting*

An incident responder must investigate an alert by viewing the related connection, intrusion, file, and Security Intelligence events for a single host on a single timeline in the Secure Firewall Management Center. Which FMC feature presents these different event types together in one chronological view?

- **A.** Custom Dashboard with event widgets
- **B.** Context Explorer
- **C.** Unified Event Viewer
- **D.** Correlation Events page

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Dashboard widgets show summarized counts and top-N data per event type but do not provide a single chronological event list that combines connection, intrusion, file, and malware records for pivoting. Reference: <https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/management-center/admin/740/management-center-admin-74/dashboards.html>
- **B.** Context Explorer presents interactive graphical summaries of host, application, threat, and URL data over a selected interval, but it does not list individual events of multiple types in a single table for drill-down investigation.
- **C.** The Unified Event Viewer (Analysis &gt; Unified Events) consolidates connection, intrusion, file, malware, and Security Intelligence events into a single, time-ordered table so an analyst can pivot between event types without opening separate workflows. It is the intended starting point for incident investigation in modern FMC versions. Reference: <https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/management-center/admin/740/management-center-admin-74/events-analysis-event-viewer.html>
- **D.** The Correlation Events page only shows events generated by triggered correlation rules; it does not aggregate raw connection, intrusion, file, and malware events for a host on a single timeline. Reference: <https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/management-center/admin/740/management-center-admin-74/correlation-policies.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-710%2024e7482f%5D%20An%20incident%20responder%20must%20investigate%20an%20alert%20by%20viewing%20t&exam=300-710&question=24e7482f>)

</details>

## <a id="q-7073e45d"></a>Question 7 · ID 7073e45d

*Domain: Configuration*

After configuring an LDAP external authentication object on FMC and selecting it as the authentication method for the web interface, an engineer finds that LDAP users still cannot log in to the FMC Linux shell over SSH. What additional configuration is required to enable shell access for LDAP-authenticated users?

- **A.** Enable LDAP referral chasing in the authentication object's Advanced tab and redeploy the configuration
- **B.** Map the LDAP users to the Administrator role through Group Controlled Access Roles configuration
- **C.** Configure a Shell Access Filter on the authentication object and enable it for CLI access in System Policy
- **D.** Add each LDAP user to the FMC local user database with the Linux shell access privilege manually enabled

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Referral chasing controls how LDAP refers queries between domain controllers and is unrelated to enabling shell access for authenticated users. Reference: <https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/management-center/admin/730/management-center-admin-73/system-users.html>
- **B.** Role mapping in Group Controlled Access Roles affects web GUI permissions; it does not by itself grant Linux shell access. A Shell Access Filter and System Policy enablement are still required. Reference: <https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/management-center/admin/730/management-center-admin-73/system-users.html>
- **C.** FMC requires a separate Shell Access Filter (or 'Same as Base Filter' option) on the LDAP authentication object to identify which LDAP users may log in to the Linux shell, and the object must be enabled for CLI/shell authentication in the System Configuration. Web access alone is insufficient. Reference: <https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/management-center/admin/730/management-center-admin-73/system-users.html>
- **D.** Manually creating local users defeats the purpose of external authentication; FMC supports external shell authentication directly when a Shell Access Filter is set. Local accounts are not required for each LDAP user. Reference: <https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/management-center/admin/730/management-center-admin-73/system-users.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-710%207073e45d%5D%20After%20configuring%20an%20LDAP%20external%20authentication%20object%20on%20&exam=300-710&question=7073e45d>)

</details>

## <a id="q-6d6eedce"></a>Question 8 · ID 6d6eedce

*Domain: Configuration*

Having automatically blocked Talos-curated malicious IP addresses with the Cisco-provided Network Security Intelligence feed, an engineer now must also block connections to domain names that Cisco identifies as malicious, again using a single auto-updating Cisco-curated source rather than a hand-maintained list. Which FMC configuration enforces Cisco-curated malicious domain reputation that updates automatically?

- **A.** Add the malicious domains to a static URL object referenced by an access control rule
- **B.** Reference the Cisco-provided Network Security Intelligence feed on the Networks Block list of the access control policy
- **C.** Reference the Cisco-provided DNS Security Intelligence feed within a DNS policy
- **D.** Build a custom network object group of the resolved IP addresses for each malicious domain and schedule an administrator to refresh those mappings whenever the domains change hosting

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** A static URL object must be maintained by hand and is not a Cisco-curated auto-updating domain reputation source. Reference: <https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/management-center/device-config/740/management-center-device-config-74/objects-object-mgmt.html>
- **B.** The Network feed blocks by IP reputation, not by domain name, so it cannot enforce malicious domain reputation. Reference: <https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/management-center/device-config/740/management-center-device-config-74/access-security-intelligence.html>
- **C.** Cisco-curated malicious domain reputation is delivered by the DNS Security Intelligence feed, which is enforced through a DNS policy and updates automatically on its configured schedule. Reference: <https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/management-center/device-config/710/management-center-device-config-71/access-dns.html>
- **D.** Resolving domains to IPs and manually refreshing the mappings is fragile and not auto-updating; the DNS feed evaluates the domains themselves automatically.

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-710%206d6eedce%5D%20Having%20automatically%20blocked%20Talos-curated%20malicious%20IP%20addr&exam=300-710&question=6d6eedce>)

</details>

## <a id="q-eaccacee"></a>Question 9 · ID eaccacee

*Domain: Integration*

While performing daily triage in the FMC console, analysts repeatedly encounter suspicious IP addresses and file hashes inside intrusion and malware events. Leadership wants analysts to collect, annotate, and retain these observables in one place so the same set can later be carried into a cross-product investigation spanning Secure Endpoint and other Cisco tools, without manually copying values between consoles. The SecureX ribbon is already enabled in FMC. Which SecureX ribbon feature should analysts use to capture and preserve these observables during triage?

- **A.** The pivot menu, which launches enrichment queries against configured modules
- **B.** Casebook, which stores and annotates observables for later reuse in investigations
- **C.** The orchestration workflow builder, which automatically ingests every observable seen in FMC events, enriches each one against all configured threat intelligence sources, and persists them into a shared incident repository for analysts to review later
- **D.** Tiles, which display aggregated operational metrics on the SecureX dashboard

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** The pivot menu initiates immediate enrichment or investigation actions on a single observable, but it does not persist and annotate a working set of observables the way casebook does.
- **B.** Casebook is the ribbon component that lets analysts save, group, and annotate observables (IPs, hashes, domains, URLs) collected while working in any integrated console, then reuse that set during a cross-product investigation. This directly meets the requirement to capture observables in FMC and carry them forward. Reference: <https://www.cisco.com/c/en/us/products/security/securex/index.html>
- **C.** Orchestration automates multi-step response playbooks; it is not the mechanism analysts use to manually collect and annotate observables during triage. It also does not automatically harvest every FMC observable as described. Reference: <https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/management-center/device-config/740/management-center-device-config-74/intrusion-tuning-rules.html>
- **D.** Tiles surface summary metrics and health data on the dashboard for at-a-glance triage; they do not store or annotate individual observables for reuse in an investigation. Reference: <https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/management-center/device-config/710/management-center-device-config-71/network-malware-protection.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-710%20eaccacee%5D%20While%20performing%20daily%20triage%20in%20the%20FMC%20console%2C%20analysts%20r&exam=300-710&question=eaccacee>)

</details>

## <a id="q-4a2c097e"></a>Question 10 · ID 4a2c097e

*Domain: Integration*

During a containment design review, the team agrees that when Rapid Threat Containment fires, Cisco Secure Firewall Management Center hands the quarantine to ISE over pxGrid using Adaptive Network Control. The engineer must document the actual signal that forces the offending host off its current level of access at the access switch or WLC. Which mechanism does ISE use to enforce the quarantine at the network access device once it receives the ANC request?

- **A.** FMC redeploys the access control policy to every managed FTD so the datapath drops the host's flows by source IP until the host is remediated and the rule is later removed by an administrator
- **B.** It instructs the FTD to terminate the host's existing connections in the conn table
- **C.** It sends a RADIUS Change of Authorization to the switch or WLC where the endpoint is authenticated
- **D.** It sends a TACACS+ re-authorization message to the access switch hosting the endpoint

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** This describes a Security Intelligence or access control block enforced on the FTD datapath, not RTC. RTC does not redeploy FTD policy; enforcement happens at the access layer through ISE, leaving the firewall configuration unchanged. Reference: <https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/management-center/device-config/740/management-center-device-config-74/access-security-intelligence.html>
- **B.** Clearing entries from the FTD conn table only drops current flows on the firewall datapath and does not change the endpoint's authorization at the switch. RTC enforcement is performed by ISE at the access device, not by FTD. Reference: <https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/management-center/device-config/740/management-center-device-config-74/access-troubleshooting.html>
- **C.** ANC quarantine changes the authorization state of an active session, and ISE enforces that change by issuing a RADIUS Change of Authorization (CoA) to the network access device, which reauthorizes the endpoint into a restricted profile. Reference: <https://www.cisco.com/c/en/us/td/docs/security/ise/3-3/admin_guide/b_ise_admin_3_3/b_ISE_admin_33_maintain_monitor.html>
- **D.** TACACS+ is used for device administration authorization, not for changing the network access state of an authenticated endpoint session. ISE uses RADIUS CoA, not TACACS+, to enforce ANC quarantine. Reference: <https://www.cisco.com/c/en/us/td/docs/security/ise/3-3/admin_guide/b_ise_admin_3_3/b_ISE_admin_33_maintain_monitor.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-710%204a2c097e%5D%20During%20a%20containment%20design%20review%2C%20the%20team%20agrees%20that%20whe&exam=300-710&question=4a2c097e>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Cisco. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← Cisco exams](../README.md) · [All exams](../../README.md)
