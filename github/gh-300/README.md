[← GitHub exams](../README.md) · [All exams](../../README.md)

# GitHub GH-300: GitHub Copilot — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [10 more free questions and the full practice exam](<https://nex-arc-learning.com/github/gh-300>)

## <a id="q-f092ba28"></a>Question 1 · ID f092ba28

*Domain: Use GitHub Copilot features*

A developer's Copilot Business seat is assigned by their employer's organization, and they want to start using GitHub Copilot CLI with that seat. What must be true?

- **A.** Nothing more, since a Business seat always includes the CLI whatever the policy.
- **B.** The developer must also buy a personal Copilot Pro plan to unlock the CLI.
- **C.** The organization must upgrade to Copilot Enterprise, since Business seats cannot use the CLI.
- **D.** The organization must allow Copilot CLI, because its policy governs that access.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Organization owners control the availability of Copilot features for members through Copilot policies. Reference: <https://docs.github.com/en/copilot/how-tos/administer-copilot/manage-for-organization/manage-policies>
- **B.** All Copilot plans include Copilot CLI, including Copilot Business. Reference: <https://docs.github.com/en/copilot/get-started/plans>
- **C.** Copilot Business includes Copilot CLI; every plan does. Reference: <https://docs.github.com/en/copilot/get-started/plans>
- **D.** With Copilot access via an organization or enterprise, you cannot use Copilot CLI if the organization owner or enterprise administrator has disabled it. Reference: <https://docs.github.com/en/copilot/how-tos/copilot-cli/set-up-copilot-cli/install-copilot-cli>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BGH-300%20f092ba28%5D%20A%20developer's%20Copilot%20Business%20seat%20is%20assigned%20by%20their%20emp&exam=GH-300&question=f092ba28>)

</details>

## <a id="q-097de423"></a>Question 2 · ID 097de423

*Domain: Apply prompt engineering and context crafting*

A developer describes VS Code's automatic context compaction as lossless compression that keeps every earlier instruction in a long Copilot agent conversation exactly as written. Which response is accurate?

- **A.** It is accurate, because the compacted turns are restored in full again on the very next request
- **B.** It is accurate, because compaction only strips duplicate whitespace and blank lines from earlier turns
- **C.** It is lossy: older content is replaced by a summary, so some earlier details may be summarized or omitted entirely
- **D.** It is inaccurate, because compaction permanently deletes the entire conversation history of a session

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Compacted history is replaced by a summary; the original turns are not restored into later requests. Reference: <https://code.visualstudio.com/docs/agents/concepts/language-models>
- **B.** Compaction summarizes older conversation content, which can drop details, not merely whitespace. Reference: <https://code.visualstudio.com/docs/agents/concepts/context>
- **C.** Compaction makes room for new information by summarizing older parts of the conversation, and VS Code warns that details from earlier messages might be summarized or omitted, so important details can be compressed or lost. References: <https://code.visualstudio.com/docs/agents/concepts/context> and <https://code.visualstudio.com/docs/agents/concepts/language-models>
- **D.** Compaction keeps the session going with a summary of older content rather than deleting all history. Reference: <https://code.visualstudio.com/docs/agents/run/sessions/manage-sessions>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BGH-300%20097de423%5D%20A%20developer%20describes%20VS%20Code's%20automatic%20context%20compaction&exam=GH-300&question=097de423>)

</details>

## <a id="q-58757428"></a>Question 3 · ID 58757428

*Domain: Use GitHub Copilot features*

An enterprise enabled a Copilot policy for selected organizations only, and the design team's organization was not selected. Its owner wants the feature for the team anyway. Which statement BEST describes the situation?

- **A.** The owner can move each designer to a personal Copilot Pro plan that the enterprise's policy cannot reach
- **B.** The owner can enable it locally, since only enable-everywhere is fixed
- **C.** The owner can use preview features to reach that same capability for the team
- **D.** The organization cannot override that enterprise selection, so the enterprise must add it

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Assigning an organization seat cancels a personal plan, and organization members stay governed by the organization's policies. Reference: <https://docs.github.com/en/copilot/reference/copilot-billing/seat-assignment>
- **B.** GitHub lists enabling everywhere, disabling everywhere and enabling for selected organizations only as selections an organization cannot override. Reference: <https://docs.github.com/en/copilot/how-tos/administer-copilot/manage-for-organization/manage-policies>
- **C.** The preview opt-in exposes features that are not yet generally available; it does not bypass an enterprise policy selection. Reference: <https://docs.github.com/en/copilot/how-tos/administer-copilot/manage-for-organization/manage-policies>
- **D.** Enabling a policy for selected organizations only is one of the enterprise selections that an organization cannot override. The enterprise owner decides which organizations receive the setting. References: <https://docs.github.com/en/copilot/how-tos/administer-copilot/manage-for-organization/manage-policies> and <https://docs.github.com/en/copilot/concepts/enterprise/policies>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BGH-300%2058757428%5D%20An%20enterprise%20enabled%20a%20Copilot%20policy%20for%20selected%20organiza&exam=GH-300&question=58757428>)

