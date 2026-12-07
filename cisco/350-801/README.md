[← Cisco exams](../README.md) · [All exams](../../README.md)

# Cisco 350-801: CLCOR – Collaboration Core — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [10 more free questions and the full practice exam](<https://nex-arc-learning.com/cisco/350-801>)

## <a id="q-3de16f7b"></a>Question 1 · ID 3de16f7b

*Domain: Cloud and Hybrid Services*

In a Hybrid Calling for Webex Devices deployment, which protocol does the Webex Device Connector use to read provisioning data such as directory numbers and device records from Cisco Unified Communications Manager?

- **A.** LDAP queries against the CUCM embedded directory
- **B.** SIP SUBSCRIBE/NOTIFY to the CUCM SIP trunk
- **C.** AXL over HTTPS to the CUCM publisher
- **D.** SNMP polling using the CISCO-CCM-MIB

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** CUCM does not expose its end-user or device database via LDAP for third-party reads; LDAP integration is for synchronizing users into CUCM from an external corporate directory, not for reading CUCM provisioning.
- **B.** SIP SUBSCRIBE/NOTIFY is used in CUCM for presence and line-status events on phones and trunks. It is not the API used by Device Connector to read provisioning records from the CUCM database. Reference: <https://www.cisco.com/c/en/us/td/docs/voice_ip_comm/cucm/admin/14SU2/cucm_b_feature-configuration-guide-for-cisco14su2/cucm_mp_bb2a18b6_00_blf-presence-12-0.html>
- **C.** Webex Device Connector queries CUCM through the Administrative XML (AXL) SOAP API over HTTPS, typically on TCP 8443 to the publisher, to read the on-premises device, line, and user records that it associates with cloud-registered Webex devices. An AXL-enabled application user must exist in CUCM for this to succeed. Reference: <https://www.cisco.com/c/en/us/td/docs/voice_ip_comm/cloudCollaboration/wbxt/hybridservices/hybridcalldevices/wbxhs_m_deployment-guide-for-webex-devices-hybrid-call/wbxhs_m_deployment-guide-for-webex-devices-hybrid-call_chapter_01.html>
- **D.** The CISCO-CCM-MIB exposes performance and registration counters for monitoring but does not provide read access to directory number or device provisioning attributes used by Device Connector. Reference: <https://www.cisco.com/c/en/us/td/docs/voice_ip_comm/cucm/managed_services/11_5_1/cucm_b_cucm-imp-managed-services-1151/cucm_b_cucm-imp-managed-services-1151_chapter_0110.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B350-801%203de16f7b%5D%20In%20a%20Hybrid%20Calling%20for%20Webex%20Devices%20deployment%2C%20which%20prot&exam=350-801&question=3de16f7b>)

</details>

## <a id="q-d43b7832"></a>Question 2 · ID d43b7832

*Domain: On-Premises Call Control*

A Cisco Unified Communications Manager administrator must permanently prevent any user from dialing 1-900 premium numbers through the 9.1900XXXXXXX route pattern, and any attempt must return a reorder/fast-busy treatment to the caller without consuming a trunk or prompting for a Forced Authorization Code. Which configuration on the route pattern achieves this requirement?

