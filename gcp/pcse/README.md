[← GCP exams](../README.md) · [All exams](../../README.md)

# GCP PCSE: Professional Security Engineer — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [20 more free questions and the full practice exam](<https://nex-arc-learning.com/gcp/pcse>)

## <a id="q-45247a1b"></a>Question 1 · ID 45247a1b

*Domain: Ensuring data protection*

You are investigating a security incident where a model was unexpectedly deleted from Vertex AI Model Registry. You need to identify who deleted the model and when the deletion occurred. Which query should you use in Cloud Logging to find this information?

- **A.** logName='projects/PROJECT\_ID/logs/cloudaudit.googleapis.com%2Fdata\_access' AND resource.type='aiplatform.googleapis.com'
- **B.** protoPayload.serviceName='aiplatform.googleapis.com' AND protoPayload.methodName='google.cloud.aiplatform.v1.ModelService.DeleteModel'
- **C.** protoPayload.serviceName='vertexai.googleapis.com' AND protoPayload.methodName='DeleteModel'
- **D.** resource.type='ml\_model' AND protoPayload.request.modelId!='null'

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Incorrect because model deletion is an administrative operation that generates Admin Activity audit logs, not Data Access audit logs. Data Access logs capture read operations and data modifications, not resource deletions. Reference: <https://cloud.google.com/vertex-ai/docs/general/audit-logging>
- **B.** Correct because this query filters for Vertex AI service audit logs (aiplatform.googleapis.com) and specifically targets the DeleteModel method. Admin Activity audit logs are always enabled and will contain this information including the caller identity and timestamp. Reference: <https://cloud.google.com/vertex-ai/docs/general/audit-logging>
- **C.** Incorrect because the service name for Vertex AI audit logs is aiplatform.googleapis.com, not vertexai.googleapis.com. The method name should also include the full path including the service name. Reference: <https://cloud.google.com/vertex-ai/docs/general/audit-logging>
- **D.** Incorrect because Vertex AI audit logs use the resource type 'audited\_resource' for all audit logs, not 'ml\_model'. This query would not return the correct audit log entries for Vertex AI Model Registry operations. Reference: <https://cloud.google.com/vertex-ai/docs/general/audit-logging>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPCSE%2045247a1b%5D%20You%20are%20investigating%20a%20security%20incident%20where%20a%20model%20was%20&exam=PCSE&question=45247a1b>)

</details>

## <a id="q-6fcde3c0"></a>Question 2 · ID 6fcde3c0

*Domain: Ensuring data protection*

Your organization uses Cloud External Key Manager (Cloud EKM) with Vertex AI to maintain encryption keys in your on-premises hardware security module. During a network maintenance window, the connection to your external key manager becomes temporarily unavailable. What happens when Vertex AI attempts to access CMEK-encrypted resources during this time?

- **A.** Vertex AI will queue all encryption and decryption requests and process them in order once the external key manager connectivity is restored.
- **B.** Vertex AI will use cached key material to continue operations for up to 24 hours, after which resources become inaccessible until the connection is restored.
- **C.** Vertex AI will automatically fail over to Google-managed encryption temporarily, then re-encrypt data with the customer key when connectivity is restored.
- **D.** Vertex AI will reject requests to access resources encrypted with the externally-managed key, and access will be restored with up to a 10-minute delay after the key becomes available again.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Incorrect because Vertex AI does not queue requests when external keys are unavailable. Instead, it immediately rejects requests to access resources encrypted with unavailable external keys. There is no queuing mechanism for cryptographic operations. Reference: <https://docs.cloud.google.com/gemini-enterprise-agent-platform/machine-learning/general/cmek>
- **B.** Incorrect because Vertex AI does not cache external key material for continued operations. When using Cloud EKM, if the key is unavailable, Vertex AI will immediately reject requests to access the encrypted resources. There is no 24-hour caching mechanism. Reference: <https://docs.cloud.google.com/gemini-enterprise-agent-platform/machine-learning/general/cmek>
- **C.** Incorrect because Vertex AI does not automatically fail over to Google-managed encryption when external keys are unavailable. The security model of Cloud EKM ensures that data encrypted with external keys cannot be accessed without the external key material. Reference: <https://docs.cloud.google.com/gemini-enterprise-agent-platform/machine-learning/general/cmek>
- **D.** Correct because when you use a Cloud EKM key, Google has no control over the availability of your externally-managed key. If you request access to a resource encrypted with an externally-managed key and the key is unavailable, then Vertex AI will reject the request. There can be a delay of up to 10 minutes before you can access the resource once the key becomes available. Reference: <https://docs.cloud.google.com/gemini-enterprise-agent-platform/machine-learning/general/cmek>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPCSE%206fcde3c0%5D%20Your%20organization%20uses%20Cloud%20External%20Key%20Manager%20(Cloud%20EKM&exam=PCSE&question=6fcde3c0>)

