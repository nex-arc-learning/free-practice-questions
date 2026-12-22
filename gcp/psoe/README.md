[← GCP exams](../README.md) · [All exams](../../README.md)

# GCP PSOE: Professional Security Operations Engineer — Free Practice Questions

10 sample questions from our full practice exam, with answers and explanations. [20 more free questions and the full practice exam](<https://nex-arc-learning.com/gcp/psoe>)

## <a id="q-24a87667"></a>Question 1

*Domain: Platform operations*

During an incident review, you find that a file server connected to an external address many times eleven months ago. The logs of that period are still available in Google Security Operations (SecOps). A lookup in Google Threat Intelligence (GTI) returns the verdict Undetected for this address today. You must decide whether those old connections matter before you close the lead. What should you do?

- **A.** Repeat the lookup next week and close the lead if the verdict stays the same.
- **B.** Review the aged-off signals in the address's GTI history for the time of the connections.
- **C.** Record today's Undetected verdict as evidence in the case and close the lead.
- **D.** Read the address's current GTI Confidence Score and close the lead if it lies in the benign range below 20.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Incorrect because a second lookup again returns a current verdict. It adds nothing about the time at which the connections took place. Reference: <https://gtidocs.virustotal.com/docs/google-threat-intelligence-indicator-score>
- **B.** Correct because GTI retires expired signals from the current score but keeps them in the indicator's history. That history can show that the address was malicious when the file server connected to it, although it is Undetected today. Reference: <https://gtidocs.virustotal.com/docs/google-threat-intelligence-indicator-score>
- **C.** Incorrect because the verdict describes the signals that count today. It does not clear traffic from eleven months ago, when other signals may have been active. Reference: <https://gtidocs.virustotal.com/docs/google-threat-intelligence-indicator-score>
- **D.** Incorrect because the GTI Confidence Score is supporting evidence for the present verdict. It does not show which signals were active eleven months ago. Reference: <https://gtidocs.virustotal.com/docs/google-threat-intelligence-indicator-score>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPSOE%2024a87667%5D%20During%20an%20incident%20review%2C%20you%20find%20that%20a%20file%20server%20conne&exam=PSOE&question=24a87667>)

</details>

## <a id="q-067f7d98"></a>Question 2

*Domain: Platform operations*

You manage SOAR permissions for your Google SecOps instance in IAM. One engineer holds Chronicle API Admin and administers data feeds, parsers and detection rules every day. An internal audit now demands that this person has no rights at all on the SOAR side, neither for playbooks nor for settings, while the SIEM work continues without interruption. What should you do?

- **A.** Keep the role, and add Restricted Data Access with a condition that names one scope.
- **B.** Keep the role, and remove the engineer's group from the SOAR Group Mapping page.
- **C.** Replace the role with Chronicle SOAR Admin, and add Chronicle API Viewer for the SIEM features.
- **D.** Replace the role with a custom role that contains the SIEM permissions but no SOAR permissions.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** A second role never takes permissions away from the first, and a data access scope concerns data. The engineer would keep the SOAR administrator permissions. Reference: <https://docs.cloud.google.com/chronicle/docs/administration/datarbac-overview>
- **B.** The mapping covers SOC roles and environments. The SOAR permissions come from Chronicle API Admin in IAM and stay in place while the engineer holds the role. Reference: <https://docs.cloud.google.com/chronicle/docs/soar/admin-tasks/advanced/migrate-soar-faq>
- **C.** This is the reverse of the requirement. Chronicle SOAR Admin gives full access to the SOAR side, and Viewer allows only read access to the SIEM features. Reference: <https://docs.cloud.google.com/chronicle/docs/onboard/configure-feature-access>
- **D.** Chronicle API Admin includes SOAR administrator permissions once SOAR permissions are managed in IAM. Google recommends a custom role that explicitly excludes the SOAR permissions for principals who should not have them. Reference: <https://docs.cloud.google.com/chronicle/docs/soar/admin-tasks/advanced/migrate-soar-permissions-iam>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPSOE%20067f7d98%5D%20You%20manage%20SOAR%20permissions%20for%20your%20Google%20SecOps%20instance%20&exam=PSOE&question=067f7d98>)

</details>

## <a id="q-006eacee"></a>Question 3

*Domain: Data management*

A SaaS product sends JSON logs to Google Security Operations (Google SecOps), and its prebuilt parser is active. The key riskTier is not mapped to UDM, but a colleague has already selected it for auto extraction. You are writing a YARA-L rule for this product only, and you must not change the parser or add an extension. How should the rule read the value?

- **A.** Through a regular expression on the text of the original raw log
- **B.** Through the extracted field, under the key name riskTier
- **C.** Through the additional field, under the key name riskTier
- **D.** Through security\_result.risk\_score, as a normalized UDM value

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** YARA-L rules evaluate normalized UDM events and cannot parse raw logs. The value is already available in the event through auto extraction. Reference: <https://docs.cloud.google.com/chronicle/docs/event-processing/using-parser-extensions> and <https://docs.cloud.google.com/chronicle/docs/event-processing/auto-extraction>
- **B.** Auto extraction stores the pair in the map-type UDM field named extracted under the source key name. YARA-L rules can read it there without a change to the parser. Reference: <https://docs.cloud.google.com/chronicle/docs/event-processing/auto-extraction>
- **C.** A parser or a parser extension writes to additional. Auto extraction stores its pairs in the extracted field, so this map would not contain the key. Reference: <https://docs.cloud.google.com/chronicle/docs/event-processing/using-parser-extensions>
- **D.** Auto extraction leaves the key in the extracted field. A standard UDM field would need an explicit mapping in the parser or in an extension, which the task rules out. Reference: <https://docs.cloud.google.com/chronicle/docs/event-processing/auto-extraction>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPSOE%20006eacee%5D%20A%20SaaS%20product%20sends%20JSON%20logs%20to%20Google%20Security%20Operations&exam=PSOE&question=006eacee>)

</details>

## <a id="q-62aa36ff"></a>Question 4

*Domain: Threat hunting*

A responder asks you for the results of a UDM search that you ran in Google Security Operations (SecOps) half an hour ago. You want to share them by URL, but no stored results exist. When you click History on the SIEM Search page, you see the message Search History Is Disabled. You and the responder have global data access, and the search itself worked normally. What should you do?

- **A.** Run the query again with an absolute time range.
- **B.** Opt into search history and copy the URL of the old run.
- **C.** Opt into search history and run the query again.
- **D.** Request a wider data scope for the responder.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** An absolute range fixes the event period of the search. It doesn't store results as long as the search history is disabled. Reference: <https://docs.cloud.google.com/chronicle/docs/investigation/udm-search>
- **B.** The old run took place while the search history was disabled, so no results were stored for it. The query has to run again. Reference: <https://docs.cloud.google.com/chronicle/docs/investigation/udm-search-time-range>
- **C.** Stored results require an active search history. After you opt in from the History pane, a new run of the query stores results that you can share by URL. Reference: <https://docs.cloud.google.com/chronicle/docs/investigation/udm-search-time-range>
- **D.** Data scopes matter when stored results are viewed. Both of you have global access, and the missing piece is the stored result itself. Reference: <https://docs.cloud.google.com/chronicle/docs/administration/datarbac-overview>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPSOE%2062aa36ff%5D%20A%20responder%20asks%20you%20for%20the%20results%20of%20a%20UDM%20search%20that%20yo&exam=PSOE&question=62aa36ff>)

</details>

## <a id="q-463608fe"></a>Question 5

*Domain: Threat hunting*

Management wants to know whether your analysts agree with the final verdicts of the Triage and Investigation Agent in Google Security Operations (Google SecOps). The analysts have rated the agent's work with the thumbs-up and thumbs-down icons for three months. You have global data access and want to answer from the Triage and Investigation Agent Metrics dashboard, without interviews or a new report. What should you do?

- **A.** Present the verdict counts from the Dispositions by day chart.
- **B.** Present the ratings from the Disposition feedback chart.
- **C.** Present the ratings from the Investigation summary feedback chart.
- **D.** Present the ratings from the Next steps feedback chart.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Incorrect because this chart counts true-positive and false-positive verdicts per day. The counts contain nobody's judgment of whether the verdicts were right. Reference: <https://docs.cloud.google.com/chronicle/docs/secops/triage-investigation-agent-dashboards>
- **B.** Correct because this chart tracks the user feedback for the final investigation verdicts. It is the only one of these charts that contains the analysts' judgment of the verdicts themselves. Reference: <https://docs.cloud.google.com/chronicle/docs/secops/triage-investigation-agent-dashboards>
- **C.** Incorrect because this chart tracks the feedback for the investigation summaries. A clear summary can get a good rating even if the verdict is wrong. Reference: <https://docs.cloud.google.com/chronicle/docs/secops/triage-investigation-agent-dashboards>
- **D.** Incorrect because this chart tracks the feedback for recommended response actions. Analysts can like a recommendation and still disagree with the verdict, and the other way round. Reference: <https://docs.cloud.google.com/chronicle/docs/secops/triage-investigation-agent-dashboards>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPSOE%20463608fe%5D%20Management%20wants%20to%20know%20whether%20your%20analysts%20agree%20with%20th&exam=PSOE&question=463608fe>)

</details>

## <a id="q-4a43f81a"></a>Question 6

*Domain: Detection engineering*

Your insider risk team is interested in one combination only: detections for privilege escalation and for exfiltration that concern the same user within 48 hours, in whatever order. All input rules in Google Security Operations (SecOps) carry the ATT&amp;CK tactic as the meta label tactic. Users often have several detections for other tactics, such as discovery and persistence. These must not lead to an alert, and neither must repeated detections for only one of the two tactics. How should you design the composite rule?

- **A.** Use one detection variable per tactic, and require both variables.
- **B.** Use one detection variable for all tactics, and require two distinct tactics.
- **C.** Use one detection variable per tactic, and require either of the variables.
- **D.** Use one detection variable for the two tactics, and require two detections.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** One variable selects detections with the tactic for privilege escalation, the other those for exfiltration. Joined on the user and required together, they alert only on this combination. Reference: <https://docs.cloud.google.com/chronicle/docs/yara-l/yara-l-2-0-examples>
- **B.** Any two tactics would meet this condition. A user with discovery and persistence would trigger an unwanted alert. Reference: <https://docs.cloud.google.com/chronicle/docs/yara-l/yara-l-2-0-examples>
- **C.** Either variable is met by a single detection. A user with privilege escalation alone would already trigger an alert. Reference: <https://docs.cloud.google.com/chronicle/docs/yara-l/yara-l-2-0-examples> Reference: <https://docs.cloud.google.com/chronicle/docs/yara-l/multievent-or>
- **D.** Two detections with the same tactic would be enough. The rule would alert without any sign of the other tactic. Reference: <https://docs.cloud.google.com/chronicle/docs/yara-l/yara-l-2-0-examples> Reference: <https://docs.cloud.google.com/chronicle/docs/yara-l/condition-syntax>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPSOE%204a43f81a%5D%20Your%20insider%20risk%20team%20is%20interested%20in%20one%20combination%20only&exam=PSOE&question=4a43f81a>)

</details>

## <a id="q-631e8fe9"></a>Question 7

*Domain: Detection engineering*

Three weeks ago, you enabled the ATI composite rules in Google Security Operations (Google SecOps) Enterprise Plus and set their Alerting to On. They haven't produced any alert. EDR, DNS and web proxy logs arrive and are parsed as usual. In the raw logs, you can see several contacts with domains that Applied Threat Intelligence (ATI) would normally detect. Shortly before you enabled the composite rules, a colleague had cleaned up the list of curated detections. Since that day, not a single ATI detection has been recorded. What should you check first?

- **A.** Whether a rule exclusion has been applied to the composite rules
- **B.** Whether the ATI rule packs that supply the detections are still enabled
- **C.** Whether the endpoint composite rules are enabled in addition
- **D.** Whether the ATI rule packs have their Alerting setting turned on

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** An exclusion that is applied directly to a composite rule fails to match. It wouldn't stop the underlying ATI detections either. Reference: <https://docs.cloud.google.com/chronicle/docs/investigation/alert-suppression> and <https://docs.cloud.google.com/chronicle/docs/detection/composite-rules-category>
- **B.** ATI composite rules correlate the detections of other ATI rules. To produce alerts, they need enabled rule packs such as Active Breach, High or Medium. Reference: <https://docs.cloud.google.com/chronicle/docs/detection/composite-rules-category>
- **C.** Endpoint composite rules are a separate rule set for detections on the same endpoint. ATI composite rules don't depend on them. Reference: <https://docs.cloud.google.com/chronicle/docs/detection/composite-rules-category>
- **D.** The documented requirement is that the rule packs are enabled. Alerting would not explain why no ATI detection is recorded at all. Reference: <https://docs.cloud.google.com/chronicle/docs/detection/composite-rules-category> and <https://docs.cloud.google.com/chronicle/docs/detection/ati-curated-detections>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPSOE%20631e8fe9%5D%20Three%20weeks%20ago%2C%20you%20enabled%20the%20ATI%20composite%20rules%20in%20Goog&exam=PSOE&question=631e8fe9>)

</details>

## <a id="q-fc7d9948"></a>Question 8

*Domain: Incident response*

Analysts at a bank handle Digital Threat Monitoring alerts as cases in Google Security Operations (Google SecOps). When the exposed passwords have been reset, a playbook closes the case. The threat intelligence team, however, works in the Digital Threat Monitoring console, where the same alerts still show the status New. Both teams want the alert to show there that the work is finished. The Google Threat Intelligence integration is configured, and the playbook already holds the alert ID. Which action should you add to the playbook?

- **A.** Add Tag To DTM Alert with the tag Closed
- **B.** Set DTM Alert Analysis with a closing note
- **C.** Change Case Stage with the stage Closed
- **D.** Update DTM Alert with the status Resolved

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** This action adds a tag to the alert. A tag named Closed is only a label and leaves the status of the alert at New. Reference: <https://docs.cloud.google.com/chronicle/docs/soar/marketplace-integrations/google-threat-intelligence>
- **B.** This action adds an analysis text to the alert. It documents the findings but takes no status, so it is not the way to mark the alert as finished. Reference: <https://docs.cloud.google.com/chronicle/docs/soar/marketplace-integrations/google-threat-intelligence>
- **C.** This action changes the stage of the case in Google SecOps. It has no effect on the alert in Digital Threat Monitoring. Reference: <https://docs.cloud.google.com/chronicle/docs/soar/marketplace-integrations/siemplify>
- **D.** This action of the Google Threat Intelligence integration sets a new status on the alert with the given ID. Resolved is one of the values, so the alert matches the closed case. Reference: <https://docs.cloud.google.com/chronicle/docs/soar/marketplace-integrations/google-threat-intelligence>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPSOE%20fc7d9948%5D%20Analysts%20at%20a%20bank%20handle%20Digital%20Threat%20Monitoring%20alerts%20a&exam=PSOE&question=fc7d9948>)

</details>

## <a id="q-0197e317"></a>Question 9

*Domain: Incident response*

A plant manager must approve or decline the isolation of production computers. A playbook in Google Security Operations (Google SecOps) sends her the approve and decline links by email before the manual isolation step. She works on the shop floor, has no account in the platform and rarely reads email there, but she always answers text messages. The Twilio integration is already configured and used by another playbook. You want to keep the approval inside the playbook and give her a way to decide that she will notice. What should you do?

- **A.** Put the same links into a Send SMS action with Twilio.
- **B.** Put the same links into a comment on the Case Wall.
- **C.** Send the case number by SMS and wait for her answer in the case.
- **D.** Send the links by email again after half of the time to respond.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Approval links are portable. They can be used in a text message through Twilio or in Slack in the same way as in an email. Reference: <https://docs.cloud.google.com/chronicle/docs/soar/respond/working-with-playbooks/assign-approval-links-in-actions>
- **B.** The Case Wall is part of the platform. The plant manager has no account and would not see the links there. Reference: <https://docs.cloud.google.com/chronicle/docs/soar/respond/working-with-playbooks/assign-approval-links-in-actions> and <https://docs.cloud.google.com/chronicle/docs/soar/respond/working-with-playbooks/using-actions-in-playbooks>
- **C.** Without an account, she can't open the case and answer there. The number alone gives her no way to approve or decline. Reference: <https://docs.cloud.google.com/chronicle/docs/soar/respond/working-with-playbooks/assign-approval-links-in-actions>
- **D.** A second email reaches the same mailbox, which she rarely reads at work. The text message is the channel that she uses. Reference: <https://docs.cloud.google.com/chronicle/docs/soar/respond/working-with-playbooks/assign-approval-links-in-actions>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPSOE%200197e317%5D%20A%20plant%20manager%20must%20approve%20or%20decline%20the%20isolation%20of%20pro&exam=PSOE&question=0197e317>)

</details>

## <a id="q-4029d310"></a>Question 10

*Domain: Observability*

On the Feeds page in Google SecOps, the status of a Cloud Storage feed has changed to Failed. The feed worked until yesterday, when a colleague edited several of its input parameters. He now wants to delete the feed and create it again from memory. The bucket still receives new log files every hour. You want to find the cause first and to keep the existing feed. What should you do?

- **A.** Keep the input parameters as they are, and wait for the next scheduled transfer.
- **B.** Open the parser of the log type, correct its field mappings, and activate the new version.
- **C.** Turn on the Feed Enabled toggle, and wait until the feed has the status Active again.
- **D.** Display the configuration error for the Failed status, correct the feed, and submit it again.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** The failure is likely due to a configuration issue. The next transfer would use the same parameters and fail in the same way. Reference: <https://docs.cloud.google.com/chronicle/docs/administration/feed-management>
- **B.** A parser converts raw logs that Google SecOps has already received. The status Failed describes a problem with fetching the data from the bucket. Reference: <https://docs.cloud.google.com/chronicle/docs/administration/feed-management> and <https://docs.cloud.google.com/chronicle/docs/ingestion/understand-ingestion-metrics>
- **C.** The toggle resumes a feed that somebody disabled, and such a feed is labeled Archived. A feed with the status Failed is enabled but can't fetch its data. Reference: <https://docs.cloud.google.com/chronicle/docs/administration/feed-management>
- **D.** Failed means that the feed doesn't fetch its data, probably because of a configuration issue. The Feeds page can display the error, and you can check the status again after the corrected feed is submitted. Reference: <https://docs.cloud.google.com/chronicle/docs/administration/feed-management>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPSOE%204029d310%5D%20On%20the%20Feeds%20page%20in%20Google%20SecOps%2C%20the%20status%20of%20a%20Cloud%20St&exam=PSOE&question=4029d310>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Google. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← GCP exams](../README.md) · [All exams](../../README.md)