- **A.** Configure the route pattern with 'Urgent Priority' enabled and an empty Gateway/Route List
- **B.** Set Route Option to 'Route this pattern' and check 'Require Forced Authorization Code'
- **C.** Set Route Option to 'Block this pattern' with release cause 'Unallocated Number'
- **D.** Remove the route pattern from every Calling Search Space and leave it in the &lt;None&gt; partition

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Urgent Priority forces immediate routing of the pattern by collapsing the interdigit timer; an empty Gateway/Route List would cause an unpredictable failure rather than the intended block treatment, and Urgent Priority is unrelated to toll fraud blocking.
- **B.** Requiring a FAC still permits the call to complete for any user who knows a valid authorization code, so 1-900 calls would not be permanently prevented. The requirement is to block the pattern outright, not gate it behind a code. Reference: <https://www.cisco.com/c/en/us/support/unified-communications/unified-communications-manager-callmanager/products-command-reference-list.html>
- **C.** On the Route Pattern Configuration page, selecting the Route Option 'Block this pattern' and choosing a release cause such as Unallocated Number causes Cisco UCM digit analysis to immediately reject calls that match the pattern. The PSTN trunk is never seized and the calling phone receives reorder tone with the specified Q.850 cause, which is the standard toll-fraud blocking technique for unwanted patterns. Reference: <https://www.cisco.com/c/en/us/support/unified-communications/unified-communications-manager-callmanager/products-installation-and-configuration-guides-list.html>
- **D.** Patterns placed in &lt;None&gt; are reachable by every device because &lt;None&gt; is implicitly present in every CSS. This would make the 1-900 pattern dialable from every phone rather than blocking it. Reference: <https://www.cisco.com/c/en/us/support/unified-communications/unified-communications-manager-callmanager/series.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B350-801%20d43b7832%5D%20A%20Cisco%20Unified%20Communications%20Manager%20administrator%20must%20pe&exam=350-801&question=d43b7832>)

</details>

## <a id="q-c42d8eef"></a>Question 3 · ID c42d8eef

*Domain: Infrastructure and Design*

After renewing the server certificate on Cisco Expressway-E X14, a B2B SIP TLS call from a federation partner fails. The Expressway-E diagnostic log shows 'TLS handshake failed: certificate is not yet valid' and 'X509\_V\_ERR\_CERT\_NOT\_YET\_VALID' even though the certificate was issued five minutes ago with a 'Not Before' date of today. Which root cause must the engineer correct first?

- **A.** The Expressway-E system clock is set incorrectly because NTP synchronization is failing
- **B.** The traversal zone uses a TLS verify subject name that does not match the certificate
- **C.** The intermediate CA chain was uploaded in the wrong order on Expressway-E
- **D.** The certificate's signature algorithm is SHA-1, which Expressway X14 rejects

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** The Expressway-E validates the certificate's notBefore and notAfter fields against its local clock. If NTP synchronization fails, the system clock can drift behind the certificate's notBefore time, causing OpenSSL to return X509\_V\_ERR\_CERT\_NOT\_YET\_VALID and abort the TLS handshake. Fixing NTP and forcing a time resync resolves the error. Reference: <https://www.cisco.com/c/en/us/td/docs/voice_ip_comm/expressway/admin_guide/X14-3/exwy_b_cisco-expressway-administrator-guide-x143/exwy_m_network-and-system-settings-x143.html>
- **B.** A subject-name mismatch raises 'TLS negotiation failed: peer certificate subject does not match', not a notBefore validity error. The notBefore field is evaluated before subject-name verification. Reference: <https://www.cisco.com/c/en/us/td/docs/voice_ip_comm/expressway/admin_guide/X14-3/exwy_b_cisco-expressway-administrator-guide-x143/exwy_m_zones-and-neighbors-x143.html>
- **C.** An incorrectly ordered chain typically produces 'unable to get issuer certificate' or 'unknown\_ca', not 'certificate is not yet valid'. The notBefore check is independent of chain ordering. Reference: <https://www.cisco.com/c/en/us/td/docs/voice_ip_comm/expressway/config_guide/X14-3/cert_creation_use/exwy_b_cisco-expressway-certificate-creation-and-use-deployment-guide-x14-3/exwy_m_generating-a-certificate-signing-request.html>
- **D.** Although SHA-1 server certificates are deprecated, Expressway-E reports them with a signature-algorithm warning, not as 'not yet valid'. SHA-1 is unrelated to the notBefore check. Reference: <https://www.cisco.com/c/en/us/td/docs/voice_ip_comm/expressway/config_guide/X14-3/cert_creation_use/exwy_b_cisco-expressway-certificate-creation-and-use-deployment-guide-x14-3/exwy_m_server-certificate-requirements-for-unified.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B350-801%20c42d8eef%5D%20After%20renewing%20the%20server%20certificate%20on%20Cisco%20Expressway-E%20&exam=350-801&question=c42d8eef>)