</details>

## <a id="q-d22507ee"></a>Question 3 · ID d22507ee

*Domain: Supporting compliance requirements*

Your organization must store encryption keys that meet FIPS 140-2 Level 3 compliance requirements to satisfy financial regulatory mandates. You need to encrypt sensitive data stored in Cloud Storage and BigQuery while ensuring all cryptographic operations occur within a validated hardware security module. What should you do?

- **A.** Create encryption keys in Cloud KMS with the HSM protection level, and configure CMEK for Cloud Storage buckets and BigQuery tables using these keys.
- **B.** Create encryption keys in Cloud External Key Manager and use CMEK for Cloud Storage and BigQuery with these external keys.
- **C.** Create encryption keys in Cloud KMS with the SOFTWARE protection level, and configure CMEK for Cloud Storage buckets and BigQuery tables using these keys.
- **D.** Use Google-managed encryption keys for Cloud Storage and BigQuery, which are automatically FIPS 140-2 Level 3 compliant by default.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct because Cloud HSM lets you generate encryption keys and perform cryptographic operations in FIPS 140-2 Level 3 certified HSMs. Using CMEK with HSM-protected keys ensures that all cryptographic operations are performed within the validated hardware modules, satisfying regulatory requirements for hardware-backed key protection. Reference: <https://cloud.google.com/kms/docs/hsm>
- **B.** Incorrect because while Cloud EKM provides customer control over keys, FIPS 140-2 Level 3 compliance depends on the external key manager's certification, not Cloud KMS. Cloud HSM directly provides the required Level 3 certification within Google Cloud. Reference: <https://cloud.google.com/kms/docs/ekm>
- **C.** Incorrect because keys with SOFTWARE protection level comply with FIPS 140-2 Level 1, not Level 3. Software-protected keys do not meet the regulatory requirement for Level 3 compliance. Reference: <https://cloud.google.com/kms/docs/protection-levels>
- **D.** Incorrect because Google-managed default encryption uses keys that are FIPS 140-2 Level 1 validated, not Level 3. Default encryption does not provide the hardware-backed protection required for Level 3 compliance. Reference: <https://cloud.google.com/kms/docs/key-management-service>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPCSE%20d22507ee%5D%20Your%20organization%20must%20store%20encryption%20keys%20that%20meet%20FIPS%20&exam=PCSE&question=d22507ee>)

</details>

## <a id="q-e8f3552d"></a>Question 4 · ID e8f3552d

*Domain: Configuring access*

You need to remove a custom organization policy from a project so that it reverts to using the constraint's Google-managed default behavior, regardless of any policies set at the parent folder or organization level. Which gcloud command should you use?

- **A.** gcloud org-policies reset CONSTRAINT\_NAME --project=PROJECT\_ID
- **B.** gcloud org-policies set-policy --inherit-from-parent --project=PROJECT\_ID
- **C.** gcloud resource-manager org-policies clear CONSTRAINT\_NAME --project=PROJECT\_ID
- **D.** gcloud org-policies delete CONSTRAINT\_NAME --project=PROJECT\_ID

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct. The gcloud org-policies reset command resets the policy to use the constraint's default behavior. This removes any configured organization policy and applies the Google-managed default, ignoring inherited policies from parent resources. Reference: <https://docs.cloud.google.com/organization-policy/create-organization-policies>
- **B.** Incorrect. This approach would make the project inherit from its parent resource's policy, not revert to the Google-managed default behavior. The reset command is specifically designed to apply the constraint's default behavior. Reference: <https://docs.cloud.google.com/organization-policy/create-organization-policies>
- **C.** Incorrect. There is no 'clear' command in the org-policies command group. To reset a policy to its Google-managed default behavior, you should use the gcloud org-policies reset command. Reference: <https://docs.cloud.google.com/organization-policy/create-organization-policies>
- **D.** Incorrect. The delete command removes the organization policy from the resource, but the resource will then inherit any policy from its parent resource, not revert to the Google-managed default. To use the default behavior, you must use the reset command. Reference: <https://docs.cloud.google.com/organization-policy/create-organization-policies>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPCSE%20e8f3552d%5D%20You%20need%20to%20remove%20a%20custom%20organization%20policy%20from%20a%20proje&exam=PCSE&question=e8f3552d>)

