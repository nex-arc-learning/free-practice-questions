[← HashiCorp exams](../README.md) · [All exams](../../README.md)

# HashiCorp TA-004: Terraform Associate — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [10 more free questions and the full practice exam](<https://nex-arc-learning.com/hashicorp/ta-004>)

## <a id="q-70173bd9"></a>Question 1 · ID 70173bd9

*Domain: Terraform modules*

Inside a child module you see the expression `var.bucket_name`. A new engineer asks where that reference gets its value from. Which answer correctly describes the scope of a `var.<NAME>` reference in Terraform?

- **A.** The reference resolves to the `variable "bucket_name"` block declared within that same child module, because a `var.<NAME>` reference is scoped to the module that declares the variable and cannot reach a variable of the same name that happens to be declared in any other module.
- **B.** The reference resolves to an output named `bucket_name` that a sibling module has exported, since `var.` is the syntax that Terraform uses to consume another module's published output values from inside the current module's configuration.
- **C.** The reference resolves against a shared variable table that Terraform assembles from every module in the run, so `var.bucket_name` returns the very first variable named `bucket_name` that it happens to find anywhere in the whole configuration.
- **D.** The reference resolves to whatever value `bucket_name` currently holds in the root module, because a `var.<NAME>` reference always walks up the module tree to the top-level root configuration in order to find the value it should return.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct. To reference a variable you use `var.<NAME>`, and that reference is resolved against the `variable` block in the module where the expression appears. A variable of the same name in another module is a separate value that this reference cannot see. Reference: <https://developer.hashicorp.com/terraform/language/values/variables>
- **B.** Incorrect. A sibling module's output is read as `module.<NAME>.bucket_name`, not with the `var.` prefix. The `var.` prefix always refers to an input variable declared in the current module, never to another module's output. Reference: <https://developer.hashicorp.com/terraform/language/modules/develop>
- **C.** Incorrect. Terraform does not build a shared cross-module variable table. Each module keeps its own variables, so `var.bucket_name` can only ever mean the `bucket_name` declared in the module where the reference is written. Reference: <https://developer.hashicorp.com/terraform/language/modules/develop/structure>
- **D.** Incorrect. A `var.<NAME>` reference does not walk up to the root; it is scoped to the declaring module. If the child needs the root's value it must declare its own `bucket_name` variable and have the value passed in as an argument. Reference: <https://developer.hashicorp.com/terraform/language/block/variable>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BTA-004%2070173bd9%5D%20Inside%20a%20child%20module%20you%20see%20the%20expression%20%60var.bucket_nam&exam=TA-004&question=70173bd9>)

</details>

## <a id="q-13d7151f"></a>Question 2 · ID 13d7151f

*Domain: Terraform configuration*

To reduce exposure, an engineer marks the output that surfaces a Vault-sourced password as sensitive = true and expects that Terraform will therefore keep the password out of the state file. When they inspect the state after terraform apply, what do they find?

- **A.** The password is gone from state, since any value that originates from the Vault provider is exempt from state persistence regardless of the sensitive flag.
- **B.** The password is absent from state, because sensitive = true substitutes a masked token in state and keeps the real value in the provider's transient cache, requiring terraform output -raw to reveal it.
- **C.** The password is still stored in the state file in plain text; the sensitive flag only redacts the value from CLI and plan output, not from what Terraform writes to state.
- **D.** The password appears in state but is stored as an irreversible one-way hash, so the sensitive flag protected it after all.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Incorrect. Values read from the Vault provider are not exempt from state; they are persisted to state and plan files in plain text like any other data source result. Reference: <https://registry.terraform.io/providers/hashicorp/vault/latest/docs/data-sources/generic_secret>
- **B.** Incorrect. The sensitive flag does not mask or remove the value in state, and there is no substituted token or provider cache mechanism; the real value is written to state in cleartext. Reference: <https://developer.hashicorp.com/terraform/language/state/sensitive-data>
- **C.** Correct. Marking an output sensitive = true only redacts it from Terraform's CLI and plan output. Terraform still stores the underlying value in state, so a Vault-sourced password remains in the state file in plain text. Reference: <https://developer.hashicorp.com/terraform/language/manage-sensitive-data>
- **D.** Incorrect. Terraform writes values to state verbatim, not as a hash. The mechanism that actually avoids persistence is ephemeral values, not the sensitive flag. Reference: <https://developer.hashicorp.com/terraform/language/resources/ephemeral>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BTA-004%2013d7151f%5D%20To%20reduce%20exposure%2C%20an%20engineer%20marks%20the%20output%20that%20surfac&exam=TA-004&question=13d7151f>)

