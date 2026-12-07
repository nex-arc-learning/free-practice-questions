[← Cisco exams](../README.md) · [All exams](../../README.md)

# Cisco 350-701: SCOR – Security Core — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [10 more free questions and the full practice exam](<https://nex-arc-learning.com/cisco/350-701>)

## <a id="q-504a4c06"></a>Question 1 · ID 504a4c06

*Domain: Security Concepts*

A breach review concludes that after defeating the perimeter, the attacker reached the management interfaces of access switches and attempted to disable logging and alter policies, which would have blinded responders during lateral movement. Using the Cisco SAFE secure-domains model, the architects want a compensating layer that protects administrative access through out-of-band paths and role-based control, and that centralizes tamper-resistant policy and event collection so security controls cannot be silently disabled. Which SAFE secure domain and capability best addresses this gap?

- **A.** The Secure Services domain, terminating remote-access VPN sessions with Cisco Secure Client
- **B.** The Management domain, hardening out-of-band administrative access and centralizing policy in Cisco FMC
- **C.** The Threat Defense domain, correlating NetFlow telemetry in Cisco Secure Network Analytics
- **D.** The Segmentation domain, enforcing dynamic VLAN assignment through Cisco ISE authorization

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** The Secure Services domain provides cryptographic and connectivity services; terminating VPN sessions does not safeguard administrative access to switches or protect centralized logging. Reference: <https://www.cisco.com/c/en/us/solutions/collateral/enterprise/design-zone-security/safe-overview-guide.html>
- **B.** The Management secure domain governs how infrastructure and security controls are administered, monitored, and logged; hardening administrative access, using out-of-band paths, and centralizing tamper-resistant policy and event collection prevents an intruder from disabling controls or erasing evidence. Reference: <https://www.cisco.com/c/en/us/solutions/collateral/enterprise/design-zone-security/safe-overview-guide.html>
- **C.** Threat Defense detects malicious behavior such as lateral movement, but it does not define how administrative access to devices is hardened or how policy and logs are protected from tampering. That is the Management domain. Reference: <https://www.cisco.com/c/en/us/solutions/collateral/enterprise/design-zone-security/safe-overview-guide.html>
- **D.** Segmentation establishes traffic boundaries; while valuable, it does not protect the management plane or centralize tamper-resistant logging that keeps controls from being silently disabled. Reference: <https://www.cisco.com/c/en/us/solutions/collateral/enterprise/design-zone-security/safe-secure-dc-architecture-guide.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B350-701%20504a4c06%5D%20A%20breach%20review%20concludes%20that%20after%20defeating%20the%20perimeter&exam=350-701&question=504a4c06>)

</details>

## <a id="q-ad4a921f"></a>Question 2 · ID ad4a921f

*Domain: Endpoint Protection and Detection*

In a Cisco Secure Endpoint deployment, an administrator needs to apply different policies (different exclusions, engines, and operating modes) to servers and to user workstations using a single connector installer package. What is the recommended way to achieve this segmentation in the Secure Endpoint console?

- **A.** Edit the local connector configuration file on each endpoint after installation
- **B.** Assign the connectors to separate groups, each bound to its own policy
- **C.** Generate a separate connector installer per policy and deploy each to the matching endpoints
- **D.** Use Simple Custom Detection lists to differentiate server and workstation behavior

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** The Secure Endpoint connector is cloud-managed; policy is delivered from the console at heartbeat. Hand-editing local configuration files is unsupported and any changes would be overwritten on the next policy sync.
- **B.** Secure Endpoint uses groups to bind connectors to policies. By creating a server group and a workstation group, each referencing its own policy, the same downloaded installer correctly inherits per-group settings without producing additional install packages. Reference: <https://www.cisco.com/c/en/us/support/security/fireamp-endpoints/series.html>
- **C.** While an installer can be tied to a group, the supported way to differentiate ongoing settings is via group/policy assignment in the console. Maintaining multiple installers solely to apply different policies is unnecessary and operationally fragile. Reference: <https://www.cisco.com/c/en/us/td/docs/security/secure-endpoint/user_guide/Cisco-Secure-Endpoint-User-Guide/m-deployment.html>
- **D.** Simple Custom Detection lists block specific SHA-256 hashes. They cannot vary engines, exclusions, or operating modes between endpoint types, which is the function of policies and groups. Reference: <https://www.cisco.com/c/en/us/td/docs/security/secure-endpoint/user_guide/Cisco-Secure-Endpoint-User-Guide/m-outbreak-control.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B350-701%20ad4a921f%5D%20In%20a%20Cisco%20Secure%20Endpoint%20deployment%2C%20an%20administrator%20need&exam=350-701&question=ad4a921f>)

