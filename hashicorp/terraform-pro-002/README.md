[← HashiCorp exams](../README.md) · [All exams](../../README.md)

# HashiCorp TERRAFORM-PRO-002: Terraform Infrastructure Engineer Professional — Free Practice Questions

10 sample questions from our full practice exam, with answers and explanations. [20 more free questions and the full practice exam](<https://nex-arc-learning.com/hashicorp/terraform-pro-002>)

## <a id="q-a1ccad72"></a>Question 1

*Domain: Scalable Terraform Configuration Design*

A root module has the output key\_fingerprint with value = sha256(var.license\_key). The variable is marked as sensitive, and terraform plan reports "Error: Output refers to sensitive values". A security review has approved the hash, but not the key, for display in clear text, so that teams can compare environments directly in the normal output of terraform apply. Which change resolves the error and fits this decision?

- **A.** Add sensitive = true to the output block and keep value = sha256(var.license\_key) without a change.
- **B.** Set value = nonsensitive(sha256(var.license\_key)) in the output and keep the variable sensitive.
- **C.** Assign sha256(var.license\_key) to a local value and refer to this local value in the output.
- **D.** Set value = base64encode(var.license\_key) in the output and keep the variable sensitive.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** The error disappears, but the normal output of terraform apply then redacts the hash. Teams would need a separate terraform output call to read the approved value. Reference: <https://developer.hashicorp.com/terraform/language/v1.15.x/block/output>
- **B.** The hash inherits the marking of its input. nonsensitive() around the finished hash states that this derived value is safe to show, while the key stays sensitive. Reference: <https://developer.hashicorp.com/terraform/language/v1.15.x/functions/nonsensitive>
- **C.** A local value that is derived from a sensitive variable is sensitive as well. The output would still refer to a sensitive value, and the plan would report the same error. Reference: <https://developer.hashicorp.com/terraform/language/v1.15.x/functions/nonsensitive>
- **D.** The encoded result inherits the marking of its input, so the same error remains. Base64 can also be decoded again, so it is no substitute for the approved hash. Reference: <https://developer.hashicorp.com/terraform/language/v1.15.x/expressions/function-calls>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BTERRAFORM-PRO-002%20a1ccad72%5D%20A%20root%20module%20has%20the%20output%20key_fingerprint%20with%20value%20%3D%20sh&exam=TERRAFORM-PRO-002&question=a1ccad72>)

</details>

## <a id="q-3f214717"></a>Question 2

*Domain: Scalable Terraform Configuration Design*

A resource uses for\_each = var.apps, and each map value has a string prefix and a list of objects named settings. Each settings object has the attribute name. The resource contains a dynamic block with the label setting, for\_each = each.value.settings and no iterator argument. The name in its content block must join the prefix of the app with the name of the current setting. Which argument is correct?

- **A.** name = "<span>$</span>{each.value.prefix}-<span>$</span>{setting.value.name}"
- **B.** name = "<span>$</span>{setting.value.prefix}-<span>$</span>{each.value.name}"
- **C.** name = "<span>$</span>{each.value.prefix}-<span>$</span>{each.value.name}"
- **D.** name = "<span>$</span>{setting.value.prefix}-<span>$</span>{setting.value.name}"

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** The iterator of a dynamic block has the name of its label, so setting.value is the current setting. each.value is still the current element of the resource, which holds the prefix. Reference: <https://developer.hashicorp.com/terraform/language/v1.15.x/expressions/dynamic-blocks>
- **B.** This reads the prefix from the current setting and the name from the app. The argument needs them the other way around: the prefix of the app and the name of the setting. Reference: <https://developer.hashicorp.com/terraform/language/v1.15.x/expressions/dynamic-blocks>
- **C.** Inside the dynamic block, each still refers to the element of the resource. It holds the prefix, but the name belongs to the current setting. Reference: <https://developer.hashicorp.com/terraform/language/v1.15.x/expressions/dynamic-blocks>
- **D.** setting.value refers to the current element of the settings list. That object has a name, but the prefix is an attribute of the app. Reference: <https://developer.hashicorp.com/terraform/language/v1.15.x/expressions/dynamic-blocks>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BTERRAFORM-PRO-002%203f214717%5D%20A%20resource%20uses%20for_each%20%3D%20var.apps%2C%20and%20each%20map%20value%20has%20&exam=TERRAFORM-PRO-002&question=3f214717>)

</details>

## <a id="q-a8fa1ab8"></a>Question 3

*Domain: Scalable Terraform Configuration Design*

A configuration management agent is part of a custom machine image that Packer builds. Each server must register its agent with a central server under the identity of its own cloud instance, so registration needs only the address of that central server, which Terraform knows. The CI runner cannot reach the servers, neither directly nor through a bastion host or proxy. When and how should the registration happen?

- **A.** When: during the image build; How: by Packer, with the address passed as a variable of the build
- **B.** When: after server creation; How: with a file provisioner that uploads the address to the agent
- **C.** When: after server creation; How: with a remote-exec provisioner that runs the agent command
- **D.** When: at first boot of the server; How: by the agent, with the address passed as instance data

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** A registration during the build belongs to the temporary build system. Each final server has to register under its own identity, so the step must be delayed until it boots. Reference: <https://developer.hashicorp.com/terraform/language/v1.15.x/post-apply-operations>
- **B.** The file provisioner copies files over a connection to the new server, directly or through a bastion host or proxy. The CI runner has no such path, so the upload cannot take place. Reference: <https://developer.hashicorp.com/terraform/language/v1.15.x/provisioners>
- **C.** remote-exec needs a working connection from the machine that runs Terraform to the server, directly or through a bastion host or proxy. The CI runner has no such path, so the command cannot be sent. Reference: <https://developer.hashicorp.com/terraform/language/v1.15.x/provisioners>
- **D.** Registration has to wait until the final system boots from the custom image. Terraform can pass the address to the resource as instance data, so the agent registers itself at boot and the server accepts no commands from Terraform. Reference: <https://developer.hashicorp.com/terraform/language/v1.15.x/post-apply-operations>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BTERRAFORM-PRO-002%20a8fa1ab8%5D%20A%20configuration%20management%20agent%20is%20part%20of%20a%20custom%20machine&exam=TERRAFORM-PRO-002&question=a8fa1ab8>)

</details>

## <a id="q-89fac297"></a>Question 4

*Domain: Terraform State and Backend Operations*

The project payments in HCP Terraform holds nine workspaces, and teams add more every month. All of them, including workspaces created later, must read outputs of the workspace shared-services in the same project through terraform\_remote\_state in remote runs. Workspaces in other projects must have no access, and new workspaces should need no change to the setting. Which remote state sharing setting should shared-services use?

- **A.** Share with specific workspaces, with the nine current names on the list
- **B.** Share with all workspaces in this project, which also covers later additions
- **C.** Share with all workspaces in this organization, which also covers later ones
- **D.** Share with specific workspaces, with an empty list that excludes no workspace

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** The list would cover the present workspaces only. Each workspace created later would have to be added, and the scenario rules out such a change. Reference: <https://developer.hashicorp.com/terraform/cloud-docs/workspaces/state>
- **B.** The project option lets the other workspaces of the same project read the state during runs. Workspaces added to payments later are included without an edit, and other projects stay excluded. Reference: <https://developer.hashicorp.com/terraform/cloud-docs/workspaces/state>
- **C.** The organization option would cover later workspaces, but it would also open the state to workspaces in other projects, which must have no access. Reference: <https://developer.hashicorp.com/terraform/cloud-docs/workspaces/state>
- **D.** An empty list is the default for new workspaces and means that other workspaces cannot access the state. The nine workspaces could not read the outputs. Reference: <https://developer.hashicorp.com/terraform/cloud-docs/workspaces/settings>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BTERRAFORM-PRO-002%2089fac297%5D%20The%20project%20payments%20in%20HCP%20Terraform%20holds%20nine%20workspaces%2C&exam=TERRAFORM-PRO-002&question=89fac297>)

</details>

## <a id="q-0cd1c183"></a>Question 5

*Domain: Terraform State and Backend Operations*

A pull request contains one configuration change: a new module block for a registry module with an exact version. In an initialized directory on the base commit, terraform init leaves .terraform.lock.hcl unchanged. After a switch to the pull request in the same directory, a normal init keeps all other modules, but the file gains a provider block for hashicorp/tls, and the other blocks stay the same. What should the reviewer conclude from the additional block?

- **A.** The new module brought in this provider, so the provider has to be part of this review.
- **B.** The block shows an upgrade of the existing providers, so their constraints need a limit.
- **C.** The block records the release of the new module, so later runs install the same one.
- **D.** The block is a leftover of an older configuration, so delete it before the merge.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** When an added external module has a provider dependency of its own, terraform init selects a version of that provider and records it as a new provider block. The base commit needs no such block and the other modules are unchanged, so the new module or a module that it calls brought in this dependency. Reference: <https://developer.hashicorp.com/terraform/language/v1.15.x/files/dependency-lock>
- **B.** An upgrade of an existing provider changes the version inside its own provider block. Here the existing blocks are unchanged, and the diff only adds a block for another provider. Reference: <https://developer.hashicorp.com/terraform/language/v1.15.x/files/dependency-lock>
- **C.** The dependency lock file tracks only providers and stores no module selections. The new module stays on one release because the pull request sets an exact version, not because of this block. Reference: <https://developer.hashicorp.com/terraform/language/v1.15.x/files/dependency-lock>
- **D.** The base commit gives no change in the lock file, so the older configuration does not need this provider. It came with the new module, and without the block the next init would have to select a version of it again. Reference: <https://developer.hashicorp.com/terraform/language/v1.15.x/files/dependency-lock>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BTERRAFORM-PRO-002%200cd1c183%5D%20A%20pull%20request%20contains%20one%20configuration%20change%3A%20a%20new%20modu&exam=TERRAFORM-PRO-002&question=0cd1c183>)

</details>

## <a id="q-57d02608"></a>Question 6

*Domain: Infrastructure Lifecycle and Operations*

In a shared test environment, terraform destroy fails with Error: Instance cannot be destroyed, because the database sets prevent\_destroy = true. As a one-time exception, the three application servers have to be destroyed now. The servers and the database do not refer to each other. The database has to remain managed in this state, and its protection must stay in the configuration at all times. What should the engineer do?

- **A.** Run terraform destroy with the -auto-approve option for the environment.
- **B.** Run terraform state rm for the database and then run terraform destroy.
- **C.** Set prevent\_destroy = false for the database and run terraform destroy again.
- **D.** Run terraform destroy with a -target option for each application server.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** The option only skips the approval. The plan would still include the protected database, so it is rejected with the same error. Reference: <https://developer.hashicorp.com/terraform/cli/v1.15.x/commands/apply>
- **B.** The database would no longer be part of the state. The requirement is that it remains managed there. Reference: <https://developer.hashicorp.com/terraform/cli/v1.15.x/commands/state/rm>
- **C.** The plan would then be accepted, but it would destroy the database too. The protection has to stay in the configuration at all times. Reference: <https://developer.hashicorp.com/terraform/language/v1.15.x/meta-arguments/lifecycle>
- **D.** The error message suggests reducing the scope of the plan with -target. The plan then covers the servers and not the database, whose rule stays in place. Reference: <https://developer.hashicorp.com/terraform/tutorials/state/resource-lifecycle>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BTERRAFORM-PRO-002%2057d02608%5D%20In%20a%20shared%20test%20environment%2C%20terraform%20destroy%20fails%20with%20E&exam=TERRAFORM-PRO-002&question=57d02608>)

</details>

## <a id="q-597357ba"></a>Question 7

*Domain: Infrastructure Lifecycle and Operations*

All modules of an organization are in one repository, and single-repository publishing is enabled in HCP Terraform. The private registry publishes them with the tag-based type, and each module already has the right source directory. After a tag such as v1.4.0, every module gets a new version, even if only one has changed. The team wants to keep releasing by tag and to version each module separately. What should it do?

- **A.** Set a different version constraint in each calling module block and keep tags such as v1.4.1.
- **B.** Switch each module to the branch-based type and create tags such as v1.4.1.
- **C.** Set a different module tag prefix for each module and create tags such as app-v1.4.1.
- **D.** Set a different required\_version in each module and create tags such as v1.4.1.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** A version constraint selects among the versions that the registry already offers. Each tag without a prefix would still publish a new version of every module. Reference: <https://developer.hashicorp.com/terraform/language/v1.15.x/modules/configuration>
- **B.** With the branch-based type, a new version is published by selecting a commit and assigning a version. The team wants to keep releasing by tag. Reference: <https://developer.hashicorp.com/terraform/cloud-docs/registry/publish-modules>
- **C.** The prefix filters the Git tags of the repository. A tag with the prefix of one module publishes a new version of that module only. Reference: <https://developer.hashicorp.com/terraform/cloud-docs/registry/publish-modules>
- **D.** The setting required\_version states which Terraform CLI versions may run the module. It has no influence on the versions in the registry. Reference: <https://developer.hashicorp.com/terraform/language/v1.15.x/block/terraform>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BTERRAFORM-PRO-002%20597357ba%5D%20All%20modules%20of%20an%20organization%20are%20in%20one%20repository%2C%20and%20si&exam=TERRAFORM-PRO-002&question=597357ba>)

</details>

## <a id="q-400aa038"></a>Question 8

*Domain: Terraform Security and Governance*

A team moves an HCP Terraform workspace with remote execution from static AWS keys to dynamic credentials. It deleted the keys, and the OIDC provider, role and trust policy in AWS follow the documentation. The workspace has TFC\_AWS\_RUN\_ROLE\_ARN with the correct role, but no other TFC\_AWS variable, not even from a variable set. The only aws provider block sets just region. The next plan finds no AWS credentials. What is the cause?

- **A.** TFC\_AWS\_WORKLOAD\_IDENTITY\_AUDIENCE is missing, so the token carries no audience for AWS.
- **B.** The shared\_config\_files argument is missing, so the provider cannot find the role.
- **C.** TFC\_AWS\_PLAN\_ROLE\_ARN is missing, so HCP Terraform has no role to assume in a plan.
- **D.** TFC\_AWS\_PROVIDER\_AUTH is missing, so HCP Terraform does not try to authenticate to AWS.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** This variable is optional too. The audience defaults to aws.workload.identity, the value that the documented AWS setup expects. Reference: <https://developer.hashicorp.com/terraform/cloud-docs/dynamic-provider-credentials/aws-configuration>
- **B.** The documentation uses this argument for additional provider configurations with aliases or tagged variables. This workspace has one provider block and the default variables, so region is enough there. Reference: <https://developer.hashicorp.com/terraform/cloud-docs/dynamic-provider-credentials/aws-configuration>
- **C.** This variable is optional. A plan falls back to TFC\_AWS\_RUN\_ROLE\_ARN, which the workspace sets to the correct role. Reference: <https://developer.hashicorp.com/terraform/cloud-docs/dynamic-provider-credentials/aws-configuration>
- **D.** TFC\_AWS\_PROVIDER\_AUTH must be present and set to true. Without it HCP Terraform makes no attempt to authenticate to AWS, even though the role variable is correct. Reference: <https://developer.hashicorp.com/terraform/cloud-docs/dynamic-provider-credentials/aws-configuration>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BTERRAFORM-PRO-002%20400aa038%5D%20A%20team%20moves%20an%20HCP%20Terraform%20workspace%20with%20remote%20executio&exam=TERRAFORM-PRO-002&question=400aa038>)

</details>

## <a id="q-7b0c8b7d"></a>Question 9

*Domain: HCP Terraform / Enterprise Operations*

A security team accepts a new virtual machine only if the plan already shows its AMI ID. A Sentinel policy filter selects the managed aws\_instance entries in resource\_changes of tfplan/v2 with the actions \["create"\]. The ami argument always receives an AMI ID and no parameter reference. An ID from a workspace variable is fine, but the ID of an AMI built in the same apply must be rejected. Which condition has to hold for each selected entry rc?

- **A.** rc.change.after.ami else "" is not null and rc.change.actions is \["create"\]
- **B.** rc.change.after.ami else null is not null and rc.change.after\_unknown.ami else false is false
- **C.** rc.change.before.ami else null is not null and rc.change.after\_unknown.ami else false is false
- **D.** rc.change.after.ami else null is null and rc.change.after\_unknown.ami else false is true

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** If the AMI ID is unknown, the else operator supplies an empty string, which is not null. The condition then accepts the AMI that is still being built, and that must be rejected. Reference: <https://developer.hashicorp.com/sentinel/docs/language/undefined>
- **B.** The first part demands a known AMI ID in change.after, and the second part demands that ami has no unknown marker in change.after\_unknown. An ID from a variable passes, and an ID that is only known after the apply does not. Reference: <https://developer.hashicorp.com/terraform/cloud-docs/policy-enforcement/import-reference/tfplan-v2>
- **C.** For a create action, change.before is generally null, so it does not hold the planned AMI ID. The planned value has to be read from change.after. Reference: <https://developer.hashicorp.com/terraform/cloud-docs/policy-enforcement/import-reference/tfplan-v2>
- **D.** This condition is the reverse of the requirement: it demands that the AMI ID is missing in change.after and is marked as unknown. Reference: <https://developer.hashicorp.com/terraform/cloud-docs/policy-enforcement/import-reference/tfplan-v2>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BTERRAFORM-PRO-002%207b0c8b7d%5D%20A%20security%20team%20accepts%20a%20new%20virtual%20machine%20only%20if%20the%20pl&exam=TERRAFORM-PRO-002&question=7b0c8b7d>)

</details>

## <a id="q-02f653f8"></a>Question 10

*Domain: Advanced Module Usage and Registry Practices*

In a test file, the provider "aws" block takes access\_key and secret\_key from outputs of the run vault\_setup. The first run, app, applies the main configuration with this provider. The second run, vault\_setup, executes a helper module that uses only the vault provider. terraform test, with its default sequential order, ends with an error before app runs. The keys must still come from Vault. What fixes the test?

- **A.** Set the same state\_key in the two runs vault\_setup and app.
- **B.** Remove the two keys from the provider "aws" block of the file.
- **C.** Set command = plan in the run app of the main configuration.
- **D.** Place the run vault\_setup before the run app in the test file.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** A common state\_key makes both runs work on one state. The run app would still need a provider whose keys come from a run that has not been executed. Reference: <https://developer.hashicorp.com/terraform/language/v1.15.x/tests>
- **B.** Without them the provider would use its default settings, for example environment variables. The keys would then no longer come from Vault. Reference: <https://developer.hashicorp.com/terraform/language/v1.15.x/tests>
- **C.** A plan of the main configuration needs the aws provider as well. Its keys would still depend on outputs of the later run vault\_setup. Reference: <https://developer.hashicorp.com/terraform/language/v1.15.x/tests>
- **D.** A provider block may read outputs of a run, but that run must have been executed before another run needs the provider. The helper module does not use aws, so vault\_setup can run first and supply the keys. Reference: <https://developer.hashicorp.com/terraform/language/v1.15.x/tests>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BTERRAFORM-PRO-002%2002f653f8%5D%20In%20a%20test%20file%2C%20the%20provider%20%22aws%22%20block%20takes%20access_key%20an&exam=TERRAFORM-PRO-002&question=02f653f8>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by HashiCorp. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← HashiCorp exams](../README.md) · [All exams](../../README.md)