</details>

## <a id="q-fa888c2f"></a>Question 3 · ID fa888c2f

*Domain: Terraform configuration*

An engineer has a variable `var.ports` that holds a list of port numbers and needs one expression that returns the highest port in the list using Terraform's built-in `max` function. Because `max` expects individual number arguments rather than a single list, which expression correctly produces the maximum?

- **A.** max(var.ports)
- **B.** max(var.ports...)
- **C.** max(var.ports\[\*\])
- **D.** max(var.ports…)

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Incorrect. Without the `...` expansion symbol this passes the whole list as a single argument, but `max` expects individual numbers, so Terraform reports an invalid-argument type error rather than returning the maximum. Reference: <https://developer.hashicorp.com/terraform/language/functions/min>
- **B.** Correct. `max` is variadic and takes individual numbers; when the numbers are already in a list or set, the documentation says to use `...` to expand the collection to individual arguments, for example `max([12, 54, 3]...)`. So `max(var.ports...)` passes each port as its own argument. Reference: <https://developer.hashicorp.com/terraform/language/functions/min>
- **C.** Incorrect. `[*]` is a splat expression used to extract attributes from a list of objects; it still yields a list value, not separate positional arguments, so `max` again receives one list instead of individual numbers. Reference: <https://developer.hashicorp.com/terraform/language/expressions/splat>
- **D.** Incorrect. The expansion symbol must be three ordinary periods (`...`); this uses a single Unicode ellipsis character (`…`), which the documentation explicitly says is not the expansion symbol, so it does not parse. Reference: <https://developer.hashicorp.com/terraform/language/expressions/function-calls>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BTA-004%20fa888c2f%5D%20An%20engineer%20has%20a%20variable%20%60var.ports%60%20that%20holds%20a%20list%20of%20&exam=TA-004&question=fa888c2f>)

</details>

## <a id="q-7ad21458"></a>Question 4 · ID 7ad21458

*Domain: Core Terraform workflow*

A developer opening a pull request proposes adding `.terraform.lock.hcl` to the project's `.gitignore`, arguing it is just a machine-generated artifact. Following HashiCorp's guidance for the dependency lock file, how should the team actually handle this file in their version control repository?

- **A.** Add it to .gitignore, since each machine should just generate its own lock file locally on every run.
- **B.** Commit it, but only after deleting the recorded checksums, since those hashes are host-specific and would otherwise break other developers' installs.
- **C.** Keep it out of the repository and store the approved provider versions in a separate document, then have each engineer copy them into their own generated lock file after cloning.
- **D.** Commit .terraform.lock.hcl to version control, so teammates and CI systems install the same provider versions and can review dependency changes in code review.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Incorrect. Ignoring the lock file defeats its purpose: letting each machine regenerate it means different runs could select different provider versions, exactly the drift the lock file exists to prevent, since init records the latest matching version at that moment. Reference: <https://developer.hashicorp.com/terraform/language/providers/requirements>
- **B.** Incorrect. The checksums are not host-specific and must not be stripped; they let every developer verify they installed an identical provider package. Removing them would weaken the integrity check the lock file is designed to provide. Reference: <https://developer.hashicorp.com/terraform/language/files/dependency-lock>
- **C.** Incorrect. Maintaining provider versions in a side document that engineers copy by hand is error-prone and unnecessary; the lock file already captures the exact versions and checksums automatically. Committing the lock file itself is the supported mechanism. Reference: <https://developer.hashicorp.com/terraform/cli/commands/init>
- **D.** Correct. HashiCorp says you should include .terraform.lock.hcl in your version control repository so you can discuss changes to external dependencies via code review, and so every collaborator and automation selects the same provider versions. Reference: <https://developer.hashicorp.com/terraform/language/files/dependency-lock>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BTA-004%207ad21458%5D%20A%20developer%20opening%20a%20pull%20request%20proposes%20adding%20%60.terrafo&exam=TA-004&question=7ad21458>)

</details>

## <a id="q-3d47f293"></a>Question 5 · ID 3d47f293

*Domain: Maintain infrastructure with Terraform*

