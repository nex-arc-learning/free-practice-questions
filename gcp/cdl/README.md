[← GCP exams](../README.md) · [All exams](../../README.md)

# GCP CDL: Cloud Digital Leader — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [20 more free questions and the full practice exam](<https://nex-arc-learning.com/gcp/cdl>)

## <a id="q-057fec28"></a>Question 1 · ID 057fec28

*Domain: Scaling with Google Cloud Operations*

An organization is implementing site reliability engineering practices and needs to measure the performance of their service. They want to track the ratio of successful HTTP responses to total requests. Which Service Monitoring component does this measurement represent?

- **A.** Compliance period
- **B.** Service-level objective (SLO)
- **C.** Error budget
- **D.** Service-level indicator (SLI)

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Incorrect because a compliance period is the time window over which SLI performance is measured against the SLO goal, not a performance measurement. Reference: <https://cloud.google.com/stackdriver/docs/solutions/slo-monitoring>
- **B.** Incorrect because an SLO is a target value for an SLI measured over a period of time, not the performance measurement itself. Reference: <https://cloud.google.com/stackdriver/docs/solutions/slo-monitoring>
- **C.** Incorrect because the error budget is derived from the SLO and represents acceptable failures, not the actual performance measurement. Reference: <https://cloud.google.com/stackdriver/docs/solutions/slo-monitoring>
- **D.** Correct because an SLI is a measurement of performance for the service. The ratio of successful HTTP responses to total requests is a common availability SLI used in Service Monitoring. Reference: <https://cloud.google.com/stackdriver/docs/solutions/slo-monitoring>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BCDL%20057fec28%5D%20An%20organization%20is%20implementing%20site%20reliability%20engineering&exam=CDL&question=057fec28>)

</details>

## <a id="q-d1aada09"></a>Question 2 · ID d1aada09

*Domain: Digital Transformation with Google Cloud*

A company is using Cloud SQL to run a critical MySQL database. According to Google Cloud's shared responsibility model, which security task is Google's responsibility?

- **A.** Managing and tuning database performance based on workload requirements
- **B.** Installing and maintaining the database software and applying security patches
- **C.** Configuring the Cloud SQL instance for high availability and disaster recovery
- **D.** Securing access, authentication, and authorization using appropriate controls

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Incorrect because the customer is responsible for managing, tuning, and optimizing the database performance based on the workload and instance configuration. Reference: <https://cloud.google.com/sql/docs/mysql/shared-responsibility>
- **B.** Correct because Google's responsibility for Cloud SQL includes installing and maintaining the database software, which encompasses security updates and patches. Reference: <https://cloud.google.com/sql/docs/mysql/shared-responsibility>
- **C.** Incorrect because the customer is responsible for configuring the Cloud SQL instance for high availability and zonal/regional disaster recovery based on their requirements. Reference: <https://cloud.google.com/sql/docs/mysql/shared-responsibility>
- **D.** Incorrect because the customer is responsible for securing access, authentication, and authorization using appropriate controls for their Cloud SQL instances. Reference: <https://cloud.google.com/sql/docs/mysql/shared-responsibility>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BCDL%20d1aada09%5D%20A%20company%20is%20using%20Cloud%20SQL%20to%20run%20a%20critical%20MySQL%20databas&exam=CDL&question=d1aada09>)

</details>

## <a id="q-f6c8927e"></a>Question 3 · ID f6c8927e

*Domain: Trust and Security with Google Cloud*

An online retailer is concerned that attackers could flood its public-facing web application with traffic to make it unavailable to legitimate customers. Which Google Cloud service should they use to defend against this type of attack?