</details>

## <a id="q-311c78cc"></a>Question 3 · ID 311c78cc

*Domain: Secure Service Edge*

A security engineer is configuring a remote access VPN connection profile on Cisco Secure Firewall FTD through FMC so that Cisco Secure Client users authenticate against the corporate identity provider using single sign-on and receive a SAML assertion before the tunnel is established. Which authentication method must be selected for the connection profile?

- **A.** RADIUS authentication with a Cisco ISE policy set returning SAML attributes
- **B.** LDAP authentication with the IdP added as a secondary authentication server
- **C.** Client certificate authentication with the IdP CA installed as a trustpoint
- **D.** SAML 2.0 with an external IdP configured as a Single Sign-On Server object in FMC

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** RADIUS cannot transport a SAML assertion; ISE may proxy identity but it does not deliver SAML SSO to the Secure Client endpoint. The connection profile must explicitly use SAML as the authentication method. Reference: <https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/management-center/device-config/740/management-center-device-config-74/vpn-remote-access.html>
- **B.** LDAP queries a directory for credentials; it does not perform browser-based SAML SSO and cannot consume SAML assertions issued by an IdP. Reference: <https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/management-center/device-config/740/management-center-device-config-74/vpn-remote-access.html>
- **C.** Certificate authentication relies on a client X.509 certificate and CA trustpoint; it is unrelated to SAML SSO and does not produce or validate SAML assertions. Reference: <https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/management-center/device-config/740/management-center-device-config-74/vpn-remote-access.html>
- **D.** FMC supports SAML 2.0 as a primary authentication method on FTD remote access VPN connection profiles. The administrator creates a Single Sign-On Server object that references the IdP metadata and selects it as the authentication server, which causes Cisco Secure Client to launch an embedded browser to complete the SAML flow before the VPN tunnel is built. Reference: <https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/management-center/device-config/740/management-center-device-config-74/vpn-remote-access.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B350-701%20311c78cc%5D%20A%20security%20engineer%20is%20configuring%20a%20remote%20access%20VPN%20conne&exam=350-701&question=311c78cc>)

</details>

## <a id="q-4e86e965"></a>Question 4 · ID 4e86e965

*Domain: Security Concepts*

Which Cisco Secure Web Appliance feature assigns a numeric score to a web server based on characteristics such as domain age, URL structure, and historical behavior so that the proxy can block links to newly registered credential-harvesting sites even before they are assigned a URL category?

- **A.** SOCKS proxy services
- **B.** Web Reputation Filters
- **C.** External DLP policy
- **D.** Application Visibility and Control

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** SOCKS proxy services forward generic TCP traffic through the WSA for non-HTTP protocols and do not provide reputation scoring, URL categorization, or phishing protection. Reference: <https://www.cisco.com/c/en/us/support/security/web-security-appliance/series.html>
- **B.** Web Reputation Filters analyze dozens of web server behavior and content attributes to compute a reputation score ranging from -10 to +10. Because the score is behavior-based rather than category-based, WSA can block suspicious phishing and credential-harvesting domains that have not yet been classified, which is essential for defending against rapidly spun-up social engineering sites. Reference: <https://www.cisco.com/c/en/us/td/docs/security/wsa/wsa-15-0/user-guide/wsa-userguide-15-0.html>
- **C.** External DLP policies govern outbound data transfers to prevent sensitive information from leaving the organization via HTTP/HTTPS uploads. They do not score inbound web servers or block credential-harvesting landing pages. Reference: <https://www.cisco.com/c/en/us/td/docs/security/wsa/wsa-15-0/user-guide/wsa-userguide-15-0.html>
- **D.** AVC identifies and controls web applications such as social media, file sharing, and webmail traffic. It does not produce a reputation score for arbitrary web servers and is not the primary mechanism for blocking newly observed phishing domains. Reference: <https://www.cisco.com/c/en/us/products/security/web-security-appliance/index.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B350-701%204e86e965%5D%20Which%20Cisco%20Secure%20Web%20Appliance%20feature%20assigns%20a%20numeric%20s&exam=350-701&question=4e86e965>)

