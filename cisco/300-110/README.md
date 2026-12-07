[← Cisco exams](../README.md) · [All exams](../../README.md)

# Cisco 300-110: WLSD – Wireless Design — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [10 more free questions and the full practice exam](<https://nex-arc-learning.com/cisco/300-110>)

## <a id="q-b86112c4"></a>Question 1 · ID b86112c4

*Domain: Wired and Wireless Infrastructure*

A designer is enabling Catalyst Center RRM with DCA on a Catalyst 9800 controller managing Catalyst 9136 APs in the 6 GHz band. Which channel set does DCA prefer when selecting 6 GHz operating channels so that out-of-the-box clients can discover the BSSs more quickly?

- **A.** All 59 available 20 MHz channels weighted equally by interference cost only
- **B.** Only DFS channels in UNII-5 to align with 5 GHz DFS rules
- **C.** The eight lowest UNII-5 channels to keep all APs in the same sub-band
- **D.** The 20 MHz Preferred Scanning Channels (PSCs), one every 80 MHz across the 6 GHz band

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** DCA does evaluate interference cost, but in 6 GHz it explicitly prefers PSCs to optimize client discovery rather than weighting all channels equally. Reference: <https://www.cisco.com/c/en/us/td/docs/wireless/controller/9800/17-16/config-guide/b_wl_17_16_cg/m_rrm_c9800.html>
- **B.** There are no DFS channels in 6 GHz under FCC/ETSI rules; AFC governs UNII-5 standard-power use, not DFS. Reference: <https://www.cisco.com/c/en/us/td/docs/wireless/controller/9800/17-14/config-guide/b_wl_17_14_cg/m_6-ghz_band_operations.html>
- **C.** Restricting DCA to the lowest UNII-5 channels would defeat the purpose of 6 GHz capacity and is not how Cisco's 6 GHz DCA algorithm operates. Reference: <https://www.cisco.com/c/en/us/td/docs/wireless/controller/9800/17-14/config-guide/b_wl_17_14_cg/m_6-ghz_band_operations.html>
- **D.** DCA in the 6 GHz band biases its channel plan toward the 802.11ax-defined PSCs (every fourth 20 MHz channel) so that out-of-the-box clients performing PSC-only scanning can discover the BSSs without relying on Reduced Neighbor Reports. Reference: <https://www.cisco.com/c/en/us/td/docs/wireless/controller/9800/17-12/config-guide/b_wl_17_12_cg/m-radio-resource-management-ewlc.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-110%20b86112c4%5D%20A%20designer%20is%20enabling%20Catalyst%20Center%20RRM%20with%20DCA%20on%20a%20Cat&exam=300-110&question=b86112c4>)

</details>

## <a id="q-e821d65c"></a>Question 2 · ID e821d65c

*Domain: WLAN High Availability*

In a Cisco Embedded Wireless Controller (EWC) deployment with an HA SKU standby AP, in which forwarding mode must the subordinate access points operate when they join the active EWC?

- **A.** Sniffer mode so the active EWC can centrally analyze every frame for the site
- **B.** Bridge (mesh) mode where each subordinate AP forms a wireless backhaul to the active EWC
- **C.** Local mode with all client data centrally switched through the active EWC AP
- **D.** FlexConnect mode with local switching of client data at the AP

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Sniffer mode is a per-AP diagnostic mode and is not the operating mode required for subordinate APs that serve clients in an EWC deployment. Reference: <https://www.cisco.com/c/en/us/td/docs/wireless/controller/ewc/17-15/config-guide/ewc_cg_17_15/m_ewc_high_availability.html>
- **B.** Bridge/mesh operation between the EWC and subordinate APs is not how EWC distributes client traffic; subordinates connect over the wired infrastructure in FlexConnect mode. Reference: <https://www.cisco.com/c/en/us/products/collateral/wireless/embedded-wireless-controller-catalyst-access-points/white-paper-c11-743398.html>
- **C.** Local mode with central switching is not supported on EWC because the active AP is itself a Catalyst AP, not a centralized data-plane controller; subordinates must run FlexConnect. Reference: <https://www.cisco.com/c/en/us/td/docs/wireless/controller/ewc/16-12/config-guide/ewc_cg_16_12/flexconnect.html>
- **D.** On EWC the subordinate APs are supported only as FlexConnect APs; client data is locally switched at each subordinate AP and the EWC handles control-plane functions such as authentication and management. Reference: <https://www.cisco.com/c/en/us/support/docs/wireless/embedded-wireless-controller-on-catalyst-access-points/215303-embedded-wireless-controller-conversion.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-110%20e821d65c%5D%20In%20a%20Cisco%20Embedded%20Wireless%20Controller%20(EWC)%20deployment%20wit&exam=300-110&question=e821d65c>)

