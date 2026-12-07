[← Cisco exams](../README.md) · [All exams](../../README.md)

# Cisco 300-820: CLHCT – Hybrid &amp; Cloud Collab — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [10 more free questions and the full practice exam](<https://nex-arc-learning.com/cisco/300-820>)

## <a id="q-0dd647fb"></a>Question 1 · ID 0dd647fb

*Domain: Security*

A compliance officer purges a space and all of its messages and files using the Webex compliance tooling. The security team asks what the Key Management Service does with the encryption keys associated with that space, and what guarantees this provides about residual ciphertext that may still exist in backups. Which statement correctly describes KMS behavior?

- **A.** The KMS keeps every key for a mandatory 7-year retention period so that legal holds can always be satisfied, regardless of compliance officer actions.
- **B.** The KMS deletes the space encryption keys, which renders any remaining ciphertext copies cryptographically unrecoverable.
- **C.** The KMS exports the keys to the Identity Service for archival, where they remain accessible to administrators with Compliance Officer role.
- **D.** The KMS continues to issue the space key to any user who held membership at purge time so that they can still view their local message cache.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** There is no fixed 7-year KMS key retention requirement; retention is governed by the organization's compliance policy, and a compliance-driven purge removes both content and the associated keys. Reference: <https://help.webex.com/en-us/article/y6t52j/Manage-compliance-data>
- **B.** Webex relies on cryptographic erasure: when a space and its content are purged, the KMS deletes the per-space keys it manages. Because the ciphertext stored in the content service is unreadable without those keys, any residual copies in backups or caches become permanently unrecoverable. Reference: <https://www.cisco.com/c/dam/en/us/td/docs/voice_ip_comm/cloudCollaboration/spark/esp/cisco-spark-security-white-paper.pdf>
- **C.** Keys are not exported to the Identity Service. Compliance Officers access content through the compliance/eDiscovery service while the space exists; purging removes both ciphertext and keys. Reference: <https://help.webex.com/en-us/article/y6t52j/Manage-compliance-data>
- **D.** After a compliance purge the KMS no longer issues the deleted space's key to anyone. Any local cached ciphertext on clients becomes unreadable once the key is destroyed. Reference: <https://www.cisco.com/c/dam/en/us/td/docs/voice_ip_comm/cloudCollaboration/spark/esp/cisco-spark-security-white-paper.pdf>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-820%200dd647fb%5D%20A%20compliance%20officer%20purges%20a%20space%20and%20all%20of%20its%20messages%20&exam=300-820&question=0dd647fb>)

</details>

## <a id="q-fc89d878"></a>Question 2 · ID fc89d878

*Domain: Suite and Devices Management*

A site reports that 25 Cisco Room Series devices intermittently drop registration in Control Hub during WAN congestion, even though calls already in progress continue with good audio and video. The enterprise WAN QoS policy classifies and prioritizes EF and AF41/AF42 only. Which adjustment most directly stabilizes endpoint registration during congestion?

