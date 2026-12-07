[← Azure exams](../README.md) · [All exams](../../README.md)

# Azure AZ-400: DevOps Engineer Expert — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [20 more free questions and the full practice exam](<https://nex-arc-learning.com/azure/az-400>)

## <a id="q-92776b37"></a>Question 1 · ID 92776b37

*Domain: Design and implement build and release pipelines*

You are configuring code coverage reporting for a .NET Core project in Azure Pipelines YAML. You need to publish Cobertura-format code coverage results to the pipeline and ensure the pipeline fails if no coverage data is found. Which task configuration should you use?

- **A.** \- task: PublishCodeCoverageResults@<!-- -->2 inputs: summaryFileLocation: '<span>$</span>(System.DefaultWorkingDirectory)/\*\*/coverage.cobertura.xml' failIfCoverageEmpty: true
- **B.** \- task: PublishCodeCoverageResults@<!-- -->1 inputs: codeCoverageTool: 'Cobertura' summaryFileLocation: '<span>$</span>(System.DefaultWorkingDirectory)/\*\*/coverage.cobertura.xml' failIfCoverageEmpty: true
- **C.** \- task: PublishTestResults@<!-- -->2 inputs: testResultsFormat: 'Cobertura' testResultsFiles: '\*\*/coverage.cobertura.xml' failTaskOnFailedTests: true
- **D.** \- task: VSTest@<!-- -->3 inputs: codeCoverageEnabled: true summaryFileLocation: '<span>$</span>(System.DefaultWorkingDirectory)/\*\*/coverage.cobertura.xml'

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** PublishCodeCoverageResults@<!-- -->2 is the recommended task for publishing code coverage. The summaryFileLocation specifies the Cobertura XML file path, and failIfCoverageEmpty: true ensures the task fails if no coverage results are found. Reference: <https://learn.microsoft.com/en-us/azure/devops/pipelines/tasks/reference/publish-code-coverage-results-v2>
- **B.** PublishCodeCoverageResults@<!-- -->1 is deprecated and users should migrate to V2. The V2 task provides support for more coverage formats and additional features while maintaining all features of V1. Reference: <https://learn.microsoft.com/en-us/azure/devops/pipelines/tasks/reference/publish-code-coverage-results-v2>
- **C.** PublishTestResults@<!-- -->2 is designed for publishing test results, not code coverage results. It supports test result formats like JUnit, NUnit, and VSTest, not Cobertura code coverage. Reference: <https://learn.microsoft.com/en-us/azure/devops/pipelines/tasks/reference/publish-test-results-v2>
- **D.** The VSTest task can collect code coverage but does not use summaryFileLocation input for Cobertura files. VSTest generates its own coverage format and requires separate configuration. Reference: <https://learn.microsoft.com/en-us/azure/devops/pipelines/tasks/reference/vstest-v3>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAZ-400%2092776b37%5D%20You%20are%20configuring%20code%20coverage%20reporting%20for%20a%20.NET%20Core%20&exam=AZ-400&question=92776b37>)

</details>

## <a id="q-d8ad903d"></a>Question 2 · ID d8ad903d

*Domain: Design and implement build and release pipelines*

You develop a stateless microservice that is packaged with all of its runtime dependencies and must scale to zero when idle. You configure an Azure Pipelines release that deploys the microservice to Azure Container Apps. Which deployment artifact type should you use?

- **A.** a database task
- **B.** a script
- **C.** a container image
- **D.** a binary

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** A database task applies schema or data changes to a database during a release and does not deliver a microservice workload to Azure Container Apps. Reference: <https://learn.microsoft.com/en-us/azure/devops/pipelines/targets/azure-sqldb?view=azure-devops>
- **B.** A script artifact runs automation commands on an agent or host and does not represent the container image that Azure Container Apps needs to run the microservice. Reference: <https://learn.microsoft.com/en-us/azure/devops/pipelines/scripts/cross-platform-scripting?view=azure-devops>
- **C.** Azure Container Apps runs workloads from container images, so packaging the stateless microservice and its dependencies as a container image is the correct artifact for this deployment. Reference: <https://learn.microsoft.com/en-us/azure/container-apps/azure-pipelines>
- **D.** A binary artifact delivers compiled application files to a host with a built-in runtime, but Azure Container Apps requires a container image rather than loose application files. Reference: <https://learn.microsoft.com/en-us/azure/app-service/deploy-zip?tabs=cli>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAZ-400%20d8ad903d%5D%20You%20develop%20a%20stateless%20microservice%20that%20is%20packaged%20with%20a&exam=AZ-400&question=d8ad903d>)