</details>

## <a id="q-fe66ba57"></a>Question 5 · ID fe66ba57

*Domain: Securing communications and establishing boundary protection*

You are configuring a Partner Interconnect connection. After creating the VLAN attachment in Google Cloud, you notice the attachment status is 'PENDING\_CUSTOMER' and the partner metadata shows an unexpected third-party service provider. What should you do to address this security concern?

- **A.** Activate the VLAN attachment using the --admin-enabled flag and then modify the partner metadata to reflect your intended provider.
- **B.** Disable the BGP session on the Cloud Router and contact Google Cloud support to reassign the pairing key to your intended provider.
- **C.** Delete the VLAN attachment and create a new one, which generates a new pairing key to share with your intended service provider.
- **D.** Update the Cloud Router's ASN configuration to reject routes from the unexpected provider and wait for the attachment to expire.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Incorrect because you should never activate a VLAN attachment configured by an unexpected third party. Partner metadata cannot be modified by the customer and is set by the service provider during configuration. Reference: <https://cloud.google.com/network-connectivity/docs/interconnect/how-to/partner/activating-connections>
- **B.** Incorrect because pairing keys cannot be reassigned after use. The correct approach is to delete the attachment entirely and generate a new pairing key by creating a new VLAN attachment. Reference: <https://cloud.google.com/network-connectivity/docs/interconnect/how-to/partner/activating-connections>
- **C.** Correct because if an unexpected third party pairs with your VLAN attachment, the recommended action is to delete the attachment and create a new one. This generates a new pairing key that you should use to request another connection from your intended service provider. Reference: <https://cloud.google.com/network-connectivity/docs/interconnect/how-to/partner/activating-connections>
- **D.** Incorrect because VLAN attachments do not expire automatically, and ASN configuration changes do not address the security issue of an unexpected provider. You must delete and recreate the attachment. Reference: <https://cloud.google.com/network-connectivity/docs/interconnect/how-to/partner/activating-connections>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPCSE%20fe66ba57%5D%20You%20are%20configuring%20a%20Partner%20Interconnect%20connection.%20After&exam=PCSE&question=fe66ba57>)

</details>

## <a id="q-84df2f0f"></a>Question 6 · ID 84df2f0f

*Domain: Securing communications and establishing boundary protection*

Your organization has deployed hierarchical firewall policies at both the organization and folder levels. The organization-level policy contains a rule at priority 100 that denies SSH traffic from 0.0.0.0/0. The folder-level policy contains a rule at priority 50 that allows SSH traffic from 10.0.0.0/8. A VM in a project within this folder receives an SSH connection request from 10.0.0.1. What happens to this connection?

- **A.** The connection is denied because the organization-level policy is evaluated first and has a matching deny rule at the higher level of the resource hierarchy.
- **B.** The connection is allowed because the folder-level rule has a higher priority number (50) than the organization-level rule (100).
- **C.** The connection is allowed because the folder-level rule is more specific with the 10.0.0.0/8 source range than the organization-level rule.
- **D.** The connection is evaluated against both rules and denied because deny rules take precedence over allow rules at the same priority.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct because rule evaluation is hierarchical based on resource hierarchy. All rules associated with the organization are evaluated first, followed by those at the folder level. The organization-level deny rule matches the connection because 10.0.0.1 is included in 0.0.0.0/0. Lower-level rules cannot override a rule from a higher place in the resource hierarchy, so the folder-level allow rule is never evaluated. Reference: <https://cloud.google.com/firewall/docs/firewall-policies>
- **B.** Incorrect because priority numbers are evaluated within each policy, not across the hierarchy. The evaluation order is determined by the resource hierarchy level first, then by priority within each policy. The organization-level policy is always evaluated before folder-level policies. Reference: <https://cloud.google.com/firewall/docs/firewall-policies>
- **C.** Incorrect because target specificity does not affect evaluation order. The organization-level policy is evaluated first regardless of how specific the rules are. Lower-level rules cannot override higher-level rules in the hierarchy. Reference: <https://cloud.google.com/firewall/docs/firewall-policies>
- **D.** Incorrect because rules from different policy levels are not evaluated simultaneously. The organization-level policy is evaluated first, and since it has a matching deny rule, evaluation stops and the connection is denied without evaluating the folder-level policy. Reference: <https://cloud.google.com/firewall/docs/firewall-policies>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPCSE%2084df2f0f%5D%20Your%20organization%20has%20deployed%20hierarchical%20firewall%20policie&exam=PCSE&question=84df2f0f>)

