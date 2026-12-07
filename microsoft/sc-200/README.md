[← Microsoft exams](../README.md) · [All exams](../../README.md)

# Microsoft SC-200: Security Ops Analyst Associate — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [20 more free questions and the full practice exam](<https://nex-arc-learning.com/microsoft/sc-200>)

## <a id="q-f2e37a95"></a>Question 1 · ID f2e37a95

*Domain: Respond to security incidents*

Your company uses Microsoft Purview Insider Risk Management. Investigators finished reviewing Case7 and found that User11 shared a pricing sheet by mistake. The legal team doesn't need to review the case, but the IT service management team requires a ticket record for every insider risk case in the company's ServiceNow instance. The recommended flows are available. What should you do?

- **A.** Run the ServiceNow Automate flow
- **B.** Add the ITSM team as Case7 contributors
- **C.** Send User11 an email reminder notice
- **D.** Escalate Case7 for legal investigation

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** On the case action toolbar, you select Automate to run a Power Automate flow. A recommended flow creates a record for an Insider Risk Management case in ServiceNow, and flows can share case information with other applications. References: <https://learn.microsoft.com/en-us/purview/insider-risk-management-cases> and <https://learn.microsoft.com/en-us/purview/insider-risk-management-settings>
- **B.** Contributors are reviewers who get temporary access to the case. Adding them doesn't create a ServiceNow record. Reference: <https://learn.microsoft.com/en-us/purview/insider-risk-management-cases>
- **C.** An email notice is sent to the user associated with the case, for example to point them to training. It doesn't create a ticket record. References: <https://learn.microsoft.com/en-us/purview/insider-risk-management-notices> and <https://learn.microsoft.com/en-us/purview/insider-risk-management-cases>
- **D.** Escalation is for when you need extra legal review for the user's risk activity, and it opens a new eDiscovery (Premium) case. References: <https://learn.microsoft.com/en-us/purview/insider-risk-management-cases> and <https://learn.microsoft.com/en-us/purview/edisc>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSC-200%20f2e37a95%5D%20Your%20company%20uses%20Microsoft%20Purview%20Insider%20Risk%20Management.&exam=SC-200&question=f2e37a95>)

</details>

## <a id="q-e33ce810"></a>Question 2 · ID e33ce810

*Domain: Perform threat hunting*

You have devices onboarded to Microsoft Defender for Endpoint. You need accounts with more than 20 failed logons in DeviceLogonEvents during the past day. A teammate wrote: DeviceLogonEvents \| where Timestamp &gt; ago(1d) and ActionType == "LogonFailed" \| where count() &gt; 20 \| summarize by AccountName. The query fails before it returns any results. How should you fix the query?

- **A.** Use take 20 after sorting by count.
- **B.** Summarize by DeviceName, then filter it.
- **C.** Filter count() &gt; 20, then summarize.
- **D.** Summarize, then filter the count.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Incorrect. take returns a fixed number of rows rather than the groups above a threshold. It also needs a count that summarize must create first. References: <https://learn.microsoft.com/en-us/kusto/query/take-operator> and <https://learn.microsoft.com/en-us/kusto/query/summarize-operator>
- **B.** Incorrect. The grouping columns determine what the count represents. Grouping by DeviceName counts failures per device, not per account. Reference: <https://learn.microsoft.com/en-us/kusto/query/summarize-operator>
- **C.** Incorrect. This is the current order. An aggregate count doesn't exist in the individual event rows before summarize creates it. Reference: <https://learn.microsoft.com/en-us/kusto/query/summarize-operator>
- **D.** Correct. The count is created by the summarize operator, so it doesn't exist in the source event rows. Use summarize FailedCount = count() by AccountName, and then apply where FailedCount &gt; 20 to the resulting groups. References: <https://learn.microsoft.com/en-us/kusto/query/summarize-operator> and <https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-query-language> and <https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-devicelogonevents-table>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSC-200%20e33ce810%5D%20You%20have%20devices%20onboarded%20to%20Microsoft%20Defender%20for%20Endpoin&exam=SC-200&question=e33ce810>)