</details>

## <a id="q-1f8d691c"></a>Question 3 · ID 1f8d691c

*Domain: Design and implement processes and communications*

You need to create a dashboard chart that displays the count of work items grouped by State for a specific team's current sprint. The chart must be based on a shared work item query and allow grouping by Tags. Which approach should you use?

- **A.** Add a Query Results widget to the dashboard and configure the chart visualization with Tag grouping
- **B.** Create a chart from the Queries &gt; Charts page using a flat-list query and select Tags as the Group by field
- **C.** Use a Cumulative Flow Diagram widget and filter by Tags to display work item counts by State
- **D.** Add a Chart for Work Items widget to the dashboard, select a shared flat-list query, and configure grouping by Tags

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** The Query Results widget displays work item results in a list format and does not provide chart visualization capabilities. It shows query results as a list, not as pie, bar, or other chart types with grouping. Reference: <https://learn.microsoft.com/en-us/azure/devops/report/dashboards/widget-catalog>
- **B.** Query-based charts created from the Queries &gt; Charts page do not support grouping by Tags. This limitation requires using the Chart for Work Items widget added directly to a dashboard to enable Tag grouping functionality. Reference: <https://learn.microsoft.com/en-us/azure/devops/report/dashboards/configure-chart-work-items-widget>
- **C.** The CFD widget shows work item counts by board columns over time, not grouped by Tags or State. It tracks flow through the development process and does not support Tag-based filtering or State grouping. Reference: <https://learn.microsoft.com/en-us/azure/devops/report/dashboards/cumulative-flow>
- **D.** The Chart for Work Items widget added directly to a dashboard supports grouping by Tags, which is not supported when creating charts from the Queries &gt; Charts page. You must use a flat-list shared query and configure the widget from the dashboard. Reference: <https://learn.microsoft.com/en-us/azure/devops/report/dashboards/configure-chart-work-items-widget>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAZ-400%201f8d691c%5D%20You%20need%20to%20create%20a%20dashboard%20chart%20that%20displays%20the%20count&exam=AZ-400&question=1f8d691c>)

</details>

## <a id="q-b3b2490d"></a>Question 4 · ID b3b2490d

*Domain: Develop a security and compliance plan*

You plan to configure an Azure Pipelines service connection to access secrets stored in an Azure Key Vault. The Key Vault uses the Vault access policy permission model. You need to configure the minimum required permissions for the service connection to retrieve secrets from the Key Vault. Which secret permissions should you assign to the service principal?

- **A.** Get only
- **B.** Get and List
- **C.** List only
- **D.** Get, List, and Set

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Get permission alone is insufficient. The Azure Key Vault task also requires List permission to enumerate the available secrets in the vault before downloading them. Reference: <https://learn.microsoft.com/en-us/azure/devops/pipelines/release/azure-key-vault>
- **B.** The Azure Key Vault task requires Get and List secret management permissions on the Key Vault. Get permission is required to retrieve secret values, and List permission is required to enumerate the secrets in the vault. Reference: <https://learn.microsoft.com/en-us/azure/devops/pipelines/release/azure-key-vault>
- **C.** List permission alone allows enumerating secrets but does not provide the ability to retrieve the actual secret values, which requires Get permission. Reference: <https://learn.microsoft.com/en-us/azure/devops/pipelines/release/azure-key-vault>
- **D.** Set permission allows creating or updating secrets in the Key Vault. This permission is not required for the pipeline to retrieve secrets and violates the principle of least privilege. Reference: <https://learn.microsoft.com/en-us/azure/devops/pipelines/release/azure-key-vault>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAZ-400%20b3b2490d%5D%20You%20plan%20to%20configure%20an%20Azure%20Pipelines%20service%20connection%20&exam=AZ-400&question=b3b2490d>)