</details>

## <a id="q-d2692703"></a>Question 4 · ID d2692703

*Domain: Media and QoS*

A network architect is documenting how DSCP markings traverse a Mobile and Remote Access call flow. A Webex App on the public internet sends SRTP video to an Expressway-E, which traverses the call to the Expressway-C and then to CUCM. Which statement best describes Expressway's behavior with respect to DSCP on the media stream?

- **A.** Expressway-E marks traffic but Expressway-C forwards with DSCP 0 to force the LAN switches to re-classify
- **B.** Expressway preserves the inbound DSCP value end to end and never remarks media or signaling
- **C.** Expressway remarks the traffic at egress using the configured per-traffic-type DSCP values, regardless of the value received
- **D.** Expressway applies a single combined DSCP value to all media and signaling, as in releases prior to X8.9

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Both Expressway-C and Expressway-E apply their configured QoS Audio, Video, Signaling, and XMPP DSCP values at egress. Neither node forces DSCP 0 on the internal leg of the traversal. Reference: <https://www.cisco.com/c/en/us/td/docs/voice_ip_comm/expressway/admin_guide/X14-3/exwy_b_cisco-expressway-administrator-guide-x143/exwy_m_network-and-system-settings-x143.html>
- **B.** Expressway does not transparently preserve DSCP from untrusted sources. It applies its own configured per-class DSCP values on the egress packet, which is essential because endpoints on the internet cannot be trusted to mark correctly. Reference: <https://www.cisco.com/c/en/us/td/docs/voice_ip_comm/expressway/admin_guide/X14-3/exwy_b_cisco-expressway-administrator-guide-x143/exwy_m_network-and-system-settings-x143.html>
- **C.** From X8.9 onward, Cisco Expressway applies separate DSCP values per traffic type (Audio, Video, Signaling, XMPP) at egress on both Expressway-C and Expressway-E. The original DSCP from the untrusted internet side is replaced, which makes the Expressway pair the enforced trust boundary for collaboration QoS marking. Reference: <https://www.cisco.com/c/en/us/td/docs/voice_ip_comm/expressway/admin_guide/X14-3/exwy_b_cisco-expressway-administrator-guide-x143/exwy_m_network-and-system-settings-x143.html>
- **D.** Before X8.9 a single DSCP applied to all traffic, but current Expressway releases (X8.9 and later, including X14) provide separate per-traffic-type values for Audio, Video, Signaling, and XMPP. Reference: <https://www.cisco.com/c/en/us/td/docs/voice_ip_comm/expressway/admin_guide/X14-3/exwy_b_cisco-expressway-administrator-guide-x143/exwy_m_network-and-system-settings-x143.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B350-801%20d2692703%5D%20A%20network%20architect%20is%20documenting%20how%20DSCP%20markings%20travers&exam=350-801&question=d2692703>)

</details>

## <a id="q-d462f84d"></a>Question 5 · ID d462f84d

*Domain: Cloud and Hybrid Services*

A partner administrator is writing an automation that reads and modifies Webex Calling location settings (voicemail, internal dialing, PSTN connection) across multiple customer organizations through the Webex public APIs. Which authentication and authorization model must the integration use?

- **A.** Mutual TLS using a Webex-issued client certificate with the meeting:admin\_config\_write scope
- **B.** OAuth 2.0 authorization code grant with the spark-admin:telephony\_config\_write scope
- **C.** A static API key issued in Control Hub with the analytics:read\_all scope
- **D.** Basic authentication with the customer admin's Control Hub username and password

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Webex APIs authenticate using bearer tokens, not client certificates. The meeting:admin\_config\_write scope governs Webex Meetings site configuration, not Webex Calling telephony configuration. Reference: <https://developer.webex.com/docs/api/v1/meeting-preferences>
- **B.** Webex public APIs require OAuth 2.0. To modify Webex Calling location configuration, the integration must be granted the spark-admin:telephony\_config\_write scope (and spark-admin:telephony\_config\_read for reads) through the authorization code grant flow against an admin account with the required role. Reference: <https://developer.webex.com/docs/integrations>
- **C.** Webex does not issue static API keys for admin APIs, and analytics:read\_all only authorizes read access to historical analytics data, not telephony configuration changes. Reference: <https://developer.webex.com/docs/admin>
- **D.** Webex APIs do not accept Basic authentication with admin credentials. All access is via bearer tokens obtained through OAuth 2.0 integrations, bots, or service apps. Reference: <https://developer.webex.com/docs/api/getting-started>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B350-801%20d462f84d%5D%20A%20partner%20administrator%20is%20writing%20an%20automation%20that%20reads%20&exam=350-801&question=d462f84d>)

