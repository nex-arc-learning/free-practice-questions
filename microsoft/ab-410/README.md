[← Microsoft exams](../README.md) · [All exams](../../README.md)

# Microsoft AB-410: Intelligent Apps Builder Associate — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [20 more free questions and the full practice exam](<https://nex-arc-learning.com/microsoft/ab-410>)

## <a id="q-4c999d61"></a>Question 1 · ID 4c999d61

*Domain: Create a foundation for intelligent applications*

Before accepting a plan's technology proposal, you hover over the information icon on each proposed technology. The info cards show that every user role is supported by at least one technology and that each technology uses the planned tables. No changes are needed. What should you do next?

- **A.** Select Looks good to accept the proposal
- **B.** Export the plan to PDF to accept it
- **C.** Select Add technology to confirm them
- **D.** Select Show details on each tile

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** This answer is correct. After you review the proposed technologies and the roles and tables in their info cards, select Looks good to accept the proposed technologies. Reference: <https://learn.microsoft.com/en-us/power-apps/maker/plan-designer/create-plan>
- **B.** This answer is incorrect. Export as a PDF shares the plan's document content with stakeholders. It doesn't accept the proposal. Reference: <https://learn.microsoft.com/en-us/power-apps/maker/plan-designer/create-plan>
- **C.** This answer is incorrect. Add technology adds an existing app that isn't related to the proposed scenarios. It doesn't confirm the proposal. Reference: <https://learn.microsoft.com/en-us/power-apps/maker/plan-designer/build-solution>
- **D.** This answer is incorrect. Show details is on the data model, where it opens the data workspace. It doesn't accept the technology proposal. Reference: <https://learn.microsoft.com/en-us/power-apps/maker/plan-designer/create-plan>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAB-410%204c999d61%5D%20Before%20accepting%20a%20plan's%20technology%20proposal%2C%20you%20hover%20ove&exam=AB-410&question=4c999d61>)

</details>

## <a id="q-32f9635f"></a>Question 2 · ID 32f9635f

*Domain: Create intelligent applications*

A form screen has a check box named chkOther labeled Other reason. A text input named txtReason must appear only while chkOther is checked and must be hidden whenever it's cleared, without any behavior formulas. Which formula should you set for txtReason's Visible property?

- **A.** Self.Value
- **B.** chkOther
- **C.** chkOther.Value
- **D.** chkOther.Default

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** This answer is incorrect. Self refers to the control whose property is being set, here txtReason, not the check box. References: <https://learn.microsoft.com/en-us/power-platform/power-fx/reference/operators> and <https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/controls/control-check-box>
- **B.** This answer is incorrect. This references the control itself rather than its Value, the property that holds the check box's state. References: <https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/controls/control-check-box> and <https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/controls/properties-core>
- **C.** This answer is correct. Visible determines whether a control appears or is hidden, and Value is the value of an input control such as a check box. References: <https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/controls/properties-core> and <https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/controls/control-check-box>
- **D.** This answer is incorrect. Default is the initial value of a control before the user changes it, so it doesn't follow later changes. References: <https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/controls/control-check-box> and <https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/controls/properties-core>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAB-410%2032f9635f%5D%20A%20form%20screen%20has%20a%20check%20box%20named%20chkOther%20labeled%20Other%20r&exam=AB-410&question=32f9635f>)

</details>

## <a id="q-98a90857"></a>Question 3 · ID 98a90857

*Domain: Build business application logic and automation*

A company stores service requests in a Microsoft Dataverse table named Requests. Each time a new row is added to Requests, the assigned engineer must receive an email immediately. You need to create a flow that starts from the row event without any user action. Which type of flow should you create?