- **A.** Disable the device's persistent WebSocket and rely on SIP REGISTER refreshes for cloud presence.
- **B.** Re-mark all RoomOS traffic to EF on the WAN edge so signaling shares the voice priority queue.
- **C.** Lower xConfiguration Conference MaxReceiveCallRate so that media leaves more headroom for signaling on the same DSCP class.
- **D.** Add a class to the WAN QoS policy that matches DSCP CS3 and reserves bandwidth for Webex signaling traffic.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Webex cloud-registered devices use a persistent outbound WebSocket for control-plane connectivity; SIP REGISTER does not replace this and cannot be disabled on a cloud-registered RoomOS device. Reference: <https://help.webex.com/en-us/article/WBX000028782/Network-Requirements-for-Webex-Services>
- **B.** Collapsing signaling into the strict-priority EF queue can starve voice during signaling bursts and violates the DiffServ PHB model that reserves EF for inelastic real-time media. Cisco recommends a separate signaling class. Reference: <https://www.cisco.com/c/dam/en/us/td/docs/solutions/CVD/Collaboration/AltDesigns/BWM-Wbx.pdf>
- **C.** Reducing the per-call media rate does not change the DSCP class signaling uses; signaling is marked CS3 and is unaffected by the media rate cap. Reference: <https://roomos.cisco.com/xapi/Configuration.Conference.MaxReceiveCallRate/>
- **D.** RoomOS marks call signaling and the persistent xAPI/WebSocket connection to Webex with DSCP CS3 (24) by default via xConfiguration Network QoS Diffserv Signalling. If the WAN policy does not classify CS3, signaling shares the best-effort class and is dropped during congestion, causing the device to lose its registration WebSocket while in-progress media in EF/AF42 survives. Reference: <https://roomos.cisco.com/xapi/Configuration.Network%5Bn%5D.QoS.Diffserv.Signalling/>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-820%20fc89d878%5D%20A%20site%20reports%20that%2025%20Cisco%20Room%20Series%20devices%20intermitten&exam=300-820&question=fc89d878>)

</details>

## <a id="q-2addeed5"></a>Question 3 · ID 2addeed5

*Domain: Suite and Devices Configuration*

An engineer is consolidating all Webex Calling-specific SBC parameters (TLS profile, SRTP crypto suite, SIP profile for Contact rewrite, signaling/media source interface, registrar settings) on an IOS-XE Local Gateway so that they apply only to dial-peers belonging to the Webex Calling trunk, without bleeding into a separate ITSP trunk on the same SBC. Which IOS-XE construct is designed for this purpose?

- **A.** Configure a 'voice class tenant 100' and reference it from each Webex-facing dial-peer.
- **B.** Use 'voice register pool' to group the Webex trunk parameters under SCCP registration.
- **C.** Place the Webex parameters under a 'translation-rule' applied to each Webex dial-peer.
- **D.** Configure all Webex parameters globally under 'voice service voip &gt; sip' so they apply to every dial-peer.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Cisco documents 'voice class tenant' as the recommended method to group per-trunk SIP settings on a multi-trunk SBC. The tenant block holds tls-profile, srtp-crypto, sip-profile, bind source-interface, registrar, and other parameters, and is invoked with 'voice-class sip tenant &lt;tag&gt;' on each dial-peer, isolating Webex Calling settings from other trunks. Reference: <https://help.webex.com/en-us/article/jr1i3r/Configure-Local-Gateway-on-Cisco-IOS-XE-for-Webex-Calling>
- **B.** 'voice register pool' configures SIP phone registration on a CME/SRST gateway and is unrelated to per-trunk SBC parameter grouping.
- **C.** Translation rules manipulate called/calling numbers; they cannot carry tls-profile, srtp-crypto, sip-profile, or registrar settings. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/voice/cube/configuration/cube-book/voi-cube-overview.html>
- **D.** Global 'voice service voip &gt; sip' settings apply to every SIP trunk on the SBC, which is the opposite of what is needed when isolating Webex Calling settings from a separate ITSP trunk. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/voice/cube/configuration/cube-book/voi-cube-overview.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-820%202addeed5%5D%20An%20engineer%20is%20consolidating%20all%20Webex%20Calling-specific%20SBC%20&exam=300-820&question=2addeed5>)

</details>

## <a id="q-acbd9e02"></a>Question 4 · ID acbd9e02

*Domain: APIs and Programmability*

An installer must bring 50 new Cisco Desk Mini devices online in a branch site. The administrator wants to pre-create all 50 workspaces in Control Hub and issue activation codes in bulk, rather than creating each workspace one-by-one in the UI. Which Control Hub capability meets this requirement?