</details>

## <a id="q-41370e71"></a>Question 6 · ID 41370e71

*Domain: Protocols and Endpoints*

A Webex Calling customer has many remote and roaming Webex App users on laptops. The administrator must ensure that when a roaming user dials 911 from the Webex App, the call is routed with the user's current physical location automatically detected and conveyed to the PSAP. Which Webex Calling capability provides this?

- **A.** Webex Emergency Services powered by RedSky/Intrado with HELD location discovery
- **B.** A Local Gateway dial peer matching destination-pattern 911 with codec g711ulaw and dtmf-relay rtp-nte
- **C.** A Webex Calling translation pattern that prepends the user's E.164 DID to the digits 911
- **D.** The location-level Emergency Callback Number configured in Control Hub under Calling &gt; Locations

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Webex Calling integrates with a third-party emergency services provider (RedSky/Intrado). The Webex App and MPP endpoints use HTTP Enabled Location Delivery (HELD/HELD+) to obtain a dynamic civic location from the provider based on the network the device is attached to. The call is then routed to the appropriate PSAP with that civic address. Reference: <https://help.webex.com/en-us/article/faq_emergency_services_dynamic_e911>
- **B.** A Local Gateway can route 911 to a PSTN trunk but does not by itself provide dynamic location discovery for nomadic Webex App users. Dynamic E911 requires the cloud emergency services integration. Reference: <https://help.webex.com/en-us/article/jr1i3r/Get-started-with-Local-Gateway>
- **C.** Translation patterns in Webex Calling manipulate dialed digits for routing, but they cannot determine the device's physical location and cannot convey civic address information to a PSAP. Reference: <https://help.webex.com/en-us/article/nsioxhh/Webex-Calling-translation-patterns>
- **D.** The Emergency Callback Number is a static fallback number used when no user-level ECBN is configured. It does not provide dynamic location detection for roaming Webex App users. Reference: <https://help.webex.com/en-us/article/14a1mlb/Set-the-emergency-callback-number-for-your-Webex-Calling-organization>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B350-801%2041370e71%5D%20A%20Webex%20Calling%20customer%20has%20many%20remote%20and%20roaming%20Webex%20A&exam=350-801&question=41370e71>)

</details>

## <a id="q-db2a2595"></a>Question 7 · ID db2a2595

*Domain: On-Premises Call Control*

While planning delegated administration in Cisco Unified Communications Manager 14, an engineer is deciding whether a new privileged identity used by an in-house provisioning portal should be created as an application user or as an end user. Which statement correctly describes a key RBAC-related difference between application users and end users in CUCM?

