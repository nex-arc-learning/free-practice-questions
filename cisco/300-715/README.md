[← Cisco exams](../README.md) · [All exams](../../README.md)

# Cisco 300-715: SISE – Identity Services Engine — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [10 more free questions and the full practice exam](<https://nex-arc-learning.com/cisco/300-715>)

## <a id="q-34cd4769"></a>Question 1 · ID 34cd4769

*Domain: Policy Enforcement*

An engineer is building an IBNS 2.0 control policy on a Catalyst 9300 so ports attempt 802.1X first and fall back to MAB only when the connected endpoint has no supplicant and never answers the EAPOL Identity request. Inside the class-map that triggers the MAB hand-off under the authentication-failure event, which match condition identifies this no-supplicant timeout so it is not confused with an unreachable RADIUS server?

- **A.** match result-type method dot1x agent-not-found
- **B.** match authorization-status unauthorized
- **C.** match result-type method dot1x authoritative
- **D.** match result-type aaa-timeout

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** This match condition fires when the dot1x method completes with no supplicant response (the agent was not found), which is exactly the EAP-timeout case that should trigger MAB fallback while leaving the server-down path untouched. Reference: <https://www.cisco.com/c/en/us/support/docs/switches/catalyst-3750-x-series-switches/207193-Configure-IBNS-2-0-for-Single-Host-and-M.html>
- **B.** This condition only reports that the host remains unauthorized and is typically paired with aaa-timeout in the critical-auth class; alone it does not distinguish a missing supplicant. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ibns/command/ibns-xe-3se-3850-cr-book/ibns-cr-3850.html>
- **C.** An authoritative dot1x result means ISE returned a definitive accept or reject, which is not the no-response condition that should hand off to MAB. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ibns/command/ibns-xe-3se-3850-cr-book/ibns-cr-3850.html>
- **D.** An aaa-timeout result indicates the RADIUS server was unreachable, which is the trigger for critical authorization, not for falling back to MAB on a supplicant timeout. Reference: <https://www.cisco.com/c/en/us/support/docs/switches/catalyst-3750-x-series-switches/207193-Configure-IBNS-2-0-for-Single-Host-and-M.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-715%2034cd4769%5D%20An%20engineer%20is%20building%20an%20IBNS%202.0%20control%20policy%20on%20a%20Cata&exam=300-715&question=34cd4769>)

</details>

## <a id="q-0647bcec"></a>Question 2 · ID 0647bcec

*Domain: Web Auth and Guest Services*

In a wired CWA deployment, endpoints that open plain HTTP pages are redirected to the ISE guest portal, but endpoints that first browse to an HTTPS site are never redirected. The redirect ACL, IP device tracking, and CoA are all configured correctly. Which switch setting most likely needs to be enabled to intercept and redirect the HTTPS-initiated sessions?

- **A.** The DNS server feature
- **B.** A trustpoint with a publicly signed certificate bound to the switch HTTP service plus HSTS exemptions configured per VLAN so that modern browsers will accept the intercepted HTTPS redirect without throwing certificate warnings to the guest user
- **C.** The RADIUS accounting service
- **D.** The HTTPS server (ip http secure-server) on the switch

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Enabling the switch as a DNS server is unrelated to intercepting HTTPS sessions for CWA redirection. Reference: <https://www.cisco.com/c/en/us/support/docs/security/identity-services-engine/113362-config-web-auth-ise-00.html>
- **B.** While certificate trust affects warning messages, the redirect itself does not occur at all unless the secure HTTP server is enabled; the described trustpoint/HSTS work is not what enables interception. Reference: <https://www.cisco.com/c/en/us/support/docs/security/identity-services-engine/113362-config-web-auth-ise-00.html>
- **C.** RADIUS accounting provides session data to ISE but has no role in intercepting HTTPS traffic for redirection. Reference: <https://www.cisco.com/c/en/us/support/docs/security/identity-services-engine/113362-config-web-auth-ise-00.html>
- **D.** The switch must terminate and redirect intercepted web sessions; HTTP redirection requires the HTTP server, and redirecting clients that initiate HTTPS requires the HTTPS (secure) server to be enabled so those sessions can also be intercepted. Reference: <https://www.cisco.com/c/en/us/support/docs/security/identity-services-engine/113362-config-web-auth-ise-00.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-715%200647bcec%5D%20In%20a%20wired%20CWA%20deployment%2C%20endpoints%20that%20open%20plain%20HTTP%20pa&exam=300-715&question=0647bcec>)

