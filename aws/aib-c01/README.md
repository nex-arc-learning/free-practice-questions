[← AWS exams](../README.md) · [All exams](../../README.md)

# AWS AIB-C01: AI Business Strategist — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [20 more free questions and the full practice exam](<https://nex-arc-learning.com/aws/aib-c01>)

## <a id="q-b07eeb67"></a>Question 1 · ID b07eeb67

*Domain: AI Governance and Responsible AI Leadership*

An insurer's AI model automatically sends claim denial notices. A human adjuster reviews a batch of the denials each Friday, up to a week after customers receive them. The project team cites this weekly review to justify a low rating. The risk officer must decide how much credit the review should earn. Which position should the risk officer take?

- **A.** Give the review no weight in any design, as human oversight has no effect on AI risk.
- **B.** Give the Friday review limited credit, as customers feel the denial before anyone can check it.
- **C.** Give the review full credit, as a person sees each denial within seven days.
- **D.** Ask whether the supplier's terms call the model advisory, and rate it on that label.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Oversight can reduce some exposure when it is meaningful and timely. This option overstates the point. Reference: <https://docs.aws.amazon.com/pdfs/wellarchitected/latest/responsible-ai-lens/responsible-ai-lens.pdf>
- **B.** Human review reduces exposure only when it is timely. A check up to a week after the notice cannot prevent the harm of a wrong denial, though it can support later correction. References: <https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf> and <https://docs.aws.amazon.com/pdfs/wellarchitected/latest/responsible-ai-lens/responsible-ai-lens.pdf>
- **C.** Seeing a denial later does not change what the customer has already experienced. Timing is part of what makes oversight effective. Reference: <https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf>
- **D.** A supplier's label does not describe this workflow. The insurer's actual use determines the risk. Reference: <https://docs.aws.amazon.com/wellarchitected/latest/responsible-ai-lens/raibr03-bp03.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAIB-C01%20b07eeb67%5D%20An%20insurer's%20AI%20model%20automatically%20sends%20claim%20denial%20notic&exam=AIB-C01&question=b07eeb67>)

</details>

## <a id="q-cdd43055"></a>Question 2 · ID cdd43055

*Domain: AI Fundamentals and Literacy*

A communications team asks a model to summarize an earnings report and receives a draft that misses the regional results. The team's usual practice is to press regenerate several times, compare the outputs, and publish the most polished one. An editor questions whether this practice fixes the problem. The prompt does not mention regional results at all. What should the team change?

- **A.** Ask for a longer draft so that regional results may appear by chance somewhere.
- **B.** Increase the temperature, and pick the most polished of the new drafts produced.
- **C.** Add the missing requirement to the prompt, and check the new draft.
- **D.** Regenerate until a draft sounds polished, and then publish that final draft.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Length does not direct the model to the missing content. References: <https://docs.aws.amazon.com/bedrock/latest/userguide/design-a-prompt.html> and <https://aws.amazon.com/what-is/prompt-engineering/>
- **B.** A higher temperature adds variation, not a missing requirement. References: <https://docs.aws.amazon.com/bedrock/latest/userguide/design-a-prompt.html> and <https://docs.aws.amazon.com/bedrock/latest/userguide/inference-parameters.html>
- **C.** AWS advises unambiguous prompts with output requirements and iterative refinement. Regeneration repeats a request that never stated the requirement. References: <https://aws.amazon.com/what-is/prompt-engineering/> and <https://docs.aws.amazon.com/bedrock/latest/userguide/design-a-prompt.html>
- **D.** Polish is not evidence that a requirement is met. The prompt still omits regional results. References: <https://aws.amazon.com/what-is/prompt-engineering/> and <https://docs.aws.amazon.com/nova/latest/userguide/prompting.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAIB-C01%20cdd43055%5D%20A%20communications%20team%20asks%20a%20model%20to%20summarize%20an%20earnings%20&exam=AIB-C01&question=cdd43055>)

</details>

## <a id="q-b1602136"></a>Question 3 · ID b1602136

*Domain: Business Readiness, Leadership, and AI Transformation*