- **A.** Use the CSV bulk import on the Workspaces page in Control Hub to create the workspaces and generate activation codes in a single operation.
- **B.** Generate a single shared activation code in Control Hub and reuse it on all 50 Desk Minis.
- **C.** Plug each Desk Mini into the network and let it self-register using the device's serial-number-derived activation code.
- **D.** Use the BAT .tar import under Upgrades &amp; Migrations to create the workspaces from a CUCM export.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Control Hub Workspaces supports a CSV bulk import: the administrator downloads a template, populates workspace names, types, locations, and calling settings, and uploads the file. Control Hub creates the workspaces and issues 16-digit activation codes in bulk, which can then be exported to the installer. Reference: <https://help.webex.com/en-us/article/nl4u3jt/Add-multiple-workspaces-in-Control-Hub>
- **B.** Activation codes in Control Hub are one-time-use credentials tied to a single workspace or user; they cannot be reused across multiple devices. Bulk onboarding requires bulk workspace creation. Reference: <https://help.webex.com/en-us/article/yepu1n/Activation-codes-for-Webex-Calling-and-cloud-registered-Cisco-collaboration>
- **C.** Cloud onboarding of RoomOS devices requires an explicit 16-digit activation code generated by Control Hub for a specific workspace or user; the device does not derive its own activation credential from its serial number. Reference: <https://help.webex.com/en-us/article/nh72rxq/Register-Cisco-collaboration-devices-to-Webex-with-an-activation-code>
- **D.** The BAT .tar import is for migrating Unified CM user/phone data into Webex Calling, not for creating Workspaces and activation codes for new cloud-registered devices. Reference: <https://help.webex.com/en-us/article/x974bd/Migrate-Unified-CM-data-to-Webex-Calling>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-820%20acbd9e02%5D%20An%20installer%20must%20bring%2050%20new%20Cisco%20Desk%20Mini%20devices%20onlin&exam=300-820&question=acbd9e02>)

</details>

## <a id="q-7873df0c"></a>Question 5 · ID 7873df0c

*Domain: Suite and Device Administration*

A Webex App user invokes the AI Assistant inside a busy persistent space and asks it to summarize unread messages. The user is concerned the summary will be visible to other space members. How does the AI Assistant deliver the summary?

- **A.** The summary is written to the user's personal space ('Notes to self') automatically.
- **B.** The summary is emailed to the requesting user and removed from the Webex App after one hour.
- **C.** The summary is posted as a system message in the space so all participants share the same context.
- **D.** The summary is shown only to the requesting user in a private AI Assistant panel and is not posted into the space.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** AI Assistant responses are not auto-posted to the user's personal space; they appear within the AI Assistant interface in the originating space. Reference: <https://help.webex.com/en-us/article/k7jpm2/Webex-App-%7C-Use-the-Cisco-AI-Assistant>
- **B.** Webex AI Assistant does not deliver message summaries via email; the response is rendered in-app in the AI Assistant pane. Reference: <https://help.webex.com/en-us/article/k7jpm2/Webex-App-%7C-Use-the-Cisco-AI-Assistant>
- **C.** Summaries generated by the AI Assistant are private to the requesting user and are not injected as messages into the persistent space. Reference: <https://help.webex.com/en-us/article/n4npbeb/Cisco-AI-Assistant-in-Webex>
- **D.** Webex AI Assistant message summaries are delivered privately to the requesting user in the AI Assistant pane within the Webex App; the summary is never posted as a message in the space and is not visible to other members. Reference: <https://help.webex.com/en-us/article/k7jpm2/Webex-App-%7C-Use-the-Cisco-AI-Assistant>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-820%207873df0c%5D%20A%20Webex%20App%20user%20invokes%20the%20AI%20Assistant%20inside%20a%20busy%20pers&exam=300-820&question=7873df0c>)

</details>

## <a id="q-b23e2921"></a>Question 6 · ID b23e2921

*Domain: Suite and Devices Configuration*

A user whose home location is 'Paris' signs in to a Hot desking workspace located in the 'Frankfurt' Webex Calling location. From the Cisco Desk Mini, the user dials the local emergency number. Which statement correctly describes how Webex Calling handles emergency call routing for this call?

