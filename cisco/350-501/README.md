[← Cisco exams](../README.md) · [All exams](../../README.md)

# Cisco 350-501: SPCOR – Service Provider Core — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [10 more free questions and the full practice exam](<https://nex-arc-learning.com/cisco/350-501>)

## <a id="q-6e0e2443"></a>Question 1 · ID 6e0e2443

*Domain: MPLS and Segment Routing*

An SR-TE explicit segment list on a Cisco IOS XR ASR 9000 headend is built between PE1 and PE6 across a core where two ABRs (ABR1 and ABR2) share an anycast loopback advertising the same Prefix-SID (anycast SID 16100). The operator pushes a label stack of {16100, 16006} into the segment list. Which behavior does this design provide?

- **A.** Traffic is pinned to ABR1 because the lower router ID always wins anycast SID resolution
- **B.** The headend automatically pushes an additional Adjacency-SID to disambiguate which ABR is used
- **C.** Traffic is ECMP load-balanced across whichever ABR is reachable, and survives the loss of one ABR without re-signaling the policy
- **D.** The policy is rejected at validation because two nodes advertising the same Prefix-SID violate SR uniqueness rules

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Anycast SID resolution follows IGP shortest-path, not router-ID tie-breaking. Multiple equal-cost paths to the anycast prefix are installed as ECMP. Reference: <https://datatracker.ietf.org/doc/html/rfc8402>
- **B.** Adjacency-SIDs are added only when explicitly configured in the segment list. The headend does not auto-insert SIDs to disambiguate anycast destinations. Reference: <https://datatracker.ietf.org/doc/html/rfc8402>
- **C.** An anycast Prefix-SID is advertised by multiple nodes with the same prefix and SID. Forwarding to that SID uses the IGP shortest path, which naturally ECMP-load-balances across the anycast group and converges via IGP if one node fails, without changing the segment list.
- **D.** Anycast SIDs are an explicit, supported SR construct in which multiple nodes intentionally share the same Prefix-SID. They do not violate SR architecture and are not rejected. Reference: <https://datatracker.ietf.org/doc/html/rfc8402>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B350-501%206e0e2443%5D%20An%20SR-TE%20explicit%20segment%20list%20on%20a%20Cisco%20IOS%20XR%20ASR%209000%20he&exam=350-501&question=6e0e2443>)

</details>

## <a id="q-4949593f"></a>Question 2 · ID 4949593f

*Domain: Networking*

A Cisco IOS XR Level-1-only router in a multi-level IS-IS topology has two upstream L1/L2 routers, R1 and R2, both setting the ATT bit in their Level-1 LSPs. No Level-2 prefixes are leaked into Level-1. Which statement describes how the L1 router forwards traffic destined to a prefix that exists only in Level-2?

- **A.** It installs a default route via the L1/L2 neighbor with the lowest IS-IS metric path and forwards traffic via the closest-exit
- **B.** It drops the traffic because Level-1 routers cannot reach Level-2 prefixes without explicit route leaking
- **C.** It installs equal-cost default routes via both R1 and R2 regardless of IS-IS path metric
- **D.** It floods a Level-2 LSP request to R1 and R2 to learn the missing prefix on demand

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** With no Level-2 leaking, the L1 router has no specific routes for L2 prefixes. It installs an IS-IS default route (0.0.0.0/0) pointing to the L1/L2 router whose ATT bit is reachable via the lowest IS-IS metric, achieving closest-exit routing toward the backbone. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/asr9000/software/711x/routing/configuration/guide/b-routing-cg-asr9000-711x/implementing-is-is.html>
- **B.** Level-1 routers do not need explicit leaking to forward traffic out of the area; the ATT bit mechanism provides a default route to the nearest L1/L2 router, ensuring reachability to Level-2 destinations. Reference: <https://www.cisco.com/c/en/us/td/docs/iosxr/ncs5500/routing/711x/configuration/guide/b-routing-cg-ncs5500-711x/implementing-isis.html>
- **C.** The default route generated from the ATT bit follows the lowest-metric path to an ATT-bit setter. ECMP is only used when the IS-IS path metrics to R1 and R2 are equal, not unconditionally. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/asr9000/software/711x/routing/configuration/guide/b-routing-cg-asr9000-711x/implementing-is-is.html>
- **D.** IS-IS does not perform on-demand prefix learning across levels. A Level-1 router cannot request specific Level-2 LSPs; reachability depends on either the ATT-bit default or explicit route leaking by the L1/L2 router. Reference: <https://www.cisco.com/c/en/us/td/docs/iosxr/ncs5500/routing/710x/configuration/guide/b-routing-cg-ncs5500-710x/implementing-isis.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B350-501%204949593f%5D%20A%20Cisco%20IOS%20XR%20Level-1-only%20router%20in%20a%20multi-level%20IS-IS%20to&exam=350-501&question=4949593f>)