</details>

## <a id="q-0db2c3db"></a>Question 3 · ID 0db2c3db

*Domain: Manage a security operations environment*

You have a Microsoft Sentinel workspace. A firewall named FW1 sends CEF messages to a Linux forwarder named VM1 that runs both CEF via AMA and Syslog via AMA, and FW1 events are duplicated across CommonSecurityLog and Syslog. FW1 supports choosing its target facility. You need to remove the duplicates. The solution must avoid adding KQL processing to the data collection rules (DCRs). What should you do first?

- **A.** Upgrade the AMA on VM1.
- **B.** Add a Syslog transformation.
- **C.** Change FW1's CEF facility.
- **D.** Create a second workspace for FW1.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Agent upgrades change how ProcessName identifies CEF headers, but they do not stop two DCRs from collecting the same facility. Reference: <https://learn.microsoft.com/en-us/azure/sentinel/cef-syslog-ama-overview>
- **B.** An ingestion-time transformation is the documented option when the facility cannot change, and it adds the KQL processing that the requirement rules out. References: <https://learn.microsoft.com/en-us/azure/sentinel/cef-syslog-ama-overview> and <https://learn.microsoft.com/en-us/azure/azure-monitor/essentials/data-collection-rule-overview>
- **C.** When the source supports it, the documented fix is to send CEF on a facility that the Syslog DCR does not collect and to configure each DCR with only its relevant facility, which needs no transformation. Reference: <https://learn.microsoft.com/en-us/azure/sentinel/cef-syslog-ama-overview>
- **D.** A separate workspace splits the data but still ingests FW1 twice if both DCRs collect its facility. Reference: <https://learn.microsoft.com/en-us/azure/azure-monitor/essentials/data-collection-rule-overview>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSC-200%200db2c3db%5D%20You%20have%20a%20Microsoft%20Sentinel%20workspace.%20A%20firewall%20named%20FW&exam=SC-200&question=0db2c3db>)

</details>

## <a id="q-655c3876"></a>Question 4 · ID 655c3876

*Domain: Perform threat hunting*

Your company uses Microsoft Defender XDR. A SOC manager wants to assess how promptly the team responds to alerts associated with a specific tracked threat, ideally seeing alerts resolved within a few days. You need to show the manager a chart in the threat analytics report that plots related active and resolved alerts over time. Which chart should you use?

- **A.** The Related incidents chart
- **B.** The Alerts over time chart
- **C.** The Recommended actions chart
- **D.** The Endpoints exposure chart

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Incorrect. Related incidents shows the number of active alerts, the active incidents they belong to, and their severity. It doesn't plot resolution over time. Reference: <https://learn.microsoft.com/en-us/defender-xdr/threat-analytics>
- **B.** Correct. The Alerts over time chart shows the number of related Active and Resolved alerts over time. The number of resolved alerts indicates how quickly the organization responds to alerts associated with the threat. References: <https://learn.microsoft.com/en-us/defender-xdr/threat-analytics> and <https://learn.microsoft.com/en-us/defender-xdr/incidents-overview>
- **C.** Incorrect. Recommended actions shows the action status or points for Secure Score-tracked mitigations. It doesn't track alert resolution. References: <https://learn.microsoft.com/en-us/defender-xdr/threat-analytics> and <https://learn.microsoft.com/en-us/defender-xdr/microsoft-secure-score>
- **D.** Incorrect. Endpoints exposure shows the number of vulnerable devices. It measures weaknesses, not alert resolution. References: <https://learn.microsoft.com/en-us/defender-xdr/threat-analytics> and <https://learn.microsoft.com/en-us/defender-vulnerability-management/defender-vulnerability-management>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSC-200%20655c3876%5D%20Your%20company%20uses%20Microsoft%20Defender%20XDR.%20A%20SOC%20manager%20want&exam=SC-200&question=655c3876>)