- **A.** The call uses the GPS location reported by the user's Webex App on their mobile phone.
- **B.** The call uses the Frankfurt workspace's emergency location, ELIN, and PSAP routing, not the user's Paris home location.
- **C.** The call is blocked at sign-in until the user updates their home location in Control Hub to match Frankfurt.
- **D.** The call uses the Paris home location settings because the active calling identity is the user's personal subscription.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Hot desk emergency routing relies on the workspace's configured emergency address in Control Hub, not on Webex App mobile telemetry. Reference: <https://help.webex.com/en-us/article/y07kf3/Configure-Enhanced-Emergency-Calling-for-Webex-Calling>
- **B.** Emergency calls from a hot desk are routed using the workspace's physical location settings (emergency call routing, ELIN/ERL), because the device's true location is the workspace, not the user's home. This is fundamental to Webex Calling emergency compliance. Reference: <https://help.webex.com/en-us/article/y07kf3/Configure-Enhanced-Emergency-Calling-for-Webex-Calling>
- **C.** Webex Calling does not block emergency calls based on home-location mismatch; the workspace location is used automatically. Reference: <https://help.webex.com/en-us/article/n7day0e/Hot-desking-on-Webex-Devices>
- **D.** Although the calling identity is the user's, emergency calls always egress using the device's physical location to direct the PSAP correctly. Routing by home location would dispatch responders to the wrong country. Reference: <https://help.webex.com/en-us/article/y07kf3/Configure-Enhanced-Emergency-Calling-for-Webex-Calling>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-820%20b23e2921%5D%20A%20user%20whose%20home%20location%20is%20'Paris'%20signs%20in%20to%20a%20Hot%20desk&exam=300-820&question=b23e2921>)

</details>

## <a id="q-c8dc23fb"></a>Question 7 · ID c8dc23fb

*Domain: Suite and Devices Management*

Users in the 'Cincinnati' Webex Calling location report that dialing 411 for directory assistance is rejected by the system before the call leaves the cloud. The location uses Cisco Calling Plan, and Outgoing Calling Permissions show Toll-Free = Allow and National = Allow. Which configuration change correctly enables 411?

- **A.** Add a translation pattern in Cincinnati that rewrites 411 to a 10-digit directory assistance number before routing.
- **B.** Set the 'Chargeable Directory Assistance' call type to Allow in the location's Outgoing Calling Permissions.
- **C.** Create a route group containing the Cisco Calling Plan trunk and assign it to handle N11 dialing for the location.
- **D.** Disable Outbound Premium Services I and II so 411 is no longer classified as a premium-blocked number.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Rewriting 411 hides the call type and is unnecessary; the call type model already classifies 411 as Chargeable Directory Assistance. The correct action is to permit the call type, not to rewrite the digits. Reference: <https://help.webex.com/en-us/article/nib9o6h/Translation-patterns-in-Control-Hub>
- **B.** Webex Calling treats N11 directory assistance (411) as the 'Chargeable Directory Assistance' call type, which is enforced independently of Toll-Free, National, or Local. The block occurs in the cloud before the call is presented to the PSTN trunk. Setting that call type to Allow at the location, or overriding it per user, lets 411 calls complete. Reference: <https://help.webex.com/en-us/article/nzlfx0r/Outgoing-Calling-Permissions-for-a-location-or-user>
- **C.** Cisco Calling Plan does not require a customer-built route group, and N11 routing is governed by the call type permission, not by a custom route group. Reference: <https://help.webex.com/en-us/article/n67hbjv/Get-started-with-the-Cisco-Calling-Plan>
- **D.** Premium Services I and II cover 1-900-class premium numbers, not N11 directory assistance; changing them does not affect how 411 is classified or routed. Reference: <https://help.webex.com/en-us/article/nzlfx0r/Outgoing-Calling-Permissions-for-a-location-or-user>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-820%20c8dc23fb%5D%20Users%20in%20the%20'Cincinnati'%20Webex%20Calling%20location%20report%20that&exam=300-820&question=c8dc23fb>)