- **A.** Automated cloud flow
- **B.** Instant cloud flow
- **C.** Desktop flow
- **D.** Business process flow

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** This answer is correct. An automated cloud flow is triggered by an event, such as the arrival of an email or a new record. Adding a row to Requests is a service event, so an automated cloud flow with a Dataverse row trigger starts without any user action. References: <https://learn.microsoft.com/en-us/power-automate/overview-cloud> and <https://learn.microsoft.com/en-us/power-automate/triggers-introduction>
- **B.** This answer is incorrect. An instant cloud flow starts with the selection of a button or control. The engineer email must be sent when the row is added, not when a user manually starts the flow. Reference: <https://learn.microsoft.com/en-us/power-automate/overview-cloud>
- **C.** This answer is incorrect. Desktop flows automate tasks on the web or the desktop. The requirement is an event-driven cloud automation for a Dataverse row, which is the purpose of a cloud flow. Reference: <https://learn.microsoft.com/en-us/power-automate/flow-types>
- **D.** This answer is incorrect. A business process flow guides users through stages of a business process, and instant flows can be added as steps in it. It does not start an automation when a Dataverse row is added. References: <https://learn.microsoft.com/en-us/power-automate/create-instant-flows> and <https://learn.microsoft.com/en-us/power-automate/overview-cloud>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAB-410%2098a90857%5D%20A%20company%20stores%20service%20requests%20in%20a%20Microsoft%20Dataverse%20t&exam=AB-410&question=98a90857>)

</details>

## <a id="q-78a9db86"></a>Question 4 · ID 78a9db86

*Domain: Create intelligent applications*

A canvas app built in phone format is opened by field supervisors in a maximized desktop browser. The whole layout grows to fill the window and looks oversized, and it never shows additional columns or content in the extra space. You must take the first step toward a responsive layout. What should you do?

- **A.** Set every screen's Fill to a lighter color
- **B.** Raise App.MinScreenWidth
- **C.** Turn off Scale to fit
- **D.** Turn on Lock aspect ratio

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** This answer is incorrect. Fill is the background color of a screen; it has no effect on whether the layout scales or responds to the window size. References: <https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/controls/control-screen> and <https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/create-responsive-layout>
- **B.** This answer is incorrect. MinScreenWidth sets the minimum dimensions you design for; it doesn't stop Scale to fit from scaling the whole layout. References: <https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/create-responsive-layout> and <https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/controls/control-screen>
- **C.** This answer is correct. Responsiveness is activated by turning off the app's Scale to fit setting, which is on by default; with it on, the layout scales to fit the screen and can't use the additional pixels. References: <https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/create-responsive-layout> and <https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/set-aspect-ratio-portrait-landscape>
- **D.** This answer is incorrect. With Lock aspect ratio on, the app keeps its designed ratio no matter the device, for example showing dark bars around a phone layout in a browser. References: <https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/set-aspect-ratio-portrait-landscape> and <https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/create-responsive-layout>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAB-410%2078a9db86%5D%20A%20canvas%20app%20built%20in%20phone%20format%20is%20opened%20by%20field%20superv&exam=AB-410&question=78a9db86>)

</details>

## <a id="q-019593c5"></a>Question 5 · ID 019593c5

*Domain: Create intelligent applications*

You try to use Create agent from app in a new Power Platform environment named Sandbox1. The tenant has Publish Copilots with AI features turned on, and block unmanaged customizations is disabled. Sandbox1 was created without a Dataverse data store. You must meet agent builder's prerequisites. What should you do?

- **A.** Enable block unmanaged customizations
- **B.** Turn off Publish Copilots with AI features
- **C.** Add a Dataverse database to it
- **D.** Republish the source canvas app

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** This answer is incorrect. Block unmanaged customizations must be disabled for agent builder, so enabling it adds a blocker instead of removing one. References: <https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/agent-builder> and <https://learn.microsoft.com/en-us/power-platform/alm/block-unmanaged-customizations>
- **B.** This answer is incorrect. That setting must be turned on for agent builder; turning it off removes a prerequisite. Reference: <https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/agent-builder>
- **C.** This answer is correct. Agent builder requires a Dataverse database in the environment, which can be added to an environment that doesn't have one yet. References: <https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/agent-builder> and <https://learn.microsoft.com/en-us/power-platform/admin/create-database>
- **D.** This answer is incorrect. Republishing the canvas app does not add the Dataverse database that agent builder requires in the environment. Reference: <https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/agent-builder>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAB-410%20019593c5%5D%20You%20try%20to%20use%20Create%20agent%20from%20app%20in%20a%20new%20Power%20Platform&exam=AB-410&question=019593c5>)

</details>

