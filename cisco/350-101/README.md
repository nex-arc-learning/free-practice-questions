[← Cisco exams](../README.md) · [All exams](../../README.md)

# Cisco 350-101: WLCOR – Wireless Core — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [10 more free questions and the full practice exam](<https://nex-arc-learning.com/cisco/350-101>)

## <a id="q-231a9201"></a>Question 1 · ID 231a9201

*Domain: Wireless Monitoring and Management*

Following an ISSU activation on a Catalyst 9800 pair, the engineer wants to make the new IOS-XE image the permanent running version so that subsequent reloads do not revert. Which command accomplishes this?

- **A.** install rollback to committed
- **B.** install commit
- **C.** write memory
- **D.** install abort

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** install rollback returns the controller to the previously committed image, which would undo the upgrade rather than finalize it. Reference: <https://www.cisco.com/c/en/us/support/docs/wireless/catalyst-9800-series-wireless-controllers/217900-upgrade-catalyst-9800-wireless-lan-contr.html>
- **B.** install commit finalizes the upgrade, making the activated image persistent across reloads; without it, the system will roll back to the previous image after the auto-abort timer expires. Reference: <https://www.cisco.com/c/en/us/support/docs/wireless/catalyst-9800-series-wireless-controllers/215550-hitless-software-upgrade-on-catalyst-980.html>
- **C.** write memory saves the running-configuration to startup-config but has no effect on which IOS-XE image is committed for future boots. Reference: <https://www.cisco.com/c/en/us/td/docs/wireless/controller/9800/17-9/config-guide/b_wl_17_9_cg/m_configuration_management.html>
- **D.** install abort cancels the in-progress upgrade and reverts the controller to the prior committed image, which is the opposite of the intended outcome. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ha/configuration/xe-17/ha-xe-17-book/ha-issu.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B350-101%20231a9201%5D%20Following%20an%20ISSU%20activation%20on%20a%20Catalyst%209800%20pair%2C%20the%20en&exam=350-101&question=231a9201>)

</details>

## <a id="q-331e3594"></a>Question 2 · ID 331e3594

*Domain: Wireless Network Operation*

A network engineer enabled 802.1X with WPA2-Enterprise on a Catalyst 9800 WLAN and pointed it to ISE. Clients authenticate successfully, but all users land in the default VLAN defined on the policy profile rather than the VLAN pushed by ISE. Which configuration change on the WLC resolves this?

- **A.** Change the WLAN Layer 2 security to WPA3-Personal SAE
- **B.** Disable fast SSID change on the WLAN profile
- **C.** Enable DHCP required on the policy profile
- **D.** Enable AAA override on the policy profile

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Switching to WPA3-Personal removes 802.1X entirely and breaks RADIUS-based authorization, so ISE cannot push any VLAN assignment at all. Reference: <https://www.cisco.com/c/en/us/td/docs/wireless/controller/9800/17-12/config-guide/b_wl_17_12_cg/m_wpa3.html> Reference: <https://www.cisco.com/c/en/us/td/docs/wireless/controller/9800/17-9/config-guide/b_wl_17_9_cg/m_wpa3.html>
- **B.** Fast SSID change controls how quickly a client can move between SSIDs on the same controller and has no bearing on whether ISE-returned VLANs are applied. Reference: <https://www.cisco.com/c/en/us/support/docs/wireless/catalyst-9800-series-wireless-controllers/213920-wireless-debugging-and-log-collection-on.html>
- **C.** DHCP required forces the client to obtain an IP before forwarding traffic, but it does not cause the WLC to honor RADIUS VLAN attributes returned by ISE. Reference: <https://www.cisco.com/c/en/us/td/docs/wireless/controller/9800/config-guide/b_wl_16_10_cg/dhcp.html>
- **D.** On IOS-XE, the policy profile must have 'aaa-override' enabled so that RADIUS-returned attributes such as Tunnel-Private-Group-ID replace the statically configured VLAN on the policy profile. Reference: <https://www.cisco.com/c/en/us/td/docs/wireless/controller/9800/config-guide/b_wl_16_10_cg/aaa-override.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B350-101%20331e3594%5D%20A%20network%20engineer%20enabled%20802.1X%20with%20WPA2-Enterprise%20on%20a%20&exam=350-101&question=331e3594>)

