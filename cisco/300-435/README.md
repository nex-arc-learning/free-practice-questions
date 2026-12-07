[← Cisco exams](../README.md) · [All exams](../../README.md)

# Cisco 300-435: ENAUTO – Enterprise Automation — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [10 more free questions and the full practice exam](<https://nex-arc-learning.com/cisco/300-435>)

## <a id="q-077accc1"></a>Question 1 · ID 077accc1

*Domain: AI in Automation*

A Meraki webhook receiver triggers an AI pipeline that autonomously modifies MX firewall rules. The receiver is exposed on a public URL with no authentication other than the URL path itself. Which statement most accurately describes the primary risk?

- **A.** Meraki encrypts every webhook payload with a per-organization symmetric key, so replay or spoofing is cryptographically impossible.
- **B.** The Dashboard will drop every alert because webhook subscribers must authenticate via OAuth 2.0 bearer tokens before receiving events.
- **C.** An attacker who discovers the URL can POST forged alert payloads that drive the AI to make unintended firewall changes.
- **D.** Meraki will refuse to deliver alerts to the receiver until mutual TLS is negotiated with a Cisco-issued client certificate.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Webhook payloads are delivered as JSON over TLS with a sharedSecret field; there is no per-organization payload-level encryption that prevents spoofing if the receiver does not validate the secret. Reference: <https://documentation.meraki.com/Platform_Management/Dashboard_Administration/Operate_and_Maintain/How-Tos/Webhooks>
- **B.** Meraki webhooks authenticate the payload to the receiver using a sharedSecret, not an OAuth bearer token flow from subscriber to Dashboard. Reference: <https://documentation.meraki.com/Platform_Management/Dashboard_Administration/Operate_and_Maintain/How-Tos/Webhooks>
- **C.** Without sharedSecret validation or an equivalent check, any client able to reach the receiver can submit a crafted JSON body and cause downstream automation to act on attacker-controlled input. Reference: <https://documentation.meraki.com/Platform_Management/Dashboard_Administration/Operate_and_Maintain/How-Tos/Webhooks>
- **D.** Meraki webhook delivery requires an HTTPS endpoint but does not mandate mutual TLS authentication with a Cisco-issued certificate. Reference: <https://documentation.meraki.com/Platform_Management/Dashboard_Administration/Operate_and_Maintain/How-Tos/Webhooks>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-435%20077accc1%5D%20A%20Meraki%20webhook%20receiver%20triggers%20an%20AI%20pipeline%20that%20auton&exam=300-435&question=077accc1>)

</details>

## <a id="q-1b6ff8d5"></a>Question 2 · ID 1b6ff8d5

*Domain: Operations*

A network engineer verifies a newly configured dial-out telemetry subscription on a Cisco IOS XE device. Which command displays both configured and dynamic subscriptions together with their current state?

- **A.** show telemetry ietf subscription all
- **B.** show telemetry connection all
- **C.** show mdt subscription summary
- **D.** show running-config \| section telemetry

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** The show telemetry ietf subscription all command lists every subscription (configured and dynamic) on the device along with columns for ID, State, Filter type, and Type, which is the starting point for verifying MDT status. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/prog/configuration/177/b_177_programmability_cg/model_driven_telemetry.html>
- **B.** This command lists receiver transport connections and their TCP/TLS state but does not enumerate the subscriptions themselves or the YANG paths they carry. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/prog/configuration/177/b_177_programmability_cg/model_driven_telemetry.html>
- **C.** No such command exists in IOS XE; the telemetry CLI tree is rooted at show telemetry, not show mdt. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/prog/configuration/177/b_177_programmability_cg/model_driven_telemetry.html>
- **D.** This only reveals the configured CLI for subscriptions and omits operational state such as Valid or Suspended and any dynamic subscriptions created over NETCONF. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/prog/configuration/177/b_177_programmability_cg/model_driven_telemetry.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-435%201b6ff8d5%5D%20A%20network%20engineer%20verifies%20a%20newly%20configured%20dial-out%20tele&exam=300-435&question=1b6ff8d5>)

