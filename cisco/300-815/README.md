[← Cisco exams](../README.md) · [All exams](../../README.md)

# Cisco 300-815: CLACC – Adv Call Control On-Prem — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [10 more free questions and the full practice exam](<https://nex-arc-learning.com/cisco/300-815>)

## <a id="q-12e7d52f"></a>Question 1 · ID 12e7d52f

*Domain: Session Border Controller and Voice Gateway Technologies*

While investigating a DTMF interoperability complaint, an engineer needs to see the actual DTMF capabilities that the inbound and outbound dial-peers exchange at the call control API layer on Cisco Unified Border Element during call setup, so that mismatches can be identified before SDP is even sent. Which debug command provides this leg-to-leg capability matching view?

- **A.** debug ccsip dtmf
- **B.** debug voip rtp session named-event
- **C.** debug voip ccapi inout
- **D.** debug voice ccapi error

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** No 'debug ccsip dtmf' command exists on CUBE; DTMF-related signalling is observed with 'debug ccsip messages' (for SIP NOTIFY/INFO/KPML bodies), and capability matching is observed via the CCAPI debugs. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/voice/cube/configuration/cube-book.html>
- **B.** 'debug voip rtp session named-event' shows live RFC 2833 telephone-event packets on the RTP stream once media is active; it does not display dial-peer capability matching at call setup. Reference: <https://www.cisco.com/c/en/us/support/docs/unified-communications/unified-border-element/200412-DTMF-Relay-and-Interworking-on-CUBE.html>
- **C.** 'debug voip ccapi inout' prints the call control API messages including the DTMF capability sets passed between the inbound and outbound call legs, allowing the engineer to confirm what each peer offered (for example, rtp-nte, sip-notify, sip-kpml, h245-signal) before SDP exchange completes. Reference: <https://www.cisco.com/c/en/us/support/docs/voice/h323/14081-voip-debugcalls.html>
- **D.** 'debug voice ccapi error' logs only error-level events from the call control API and does not output the per-leg DTMF capability information needed to spot a mismatch during setup. Reference: <https://www.cisco.com/c/en/us/support/docs/voice/h323/14081-voip-debugcalls.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-815%2012e7d52f%5D%20While%20investigating%20a%20DTMF%20interoperability%20complaint%2C%20an%20en&exam=300-815&question=12e7d52f>)

</details>

## <a id="q-79064601"></a>Question 2 · ID 79064601

*Domain: Session Border Controller and Voice Gateway Technologies*

On a Cisco Unified Border Element configured for Delayed Offer to Early Offer conversion toward an ITSP, an engineer needs to confirm, without placing a test call, that a specific outbound dial peer will generate Early Offer using its own codec list. Which command output displays the configured early-offer mode for that dial peer?

- **A.** show voip rtp connections
- **B.** show dial-peer voice &lt;tag&gt;
- **C.** show call active voice brief
- **D.** show sip-ua status

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** This command shows the active RTP media streams currently anchored on CUBE, including IP, ports, and SSRC. It does not display dial-peer EO configuration. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/voice/vcr4/vcr4-cr-book/vcr-s9.html>
- **B.** The show dial-peer voice &lt;tag&gt; output includes the per-dial-peer SIP voice-class settings, including the early-offer mode (for example, 'Early-Offer enable type=forced renegotiate'). It is the standard verification command for confirming a dial peer's EO configuration before sending a call. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/voice/cube/configuration/cube-book/voi-cube-do-eo.html>
- **C.** show call active voice brief lists in-progress calls and their codec, dial-peer, and duration information; it does not report the configured early-offer mode of a dial peer. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/voice/vcr4/vcr4-cr-book/vcr-s2.html>
- **D.** show sip-ua status displays the UDP/TCP/TLS SIP listener status and transport state of the SIP user agent, not the per-dial-peer EO mode. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/voice/vcr4/vcr4-cr-book/vcr-s8.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-815%2079064601%5D%20On%20a%20Cisco%20Unified%20Border%20Element%20configured%20for%20Delayed%20Off&exam=300-815&question=79064601>)