## <a id="q-67b11fc0"></a>Question 6 · ID 67b11fc0

*Domain: Build business application logic and automation*

A Dataverse table named Employee has a Salary column that is secured with column-level security. You create a calculated column named Bonus that multiplies Salary by 0.1. Users without access to Salary must not be able to read the bonus amount. What should you do?

- **A.** Remove Salary from the main form
- **B.** Hide Bonus on the Employee main form
- **C.** Secure only the Salary column
- **D.** Secure the calculated column

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** This answer is incorrect. Removing the source column from a form doesn't protect the derived value. Column-level security controls who can view a column's data. References: <https://learn.microsoft.com/en-us/power-platform/admin/field-level-security> and <https://learn.microsoft.com/en-us/power-apps/maker/data-platform/define-calculated-fields>
- **B.** This answer is incorrect. The Hide property applies only to a form and doesn't affect data privileges; users can still read the column in other forms or through the Web API. Reference: <https://learn.microsoft.com/en-us/power-apps/maker/model-driven-apps/add-move-or-delete-fields-on-form>
- **C.** This answer is incorrect. Salary is already secured. The derived Bonus value can still reveal salary data unless the calculated column itself is secured. Reference: <https://learn.microsoft.com/en-us/power-apps/maker/data-platform/define-calculated-fields>
- **D.** This answer is correct. If a calculated column uses secured columns, you should consider securing the calculated column as well so users can't access data for which they don't have permissions. The editor warns you when a calculation uses secured columns. References: <https://learn.microsoft.com/en-us/power-apps/maker/data-platform/define-calculated-fields> and <https://learn.microsoft.com/en-us/power-platform/admin/field-level-security>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAB-410%2067b11fc0%5D%20A%20Dataverse%20table%20named%20Employee%20has%20a%20Salary%20column%20that%20is&exam=AB-410&question=67b11fc0>)

</details>

## <a id="q-a1ea7919"></a>Question 7 · ID a1ea7919

*Domain: Create a foundation for intelligent applications*

For a three-month pilot, a maker wants to enable Creating a new activity on a Dataverse table named Assets so that users can track tasks against assets. If the pilot fails, the maker plans to turn the setting off again. What should you tell the maker?

- **A.** It can be cleared in Properties
- **B.** It can't be disabled once on
- **C.** Removing the activity forms turns it off
- **D.** It turns off on its own

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** This answer is incorrect. The documentation states that once enabled this setting can't be disabled. Reference: <https://learn.microsoft.com/en-us/power-apps/maker/data-platform/types-of-entities>
- **B.** This answer is correct. Once the Creating a new activity setting is enabled on a table, it can't be disabled, so it's a durable schema decision. Reference: <https://learn.microsoft.com/en-us/power-apps/maker/data-platform/types-of-entities>
- **C.** This answer is incorrect. Forms are presentation assets, and the activity setting itself can't be disabled once enabled. Reference: <https://learn.microsoft.com/en-us/power-apps/maker/data-platform/types-of-entities>
- **D.** This answer is incorrect. The setting doesn't expire; once enabled it can't be disabled. Reference: <https://learn.microsoft.com/en-us/power-apps/maker/data-platform/types-of-entities>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAB-410%20a1ea7919%5D%20For%20a%20three-month%20pilot%2C%20a%20maker%20wants%20to%20enable%20Creating%20a%20&exam=AB-410&question=a1ea7919>)

</details>

## <a id="q-4a34c58c"></a>Question 8 · ID 4a34c58c

*Domain: Create a foundation for intelligent applications*

Facilities staff want to report building issues by chatting with an assistant in Microsoft Teams, which asks clarifying questions. Each issue must then follow a fixed sequence: create a work order, assign it to the site team, and notify the reporter, the same way every time. What should you recommend?