- **A.** Application users are automatically excluded from User Rank enforcement, allowing them to be placed into any access control group regardless of rank
- **B.** Application users authenticate against the internal CUCM database and cannot be imported from LDAP, whereas end users may use either local or LDAP authentication
- **C.** Application users inherit the Standard CCM Super Users group by default at creation and the assignment cannot be removed
- **D.** Application users can be members of access control groups, but only end users can be assigned roles through access control groups

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** User Rank is enforced equally for application and end users; an application user’s rank value must still meet the Minimum Rank configured on the access control group it is added to. Reference: <https://www.cisco.com/c/en/us/td/docs/voice_ip_comm/cucm/admin/14SU2/adminGd/cucm_b_administration-guide-14su2/cucm_b_test-adminguide_chapter_010.html>
- **B.** Application users always reside in the local CUCM database and authenticate against locally configured credentials; LDAP synchronization and LDAP authentication apply only to end users. This is why machine-to-machine integrations such as AXL/JTAPI portals are normally implemented as application users assigned to access control groups containing the required role(s). Reference: <https://www.cisco.com/c/en/us/td/docs/voice_ip_comm/cucm/admin/14SU2/adminGd/cucm_b_administration-guide-14su2/cucm_b_test-adminguide_chapter_010.html>
- **C.** No CUCM user type, application or end, inherits Standard CCM Super Users automatically; group membership is always explicitly configured and freely removable by an administrator with sufficient privilege. Reference: <https://www.cisco.com/c/en/us/td/docs/voice_ip_comm/cucm/admin/14SU2/adminGd/cucm_b_administration-guide-14su2/cucm_b_test-adminguide_chapter_010.html>
- **D.** Both account types receive privileges by being added to access control groups; CUCM uses the same RBAC mechanism for both. The difference lies in authentication source and the available tabs on the configuration page, not in how roles are inherited. Reference: <https://www.cisco.com/c/en/us/td/docs/voice_ip_comm/cucm/admin/14SU2/adminGd/cucm_b_administration-guide-14su2/cucm_b_test-adminguide_chapter_010.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B350-801%20db2a2595%5D%20While%20planning%20delegated%20administration%20in%20Cisco%20Unified%20Com&exam=350-801&question=db2a2595>)

</details>

## <a id="q-ce0b1bb2"></a>Question 8 · ID ce0b1bb2

*Domain: On-Premises Call Control*

An attacker on the PSTN sends an out-of-dialog REFER through an inbound SIP trunk to redirect an established call to an international number, bypassing the inside user's class of service. Which checkbox on the SIP Trunk Security Profile must an engineer leave unchecked to block this toll-fraud vector?

- **A.** Transmit Security Status
- **B.** Accept Unsolicited Notification
- **C.** Accept Out-of-Dialog REFER
- **D.** Accept Replaces Header

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Transmit Security Status controls whether CUCM forwards the security icon information of the connected call leg to the peer. It is a UI/indication setting and has no influence on whether out-of-dialog REFERs are honored. Reference: <https://www.cisco.com/c/en/us/td/docs/voice_ip_comm/cucm/security/12_5_1/cucm_b_security-guide-1251/cucm_b_security-guide-1251_chapter_011000.html>
- **B.** Accept Unsolicited Notification controls whether CUCM accepts NOTIFY messages outside of a subscription (for example, MWI from a voicemail server). It is unrelated to REFER-based call redirection and disabling it does not stop OOD-REFER toll fraud. Reference: <https://www.cisco.com/c/en/us/td/docs/voice_ip_comm/cucm/security/12_5_1/cucm_b_security-guide-1251/cucm_b_security-guide-1251_chapter_011000.html>
- **C.** When 'Accept Out-of-Dialog REFER' is checked on a SIP Trunk Security Profile, CUCM honors REFER requests that arrive outside of an existing dialog from the peer trunk. Attackers use OOD-REFER to instruct CUCM to place a new call to an attacker-controlled PSTN number on their behalf. Leaving the box unchecked causes CUCM to reject these requests and is the recommended hardening for off-cluster trunks. Reference: <https://www.cisco.com/c/en/us/td/docs/voice_ip_comm/cucm/security/12_5_1/cucm_b_security-guide-1251/cucm_b_security-guide-1251_chapter_011000.html>
- **D.** The Replaces header is processed inside an existing transfer/pickup dialog and is used for attended transfer interworking. It does not let an external peer launch a new outbound call, so leaving it unchecked does not address out-of-dialog REFER fraud. Reference: <https://www.cisco.com/c/en/us/td/docs/voice_ip_comm/cucm/security/12_5_1/cucm_b_security-guide-1251/cucm_b_security-guide-1251_chapter_011000.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B350-801%20ce0b1bb2%5D%20An%20attacker%20on%20the%20PSTN%20sends%20an%20out-of-dialog%20REFER%20through&exam=350-801&question=ce0b1bb2>)