</details>

## <a id="q-f8d978dd"></a>Question 5 · ID f8d978dd

*Domain: Respond to security incidents*

You have an Azure subscription that uses Microsoft Defender for Cloud. You are creating a suppression rule for an alert type that a benign backup tool triggers on VM9. The same alert type on any other virtual machine in the subscription must still appear as an active alert. You need to configure the suppression rule to meet the requirement. What should you configure in the rule?

- **A.** Set the rule expiration
- **B.** Apply the rule to the subscription
- **C.** Add an entity condition for VM9
- **D.** Select All alert types

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** An expiration date controls how long the rule runs. It doesn't limit which resources the rule matches. Reference: <https://learn.microsoft.com/en-us/azure/defender-for-cloud/alerts-suppression-rules>
- **B.** The rule already applies at the subscription scope, which would include every machine unless an entity condition narrows it. References: <https://learn.microsoft.com/en-us/azure/defender-for-cloud/alerts-suppression-rules> and <https://learn.microsoft.com/en-us/azure/defender-for-cloud/manage-respond-alerts>
- **C.** When you create a suppression rule, you can add entity conditions to limit the rule to specific resources or entity values, so other machines still generate active alerts. Reference: <https://learn.microsoft.com/en-us/azure/defender-for-cloud/alerts-suppression-rules>
- **D.** Selecting All applies the rule to every alert type, which broadens suppression instead of limiting it to VM9. References: <https://learn.microsoft.com/en-us/azure/defender-for-cloud/alerts-suppression-rules> and <https://learn.microsoft.com/en-us/azure/defender-for-cloud/alerts-reference>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSC-200%20f8d978dd%5D%20You%20have%20an%20Azure%20subscription%20that%20uses%20Microsoft%20Defender%20&exam=SC-200&question=f8d978dd>)

</details>

## <a id="q-d099a1e1"></a>Question 6 · ID d099a1e1

*Domain: Manage a security operations environment*

Your company has a Microsoft Sentinel workspace onboarded to the Microsoft Defender portal. You are creating a custom detection rule whose query joins the EmailEvents table from Microsoft Defender for Office 365 with a custom Sentinel table named PartnerDomains\_CL. The rule must meet the following requirements: - Keep the join with EmailEvents. - Run at least once every six hours. - Run as few times per day as possible. Which frequency should you select?

- **A.** Every 3 hours
- **B.** Custom, every 6 hours
- **C.** Continuous (NRT)
- **D.** Every hour

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct. Custom frequency is available only if the rule is based only on data that is ingested to Microsoft Sentinel. EmailEvents contains events about the processing of emails on Microsoft Defender for Office 365, so the rule uses the fixed choices: every 24 hours, every 12 hours, every 3 hours, every hour or Continuous (NRT). Every 3 hours is the least frequent of these that still runs at least once every six hours. References: <https://learn.microsoft.com/en-us/defender-xdr/custom-detection-rules> and <https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-emailevents-table>
- **B.** Incorrect. Microsoft Sentinel customers who onboard to Microsoft Defender can select Custom frequency only when the rule is based only on data that Microsoft Sentinel ingests. EmailEvents holds Defender for Office 365 email processing events, so Custom isn't available while the join is kept. References: <https://learn.microsoft.com/en-us/defender-xdr/custom-detection-rules> and <https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-emailevents-table>
- **C.** Incorrect. A query can run continuously only if it references one table only and doesn't use joins, unions or the externaldata operator. This query uses the join operator, which merges the rows of two tables by matching values of the specified columns, to combine EmailEvents with PartnerDomains\_CL. References: <https://learn.microsoft.com/en-us/defender-xdr/custom-detection-rules> and <https://learn.microsoft.com/en-us/kusto/query/join-operator>
- **D.** Incorrect. Every hour is a supported frequency for a rule that includes Defender data, but it runs the rule 24 times a day. Every 3 hours also meets the six-hour requirement with fewer runs. Reference: <https://learn.microsoft.com/en-us/defender-xdr/custom-detection-rules>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSC-200%20d099a1e1%5D%20Your%20company%20has%20a%20Microsoft%20Sentinel%20workspace%20onboarded%20to&exam=SC-200&question=d099a1e1>)