</details>

## <a id="q-6322b655"></a>Question 3 · ID 6322b655

*Domain: Profiler*

An administrator wants an NMAP scan launched by Cisco ISE to enrich endpoint records with the application name and version listening on each open TCP port, so that custom profiling conditions can match a specific service banner. Which option must be enabled in the NMAP scan action?

- **A.** Skip NMAP Host Discovery
- **B.** Service Version Information
- **C.** SNMP Port Scan
- **D.** SMB Discovery Script

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** This option disables ping/ARP host discovery so the scan continues against unresponsive hosts; it does not collect application version data. Reference: <https://www.cisco.com/c/en/us/td/docs/security/ise/3-3/admin_guide/b_ise_admin_3_3/b_ISE_admin_33_asset_visibility.html>
- **B.** Enabling Service Version Information adds the NMAP -sV behavior to the scan, which probes open ports for application and version banners and stores them as endpoint attributes for use in profiling conditions. Reference: <https://www.cisco.com/c/en/us/td/docs/security/ise/3-3/admin_guide/b_ise_admin_3_3/b_ISE_admin_33_asset_visibility.html>
- **C.** SNMP Port Scan queries the endpoint's SNMP agent with a community string for sysDescr-type data, not TCP service versions. Reference: <https://www.cisco.com/c/en/us/td/docs/security/ise/3-3/admin_guide/b_ise_admin_3_3/b_ISE_admin_33_asset_visibility.html>
- **D.** SMB Discovery runs nmap-smb-discover scripts to gather Windows hostname/domain data; it does not return TCP service version banners. Reference: <https://www.cisco.com/c/en/us/td/docs/security/ise/3-3/admin_guide/b_ise_admin_3_3/b_ISE_admin_33_asset_visibility.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-715%206322b655%5D%20An%20administrator%20wants%20an%20NMAP%20scan%20launched%20by%20Cisco%20ISE%20to&exam=300-715&question=6322b655>)

</details>

## <a id="q-b304b849"></a>Question 4 · ID b304b849

*Domain: Network Access Device Administration*

An engineer must explain to management why the existing RADIUS-based switch login solution cannot enforce approval of each individual configuration command, while a planned Cisco ISE TACACS+ design can. Which statement correctly describes the protocol behavior responsible for this difference?

- **A.** TACACS+ encrypts the entire packet while RADIUS encrypts only the password, and that encryption difference is what enables per-command authorization.
- **B.** TACACS+ separates authentication and authorization into independent exchanges, so the switch can query ISE for an authorization decision on each command entered, whereas RADIUS combines authentication and authorization into a single exchange.
- **C.** RADIUS and TACACS+ both support per-command authorization, but only TACACS+ exposes the capability through ISE command sets by default.
- **D.** RADIUS performs authorization only during the initial Access-Accept and therefore must rely on a downloadable ACL together with periodic Change of Authorization messages to re-evaluate each individual command that an administrator types at the device CLI.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Encryption scope is a real difference but is unrelated to command-level authorization, which stems from how TACACS+ separates the AAA phases. Reference: <https://datatracker.ietf.org/doc/html/rfc8907>
- **B.** TACACS+ decouples the AAA functions, allowing the authenticator to send a discrete authorization request to ISE for every command, which is the basis of per-command control. RADIUS merges authentication and authorization in the Access-Request/Access-Accept exchange, so it can return a privilege level but cannot evaluate each command. Reference: <https://www.cisco.com/c/en/us/td/docs/security/ise/3-3/admin_guide/b_ise_admin_3_3/b_ISE_admin_33_device_admin.html>
- **C.** RADIUS does not support per-command authorization at all; only TACACS+ provides command-level authorization through ISE command sets. Reference: <https://datatracker.ietf.org/doc/html/rfc2865>
- **D.** CoA and dACLs apply to endpoint network-access sessions, not to per-command CLI authorization; RADIUS has no mechanism to authorize each typed command regardless of CoA. Reference: <https://www.cisco.com/c/en/us/td/docs/security/ise/3-3/admin_guide/b_ise_admin_3_3/b_ISE_admin_33_device_admin.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-715%20b304b849%5D%20An%20engineer%20must%20explain%20to%20management%20why%20the%20existing%20RADI&exam=300-715&question=b304b849>)