</details>

## <a id="q-ffc2facb"></a>Question 9 · ID ffc2facb

*Domain: Cloud and Hybrid Services*

A Webex Calling user has an active call and wants a custom application to park the call against the user's own extension so a colleague can retrieve it from any phone. Which Call Controls API endpoint must the application invoke?

- **A.** POST /v1/telephony/calls/transfer
- **B.** POST /v1/telephony/calls/park
- **C.** POST /v1/telephony/calls/hold
- **D.** POST /v1/telephony/calls/pickup

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Transfer hands the call to a specific destination address and ends the user's participation. It is not a park-and-retrieve workflow against a park slot or extension. Reference: <https://developer.webex.com/docs/api/v1/call-controls/transfer>
- **B.** The Webex Calling Call Controls API exposes POST /v1/telephony/calls/park to place a specified active call (callId in the body) into a park slot. The response returns the parked-against extension so it can be communicated to the retrieving party. Reference: <https://developer.webex.com/docs/api/v1/call-controls/park>
- **C.** The hold endpoint places a call on hold on the same device but does not park it; another phone cannot retrieve a held call from a different extension. Reference: <https://developer.webex.com/docs/api/v1/call-controls/hold>
- **D.** The pickup endpoint answers a call that is alerting another member of the user's call pickup group; it does not park an active call. Reference: <https://developer.webex.com/docs/api/v1/call-controls/pickup>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B350-801%20ffc2facb%5D%20A%20Webex%20Calling%20user%20has%20an%20active%20call%20and%20wants%20a%20custom%20a&exam=350-801&question=ffc2facb>)

</details>

## <a id="q-b268457b"></a>Question 10 · ID b268457b

*Domain: Voice Gateways and Session Border Controllers*

On a Cisco IOS XE gateway configured as a DSP farm for Cisco Unified Communications Manager, an engineer must define a primary and secondary CUCM server for the SCCP client so that DSP resources fail over if the primary server becomes unreachable. Which configuration achieves this redundancy under the sccp ccm-group?

- **A.** associate profile 1 register CUCM01 followed by associate profile 1 register CUCM02
- **B.** sccp ccm 10.1.1.10 priority 1 group 1 followed by sccp ccm 10.1.1.11 priority 1 group 1
- **C.** associate ccm 1 priority 1 followed by associate ccm 2 priority 2
- **D.** ccm-manager redundant-host 10.1.1.10 10.1.1.11

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** The associate profile command links a dspfarm profile to an SCCP ccm-group; it does not enumerate multiple CUCM servers. The 'register' keyword takes the device name to use, not a CUCM hostname. Reference: <https://www.cisco.com/c/en/us/support/unified-communications/unified-communications-manager-callmanager/products-installation-and-configuration-guides-list.html>
- **B.** Each sccp ccm global entry must use a unique identifier, and priority is assigned within the ccm-group with associate ccm, not directly on the sccp ccm command. Assigning identical priorities would also produce an invalid configuration. Reference: <https://www.cisco.com/c/en/us/support/unified-communications/unified-border-element/products-installation-and-configuration-guides-list.html>
- **C.** Under sccp ccm-group, the associate ccm &lt;id&gt; priority &lt;n&gt; command links previously defined sccp ccm entries to the group and orders them. Priority 1 is the primary, priority 2 the secondary, up to priority 4. The DSP farm registers to priority 1 first and fails over to priority 2 if the primary CUCM is unreachable. Reference: <https://www.cisco.com/c/en/us/support/ios-nx-os-software/ios-xe-17/series.html>
- **D.** ccm-manager redundant-host is an MGCP gateway command used to designate backup call agents for MGCP, not a DSP farm SCCP client redundancy mechanism.

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B350-801%20b268457b%5D%20On%20a%20Cisco%20IOS%20XE%20gateway%20configured%20as%20a%20DSP%20farm%20for%20Cisco&exam=350-801&question=b268457b>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Cisco. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← Cisco exams](../README.md) · [All exams](../../README.md)