</details>

## <a id="q-9560147f"></a>Question 3 · ID 9560147f

*Domain: Advanced Call Control*

An administrator has assigned a Recording Profile to a line and enabled Automatic Call Recording, but has left the 'Built In Bridge' setting on the phone configuration page at its default value of 'Default'. Where does Cisco Unified Communications Manager look to determine the effective BIB state for that phone?

- **A.** The 'Built In Bridge' field on the Common Phone Profile assigned to the device
- **B.** The clusterwide 'Built-in Bridge' service parameter under the Cisco CallManager service
- **C.** The 'Built In Bridge' enterprise parameter in the Cisco Unified CM Administration enterprise parameter list
- **D.** The 'Recording Media Source' field on the directory number assigned to the line

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Common Phone Profiles control parameters such as background image, DND, and feature control policy, but they do not contain a Built In Bridge field; the cluster default for BIB is controlled at the service-parameter level, not in the Common Phone Profile.
- **B.** When the device-level Built In Bridge field is set to Default, Cisco UCM applies the value of the clusterwide 'Built-in Bridge' service parameter under the Cisco CallManager service; setting that parameter to On enables BIB for every phone whose device-level setting remains at Default. Reference: <https://www.cisco.com/c/en/us/td/docs/voice_ip_comm/cucm/admin/cucm_b_feature-configuration-guide-for-15/cucm_mp_r53f7ff4_00_recording-12-0.html>
- **C.** BIB is not represented as an Enterprise Parameter; its cluster default is exposed only as a Cisco CallManager service parameter, so the enterprise parameter page would not be consulted. Reference: <https://www.cisco.com/c/en/us/td/docs/voice_ip_comm/cucm/admin/cucm_b_feature-configuration-guide-for-15/cucm_mp_r53f7ff4_00_recording-12-0.html>
- **D.** Recording Media Source selects between Gateway Preferred and Phone Preferred when both options are available; it does not provide the effective BIB enable/disable state when the device-level value is left as Default. Reference: <https://www.cisco.com/c/en/us/td/docs/voice_ip_comm/cucm/admin/cucm_b_feature-configuration-guide-for-15/cucm_mp_r53f7ff4_00_recording-12-0.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-815%209560147f%5D%20An%20administrator%20has%20assigned%20a%20Recording%20Profile%20to%20a%20line%20&exam=300-815&question=9560147f>)

</details>

## <a id="q-219e9e49"></a>Question 4 · ID 219e9e49

*Domain: Signaling and Media Protocols*

On a Cisco UCME router acting as the refresher (UAC) for an established SIP call with Session-Expires negotiated to 1800 seconds, at what point during the interval does UCME normally send the session refresh request to keep the dialog alive?

- **A.** Only when the non-refresher solicits a refresh by sending an in-dialog OPTIONS message
- **B.** At one half of the negotiated Session-Expires interval (approximately 900 seconds after the last refresh)
- **C.** At three quarters of the negotiated Session-Expires interval, immediately before expiry
- **D.** Exactly 32 seconds before the Session-Expires interval elapses

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Session timer refreshes are driven by the refresher's local timer, not by OPTIONS solicitation from the peer; OPTIONS keepalives are a separate mechanism used between SIP user agents and are not part of RFC 4028 refresh signaling.
- **B.** RFC 4028 requires the refresher to transmit a session refresh request before the Session-Expires interval elapses; Cisco IOS implementations schedule the refresh at one half of the negotiated value so that, with a 1800-second timer, the UAC sends an UPDATE or re-INVITE every 900 seconds. Reference: <https://www.rfc-editor.org/rfc/rfc4028#section-7>
- **C.** Sending the refresh at 75% of the interval risks the request being lost in transit with no opportunity for retransmission before the non-refresher tears the call down; RFC 4028 and Cisco IOS use the half-interval point for that reason. Reference: <https://www.rfc-editor.org/rfc/rfc4028#section-10>
- **D.** The 32-second figure is the SIP Timer F (transaction timeout) value and is unrelated to session-timer refresh scheduling; refreshes occur at half the interval, not 32 seconds before expiry. Reference: <https://datatracker.ietf.org/doc/html/rfc4028>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-815%20219e9e49%5D%20On%20a%20Cisco%20UCME%20router%20acting%20as%20the%20refresher%20(UAC)%20for%20an%20&exam=300-815&question=219e9e49>)