During a `terraform apply`, an engineer sees a resource being created with an attribute value they never configured, and they suspect the fault lies in the cloud provider's plugin rather than in Terraform itself. They want detailed logs from only the provider plugins, without Terraform core's graph and plan output cluttering the stream. What should they do?

- **A.** Set the `TF_LOG_PROVIDER` environment variable to a level such as `TRACE`, which enables detailed logging for the provider plugins only.
- **B.** Set `TF_LOG=TRACE` to capture everything, then pipe the output through an external filter that drops every line whose subsystem is not the provider, leaving only provider entries.
- **C.** Set the `TF_LOG_CORE` environment variable, which restricts detailed logging to the provider plugins while silencing Terraform core.
- **D.** Set `TF_LOG_PATH` to a provider-specific file, which causes Terraform to write only the provider plugin logs to that file.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct. `TF_LOG_CORE` and `TF_LOG_PROVIDER` let you enable logging separately for Terraform core and for the provider plugins; setting `TF_LOG_PROVIDER` scopes the detailed output to the provider plugins, so the engineer sees plugin activity without core's graph and plan noise. References: <https://developer.hashicorp.com/terraform/internals/debugging> and <https://developer.hashicorp.com/terraform/plugin/how-terraform-works>
- **B.** Incorrect. `TF_LOG` enables detailed logs for both Terraform core and the provider plugins at once, so this captures the full combined stream and forces manual post-filtering; `TF_LOG_PROVIDER` already scopes logging to the providers natively without any external tooling. Reference: <https://developer.hashicorp.com/terraform/cli/config/environment-variables>
- **C.** Incorrect. `TF_LOG_CORE` scopes logging to Terraform core, the subsystem that reads configuration and builds the resource graph, not to the provider plugins, which run as separate processes and make the API calls. It would silence exactly the logs the engineer wants. Reference: <https://developer.hashicorp.com/terraform/internals/debugging>
- **D.** Incorrect. `TF_LOG_PATH` only specifies a destination file for persisted output; it neither enables logging nor scopes it to a subsystem, and even when it is set `TF_LOG` must be set for any logging to occur. Reference: <https://developer.hashicorp.com/terraform/cli/config/environment-variables>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BTA-004%203d47f293%5D%20During%20a%20%60terraform%20apply%60%2C%20an%20engineer%20sees%20a%20resource%20bein&exam=TA-004&question=3d47f293>)

</details>

## <a id="q-fc6e42a3"></a>Question 6 · ID fc6e42a3

*Domain: HCP Terraform*

An engineer accustomed to CLI workspaces, where every workspace in a directory runs the same single configuration, is surprised to learn that in HCP Terraform two different workspaces can be linked to two entirely different Terraform configurations. Which statement best explains the difference between the two workspace features?

- **A.** There is no real difference; the engineer simply mislabeled two CLI workspaces as HCP Terraform workspaces.
- **B.** HCP workspaces hold different configurations only because HCP Terraform silently clones the local working directory for each one, syncing all clones to one shared backend and one common set of variables.
- **C.** CLI workspaces share one configuration and differ only in state, whereas each HCP Terraform workspace has its own configuration, variables, state, and run history and behaves like a separate working directory.
- **D.** Both CLI and HCP workspaces can each hold a different configuration; the only difference is that HCP stores the state remotely.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Incorrect. Both tools have a feature called workspaces, but they function differently, so this is not a labeling mistake. HCP Terraform workspaces genuinely differ from CLI workspaces in that each holds its own configuration. Reference: <https://developer.hashicorp.com/terraform/cloud-docs/workspaces>
- **B.** Incorrect. HCP Terraform workspaces are not clones of a local directory tied to one shared backend and common variables; each workspace has its own configuration, its own variable values, and its own state. The premise of a single shared backend and common variable set is false. Reference: <https://developer.hashicorp.com/terraform/cli/workspaces>
- **C.** Correct. CLI workspaces are alternate state instances of a single shared configuration, while HCP Terraform workspaces each have their own Terraform configuration, set of variable values, state data, and run history, functioning like completely separate working directories. That is why two HCP workspaces can hold different configurations. References: <https://developer.hashicorp.com/terraform/cloud-docs/workspaces> and <https://developer.hashicorp.com/terraform/cli/workspaces>
- **D.** Incorrect. CLI workspaces cannot each hold a different configuration; they all share the one configuration in the directory and differ only in state. The distinction is more than remote versus local state. Reference: <https://developer.hashicorp.com/terraform/language/state/workspaces>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BTA-004%20fc6e42a3%5D%20An%20engineer%20accustomed%20to%20CLI%20workspaces%2C%20where%20every%20worksp&exam=TA-004&question=fc6e42a3>)