</details>

## <a id="q-549efbbc"></a>Question 5 · ID 549efbbc

*Domain: Cloud Security*

An organization wants Cisco Secure Cloud Analytics to provide unified visibility across AWS workloads and an on-premises data center. Which combination of telemetry sources matches the documented multi-cloud and hybrid deployment model for the service?

- **A.** SPAN sessions from on-premises switches mirrored over the Internet directly into the Secure Cloud Analytics SaaS portal
- **B.** AWS Config snapshots replicated to an on-premises Cisco Secure Firewall Management Center for correlation
- **C.** Syslog messages from AWS EC2 instances combined with SNMP polling of on-premises devices
- **D.** VPC Flow Logs and CloudTrail from AWS plus NetFlow exported from on-premises routers and switches

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** SPAN/mirrored packets are not sent across the Internet to the SaaS portal; on-premises visibility is achieved by exporting NetFlow (or via a sensor) rather than by raw packet mirroring to the cloud. Reference: <https://aws.amazon.com/marketplace/pp/prodview-tpu4gfok2fcig>
- **B.** FMC does not act as the correlation engine for Secure Cloud Analytics, and AWS Config snapshots alone do not provide the network behavior telemetry the service requires for hybrid visibility. Reference: <https://aws.amazon.com/blogs/apn/cloud-posture-and-threat-analytics-with-cisco-secure-cloud-analytics/>
- **C.** Secure Cloud Analytics is a flow- and API-telemetry analytics service; it does not rely on SNMP polling or generic syslog from EC2 instances as its primary monitoring inputs for hybrid visibility. Reference: <https://aws.amazon.com/marketplace/pp/prodview-vbrikavb4qdi4>
- **D.** Secure Cloud Analytics ingests AWS-native telemetry such as VPC Flow Logs and CloudTrail for cloud visibility and consumes NetFlow from on-premises routers, switches, and firewalls to extend monitoring across hybrid environments under one dashboard. Reference: <https://aws.amazon.com/marketplace/pp/prodview-tpu4gfok2fcig>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B350-701%20549efbbc%5D%20An%20organization%20wants%20Cisco%20Secure%20Cloud%20Analytics%20to%20provid&exam=350-701&question=549efbbc>)

</details>

## <a id="q-bd96e3a4"></a>Question 6 · ID bd96e3a4

*Domain: Network Security*

An engineer is about to remediate two CIS findings on an FMC-managed FTD: disabling weak SSH ciphers and tightening which hosts may open SSH sessions to the appliance. The engineer fears the changes could sever the FMC's ability to manage the device. Which statement correctly informs the remediation plan?

- **A.** FMC pushes every policy deployment to the FTD inside the device SSH session, so disabling weak ciphers will sever management; the engineer must first stage the change, schedule a maintenance window, and be prepared to re-register the device to the FMC after connectivity is lost
- **B.** Disabling weak SSH ciphers blocks only console access, while FMC connectivity always rides the data interfaces and is unaffected by any management change
- **C.** SSH and the FMC management channel share the same TCP port, so changing the cipher list forces a re-registration of the FTD
- **D.** FMC manages the FTD over the secure sftunnel on the management interface, which is independent of the SSH service, so tightening SSH ciphers does not disrupt FMC control; only an over-restrictive management-access list that omits the FMC would risk lockout

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Policy deployment does not ride the SSH session; it uses the sftunnel, so disabling weak SSH ciphers does not break management and no re-registration is needed. Reference: <https://www.cisco.com/c/en/us/support/docs/security/firepower-ngfw/215540-configure-verify-and-troubleshoot-firep.html>
- **B.** FMC connectivity uses the management interface sftunnel, not the data interfaces, and SSH governs network administrative sessions rather than the local console, so the premise is incorrect. Reference: <https://www.cisco.com/c/en/us/support/docs/security/firepower-ngfw/215540-configure-verify-and-troubleshoot-firep.html>
- **C.** The management tunnel and SSH use different services and ports; cipher changes to SSH do not affect the sftunnel and do not require re-registration. Reference: <https://www.cisco.com/c/en/us/support/docs/security/firepower-ngfw/215540-configure-verify-and-troubleshoot-firep.html>
- **D.** The FMC-to-FTD control channel runs over the encrypted sftunnel (TCP 8305) on the management interface, separate from the device SSH daemon. Therefore SSH cipher changes are safe, while a management-access list that fails to permit the FMC is the real lockout risk and must include it. Reference: <https://www.cisco.com/c/en/us/support/docs/security/firepower-ngfw/215540-configure-verify-and-troubleshoot-firep.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B350-701%20bd96e3a4%5D%20An%20engineer%20is%20about%20to%20remediate%20two%20CIS%20findings%20on%20an%20FMC&exam=350-701&question=bd96e3a4>)