</details>

## <a id="q-9565ea1c"></a>Question 5 · ID 9565ea1c

*Domain: Advanced Call Control*

An engineer brings a new XMF-based recording application online and points it at a Cisco Unified Border Element that already has the XMF/WSAPI provider enabled. Which message must the recording application send first so that CUBE will subsequently deliver call events and accept media-forking requests from that application?

- **A.** SIP SUBSCRIBE with Event: dialog, so that CUBE notifies the application of every call on the gateway
- **B.** RequestXmfConnectionMediaForking, which simultaneously registers the application and forks the first active call
- **C.** HTTP POST containing a RequestXmfProbing keepalive frame to confirm reachability before registration
- **D.** RequestXmfRegister, which registers the application as an XMF client with the gateway and establishes the provider session

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** XMF is a Cisco Unified Communications Gateway Services API that runs over WSAPI (SOAP/HTTP), not over SIP SUBSCRIBE/NOTIFY; CUBE does not deliver XMF events in response to a dialog subscription. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/voice/cube/ios-xe/config/ios-xe-book/m_voi-cube-uc-gateway-services.html>
- **B.** RequestXmfConnectionMediaForking forks an already-known connection on an already-registered provider; sending it before RequestXmfRegister fails because the gateway has no provider context for the requesting application. Reference: <https://www.cisco.com/c/en/us/td/docs/voice_ip_comm/cucme/CUCIS_API/CUCIS_API_Guide/CUCISA_OVR.html>
- **C.** Probing/keepalive frames are exchanged after a provider session is established to monitor liveness; they do not create the provider context and cannot replace the initial RequestXmfRegister. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/voice/cube/configuration/cube-book/voi-cube-uc-gateway-services.html>
- **D.** Before CUBE will deliver any NotifyCallData events or honour any RequestXmfConnectionMediaForking calls, the recording application must register itself as an XMF client by sending a RequestXmfRegister message; CUBE replies with a ResponseXmfRegister that contains a providerId used in subsequent messages. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/voice/cube/configuration/cube-book/voi-cube-uc-gateway-services.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-815%209565ea1c%5D%20An%20engineer%20brings%20a%20new%20XMF-based%20recording%20application%20onl&exam=300-815&question=9565ea1c>)

</details>

## <a id="q-3a05dfb3"></a>Question 6 · ID 3a05dfb3

*Domain: Supplemental Features and Security*

An engineer must enable BLF speed dial presence reporting across two Cisco Unified Communications Manager clusters connected by an intercluster SIP trunk. On the cluster whose directory numbers are being monitored by phones in the remote cluster, which configuration allows the cluster to honour the incoming SIP SUBSCRIBE messages from the remote cluster?