</details>

## <a id="q-ccf0bf5b"></a>Question 8 · ID ccf0bf5b

*Domain: Cloud Management*

A customer plans to provision 5,000 users to Webex via the Webex Enterprise App in Microsoft Entra ID. The licensing team currently has only Microsoft Entra ID Free for all users. Before turning on automatic provisioning, what licensing prerequisite must be satisfied?

- **A.** Each user must hold a Microsoft 365 E5 license so that the SCIM bearer token can be issued by Microsoft Graph.
- **B.** At least one Microsoft Entra ID P1 license must be assigned to cover automatic SCIM provisioning of enterprise applications.
- **C.** Each user must have an Office 365 F3 license so Entra ID can read the userPrincipalName attribute.
- **D.** A Conditional Access P2 license must be assigned to the service principal so the Webex Enterprise App can call back into Entra ID.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** E5 is not a prerequisite for SCIM provisioning; the bearer token used in the Provisioning blade is issued by Webex (Control Hub), not Microsoft Graph. Reference: <https://learn.microsoft.com/en-us/entra/identity/saas-apps/cisco-webex-provisioning-tutorial>
- **B.** Automatic user provisioning to non-Microsoft SaaS applications via the Entra ID provisioning service requires Microsoft Entra ID P1 (or higher). With only Entra ID Free, the Provisioning blade cannot be configured for automatic mode. Reference: <https://learn.microsoft.com/en-us/entra/identity/app-provisioning/user-provisioning>
- **C.** Reading directory attributes such as userPrincipalName is included in Entra ID Free; F3 is unrelated to SCIM provisioning entitlements. Reference: <https://learn.microsoft.com/en-us/entra/fundamentals/whatis>
- **D.** SCIM gallery apps push from Entra ID to the SaaS app; they do not require Conditional Access P2 for the service principal, and P2 covers risk-based Conditional Access, not provisioning. Reference: <https://learn.microsoft.com/en-us/entra/identity/conditional-access/overview>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-820%20ccf0bf5b%5D%20A%20customer%20plans%20to%20provision%205%2C000%20users%20to%20Webex%20via%20the%20W&exam=300-820&question=ccf0bf5b>)

</details>

## <a id="q-61a37e5f"></a>Question 9 · ID 61a37e5f

*Domain: Suite and Devices Configuration*

An organizer schedules a Webex Personal Room meeting and invites the 'Boardroom-12' resource mailbox in Microsoft 365. The Boardroom-12 Room Series device shows the invite in Control Hub's workspace meeting list but the green OBTP join button never appears on the device's touch panel. Which configuration step is most likely missing?