- **A.** Cloud Interconnect
- **B.** Google Cloud Armor
- **C.** Cloud DNS
- **D.** Cloud Storage

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Incorrect because Cloud Interconnect provides a dedicated connection between an on-premises network and Google Cloud, and does not defend against denial-of-service attacks. Reference: <https://docs.cloud.google.com/network-connectivity/docs/interconnect/concepts/overview>
- **B.** Correct because Google Cloud Armor helps protect applications and services from volumetric distributed denial-of-service (DDoS) attacks, keeping the application available to legitimate customers. Reference: <https://docs.cloud.google.com/armor/docs/cloud-armor-overview>
- **C.** Incorrect because Cloud DNS is a managed domain name system service for translating names to IP addresses, and is not designed to mitigate denial-of-service attacks. Reference: <https://docs.cloud.google.com/dns/docs/overview>
- **D.** Incorrect because Cloud Storage is an object storage service for data and does not protect web applications from traffic-based attacks. Reference: <https://docs.cloud.google.com/storage/docs/introduction>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BCDL%20f6c8927e%5D%20An%20online%20retailer%20is%20concerned%20that%20attackers%20could%20flood%20i&exam=CDL&question=f6c8927e>)

</details>

## <a id="q-29494af7"></a>Question 4 · ID 29494af7

*Domain: Digital Transformation with Google Cloud*

An organization wants to deploy containerized applications at scale but does not have deep Kubernetes expertise in-house. They want to minimize time spent managing infrastructure. Which Google Cloud solution should the organization use?

- **A.** Google Kubernetes Engine in Autopilot mode
- **B.** Google Kubernetes Engine in Standard mode with manually configured node pools
- **C.** Compute Engine with custom VM configurations for each container
- **D.** Cloud Run functions for all containerized workloads

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct because GKE Autopilot is a fully managed Kubernetes experience that manages the cluster infrastructure, control plane, and nodes, allowing organizations to focus on their software without requiring deep Kubernetes expertise. Reference: <https://cloud.google.com/kubernetes-engine/docs/concepts/autopilot-overview>
- **B.** Incorrect because GKE Standard mode requires organizations to manually manage and configure their node pools, which requires more Kubernetes expertise and time spent on infrastructure management. Reference: <https://cloud.google.com/kubernetes-engine/docs/concepts/autopilot-overview>
- **C.** Incorrect because running containers directly on Compute Engine VMs without orchestration requires significant manual management and does not provide the benefits of Kubernetes automation. Reference: <https://cloud.google.com/kubernetes-engine/docs/concepts/kubernetes-engine-overview>
- **D.** Incorrect because Cloud Run functions is designed for event-driven, single-purpose functions, not for running general containerized applications at scale that require orchestration. Reference: <https://cloud.google.com/kubernetes-engine/docs/concepts/kubernetes-engine-overview>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BCDL%2029494af7%5D%20An%20organization%20wants%20to%20deploy%20containerized%20applications%20a&exam=CDL&question=29494af7>)

</details>

## <a id="q-b6838205"></a>Question 5 · ID b6838205

*Domain: Scaling with Google Cloud Operations*

An organization wants their Cloud Billing budget to do more than send email alerts; they want spending events to automatically trigger a script that can take action when a threshold is reached. How should they configure the budget?

- **A.** Connect the budget to a Pub/Sub topic to receive programmatic notifications that can trigger automated responses.
- **B.** Replace the budget with a resource quota policy, since quotas can run scripts when limits are hit.
- **C.** Increase the budget threshold percentage so that the alert email is sent earlier to the team.
- **D.** Rely on the default budget email alerts and have an administrator manually run the script when an alert arrives.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct because connecting a budget to a Pub/Sub topic publishes programmatic notifications that downstream services, such as Cloud Run functions, can act on to automate cost-control responses. Reference: <https://cloud.google.com/billing/docs/how-to/notify>
- **B.** Incorrect because resource quotas enforce hard consumption limits but do not publish events or trigger custom scripts. Reference: <https://cloud.google.com/docs/quotas/overview>
- **C.** Incorrect because changing the threshold only affects when an email is sent and does not enable any automated action. Reference: <https://cloud.google.com/billing/docs/how-to/budgets>
- **D.** Incorrect because manual action based on emails is reactive and not automated, which is exactly what the organization is trying to avoid. Reference: <https://cloud.google.com/billing/docs/how-to/budgets>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BCDL%20b6838205%5D%20An%20organization%20wants%20their%20Cloud%20Billing%20budget%20to%20do%20more%20&exam=CDL&question=b6838205>)