</details>

## <a id="q-1625de5b"></a>Question 7 · ID 1625de5b

*Domain: Respond to security incidents*

Your eDiscovery search reports several hundred partially indexed items, including image files and encrypted attachments, in its statistics. An investigator wants to open some of these items in the search sample view to decide whether they are relevant before including them in the delivered evidence. You need to tell the investigator how to view them. What should you say?

- **A.** Select Generate statistics again
- **B.** Open them in the Sample tab
- **C.** Export them to view them
- **D.** Search them by keyword, then preview

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Statistics show counts of partially indexed items but don't make them previewable. References: <https://learn.microsoft.com/en-us/purview/edisc-search-results> and <https://learn.microsoft.com/en-us/purview/edisc-ref-partially-indexed-items>
- **B.** The documentation states that partially indexed items can't be previewed. Reference: <https://learn.microsoft.com/en-us/purview/edisc-ref-partially-indexed-items>
- **C.** You can't preview partially indexed items; to view partially indexed items returned by a search, you need to export the search results. References: <https://learn.microsoft.com/en-us/purview/edisc-ref-partially-indexed-items> and <https://learn.microsoft.com/en-us/purview/edisc-search-query>
- **D.** Partially indexed content can't be matched reliably by keyword because its content isn't fully indexed. References: <https://learn.microsoft.com/en-us/purview/edisc-ref-partially-indexed-items> and <https://learn.microsoft.com/en-us/purview/edisc-search-query>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSC-200%201625de5b%5D%20Your%20eDiscovery%20search%20reports%20several%20hundred%20partially%20ind&exam=SC-200&question=1625de5b>)

</details>

## <a id="q-8107e872"></a>Question 8 · ID 8107e872

*Domain: Manage a security operations environment*

You create an alert tuning rule from an alert raised when Defender for Endpoint blocked UpdateHelper.exe, an approved tool. The Successful rule creation page appears after you save the rule. Future blocks of UpdateHelper.exe, which updates line-of-business apps, must be prevented on the device groups where the tool is approved. What should you do on this page?

- **A.** Select the file evidence and its scope, then save.
- **B.** Select the alerting device as the only evidence.
- **C.** Leave the page; the rule allows the file.
- **D.** Select Resolve alert again for the alert type.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** On the Successful rule creation page, add alert-related IOCs to an allow list: select the file in Select evidence (IOC) to allow list, define the scope to apply to, and select Save. Reference: <https://learn.microsoft.com/en-us/defender-xdr/investigate-alerts>
- **B.** An allow indicator for a file helps prevent Defender for Endpoint from blocking trusted files, so the file is the evidence to allow. Reference: <https://learn.microsoft.com/en-us/defender-endpoint/defender-endpoint-false-positives-negatives>
- **C.** The tuning rule changes alert handling; preventing future blocks requires adding the evidence as an allow indicator. References: <https://learn.microsoft.com/en-us/defender-xdr/investigate-alerts> and <https://learn.microsoft.com/en-us/defender-endpoint/indicators-overview>
- **D.** Resolve alert sets matching alerts and incidents to resolved status, which doesn't allow the file. Reference: <https://learn.microsoft.com/en-us/defender-xdr/investigate-alerts>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSC-200%208107e872%5D%20You%20create%20an%20alert%20tuning%20rule%20from%20an%20alert%20raised%20when%20De&exam=SC-200&question=8107e872>)

</details>

