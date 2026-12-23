[← Cisco exams](../README.md) · [All exams](../../README.md)

# Cisco 300-715: SISE – Identity Services Engine — Free Practice Questions

10 sample questions from our full practice exam, with answers and explanations. [20 more free questions and the full practice exam](<https://nex-arc-learning.com/cisco/300-715>)

## <a id="q-4f4a3c3c"></a>Question 1

*Domain: Architecture and Deployment*

A Monitoring node is also the only pxGrid node of a Cisco ISE deployment, and pxGrid must stay available after the Dedicated MnT option is enabled on this node. What must be done first?

- **A.** Change the node to the secondary Monitoring role.
- **B.** Issue a new pxGrid certificate for this same node.
- **C.** Synchronize the node with the primary PAN manually.
- **D.** Enable the pxGrid persona on another node.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** The Dedicated MnT option disables the other personas in either Monitoring role, so pxGrid on this node would still stop. Reference: <https://www.cisco.com/c/en/us/td/docs/security/ise/3-5/admin_guide/b_ise_admin_3_5/b_ISE_admin_deployment.html>
- **B.** A certificate secures pxGrid communication, but it does not keep the persona active when the Dedicated MnT option turns it off. Reference: <https://www.cisco.com/c/en/us/td/docs/security/ise/3-5/admin_guide/b_ise_admin_3_5/b_ISE_admin_deployment.html>
- **C.** Synchronization copies configuration data to the node. It does not exempt the pxGrid persona from the effect of the option. Reference: <https://www.cisco.com/c/en/us/td/docs/security/ise/3-5/admin_guide/b_ise_admin_3_5/b_ISE_admin_deployment.html>
- **D.** The Dedicated MnT option disables all other personas on the node. pxGrid stays available only if a different node runs it and the clients are configured with the address of that node. Reference: <https://www.cisco.com/c/en/us/td/docs/security/ise/3-5/admin_guide/b_ise_admin_3_5/b_ISE_admin_deployment.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-715%204f4a3c3c%5D%20A%20Monitoring%20node%20is%20also%20the%20only%20pxGrid%20node%20of%20a%20Cisco%20IS&exam=300-715&question=4f4a3c3c>)

</details>

## <a id="q-90238a22"></a>Question 2

*Domain: Policy Enforcement*

An ISE join to corp.example.com stops with a DNS-related error, although the domain controller answers a ping by IP address. Which records must the DNS server configured on ISE return so that the discovery can proceed?

- **A.** CNAME records of the controllers
- **B.** A records of the ISE nodes
- **C.** SRV records of the domain
- **D.** PTR records of the ISE nodes

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** An alias gives a host a second name but does not advertise the LDAP, global catalog or Kerberos service of the domain. ISE looks for these services with SRV queries. Reference: <https://www.cisco.com/c/en/us/support/docs/security/identity-services-engine/226475-troubleshooting-the-cisco-ise-domain.html>
- **B.** These let other hosts resolve ISE. They do not tell ISE which domain controllers, global catalogs and KDCs serve the domain, so the discovery still has no answer. Reference: <https://www.cisco.com/c/en/us/support/docs/security/identity-services-engine/226475-troubleshooting-the-cisco-ise-domain.html>
- **C.** ISE queries SRV records to learn which domain controllers, global catalogs and KDCs serve the domain. Without that answer it cannot continue the join and reports a DNS-related error, even if a controller is reachable by IP address. Reference: <https://www.cisco.com/c/en/us/support/docs/security/identity-services-engine/226475-troubleshooting-the-cisco-ise-domain.html>
- **D.** A reverse record maps the address of an ISE node to its name. The discovery starts with an SRV query for the domain services, which this record does not answer. Reference: <https://www.cisco.com/c/en/us/support/docs/security/identity-services-engine/226475-troubleshooting-the-cisco-ise-domain.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-715%2090238a22%5D%20An%20ISE%20join%20to%20corp.example.com%20stops%20with%20a%20DNS-related%20err&exam=300-715&question=90238a22>)

</details>

## <a id="q-a0b778b3"></a>Question 3

*Domain: Policy Enforcement*

Cisco ISE checks a CA by OCSP and by CRL with no reject option set. Both responders are down, no status is cached, and the current CRL in ISE does not list the client. What happens to an otherwise valid EAP-TLS login?

- **A.** ISE skips the revocation check and accepts the login
- **B.** ISE rejects the login until a responder answers
- **C.** ISE checks the CRL and accepts the login
- **D.** ISE rejects the login with an unknown status

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** The check is not skipped. ISE still has the CRL as second method and would reject a certificate that is listed in it. Reference: <https://www.cisco.com/c/en/us/td/docs/security/ise/3-5/admin_guide/b_ise_admin_3_5/b_ISE_admin_basic_setup.html>
- **B.** This happens only when the option to reject the request for an unreachable OCSP responder is selected. It is not selected here. Reference: <https://www.cisco.com/c/en/us/td/docs/security/ise/3-5/admin_guide/b_ise_admin_3_5/b_ISE_admin_basic_setup.html>
- **C.** With OCSP and CRL enabled, ISE asks OCSP first. If neither responder can be reached, it switches to the CRL, and the certificate is not listed there. Reference: <https://www.cisco.com/c/en/us/td/docs/security/ise/3-5/admin_guide/b_ise_admin_3_5/b_ISE_admin_basic_setup.html>
- **D.** ISE rejects a client for an unknown status only with the matching reject option. Without it, ISE uses the CRL. Reference: <https://www.cisco.com/c/en/us/td/docs/security/ise/3-5/admin_guide/b_ise_admin_3_5/b_ISE_admin_basic_setup.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-715%20a0b778b3%5D%20Cisco%20ISE%20checks%20a%20CA%20by%20OCSP%20and%20by%20CRL%20with%20no%20reject%20opti&exam=300-715&question=a0b778b3>)

</details>

## <a id="q-6afbc8d1"></a>Question 4

*Domain: Policy Enforcement*

A port in multi-domain mode serves an IP phone and one PC. Three more PCs will be connected through a desk switch behind the phone, and every device must still be authenticated on its own. Which change to the port is required?

- **A.** Change the host mode to multi-auth
- **B.** Keep multi-domain and use violation replace
- **C.** Keep multi-domain and add a MAB fallback
- **D.** Change the host mode to multi-host

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Multi-auth allows one phone in the voice domain and several devices in the data domain. Each of them is authenticated separately. Reference: <https://www.cisco.com/c/en/us/td/docs/security/ise/3-5/admin_guide/b_ise_admin_3_5/b_ISE_admin_integration.html>
- **B.** With replace, each new PC would remove the session of the previous one. The four PCs could not be connected at the same time. Reference: <https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9300/software/release/17-18/configuration_guide/sec/b_1718_sec_9300_cg/configuring_ieee_802_1x_port_based_authentication.html>
- **C.** MAB is another method, not a higher limit. Multi-domain mode still allows only one device in the data domain. Reference: <https://www.cisco.com/c/en/us/td/docs/security/ise/3-5/admin_guide/b_ise_admin_3_5/b_ISE_admin_integration.html>
- **D.** This mode accepts many devices, but only the first one is authenticated. The added PCs would gain access without their own authentication. Reference: <https://www.cisco.com/c/en/us/td/docs/solutions/Enterprise/Security/TrustSec_1-99/Dot1X_Deployment/Dot1x_Dep_Guide.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-715%206afbc8d1%5D%20A%20port%20in%20multi-domain%20mode%20serves%20an%20IP%20phone%20and%20one%20PC.%20T&exam=300-715&question=6afbc8d1>)

</details>

## <a id="q-09a4e4a0"></a>Question 5

*Domain: Web Auth and Guest Services*

Guests of a CWA WLAN are redirected on local mode APs of a Catalyst 9800. On APs with FlexConnect local switching they get a valid address and the same attributes from ISE, but no redirect. What must be added to the Flex profile?

- **A.** The redirect URL that ISE returns for the guest portal
- **B.** The PSNs as RADIUS servers for local authentication of guests
- **C.** The guest VLAN with the name and ID used for AAA override
- **D.** The redirect ACL with central web authentication enabled

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** The URL is part of the RADIUS answer for each session. It is not configured in a Flex profile. Reference: <https://www.cisco.com/c/en/us/td/docs/wireless/controller/9800/26-1/configuration-guide/wl-26-1-cg/config-cwa/about-cwa.html>
- **B.** The guests already receive the correct attributes through central authentication. Local RADIUS servers would not give the AP the missing redirect ACL. Reference: <https://www.cisco.com/c/en/us/support/docs/wireless/catalyst-9800-series-wireless-controllers/213920-central-web-authentication-cwa-on-cata.html>
- **C.** This mapping lets the AP place devices in a VLAN that RADIUS returns. The guests already have a valid address, and the AP still lacks the redirect ACL. Reference: <https://www.cisco.com/c/en/us/td/docs/wireless/controller/9800/17-18/config-guide/b_wl_17_18_cg/m_wlan_security_9800.html>
- **D.** With local switching the AP needs the redirect ACL as well. The Flex profile sends the ACL to the AP, and the option makes the controller adapt the entries for the AP. Reference: <https://www.cisco.com/c/en/us/support/docs/wireless/catalyst-9800-series-wireless-controllers/213920-central-web-authentication-cwa-on-cata.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-715%2009a4e4a0%5D%20Guests%20of%20a%20CWA%20WLAN%20are%20redirected%20on%20local%20mode%20APs%20of%20a%20C&exam=300-715&question=09a4e4a0>)

</details>

## <a id="q-915c0ffd"></a>Question 6

*Domain: Web Auth and Guest Services*

A guest type disconnects the newest connection with a redirect to an error page, and a CWA profile with ACL and portal exists. Guests over the login limit still see no error page. Which condition must the missing authorization rule use?

- **A.** NetworkAccess.AuthenticationStatus equals UnknownUser
- **B.** Session.PostureStatus equals NonCompliant
- **C.** NetworkAccess.SessionLimitExceeded equals true
- **D.** NetworkAccess.UseCase equals Guest Flow

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** This condition matches an identity that ISE does not know, for example a new MAC address before the login. It does not check a session limit. Reference: <https://www.cisco.com/c/en/us/support/docs/security/identity-services-engine/113362-config-web-auth-ise-00.html>
- **B.** This attribute carries the result of a posture assessment. It has no relation to the number of logins. Reference: <https://www.cisco.com/c/en/us/td/docs/security/ise/3-5/admin_guide/b_ise_admin_3_5/b_ISE_admin_compliance.html>
- **C.** ISE sets this attribute when a guest is over the login limit. The rule must match it and return the profile that redirects to the guest portal. Reference: <https://www.cisco.com/c/en/us/td/docs/security/ise/3-5/admin_guide/b_ise_admin_3_5/b_ISE_admin_guest.html>
- **D.** This condition is true after a successful guest login at the portal. It does not show that the guest is over the login limit. Reference: <https://www.cisco.com/c/en/us/td/docs/security/ise/3-5/admin_guide/b_ise_admin_3_5/b_ISE_admin_guest.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-715%20915c0ffd%5D%20A%20guest%20type%20disconnects%20the%20newest%20connection%20with%20a%20redire&exam=300-715&question=915c0ffd>)

</details>

## <a id="q-9f757d8f"></a>Question 7

*Domain: Profiler*

A new custom MFC profiling policy in ISE 3.5 has a name, the status enabled and a valid condition on a DHCP attribute. What else does the policy require before it can classify endpoints?

- **A.** One or more labels
- **B.** A minimum certainty factor
- **C.** An associated CoA type
- **D.** A matching parent policy

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** The result section of a custom policy must contain at least one MFC label, such as an endpoint type or a manufacturer. Reference: <https://www.cisco.com/c/en/us/td/docs/security/ise/3-5/admin_guide/b_ise_admin_3_5/b_ISE_admin_asset_visibility.html>
- **B.** The minimum certainty factor belongs to the Certainty Factor and Logical Profiling Policies. A custom MFC policy works with conditions and labels. Reference: <https://www.cisco.com/c/en/us/td/docs/security/ise/3-5/admin_guide/b_ise_admin_3_5/b_ISE_admin_asset_visibility.html>
- **C.** An associated CoA type is a setting of the certainty-based endpoint profiling policies. A custom MFC policy does not ask for it. Reference: <https://www.cisco.com/c/en/us/td/docs/security/ise/3-5/admin_guide/b_ise_admin_3_5/b_ISE_admin_asset_visibility.html>
- **D.** Parent and child policies form the hierarchy of the certainty-based profiling policies. MFC policies are ordered by rank instead. Reference: <https://www.cisco.com/c/en/us/td/docs/security/ise/3-5/admin_guide/b_ise_admin_3_5/b_ISE_admin_asset_visibility.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-715%209f757d8f%5D%20A%20new%20custom%20MFC%20profiling%20policy%20in%20ISE%203.5%20has%20a%20name%2C%20the&exam=300-715&question=9f757d8f>)

</details>

## <a id="q-133bad6e"></a>Question 8

*Domain: BYOD*

A client provisioning rule with the condition Session:OS-Architecture Equals arm64 delivers the posture agent to Windows laptops, and the same rule should now also return a native supplicant profile for BYOD. Which limitation of ISE stops this plan?

- **A.** BYOD and ARM64 rules cannot be combined in ISE
- **B.** ISE has no ARM64 package for Secure Client
- **C.** ARM64 rules cannot stand above other rules
- **D.** ARM64 rules cannot be limited to Windows

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Cisco states that BYOD and ARM64 client provisioning policies cannot be combined. The ARM64 rule can deliver the posture agent, but it cannot also serve BYOD. Reference: <https://www.cisco.com/c/en/us/td/docs/security/ise/3-5/admin_guide/b_ise_admin_3_5/b_ISE_admin_compliance.html>
- **B.** ISE supports ARM64 packages for Cisco Secure Client from release 5.0.4xxx. The rule in this case already delivers the agent. Reference: <https://www.cisco.com/c/en/us/td/docs/security/ise/3-5/admin_guide/b_ise_admin_3_5/b_ISE_admin_compliance.html>
- **C.** The opposite is recommended. Rules with an ARM64 condition belong at the top of the list, because ISE evaluates the rules in sequence. Reference: <https://www.cisco.com/c/en/us/td/docs/security/ise/3-5/admin_guide/b_ise_admin_3_5/b_ISE_admin_compliance.html>
- **D.** The documented ARM64 rule uses Windows All as the operating system together with the architecture condition, so this limit does not exist. Reference: <https://www.cisco.com/c/en/us/td/docs/security/ise/3-5/admin_guide/b_ise_admin_3_5/b_ISE_admin_compliance.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-715%20133bad6e%5D%20A%20client%20provisioning%20rule%20with%20the%20condition%20Session%3AOS-Arc&exam=300-715&question=133bad6e>)

</details>

## <a id="q-2a999e9a"></a>Question 9

*Domain: Endpoint Compliance*

Contractors at Ostrava Rail bring Windows laptops on which they have no administrator rights and may not keep any posture software. ISE has no login for these laptops. Which posture option fits if the users can start a download?

- **A.** Temporal Agent
- **B.** Agentless posture
- **C.** Full posture agent
- **D.** Agent Stealth mode

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** The user downloads and runs the Temporal Agent without administrator rights, and it removes itself after the check. Reference: <https://www.cisco.com/c/en/us/td/docs/security/ise/3-5/admin_guide/b_ise_admin_3_5/b_ISE_admin_compliance.html> Reference: <https://www.cisco.com/c/en/us/td/docs/security/vpn_client/anyconnect/Cisco-Secure-Client-5/admin/guide/b-cisco-secure-client-admin-guide-5-1/configure-posture.html>
- **B.** ISE needs an administrative login on the endpoint for agentless posture. It has none for these laptops. Reference: <https://www.cisco.com/c/en/us/td/docs/security/ise/3-5/admin_guide/b_ise_admin_3_5/b_ISE_admin_compliance.html>
- **C.** The full agent stays on the client after the check. The contractors may not keep posture software. Reference: <https://www.cisco.com/c/en/us/td/docs/security/ise/3-5/admin_guide/b_ise_admin_3_5/b_ISE_admin_compliance.html>
- **D.** Agent Stealth runs without an interface, but the agent stays installed on the client, which is not permitted here. Reference: <https://www.cisco.com/c/en/us/td/docs/security/ise/3-5/admin_guide/b_ise_admin_3_5/b_ISE_admin_compliance.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-715%202a999e9a%5D%20Contractors%20at%20Ostrava%20Rail%20bring%20Windows%20laptops%20on%20which%20t&exam=300-715&question=2a999e9a>)

</details>

## <a id="q-46240145"></a>Question 10

*Domain: Network Access Device Administration*

Each operator role gets its own command set, and some of these sets permit `clear logging`. The command must now be blocked for all operators without a change to these sets. What should every operator rule return in addition?

- **A.** A shared set that does not contain any lines
- **B.** A shared set with a Deny Always line for it
- **C.** A TACACS profile with Default Privilege 1
- **D.** A shared set with an ordinary Deny line for it

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** An empty set matches nothing and does not block what another set permits. The command would still be allowed. Reference: <https://www.cisco.com/c/en/us/td/docs/security/ise/3-5/admin_guide/b_ise_admin_3_5/b_ISE_admin_device_admin.html>
- **B.** A Deny Always match in any returned set denies the command. It overrides the Permit lines in the other sets. Reference: <https://www.cisco.com/c/en/us/td/docs/security/ise/3-5/admin_guide/b_ise_admin_3_5/b_ISE_admin_device_admin.html>
- **C.** The profile sets the level at the start of a session. This would limit far more than one command and does not deny it by name. Reference: <https://www.cisco.com/c/en/us/td/docs/security/ise/3-5/admin_guide/b_ise_admin_3_5/b_ISE_admin_device_admin.html>
- **D.** One permitting set is enough to allow the command if there is no Deny Always match. The normal Deny line would have no effect here. Reference: <https://www.cisco.com/c/en/us/td/docs/security/ise/3-5/admin_guide/b_ise_admin_3_5/b_ISE_admin_device_admin.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-715%2046240145%5D%20Each%20operator%20role%20gets%20its%20own%20command%20set%2C%20and%20some%20of%20the&exam=300-715&question=46240145>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Cisco. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← Cisco exams](../README.md) · [All exams](../../README.md)