</details>

## <a id="q-b1534bcd"></a>Question 3 · ID b1534bcd

*Domain: Controller-Based Network Automation*

A Jinja2 template rendered by an Ansible playbook generates a JSON payload for the Cisco Catalyst Center template-programmer API. The variable mgmt\_prefix holds the value 10.50.20.0/24 and the payload must include the dotted-decimal subnet mask 255.255.255.0. Which expression produces the required value?

- **A.** {{ mgmt\_prefix \| ansible.utils.ipaddr('prefix') }}
- **B.** {{ mgmt\_prefix \| ansible.utils.cidr\_merge }}
- **C.** {{ mgmt\_prefix \| ansible.utils.ipaddr('netmask') }}
- **D.** {{ mgmt\_prefix \| ansible.utils.ipaddr('network') }}

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** The 'prefix' query returns the prefix length (24), which is a CIDR number rather than the 255.255.255.0 dotted-decimal value required. Reference: <https://docs.ansible.com/ansible/latest/collections/ansible/utils/ipaddr_filter.html>
- **B.** cidr\_merge reduces or aggregates a list of prefixes; it does not convert a single CIDR to its subnet mask. Reference: <https://docs.ansible.com/ansible/latest/collections/ansible/utils/cidr_merge_filter.html>
- **C.** The ansible.utils.ipaddr filter accepts a prefix in CIDR notation and, with the 'netmask' query, returns the dotted-decimal subnet mask used by Catalyst Center IOS XE templates. Reference: <https://docs.ansible.com/ansible/latest/collections/ansible/utils/ipaddr_filter.html>
- **D.** The 'network' query returns the network address (10.50.20.0), not the subnet mask, so the rendered payload omits the required dotted-decimal mask. Reference: <https://docs.ansible.com/ansible/latest/collections/ansible/utils/ipaddr_filter.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-435%20b1534bcd%5D%20A%20Jinja2%20template%20rendered%20by%20an%20Ansible%20playbook%20generates%20&exam=300-435&question=b1534bcd>)

</details>

## <a id="q-78d70ee6"></a>Question 4 · ID 78d70ee6

*Domain: Operations*

An automation engineer must trigger a software image activation on a group of Cisco IOS XE SD-WAN edge routers managed by vManage. Which REST call initiates the installation action?

- **A.** POST /dataservice/device/action/install with a JSON body listing devices, version, and deviceType
- **B.** POST /dataservice/device/action/upgrade with a JSON body containing imageName and hostname
- **C.** POST /dataservice/template/device/config/install with the image filename and site-id
- **D.** PUT /dataservice/software/images/{imageId}/activate with the device UUID list in the body

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** The install action endpoint accepts a JSON payload containing the target version, deviceType (vedge/controller), the deviceIP/UUID list, and options such as reboot; vManage responds with an action id used for subsequent status polling. Reference: <https://developer.cisco.com/docs/sdwan/software-maintenance/>
- **B.** There is no /device/action/upgrade endpoint exposed by vManage; the software lifecycle action is named install regardless of whether it pushes, activates, or defaults the image. Reference: <https://developer.cisco.com/docs/sdwan/software-maintenance/>
- **C.** The /template/device/config path deploys device templates, not software images, and has no install sub-resource for firmware activation. Reference: <https://developer.cisco.com/docs/sdwan/>
- **D.** vManage does not activate images through a PUT on an image resource; activation is invoked as an install device action against the targeted devices. Reference: <https://developer.cisco.com/docs/sdwan/>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-435%2078d70ee6%5D%20An%20automation%20engineer%20must%20trigger%20a%20software%20image%20activat&exam=300-435&question=78d70ee6>)

</details>

## <a id="q-bc548b91"></a>Question 5 · ID bc548b91

*Domain: Controller-Based Network Automation*

