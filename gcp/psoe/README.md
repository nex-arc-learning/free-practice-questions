[← GCP exams](../README.md) · [All exams](../../README.md)

# GCP PSOE: Professional Security Operations Engineer — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [20 more free questions and the full practice exam](<https://nex-arc-learning.com/gcp/psoe>)

## <a id="q-9f9ad328"></a>Question 1 · ID 9f9ad328

*Domain: Detection engineering*

Your threat intelligence team has identified new IOCs associated with an advanced persistent threat (APT) campaign. You need to determine if these IOCs were present in your environment over the past 30 days using Google Security Operations (SecOps). You have created a YARA-L detection rule that matches these IOCs. What should you do?

- **A.** Export all UDM events from the past 30 days to BigQuery and run SQL queries matching the IOCs against the exported data.
- **B.** Use UDM Search with the IOC values as search terms and manually review the results for the past 30 days.
- **C.** Enable the detection rule as a live rule and wait for it to process the historical data backlog automatically within 24 hours.
- **D.** Run a retrohunt using the new detection rule against the past 30 days of historical data to search for matches in previously ingested events.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Incorrect because while Google SecOps supports BigQuery integration, using retrohunt directly within the platform is the recommended and more efficient approach for searching historical data with YARA-L rules without requiring data export. Reference: <https://cloud.google.com/chronicle/docs/detection/run-rule-historical-data>
- **B.** Incorrect because while UDM Search can find specific values, it does not provide the detection context, correlation capabilities, or outcome variables that a YARA-L rule provides. Retrohunt with the rule ensures consistent detection logic is applied to historical data. Reference: <https://cloud.google.com/chronicle/docs/detection/run-rule-historical-data>
- **C.** Incorrect because live rules only process new incoming events from the time they are enabled. They do not automatically scan historical data. Retrohunt must be explicitly initiated to search through historical events. Reference: <https://cloud.google.com/chronicle/docs/detection/run-rule-live-data>
- **D.** Correct because retrohunt is designed to run detection rules against historical data in Google SecOps. It allows you to search for IOCs across previously ingested events to determine if the threat was present before the rule was created. Retrohunts can search data within the retention period. Reference: <https://cloud.google.com/chronicle/docs/detection/run-rule-historical-data>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPSOE%209f9ad328%5D%20Your%20threat%20intelligence%20team%20has%20identified%20new%20IOCs%20associ&exam=PSOE&question=9f9ad328>)

</details>

## <a id="q-072d96b3"></a>Question 2 · ID 072d96b3

*Domain: Threat hunting*

Your security team needs to perform ad-hoc threat hunting by joining your organization's firewall logs with a threat intelligence table containing known malicious IP addresses. The firewall logs are stored in a Cloud Logging log bucket that has been upgraded to use Log Analytics. You want to use BigQuery to run SQL queries that join the logs with your threat intelligence data stored in a separate BigQuery dataset. What should you do first?

- **A.** Configure Log Analytics to automatically perform IOC matching with the threat intelligence table.
- **B.** Route the logs to a separate BigQuery dataset using a log sink to enable IOC matching.
- **C.** Create a linked BigQuery dataset for the log bucket to enable BigQuery to read the log data.
- **D.** Enable the BigQuery API and grant the Cloud Logging service account the BigQuery Data Editor role.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Incorrect because Log Analytics does not have built-in functionality to automatically match IOCs with external threat intelligence tables. You must write SQL queries to join the data, which requires a linked BigQuery dataset for cross-dataset joins. Reference: <https://cloud.google.com/logging/docs/analyze/query-and-view>
- **B.** Incorrect because routing logs to BigQuery creates a separate copy of the data, which incurs storage and ingestion costs and is not necessary when Log Analytics is already enabled. A linked dataset provides read access to the log bucket data without duplication. Reference: <https://cloud.google.com/logging/docs/log-analytics>
- **C.** Correct because when you create a linked BigQuery dataset for a log bucket, you enable BigQuery to read the log data stored in the bucket. This allows you to join log data with other BigQuery datasets, such as threat intelligence tables, without needing to ingest or duplicate the data into BigQuery. Reference: <https://cloud.google.com/logging/docs/analyze/query-linked-dataset>
- **D.** Incorrect because the BigQuery Data Editor role provides write access, which is not needed for read-only threat hunting queries. Creating a linked dataset is the correct approach, which does not require the Data Editor role on the log data. Reference: <https://cloud.google.com/logging/docs/log-analytics>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPSOE%20072d96b3%5D%20Your%20security%20team%20needs%20to%20perform%20ad-hoc%20threat%20hunting%20by&exam=PSOE&question=072d96b3>)