</details>

## <a id="q-1055c340"></a>Question 7 · ID 1055c340

*Domain: Core Terraform workflow*

In an unattended nightly deployment job an engineer runs `terraform apply -auto-approve` directly against the configuration, with no saved plan file passed on the command line. Which statement best describes what the `-auto-approve` option does during this particular run?

- **A.** It tells Terraform to apply without first refreshing state or building the resource dependency graph, trading correctness for speed.
- **B.** It saves the generated plan to a file and then applies that file.
- **C.** It suppresses prompts for input variable values, silently substituting each missing variable's default.
- **D.** It skips the interactive approval step, so Terraform generates the plan and then applies it immediately without waiting for the operator to type yes.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Incorrect. `-auto-approve` affects only the approval prompt; it does not disable the automatic state refresh or the dependency-graph construction that `apply` still performs. Reference: <https://developer.hashicorp.com/terraform/cli/commands/apply>
- **B.** Incorrect. `-auto-approve` does not save the plan to a file; that is what `terraform plan -out` does. `-auto-approve` only skips the approval prompt on a plan applied directly from configuration. Reference: <https://developer.hashicorp.com/terraform/cli/commands/plan>
- **C.** Incorrect. Suppressing variable prompts is the role of `-input=false`, not `-auto-approve`, and Terraform does not silently fill missing variables with defaults. `-auto-approve` targets the plan approval only. Reference: <https://developer.hashicorp.com/terraform/cli/run>
- **D.** Correct. `-auto-approve` 'Skips interactive approval of the plan before applying,' so in automatic plan mode Terraform creates the plan and applies it without stopping for the yes confirmation. Reference: <https://developer.hashicorp.com/terraform/cli/commands/apply>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BTA-004%201055c340%5D%20In%20an%20unattended%20nightly%20deployment%20job%20an%20engineer%20runs%20%60te&exam=TA-004&question=1055c340>)

</details>

## <a id="q-9dab22fc"></a>Question 8 · ID 9dab22fc

*Domain: Terraform fundamentals*

A team needs Terraform to manage a niche SaaS platform that HashiCorp does not maintain an official provider for. A colleague argues this is impossible, claiming that only HashiCorp can add support for a platform and that support must be compiled into the Terraform CLI itself. Which statement best corrects this reasoning?

- **A.** The team must wait for a future Terraform CLI version that ships native, built-in support for the SaaS platform, because brand-new platform support is only ever delivered bundled inside a Terraform CLI release.
- **B.** Terraform Core includes its own generic infrastructure logic that can call any platform's REST API directly, so the team can manage the new SaaS platform without ever installing, downloading, or writing a provider for it.
- **C.** Terraform can only manage a platform when HashiCorp itself has written an official provider for it and bundled that provider directly into the Terraform CLI release, so an unsupported SaaS platform simply cannot be managed by Terraform at all.
- **D.** Because Terraform Core contains no platform-specific logic, support for any API-backed platform is added by a provider, and providers can be published to the Terraform Registry by HashiCorp, partners, or the community, so a community or partner provider can manage the SaaS platform.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Incorrect. Platform support is delivered by providers, which are distributed on the Registry and released independently of the Terraform CLI, so the team can add a provider now rather than waiting for any CLI release. Reference: <https://developer.hashicorp.com/terraform/plugin/how-terraform-works>
- **B.** Incorrect. Terraform Core carries no infrastructure-specific logic; without a provider it cannot manage any kind of infrastructure, because every resource type is implemented by a provider rather than by Core calling APIs itself. Reference: <https://developer.hashicorp.com/terraform/language/providers>
- **C.** Incorrect. Providers are not bundled into the CLI, and HashiCorp is not the only publisher: the Registry offers official, partner, and community providers, and terraform init downloads the required provider separately from the CLI. Reference: <https://developer.hashicorp.com/terraform/registry/providers>
- **D.** Correct. Terraform Core contains no infrastructure-specific logic and relies on plugins called providers to interact with each platform's API. The Registry hosts providers that are developed and published by HashiCorp, by platform maintainers, and by users and volunteers, so a partner or community provider can manage a platform HashiCorp does not itself maintain. Reference: <https://developer.hashicorp.com/terraform/language/providers>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BTA-004%209dab22fc%5D%20A%20team%20needs%20Terraform%20to%20manage%20a%20niche%20SaaS%20platform%20that%20&exam=TA-004&question=9dab22fc>)