</details>

## <a id="q-37b8c581"></a>Question 3 · ID 37b8c581

*Domain: Networking*

RFC 6888 mandates that a carrier-grade NAT support a specific NAT behavior to permit peer-to-peer applications such as SIP and online gaming to function consistently across multiple destinations. Which behavior is required and must be enabled in CGNAT deployments on the ASR 9000?

- **A.** Symmetric NAT mapping
- **B.** Endpoint-Independent Mapping (EIM)
- **C.** Port-Restricted Cone NAT
- **D.** Address-Dependent Filtering with port restriction

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Symmetric NAT assigns a different outside port for each destination, which actively breaks STUN-based hole punching for P2P. RFC 6888 prohibits this behavior as the default for CGNs. Reference: <https://datatracker.ietf.org/doc/html/rfc6888>
- **B.** RFC 6888 requires CGNs to implement Endpoint-Independent Mapping so that all sessions from a given inside address/port are mapped to the same outside address/port regardless of the destination. This is what allows STUN-based P2P and SIP applications to traverse the CGN, and it must be explicitly enabled on ASR 9000 CGv6. Reference: <https://datatracker.ietf.org/doc/html/rfc6888>
- **C.** Port-restricted cone is a legacy behavior classification from RFC 3489; current standards (RFC 4787/6888) describe NAT behavior using mapping and filtering attributes rather than the deprecated cone taxonomy. Reference: <https://datatracker.ietf.org/doc/html/rfc4787>
- **D.** Address-dependent filtering controls which inbound packets are accepted, not how the outside mapping is chosen. It does not provide the consistent outside endpoint that P2P applications require for hole punching. Reference: <https://datatracker.ietf.org/doc/html/rfc4787>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B350-501%2037b8c581%5D%20RFC%206888%20mandates%20that%20a%20carrier-grade%20NAT%20support%20a%20specifi&exam=350-501&question=37b8c581>)

</details>

## <a id="q-2d677cc0"></a>Question 4 · ID 2d677cc0

*Domain: Networking*

An IOS XR PE router has the following inbound RPL applied to an eBGP customer session: 'route-policy CUST\_IN if destination in PERMITTED then set local-preference 150 endif end-policy'. After deployment, the operator notices that customer prefixes outside the PERMITTED prefix-set are missing from the BGP table even though they arrive on the session. What is the cause?

- **A.** Inbound RPL is only evaluated for prefixes contained in the prefix-set referenced by the policy; other prefixes bypass BGP installation
- **B.** Local preference is an iBGP-only attribute, so applying it inbound on an eBGP session causes the BGP process to reject the prefixes
- **C.** The 'set local-preference' statement implicitly drops any prefix that is not modified by a set action
- **D.** RPL applies an implicit drop when no branch performs an explicit pass, so prefixes not matched by the if-clause are discarded

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** All received prefixes are evaluated against the inbound policy as a whole; there is no concept of bypassing BGP installation based on which prefix-set is referenced inside the policy logic.
- **B.** Setting local-preference on inbound eBGP updates is a standard and supported practice for influencing iBGP best-path selection inside the AS; it does not cause the prefixes to be rejected. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/asr9000/software/710x/routing/configuration/guide/b-routing-cg-asr9000-710x/implementing-bgp.html>
- **C.** Set actions modify attributes on matched prefixes; they do not influence accept or drop semantics for prefixes that do not enter the if-branch. The drop is caused by the absence of a pass at end-of-policy, not by the set statement. Reference: <https://www.cisco.com/c/en/us/td/docs/iosxr/ncs5500/routing/77x/b-routing-cg-ncs5500-77x/implementing-routing-policy.html>
- **D.** Unlike IOS classic route-maps where unmatched prefixes typically take the default action of the next sequence, IOS XR RPL evaluates the policy and applies an implicit drop if the policy completes without executing a pass action. Prefixes not matching the condition reach the end of the policy with no pass and are dropped. Reference: <https://datatracker.ietf.org/doc/html/rfc4271>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B350-501%202d677cc0%5D%20An%20IOS%20XR%20PE%20router%20has%20the%20following%20inbound%20RPL%20applied%20to&exam=350-501&question=2d677cc0>)

</details>

## <a id="q-72e7c6f7"></a>Question 5 · ID 72e7c6f7

*Domain: MPLS and Segment Routing*