</details>

## <a id="q-993f814c"></a>Question 3 · ID 993f814c

*Domain: Wireless Network Operation*

On a Catalyst 9800 WLC running IOS-XE 17.x, an administrator changes the Site Tag assigned to an operational AP via the 'ap name AP01 site-tag SITE-BRANCH01' command. What is the expected impact on the AP?

- **A.** Only the RF profile is reloaded on the radios while client sessions remain intact
- **B.** The AP applies the new Site Tag in-service without any CAPWAP interruption to associated clients
- **C.** The controller rejects the change until the AP is manually placed in maintenance mode first
- **D.** The AP tears down its CAPWAP tunnel and rejoins the WLC to apply the new Site Tag

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** RF profile reloading is associated with RF Tag changes on the radios, not Site Tag changes; Site Tag binds AP Join and Flex Profiles and forces a rejoin. Reference: <https://www.cisco.com/c/en/us/td/docs/wireless/controller/9800/17-9/config-guide/b_wl_17_9_cg/m_rrm_c9800.html>
- **B.** Site Tag changes affect AP Join Profile parameters that require a CAPWAP re-establishment; this cannot be applied without the AP rejoining, so clients are briefly disconnected. Reference: <https://www.cisco.com/c/en/us/support/docs/wireless/catalyst-9800-series-wireless-controllers/213911-understand-catalyst-9800-wireless-contro.html>
- **C.** No maintenance mode is required; the IOS-XE command is accepted and the AP automatically rejoins to apply the configuration.
- **D.** Changing the Site Tag forces the AP to disconnect and re-establish its CAPWAP association so it can inherit the new AP Join Profile and Flex Profile referenced by the new tag. Reference: <https://www.cisco.com/c/en/us/td/docs/wireless/controller/9800/17-9/config-guide/b_wl_17_9_cg/m_config_model.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B350-101%20993f814c%5D%20On%20a%20Catalyst%209800%20WLC%20running%20IOS-XE%2017.x%2C%20an%20administrator&exam=350-101&question=993f814c>)

</details>

## <a id="q-afa36e6a"></a>Question 4 · ID afa36e6a

*Domain: RF Fundamentals*

A Catalyst 9800 AP shows a 5 GHz radio transmit power of 14 dBm. The AP is connected to an external antenna with 6 dBi gain and negligible cable loss. Which value represents the resulting EIRP in milliwatts?

- **A.** 100 mW
- **B.** 25 mW
- **C.** 200 mW
- **D.** 50 mW

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** EIRP (dBm) = Tx power (dBm) + antenna gain (dBi) - losses, so 14 + 6 = 20 dBm, which converts to 100 mW using the rule of 10s (10 dBm = 10 mW, +10 dB = x10). Reference: <https://www.cisco.com/c/en/us/support/docs/wireless-mobility/wireless-lan-wlan/27147-multipath.html>
- **B.** 25 mW corresponds to 14 dBm, which is the conducted transmit power alone and ignores the 6 dBi antenna gain that must be added to calculate EIRP. Reference: <https://www.cisco.com/c/en/us/td/docs/wireless/controller/9800/17-9/config-guide/b_wl_17_9_cg.html>
- **C.** 200 mW equates to 23 dBm, which would require 9 dBi of gain added to 14 dBm; the antenna in this scenario provides 6 dBi, yielding 20 dBm EIRP.
- **D.** 50 mW equals 17 dBm, which would imply only 3 dBi of antenna gain added to 14 dBm; the scenario specifies 6 dBi, not 3 dBi, of gain. Reference: <https://www.cisco.com/c/en/us/support/docs/wireless/aironet-1200-series/23231-powervalues-23231.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B350-101%20afa36e6a%5D%20A%20Catalyst%209800%20AP%20shows%20a%205%20GHz%20radio%20transmit%20power%20of%2014%20&exam=350-101&question=afa36e6a>)

</details>

## <a id="q-30714831"></a>Question 5 · ID 30714831

*Domain: RF Fundamentals*

An administrator changes the country code on a Catalyst 9800 WLC from US to DE so that an AP shipped with a -ROW regulatory domain can operate in Germany. What is the primary effect on the joined APs?