</details>

## <a id="q-1c477b5f"></a>Question 3 · ID 1c477b5f

*Domain: Mobility*

An engineer is bringing up a mobility tunnel between a Cisco Catalyst 9800-40 hardware controller and a Catalyst 9800-CL virtual controller. The peer IP, MAC, and group name are correct, the WLCs can reach each other on UDP 16666, but the control path stays in 'Control and Data Path Down' on the 9800-40. Which additional validation step is required because of the 9800-CL peer?

- **A.** Disable secure mobility on the 9800-40 because the 9800-CL does not support DTLS on the control path
- **B.** Replace UDP 16666 with TCP 16666 on the 9800-CL peer because virtual controllers use TCP for mobility control
- **C.** Configure the SHA1 hash of the 9800-CL's self-signed certificate on the 9800-40 peer entry
- **D.** Configure a mobility group password on the 9800-CL because virtual controllers require a pre-shared key for the control path

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Secure mobility (DTLS) on the control path is always enabled on Catalyst 9800 platforms, including the 9800-CL, and cannot be disabled. Reference: <https://www.cisco.com/c/en/us/support/docs/wireless/catalyst-9800-series-wireless-controllers/213913-building-mobility-tunnels-on-catalyst-98.html>
- **B.** Mobility control on the 9800 always uses UDP 16666; there is no TCP variant for virtual controllers. Reference: <https://www.cisco.com/c/en/us/td/docs/wireless/controller/9800/17-16/config-guide/b_wl_17_16_cg/m_vewlc_mobility.html>
- **C.** The 9800-CL uses a self-signed certificate (SSC) instead of a SUDI certificate, so the local peer must be configured with the SSC SHA1 hash of the 9800-CL or DTLS authentication for the mobility control path will fail and the peer remains DOWN. Reference: <https://www.cisco.com/c/en/us/support/docs/wireless/catalyst-9800-series-wireless-controllers/213913-building-mobility-tunnels-on-catalyst-98.html>
- **D.** The 9800 mobility control path is authenticated by certificate-based DTLS, not by a group password; there is no PSK option for the mobility tunnel. Reference: <https://www.cisco.com/c/en/us/td/docs/wireless/controller/9800/17-16/config-guide/b_wl_17_16_cg/m_vewlc_mobility.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-110%201c477b5f%5D%20An%20engineer%20is%20bringing%20up%20a%20mobility%20tunnel%20between%20a%20Cisco&exam=300-110&question=1c477b5f>)

</details>

## <a id="q-9dae292f"></a>Question 4 · ID 9dae292f

*Domain: WLAN High Availability*

In a Cisco Catalyst Center AP HA design, an architect wants APs onboarded through PnP to inherit Site, Policy, and RF Tags that point to AP Join Profile, Flex Profile, and WLAN Profile constructs created from a network profile bound to a site. Which provisioning step must complete first so that AP provisioning succeeds end to end?

- **A.** Provision each AP individually first so it is in inventory, then the Catalyst 9800 picks up the AP-specific tags from inventory
- **B.** Provision the Catalyst 9800 controller from Catalyst Center so the network profile and tag definitions are pushed to the WLC
- **C.** Run Discovery against the AP management subnet so all APs are added to Catalyst Center inventory before provisioning the controller
- **D.** Add a static route on Catalyst Center to the AP management VLAN so the appliance can reach APs before provisioning the controller

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** APs cannot inherit tags that do not yet exist on the controller, so the WLC must be provisioned before APs; controllers do not pull AP tags from inventory. Reference: <https://www.cisco.com/c/en/us/td/docs/cloud-systems-management/network-automation-and-management/catalyst-center/2-3-7/user_guide/b_cisco_catalyst_center_user_guide_237/m_provision-wireless-devices.html>
- **B.** Catalyst Center applies the site's network profile to the Catalyst 9800 first, which creates the AP Join Profile, Flex Profile, WLANs, and tag definitions on the WLC. Only after WLC provisioning can APs claim and inherit those tags during their own provisioning step. Reference: <https://www.cisco.com/c/en/us/td/docs/cloud-systems-management/network-automation-and-management/catalyst-center/2-3-7/user_guide/b_cisco_catalyst_center_user_guide_237/m_provision-wireless-devices.html>
- **C.** Catalyst Center learns APs through the Catalyst 9800, not via direct subnet Discovery, and Discovery does not push the network profile required for tag application.
- **D.** Catalyst Center reachability to the AP management subnet is unrelated to the controller-then-AP provisioning order required for tag inheritance. Reference: <https://www.cisco.com/c/en/us/td/docs/cloud-systems-management/network-automation-and-management/catalyst-center/2-3-7/user_guide/b_cisco_catalyst_center_user_guide_237/m_provision-wireless-devices.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-110%209dae292f%5D%20In%20a%20Cisco%20Catalyst%20Center%20AP%20HA%20design%2C%20an%20architect%20wants%20&exam=300-110&question=9dae292f>)