</details>

## <a id="q-79336ecf"></a>Question 7 · ID 79336ecf

*Domain: Network Security*

A file traversing a Cisco Secure Firewall was permitted because the AMP cloud returned a disposition of Unknown. Hours later, Talos updates the disposition to Malware. Which Cisco Secure Malware Analytics capability generates an alert and identifies every host that received the file?

- **A.** Retrospective detection
- **B.** Spero analysis
- **C.** Dynamic analysis
- **D.** Local malware analysis

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Retrospective detection (also called retrospective analysis) leverages the AMP cloud's continuous reanalysis of file dispositions. When a previously seen file is later judged Malware, the system generates a retrospective event and uses File Trajectory to show every endpoint that received the file. Reference: <https://www.cisco.com/c/en/us/td/docs/security/firepower/70/configuration/guide/fpmc-config-guide-v70/file_policies_and_advanced_malware_protection.html>
- **B.** Spero analysis examines the structural characteristics of Windows PE files at ingest to predict maliciousness; it does not retroactively re-evaluate files that were already permitted. Reference: <https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/management-center/device-config/740/management-center-device-config-74/file-policies.html>
- **C.** Dynamic analysis submits eligible files to the Secure Malware Analytics sandbox for behavioral detonation at the time of inspection; it produces a threat score but does not generate alerts for files that were processed earlier. Reference: <https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/management-center/device-config/740/management-center-device-config-74/file-policies.html>
- **D.** Local malware analysis uses the on-box ClamAV engine to inspect files inline without contacting the cloud; it cannot revise dispositions or alert on files that have already been forwarded. Reference: <https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/management-center/device-config/740/management-center-device-config-74/file-policies.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B350-701%2079336ecf%5D%20A%20file%20traversing%20a%20Cisco%20Secure%20Firewall%20was%20permitted%20beca&exam=350-701&question=79336ecf>)

</details>

## <a id="q-ae6f1409"></a>Question 8 · ID ae6f1409

*Domain: Network Access, Visibility, and Enforcement*

Contractors on the shared SSID initially match a posture-unknown rule that redirects them to a remediation portal. Once the Cisco Secure Client posture module reports the endpoint as compliant, the design requires that full least-privilege access be applied to the same live session without forcing the user to disconnect and reauthenticate. Which Cisco ISE mechanism applies the updated authorization to the active session?

- **A.** An ISE-initiated Change of Authorization
- **B.** An SNMP set request from ISE to the access switch
- **C.** A scheduled session timeout that drops the endpoint off the port, releases its DHCP lease, and completes a brand-new authentication cycle before the compliant authorization profile can finally be downloaded and applied to the reconnecting device
- **D.** A fresh 802.1X reauthentication started by the supplicant

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** After a posture status change, ISE uses Change of Authorization (RFC 5176) to instruct the network access device to reauthorize the existing session and download the new compliant authorization result, all without tearing down the connection. This is exactly how converged posture flows transition an endpoint from quarantine to full access. Reference: <https://www.cisco.com/c/en/us/td/docs/security/ise/3-3/admin_guide/b_ise_admin_3_3/b_ISE_admin_33_compliance.html>
- **B.** ISE does not push session reauthorization through SNMP sets; CoA over RADIUS is the standard mechanism for dynamically modifying an active authenticated session. Reference: <https://datatracker.ietf.org/doc/html/rfc5176>
- **C.** Forcing a session timeout and full reconnect would interrupt the user and is unnecessary; ISE reauthorizes the existing session in place via CoA rather than waiting for a disruptive timeout-and-reconnect sequence. Reference: <https://www.cisco.com/c/en/us/td/docs/security/ise/3-3/admin_guide/b_ise_admin_3_3/b_ISE_admin_33_compliance.html>
- **D.** Posture remediation does not depend on the supplicant spontaneously restarting EAP; relying on the client to reauthenticate would not reliably apply the server-side policy change and is not how ISE drives posture transitions. Reference: <https://datatracker.ietf.org/doc/html/rfc5176>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B350-701%20ae6f1409%5D%20Contractors%20on%20the%20shared%20SSID%20initially%20match%20a%20posture-unk&exam=350-701&question=ae6f1409>)