On a Cisco IOS XR ASR 9000, an engineer configures 'mpls ldp sync' under OSPF area 0 for interface TenGigE0/0/0/2 but neglects to add the same interface under the 'mpls ldp / interface TenGigE0/0/0/2' stanza. The OSPF adjacency comes up immediately. What is the operational result on this interface?

- **A.** IOS XR auto-enables LDP on the interface because 'mpls ldp sync' is configured under OSPF
- **B.** OSPF advertises max-metric (0xFFFF) indefinitely because LDP never reaches in-sync
- **C.** Sync has no effect; OSPF advertises the configured cost and no LDP session is attempted
- **D.** OSPF refuses to bring the adjacency up until LDP is enabled on the interface

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Configuring sync under OSPF does not auto-enable LDP on the interface. LDP auto-config is a separate feature ('mpls ldp / interface auto-config' or 'igp auto-config' under an IGP) that must be explicitly configured. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/asr9000/software/asr9k-r7-7/mpls/configuration/guide/b-mpls-cg-asr9000-77x/implementing-mpls-ldp.html>
- **B.** Sync only declares 'Not Achieved' (and applies max-metric) when LDP is enabled on the interface but the session is not yet up. With LDP not enabled at all, sync state is 'Not enabled' and max-metric is not applied. Reference: <https://www.cisco.com/c/en/us/td/docs/iosxr/ncs5500/mpls/76x/b-mpls-cg-ncs5500-76x/implementing-mpls-ldp.html>
- **C.** LDP-IGP sync only operates on interfaces where LDP is actually enabled. If the interface is not under 'mpls ldp / interface', LDP never tries to discover a peer there, so the sync state is reported as 'Not enabled' (or absent) and OSPF advertises its normal configured cost. Sync is not a substitute for enabling LDP on the link. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/asr9000/software/asr9k-r7-7/mpls/configuration/guide/b-mpls-cg-asr9000-77x/implementing-mpls-ldp.html>
- **D.** OSPF adjacency formation is independent of LDP and of LDP-IGP sync state. Sync only manipulates the advertised cost; it never blocks the adjacency itself from reaching Full. Reference: <https://www.rfc-editor.org/rfc/rfc2328>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B350-501%2072e7c6f7%5D%20On%20a%20Cisco%20IOS%20XR%20ASR%209000%2C%20an%20engineer%20configures%20'mpls%20ldp&exam=350-501&question=72e7c6f7>)

</details>

## <a id="q-4879662f"></a>Question 6 · ID 4879662f

*Domain: Services*

On an IOS XR Anycast-RP deployment, an engineer must protect the MSDP session between two RPs across an untrusted segment by adding cryptographic authentication on the TCP transport. Which IOS XR configuration achieves this?

- **A.** Configure 'sa-filter in' with a route-policy to authenticate the peer
- **B.** Configure 'ttl-threshold' under the MSDP peer to enforce IPsec on the session
- **C.** Configure 'password' under the MSDP peer to enable TCP MD5 authentication
- **D.** Configure 'mesh-group' under the MSDP peer to enable IPsec authentication

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** sa-filter in controls which Source-Active messages are accepted from a peer by group or source criteria; it filters content but performs no peer authentication on the TCP transport. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/asr9000/software/711x/multicast/configuration/guide/b-multicast-cg-asr9k-711x/Implementing-layer3-multicast.html>
- **B.** ttl-threshold limits which SA messages are forwarded based on the encapsulated data TTL; it does not provide authentication or any cryptographic protection of the MSDP TCP session itself. Reference: <https://www.cisco.com/c/en/us/td/docs/iosxr/ncs5500/multicast/711x/configuration/guide/b-multicast-cg-ncs55k-711x/implementing-multicast.html>
- **C.** MSDP runs over TCP/639 and IOS XR supports TCP MD5 authentication on a per-peer basis using the 'password' command under 'router msdp peer'. The same key must be configured on both sides or the TCP session will not establish. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/asr9000/software/multicast/command/reference/b-multicast-cr-asr9000/m_mr_msdp.html>
- **D.** mesh-group is an SA loop-prevention and flooding optimization mechanism among fully meshed MSDP peers; it has no relationship to authentication of the underlying TCP session. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/asr9000/software/711x/multicast/configuration/guide/b-multicast-cg-asr9k-711x/Implementing-layer3-multicast.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B350-501%204879662f%5D%20On%20an%20IOS%20XR%20Anycast-RP%20deployment%2C%20an%20engineer%20must%20protect&exam=350-501&question=4879662f>)

</details>

## <a id="q-aeeaf726"></a>Question 7 · ID aeeaf726