</details>

## <a id="q-f74697db"></a>Question 4 · ID f74697db

*Domain: Improve developer productivity with GitHub Copilot*

Asked to 'create an endpoint for orders', Copilot Chat returns an Express handler, although the service uses FastAPI and must return 422 on invalid input. Which revision to the request would MOST improve the generated code?

- **A.** Ask Copilot to regenerate the same request until a FastAPI handler appears by chance
- **B.** State the goal, then name FastAPI, the request schema, the 422 error rule and the expected response
- **C.** Leave the framework unstated so Copilot has more freedom to pick a better fit
- **D.** Accept the Express handler and wrap it in a translation layer for FastAPI instead of restating the rules

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Rerunning an unchanged prompt relies on luck; GitHub advises iterating on the prompt itself when results miss. Reference: <https://docs.github.com/en/copilot/concepts/prompting/prompt-engineering>
- **B.** GitHub advises giving a broad description of the goal and then listing specific requirements, and VS Code guidance says to be specific about inputs, outputs and constraints and to state the frameworks you want to use. References: <https://docs.github.com/en/copilot/concepts/prompting/prompt-engineering> and <https://code.visualstudio.com/docs/agents/best-practices> and <https://docs.github.com/en/copilot/get-started/best-practices>
- **C.** Leaving choices implicit is how the Express handler happened; VS Code guidance says to state the language, frameworks and libraries you want. Reference: <https://code.visualstudio.com/docs/agents/best-practices>
- **D.** Working around a mismatched result adds code instead of fixing the request; GitHub's review guidance asks whether generated code fits the project's architecture and conventions. References: <https://docs.github.com/en/copilot/tutorials/review-ai-generated-code> and <https://code.visualstudio.com/docs/agents/best-practices>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BGH-300%20f74697db%5D%20Asked%20to%20'create%20an%20endpoint%20for%20orders'%2C%20Copilot%20Chat%20retur&exam=GH-300&question=f74697db>)

</details>

## <a id="q-5ec5145d"></a>Question 5 · ID 5ec5145d

*Domain: Configure privacy, content exclusions, and safeguards*

An enterprise assigns some Copilot seats directly to users rather than through an organization. Several organizations in the enterprise have their own exclusion rules. Which rules, set above the repository level, cover a directly assigned user?

- **A.** Rules set at the enterprise level, since those apply to all Copilot users in the enterprise
- **B.** No rules at all, because exclusion covers only seats assigned through an organization
- **C.** The rules of whichever organization first granted repository access, as it becomes the seat's default owner
- **D.** The rules of every organization the user belongs to, combined into one list

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Rules set at the enterprise level apply to all Copilot users in the enterprise, while organization rules only reach users who were assigned a seat by that organization. References: <https://docs.github.com/en/copilot/how-tos/configure-content-exclusion/exclude-content-from-copilot> and <https://docs.github.com/en/copilot/concepts/context/content-exclusion>
- **B.** Enterprise owners can set exclusions that apply to all Copilot users in the enterprise, so directly assigned users are covered by those rules. Reference: <https://docs.github.com/en/copilot/how-tos/configure-content-exclusion/exclude-content-from-copilot>
- **C.** Users who receive access directly from the enterprise are handled as enterprise-assigned users, not reassigned to an organization by repository access. Reference: <https://docs.github.com/en/copilot/concepts/enterprise/policies>
- **D.** Organization owners exclude content for users assigned a Copilot seat through their organization; a user whose seat comes directly from the enterprise was not assigned one by any organization. Reference: <https://docs.github.com/en/copilot/concepts/context/content-exclusion>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BGH-300%205ec5145d%5D%20An%20enterprise%20assigns%20some%20Copilot%20seats%20directly%20to%20users%20r&exam=GH-300&question=5ec5145d>)