</details>

## <a id="q-943d81ed"></a>Question 3 · ID 943d81ed

*Domain: Threat hunting*

You are configuring an automated threat hunting pipeline where a Cloud Run function is triggered whenever new threat intelligence indicators are published to a Pub/Sub topic. The Cloud Run function must invoke the Google SecOps ingestion API to add new IOCs for retroactive analysis. You need to configure the Eventarc trigger with the appropriate service account. Which IAM role must be granted to the Eventarc trigger's service account?

- **A.** Grant the roles/cloudfunctions.admin role to the service account to provide full administrative access for managing and invoking the Cloud Run function.
- **B.** Grant the roles/iam.serviceAccountTokenCreator role to the service account to allow it to generate authentication tokens for invoking the Cloud Run function.
- **C.** Grant the roles/eventarc.eventReceiver role to the service account to allow it to receive events from Pub/Sub, and grant the roles/run.invoker role to allow it to invoke the Cloud Run function.
- **D.** Grant the roles/pubsub.subscriber role to the service account to allow it to read messages from the Pub/Sub subscription and forward them to the Cloud Run function.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Incorrect because the cloudfunctions.admin role provides administrative permissions for managing functions, not for triggering them via events. This role is overly permissive for an Eventarc trigger identity and violates the principle of least privilege. Reference: <https://cloud.google.com/functions/docs/reference/iam/roles>
- **B.** Incorrect because while serviceAccountTokenCreator is sometimes needed by the Pub/Sub service agent for authenticated push requests, it is not the primary role required for the Eventarc trigger's service account identity. The eventarc.eventReceiver and run.invoker roles are required. Reference: <https://cloud.google.com/pubsub/docs/authenticate-push-subscriptions>
- **C.** Correct because the Eventarc trigger's service account needs the eventarc.eventReceiver role to receive events from event providers like Pub/Sub. Additionally, it needs the run.invoker role (or equivalent Cloud Run functions invoker permission) to invoke the function when events occur. Reference: <https://cloud.google.com/run/docs/tutorials/pubsub-eventdriven>
- **D.** Incorrect because while the pubsub.subscriber role allows reading messages, it is not sufficient for Eventarc triggers. Eventarc requires the eventarc.eventReceiver role for the trigger identity and requires invoker permissions on the target function. Reference: <https://docs.cloud.google.com/run/docs/triggering/pubsub-triggers>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPSOE%20943d81ed%5D%20You%20are%20configuring%20an%20automated%20threat%20hunting%20pipeline%20whe&exam=PSOE&question=943d81ed>)

</details>

## <a id="q-5fbcb83f"></a>Question 4 · ID 5fbcb83f

*Domain: Data management*

Your organization uses Cloud Identity to manage user identities and wants to detect potential privilege escalation attempts by monitoring when users are added to privileged Google Groups that have IAM role bindings. You want to create a baseline of normal group membership changes and alert on suspicious additions. Which log type should you prioritize for this detection use case?

- **A.** Cloud Audit Logs Data Access audit logs for the IAM API service
- **B.** Cloud Identity Admin audit logs filtered for Groups-related events showing membership modifications
- **C.** Access Transparency logs filtered for IAM policy modifications by Google personnel
- **D.** Google Workspace Login Audit logs filtered for authentication to privileged applications

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Incorrect because Data Access audit logs for IAM record API calls that read IAM configuration, not group membership changes. Group membership modifications occur at the Cloud Identity/Google Workspace level and are tracked in Admin audit logs, not IAM Data Access logs. Reference: <https://cloud.google.com/iam/docs/audit-logging>
- **B.** Correct because Admin audit logs track actions performed in the Google Admin Console, including when administrators add users to groups. Since Google Groups are the recommended way to grant access to Google Cloud resources through IAM policies, monitoring these logs for membership changes provides visibility into potential privilege escalation through group-based access control. Reference: <https://cloud.google.com/blog/products/identity-security/logs-based-security-alerting-in-google-cloud>
- **C.** Incorrect because Access Transparency logs record actions by Google personnel accessing your data, not administrative actions by your organization's users. Group membership changes made by your administrators would not appear in Access Transparency logs. Reference: <https://cloud.google.com/assured-workloads/access-transparency/docs/overview>
- **D.** Incorrect because Login Audit logs track user sign-in events, not group membership changes. While these logs help establish authentication baselines, they would not detect when users are added to privileged groups that grant elevated IAM permissions. Reference: <https://cloud.google.com/logging/docs/audit/gsuite-audit-logging>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPSOE%205fbcb83f%5D%20Your%20organization%20uses%20Cloud%20Identity%20to%20manage%20user%20identit&exam=PSOE&question=5fbcb83f>)