</details>

## <a id="q-102ce943"></a>Question 5 · ID 102ce943

*Domain: Implement an instrumentation strategy*

You are analyzing container performance data from an Azure Kubernetes Service (AKS) cluster that has Container Insights enabled. You need to write a KQL query to retrieve Prometheus metrics that were scraped and sent to a Log Analytics workspace using the legacy Container Insights configuration. Which Log Analytics table should you query?

- **A.** Perf
- **B.** InsightsMetrics
- **C.** KubePodInventory
- **D.** ContainerLog

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** The Perf table stores performance counter data for nodes and containers with ObjectName values like K8SNode and K8SContainer, but it does not store the Prometheus metrics scraped through Container Insights configuration. Reference: <https://learn.microsoft.com/en-us/azure/azure-monitor/containers/container-insights-log-query>
- **B.** The InsightsMetrics table stores metrics collected by Container Insights, including Prometheus metrics that were scraped using the legacy configuration. You can filter for Prometheus metrics by using 'where Namespace contains prometheus' in your query. Reference: <https://learn.microsoft.com/en-us/azure/azure-monitor/containers/container-insights-log-query>
- **C.** The KubePodInventory table stores inventory data about Kubernetes pods including their status, containers, and node assignments, but it does not store Prometheus metrics data. Reference: <https://learn.microsoft.com/en-us/azure/azure-monitor/containers/container-insights-log-query>
- **D.** The ContainerLog table stores stdout and stderr logs from containers running in the cluster, not performance metrics or Prometheus data. Reference: <https://learn.microsoft.com/en-us/azure/azure-monitor/containers/container-insights-log-query>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAZ-400%20102ce943%5D%20You%20are%20analyzing%20container%20performance%20data%20from%20an%20Azure%20K&exam=AZ-400&question=102ce943>)

</details>

## <a id="q-379ebaa1"></a>Question 6 · ID 379ebaa1

*Domain: Design and implement build and release pipelines*

You have a classic release pipeline in Azure DevOps with three stages: Dev, QA, and Production. Packages from Azure Artifacts are deployed to each stage. You need to ensure that a designated team lead approves deployment before packages are promoted from QA to Production. Which configuration should you implement?

- **A.** Configure pre-deployment gates on the Production stage with an Azure Function that sends approval requests
- **B.** Configure a manual intervention task in the Production stage and add the team lead to the notification list
- **C.** Configure pre-deployment approvals on the Production stage and add the team lead as an approver
- **D.** Configure post-deployment approvals on the QA stage and add the team lead as an approver

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Pre-deployment gates automatically collect health signals from external services but are designed for automated checks, not manual approvals. Manual approvals should use the pre-deployment approvals feature, not gates with custom functions. Reference: <https://learn.microsoft.com/en-us/azure/devops/pipelines/release/approvals/gates>
- **B.** Manual intervention tasks are used to pause a deployment within a stage to prompt for values or allow manual tasks. However, pre-deployment approvals are the standard mechanism for controlling whether a deployment to a stage should start. Reference: <https://learn.microsoft.com/en-us/azure/devops/pipelines/release/deploy-using-approvals>
- **C.** Pre-deployment approvals in classic release pipelines ensure that deployment to a stage only happens after the designated user reviews and approves the changes. Configuring pre-deployment approvals on the Production stage will require the team lead to approve before the package deployment proceeds. Reference: <https://learn.microsoft.com/en-us/azure/devops/pipelines/release/approvals/approvals>
- **D.** Post-deployment approvals are executed after a release is deployed to a stage. While this would require approval after QA deployment completes, it does not directly control when Production deployment begins and creates a gap between approval and Production deployment. Reference: <https://learn.microsoft.com/en-us/azure/devops/pipelines/release/approvals/approvals>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAZ-400%20379ebaa1%5D%20You%20have%20a%20classic%20release%20pipeline%20in%20Azure%20DevOps%20with%20thr&exam=AZ-400&question=379ebaa1>)

</details>

## <a id="q-92383f9c"></a>Question 7 · ID 92383f9c