A bank piloted an AI tool that summarizes commercial loan files. Against the documented baseline, the tool cut review time by 35%. However, its rate of missed key terms is 4%, and the success criteria set before the pilot allowed at most 2%. The business sponsor wants to expand the tool to all regions next quarter. What should the bank decide?

- **A.** Expand the tool, because a 35% time saving outweighs the additional missed terms in each loan file.
- **B.** Cancel the tool permanently, because any error rate above zero proves that AI cannot summarize loan files at all.
- **C.** Hold the expansion, because the error rate is above the agreed threshold even though review time improved.
- **D.** Raise the allowed error rate to 4% so that the pilot meets its criteria, and then expand to all regions.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** The baseline comparison shows value, but the success criteria set a 2% limit that the pilot exceeded. AWS recommends a structured evaluation against the predefined success metrics rather than intuition. Reference: <https://docs.aws.amazon.com/prescriptive-guidance/latest/gen-ai-lifecycle-operational-excellence/dev-advancing.html>
- **B.** One unmet threshold does not prove that the approach is unworkable. AWS describes the decision gate as choosing whether to proceed, pivot the approach, or halt, based on the evaluation. Reference: <https://docs.aws.amazon.com/prescriptive-guidance/latest/gen-ai-lifecycle-operational-excellence/dev-advancing.html>
- **C.** AWS recommends making a formal decision against predefined success criteria, such as required accuracy, rather than on stakeholder pressure. AWS also recommends measuring error rates within acceptable thresholds. The time savings show improvement over the baseline, but the threshold decides whether performance is acceptable. References: <https://docs.aws.amazon.com/prescriptive-guidance/latest/gen-ai-lifecycle-operational-excellence/dev-advancing.html> and <https://docs.aws.amazon.com/prescriptive-guidance/latest/agentic-ai-economics/measuring-success.html>
- **D.** Changing the threshold after seeing the results defeats the purpose of predefined criteria. AWS recommends a decision guided by criteria revisited from the initial planning phase. Reference: <https://docs.aws.amazon.com/prescriptive-guidance/latest/gen-ai-lifecycle-operational-excellence/dev-advancing.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAIB-C01%20b1602136%5D%20A%20bank%20piloted%20an%20AI%20tool%20that%20summarizes%20commercial%20loan%20fi&exam=AIB-C01&question=b1602136>)

</details>

## <a id="q-80564014"></a>Question 4 · ID 80564014

*Domain: AI Strategy and Business Value Creation*

A grocery chain's AI forecast is often ignored by planners, who say that promotions data arrives late and that they were never trained to use the forecast. Leadership wants lower waste without losing availability on shelves, and it has asked the supply chain team for a plan this quarter. Which action should the chain take FIRST?

- **A.** Require planners to accept all forecasts, so that the system replaces their judgment.
- **B.** Publish forecast accuracy to store managers, so that pressure from stores encourages planners to use it.
- **C.** Replace the current forecast with a newer model, and keep the same data feeds and planning process.
- **D.** Provide timely promotion data, and give planners a process for acting on each forecast.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Mandating use does not fix unreliable inputs, and AWS guidance keeps a human-in-the-loop process for AI decisions. Reference: <https://docs.aws.amazon.com/prescriptive-guidance/latest/strategy-gen-ai-maturity-model/level-3.html>
- **B.** Publishing a score does not solve late data or missing training. AWS says to consider the business processes that an initiative creates. Reference: <https://docs.aws.amazon.com/wellarchitected/latest/machine-learning-lens/business-goal-identification.html>
- **C.** A new model inherits the same late data and the same untrained planners. Reference: <https://aws.amazon.com/blogs/machine-learning/how-decathlon-runs-demand-forecasting-at-scale-with-chronos-2/>
- **D.** The value depends on planners being able to act, with reliable inputs and processes. Both stated barriers are addressed, and AWS says to consider the new business processes that an initiative needs. References: <https://aws.amazon.com/blogs/machine-learning/how-decathlon-runs-demand-forecasting-at-scale-with-chronos-2/> and <https://docs.aws.amazon.com/wellarchitected/latest/machine-learning-lens/business-goal-identification.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAIB-C01%2080564014%5D%20A%20grocery%20chain's%20AI%20forecast%20is%20often%20ignored%20by%20planners%2C%20&exam=AIB-C01&question=80564014>)