</details>

## <a id="q-26f6c467"></a>Question 5 · ID 26f6c467

*Domain: Platform operations*

You have configured a VPC Service Controls perimeter protecting Cloud Storage and BigQuery. Users inside the perimeter report that they cannot access some Google Cloud APIs from VM instances within the protected VPC network, even though those APIs are not restricted by the perimeter. You want to resolve this issue while maintaining security controls. What should you do?

- **A.** Create an egress rule that allows VMs within the perimeter to access the required APIs outside the perimeter boundary using service account identities.
- **B.** Configure VPC accessible services in the perimeter to allow access to the required services by setting it to 'All restricted services' or adding specific services to the allowed list.
- **C.** Add the required APIs to the restricted services list in the perimeter configuration to enable VMs inside the perimeter to access them.
- **D.** Disable the VPC Service Controls perimeter temporarily and configure firewall rules to control API access at the network level instead of using service perimeters.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Incorrect because the issue is about accessing Google Cloud APIs that are not part of the perimeter restriction. Egress rules control access to resources outside the perimeter, but VPC accessible services controls which services can be accessed from within the perimeter. Reference: <https://cloud.google.com/vpc-service-controls/docs/ingress-egress-rules>
- **B.** Correct because VPC accessible services controls which services can be accessed from network endpoints inside the perimeter. By default, if VPC accessible services is enabled, only explicitly allowed services can be accessed from within the perimeter. Reference: <https://cloud.google.com/vpc-service-controls/docs/create-service-perimeters>
- **C.** Incorrect because adding services to the restricted services list protects those services from external access; it does not enable access to them from inside the perimeter. This could actually restrict additional services rather than enabling access. Reference: <https://cloud.google.com/vpc-service-controls/docs/service-perimeters>
- **D.** Incorrect because disabling the perimeter removes all VPC Service Controls protections. Firewall rules operate at the network layer and cannot provide the same API-level protection that VPC Service Controls offers. The correct solution is to configure VPC accessible services. Reference: <https://cloud.google.com/vpc-service-controls/docs/service-perimeters>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPSOE%2026f6c467%5D%20You%20have%20configured%20a%20VPC%20Service%20Controls%20perimeter%20protect&exam=PSOE&question=26f6c467>)

</details>

## <a id="q-92e08328"></a>Question 6 · ID 92e08328

*Domain: Platform operations*

You are configuring Security Command Center to monitor threats across your Google Cloud organization. Your team wants to reduce alert fatigue by hiding low-priority findings for test environments while maintaining full visibility for production workloads. What should you do?

- **A.** Disable Event Threat Detection modules for all projects designated as test environments to prevent findings from being generated.
- **B.** Modify the continuous export filter to exclude test environment findings from being sent to your notification topic.
- **C.** Configure separate Security Command Center activations for test and production environments with different alerting thresholds.
- **D.** Create a dynamic mute rule with a filter that matches findings for resources in test project IDs and specifies the finding severities to mute.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Incorrect because disabling detectors stops scanning entirely and prevents visibility into potential security issues in test environments. Muting findings is preferred because it maintains scanning while reducing noise in the findings view. Reference: <https://cloud.google.com/security-command-center/docs/how-to-mute-findings>
- **B.** Incorrect because this only affects external notifications and does not reduce the number of findings displayed in the Security Command Center console. Mute rules provide a more comprehensive solution by hiding findings across all views. Reference: <https://cloud.google.com/security-command-center/docs/how-to-mute-findings>
- **C.** Incorrect because Security Command Center does not support multiple activations within the same organization. The recommended approach is to use mute rules to filter findings based on project or folder membership while maintaining unified visibility. Reference: <https://cloud.google.com/security-command-center/docs/how-to-mute-findings>
- **D.** Correct because mute rules allow you to hide findings based on custom filters without disabling detectors. Dynamic mute rules automatically apply to new and existing findings that match the filter criteria, and muted findings remain accessible for review if needed. Reference: <https://cloud.google.com/security-command-center/docs/how-to-mute-findings>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPSOE%2092e08328%5D%20You%20are%20configuring%20Security%20Command%20Center%20to%20monitor%20threa&exam=PSOE&question=92e08328>)

</details>

## <a id="q-7fbd5a04"></a>Question 7 · ID 7fbd5a04

*Domain: Detection engineering*

Your security team has discovered that Web Security Scanner identified an XSS vulnerability in a GKE-hosted application. You want to validate and reproduce the finding to understand the exploitation technique before implementing remediation. How should you proceed?