*Domain: Design and implement build and release pipelines*

You are configuring a GitHub Actions workflow that must run automatically when code is pushed to the main branch, when a pull request targets the main branch, and also allow manual execution with user-specified inputs. Which combination of trigger events should you use in the workflow YAML file?

- **A.** push, pull\_request, and repository\_dispatch
- **B.** push, pull\_request, and schedule
- **C.** push, check\_run, and workflow\_dispatch
- **D.** push, pull\_request, and workflow\_dispatch

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** The repository\_dispatch event is used for triggering workflows from external events via API calls from outside GitHub, not for manual execution with user inputs through the GitHub Actions UI. Reference: <https://learn.microsoft.com/en-us/dotnet/devops/github-actions-overview>
- **B.** The schedule event triggers workflows based on cron schedules at specific times, not manual execution with user-specified inputs through the GitHub UI. Reference: <https://learn.microsoft.com/en-us/dotnet/devops/github-actions-overview>
- **C.** The check\_run event is triggered when check run activity occurs and is used for status checks, not for triggering workflows on pull request events targeting specific branches. Reference: <https://learn.microsoft.com/en-us/dotnet/devops/github-actions-overview>
- **D.** The push trigger handles automatic execution on code pushes to branches, pull\_request triggers on PR events targeting branches, and workflow\_dispatch enables manual execution with optional user inputs through the GitHub Actions UI. Together they address all three requirements. Reference: <https://learn.microsoft.com/en-us/dotnet/devops/github-actions-overview>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAZ-400%2092383f9c%5D%20You%20are%20configuring%20a%20GitHub%20Actions%20workflow%20that%20must%20run%20&exam=AZ-400&question=92383f9c>)

</details>

## <a id="q-c917effd"></a>Question 8 · ID c917effd

*Domain: Design and implement build and release pipelines*

You have an Azure Pipelines YAML pipeline that needs to install npm packages from GitHub Packages as part of a build process using custom npm scripts. You need to authenticate with GitHub Packages before running the npm install command. Which task should you use to provide authentication credentials to the npm client?

- **A.** npmAuthenticate@<!-- -->0
- **B.** DownloadGitHubNpmPackage@<!-- -->1
- **C.** UseNode@<!-- -->1 with authentication enabled
- **D.** Npm@<!-- -->1 with customRegistry set to useFeed

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** The npmAuthenticate@<!-- -->0 task is a lightweight authentication task that appends authentication details to the .npmrc file for external registries like GitHub Packages. This enables subsequent npm commands and task runners to authenticate with private registries. Reference: <https://learn.microsoft.com/en-us/azure/devops/pipelines/tasks/reference/npm-authenticate-v0>
- **B.** The DownloadGitHubNpmPackage@<!-- -->1 task is used to install specific npm packages directly from GitHub, not to provide authentication for custom npm scripts. For script-based workflows, npmAuthenticate@<!-- -->0 is the appropriate task. Reference: <https://learn.microsoft.com/en-us/azure/devops/pipelines/tasks/reference/download-github-npm-package-v1>
- **C.** UseNode@<!-- -->1 is used to set up Node.js version on the agent but does not provide authentication functionality for package registries. A separate authentication task is required for GitHub Packages. Reference: <https://learn.microsoft.com/en-us/azure/devops/pipelines/ecosystems/customize-javascript>
- **D.** The Npm@<!-- -->1 task with useFeed is designed for Azure Artifacts feeds, not external registries like GitHub Packages. For GitHub Packages, you need npmAuthenticate@<!-- -->0 with a service connection configured for the external registry. Reference: <https://learn.microsoft.com/en-us/azure/devops/pipelines/tasks/reference/npm-v1>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAZ-400%20c917effd%5D%20You%20have%20an%20Azure%20Pipelines%20YAML%20pipeline%20that%20needs%20to%20inst&exam=AZ-400&question=c917effd>)

</details>

## <a id="q-cb477298"></a>Question 9 · ID cb477298

*Domain: Design and implement build and release pipelines*