Starting with Cisco ISE 3.1, Cisco introduced the Open API alongside the legacy ERS API. Which statement best distinguishes the ISE Open API from the ERS API for compliance-automation development?

- **A.** The Open API is exposed only on the Monitoring persona and returns just read-only syslog aggregation data.
- **B.** The Open API is defined by an OpenAPI specification and exposes newer resources that are not available through ERS.
- **C.** The Open API uses SOAP/XML exclusively and is intended for integration with third-party SIEM and SOAR platforms.
- **D.** The Open API replaces all ERS endpoints and removes HTTP Basic authentication in favor of SAML-only single sign-on.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Open APIs are served from the Policy Administration Node and provide read/write resources well beyond syslog, including configuration and deployment objects. Reference: <https://www.cisco.com/c/en/us/td/docs/security/ise/3-3/api_reference/Cisco_ISE_API_Reference_Guide.html>
- **B.** ISE Open APIs are published with a Swagger/OpenAPI specification and progressively expose new administrative and operational resources (for example, CSRF settings, deployment, and newer policy objects) that ERS does not cover. Reference: <https://developer.cisco.com/docs/identity-services-engine/latest/introduction-to-open-api/>
- **C.** Open APIs are RESTful with JSON payloads defined by OpenAPI, not SOAP/XML, and they target general automation use cases. Reference: <https://developer.cisco.com/docs/identity-services-engine/latest/introduction-to-open-api/>
- **D.** ERS remains supported alongside Open API, and Open API continues to accept HTTP Basic authentication rather than requiring SAML SSO. Reference: <https://developer.cisco.com/docs/identity-services-engine/latest/introduction-to-open-api/>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-435%20bc548b91%5D%20Starting%20with%20Cisco%20ISE%203.1%2C%20Cisco%20introduced%20the%20Open%20API%20a&exam=300-435&question=bc548b91>)

</details>

## <a id="q-cfe1bc6e"></a>Question 6 · ID cfe1bc6e

*Domain: Device-Level Network Automation*

An engineer must schedule an on-box Python 3 snapshot script in Guest Shell to run every 300 seconds from the moment the device boots, using Embedded Event Manager. Which EEM event detector meets this requirement?

- **A.** event timer watchdog time 300
- **B.** event timer countdown time 300
- **C.** event syslog pattern '300'
- **D.** event timer absolute time 300

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** The watchdog timer fires repeatedly every N seconds starting when the policy is registered, making it the correct detector for a recurring 300-second interval. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/network-mgmt/configuration/xe-17/nm-xe-17-book/nm-eem-policy-cli.html>
- **B.** A countdown timer fires only once after the specified number of seconds elapses and then the policy must be re-registered to run again. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/network-mgmt/configuration/xe-17/nm-xe-17-book/nm-eem-policy-cli.html>
- **C.** The syslog event detector triggers only when a matching log message is generated; it has no relationship to elapsed time or periodic scheduling. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/network-mgmt/configuration/xe-17/nm-xe-17-book/nm-eem-policy-cli.html>
- **D.** An absolute timer fires at a specific wall-clock time of day rather than on a repeating relative interval from policy start. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/network-mgmt/configuration/xe-17/nm-xe-17-book/nm-eem-policy-cli.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-435%20cfe1bc6e%5D%20An%20engineer%20must%20schedule%20an%20on-box%20Python%203%20snapshot%20script&exam=300-435&question=cfe1bc6e>)

</details>

## <a id="q-df167eb0"></a>Question 7 · ID df167eb0

*Domain: Controller-Based Network Automation*

A compliance-monitoring script uses the Cisco ISE ERS API to move a non-compliant host, whose endpoint resource ID is 12345678-90ab-cdef-1234-567890abcdef, into the 'Quarantined\_Systems' endpoint identity group. Which request implements this change?