- **A.** Run a custom scan against the same application with increased QPS settings to generate more detailed findings about the exploitation technique.
- **B.** Export the finding to Google Security Operations (SecOps) and use retrohunt to search for historical exploitation of this vulnerability in production logs.
- **C.** Configure Google Threat Intelligence (GTI) to correlate the finding with known XSS attack patterns and generate a detailed exploitation report.
- **D.** Follow the Reproduction URL link provided in the finding details in Security Command Center, which directly demonstrates the vulnerability by injecting a test string.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Incorrect because increasing QPS does not provide more details about exploitation techniques. The original finding already contains the reproduction information needed. Running additional scans would not provide the reproduction capability built into the finding. Reference: <https://cloud.google.com/security-command-center/docs/how-to-web-security-scanner-custom-scans>
- **B.** Incorrect because retrohunt is used to search historical logs for IOCs, not to reproduce or validate Web Security Scanner vulnerability findings. Reproduction requires using the specific URL provided by the scanner. Reference: <https://cloud.google.com/security-command-center/docs/how-to-remediate-web-security-scanner-findings>
- **C.** Incorrect because GTI provides threat intelligence context for IOCs and attack campaigns, not for reproducing or validating specific vulnerability findings from Web Security Scanner. The reproduction capability is built into the finding itself. Reference: <https://cloud.google.com/security-command-center/docs/how-to-remediate-web-security-scanner-findings>
- **D.** Correct because Web Security Scanner findings include a Reproduction URL that directly demonstrates the vulnerability. For XSS findings, following this URL will either open an alert dialog or inject the string 'XSSDETECTED' to prove that the attack can execute code, allowing you to validate the finding. Reference: <https://cloud.google.com/security-command-center/docs/how-to-remediate-web-security-scanner-findings>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPSOE%207fbd5a04%5D%20Your%20security%20team%20has%20discovered%20that%20Web%20Security%20Scanner%20&exam=PSOE&question=7fbd5a04>)

</details>

## <a id="q-46e93194"></a>Question 8 · ID 46e93194

*Domain: Incident response*

During incident response, your team needs to isolate a group of GKE nodes that have been compromised by malware. The nodes are running critical workloads and you cannot immediately terminate them. You want to use IAM-governed tags to apply containment firewall rules without impacting legitimate workloads on other nodes. What is the correct sequence of actions?

- **A.** Update the GKE node pool configuration to add custom network tags, then create a hierarchical firewall policy rule that blocks traffic to tagged instances.
- **B.** Create a VPC Service Controls perimeter around the compromised nodes' project and configure ingress/egress rules to deny all traffic.
- **C.** Add a network tag to the compromised nodes, create a VPC firewall deny rule targeting that network tag, then remove compute.instances.setTags permission from node pool service accounts.
- **D.** Create a network firewall policy with deny rules targeting a specific secure tag value, bind the secure tag to the compromised nodes, then associate the policy with the VPC network.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Incorrect because hierarchical firewall policy rules do not support network tags to define targets—you must use target VPC networks or target service accounts instead. Secure tags (IAM-governed tags) would be needed for this scenario. Reference: <https://cloud.google.com/firewall/docs/using-firewall-policies>
- **B.** Incorrect because VPC Service Controls cannot target specific VMs or GKE nodes—they operate at the project and Google Cloud service API level. This approach would affect all resources in the project, not just the compromised nodes. Reference: <https://cloud.google.com/vpc-service-controls/docs/overview>
- **C.** Incorrect because network tags lack IAM access controls, meaning any user with Compute Instance Admin role can add or remove network tags. Also, modifying service account permissions during an active incident adds unnecessary complexity and may have unintended side effects. Reference: <https://cloud.google.com/firewall/docs/tags-firewalls-overview>
- **D.** Correct because IAM-governed secure tags provide controlled access through IAM permissions, preventing unauthorized users from removing containment tags from VMs. Network firewall policies with secure tags can be quickly applied to specific nodes without affecting other workloads. Binding tags to nodes applies immediately and triggers the firewall policy enforcement. Reference: <https://cloud.google.com/firewall/docs/tags-firewalls-overview>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPSOE%2046e93194%5D%20During%20incident%20response%2C%20your%20team%20needs%20to%20isolate%20a%20group&exam=PSOE&question=46e93194>)

</details>

## <a id="q-46f2f646"></a>Question 9 · ID 46f2f646

*Domain: Observability*

Your organization has configured Security Command Center to export findings to BigQuery for historical analysis. The security team now requires a real-time dashboard in Looker Studio to visualize critical and high severity findings for executive stakeholders who do not have direct BigQuery access. You need to configure the data source to enable secure visualization while minimizing query costs. What should you do?