- **A.** An agent that decides each step itself
- **B.** A model-driven app in Teams
- **C.** A canvas app opened in Teams
- **D.** A conversational agent plus an agent flow

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** This answer is incorrect. Agent flows provide consistent, rule-based execution. Letting the agent choose the steps doesn't keep the fixed sequence. Reference: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/flows-overview>
- **B.** This answer is incorrect. A model-driven app provides forms, views, and dashboards over tables, not a chat conversation. Reference: <https://learn.microsoft.com/en-us/power-apps/maker/model-driven-apps/model-driven-app-overview>
- **C.** This answer is incorrect. A canvas app is a user interface that you design with screens, not a conversation with follow-up questions. Reference: <https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/getting-started>
- **D.** This answer is correct. An agent handles conversations with users, and agent flows are deterministic: they follow a rule-based path, and they can be triggered by agents. References: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/fundamentals-what-is-copilot-studio> and <https://learn.microsoft.com/en-us/microsoft-copilot-studio/flows-overview>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAB-410%204a34c58c%5D%20Facilities%20staff%20want%20to%20report%20building%20issues%20by%20chatting%20&exam=AB-410&question=4a34c58c>)

</details>

## <a id="q-f14dab8b"></a>Question 9 · ID f14dab8b

*Domain: Build business application logic and automation*

A cloud flow named Flow1 uses the When an action is performed trigger for a Dataverse custom action named new\_ApproveDiscount. The custom action returns an output parameter named DiscountApproved. A later Condition must test that returned value. Which dynamic content should the Condition use?

- **A.** The body/SdkMessage trigger value
- **B.** ActionInputs DiscountApproved
- **C.** ActionOutputs DiscountApproved
- **D.** The Get a row by ID output for the row

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** This answer is incorrect. SdkMessage is an output of the When a row is added, modified or deleted trigger, where it's Create, Update, or Delete. Reference: <https://learn.microsoft.com/en-us/power-automate/dataverse/create-update-delete-trigger>
- **B.** This answer is incorrect. The ActionInputs prefix identifies the action's input parameters, and DiscountApproved is an output parameter. Reference: <https://learn.microsoft.com/en-us/power-automate/dataverse/action-trigger>
- **C.** This answer is correct. The custom action's input and output parameters are available as dynamic content. The prefixes ActionInputs and ActionOutputs specify whether a parameter is an input or an output. Reference: <https://learn.microsoft.com/en-us/power-automate/dataverse/action-trigger>
- **D.** This answer is incorrect. Get a row by ID retrieves the columns of a specific row. It doesn't return the custom action's output parameters. Reference: <https://learn.microsoft.com/en-us/power-automate/dataverse/get-row-id>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAB-410%20f14dab8b%5D%20A%20cloud%20flow%20named%20Flow1%20uses%20the%20When%20an%20action%20is%20performe&exam=AB-410&question=f14dab8b>)

</details>

## <a id="q-4894161c"></a>Question 10 · ID 4894161c

*Domain: Build business application logic and automation*

A prompt with a PDF document input works when it runs on GPT-5 reasoning, but the same prompt fails on GPT-4.1 mini when users pass very large PDFs. The PDFs meet the documented file size and page limits for image or document inputs. What is the most likely cause?

- **A.** GPT-4.1 mini needs code interpreter for PDF
- **B.** GPT-4.1 mini requires a higher temperature
- **C.** GPT-4.1 mini can't process document inputs
- **D.** GPT-4.1 mini allows far fewer tokens per model call

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** This answer is incorrect. PDF is a supported file type for image or document input. Code interpreter lets a prompt generate and execute Python code. References: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/add-inputs-prompt> and <https://learn.microsoft.com/en-us/microsoft-copilot-studio/code-interpreter-for-prompts>
- **B.** This answer is incorrect. Temperature controls the randomness of the output generated by the model. Reference: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/prompt-model-settings>
- **C.** This answer is incorrect. The Mini category lists image and document processing among its use cases. Reference: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/prompt-model-settings>
- **D.** This answer is correct. GPT-4.1 mini accepts input up to 128K tokens, while GPT-5 reasoning allows context up to 400K tokens. The number of input and output tokens allowed in each exchange varies with the model. References: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/prompt-model-settings> and <https://learn.microsoft.com/en-us/microsoft-copilot-studio/add-inputs-prompt>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAB-410%204894161c%5D%20A%20prompt%20with%20a%20PDF%20document%20input%20works%20when%20it%20runs%20on%20GPT&exam=AB-410&question=4894161c>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Microsoft. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← Microsoft exams](../README.md) · [All exams](../../README.md)