</details>

## <a id="q-18e86920"></a>Question 5 · ID 18e86920

*Domain: Endpoint Compliance*

A guest endpoint hits a CWA-style redirect to the Client Provisioning Portal and downloads the Cisco Temporal Agent. After the user runs the executable, the agent reports the result to ISE and exits. Which action must ISE perform next to move the endpoint from the Unknown posture state to its final authorization?

- **A.** Push a new dACL using a RADIUS accounting Interim-Update.
- **B.** Reinstall the Temporal Agent and run a Periodic Reassessment.
- **C.** Direct the endpoint back to the Client Provisioning Portal for re-download.
- **D.** Issue a RADIUS Change of Authorization (CoA) to reauthorize the session.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Accounting Interim-Updates report session statistics; they cannot change the authorization result. A CoA-Reauth is required to apply the new posture-based authorization. Reference: <https://www.cisco.com/c/en/us/td/docs/security/ise/3-1/admin_guide/b_ise_admin_3_1/b_ISE_admin_31_secure_wired_access.html>
- **B.** The Temporal Agent does not support Periodic Reassessment, and reinstalling it is not part of the post-assessment flow. Reference: <https://www.cisco.com/c/en/us/td/docs/security/ise/3-1/admin_guide/b_ise_admin_3_1/b_ISE_admin_31_secure_wired_access.html>
- **C.** After the agent has reported its result, the endpoint is not redirected to the portal again; ISE uses CoA to apply the matching authorization profile. Reference: <https://www.cisco.com/c/en/us/td/docs/security/ise/3-1/admin_guide/b_ise_admin_3_1/b_ISE_admin_31_secure_wired_access.html>
- **D.** Once the Temporal Agent posts the assessment result, the PSN updates the session posture status and triggers a CoA to the network access device. The endpoint is then reauthorized against the policy that matches Compliant or Non-Compliant. Reference: <https://www.cisco.com/c/en/us/td/docs/security/ise/3-1/admin_guide/b_ise_admin_3_1/b_ISE_admin_31_secure_wired_access.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-715%2018e86920%5D%20A%20guest%20endpoint%20hits%20a%20CWA-style%20redirect%20to%20the%20Client%20Pro&exam=300-715&question=18e86920>)

</details>

## <a id="q-0b005360"></a>Question 6 · ID 0b005360

*Domain: Policy Enforcement*

An engineer created a dedicated wired policy set for the EAP-TLS dACL and MAB quarantine VLAN rules but placed it below an older, broadly scoped policy set whose condition matches any wired RADIUS request. Wired endpoints are processed by the older set and never reach the new rules. Which Cisco ISE behavior explains this, and what should the engineer do?

- **A.** ISE merges the conditions of all matching policy sets, so the engineer must delete the duplicate condition from the new set.
- **B.** ISE evaluates policy sets bottom-up, so the dedicated wired set must be moved below the broad set.
- **C.** ISE selects the policy set with the most specific condition regardless of position, so the engineer must add a network device group condition to the older set and lower its priority value manually in the set properties.
- **D.** ISE evaluates policy sets top-down and processes the first set whose condition matches, so the dedicated wired set must be moved above the broad set.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** ISE does not merge policy sets; only one set is selected and processed per request, so condition merging does not occur. Reference: <https://www.cisco.com/c/en/us/td/docs/security/ise/3-3/admin_guide/b_ise_admin_3_3/b_ISE_admin_33_segmentation.html>
- **B.** ISE processes policy sets from top to bottom, not bottom-up, so moving the specific set lower would not help. Reference: <https://www.cisco.com/c/en/us/td/docs/security/ise/3-3/admin_guide/b_ise_admin_3_3/b_ISE_admin_33_segmentation.html>
- **C.** Selection is based on display order, not condition specificity, and there is no per-set priority value that overrides ordering, so this approach does not resolve the problem. Reference: <https://www.cisco.com/c/en/us/td/docs/security/ise/3-3/admin_guide/b_ise_admin_3_3/b_ISE_admin_33_segmentation.html>
- **D.** Policy sets are evaluated in display order and the first set with a matching condition handles the request; placing the specific wired set above the broad set ensures it is selected. Reference: <https://www.cisco.com/c/en/us/td/docs/security/ise/3-3/admin_guide/b_ise_admin_3_3/b_ISE_admin_33_segmentation.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-715%200b005360%5D%20An%20engineer%20created%20a%20dedicated%20wired%20policy%20set%20for%20the%20EAP&exam=300-715&question=0b005360>)