</details>

## <a id="q-9fb0d989"></a>Question 6 · ID 9fb0d989

*Domain: Use GitHub Copilot responsibly*

A governance lead asks for one sentence describing what disclosure achieves for the people who interact with an AI feature and why it is treated as a principle. Which sentence is BEST?

- **A.** Disclosure satisfies the privacy principle, since users learn which data the feature collects.
- **B.** Telling users that AI is involved, and what it can and cannot do, lets them calibrate their own trust.
- **C.** Disclosure removes the need for evaluation, because informed users can identify defects themselves.
- **D.** Disclosure shifts responsibility for any incorrect output onto the user who chose to rely on it.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Notice about data collection is part of privacy and security, which is a separate principle from making capabilities and limitations clear. Reference: <https://learn.microsoft.com/en-us/training/modules/responsible-ai-with-github-copilot/3-six-principles-of-responsible-ai>
- **B.** Microsoft states that communicating the presence and role of AI and educating users about purpose, capabilities, limitations, and potential risks empowers users to make informed decisions and fosters trust in the system. References: <https://learn.microsoft.com/en-us/agents/design-guidelines/responsible-ai> and <https://learn.microsoft.com/en-us/training/modules/responsible-ai-with-github-copilot/3-six-principles-of-responsible-ai>
- **C.** Evaluation of performance and risk continues regardless of disclosure, and users are not positioned to detect defects that the provider's own testing exists to catch. Reference: <https://docs.github.com/en/copilot/responsible-use/chat>
- **D.** Accountability stays with the people and organizations that design and deploy the system; disclosure informs users rather than transferring responsibility. Reference: <https://learn.microsoft.com/en-us/azure/machine-learning/concept-responsible-ai>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BGH-300%209fb0d989%5D%20A%20governance%20lead%20asks%20for%20one%20sentence%20describing%20what%20disc&exam=GH-300&question=9fb0d989>)

</details>

## <a id="q-860989ea"></a>Question 7 · ID 860989ea

*Domain: Use GitHub Copilot responsibly*

A repository uses custom instructions and a ruleset that requires an issue number at the start of every commit message, and a developer generates messages with Copilot in GitHub Desktop. What is TRUE?

- **A.** Copilot uses the instructions and ruleset to shape the message, and the developer still reviews it
- **B.** Copilot ignores repository rulesets, so every message must be typed by hand to satisfy them
- **C.** Custom instructions apply only to Copilot Chat and are not used for generated commit messages
- **D.** The ruleset guarantees that the message is accurate, so no further review of it is needed

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** GitHub Desktop documentation says Copilot uses repository custom instructions and metadata rulesets to shape generated messages, and the guidance is to review before committing. References: <https://docs.github.com/en/desktop/making-changes-in-a-branch/committing-and-reviewing-changes-to-your-project-in-github-desktop> and <https://docs.github.com/en/copilot/responsible-use/chat>
- **B.** Desktop documents that Copilot uses rulesets restricting commit metadata to shape messages. Reference: <https://docs.github.com/en/desktop/making-changes-in-a-branch/committing-and-reviewing-changes-to-your-project-in-github-desktop>
- **C.** Desktop states that repository custom instructions shape generated commit messages. References: <https://docs.github.com/en/desktop/making-changes-in-a-branch/committing-and-reviewing-changes-to-your-project-in-github-desktop> and <https://docs.github.com/en/copilot/responsible-use/inline-suggestions>
- **D.** A ruleset enforces a format; it cannot confirm the message describes the changes correctly. References: <https://docs.github.com/en/desktop/making-changes-in-a-branch/committing-and-reviewing-changes-to-your-project-in-github-desktop> and <https://docs.github.com/en/copilot/responsible-use/chat>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BGH-300%20860989ea%5D%20A%20repository%20uses%20custom%20instructions%20and%20a%20ruleset%20that%20req&exam=GH-300&question=860989ea>)

</details>

## <a id="q-3f39ec6c"></a>Question 8 · ID 3f39ec6c

*Domain: Apply prompt engineering and context crafting*

Two developers type the identical prompt why does this fail into Copilot Chat. One has a test file active with a visible error; the other has a README open. They receive different answers. What BEST explains this?