- **A.** POST /ers/config/endpointgroup/Quarantined\_Systems with the endpoint MAC address in the request body
- **B.** GET /ers/config/endpoint?filter=mac.EQ.{mac}&amp;groupId={quarantineGroupId}
- **C.** DELETE /ers/config/endpoint/12345678-90ab-cdef-1234-567890abcdef followed by POST to the quarantine group
- **D.** PUT /ers/config/endpoint/12345678-90ab-cdef-1234-567890abcdef with a body that sets the groupId to the UUID of Quarantined\_Systems

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** The endpointgroup resource is used to create or read group definitions, not to add endpoints; group membership is a property of the endpoint object. Reference: <https://developer.cisco.com/docs/identity-services-engine/latest/endpointgroup/>
- **B.** ERS filter parameters are read-only and restrict GET results; they cannot mutate endpoint group membership. Reference: <https://developer.cisco.com/docs/identity-services-engine/latest/endpoint/>
- **C.** DELETE removes the endpoint learned by ISE and breaks historical context; re-creating a bare object in a group is unnecessary because PUT supports in-place updates. Reference: <https://developer.cisco.com/docs/identity-services-engine/latest/endpoint/>
- **D.** Re-grouping an endpoint is performed by updating the endpoint resource with a PUT to /ers/config/endpoint/{id}; the payload includes the ERSEndPoint object with a groupId attribute set to the identity-group UUID, which ISE uses in authorization policy to assign the quarantine VLAN or SGT. Reference: <https://developer.cisco.com/docs/identity-services-engine/latest/endpoint/>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-435%20df167eb0%5D%20A%20compliance-monitoring%20script%20uses%20the%20Cisco%20ISE%20ERS%20API%20to&exam=300-435&question=df167eb0>)

</details>

## <a id="q-7a39fd09"></a>Question 8 · ID 7a39fd09

*Domain: Device-Level Network Automation*

A Python script using requests.Session() authenticates to vManage and then successfully issues GET calls to /dataservice/device and /dataservice/template/feature. However, every POST it sends to create a feature template returns HTTP 403 Forbidden. Which cause is most consistent with this behavior?

- **A.** The X-XSRF-TOKEN header obtained from /dataservice/client/token was not included on the POST request.
- **B.** The netadmin role grants read access only, so write operations require a separately provisioned API-only role.
- **C.** The JSESSIONID cookie expires after the first request and must be refreshed through /j\_security\_check before every POST.
- **D.** The Content-Type header must be application/xml for write operations against the /dataservice API.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** vManage permits read-only GETs using only the JSESSIONID cookie but requires the XSRF token for any state-changing method; a missing token produces 403 Forbidden solely on POST, PUT, and DELETE. Reference: <https://developer.cisco.com/docs/sdwan/authentication/>
- **B.** netadmin includes full read and write privileges on vManage; role scoping is not the cause of GET succeeding while all POSTs fail. Reference: <https://www.cisco.com/c/en/us/td/docs/routers/sdwan/configuration/system-interface/ios-xe-17/systems-interfaces-book-xe-sdwan/user-access-authentication.html>
- **C.** JSESSIONID is a persistent session cookie and remains valid for the duration of the session; if it had expired, subsequent GETs would also fail with 401 or redirect to login. Reference: <https://developer.cisco.com/docs/sdwan/authentication/>
- **D.** The vManage /dataservice API consumes and produces JSON; an incorrect Content-Type typically returns 415 Unsupported Media Type rather than 403. Reference: <https://developer.cisco.com/docs/sdwan/>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-435%207a39fd09%5D%20A%20Python%20script%20using%20requests.Session()%20authenticates%20to%20vM&exam=300-435&question=7a39fd09>)

</details>

## <a id="q-72f6539a"></a>Question 9 · ID 72f6539a

*Domain: Network Automation Foundation*

A telemetry developer needs to stream an IOS XE platform counter that is exposed only through the Cisco-IOS-XE-native YANG module and is not present in any OpenConfig or IETF model. Which statement correctly describes the behavioral implication for the gNMI Subscribe RPC?