</details>

## <a id="q-5a9633b0"></a>Question 5 · ID 5a9633b0

*Domain: Wired and Wireless Infrastructure*

An engineer designing a high-density auditorium managed by Catalyst Center wants APs to ignore weak clients and roaming candidates from neighboring cells so that cell sizes stay small, while still letting DCA and TPC operate normally on those radios. Which RRM-related parameter should be tuned in the RF profile to enforce this receive-side cell boundary?

- **A.** TPC Power Threshold
- **B.** DCA Sensitivity
- **C.** Coverage Hole Detection threshold
- **D.** RxSOP threshold

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** The TPC Power Threshold tunes how aggressively transmit power is reduced based on the third-loudest neighbor's RSSI; it changes Tx power, not the receive demodulation floor. Reference: <https://www.cisco.com/c/en/us/td/docs/wireless/controller/9800/17-12/config-guide/b_wl_17_12_cg/m_rrm_c9800.html>
- **B.** DCA Sensitivity (Low/Medium/High) controls the dB margin required to trigger a channel change and does not constrain receive sensitivity per AP. Reference: <https://www.cisco.com/c/en/us/td/docs/wireless/controller/9800/17-16/config-guide/b_wl_17_16_cg/m_rrm_c9800.html>
- **C.** CHD threshold defines the per-client SNR/level below which APs raise Tx power; it does not filter weak frames at the receiver. Reference: <https://www.cisco.com/c/en/us/td/docs/wireless/controller/technotes/8-8/b_C9800_rrm_dg.html>
- **D.** RxSOP (Receiver Start Of Packet) sets the minimum RSSI at which the AP radio will demodulate an incoming frame; raising RxSOP shrinks the effective cell on the receive side without disturbing the DCA and TPC algorithms. Reference: <https://www.cisco.com/c/en/us/td/docs/wireless/controller/9800/17-9/config-guide/b_wl_17_9_cg/m_rx_sop_ewlc.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-110%205a9633b0%5D%20An%20engineer%20designing%20a%20high-density%20auditorium%20managed%20by%20C&exam=300-110&question=5a9633b0>)

</details>

## <a id="q-a97f8b7a"></a>Question 6 · ID a97f8b7a

*Domain: Wireless Site Survey*

During a post-deployment Layer 1 survey of a hospital cafeteria, Chanalyzer reports a non-Wi-Fi duty cycle of 45% on 2.4 GHz channels 9-11 only during lunch hours, with a wide, sweeping waveform in the Waveform view. Which spectrum-allocation change should the designer recommend?

- **A.** Move the cafeteria APs to channel 1 and rely on 5 GHz for primary coverage in that area
- **B.** Disable 802.11b data rates so the microwave's energy is no longer detected on the channel
- **C.** Increase 2.4 GHz transmit power on channel 11 to overpower the interferer
- **D.** Enable DFS channels on 2.4 GHz to allow the AP to move away from the interferer

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** The signature matches a microwave oven, which dominates the upper 2.4 GHz channels; relocating 2.4 GHz APs to channel 1 and emphasizing 5 GHz avoids the interference window. Reference: <https://www.cisco.com/c/en/us/td/docs/wireless/controller/9800/17-9/config-guide/b_wl_17_9_cg/m_rrm_ewlc.html>
- **B.** Disabling legacy rates reduces airtime overhead but does not remove or hide a non-Wi-Fi RF source from the spectrum.
- **C.** Raising TX power cannot overcome a high duty-cycle non-Wi-Fi source and will instead expand co-channel interference for clients. Reference: <https://www.cisco.com/c/en/us/td/docs/wireless/controller/9800/17-9/config-guide/b_wl_17_9_cg/m_rrm_c9800.html> Reference: <https://www.cisco.com/c/en/us/td/docs/wireless/controller/9800/17-9/config-guide/b_wl_17_9_cg/m_rrm_ewlc.html>
- **D.** DFS exists only on 5 GHz UNII-2/2e channels; 2.4 GHz has no DFS mechanism. Reference: <https://www.cisco.com/c/en/us/td/docs/wireless/controller/9800/17-9/config-guide/b_wl_17_9_cg/m_rrm_c9800.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-110%20a97f8b7a%5D%20During%20a%20post-deployment%20Layer%201%20survey%20of%20a%20hospital%20cafete&exam=300-110&question=a97f8b7a>)