</details>

## <a id="q-d38d6d97"></a>Question 9 · ID d38d6d97

*Domain: Terraform state management*

An engineer already ran `terraform state rm aws_instance.legacy` yesterday to hand the server off to another team, leaving the real instance running. Today she runs `terraform plan` with the resource block still present in the configuration. What change does the plan propose for that address?

- **A.** Because Terraform has forgotten the existing instance, the plan proposes to create a brand-new object for that resource address, even though the original server is still running unmanaged in the account and could collide with it.
- **B.** The plan proposes to destroy the running instance first and then recreate it, performing a full replacement so the address is cleanly re-bound to a freshly built object at the same location.
- **C.** The plan reports no changes, because Terraform still recognizes the running instance through the provider API and re-associates it automatically with the matching resource block in configuration.
- **D.** The plan errors out and refuses to continue until you either re-import the instance or delete the resource block, because a configuration block with no state entry is treated as invalid.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Correct. After `state rm`, the object is no longer tracked, so the resource block in configuration has nothing bound to it; the next plan therefore includes an action to create a new object for each forgotten instance. The old server keeps running and can conflict with the new one. References: <https://developer.hashicorp.com/terraform/cli/commands/state/rm> and <https://developer.hashicorp.com/terraform/language/state/refactor>
- **B.** Incorrect. There is nothing left in state to destroy for that address, so no replacement occurs; the plan only proposes creating a new object and leaves the original running instance untouched. Reference: <https://developer.hashicorp.com/terraform/cli/commands/state/rm>
- **C.** Incorrect. `state rm` leaves the object untracked and Terraform does not re-associate it by matching the provider API; a forgotten instance is recreated, not silently rebound. Reference: <https://developer.hashicorp.com/terraform/cli/commands/state/rm>
- **D.** Incorrect. A resource block without a state entry is valid and simply plans a create; if you instead wanted to stop managing it permanently, the reviewable way is a `removed` block, not an error. Reference: <https://developer.hashicorp.com/terraform/language/state/remove>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BTA-004%20d38d6d97%5D%20An%20engineer%20already%20ran%20%60terraform%20state%20rm%20aws_instance.leg&exam=TA-004&question=d38d6d97>)

</details>

## <a id="q-98815400"></a>Question 10 · ID 98815400

*Domain: Infrastructure as Code (IaC) with Terraform*

An engineer describes a workflow in which existing, already-running servers are modified in place after deployment to apply each update. This 'upgrade in place' behavior is the defining characteristic of which infrastructure model?

- **A.** Declarative infrastructure
- **B.** Immutable infrastructure
- **C.** Idempotent infrastructure
- **D.** Mutable infrastructure

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Incorrect. Declarative refers to describing the desired end state in configuration and letting Terraform decide the operations; it does not describe whether servers are patched in place or replaced. Reference: <https://developer.hashicorp.com/terraform/intro>
- **B.** Incorrect. Immutable infrastructure is never modified after deployment; once a server exists it is replaced rather than upgraded in place, which is the opposite of the behavior described. Reference: <https://developer.hashicorp.com/well-architected-framework/define-and-automate-processes/define/immutable-infrastructure>
- **C.** Incorrect. Idempotence means repeating an operation yields the same result; it is a property of operations, not the term for modifying running servers in place, which is the mutable model. Reference: <https://www.hashicorp.com/en/resources/what-is-mutable-vs-immutable-infrastructure>
- **D.** Correct. Mutable infrastructure involves upgrading existing servers in place, typically using configuration-management tools such as Chef, Puppet, or Ansible. Modifying a running server rather than replacing it is precisely what defines the mutable model. Reference: <https://www.hashicorp.com/en/resources/what-is-mutable-vs-immutable-infrastructure>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BTA-004%2098815400%5D%20An%20engineer%20describes%20a%20workflow%20in%20which%20existing%2C%20already-&exam=TA-004&question=98815400>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by HashiCorp. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← HashiCorp exams](../README.md) · [All exams](../../README.md)