</details>

## <a id="q-7992fc45"></a>Question 9 · ID 7992fc45

*Domain: Network Access, Visibility, and Enforcement*

After integrating Cisco Secure Endpoint with ISE over pxGrid, an engineer creates an ANC policy named QUARANTINE. When the policy is applied to a compromised host, the endpoint must receive a restrictive SGT and dACL instead of its normal access during the CoA reauthentication. Which authorization policy design makes ISE return the containment result?

- **A.** A posture requirement that places non-compliant endpoints into a remediation VLAN until antivirus definitions are updated
- **B.** A rule that matches the endpoint's MAC address in a static endpoint identity group and assigns a permit-any downloadable ACL
- **C.** A high-priority authorization rule that matches the condition Session:ANCPolicy EQUALS QUARANTINE and returns the restrictive SGT and dACL
- **D.** A device administration TACACS+ command authorization set bound to the network access device that filters the endpoint's privileged commands and applies a restrictive shell profile during the CoA exchange

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** A posture remediation requirement addresses compliance failures, not pxGrid-driven ANC quarantine, and would not be evaluated based on the ANC policy condition. Reference: <https://www.cisco.com/c/en/us/td/docs/security/ise/3-3/admin_guide/b_ise_admin_3_3/b_ISE_admin_33_compliance.html>
- **B.** Matching a static MAC identity group with a permit-any dACL would grant access, not contain the host, and would not key off the dynamic ANC quarantine state. Reference: <https://www.cisco.com/c/en/us/td/docs/security/ise/3-3/admin_guide/b_ise_admin_3_3/b_ISE_admin_33_segmentation.html>
- **C.** The ANC policy name becomes a session attribute, so an authorization rule referencing Session:ANCPolicy EQUALS QUARANTINE, placed above the normal-access rules, returns the restrictive SGT and dACL when the CoA reauthentication occurs.
- **D.** TACACS+ command authorization governs administrator CLI sessions on devices, not endpoint network-access authorization; it has no role in quarantining a connected host's data traffic. Reference: <https://www.cisco.com/c/en/us/td/docs/security/ise/3-3/admin_guide/b_ise_admin_3_3/b_ISE_admin_33_device_admin.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B350-701%207992fc45%5D%20After%20integrating%20Cisco%20Secure%20Endpoint%20with%20ISE%20over%20pxGrid&exam=350-701&question=7992fc45>)

</details>

## <a id="q-afb197eb"></a>Question 10 · ID afb197eb

*Domain: Cloud Security*

In Cisco Secure Workload, which construct uses user- or orchestrator-supplied annotations (for example, env=prod and app=payments) to dynamically group workloads so that segmentation policies remain accurate as instances are added or removed?

- **A.** Inventory filters
- **B.** Workspaces
- **C.** Clusters
- **D.** Agent configuration profiles

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Inventory filters are query expressions written against workload annotations and attributes (such as env=prod and app=payments). They evaluate continuously, so newly registered workloads matching the query automatically inherit any policy that references that filter, which is essential in elastic cloud environments. Reference: <https://www.cisco.com/c/en/us/td/docs/security/workload_security/secure_workload/user-guide/3_9/cisco-secure-workload-user-guide-on-premises-v39/inventory.html>
- **B.** A workspace is the container in which ADM runs and where policies for a scope are authored, analyzed, and enforced. It is not itself the dynamic-grouping mechanism that matches workloads by annotation. Reference: <https://csrc.nist.gov/pubs/sp/800/190/final>
- **C.** In Secure Workload, a cluster is a machine-learning grouping produced by ADM during policy discovery; it is not the construct used to dynamically target policies based on user annotations. Reference: <https://www.cisco.com/c/en/us/support/security/tetration/series.html>
- **D.** Agent configuration profiles control how the agent behaves on a host (telemetry, enforcement, forensics settings). They are not used to dynamically group workloads as policy producers or consumers.

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B350-701%20afb197eb%5D%20In%20Cisco%20Secure%20Workload%2C%20which%20construct%20uses%20user-%20or%20orch&exam=350-701&question=afb197eb>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Cisco. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← Cisco exams](../README.md) · [All exams](../../README.md)