You have an Azure DevOps project that uses Azure Repos for source control. You create a YAML pipeline that runs automated tests. You need to ensure that the pipeline runs only when pull requests target the main branch. The pipeline should NOT run when changes are pushed directly to any branch. What should you configure?

- **A.** Configure a pr trigger in the YAML file with branches include for main
- **B.** Add pr: none to the YAML file and configure a build validation policy on the main branch
- **C.** Add a trigger section with branches include for main only
- **D.** Add trigger: none to the YAML file and configure a build validation policy on the main branch

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** YAML PR triggers are supported only in GitHub and Bitbucket Cloud. If you use Azure Repos Git, you must configure a branch policy for build validation to trigger your build pipeline for pull request validation. YAML pr triggers will not work for Azure Repos. Reference: <https://learn.microsoft.com/en-us/azure/devops/pipelines/yaml-schema/pr>
- **B.** While the build validation policy is correct, adding pr: none to the YAML file is unnecessary for Azure Repos Git because YAML PR triggers are not supported for Azure Repos. The CI trigger would still cause the pipeline to run on pushes unless disabled with trigger: none. Reference: <https://learn.microsoft.com/en-us/azure/devops/pipelines/yaml-schema/pr>
- **C.** Adding a trigger section with branches include for main would cause the pipeline to run when changes are pushed to main, which contradicts the requirement that the pipeline should NOT run on direct pushes. This configures CI triggers, not PR validation. Reference: <https://learn.microsoft.com/en-us/azure/devops/pipelines/yaml-schema/trigger>
- **D.** Adding trigger: none disables the default CI trigger that runs on pushes. For Azure Repos Git, YAML PR triggers are not supported, so you must configure a build validation branch policy to trigger the pipeline for pull request validation. This combination ensures the pipeline runs only for pull requests targeting main. Reference: <https://learn.microsoft.com/en-us/azure/devops/pipelines/repos/azure-repos-git>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAZ-400%20cb477298%5D%20You%20have%20an%20Azure%20DevOps%20project%20that%20uses%20Azure%20Repos%20for%20s&exam=AZ-400&question=cb477298>)

</details>

## <a id="q-6ff6f4f5"></a>Question 10 · ID 6ff6f4f5

*Domain: Design and implement a source control strategy*

You manage an Azure DevOps project with multiple feature branches being merged to the main branch through pull requests. A build validation policy is configured on the main branch. Developers report that their pull requests show failed build status immediately after another developers pull request is merged, even though they have not pushed any new changes. You need to configure the policy to reduce this friction while still requiring builds to pass before merge. What should you configure for the build expiration setting?

- **A.** Never
- **B.** After n hours if the main branch has been updated
- **C.** Manual trigger only
- **D.** Immediately when the main branch is updated

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** This option never invalidates the build status when the target branch updates. While this eliminates friction entirely, it creates risk of introducing build breaks since stale PRs could complete despite not having been built against recent changes to the main branch. Reference: <https://learn.microsoft.com/en-us/azure/devops/repos/git/branch-policies>
- **B.** This option preserves the build status when the protected branch updates, setting an expiration time based on the original build completion. If the build is within the expiration window, developers are not forced to rebuild immediately when another PR is merged, reducing friction while ensuring builds are not too stale. Reference: <https://learn.microsoft.com/en-us/azure/devops/repos/git/branch-policies>
- **C.** Manual trigger only is a trigger setting that requires manual initiation of builds rather than automatic triggering. This does not address the build expiration behavior when the target branch is updated and would not solve the friction issue. Reference: <https://learn.microsoft.com/en-us/azure/devops/repos/git/branch-policies>
- **D.** This option sets PR build policy status to failed whenever the target branch is updated and requeues a build. While this ensures the PR changes build successfully against the latest target, it causes the friction the developers are experiencing where all PRs must rebuild after any merge. Reference: <https://learn.microsoft.com/en-us/azure/devops/repos/git/branch-policies>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAZ-400%206ff6f4f5%5D%20You%20manage%20an%20Azure%20DevOps%20project%20with%20multiple%20feature%20bra&exam=AZ-400&question=6ff6f4f5>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Microsoft. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← Azure exams](../README.md) · [All exams](../../README.md)