</details>

## <a id="q-6c63c7ae"></a>Question 6 · ID 6c63c7ae

*Domain: Innovating with Google Cloud Artificial Intelligence*

A data analytics team uses dashboards to report on last quarter's sales figures. The business now wants to predict which customers are likely to cancel their subscriptions next quarter. How does this new goal differ from their current work?

- **A.** Predicting future cancellations requires machine learning, whereas reporting on past sales is traditional data analytics.
- **B.** Both goals are forms of machine learning because they each involve analyzing customer information in dashboards.
- **C.** Predicting future cancellations is business intelligence, whereas reporting on past sales requires machine learning.
- **D.** Both goals are forms of business intelligence because they each rely on the same historical sales data.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct because traditional data analytics and business intelligence describe what has already happened, while machine learning uses data to predict future outcomes such as customer churn. Reference: <https://cloud.google.com/learn/what-is-machine-learning>
- **B.** Incorrect because reporting historical figures in dashboards is descriptive analytics, not machine learning. Reference: <https://cloud.google.com/learn/what-is-machine-learning>
- **C.** Incorrect because business intelligence focuses on describing historical data, and predicting outcomes is a machine learning task, so the two are reversed here. Reference: <https://cloud.google.com/learn/what-is-business-intelligence>
- **D.** Incorrect because predicting future events is a machine learning task and goes beyond business intelligence, even when both use historical data. Reference: <https://cloud.google.com/learn/what-is-business-intelligence>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BCDL%206c63c7ae%5D%20A%20data%20analytics%20team%20uses%20dashboards%20to%20report%20on%20last%20quar&exam=CDL&question=6c63c7ae>)

</details>

## <a id="q-402f4d52"></a>Question 7 · ID 402f4d52

*Domain: Exploring Data Transformation with Google Cloud*

A sales manager wants to automatically receive a key Looker dashboard built on BigQuery data by email every Monday morning without having to log in and run it manually. Which Looker capability best meets this need?

- **A.** Scheduled deliveries, which send dashboards to recipients automatically on a recurring basis.
- **B.** Explores, which let users ask ad hoc questions of governed data without writing SQL.
- **C.** Looker alerts, which trigger only when a monitored value crosses a set threshold.
- **D.** Embedded analytics, which place Looker content inside an external application.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct because the Looker Scheduler delivers dashboards and looks to recipients on a defined recurring schedule, removing the need to log in and run reports manually. Reference: <https://docs.cloud.google.com/looker/docs/scheduling>
- **B.** Incorrect because Explores support interactive self-service analysis but do not automatically distribute a dashboard on a schedule. Reference: <https://docs.cloud.google.com/looker/docs/exploring-self-service>
- **C.** Incorrect because alerts are condition-based notifications, not a regular time-based delivery of a full dashboard. Reference: <https://docs.cloud.google.com/looker/docs/alerts-overview>
- **D.** Incorrect because embedded analytics integrates content into other applications rather than emailing a dashboard on a recurring schedule. Reference: <https://docs.cloud.google.com/looker/docs/embed-overview>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BCDL%20402f4d52%5D%20A%20sales%20manager%20wants%20to%20automatically%20receive%20a%20key%20Looker%20&exam=CDL&question=402f4d52>)

</details>

## <a id="q-b3bea2e8"></a>Question 8 · ID b3bea2e8

*Domain: Modernize Infrastructure and Applications with Google Cloud*

An organization wants to automate the building of container images whenever developers push code changes to their GitHub repository. They want a solution that requires no infrastructure management. Which Google Cloud service should they use?