*Domain: Architecture*

In a service provider QoS design where the PE-CE link is the trust boundary, what is the recommended role of the ingress PE on an IOS XR platform such as ASR 9000 or NCS 5500 with respect to customer-marked DSCP?

- **A.** Apply 'set mpls experimental topmost' on the core-facing interface of the ingress PE so that EXP is rewritten after the labels have been imposed by the linecard
- **B.** Re-classify customer DSCP against the SP class model and remark EXP on imposition, optionally rewriting DSCP, so that core forwarding uses SP-controlled EXP rather than untrusted customer markings
- **C.** Trust customer DSCP unconditionally and let P-routers classify directly on the inner IP header at every hop to preserve end-to-end PHBs
- **D.** Disable any QoS policy on the PE-CE interface and rely on the egress P-router to mark EXP based on the source customer VRF

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** While 'set mpls experimental topmost' exists, the SP trust-boundary best practice is to classify and mark at the customer-facing ingress on imposition, not to rely on a second remarking step on the core-facing interface after the fact. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/asr9000/software/711x/qos/configuration/guide/b-qos-cg-asr9k-711x/config-mod-qos-service-packet-classification.html>
- **B.** Because customer DSCP cannot be trusted at the SP edge, the ingress PE acts as the trust boundary: it classifies incoming traffic against the SP class-of-service model and writes EXP on the imposed labels so the P-routers schedule based on SP-controlled values. DSCP may also be remarked depending on the chosen tunneling mode. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/asr9000/software/asr9k-r6-3/qos/configuration/guide/b-qos-cg-asr9000-63x/m_modular-qos-overview.html>
- **C.** P-routers forward based on the topmost label and read its EXP/TC field; they do not classify on the inner IP DSCP in normal MPLS forwarding. Trusting customer DSCP without re-classification at the edge also violates standard SP trust-boundary practice. Reference: <https://www.rfc-editor.org/rfc/rfc3270.html>
- **D.** The egress P-router cannot determine the customer VRF and does not perform per-customer classification; classification and marking must be enforced at the PE on the customer-facing interface where the trust boundary is defined. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/asr9000/software/asr9k-r6-2/qos/configuration/guide/b-qos-cg-asr9000-62x/b-qos-cg-asr9000-62x_chapter_0110.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B350-501%20aeeaf726%5D%20In%20a%20service%20provider%20QoS%20design%20where%20the%20PE-CE%20link%20is%20the&exam=350-501&question=aeeaf726>)

</details>

## <a id="q-46afb267"></a>Question 8 · ID 46afb267

*Domain: Services*

On a Cisco IOS XR ASR 9000 PE being prepared to replace VPLS with EVPN-MPLS, which BGP address family must be activated globally and under each PE-PE neighbor so that EVPN NLRI (route types 1-4) can be exchanged?

- **A.** address-family l2vpn evpn
- **B.** address-family vpnv4 unicast
- **C.** address-family l2vpn vpls-vpws
- **D.** address-family ipv4 mdt

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** BGP EVPN uses AFI 25 (L2VPN) and SAFI 70 (EVPN), which on IOS XR is configured with 'address-family l2vpn evpn' globally and under each neighbor. Without this AFI/SAFI activated on both sides, RT-1 through RT-4 cannot be exchanged and EVPN signaling will not come up. Reference: <https://datatracker.ietf.org/doc/html/rfc7432>
- **B.** The vpnv4 unicast address family carries MPLS L3VPN prefixes per RFC 4364 and is unrelated to EVPN Layer 2 services. It cannot signal MAC/IP routes or Ethernet Segment routes. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/asr9000/software/asr9k-r7-9/routing/configuration/guide/b-routing-cg-asr9000-79x/implementing-bgp.html>
- **C.** The l2vpn vpls-vpws address family carries BGP auto-discovery and signaling for legacy VPLS/VPWS as defined in RFC 4761 and is not used to carry EVPN route types. Activating it does not enable EVPN NLRI exchange. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/asr9000/software/asr9k-r7-9/lxvpn/configuration/guide/b-l2vpn-cg-asr9000-79x/implementing-multipoint-layer-2-services.html>
- **D.** The ipv4 mdt address family is used for multicast VPN auto-discovery (MVPN), not for EVPN. It cannot carry the EVPN NLRI used for MAC-VRF and Ethernet Segment signaling.

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B350-501%2046afb267%5D%20On%20a%20Cisco%20IOS%20XR%20ASR%209000%20PE%20being%20prepared%20to%20replace%20VPLS&exam=350-501&question=46afb267>)

</details>