- **A.** The APs continue operating with their previous FCC limits until each AP is manually reloaded from the CLI
- **B.** The APs refuse to join the WLC until the AP regulatory domain SKU is physically changed to -E
- **C.** The allowed channel set and per-channel maximum transmit power on each radio are constrained to ETSI regulatory limits
- **D.** Only the allowed channel list changes while the transmit power continues using FCC-derived values

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Country code changes are pushed to APs through CAPWAP and take effect immediately on radio reset; a manual AP CLI reload is not required to enforce the new regulatory profile. Reference: <https://www.cisco.com/c/en/us/td/docs/wireless/controller/9800/17-6/config-guide/b_wl_17_6_cg/m_country_codes_ewlc.html>
- **B.** A -ROW (rest-of-world) AP can legally operate under any supported ETSI country code; only domain-locked SKUs such as -B or -A require a matching country family. Reference: <https://www.cisco.com/c/en/us/products/collateral/wireless/catalyst-9100ax-access-points/nb-06-wifi6-cat-9100-ser-ap-ds-cte-en.html>
- **C.** The country code on the Catalyst 9800 enforces the regulatory domain policy, restricting usable channels (including DFS behavior) and capping conducted transmit power to the values permitted by the local regulator such as ETSI. Reference: <https://www.cisco.com/c/en/us/td/docs/wireless/controller/9800/17-9/config-guide/b_wl_17_9_cg/m_country_codes_ewlc.html>
- **D.** The country code simultaneously governs both allowed channels and regulator-specific power limits; power caps are not left at FCC values when a non-US country is configured. Reference: <https://www.cisco.com/c/en/us/td/docs/wireless/controller/9800/config-guide/b_wl_17_3_cg/m_country_codes_ewlc.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B350-101%2030714831%5D%20An%20administrator%20changes%20the%20country%20code%20on%20a%20Catalyst%209800&exam=350-101&question=30714831>)

</details>

## <a id="q-3049fe1e"></a>Question 6 · ID 3049fe1e

*Domain: 802\.11 Technology Fundamentals*

A voice-over-Wi-Fi deployment marks SIP/RTP traffic to the Voice access category. Which EDCA parameter combination gives AC\_VO the highest probability of winning medium contention?

- **A.** Smallest AIFSN and smallest CWmin/CWmax values
- **B.** Largest AIFSN with smallest CWmin window
- **C.** Largest AIFSN and largest CWmin and CWmax values
- **D.** Smallest AIFSN with largest CWmax window

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** AC\_VO is assigned the smallest AIFSN (2) and the smallest contention window (CWmin=3, CWmax=7), so voice frames back off for the shortest average time and statistically win contention against AC\_VI, AC\_BE, and AC\_BK. Reference: <https://www.cisco.com/c/en/us/td/docs/wireless/controller/9800/17-9/config-guide/b_wl_17_9_cg/m_qos_802_11_wmm_relationships.html>
- **B.** A large AIFSN forces longer waiting before contending, so this combination would lower, not raise, voice priority on the medium. Reference: <https://www.cisco.com/c/en/us/td/docs/wireless/controller/9800/17-9/config-guide/b_wl_17_9_cg/m_qos_wireless_qos_overview.html>
- **C.** This is the profile of AC\_BK (Background), which is intentionally the lowest-priority access category and is unsuitable for voice. Reference: <https://www.cisco.com/c/en/us/td/docs/wireless/controller/9800/17-9/config-guide/b_wl_17_9_cg/m_qos_wireless_qos_overview.html>
- **D.** A very large CWmax increases the random backoff range after collisions, which again decreases the probability of winning the medium rapidly for voice traffic. Reference: <https://www.cisco.com/c/en/us/td/docs/wireless/controller/9800/17-9/config-guide/b_wl_17_9_cg/m_qos_802_11_wmm_relationships.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B350-101%203049fe1e%5D%20A%20voice-over-Wi-Fi%20deployment%20marks%20SIP%2FRTP%20traffic%20to%20the%20V&exam=350-101&question=3049fe1e>)

</details>

## <a id="q-275a6c5c"></a>Question 7 · ID 275a6c5c

*Domain: Automation and AI*

An engineer commits an NSO service that creates a WLAN plus matching policy-tag mappings across several Catalyst 9800 controllers. During the commit the third WLC rejects the edit-config RPC. What does NSO do by default?