</details>

## <a id="q-7476216d"></a>Question 7 · ID 7476216d

*Domain: Policy Enforcement*

A Cisco ISE administrator must classify all endpoints in the 10.20.30.0/24 server subnet with SGT 40 so that downstream SGACLs can enforce policy against those servers. The servers do not authenticate to the network. Which Cisco ISE configuration achieves this classification with a single entry?

- **A.** A separate static mapping per server IP under TrustSec mappings
- **B.** An endpoint identity group containing each server MAC address
- **C.** An IP SGT static mapping for the subnet under TrustSec mappings
- **D.** An authorization profile with the SGT result for the subnet

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Per-IP static mappings work but are not a single entry and do not scale, defeating the requirement to use one configuration object. Reference: <https://www.cisco.com/c/en/us/td/docs/security/ise/3-2/admin_guide/b_ise_admin_3_2/b_ISE_admin_32_segmentation.html>
- **B.** Identity groups classify based on MAC and require MAB to apply the SGT, so each server would still need to authenticate. Reference: <https://www.cisco.com/c/en/us/td/docs/security/ise/3-2/admin_guide/b_ise_admin_3_2/b_ISE_admin_32_segmentation.html>
- **C.** ISE supports adding a single IP-to-SGT static mapping that uses a subnet (CIDR) value, so one entry binds the entire 10.20.30.0/24 range to SGT 40 and is then propagated via SXP or SGT Exchange. Reference: <https://www.cisco.com/c/en/us/td/docs/security/ise/3-2/admin_guide/b_ise_admin_3_2/b_ISE_admin_32_segmentation.html>
- **D.** Authorization profiles only apply to endpoints that go through RADIUS authentication; the unauthenticated servers never reach this policy. Reference: <https://www.cisco.com/c/en/us/td/docs/security/ise/3-2/admin_guide/b_ise_admin_3_2/b_ISE_admin_32_segmentation.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-715%207476216d%5D%20A%20Cisco%20ISE%20administrator%20must%20classify%20all%20endpoints%20in%20the&exam=300-715&question=7476216d>)

</details>

## <a id="q-7d48a3a3"></a>Question 8 · ID 7d48a3a3

*Domain: Architecture and Deployment*

After Cisco Catalyst switches are onboarded via ZTP and receive identity certificates from the Cisco ISE internal CA, the security team must be able to revoke a compromised switch's certificate so it is no longer accepted by other devices. Which capability of the Cisco ISE internal CA enables real-time validation of the issued certificate's status?

- **A.** TACACS+ command-set policy enforcement on the switch.
- **B.** Built-in OCSP responder service hosted on the PSN.
- **C.** Periodic SCEP renew operation triggered by ISE to the device.
- **D.** pxGrid context publication of certificate revocation events.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Command sets restrict CLI commands during admin sessions and have no relationship to certificate revocation status.
- **B.** The ISE internal CA includes an OCSP responder running on PSNs, and issued certificates carry an AIA extension pointing to it so relying parties can check revocation status in real time. Reference: <https://www.cisco.com/c/en/us/td/docs/security/ise/3-3/admin_guide/b_ise_admin_3_3/b_ISE_admin_33_maintain_monitor.html>
- **C.** SCEP renew refreshes a near-expiry certificate; it is not used by relying parties to validate whether a peer's certificate has been revoked. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/sec_conn_pki/configuration/xe-17/sec-pki-xe-17-book/sec-cert-enroll-pki.html>
- **D.** pxGrid shares contextual data such as session and TrustSec info; it is not the standards-based mechanism used to validate certificate revocation. Reference: <https://www.cisco.com/c/en/us/td/docs/security/ise/3-3/admin_guide/b_ise_admin_3_3/b_ISE_admin_33_segmentation.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-715%207d48a3a3%5D%20After%20Cisco%20Catalyst%20switches%20are%20onboarded%20via%20ZTP%20and%20rece&exam=300-715&question=7d48a3a3>)

</details>

## <a id="q-5fa07e03"></a>Question 9 · ID 5fa07e03

*Domain: BYOD*

A Cisco ISE administrator wants users whose endpoints fail the MDM compliance check to land on a dedicated portal that explains why the device is non-compliant and offers a link to the MDM enrollment/remediation page. Which Cisco ISE portal type is purpose-built to present this MDM non-compliance message and remediation link to BYOD users?