- **A.** gNMI rejects Cisco-IOS-XE-native paths because only OpenConfig and IETF modules may be used with the Subscribe RPC.
- **B.** The path is valid on IOS XE but collectors built around OpenConfig schemas must add a vendor-specific decoder to ingest it.
- **C.** Native YANG paths require JSON\_IETF encoding while OpenConfig paths require PROTO encoding on IOS XE.
- **D.** The device converts the native path to the equivalent OpenConfig path at run time before streaming updates to the collector.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** gNMI is schema-agnostic at the transport layer and carries any YANG path advertised by the target in Capabilities, including Cisco-IOS-XE-native paths. Reference: <https://github.com/openconfig/reference/blob/master/rpc/gnmi/gnmi-specification.md>
- **B.** Native IOS XE paths reflect CLI-derived structures and leaves that are not represented in OpenConfig, so the data can be streamed successfully but downstream pipelines keyed to OpenConfig schemas require a vendor-specific mapping or decoder. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/prog/configuration/1712/b_1712_programmability_cg/model_driven_telemetry.html>
- **C.** Encoding selection is independent of the model family; IOS XE supports JSON\_IETF and other encodings for both OpenConfig and native paths where implemented. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/prog/configuration/1712/b_1712_programmability_cg/model_driven_telemetry.html>
- **D.** IOS XE does not perform automatic native-to-OpenConfig path translation; the collector receives updates at the exact path that was subscribed. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/prog/configuration/1712/b_1712_programmability_cg/model_driven_telemetry.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-435%2072f6539a%5D%20A%20telemetry%20developer%20needs%20to%20stream%20an%20IOS%20XE%20platform%20cou&exam=300-435&question=72f6539a>)

</details>

## <a id="q-e28f9871"></a>Question 10 · ID e28f9871

*Domain: AI in Automation*

An engineer must expose per-client RF statistics from a Catalyst 9800 Wireless Controller to an external ML pipeline that feeds a custom client experience model. Which IOS XE mechanism is designed for this use case?

- **A.** Configure a model-driven telemetry subscription with an XPath targeting Cisco-IOS-XE-wireless-client-oper and a gRPC dial-out receiver.
- **B.** Forward the controller syslog stream at severity 6 to the ML platform and parse the client association messages.
- **C.** Enable SNMPv2c traps for the CISCO-LWAPP-DOT11-CLIENT-MIB and poll the WLC every five minutes.
- **D.** Schedule an EEM applet to run 'show wireless client summary' every 60 seconds and email the output to the ML platform.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Model-driven telemetry on IOS XE streams YANG-modeled operational data such as Cisco-IOS-XE-wireless-client-oper at configurable intervals to an external collector over gRPC or NETCONF, enabling near real-time input to ML pipelines. Reference: <https://www.cisco.com/c/en/us/td/docs/wireless/controller/9800/17-12/config-guide/b_wl_17_12_cg/m_model_driven_telemetry.html>
- **B.** Syslog carries event messages, not the continuous, structured per-client RF counters required by an ML feature pipeline; it is not the sanctioned telemetry interface on IOS XE. Reference: <https://www.cisco.com/c/en/us/td/docs/wireless/controller/9800/17-12/config-guide/b_wl_17_12_cg/m_syslog.html>
- **C.** SNMP polling on legacy MIBs delivers limited client RF attributes and is not the recommended ingestion path for ML analytics on the 9800, which standardizes on YANG-based telemetry. Reference: <https://www.cisco.com/c/en/us/td/docs/wireless/controller/9800/17-12/config-guide/b_wl_17_12_cg/m_snmp.html>
- **D.** EEM CLI scraping produces unstructured text on a fixed schedule; it is not model-driven, lacks standardized schemas, and is unsuitable as a scalable feed for an ML pipeline. Reference: <https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/eem/configuration/xe-17/eem-xe-17-book.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-435%20e28f9871%5D%20An%20engineer%20must%20expose%20per-client%20RF%20statistics%20from%20a%20Cata&exam=300-435&question=e28f9871>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Cisco. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← Cisco exams](../README.md) · [All exams](../../README.md)