</details>

## <a id="q-ae609cf9"></a>Question 5 · ID ae609cf9

*Domain: AI Strategy and Business Value Creation*

A central AI team at a retailer proposes that all 14 AI ideas use one shared assistant, including a plant-floor safety tool, a pricing engine, and a marketing writer, to maximize reuse. Business owners object that these workflows have little in common. The CIO asks for a recommendation. Which recommendation should the team make?

- **A.** Choose the three largest ideas only, because size is the best test of whether a capability is reusable.
- **B.** Reject all shared capabilities, because each business owner should build everything independently.
- **C.** Reuse where needs are truly shared, and let unrelated workflows keep fit-for-purpose solutions.
- **D.** Force all 14 ideas onto one assistant, because reuse is the source of every AI cost saving.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Size does not show shared need. AWS says to assess existing implementations to identify reusable patterns and components. Reference: <https://docs.aws.amazon.com/prescriptive-guidance/latest/strategy-gen-ai-maturity-model/level-3.html>
- **B.** This loses the real benefits of reuse. Pattern libraries improve consistency and speed. Reference: <https://docs.aws.amazon.com/prescriptive-guidance/latest/strategy-enterprise-ready-gen-ai-platform/best-practices.html>
- **C.** Common patterns help where initiatives share genuine needs. AWS warns against replication as an end in itself. References: <https://aws.amazon.com/blogs/enterprise-strategy/navigating-the-generative-ai-landscape-a-strategic-blueprint-for-ceos-and-cios/> and <https://docs.aws.amazon.com/prescriptive-guidance/latest/strategy-enterprise-ready-gen-ai-platform/best-practices.html>
- **D.** Forcing unrelated workflows into one solution is the mistake that the fact warns against. Reference: <https://aws.amazon.com/blogs/enterprise-strategy/navigating-the-generative-ai-landscape-a-strategic-blueprint-for-ceos-and-cios/>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAIB-C01%20ae609cf9%5D%20A%20central%20AI%20team%20at%20a%20retailer%20proposes%20that%20all%2014%20AI%20idea&exam=AIB-C01&question=ae609cf9>)

</details>

## <a id="q-b8fe9907"></a>Question 6 · ID b8fe9907

*Domain: AI Governance and Responsible AI Leadership*

A retailer's pricing, returns, and support workflows all rely on one external AI provider. Nobody has mapped what would stop if that provider failed. The continuity manager has budget for one initiative this year, and the board wants to know where the company is over-reliant before it funds any technology changes. What should the continuity manager do FIRST?

- **A.** Buy a second AI provider now, because two suppliers remove the need for further analysis.
- **B.** Review the provider's uptime report, because a strong record rules out future failures.
- **C.** Document the dependency across the value chain, and identify fallbacks for each critical workflow.
- **D.** Move all three workflows back to manual work, because external AI cannot be relied upon.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** The board wants the analysis first. NIST starts with documenting value chain risks and identifying fallbacks. Reference: <https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf>
- **B.** NIST expects contingency processes for failures in third-party AI systems, so a good record does not rule out failure. Reference: <https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf>
- **C.** NIST recommends documenting risks associated with the system value chain to identify over-reliance on third-party data and to identify fallbacks. This gives the board the view it asked for before any spending. References: <https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf> and <https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf>
- **D.** This acts before the dependency has been analyzed. AWS treats fallback strategies as temporary responses that depend on the scenario. Reference: <https://docs.aws.amazon.com/wellarchitected/latest/machine-learning-lens/mlops01-bp03.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAIB-C01%20b8fe9907%5D%20A%20retailer's%20pricing%2C%20returns%2C%20and%20support%20workflows%20all%20rel&exam=AIB-C01&question=b8fe9907>)

</details>

## <a id="q-8b769e44"></a>Question 7 · ID 8b769e44