## <a id="q-23ab8277"></a>Question 9 · ID 23ab8277

*Domain: Automation and Assurance*

An IOS XR automation team is selecting a YANG model family for cross-vendor BGP and interface configuration that uses vendor-neutral schemas hosted by an industry working group. Which YANG model family on Cisco IOS XR best fits this requirement?

- **A.** OpenConfig models such as openconfig-bgp and openconfig-interfaces
- **B.** IETF models such as ietf-interfaces and ietf-routing
- **C.** Cisco-IOS-XR-\* native models maintained per platform release
- **D.** Cisco-IOS-XE-\* unified models loaded via NETCONF

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** OpenConfig models are vendor-neutral YANG modules maintained by the OpenConfig working group and are supported on IOS XR alongside native and IETF models. They are designed for multi-vendor SP automation of BGP, interfaces, routing-policy, and telemetry. Reference: <https://www.cisco.com/c/en/us/td/docs/iosxr/ncs5500/programmability/711x/configuration/guide/b-programmability-cg-ncs5500-711x/drive-network-automation-using-programmable-yang-data-models.html>
- **B.** IETF models are standards-based but published by IETF working groups (RFC 8343, RFC 8349) and on IOS XR cover a smaller surface than OpenConfig; the question specifically calls out an 'industry working group' producing the vendor-neutral schemas, which describes OpenConfig. Reference: <https://datatracker.ietf.org/doc/html/rfc8343>
- **C.** Native Cisco-IOS-XR-\* models cover the full IOS XR feature set but are vendor-specific schemas tied to the platform, not vendor-neutral models hosted by a multi-vendor working group. Reference: <https://www.cisco.com/c/en/us/td/docs/iosxr/ncs5500/programmability/711x/configuration/guide/b-programmability-cg-ncs5500-711x/drive-network-automation-using-programmable-yang-data-models.html>
- **D.** Cisco-IOS-XE-\* models are the native YANG schemas for IOS XE platforms, not IOS XR, and cannot be loaded on an IOS XR router. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/prog/configuration/173/b_173_programmability_cg/configuring_yang_datamodel.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B350-501%2023ab8277%5D%20An%20IOS%20XR%20automation%20team%20is%20selecting%20a%20YANG%20model%20family%20f&exam=350-501&question=23ab8277>)

</details>

## <a id="q-a3fff30d"></a>Question 10 · ID a3fff30d

*Domain: Automation and Assurance*

On Cisco ASR 9000 and NCS 5500 platforms performing Secure ZTP per RFC 8572, which credential built into the router at manufacturing time is used to prove the device identity to the bootstrap server during the TLS handshake?

- **A.** The owner certificate retrieved from the conveyed information bundle delivered by the bootstrap server
- **B.** A pre-shared key configured by the technician via the console before the router is powered on
- **C.** The IEEE 802.1AR Secure Unique Device Identifier (SUDI/IDevID) certificate installed in the TAM/TPM
- **D.** A locally generated self-signed RSA certificate created on first boot before contacting the bootstrap server

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** The Owner Certificate is provided by the bootstrap server to the device as part of the signed artifacts; it identifies the owner, not the device, and cannot be used by the router to authenticate itself to the server before download. Reference: <https://datatracker.ietf.org/doc/html/rfc8572#section-3.3>
- **B.** Secure ZTP is explicitly a zero-touch flow with no console preconfiguration; authentication relies on the factory-installed IDevID/SUDI and not on operator-provisioned PSKs.
- **C.** Cisco IOS XR platforms ship with an IEEE 802.1AR-compliant IDevID, marketed by Cisco as the SUDI, that is provisioned at manufacturing and stored in the Trust Anchor Module/TPM. During Secure ZTP the router presents this SUDI as its TLS client certificate so the bootstrap server can cryptographically authenticate the device before delivering any artifacts. Reference: <https://www.cisco.com/c/en/us/td/docs/iosxr/ncs5500/system-security/77x/b-system-security-cg-77x-ncs5500/m-implementing-secure-ztp.html>
- **D.** A self-signed certificate generated on first boot has no chain to a manufacturer trust anchor, so the bootstrap server cannot validate that it really belongs to a genuine Cisco device. RFC 8572 explicitly requires a manufacturer-installed IDevID for this authentication step. Reference: <https://datatracker.ietf.org/doc/html/rfc8572>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B350-501%20a3fff30d%5D%20On%20Cisco%20ASR%209000%20and%20NCS%205500%20platforms%20performing%20Secure%20Z&exam=350-501&question=a3fff30d>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Cisco. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← Cisco exams](../README.md) · [All exams](../../README.md)