- **A.** Commit the successful edits on the first two controllers and flag the third WLC as out-of-sync for operator-driven manual reconciliation
- **B.** Leave the transaction pending and automatically retry the failed edit-config on the third WLC using exponential backoff until it succeeds
- **C.** Mark CDB as authoritative and force-overwrite the third controller's running configuration with the service intent, raising only a warning
- **D.** Abort the transaction and automatically roll back the partial changes already applied on the first two controllers so no device is left in a half-configured state

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** NSO transactions are atomic across devices by default; leaving partial state and only flagging drift would break the service-model invariant. Reference: <https://developer.cisco.com/docs/nso/guides/#!the-nso-transaction-manager>
- **B.** NSO does not silently retry a failed transaction indefinitely; the default is abort-on-failure unless a commit queue with retry policy is explicitly configured. Reference: <https://developer.cisco.com/docs/nso/guides/#!commit-queue>
- **C.** NSO will not force overwrite a device when an RPC fails; such behavior would violate transactional integrity between CDB and the devices. Reference: <https://developer.cisco.com/docs/nso/guides/#!the-nso-transaction-manager>
- **D.** NSO uses a distributed transaction with a two-phase commit across all devices in scope; any device RPC error causes the entire transaction to be rolled back, keeping CDB and the network consistent. Reference: <https://developer.cisco.com/docs/nso/guides/#!the-nso-transaction-manager>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B350-101%20275a6c5c%5D%20An%20engineer%20commits%20an%20NSO%20service%20that%20creates%20a%20WLAN%20plus%20&exam=350-101&question=275a6c5c>)

</details>

## <a id="q-7dd7e542"></a>Question 8 · ID 7dd7e542

*Domain: Client Connectivity Configuration*

A Windows 11 laptop must authenticate to a WPA2-Enterprise WLAN on a Catalyst 9800 WLC using mutual X.509 certificate authentication enforced by Cisco ISE. Which EAP method must the administrator select in the native Windows supplicant under the 802.1X Authentication tab?

- **A.** Microsoft: Smart Card or other certificate (EAP-TLS)
- **B.** Microsoft: EAP-SIM using the SIM card credential
- **C.** Microsoft: Protected EAP (PEAP) with EAP-MSCHAPv2
- **D.** Microsoft: EAP-TTLS with PAP as the inner method

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** EAP-TLS is selected in the Windows native supplicant as 'Smart Card or other certificate'; it uses X.509 certificates on both supplicant and ISE for mutual TLS authentication as required. Reference: <https://learn.microsoft.com/en-us/windows-server/networking/technologies/extensible-authentication-protocol/network-access>
- **B.** EAP-SIM authenticates clients with cellular SIM credentials and is intended for mobile operator networks, not enterprise certificate-based wireless authentication. Reference: <https://learn.microsoft.com/en-us/windows-server/networking/technologies/extensible-authentication-protocol/network-access>
- **C.** PEAP-MSCHAPv2 only authenticates the ISE server with a certificate and authenticates the client with a username/password hash, so it is not mutual certificate authentication. Reference: <https://learn.microsoft.com/en-us/troubleshoot/windows-server/networking/certificate-requirements-eap-tls-peap>
- **D.** Windows native supplicants do support EAP-TTLS, but using PAP as an inner method transmits passwords and is not certificate-based client authentication. Reference: <https://learn.microsoft.com/en-us/windows-server/networking/technologies/extensible-authentication-protocol/configure-eap-profiles>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B350-101%207dd7e542%5D%20A%20Windows%2011%20laptop%20must%20authenticate%20to%20a%20WPA2-Enterprise%20W&exam=350-101&question=7dd7e542>)

</details>

## <a id="q-daafc2cd"></a>Question 9 · ID daafc2cd

*Domain: Client Connectivity Configuration*

A network architect is pairing a foreign Catalyst 9800 with a DMZ anchor Catalyst 9800 for a guest WLAN. Which statement about the policy profile configuration on the two controllers is correct?

