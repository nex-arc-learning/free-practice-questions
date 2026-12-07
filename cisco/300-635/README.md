[← Cisco exams](../README.md) · [All exams](../../README.md)

# Cisco 300-635: DCAUTO – Data Center Automation — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [10 more free questions and the full practice exam](<https://nex-arc-learning.com/cisco/300-635>)

## <a id="q-b2b8efba"></a>Question 1 · ID b2b8efba

*Domain: Network Automation Foundation*

An automation workflow must push a small troubleshooting helper file from an operations server onto a Cisco Nexus 9000 switch's bootflash using gNOI rather than SCP. Which gNOI service and RPC accomplish this transfer?

- **A.** File service with the Get RPC
- **B.** File service with the Put RPC
- **C.** System service with the SetPackage RPC
- **D.** OS service with the Install RPC

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Get streams a file from the device to the client; it is used to pull files off the switch, not to push them onto it (Reference: <https://github.com/openconfig/gnoi/blob/main/file/file.proto>).
- **B.** The gNOI File service defines a Put RPC that streams a file from the client to the target device's filesystem, including a hash for integrity verification, providing a native gRPC alternative to SCP for inbound file transfer (Reference: <https://github.com/openconfig/gnoi/blob/main/file/file.proto>).
- **C.** SetPackage installs an executable package (such as a Docker package on supported platforms) and runs install hooks; it is not a generic file copy operation (Reference: <https://github.com/openconfig/gnoi/blob/main/system/system.proto>).
- **D.** OS.Install streams a complete NX-OS image and is purpose-built for software upgrade; it is not used for arbitrary helper or troubleshooting files (Reference: <https://github.com/openconfig/gnoi/blob/main/os/os.proto>).

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-635%20b2b8efba%5D%20An%20automation%20workflow%20must%20push%20a%20small%20troubleshooting%20hel&exam=300-635&question=b2b8efba>)

</details>

## <a id="q-33c250ff"></a>Question 2 · ID 33c250ff

*Domain: Infrastructure as Code*

A Terraform configuration uses the CiscoDevNet/nxos provider to manage an nxos\_physical\_interface resource for Ethernet1/8 on a Nexus 9000. After a hardware replacement, the engineer must force Terraform to delete the managed object on the switch and recreate it on the next apply, without editing the .tf files. Which command achieves this?

- **A.** terraform refresh -target=nxos\_physical\_interface.eth1\_8
- **B.** terraform apply -replace=nxos\_physical\_interface.eth1\_8
- **C.** terraform state rm nxos\_physical\_interface.eth1\_8
- **D.** terraform import nxos\_physical\_interface.eth1\_8 sys/intf/phys-\[eth1/8\]

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** terraform refresh only reconciles state with the real infrastructure; it never plans a destroy/recreate of a resource. Reference: <https://developer.hashicorp.com/terraform/cli/commands/refresh>
- **B.** The -replace=ADDRESS option (introduced in Terraform 0.15.2) marks the addressed resource for destruction and recreation during the next apply, which is the supported replacement for the deprecated 'terraform taint' command. Reference: <https://developer.hashicorp.com/terraform/cli/commands/plan#replace-address>
- **C.** state rm only forgets the resource from Terraform state so that Terraform no longer manages it; the managed object remains on the switch and is not recreated. Reference: <https://developer.hashicorp.com/terraform/cli/commands/state/rm>
- **D.** import brings an existing object under Terraform management but does not destroy and recreate it. Reference: <https://developer.hashicorp.com/terraform/cli/commands/import>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-635%2033c250ff%5D%20A%20Terraform%20configuration%20uses%20the%20CiscoDevNet%2Fnxos%20provider&exam=300-635&question=33c250ff>)

</details>

## <a id="q-eb67a360"></a>Question 3 · ID eb67a360

*Domain: Operations*

Which statement accurately describes the capability boundary of the Cisco ACI Simulator when it is used to validate a new tenant design before production rollout?

- **A.** It can model only a single tenant at a time, so multi-tenant designs must be tested directly on a production APIC cluster.
- **B.** It exposes only the APIC GUI; the REST API is disabled in the simulator image to prevent unintended automation against demo fabrics.
- **C.** It mirrors the production fabric one-to-one, including full hardware data-plane forwarding through the simulated leaf and spine nodes.
- **D.** It emulates the APIC controller and the policy model end-to-end but does not forward production data-plane traffic between endpoints.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** The simulator supports the full multi-tenant object model, including fvTenant, fvCtx, fvBD, fvAEPg, and vzBrCP, with no single-tenant restriction (Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/aci/apic/6x/aci-fundamentals/cisco-aci-fundamentals-60x/policy-model-60x.html>).
- **B.** The REST API is fully available on the simulator and is one of the main reasons engineers use it to validate Ansible, Terraform, and Python tooling (.
- **C.** The simulator has no physical ASICs; it can model policy and verify configuration but cannot forward tenant data-plane traffic, so 'full hardware data-plane forwarding' is not provided (Reference: <https://www.cisco.com/c/en/us/td/docs/switches/datacenter/aci/apic/sw/kb/b_Kb_Aci_Simulator.html>).
- **D.** The simulator runs the APIC software and the simulated leaf/spine switches so the full management information tree, policy resolution, and REST API behave as on a real fabric, but there is no ASIC and therefore no real packet forwarding between attached endpoints (Reference: <https://www.cisco.com/c/en/us/td/docs/switches/datacenter/aci/apic/sw/kb/b_Kb_Aci_Simulator.html>).

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-635%20eb67a360%5D%20Which%20statement%20accurately%20describes%20the%20capability%20boundary&exam=300-635&question=eb67a360>)

</details>

## <a id="q-9359b763"></a>Question 4 · ID 9359b763

*Domain: AI in Automation*

An AI agent receives the natural-language request 'return every EPG in tenant Prod' and must emit the correct APIC REST GET URL via a tool call. Which URL pattern returns all fvAEPg objects scoped to tenant Prod in a single request?

- **A.** GET /api/mo/uni/tn-Prod/epg-all.json
- **B.** GET /api/class/fvTenant.json?rsp-subtree-class=fvAEPg
- **C.** GET /api/mo/uni/tn-Prod.json?query-target=subtree&amp;target-subtree-class=fvAEPg
- **D.** GET /api/node/class/fvAEPg.json?query-target-filter=name(Prod)

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** There is no 'epg-all' container in the ACI MIT; EPGs live under application profiles (ap-&lt;name&gt;/epg-&lt;name&gt;) and cannot be aggregated by a fabricated DN. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/aci/apic/all/apic-rest-api-configuration-guide/cisco-apic-rest-api-configuration-guide-42x-and-later/m_using_the_rest_api.html>
- **B.** A class query against fvTenant returns every tenant in the fabric (not just Prod), and rsp-subtree-class includes fvAEPg children for all of them rather than scoping to one tenant. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/aci/apic/all/apic-rest-api-configuration-guide/cisco-apic-rest-api-configuration-guide/m_composing_rest_api_queries.html>
- **C.** Anchoring the query at the tenant DN uni/tn-Prod with query-target=subtree and target-subtree-class=fvAEPg returns only the EPGs that live under that tenant, which is the documented scoping pattern for MO-based subtree queries. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/aci/apic/all/apic-rest-api-configuration-guide/cisco-apic-rest-api-configuration-guide/m_composing_rest_api_queries.html>
- **D.** This filters EPGs whose own name is 'Prod' across the entire fabric; it does not scope to EPGs that belong to tenant Prod, and the filter syntax is also malformed (eq(fvAEPg.name,'Prod') would be required).

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-635%209359b763%5D%20An%20AI%20agent%20receives%20the%20natural-language%20request%20'return%20ev&exam=300-635&question=9359b763>)

</details>

## <a id="q-b228c8a1"></a>Question 5 · ID b228c8a1

*Domain: Infrastructure as Code*

A Jinja2 template renders MDS zone members for NDFC. Some entries in the 'members' list include an 'alias' key, while others do not include the key at all because the source-of-truth data is sparse. The template must emit 'member fcalias &lt;alias&gt; vsan &lt;id&gt;' when the alias exists and 'member pwwn &lt;pwwn&gt; vsan &lt;id&gt;' otherwise. Which Jinja2 construct safely handles the missing key?

- **A.** {% if m\['alias'\] != '' %}member fcalias {{ m.alias }} vsan {{ v.id }}{% else %}member pwwn {{ m.pwwn }} vsan {{ v.id }}{% endif %}
- **B.** {% if m.alias is defined %}member fcalias {{ m.alias }} vsan {{ v.id }}{% else %}member pwwn {{ m.pwwn }} vsan {{ v.id }}{% endif %}
- **C.** {% try %}member fcalias {{ m.alias }} vsan {{ v.id }}{% except %}member pwwn {{ m.pwwn }} vsan {{ v.id }}{% endtry %}
- **D.** {% if m.alias is none %}member fcalias {{ m.alias }} vsan {{ v.id }}{% else %}member pwwn {{ m.pwwn }} vsan {{ v.id }}{% endif %}

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Subscript access to a missing key returns Undefined rather than '', so the comparison can raise UndefinedError and never reliably selects the pwwn branch when alias is absent. Reference: <https://jinja.palletsprojects.com/en/stable/templates/#variables>
- **B.** The 'is defined' test returns False for attributes that do not exist on the object without raising UndefinedError, so the else branch is selected cleanly for members that lack an alias key. Reference: <https://jinja.palletsprojects.com/en/stable/templates/#jinja-tests.defined>
- **C.** Jinja2 has no try/except statement; the only built-in exception handling for missing values is the Undefined behavior plus filters like default, not template-level try blocks. Reference: <https://jinja.palletsprojects.com/en/stable/templates/#list-of-control-structures>
- **D.** 'is none' tests for a Python None value; if the alias key is absent, accessing m.alias produces an Undefined object and may raise UndefinedError before the test runs under StrictUndefined. Reference: <https://jinja.palletsprojects.com/en/stable/templates/#jinja-tests.none>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-635%20b228c8a1%5D%20A%20Jinja2%20template%20renders%20MDS%20zone%20members%20for%20NDFC.%20Some%20en&exam=300-635&question=b228c8a1>)

</details>

## <a id="q-0a3ce81d"></a>Question 6 · ID 0a3ce81d

*Domain: Network Element Programmability*

An engineer writes a Python EEM policy named monitor\_cpu.py and copies it to bootflash:eem/ on a Nexus 9000 switch. Which NX-OS command registers the file as an EEM policy so its event detector becomes active?

- **A.** python register bootflash:eem/monitor\_cpu.py
- **B.** event manager policy monitor\_cpu.py
- **C.** feature eem policy monitor\_cpu.py
- **D.** event manager applet monitor\_cpu.py

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** 'python register' is not an NX-OS configuration command; Python scripts can be sourced from the exec prompt but EEM policies are registered with the 'event manager policy' command. Reference: <https://www.cisco.com/c/en/us/td/docs/dcn/nx-os/nexus9000/104x/programmability/cisco-nexus-9000-series-nx-os-programmability-guide-release-104x/m-python-api-9x.html>
- **B.** After placing a Python (or Tcl) policy file in bootflash:eem, the global configuration command 'event manager policy &lt;filename&gt;' registers it with the EEM subsystem, which then arms the event detector declared inside the script. Reference: <https://www.cisco.com/c/en/us/td/docs/switches/datacenter/nexus9000/sw/104x/config-guides/cisco-nexus-9000-series-nx-os-system-management-configuration-guide-release-104x/m-configuring-eem.html>
- **C.** EEM is enabled by default on NX-OS and there is no 'feature eem' command; policy files are activated with 'event manager policy &lt;name&gt;' in global configuration. Reference: <https://www.cisco.com/c/en/us/td/docs/switches/datacenter/nexus9000/sw/104x/config-guides/cisco-nexus-9000-series-nx-os-system-management-configuration-guide-release-104x/m-configuring-eem.html>
- **D.** 'event manager applet' creates an inline applet whose event and actions are typed under the applet; it cannot reference an external Python file as its body.

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-635%200a3ce81d%5D%20An%20engineer%20writes%20a%20Python%20EEM%20policy%20named%20monitor_cpu.py%20&exam=300-635&question=0a3ce81d>)

</details>

## <a id="q-3369cc12"></a>Question 7 · ID 3369cc12

*Domain: Network Automation Foundation*

An administrator uses the APIC REST API to create a new VRF named 'ProdCtx' inside the tenant 'Prod' in a single POST. Which managed object hierarchy must the JSON payload reflect?

- **A.** vzBrCP containing a child fvCtx with the VRF attributes.
- **B.** fvBD containing a child fvCtx with the VRF attributes.
- **C.** fvTenant containing a child fvCtx with the VRF attributes.
- **D.** l3extOut containing a child fvCtx with the VRF attributes.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** vzBrCP is the contract class and has no parent/child relationship with fvCtx; VRFs are not nested inside contracts in the MIT (Reference: <https://pubhub.devnetcloud.com/media/apic-mim-ref-311/docs/MO-vzBrCP.html>).
- **B.** fvCtx is not a child of fvBD; rather, fvBD references a VRF through the fvRsCtx relation, so nesting fvCtx under fvBD violates the ACI object model (Reference: <https://pubhub.devnetcloud.com/media/apic-mim-ref-311/docs/MO-fvBD.html>).
- **C.** In the ACI MIT a VRF is modeled by the fvCtx class, which is a child of fvTenant (DN uni/tn-Prod/ctx-ProdCtx); a POST to /api/mo/uni/tn-Prod.json with an fvCtx child creates the VRF (Reference: <https://pubhub.devnetcloud.com/media/apic-mim-ref-311/docs/MO-fvCtx.html>).
- **D.** l3extOut models a Layer 3 external connection and references a VRF; it does not contain the fvCtx that defines the VRF itself (Reference: <https://pubhub.devnetcloud.com/media/apic-mim-ref-311/docs/MO-l3extOut.html>).

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-635%203369cc12%5D%20An%20administrator%20uses%20the%20APIC%20REST%20API%20to%20create%20a%20new%20VRF%20&exam=300-635&question=3369cc12>)

</details>

## <a id="q-763e95c2"></a>Question 8 · ID 763e95c2

*Domain: Infrastructure as Code*

After a successful 'terraform apply' that created an NDO schema, templates, and site associations through the mso provider, an administrator manually deletes one of the templates from the NDO GUI. On the next 'terraform plan', what does Terraform report and why?

- **A.** The plan fails immediately with a 404 error and refuses to continue because the state file is now corrupt.
- **B.** The plan shows that mso\_schema\_template will be recreated because state drift was detected during refresh.
- **C.** The plan automatically removes the resource from configuration so that the next apply leaves NDO unchanged.
- **D.** The plan reports 'No changes' because Terraform trusts the local state and does not query NDO until apply is invoked.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** A missing remote object is normal drift, not state corruption; the provider returns 'not found' during refresh and Terraform simply marks the resource for recreation rather than aborting the plan (Reference: <https://registry.terraform.io/providers/CiscoDevNet/mso/latest/docs/guides/getting_started>).
- **B.** Terraform refreshes each resource against the provider before planning; when the template is no longer present in NDO, the resource is marked as needing to be created again to converge real infrastructure with the declared desired state (.
- **C.** Terraform never edits the user's .tf files; drift is reconciled by reapplying the declared configuration, not by silently deleting resource blocks (Reference: <https://developer.hashicorp.com/terraform/language/state>).
- **D.** Terraform performs a refresh against the provider as part of plan by default, so an out-of-band deletion is detected before apply runs (Reference: <https://developer.hashicorp.com/terraform/cli/commands/plan>).

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-635%20763e95c2%5D%20After%20a%20successful%20'terraform%20apply'%20that%20created%20an%20NDO%20sch&exam=300-635&question=763e95c2>)

</details>

## <a id="q-81bb39ad"></a>Question 9 · ID 81bb39ad

*Domain: Network Element Programmability*

In a POAP DHCP scope serving Cisco Nexus 9000 switches, what value must be placed in DHCP Option 67 so the booting switch can retrieve and execute the POAP Python script from the file server advertised in Option 150?

- **A.** The MD5 checksum of the POAP Python script so the switch can validate the file before executing it.
- **B.** The Git commit hash that identifies which version of the artifacts the switch should pull from the file server.
- **C.** The filename (or relative path) of the POAP Python script on the file server, for example 'poap\_script.py'.
- **D.** The IPv4 address of the HTTP file server that hosts the Python script and the NX-OS images.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** The MD5 of the POAP script is embedded in the script itself (and/or a sibling .md5 file) and is not transported in DHCP options. Reference: <https://www.cisco.com/c/en/us/td/docs/switches/datacenter/nexus9000/sw/93x/fundamentals/configuration/guide/b-cisco-nexus-9000-nx-os-fundamentals-configuration-guide-93x/b-cisco-nexus-9000-nx-os-fundamentals-configuration-guide-93x_chapter_0110.html>
- **B.** DHCP options do not carry Git metadata; the publishing CI job, not DHCP, decides which commit's artifacts are present at the path referenced by Option 67.
- **C.** Option 67 (Bootfile-Name) carries the name or relative path of the file the client should download; in NX-OS POAP this is the path to the POAP Python script on the server identified by Option 150 (TFTP server list) or Option 66 (TFTP server name). Reference: <https://www.rfc-editor.org/rfc/rfc2132>
- **D.** File-server IPv4 addresses are carried in Option 150 (or as the next-server/siaddr); Option 67 is the bootfile name, not an IP address. Reference: <https://www.cisco.com/c/en/us/td/docs/switches/datacenter/nexus9000/sw/93x/fundamentals/configuration/guide/b-cisco-nexus-9000-nx-os-fundamentals-configuration-guide-93x/b-cisco-nexus-9000-nx-os-fundamentals-configuration-guide-93x_chapter_0110.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-635%2081bb39ad%5D%20In%20a%20POAP%20DHCP%20scope%20serving%20Cisco%20Nexus%209000%20switches%2C%20what&exam=300-635&question=81bb39ad>)

</details>

## <a id="q-43a40e34"></a>Question 10 · ID 43a40e34

*Domain: Operations*

A worker node uses a VXLAN-based CNI with an MTU of 1450 on the overlay interface. Pods are configured with the default 1500-byte MTU. Pod-to-pod TCP sessions across nodes stall on large transfers while small flows succeed. Which adjustment most directly resolves the packet flow problem without changing the underlay MTU?

- **A.** Disable Path MTU Discovery on the pods by setting 'ip\_no\_pmtu\_disc=1'
- **B.** Enable GRO on the pod-side veth with 'ethtool -K eth0 gro on'
- **C.** Increase the pod eth0 MTU to 1550 to accommodate VXLAN headers
- **D.** Apply TCP MSS clamping on the worker's FORWARD chain to (overlay MTU - 40) bytes

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Disabling PMTUD makes the host ignore ICMP Fragmentation Needed messages, which removes the only feedback signal that could have helped TCP adjust, making the black-hole worse. Reference: <https://www.kernel.org/doc/Documentation/networking/ip-sysctl.txt>
- **B.** Generic Receive Offload merges inbound segments for stack efficiency and has no effect on the egress MTU/MSS mismatch causing the stall. Reference: <https://www.kernel.org/doc/Documentation/networking/segmentation-offloads.txt>
- **C.** Pod MTU must be smaller than the underlay MTU once VXLAN encapsulation is added; increasing the pod MTU above the underlay would guarantee oversized encapsulated frames and more drops. Reference: <https://datatracker.ietf.org/doc/html/rfc7348>
- **D.** Clamping the MSS to the overlay's path MTU minus IP+TCP headers makes both endpoints negotiate segments that fit after VXLAN encapsulation, eliminating the silent fragmentation/black-hole that stalled large transfers. Reference: <https://www.netfilter.org/documentation/HOWTO/netfilter-extensions-HOWTO-4.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5B300-635%2043a40e34%5D%20A%20worker%20node%20uses%20a%20VXLAN-based%20CNI%20with%20an%20MTU%20of%201450%20on%20&exam=300-635&question=43a40e34>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Cisco. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← Cisco exams](../README.md) · [All exams](../../README.md)