- **A.** Client Provisioning Portal
- **B.** Hotspot Guest Portal
- **C.** MDM Portal
- **D.** BYOD Portal

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** The Client Provisioning Portal distributes Cisco Secure Client/AnyConnect modules and Native Supplicant Profiles for posture and BYOD onboarding; it does not display MDM non-compliance information. Reference: <https://www.cisco.com/c/en/us/td/docs/security/ise/3-3/admin_guide/b_ise_admin_3_3/b_ISE_admin_33_compliance.html>
- **B.** The Hotspot Guest Portal is intended for guest Wi-Fi access requiring AUP acceptance only, with no credential or MDM compliance interaction. Reference: <https://www.cisco.com/c/en/us/td/docs/security/ise/3-3/admin_guide/b_ise_admin_3_3/b_ISE_admin_33_guest.html>
- **C.** The MDM Portal is a built-in Cisco ISE portal type used in MDM-integrated allow-list designs to display the MDM non-compliance reason returned by the partner and to provide a 'Continue' or 'Enroll' link that takes the user to the MDM management page for remediation. Reference: <https://www.cisco.com/c/en/us/td/docs/security/ise/3-3/admin_guide/b_ise_admin_3_3/b_ISE_admin_33_byod.html>
- **D.** The BYOD Portal handles initial native supplicant provisioning and certificate enrollment via the ISE internal CA; it does not surface MDM-side compliance failures or remediation links. Reference: <https://www.cisco.com/c/en/us/td/docs/security/ise/3-3/admin_guide/b_ise_admin_3_3/b_ISE_admin_33_byod.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-715%205fa07e03%5D%20A%20Cisco%20ISE%20administrator%20wants%20users%20whose%20endpoints%20fail%20t&exam=300-715&question=5fa07e03>)

</details>

## <a id="q-19e90f1c"></a>Question 10 · ID 19e90f1c

*Domain: BYOD*

After adding a Blocked List deny rule to quarantine lost devices, an engineer must ensure that a small set of always-trusted corporate endpoints is never affected, while normal registered BYOD endpoints keep connecting. How should the engineer configure the allow-list exception?

- **A.** Place the Blocked List deny rule at the very bottom of the policy set so it matches only after all other rules.
- **B.** Add the whitelisted MAC addresses to a Blocked List exception field and enable the static-assignment override option so ISE skips the portal redirect for them during every CoA reauthentication.
- **C.** Disable the Blocked List portal redirect for any endpoint holding a valid EAP-TLS certificate.
- **D.** Create an allow-list endpoint identity group with a permit rule positioned above the Blocked List deny rule so those endpoints match first.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Putting the deny rule last would let a blocklisted lost device match an earlier permit rule and retain access, defeating the quarantine; ordering must keep blocklist above general permit rules. Reference: <https://www.cisco.com/c/en/us/td/docs/security/ise/3-3/admin_guide/b_ise_admin_3_3/b_ISE_admin_33_byod.html>
- **B.** There is no Blocked List exception field with a static-override toggle; exceptions are handled through a separate allow-list group and rule ordering, not an embedded override. Reference: <https://www.cisco.com/c/en/us/td/docs/security/ise/3-3/admin_guide/b_ise_admin_3_3/b_ISE_admin_33_byod.html>
- **C.** Disabling the redirect by certificate status would also exempt a lost EAP-TLS device, which still holds its certificate, undermining enforcement; exceptions belong in a dedicated allow-list group. Reference: <https://www.cisco.com/c/en/us/td/docs/security/ise/3-3/admin_guide/b_ise_admin_3_3/b_ISE_admin_33_byod.html>
- **D.** Authorization rules are evaluated top-down; placing the allow-list permit rule above the Blocked List rule ensures trusted endpoints are authorized before the blocklist condition is ever tested, leaving other registered endpoints unaffected. Reference: <https://www.cisco.com/c/en/us/td/docs/security/ise/3-3/admin_guide/b_ise_admin_3_3/b_ISE_admin_33_byod.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-715%2019e90f1c%5D%20After%20adding%20a%20Blocked%20List%20deny%20rule%20to%20quarantine%20lost%20dev&exam=300-715&question=19e90f1c>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Cisco. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← Cisco exams](../README.md) · [All exams](../../README.md)