</details>

## <a id="q-b9539480"></a>Question 7 · ID b9539480

*Domain: Wired and Wireless Infrastructure*

An engineer is finalizing licensing for a Catalyst 9800-80 controller managed by Cisco Catalyst Center. The customer plans to use AI-Enhanced RRM, Cisco DNA Assurance, and intent-based policy automation across all 1,200 access points. Which licensing approach correctly meets these requirements?

- **A.** Purchase Cisco DNA Essentials for 1,200 APs because Catalyst Center automatically enables Advantage features on managed APs
- **B.** Purchase a single Cisco DNA Advantage subscription for the 9800-80 controller covering all 1,200 APs
- **C.** Purchase Cisco DNA Essentials for the 1,200 APs and add a Catalyst Center Assurance license per site
- **D.** Purchase a Cisco DNA Advantage term subscription for each of the 1,200 APs

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Catalyst Center does not auto-elevate Essentials APs to Advantage features; Advantage capabilities are gated by the per-AP DNA Advantage subscription that must be purchased explicitly.
- **B.** DNA wireless subscriptions are licensed per AP, not as a single controller-level entitlement that covers all joined APs. Reference: <https://www.cisco.com/c/en/us/products/collateral/wireless/catalyst-9800-series-wireless-controllers/nb-06-wrles-dna-sub-lic-og-cte-en.html>
- **C.** Catalyst Center Assurance and AI-Enhanced RRM are unlocked by the per-AP DNA Advantage subscription, not by a separate per-site Assurance add-on layered on Essentials. Reference: <https://www.cisco.com/c/m/en_us/products/software/dna-subscription-wireless/en-sw-sub-matrix-wireless.html>
- **D.** AI-Enhanced RRM in Catalyst Center, Cisco DNA Assurance, and intent-based policy automation are Advantage-tier features and require a Cisco DNA Advantage subscription on every AP that participates in those services. Reference: <https://www.cisco.com/c/en/us/products/collateral/software/one-wireless-subscription/nb-06-dna-sw-sub-wl-data-sheet-ctp-en.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-110%20b9539480%5D%20An%20engineer%20is%20finalizing%20licensing%20for%20a%20Catalyst%209800-80%20c&exam=300-110&question=b9539480>)

</details>

## <a id="q-03cdc5ac"></a>Question 8 · ID 03cdc5ac

*Domain: Wireless Site Survey*

An engineer compares an Ekahau Pro predictive heatmap to a post-deployment passive survey of the same floor and finds that measured signal strength is consistently 6-8 dB lower than predicted in interior offices. Which corrective action best aligns the predictive model with the measured environment?

- **A.** Switch the survey type from passive to active to capture the missing signal
- **B.** Increase the AP transmit power in the deployed network to match the predictive output
- **C.** Lower the data-rate requirement in the Capacity profile until heatmaps agree
- **D.** Update wall attenuation values in the predictive model to match the actual building materials

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Active surveys measure client throughput and roaming, not raw RF coverage levels; they will not resolve a propagation-model error.
- **B.** Raising live TX power masks a model error rather than correcting it and creates oversized cells and CCI in production. Reference: <https://www.cisco.com/c/en/us/td/docs/cloud-systems-management/network-automation-and-management/catalyst-center/2-3-7/user_guide/b_cisco_catalyst_center_user_guide_237/m_provision-wireless-devices.html>
- **C.** Changing data-rate requirements only adjusts coverage thresholds in visualizations; it does not correct the underlying propagation model. Reference: <https://www.cisco.com/c/en/us/td/docs/cloud-systems-management/network-automation-and-management/catalyst-center/2-3-7/user_guide/b_cisco_catalyst_center_user_guide_237/m_work-with-wireless-2d-and-3d-maps.html>
- **D.** A systematic prediction-vs-measurement gap concentrated behind interior walls indicates the modeled wall attenuation is too low; assigning material-correct attenuation values realigns the predictive heatmap with measured RF behavior. Reference: <https://www.cisco.com/c/en/us/td/docs/cloud-systems-management/network-automation-and-management/catalyst-center/2-3-7/user_guide/b_cisco_catalyst_center_user_guide_237/m_design-the-network-hierarchy.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-110%2003cdc5ac%5D%20An%20engineer%20compares%20an%20Ekahau%20Pro%20predictive%20heatmap%20to%20a%20p&exam=300-110&question=03cdc5ac>)