- **A.** Enable 'Accept Presence Subscription' in the SIP trunk security profile applied to the intercluster SIP trunk.
- **B.** Set the 'Default Inter-Presence Group Subscription' Cisco CallManager service parameter to 'Disallow Subscription' so only intercluster trunks can subscribe.
- **C.** Add the SUBSCRIBE Calling Search Space to the intercluster SIP trunk and enable 'Accept Out-of-Dialog REFER'.
- **D.** Place the monitored DNs in a BLF Presence Group whose name matches the BLF Presence Group of the watcher phones.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** 'Accept Presence Subscription' on the SIP trunk security profile authorises the local cluster to accept incoming SUBSCRIBE messages for BLF presence from the trunk peer; without it, the inbound subscriptions are rejected and remote watchers cannot see line state. Reference: <https://www.cisco.com/c/en/us/td/docs/voice_ip_comm/cucm/admin/cucm_b_feature-configuration-guide-for-15/cucm_mp_bb2a18b6_00_blf-presence-12-0.html>
- **B.** 'Disallow Subscription' blocks BLF subscriptions between presence groups by default; it does not selectively allow trunks, and choosing this value would actually prevent the desired presence reporting. Reference: <https://www.cisco.com/c/en/us/td/docs/voice_ip_comm/cucm/admin/cucm_b_feature-configuration-guide-for-15/cucm_mp_bb2a18b6_00_blf-presence-12-0.html>
- **C.** The SUBSCRIBE CSS on a trunk controls where outbound subscriptions are routed (used on the watcher cluster), and 'Accept Out-of-Dialog REFER' is for call transfer; neither setting authorises the cluster to honour inbound presence subscriptions. Reference: <https://www.cisco.com/c/en/us/td/docs/voice_ip_comm/cucm/admin/cucm_b_feature-configuration-guide-for-15/cucm_mp_bb2a18b6_00_blf-presence-12-0.html>
- **D.** BLF presence group permissions are evaluated by inter-presence-group permissions, not by name matching across clusters; the trunk must first be authorised to accept the inbound SUBSCRIBE before any presence-group lookup occurs. Reference: <https://www.cisco.com/c/en/us/td/docs/voice_ip_comm/cucm/admin/cucm_b_feature-configuration-guide-for-15/cucm_mp_bb2a18b6_00_blf-presence-12-0.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-815%203a05dfb3%5D%20An%20engineer%20must%20enable%20BLF%20speed%20dial%20presence%20reporting%20ac&exam=300-815&question=3a05dfb3>)

</details>

## <a id="q-e8bc88ba"></a>Question 7 · ID e8bc88ba

*Domain: Supplemental Features and Security*

A Cisco IP Phone 8841 is assigned a Phone Security Profile with Device Security Mode of Encrypted. During the TLS handshake on port 5061 the phone must validate the certificate presented by the Cisco Unified Communications Manager subscriber. Which file installed on the phone allows it to trust that CallManager certificate?

- **A.** The CTL file alone, which is loaded by the phone from the CTL Provider service and contains only SAST signer certificates
- **B.** The Initial Trust List (ITL) file downloaded from the TFTP service and signed by the CallManager certificate or the ITLRecovery certificate
- **C.** The Manufacturer Installed Certificate (MIC) that is pre-loaded by Cisco in the phone hardware at the factory
- **D.** The Locally Significant Certificate (LSC) generated by CAPF and installed on the phone after a successful CAPF dialog

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** On modern clusters the CTL file lists SAST signers used to sign the ITL, but it is the ITL (not the CTL) that contains the CallManager service certificate the phone uses to validate the TLS server identity. Reference: <https://www.cisco.com/c/en/us/td/docs/voice_ip_comm/cucm/security/15_0/cucm_b_security-guide-release-15/cucm_m_certificates.html>
- **B.** After mixed mode (or default security) is established, the TFTP service builds an ITL file that contains the CallManager, CAPF, and TVS certificates and signs it with the CallManager (or ITLRecovery) key. The phone downloads the ITL during boot and uses it to validate the TLS certificate presented by UCM when an Encrypted Phone Security Profile is in use. Reference: <https://www.cisco.com/c/en/us/td/docs/voice_ip_comm/cucm/security/15_0/cucm_b_security-guide-release-15/cucm_m_default-security-setup_su2_reorg.html>
- **C.** The MIC is the phone's own identity certificate and is presented to UCM by the phone; it does not contain or vouch for the CallManager service certificate that UCM presents back to the phone. Reference: <https://www.cisco.com/c/en/us/td/docs/voice_ip_comm/cucm/security/15_0/cucm_b_security-guide-release-15/cucm_m_certificate-authority-proxy-function_su2_reorg.html>
- **D.** The LSC is also a phone identity certificate used to authenticate the phone to UCM; it does not list the trusted UCM service certificates that the phone needs in order to validate the server side of the TLS handshake. Reference: <https://www.cisco.com/c/en/us/td/docs/voice_ip_comm/cucm/security/15_0/cucm_b_security-guide-release-15/cucm_m_certificate-authority-proxy-function_su2_reorg.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-815%20e8bc88ba%5D%20A%20Cisco%20IP%20Phone%208841%20is%20assigned%20a%20Phone%20Security%20Profile%20w&exam=300-815&question=e8bc88ba>)