</details>

## <a id="q-e5df1851"></a>Question 7 · ID e5df1851

*Domain: Configuring access*

Your organization is implementing Workforce Identity Federation to allow employees to access Google Cloud using their existing Okta identity provider. The security team requires that federated sessions be valid for 4 hours to balance usability with security. You need to configure the workforce identity pool with this requirement. What should you do?

- **A.** Configure the session timeout in the Okta application settings to 4 hours before creating the workforce identity pool.
- **B.** Create an IAM custom role with a session duration constraint of 4 hours and assign it to federated users.
- **C.** Create a workforce identity pool with the --session-duration flag set to 14400s when running gcloud iam workforce-pools create.
- **D.** Create a workforce identity pool provider with the --token-lifetime flag set to 4h when creating the OIDC provider.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Incorrect because the session duration for Google Cloud access is controlled by the workforce identity pool configuration in Google Cloud, not by the IdP settings. The IdP manages its own session, but Google Cloud session duration is independent. Reference: <https://cloud.google.com/iam/docs/configuring-workforce-identity-federation>
- **B.** Incorrect because session duration is not controlled through IAM roles. It is configured at the workforce identity pool level when creating or updating the pool. Reference: <https://cloud.google.com/iam/docs/configuring-workforce-identity-federation>
- **C.** Correct because the session duration is configured at the workforce identity pool level and is specified in seconds. 4 hours equals 14400 seconds (4 x 3600). The session duration must be between 15 minutes (900s) and 12 hours (43200s), and this value falls within the valid range. Reference: <https://cloud.google.com/iam/docs/configuring-workforce-identity-federation>
- **D.** Incorrect because session duration is configured at the workforce identity pool level, not at the provider level. The --token-lifetime flag is not a valid parameter for workforce identity pool providers. Reference: <https://cloud.google.com/iam/docs/configuring-workforce-identity-federation>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPCSE%20e5df1851%5D%20Your%20organization%20is%20implementing%20Workforce%20Identity%20Federat&exam=PCSE&question=e5df1851>)

</details>

## <a id="q-6dabb01b"></a>Question 8 · ID 6dabb01b

*Domain: Managing operations*

A critical production incident requires immediate deployment of a hotfix container image, but the image has not yet been attested by your security team as required by your Binary Authorization policy. You need to deploy the image immediately while maintaining audit trails. What should you do?

- **A.** Deploy the image using breakglass by adding the label image-policy.k8s.io/break-glass: 'true' to the Pod specification, which allows deployment and logs the event to Cloud Audit Logs.
- **B.** Temporarily change the Binary Authorization policy evaluationMode to ALWAYS\_ALLOW, deploy the image, then revert the policy to its original configuration.
- **C.** Add the hotfix image path to the admissionWhitelistPatterns in the Binary Authorization policy to exempt it from attestation requirements.
- **D.** Disable Binary Authorization on the GKE cluster, deploy the image, and then re-enable Binary Authorization after deployment completes.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct because breakglass provides an emergency escape hatch that overrides Binary Authorization policy enforcement while maintaining complete audit trails. When images are deployed with breakglass, Binary Authorization logs the events to Cloud Audit Logs for later review and investigation. Reference: <https://cloud.google.com/binary-authorization/docs/using-breakglass>
- **B.** Incorrect because modifying the policy affects all deployments across the cluster, not just the emergency deployment. This approach lacks granularity and could allow other unauthorized images to be deployed during the window. Reference: <https://cloud.google.com/binary-authorization/docs/key-concepts>
- **C.** Incorrect because modifying the allowlist creates a permanent exemption that persists after the emergency. Breakglass is specifically designed for one-time emergency deployments while maintaining proper audit trails. Reference: <https://cloud.google.com/binary-authorization/docs/policy-yaml-reference>
- **D.** Incorrect because disabling Binary Authorization removes all deployment protections for the entire cluster and may disrupt other deployments. This approach is excessive for a single emergency deployment. Reference: <https://cloud.google.com/binary-authorization/docs/deploying-containers>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPCSE%206dabb01b%5D%20A%20critical%20production%20incident%20requires%20immediate%20deployment&exam=PCSE&question=6dabb01b>)