- **A.** The policy profile name must be identical on foreign and anchor, but each controller defines its own VLAN assignment
- **B.** Only the WLAN profile name needs to match while each policy profile can be independently named
- **C.** Both WLCs must share the same VLAN ID, requiring Layer 2 extension between branch and DMZ
- **D.** The policy profile names must differ so that the mobility tunnel can distinguish foreign from anchor

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** For guest anchoring on 9800, the policy profile name must match exactly on both WLCs because the foreign references it when punting clients, while each WLC still maintains its own local VLAN mapping (guest VLAN on the anchor, typically disabled/none on foreign). Reference: <https://www.cisco.com/c/en/us/support/docs/wireless/catalyst-9800-series-wireless-controllers/213913-building-a-guest-anchor-on-catalyst-9800.html>
- **B.** On IOS-XE 9800 guest anchoring, it is the policy profile name (not just the WLAN profile) that must be identical on both controllers for the mobility export to succeed. Reference: <https://www.cisco.com/c/en/us/td/docs/wireless/controller/9800/17-9/config-guide/b_wl_17_9_cg/m_vewlc_mobility.html> Reference: <https://www.cisco.com/c/en/us/td/docs/wireless/controller/9800/17-3/config-guide/b_wl_17_3_cg/m_mobility_ewlc.html>
- **C.** Guest anchor's purpose is to avoid extending the guest VLAN across the WAN; the anchor terminates the client on its own DMZ VLAN. Reference: <https://www.cisco.com/c/en/us/support/docs/wireless/catalyst-9800-series-wireless-controllers/213913-building-a-guest-anchor-on-catalyst-9800.html>
- **D.** Policy profile names must be the same on both controllers; differing names cause the anchor to reject the client handoff from the foreign. Reference: <https://www.cisco.com/c/en/us/td/docs/wireless/controller/9800/17-9/config-guide/b_wl_17_9_cg/m_vewlc_mobility.html> Reference: <https://www.cisco.com/c/en/us/td/docs/wireless/controller/9800/17-3/config-guide/b_wl_17_3_cg/m_mobility_ewlc.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B350-101%20daafc2cd%5D%20A%20network%20architect%20is%20pairing%20a%20foreign%20Catalyst%209800%20with%20&exam=350-101&question=daafc2cd>)

</details>

## <a id="q-268d14b5"></a>Question 10 · ID 268d14b5

*Domain: Wireless Network Implementation*

An engineer is bringing a new Catalyst 9800-40 WLC online and must ensure that only SSH version 2 is allowed for CLI management while Telnet is explicitly disabled. Which command sequence on the VTY lines meets this requirement?

- **A.** ip ssh version 2 then line vty 0 15 with transport input ssh and login local
- **B.** no ip ssh server then line vty 0 15 with transport preferred none
- **C.** ip telnet source-interface then line vty 0 15 with transport input telnet ssh
- **D.** ip ssh version 1 then line vty 0 15 with transport input all and login

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Forcing the SSH server to version 2 and then permitting only SSH on the VTY lines disables fallback to Telnet or SSHv1 and requires local authentication. Reference: <https://www.cisco.com/c/en/us/td/docs/wireless/controller/9800/17-9/config-guide/b_wl_17_9_cg/m_config_secure_shell_ewlc.html> Reference: <https://www.cisco.com/c/en/us/td/docs/wireless/controller/9800/17-9/config-guide/b_wl_17_9_cg/m_secure_shell_ver2.html>
- **B.** Disabling the SSH server entirely removes remote CLI access and does not enforce SSHv2; transport preferred none is not a substitute for input restriction. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/security/config_library/17-1/sec-sec-for-usr-svcs.html>
- **C.** Allowing transport input telnet ssh keeps Telnet enabled in parallel with SSH and violates the hardening goal of SSH-only access. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/security/config_library/17-1/sec-sec-for-usr-svcs.html>
- **D.** SSHv1 is deprecated and insecure; transport input all also permits Telnet, so this does not meet the requirement. Reference: <https://www.cisco.com/c/en/us/td/docs/wireless/controller/9800/17-9/config-guide/b_wl_17_9_cg/m_config_secure_shell_ewlc.html> Reference: <https://www.cisco.com/c/en/us/td/docs/wireless/controller/9800/17-9/config-guide/b_wl_17_9_cg/m_secure_shell_ver2.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B350-101%20268d14b5%5D%20An%20engineer%20is%20bringing%20a%20new%20Catalyst%209800-40%20WLC%20online%20an&exam=350-101&question=268d14b5>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Cisco. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← Cisco exams](../README.md) · [All exams](../../README.md)