</details>

## <a id="q-4b09105c"></a>Question 9 · ID 4b09105c

*Domain: Mobility*

In a Cisco Catalyst 9800 guest-access design, APs join an internal foreign controller while all visitor traffic must exit through a DMZ anchor controller. For the anchor relationship to form, how must the foreign and anchor controllers be related in the mobility configuration?

- **A.** They must be members of the same HA SSO redundancy pair, with the anchor acting as the standby unit
- **B.** They must reside on the same management VLAN with no mobility peering, because anchoring is established purely through Layer 2 adjacency
- **C.** They must belong to the same RF group with an identical RF group name so the foreign controller can export the guest client radio context to the anchor over the mobility tunnel
- **D.** They must be configured as mobility peers so the guest WLAN can be anchored across the mobility tunnel between them

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** HA SSO is intra-controller redundancy, not the inter-controller mobility peering used for guest anchoring. Reference: <https://www.cisco.com/c/en/us/td/docs/wireless/controller/9800/17-9/config-guide/b_wl_17_9_cg/m_vewlc_mobility.html>
- **B.** Anchoring uses a CAPWAP-based mobility tunnel between peers and does not rely on Layer 2 adjacency or a shared management VLAN. Reference: <https://www.cisco.com/c/en/us/support/docs/wireless/catalyst-9800-series-wireless-controllers/213912-configure-mobility-anchor-on-catalyst-98.html>
- **C.** A shared RF group name coordinates RRM, not anchoring; mobility peering, not RF grouping, establishes the anchor relationship. Reference: <https://www.cisco.com/c/en/us/td/docs/wireless/controller/9800/17-9/config-guide/b_wl_17_9_cg/m_vewlc_mobility.html>
- **D.** Auto-anchor requires the foreign and anchor WLCs to be mobility peers; the guest WLAN is then exported across the mobility tunnel to the DMZ anchor. Reference: <https://www.cisco.com/c/en/us/support/docs/wireless/catalyst-9800-series-wireless-controllers/213912-configure-mobility-anchor-on-catalyst-98.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-110%204b09105c%5D%20In%20a%20Cisco%20Catalyst%209800%20guest-access%20design%2C%20APs%20join%20an%20in&exam=300-110&question=4b09105c>)

</details>

## <a id="q-daebc903"></a>Question 10 · ID daebc903

*Domain: Mobility*

Within a FlexConnect site tag on a Catalyst 9800, which profile supplies the VLAN mapping that places locally switched client traffic onto the correct branch VLANs?

- **A.** The Policy Profile
- **B.** The AP Join Profile
- **C.** The Flex Profile
- **D.** The RF Profile

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** The Policy Profile binds a WLAN to a VLAN and toggles central versus local switching, but the branch VLAN definitions for FlexConnect come from the Flex Profile. Reference: <https://www.cisco.com/c/en/us/td/docs/wireless/controller/9800/17-9/config-guide/b_wl_17_9_cg/m_vewlc_flex_connect.html>
- **B.** The AP Join Profile defines CAPWAP timers, AP authentication, and management settings, not the branch VLAN mapping for locally switched traffic. Reference: <https://www.cisco.com/c/en/us/products/collateral/wireless/catalyst-9800-series-wireless-controllers/guide-c07-743627.html>
- **C.** The Flex Profile carries the native VLAN, VLAN-to-name mappings, and local-switching parameters that a FlexConnect site uses to place locally switched client traffic onto branch VLANs. Reference: <https://www.cisco.com/c/en/us/td/docs/wireless/controller/9800/17-9/config-guide/b_wl_17_9_cg/m_vewlc_flex_connect.html>
- **D.** The RF Profile sets band, channel, and power parameters applied through an RF tag and has no role in VLAN mapping. Reference: <https://www.cisco.com/c/en/us/products/collateral/wireless/catalyst-9800-series-wireless-controllers/guide-c07-743627.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-110%20daebc903%5D%20Within%20a%20FlexConnect%20site%20tag%20on%20a%20Catalyst%209800%2C%20which%20prof&exam=300-110&question=daebc903>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Cisco. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← Cisco exams](../README.md) · [All exams](../../README.md)