- **A.** The organizer must add '@<!-- -->webex' to the meeting body even when a Personal Room URL is already attached.
- **B.** The Room Series device must be re-registered to Cisco TMS to receive OBTP push notifications.
- **C.** In the Boardroom-12 Workspace, the Calendar service is not toggled on with the room's resource mailbox email.
- **D.** The Microsoft Exchange Calendar Connector must be deployed on Expressway-C and registered to Control Hub.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Hybrid Calendar generates OBTP when it can parse a recognized Webex join address (Personal Room URL, SIP URI, or supported keyword) in the invite; the @<!-- -->webex keyword is one option, not a mandatory token when the URL is already present. Reference: <https://help.webex.com/en-us/article/niqovwv/Use-the-meet-and-webex-keywords-to-schedule-meetings>
- **B.** Cloud-registered Room Series devices receive OBTP directly from the Webex cloud via Hybrid Calendar; TMS is only required for CUCM-registered endpoints in the legacy OBTP topology. Reference: <https://www.cisco.com/c/en/us/td/docs/voice_ip_comm/cloudCollaboration/spark/hybridservices/calendarservice/cmgt_b_deploy-spark-hybrid-calendar-service/cmgt_b_deploy-spark-hybrid-calendar-service_preface_01.html>
- **C.** For OBTP on a cloud-registered Room Series device, the workspace must have Calendar toggled on under Scheduling, the calendar provider selected, and the room's resource mailbox email entered. Without this link, Hybrid Calendar cannot associate the invitation with the device and no OBTP button is generated. Reference: <https://www.cisco.com/c/en/us/td/docs/voice_ip_comm/cloudCollaboration/spark/hybridservices/calendarservice/cmgt_b_deploy-spark-hybrid-calendar-service/cmgt_b_deploy-spark-hybrid-calendar-service_chapter_0111.html>
- **D.** The Expressway Calendar Connector is needed only for on-premises Exchange deployments. With a Microsoft 365 cloud mailbox, the cloud-based Hybrid Calendar uses Microsoft Graph directly and does not require an Expressway connector. Reference: <https://www.cisco.com/c/en/us/td/docs/voice_ip_comm/cloudCollaboration/spark/hybridservices/calendarservice/cmgt_b_deploy-spark-hybrid-calendar-service/cmgt_b_deploy-spark-hybrid-calendar-service_preface_01.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-820%2061a37e5f%5D%20An%20organizer%20schedules%20a%20Webex%20Personal%20Room%20meeting%20and%20inv&exam=300-820&question=61a37e5f>)

</details>

## <a id="q-7bd82e14"></a>Question 10 · ID 7bd82e14

*Domain: Hybrid and Migration to the Cloud*

A Cloud-Connected UC customer has just completed porting a block of DIDs (+1-408-555-02XX) from the legacy carrier serving CUCM to the Cisco Calling Plan that supports the 'San Jose' Webex Calling location. After the port completes, the administrator must make these numbers available so they can be assigned as primary numbers to migrated users. Which step accomplishes this in Control Hub?

- **A.** Configure a translation pattern in the San Jose location that maps the +1-408-555-02XX range to each user's extension.
- **B.** On the Local Gateway, add a voice translation-rule mapping the +1-408-555-02XX range to internal extensions and reload the dial-peer.
- **C.** Import the BAT .tar again so the 'Migrate Unified CM to Webex Calling' wizard re-discovers the numbers and adds them to the location.
- **D.** Under Calling &gt; Numbers, add the ported range to the San Jose location so the numbers appear in the location's available number pool.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Translation patterns rewrite digits during call routing; they do not register DIDs to a location. The number range must first exist in the location's pool. Reference: <https://help.webex.com/en-us/article/nib9o6h/Translation-patterns-for-outbound-calls>
- **B.** With Cisco Calling Plan as the PSTN connection, there is no Local Gateway in the call path; even with a Local Gateway, the gateway does not register the DID range with Webex Calling - that is a Control Hub configuration. Reference: <https://help.webex.com/en-us/article/e2t0by/Manage-phone-numbers-in-Control-Hub>
- **C.** Re-importing the BAT file does not bring carrier-ported numbers into Webex Calling; numbers are managed under Calling &gt; Numbers, separately from the migration wizard's user/device import. Reference: <https://help.webex.com/en-us/article/x974bd/Migrate-Unified-CM-data-to-Webex-Calling>
- **D.** Numbers must be added to a specific location before they can be assigned to users, workspaces, or features. After the port, the administrator adds the +1-408-555-02XX range to the San Jose location under Calling &gt; Numbers, after which migration tooling or manual assignment can attach a DID to each user. Reference: <https://help.webex.com/en-us/article/e2t0by/Manage-phone-numbers-in-Control-Hub>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-820%207bd82e14%5D%20A%20Cloud-Connected%20UC%20customer%20has%20just%20completed%20porting%20a%20b&exam=300-820&question=7bd82e14>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Cisco. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← Cisco exams](../README.md) · [All exams](../../README.md)