- **A.** Create an embedded data source in the report with Viewer's credentials so each stakeholder can access findings relevant to their permissions.
- **B.** Create a separate BigQuery view for each stakeholder and configure individual Looker Studio data sources with Viewer's credentials.
- **C.** Create a reusable Looker Studio data source connected to the BigQuery findings table and configure Owner's credentials to share access with stakeholders.
- **D.** Configure a direct connection from Looker Studio to the Security Command Center API to pull findings in real-time without BigQuery.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Incorrect because using Viewer's credentials requires each stakeholder to have direct access to the underlying BigQuery dataset. This would be problematic for executives who do not have BigQuery access. Additionally, Viewer's credentials result in each user having their own data freshness settings, which increases query costs. Reference: <https://cloud.google.com/looker-studio/docs/about-connectors-data-sources-and-credentials>
- **B.** Incorrect because this approach is unnecessarily complex and does not solve the core requirement. Creating separate views and data sources for each stakeholder increases maintenance overhead, and using Viewer's credentials still requires each stakeholder to have BigQuery access, which does not meet the requirement. Reference: <https://cloud.google.com/looker-studio/docs/about-connectors-data-sources-and-credentials>
- **C.** Correct because reusable data sources let you create and share a consistent data model across the organization. Using Owner's credentials allows stakeholders to view the dashboard without requiring them to have direct access to the underlying BigQuery dataset. This also maximizes caching efficiency since all viewers share the same data freshness settings, which helps minimize query costs. Reference: <https://cloud.google.com/looker-studio/docs/about-connectors-data-sources-and-credentials>
- **D.** Incorrect because Looker Studio does not support direct native connections to the Security Command Center API. The recommended approach is to export SCC findings to BigQuery and then connect Looker Studio to the BigQuery dataset for visualization. Reference: <https://cloud.google.com/security-command-center/docs/how-to-analyze-findings-in-big-query>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPSOE%2046f2f646%5D%20Your%20organization%20has%20configured%20Security%20Command%20Center%20to%20&exam=PSOE&question=46f2f646>)

</details>

## <a id="q-93de99df"></a>Question 10 · ID 93de99df

*Domain: Incident response*

A Tier 1 analyst has completed initial triage on a suspicious case in Google Security Operations SOAR and determines it requires deeper investigation by the Tier 2 team. The analyst needs to update the case to reflect this escalation and ensure the Tier 2 team sees it in their queue. What is the most efficient way to accomplish this?

- **A.** Add a comment to the case wall mentioning the Tier 2 team and mark the case as 'Incident' to increase its visibility and priority.
- **B.** Create a new case and copy the alert data from the original case, then assign the new case to Tier 2 while closing the original.
- **C.** Use Case Actions to change the case stage from 'Triage' to 'Assessment' and reassign the case to the Tier 2 SOC role.
- **D.** Change the case priority to 'Critical' so that it automatically routes to Tier 2 analysts based on their configured access permissions.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Incorrect because marking a case as 'Incident' is the final stage for critical events and cannot be changed afterward. This stage should be reserved for confirmed critical security events, not routine escalations. Reference: <https://cloud.google.com/chronicle/docs/soar/investigate/working-with-cases/what-actions-can-you-take-on-a-case>
- **B.** Incorrect because this approach breaks case continuity, loses the audit trail from the original triage work, and creates unnecessary duplication. Proper escalation maintains the original case with updated stage and assignment. Reference: <https://cloud.google.com/chronicle/docs/soar/investigate/working-with-cases/what-actions-can-you-take-on-a-case>
- **C.** Correct because changing the case stage to 'Assessment' indicates the case is escalated to the next tier for evaluation. Reassigning to the Tier 2 role ensures the case appears in their queue. Both actions properly document the escalation in the case history. Reference: <https://cloud.google.com/chronicle/docs/soar/investigate/working-with-cases/what-actions-can-you-take-on-a-case>
- **D.** Incorrect because changing case priority does not automatically route cases to different analyst tiers. Priority changes affect visual indicators and potential SLA treatment but do not modify case assignment or SOC role routing. Reference: <https://cloud.google.com/chronicle/docs/soar/investigate/working-with-cases/what-actions-can-you-take-on-a-case>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPSOE%2093de99df%5D%20A%20Tier%201%20analyst%20has%20completed%20initial%20triage%20on%20a%20suspiciou&exam=PSOE&question=93de99df>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Google. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← GCP exams](../README.md) · [All exams](../../README.md)