## <a id="q-d48e019e"></a>Question 9 · ID d48e019e

*Domain: Respond to security incidents*

You have a Microsoft 365 E5 subscription that uses Microsoft Defender for Endpoint Plan 2. Several high-value servers were onboarded in restricted mode. Before an incident drill, you need to identify which security operations are restricted on each server, so that analysts know which response actions they can use on each one. What should you review for each server?

- **A.** The Restricted security operations tag on the device
- **B.** The device page's Security operations information
- **C.** The live response command log for each server
- **D.** Action center History for actions that failed

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Incorrect. The tag only flags that a device has limited functionality. The detailed list of restricted controls is in View security operations information. Reference: <https://learn.microsoft.com/en-us/defender-endpoint/restrict-response-actions-high-value-assets>
- **B.** Correct. A device page shows a Security operations status of Full or Restricted, and View security operations information displays every security control and its current status. The RestrictedDeviceSecurityOperations property in advanced hunting shows the same restrictions. Reference: <https://learn.microsoft.com/en-us/defender-endpoint/restrict-response-actions-high-value-assets>
- **C.** Incorrect. The command log records commands that were run in a live response session; it doesn't list the security operations that the onboarding package restricted. References: <https://learn.microsoft.com/en-us/defender-endpoint/live-response> and <https://learn.microsoft.com/en-us/defender-endpoint/restrict-response-actions-high-value-assets>
- **D.** Incorrect. Action center lists submitted actions and their results. The restricted operations themselves are shown on the device page's security operations information. References: <https://learn.microsoft.com/en-us/defender-endpoint/respond-machine-alerts> and <https://learn.microsoft.com/en-us/defender-endpoint/restrict-response-actions-high-value-assets>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSC-200%20d48e019e%5D%20You%20have%20a%20Microsoft%20365%20E5%20subscription%20that%20uses%20Microsoft&exam=SC-200&question=d48e019e>)

</details>

## <a id="q-3f658517"></a>Question 10 · ID 3f658517

*Domain: Manage a security operations environment*

You have Microsoft Defender for Endpoint Plan 2 with custom data collection. RuleSrv targets devices that have the dynamic tag CustomNet, and Asset Rule Management shows that the tag rule ran 30 minutes ago and tagged SRV1, SRV2, and SRV3. RuleSrv was created two days ago, and no EDR exclusions are configured. SRV1 and SRV2 run Windows Server 2022 and send events, but SRV3, which runs Windows Server 2016, sends none. What explains this?

- **A.** Windows Server 2016 isn't a supported OS for it.
- **B.** It reached the 75,000-event limit.
- **C.** Its dynamic tag rule hasn't run yet.
- **D.** Path exclusions for EDR block its collection.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Custom data collection supports Windows 10 and 11 with client version 10.8805 or later and Windows Server 2019 and later, so a Windows Server 2016 device isn't eligible. Reference: <https://learn.microsoft.com/en-us/defender-endpoint/create-custom-data-collection-rules>
- **B.** Reaching the limit stops a rule's telemetry after events were collected, but SRV3 has sent no events at all. Reference: <https://learn.microsoft.com/en-us/defender-endpoint/create-custom-data-collection-rules>
- **C.** The tag rule ran 30 minutes ago and tagged SRV3, so device targeting isn't the cause. Reference: <https://learn.microsoft.com/en-us/defender-endpoint/create-custom-data-collection-rules>
- **D.** EDR exclusions can prevent custom collection from initializing, but no EDR exclusions are configured in this environment. Reference: <https://learn.microsoft.com/en-us/defender-endpoint/create-custom-data-collection-rules>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BSC-200%203f658517%5D%20You%20have%20Microsoft%20Defender%20for%20Endpoint%20Plan%202%20with%20custom%20&exam=SC-200&question=3f658517>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Microsoft. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← Microsoft exams](../README.md) · [All exams](../../README.md)