</details>

## <a id="q-c2091cb8"></a>Question 9 · ID c2091cb8

*Domain: Configuring access*

You are an organization policy administrator responsible for managing policies across a large enterprise. You need to configure a list constraint that denies specific service accounts from being used across all projects, but allow additional denied values to be added by folder administrators without removing the organization-level restrictions. How should folder administrators configure their policies?

- **A.** Select Override parent's policy and set restoreDefault to TRUE, then add the additional denied values.
- **B.** Select Inherit parent's policy and add additional denied values using a conditional rule based on tags.
- **C.** Select Override parent's policy and choose Replace under Policy enforcement, then add both the organization-level and additional denied values.
- **D.** Select Override parent's policy and choose Merge with parent under Policy enforcement, then add additional denied values to the list.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Incorrect because setting restoreDefault removes all policy configurations and reverts to the Google-managed default behavior, which would remove the organization-level restrictions rather than extending them. Reference: <https://docs.cloud.google.com/organization-policy/hierarchy-evaluation>
- **B.** Incorrect because when you select Inherit parent's policy, you cannot add additional rules or values at that level. You must select Override parent's policy to customize the policy at the folder level. Reference: <https://docs.cloud.google.com/organization-policy/apply-policies>
- **C.** Incorrect because Replace completely overrides the parent policy rather than merging with it. While you could manually add all values, this breaks the inheritance model and requires manual synchronization if the organization policy changes. Reference: <https://docs.cloud.google.com/organization-policy/hierarchy-evaluation>
- **D.** Correct because selecting Merge with parent for list constraints causes the policies to be merged, so the folder's denied values are combined with the organization's denied values. This allows folder administrators to add restrictions without overriding the parent policy. Reference: <https://docs.cloud.google.com/organization-policy/apply-policies>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPCSE%20c2091cb8%5D%20You%20are%20an%20organization%20policy%20administrator%20responsible%20for&exam=PCSE&question=c2091cb8>)

</details>

## <a id="q-323f77fa"></a>Question 10 · ID 323f77fa

*Domain: Managing operations*

Your organization uses VPC Service Controls to protect sensitive projects. You need to configure Security Command Center to publish finding notifications to a Pub/Sub topic inside a service perimeter. The Cloud Run function that processes these notifications is also inside the perimeter. What should you configure to allow Security Command Center notifications to reach the Pub/Sub topic?

- **A.** Create an ingress rule for the service perimeter that allows the Security Command Center notification service agent to access the Pub/Sub topic.
- **B.** Add the Security Command Center API to the list of restricted services in the VPC Service Controls perimeter.
- **C.** Move the Pub/Sub topic to a project outside the VPC Service Controls perimeter and configure the Cloud Run function to access it externally.
- **D.** Create an access level that includes the Security Command Center notification service account and assign it to the perimeter.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct because when the Pub/Sub topic is inside a VPC Service Controls perimeter, you must create ingress and egress rules for the principals and projects used to create notifications. The ingress rule must allow the NotificationConfig service agent to publish notifications to the Pub/Sub topic behind the service perimeter. Reference: <https://cloud.google.com/security-command-center/docs/how-to-notifications>
- **B.** Incorrect because adding Security Command Center to the restricted services list further restricts access to Security Command Center from within the perimeter. This does not grant the notification service agent access to publish to the Pub/Sub topic inside the perimeter. Reference: <https://cloud.google.com/vpc-service-controls/docs/overview>
- **C.** Incorrect because moving the Pub/Sub topic outside the perimeter would require the Cloud Run function to access resources outside its protected perimeter, which defeats the security benefits of VPC Service Controls and may violate organizational security policies. Reference: <https://cloud.google.com/vpc-service-controls/docs/ingress-egress-rules>
- **D.** Incorrect because access levels in VPC Service Controls are used to define conditions for allowing access, not to grant service agent access. The correct approach is to configure ingress rules specifically for the notification service agent. Reference: <https://cloud.google.com/vpc-service-controls/docs/access-levels>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPCSE%20323f77fa%5D%20Your%20organization%20uses%20VPC%20Service%20Controls%20to%20protect%20sensi&exam=PCSE&question=323f77fa>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Google. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← GCP exams](../README.md) · [All exams](../../README.md)