- **A.** Cloud Run
- **B.** Compute Engine
- **C.** Google Kubernetes Engine
- **D.** Cloud Build

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Incorrect because Cloud Run is a serverless container deployment platform for running applications, not for building container images from source code. Reference: <https://cloud.google.com/run/docs>
- **B.** Incorrect because Compute Engine provides virtual machines that require infrastructure management, and does not provide built-in CI/CD automation for building container images. Reference: <https://cloud.google.com/compute/docs>
- **C.** Incorrect because GKE is a managed Kubernetes service for running containerized workloads, not for building container images automatically from source code. Reference: <https://cloud.google.com/kubernetes-engine/docs>
- **D.** Correct because Cloud Build is a fully managed serverless CI/CD platform that can automatically build container images in response to code changes using build triggers. It requires no infrastructure to set up, upgrade, or scale and integrates with GitHub and other source repositories. Reference: <https://cloud.google.com/build/docs/overview>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BCDL%20b3bea2e8%5D%20An%20organization%20wants%20to%20automate%20the%20building%20of%20container%20&exam=CDL&question=b3bea2e8>)

</details>

## <a id="q-0c01a7ed"></a>Question 9 · ID 0c01a7ed

*Domain: Trust and Security with Google Cloud*

An application running on Compute Engine needs to authenticate to BigQuery to run queries without relying on any individual employee's username and password. Which Cloud IAM feature provides an identity for this non-human workload?

- **A.** A service account
- **B.** Cloud Audit Logs
- **C.** A custom IAM role
- **D.** Two-step verification

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct because a service account is a special kind of identity used by applications and workloads, rather than people, to authenticate themselves and access Google Cloud resources securely. Reference: <https://cloud.google.com/iam/docs/service-account-overview>
- **B.** Incorrect because Cloud Audit Logs records who did what and when for auditing purposes, but it does not provide an identity that a workload can use to authenticate. Reference: <https://cloud.google.com/logging/docs/audit/understanding-audit-logs>
- **C.** Incorrect because a custom IAM role is a bundle of permissions used for authorization, defining what an identity may do rather than providing the identity itself. Reference: <https://cloud.google.com/iam/docs/creating-custom-roles>
- **D.** Incorrect because two-step verification is a method to strengthen the authentication of human users at sign-in, and is not used to give applications an identity.

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BCDL%200c01a7ed%5D%20An%20application%20running%20on%20Compute%20Engine%20needs%20to%20authentica&exam=CDL&question=0c01a7ed>)

</details>

## <a id="q-0608be5a"></a>Question 10 · ID 0608be5a

*Domain: Modernize Infrastructure and Applications with Google Cloud*

A regulated company runs GKE Enterprise clusters on-premises and in two public clouds. They must enforce the same security and configuration policies across every cluster. Which approach does GKE Enterprise provide to achieve this?

- **A.** A requirement to rewrite each application as a serverless function before any security policy can be applied to the workload.
- **B.** Centralized configuration and policy management, which applies the same rules consistently to every cluster in the fleet from a single source.
- **C.** Manual configuration of each cluster individually by separate teams that are responsible for each on-premises and cloud environment.
- **D.** Automatic deletion of any cluster that runs outside of Google Cloud, in order to keep all policies within a single provider.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Incorrect because applying consistent policies does not require rewriting applications as serverless functions. Reference: <https://cloud.google.com/kubernetes-engine/enterprise/config-sync/docs/overview>
- **B.** Correct because GKE Enterprise enables centralized configuration and policy management so consistent rules are applied across all clusters from one source of truth. Reference: <https://cloud.google.com/kubernetes-engine/enterprise/config-sync/docs/overview>
- **C.** Incorrect because configuring each cluster manually is error-prone and inconsistent, which is precisely what centralized policy management is designed to avoid. Reference: <https://cloud.google.com/kubernetes-engine/enterprise/config-sync/docs/overview>
- **D.** Incorrect because GKE Enterprise is built to manage clusters across multiple environments, not to delete clusters running outside Google Cloud. Reference: <https://cloud.google.com/kubernetes-engine/enterprise/docs/concepts/overview>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BCDL%200608be5a%5D%20A%20regulated%20company%20runs%20GKE%20Enterprise%20clusters%20on-premises&exam=CDL&question=0608be5a>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Google. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← GCP exams](../README.md) · [All exams](../../README.md)