</details>

## <a id="q-4ecbc3d2"></a>Question 8 · ID 4ecbc3d2

*Domain: Session Border Controller and Voice Gateway Technologies*

On Cisco Unified Border Element, an engineer needs a SIP profile to remove the 'a=sendonly' attribute from the SDP of 200 OK responses that CUBE sends back to an ITSP after a held call resumes. The current rule on the outbound dial peer reads 'request INVITE sdp-header Audio-Attribute modify a=sendonly a=sendrecv', but VoIP Trace shows the 200 OK still contains a=sendonly. What change to the SIP profile makes the modification take effect?

- **A.** Replace the 'modify' action with 'remove' so the attribute line is deleted instead of changed
- **B.** Re-apply the existing SIP profile with the 'inbound' keyword on the outbound dial peer
- **C.** Change the rule to 'response 200 sdp-header Audio-Attribute modify a=sendonly a=sendrecv'
- **D.** Change the keyword 'sdp-header' to 'sip-header' so the Audio-Attribute is parsed as a SIP header

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Switching to remove only changes what happens to the attribute; it does not fix the fundamental problem that 'request INVITE' never matches a 200 OK response, so VoIP Trace would still show a=sendonly unchanged. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/voice/cube/ios-xe/config/ios-xe-book/m_voi-sip-param-mod.html>
- **B.** Adding the inbound keyword would cause the profile to act on incoming messages arriving from the ITSP, not on the outbound 200 OK CUBE is sending; the response would still be unmodified. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/voice/cube/ios-xe/config/ios-xe-book/m_voi-sip-param-mod.html>
- **C.** SIP profile rules match a specific SIP method or response code; 'request INVITE ...' only acts on outbound INVITEs, not on outbound 200 OK responses. To manipulate the SDP carried in a 200 OK answer, the rule must begin with 'response 200' (or 'response ANY') so it matches the response message that CUBE generates. Reference: <https://www.cisco.com/c/en/us/support/docs/unified-communications/unified-border-element/118825-technote-sip-00.html>
- **D.** a=sendonly lives in SDP, not in a SIP header; using sip-header would cause the rule to fail to match because Audio-Attribute is an SDP construct addressable only with sdp-header. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/voice/cube/ios-xe/config/ios-xe-book/m_voi-sip-param-mod.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-815%204ecbc3d2%5D%20On%20Cisco%20Unified%20Border%20Element%2C%20an%20engineer%20needs%20a%20SIP%20pro&exam=300-815&question=4ecbc3d2>)

</details>

## <a id="q-52f3dbb4"></a>Question 9 · ID 52f3dbb4

*Domain: Remote Connectivity and Business to Business Solutions*

Which protocol does the Cisco Expressway traversal zone use to enable H.323 firewall traversal between Expressway-C and Expressway-E?