- **A.** The README developer has a lower plan, which blocks context from being sent to the model
- **B.** Copilot assigns each developer a separate model version at random, which alone accounts for the different answers
- **C.** Identical prompts always produce identical requests, so one of the answers must be cached
- **D.** Implicit context differs, since each request carries its own active file, selection and visible errors

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Plans do not block editor context; the difference comes from each developer's implicit context. Reference: <https://code.visualstudio.com/docs/chat/copilot-chat-context>
- **B.** The requests differ because their implicit editor context differs, not because of random model assignment. Reference: <https://code.visualstudio.com/docs/agents/concepts/context>
- **C.** Requests include editor state, so the same wording does not produce the same request. Reference: <https://code.visualstudio.com/docs/agents/concepts/language-models>
- **D.** Beyond the typed text, VS Code adds implicit context such as the active file, selection and visible errors, so identical wording can produce different requests and answers. References: <https://code.visualstudio.com/docs/agents/concepts/context> and <https://code.visualstudio.com/docs/chat/copilot-chat-context>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BGH-300%203f39ec6c%5D%20Two%20developers%20type%20the%20identical%20prompt%20why%20does%20this%20fail%20&exam=GH-300&question=3f39ec6c>)

</details>

## <a id="q-0e24bdd4"></a>Question 9 · ID 0e24bdd4

*Domain: Use GitHub Copilot features*

A developer on Copilot Free in VS Code has never changed any Copilot settings and wonders whether suggestions matching public code are blocked for them by default. What does VS Code document?

- **A.** They are always blocked on Copilot Free, and only paid plans can allow matching suggestions
- **B.** They are blocked by default until the developer switches the inline suggestion model
- **C.** They depend on an organization policy, which applies to every Free account in VS Code
- **D.** They are allowed by default on Copilot Free, with code references, and Copilot Settings can change that

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Personal Copilot settings let an account choose Allow or Block for suggestions matching public code. Reference: <https://docs.github.com/en/copilot/how-tos/manage-your-account/manage-policies>
- **B.** The public code setting applies irrespective of the chosen model. Reference: <https://docs.github.com/en/copilot/concepts/completions/code-suggestions>
- **C.** Organization policy governs seats assigned through an organization; personal accounts set it in their own settings. Reference: <https://docs.github.com/en/copilot/how-tos/manage-your-account/manage-policies>
- **D.** VS Code notes that for the free version, code suggestions matching public code, including code references, are allowed by default and can be adjusted in Copilot Settings. Reference: <https://code.visualstudio.com/docs/copilot/setup>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BGH-300%200e24bdd4%5D%20A%20developer%20on%20Copilot%20Free%20in%20VS%20Code%20has%20never%20changed%20any&exam=GH-300&question=0e24bdd4>)

</details>

## <a id="q-e209f020"></a>Question 10 · ID e209f020

*Domain: Understand GitHub Copilot data and architecture*

A lead wants Copilot's help deciding how a caching change should span three services, and a developer proposes relying on inline suggestions in each file. Which approach BEST fits the documented limitations?

- **A.** Rely on inline suggestions, but only after merging all three services into one large source file
- **B.** Rely on inline suggestions, because each completion already considers every service's overall design
- **C.** Rely on a pull request summary afterwards, which reports whether design choices were consistent across services
- **D.** Plan the cross-service change in chat or with the Plan agent first, because inline context is local

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Collapsing services into one file distorts the design; the documented remedy is planning and project-level context, not a merged file. Reference: <https://code.visualstudio.com/docs/agents/best-practices>
- **B.** Inline suggestions can only suggest code based on the context of the code being written, so they do not see every service's design. Reference: <https://docs.github.com/en/copilot/responsible-use/inline-suggestions>
- **C.** A pull request summary is a prose overview and bulleted list of changes; it does not assess design consistency. Reference: <https://docs.github.com/en/copilot/responsible-use/chat>
- **D.** Inline suggestions are generated from scoped coding context and may not identify larger design or architectural issues, while VS Code recommends starting cross-cutting changes with the Plan agent to create a structured plan. References: <https://docs.github.com/en/copilot/responsible-use/inline-suggestions> and <https://code.visualstudio.com/docs/agents/best-practices>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BGH-300%20e209f020%5D%20A%20lead%20wants%20Copilot's%20help%20deciding%20how%20a%20caching%20change%20sh&exam=GH-300&question=e209f020>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by GitHub. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← GitHub exams](../README.md) · [All exams](../../README.md)