*Domain: AI Strategy and Business Value Creation*

An agricultural equipment dealer group wants a lasting lead over rival dealers. Every rival can license the same commercial foundation model, so the board will reject any plan that rivals could copy within a quarter. The group holds 20 years of private repair records, and its senior technicians can explain which repairs actually fixed each fault. Which approach will meet these requirements?

- **A.** Sign a multi-year license for the same model at a lower rate than rival dealers pay today.
- **B.** Add more AI features to the dealer website than any rival has advertised so far in this year.
- **C.** Publish the repair records openly, so that a wider community can improve the shared diagnostics.
- **D.** Tune the licensed model with private repair records and the technicians' fault knowledge.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** A lower rate changes cost but not access. AWS describes a defensive moat as rare and costly, and a model that rivals can license is neither. Reference: <https://docs.aws.amazon.com/whitepapers/latest/aws-caf-for-ai/business-perspective-the-ai-strategy-in-the-age-of-aiml.html>
- **B.** Advertised features are easy to copy and say little about value. AWS reports that successful organizations favor business outcomes over technical feature comparison. Reference: <https://docs.aws.amazon.com/prescriptive-guidance/latest/agentic-ai-economics/implementation.html>
- **C.** Publishing removes the rarity of the records, so rivals could copy the result. For an ML approach, AWS points to relevant, high-quality data, and this plan gives that asset to everyone. References: <https://docs.aws.amazon.com/whitepapers/latest/aws-caf-for-ai/business-perspective-the-ai-strategy-in-the-age-of-aiml.html> and <https://docs.aws.amazon.com/wellarchitected/latest/machine-learning-lens/business-goal-identification.html>
- **D.** The private records are rare and costly for rivals to reproduce, and AWS notes that model value often comes from contextualizing a pre-trained model with domain data. Reference: <https://docs.aws.amazon.com/whitepapers/latest/aws-caf-for-ai/business-perspective-the-ai-strategy-in-the-age-of-aiml.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAIB-C01%208b769e44%5D%20An%20agricultural%20equipment%20dealer%20group%20wants%20a%20lasting%20lead%20&exam=AIB-C01&question=8b769e44>)

</details>

## <a id="q-8e474a24"></a>Question 8 · ID 8e474a24

*Domain: AI Fundamentals and Literacy*

A media company's archive of interview videos is tagged with recording date, location, and topic. Editors can already filter by those tags. The content director now wants to find every clip in which a guest criticizes a named competitor, which the topic tags do not capture. The director wants to budget only for capabilities that close this gap. What does the company need?

- **A.** Nothing new, because a semi-structured archive already makes every statement in each clip searchable by its tags.
- **B.** Additional tag values for date and location, because finer filters will surface every clip that criticizes a competitor.
- **C.** A conversion of all tags into a relational table, because structured metadata reveals the meaning of each clip.
- **D.** Analysis of the recorded speech in each clip; the tags organize clips but do not capture what guests say.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Semi-structured data combines tags with content that does not fit a rigid table. The tags enable filtering, but the spoken content stays unanalyzed until something extracts its meaning. Reference: <https://aws.amazon.com/what-is/structured-data/>
- **B.** Date and location tags describe when and where a clip was recorded, not what guests said. Refining those filters searches known metadata again and does not reveal criticism inside the recordings. Reference: <https://aws.amazon.com/compare/the-difference-between-structured-data-and-unstructured-data/>
- **C.** Moving tags into a table changes how the metadata is stored, not what it contains. The tags still describe the clips rather than the statements inside them. References: <https://aws.amazon.com/what-is/structured-data/> and <https://aws.amazon.com/compare/the-difference-between-structured-data-and-unstructured-data/>
- **D.** Tags such as date, location, and topic make a video archive semi-structured and support filtering and discovery. They do not capture what a guest says in a recording, so finding criticism of a competitor requires analyzing the content itself, which is the gap the director must budget for. References: <https://aws.amazon.com/compare/the-difference-between-structured-data-and-unstructured-data/> and <https://aws.amazon.com/what-is/structured-data/>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAIB-C01%208e474a24%5D%20A%20media%20company's%20archive%20of%20interview%20videos%20is%20tagged%20with&exam=AIB-C01&question=8e474a24>)