- **A.** H.235 for signalling traversal and SRTP for media traversal
- **B.** Assent for signalling traversal and STUN for media traversal
- **C.** H.460.17 for both signalling and media traversal in a single TCP connection
- **D.** H.460.18 for signalling traversal and H.460.19 for media traversal

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** H.235 provides security/authentication for H.323 and SRTP encrypts media, but neither is the mechanism that establishes firewall traversal across the Expressway pair. Reference: <https://www.cisco.com/c/en/us/td/docs/voice_ip_comm/expressway/admin_guide/X14-0/exwy_b_cisco-expressway-administrator-guide/exwy_m_protocols.html>
- **B.** Assent is Cisco's proprietary protocol used for SIP (and optionally H.323) traversal between Expressways, not the standards-based H.323 method; STUN is used for client-side NAT discovery, not for the H.323 traversal-zone media path. Reference: <https://www.cisco.com/c/en/us/td/docs/voice_ip_comm/expressway/admin_guide/X14-0/exwy_b_cisco-expressway-administrator-guide/exwy_m_protocols.html>
- **C.** H.460.17 tunnels H.225/H.245 over a single TCP connection but is not the Expressway traversal-zone H.323 protocol; Expressway implements the H.460.18/.19 pair, where signalling and media use separate mechanisms. Reference: <https://www.cisco.com/c/en/us/td/docs/voice_ip_comm/expressway/admin_guide/X14-0/exwy_b_cisco-expressway-administrator-guide/exwy_m_firewall-traversal.html>
- **D.** Standards-based H.323 firewall traversal on Expressway uses H.460.18 to traverse H.225/H.245 signalling and H.460.19 to multiplex RTP/RTCP media through the firewall pinholes opened by the traversal client toward the traversal server. Reference: <https://www.cisco.com/c/en/us/td/docs/voice_ip_comm/expressway/admin_guide/X14-0/exwy_b_cisco-expressway-administrator-guide/exwy_m_firewall-traversal.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-815%2052f3dbb4%5D%20Which%20protocol%20does%20the%20Cisco%20Expressway%20traversal%20zone%20use%20&exam=300-815&question=52f3dbb4>)

</details>

## <a id="q-88d42457"></a>Question 10 · ID 88d42457

*Domain: Remote Connectivity and Business to Business Solutions*

A security audit of Cisco Expressway-E requires that administrative SSH access be permitted only from the internal management subnet 10.10.50.0/24 reaching the LAN1 interface, with all other SSH attempts dropped at the platform. Which configuration meets the requirement?

- **A.** Disable SSH access globally under System &gt; Administration and rely on serial console for management
- **B.** Add the management subnet to the Automated intrusion protection Exemptions list and leave SSH open on both interfaces
- **C.** Create a firewall rule on LAN1 that permits TCP 22 from 10.10.50.0/24 and a lower-priority rule that drops TCP 22 from any source on LAN1 and LAN2
- **D.** Configure HTTPS client certificate authentication and disable password-based SSH login

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Disabling SSH globally also prevents the approved management subnet from connecting and breaks the requirement that the management subnet must still have SSH access. Reference: <https://www.cisco.com/c/en/us/td/docs/voice_ip_comm/expressway/admin_guide/X14-3/exwy_b_cisco-expressway-administrator-guide-x143/exwy_m_network-and-system-settings-x143.html>
- **B.** The Exemptions list only prevents sources from being dynamically blocked by detection categories; it does not restrict which sources can reach TCP 22, so SSH remains open to the internet on LAN2. Reference: <https://www.cisco.com/c/en/us/td/docs/voice_ip_comm/expressway/admin_guide/X14-3/exwy_b_cisco-expressway-administrator-guide-x143/exwy_m_managing-security-x143.html>
- **C.** Expressway-E firewall rules under System &gt; Protection &gt; Firewall rules are evaluated in priority order on each interface. A higher-priority allow rule for TCP 22 from the management subnet on LAN1, combined with a lower-priority drop rule for TCP 22 from any source on both interfaces, achieves the required restriction without disabling SSH globally. Reference: <https://www.cisco.com/c/en/us/td/docs/voice_ip_comm/expressway/admin_guide/X14-3/exwy_b_cisco-expressway-administrator-guide-x143/exwy_m_managing-security-x143.html>
- **D.** Requiring client certificates for HTTPS does not control SSH reachability, and disabling password-based SSH still leaves the TCP 22 service exposed to any source that can route to the interfaces. Reference: <https://www.cisco.com/c/en/us/td/docs/voice_ip_comm/expressway/admin_guide/X14-3/exwy_b_cisco-expressway-administrator-guide-x143/exwy_m_network-and-system-settings-x143.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-815%2088d42457%5D%20A%20security%20audit%20of%20Cisco%20Expressway-E%20requires%20that%20adminis&exam=300-815&question=88d42457>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Cisco. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← Cisco exams](../README.md) · [All exams](../../README.md)