</details>

## <a id="q-d770a7a5"></a>Question 9 · ID d770a7a5

*Domain: AI Governance and Responsible AI Leadership*

A global software company's AI tool generates product tutorials, and some of them closely follow a competitor's published guides. Legal counsel in one country has cleared the tutorials, and regional teams want to rely on that opinion everywhere. The company sells in 12 countries, and it wants to keep its release schedule without taking on avoidable rights exposure. Which approach should the company adopt?

- **A.** Stop all AI-generated tutorials, because an open legal debate rules out any commercial publication of them.
- **B.** Review the close matches for each market, because one country's opinion may not apply elsewhere.
- **C.** Publish all tutorials unreviewed, because AI output counts as new original work.
- **D.** Reuse the single opinion everywhere, because AI copyright rules match in every market.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** An open debate calls for review, not a ban, and a ban would break the release schedule. NIST expects legal requirements to be understood and managed. Reference: <https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf>
- **B.** NIST says that how generative AI relates to copyright, including content similar to protected work, is being debated. The Responsible AI Lens says that the geographic scope may determine which laws apply, and it advises working with the legal team for each location. References: <https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf> and <https://docs.aws.amazon.com/pdfs/wellarchitected/latest/responsible-ai-lens/responsible-ai-lens.pdf>
- **C.** NIST notes that content similar to, but not strictly copying, protected work is under legal debate, so this assumption is not safe. Reference: <https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf>
- **D.** The Responsible AI Lens says that geographic scope may determine which laws and regulations apply, so one opinion cannot be assumed to travel. Reference: <https://docs.aws.amazon.com/pdfs/wellarchitected/latest/responsible-ai-lens/responsible-ai-lens.pdf>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAIB-C01%20d770a7a5%5D%20A%20global%20software%20company's%20AI%20tool%20generates%20product%20tutori&exam=AIB-C01&question=d770a7a5>)

</details>

## <a id="q-2b9f2d4c"></a>Question 10 · ID 2b9f2d4c

*Domain: Business Readiness, Leadership, and AI Transformation*

A law firm wants an AI assistant to search 80,000 client contracts and emails. Some items carry confidentiality terms, but no one has recorded which ones. Partners want the assistant available to associates this year. They also want to avoid showing any associate material from a matter that the associate is not cleared to see. Which action should the firm take FIRST?

- **A.** Remove all contracts and emails, and let the assistant use only the firm's billing records for now.
- **B.** Give the assistant all of the content, and add a confidentiality notice to replies.
- **C.** Train associates to avoid searching for matters on which they are not assigned.
- **D.** Identify and classify the sensitive documents, and define who may reach each class of content.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Removing the content discards the knowledge that the assistant exists to search. AWS says that unstructured data is critical to AI success. Reference: <https://docs.aws.amazon.com/wellarchitected/latest/generative-ai-lens/data-architecture.html>
- **B.** A notice does not limit what the assistant returns. AWS lists security and privacy protection for sensitive data among key data considerations. Reference: <https://docs.aws.amazon.com/wellarchitected/latest/generative-ai-lens/data-architecture.html>
- **C.** Training leaves restricted content reachable. AWS says that sensitive data needs security and privacy protection, not reliance on user caution alone. Reference: <https://docs.aws.amazon.com/wellarchitected/latest/generative-ai-lens/data-architecture.html>
- **D.** AWS names identifying, classifying, and organizing unstructured data as a complex task that can lead to security and compliance issues if neglected, and it cites maintaining authorized access as a challenge. Reference: <https://docs.aws.amazon.com/wellarchitected/latest/generative-ai-lens/data-architecture.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BAIB-C01%202b9f2d4c%5D%20A%20law%20firm%20wants%20an%20AI%20assistant%20to%20search%2080%2C000%20client%20con&exam=AIB-C01&question=2b9f2d4c>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Amazon Web Services. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← AWS exams](../README.md) · [All exams](../../README.md)
