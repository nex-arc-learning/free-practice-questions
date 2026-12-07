[← CompTIA exams](../README.md) · [All exams](../../README.md)

# CompTIA DY0-001: DataAI — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [20 more free questions and the full practice exam](<https://nex-arc-learning.com/comptia/dy0-001>)

## <a id="q-6d7056d1"></a>Question 1 · ID 6d7056d1

*Domain: Modeling, analysis, and outcomes*

After establishing a logistic regression baseline under a frozen protocol, a churn team iterates through more complex candidates, each adding compute cost and reducing interpretability. Stakeholders have stated that a retention campaign becomes economically worthwhile only once the model improves on the baseline by a defined margin tied to expected revenue saved. The team must decide when to stop iterating and which model to advance. Which of the following best reflects sound model-selection judgment?

- **A.** Pick whichever model shows the largest single-fold score, since that fold reflects best-case performance.
- **B.** Choose the simplest model whose improvement over the baseline meets the predefined business KPI threshold, and stop once added complexity no longer justifies its cost.
- **C.** Deploy the most complex candidate from the literature because sophisticated models generalize better in production.
- **D.** Continue tuning and adding candidates across many more iterations until the validation metric reaches the absolute maximum the data can support, regardless of training cost, interpretability, or how marginal the remaining improvements over the baseline have become for the campaign.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** A single fold's score is a noisy, optimistic snapshot that does not represent expected generalization. Choosing on best-case performance rather than the frozen protocol's aggregate estimate undermines honest comparison and ignores the business threshold. Reference: <https://learn.microsoft.com/en-us/azure/architecture/data-science-process/lifecycle>
- **B.** Tying selection to a predefined business KPI threshold keeps the model aligned with the value it must deliver, and favoring the simplest model that clears the bar balances accuracy against cost and interpretability. Stopping when marginal gains no longer justify added complexity is disciplined, business-aligned iteration. Reference: <https://learn.microsoft.com/en-us/azure/architecture/data-science-process/lifecycle>
- **C.** Complexity does not guarantee better generalization; complex models can overfit and cost more to run and maintain. Selecting on reputation rather than measured improvement over the baseline ignores the defined business criterion. Reference: <https://learn.microsoft.com/en-us/azure/architecture/data-science-process/lifecycle>
- **D.** Chasing the absolute maximum metric ignores diminishing returns and the stated economic threshold, wasting compute and sacrificing interpretability for gains that may carry no business value. Selection should be governed by whether improvements justify their cost, not by maximizing a number. Reference: <https://learn.microsoft.com/en-us/azure/architecture/data-science-process/lifecycle>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDY0-001%206d7056d1%5D%20After%20establishing%20a%20logistic%20regression%20baseline%20under%20a%20fr&exam=DY0-001&question=6d7056d1>)

</details>

## <a id="q-09908f78"></a>Question 2 · ID 09908f78

*Domain: Modeling, analysis, and outcomes*

A data scientist uses Matplotlib to create a bar chart comparing accuracy scores of two classification models for a stakeholder presentation. Model A scored 92.1% and Model B scored 94.3%. The plt.ylim() function is set to start the y-axis at 91%. A colleague reviews the chart and raises a concern. Which of the following best describes the issue?

- **A.** Matplotlib's default color palette lacks sufficient contrast for distinguishing two adjacent bar categories.
- **B.** The visualization needs error bars or confidence intervals added to indicate the statistical significance.
- **C.** The chart requires a logarithmic scale to properly display percentage values that are close to 100%.
- **D.** The non-zero y-axis baseline visually exaggerates the difference between the two model accuracies.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** While color contrast is an important accessibility consideration, it is not the concern caused by setting plt.ylim() to start at 91%. The colleague's concern relates to the y-axis configuration that distorts the visual comparison, not to the color scheme. Adjusting colors would not resolve the scale distortion. Reference: <https://matplotlib.org/stable/contents.html>
- **B.** While error bars and confidence intervals provide valuable information about statistical significance, their absence is not the concern raised by the truncated y-axis at 91%. The distorted baseline creates a visual exaggeration of the difference regardless of whether error bars are present on the chart. Reference: <https://www.itl.nist.gov/div898/handbook/>
- **C.** A logarithmic scale compresses differences between large values and is not appropriate for comparing similar accuracy percentages in a narrow range. The issue is the non-zero baseline exaggerating visual differences, and switching to a logarithmic scale would not resolve this distortion and could introduce additional confusion. Reference: <https://docs.scipy.org/doc/scipy/reference/stats.html>
- **D.** Starting the y-axis at 91% instead of 0% makes the 2.2 percentage point difference appear much larger relative to the visible scale. This is a recognized deceptive chart pattern known as a truncated axis that can mislead stakeholders about the practical significance of model improvement. The CompTIA DataAI objectives specifically identify deceptive chart patterns as a key visualization concern.

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDY0-001%2009908f78%5D%20A%20data%20scientist%20uses%20Matplotlib%20to%20create%20a%20bar%20chart%20compa&exam=DY0-001&question=09908f78>)

</details>

## <a id="q-5afe88a7"></a>Question 3 · ID 5afe88a7

*Domain: Machine learning*

A data scientist trains a single decision tree (AUC = 0.73), a random forest (AUC = 0.89), and a gradient boosting model (AUC = 0.91) for a fraud detection system with significantly imbalanced classes. A stakeholder asks why the AUC metric was chosen to compare these tree-based models instead of overall accuracy. Which of the following best justifies using ROC/AUC for this comparison?

- **A.** AUC calculates the overall ratio of correct to total predictions, providing a weighted version of accuracy that automatically adjusts for class imbalance.
- **B.** AUC evaluates model discrimination across all classification thresholds, avoiding the misleading results that accuracy produces on imbalanced datasets.
- **C.** AUC evaluates each model at its single optimal classification threshold, providing a more precise comparison than accuracy for tree-based ensemble methods.
- **D.** AUC penalizes models that use too many base learners, providing a complexity-adjusted comparison that accounts for potential overfitting across different model types.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** The ratio of correct predictions to total predictions defines accuracy, not AUC. AUC measures the area under the ROC curve, which plots the true positive rate against the false positive rate across all decision thresholds. AUC is a fundamentally different metric from accuracy and is not a weighted or adjusted version of it.
- **B.** AUC measures the probability that a model ranks a randomly chosen positive instance higher than a randomly chosen negative instance, evaluating discriminative performance across all possible thresholds. On imbalanced datasets like fraud detection, accuracy can be misleadingly high simply by predicting the majority class, while AUC reveals actual model discrimination regardless of class distribution. Reference: <https://scikit-learn.org/stable/modules/model_evaluation.html>
- **C.** AUC does not evaluate models at a single threshold. The core advantage of AUC is that it aggregates model performance across all possible classification thresholds simultaneously, making it threshold-independent. Evaluating at a single threshold describes metrics such as accuracy, precision, or recall at a specific operating point. Reference: <https://scikit-learn.org/stable/auto_examples/model_selection/plot_roc.html>
- **D.** AUC does not incorporate any penalty for model complexity or the number of base learners in an ensemble. AUC strictly measures discriminative ability regardless of model architecture. Complexity-penalizing metrics include AIC and BIC, which balance model fit against the number of parameters, unlike AUC which is purely a performance metric. Reference: <https://www.statsmodels.org/stable/index.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDY0-001%205afe88a7%5D%20A%20data%20scientist%20trains%20a%20single%20decision%20tree%20(AUC%20%3D%200.73)%2C&exam=DY0-001&question=5afe88a7>)

</details>

## <a id="q-5ec73217"></a>Question 4 · ID 5ec73217

*Domain: Machine learning*

A data scientist compares two models for detecting defective products on a manufacturing line. The random forest confusion matrix shows TP=180, FP=40, FN=20, TN=760. The gradient boosting confusion matrix shows TP=190, FP=70, FN=10, TN=730. Missing a defective product results in costly safety recalls, while false alarms only add minor inspection overhead. Which of the following is the best model selection?

- **A.** Gradient boosting, because its higher recall minimizes the more costly false negatives.
- **B.** Random forest, because its higher precision reduces the total number of unnecessary inspections that are triggered.
- **C.** Random forest, because its higher overall accuracy demonstrates superior classification performance across both classes.
- **D.** Gradient boosting, because it has a larger combined total of true positives and true negatives than the random forest model.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** The gradient boosting model has a recall of 95% (190/200) compared to random forest recall of 90% (180/200). Since missing defective products (false negatives) leads to costly safety recalls, maximizing recall is the priority. The gradient boosting model catches 10 more true defectives while only producing 30 additional false alarms that carry minor cost. When false negatives are significantly more costly than false positives, the model with higher recall is the correct selection. Reference: <https://scikit-learn.org/stable/modules/ensemble.html>
- **B.** While random forest has higher precision (81.8% vs 73.1%), the business context specifies that missing defective products carries much higher cost than false alarms. Optimizing for precision minimizes false positives but accepts more false negatives, which would lead to additional missed defective products reaching customers and triggering costly recalls. Precision should be prioritized only when false positive costs dominate.
- **C.** Random forest achieves 94% accuracy compared to gradient boosting at 92%. However, overall accuracy treats all errors equally and does not account for asymmetric misclassification costs. In this scenario, false negatives are far more expensive than false positives, so accuracy alone is an insufficient metric for model selection when business costs are not balanced. Reference: <https://scikit-learn.org/stable/modules/model_evaluation.html>
- **D.** This statement is factually incorrect. Random forest has 940 correct predictions (180+760) compared to gradient boosting with 920 (190+730). More importantly, the combined total of correct predictions is equivalent to accuracy, which does not account for the asymmetric costs specified in the scenario. Model selection should be driven by the relevant business cost structure. Reference: <https://scikit-learn.org/stable/auto_examples/model_selection/plot_roc.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDY0-001%205ec73217%5D%20A%20data%20scientist%20compares%20two%20models%20for%20detecting%20defective&exam=DY0-001&question=5ec73217>)

</details>

## <a id="q-dc4637ca"></a>Question 5 · ID dc4637ca

*Domain: Mathematics and statistics*

A data scientist is fitting multiple ARIMA models to 5 years of weekly sales data (n=260) to identify the true underlying seasonal structure for long-term strategic planning. The candidate models produce the following results: Model A (AIC=1205 and BIC=1230), Model B (AIC=1198 and BIC=1245), and Model C (AIC=1210 and BIC=1225). Which of the following models should the data scientist select?

- **A.** Model B, because the lowest AIC value reliably indicates the best model for any objective
- **B.** Model C, because BIC is preferred for true model identification and has the lowest BIC value
- **C.** Model B, because AIC is always the preferred criterion for selecting among time series models
- **D.** Model A, because it has the most balanced performance across both AIC and BIC criteria

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** The lowest AIC value does not guarantee the best model for all objectives. AIC tends to select more complex models that capture noise rather than the true underlying structure. Model B's low AIC but high BIC of 1245 suggests it is overparameterized, adding parameters beyond those required by the true data-generating process. For structural identification, BIC's stronger complexity penalty correctly identifies Model C as the most appropriate. Reference: <https://scikit-learn.org/stable/auto_examples/model_selection/plot_roc.html>
- **B.** Model C is correct because the data scientist's goal is to identify the true underlying seasonal structure, not to optimize short-term predictions. BIC is statistically consistent, meaning it selects the true model with increasing probability as sample size grows. With n=260 weekly observations, BIC's penalty term of ln(n)\*k (approximately 5.56\*k) is substantially heavier than AIC's fixed penalty of 2\*k, which appropriately penalizes unnecessary complexity for structural identification. Model C's lowest BIC value of 1225 indicates it best represents the true model.
- **C.** While Model B has the lowest AIC value of 1198, AIC is not universally preferred for all time series model selection tasks. AIC is optimized for minimizing prediction error rather than identifying the true underlying model. Since the goal is structural identification for long-term planning, BIC is more appropriate because of its consistency property, which means it converges to the true model as sample size increases. Reference: <https://www.statsmodels.org/stable/index.html>
- **D.** There is no established methodology for selecting models based on 'balanced' AIC and BIC values. AIC and BIC serve distinct purposes: AIC minimizes expected prediction error while BIC identifies the true model. The criteria should be interpreted independently based on the analysis objective rather than compared for balance. Since structural identification is the goal, BIC alone should guide the decision toward Model C. Reference: <https://scikit-learn.org/stable/modules/model_evaluation.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDY0-001%20dc4637ca%5D%20A%20data%20scientist%20is%20fitting%20multiple%20ARIMA%20models%20to%205%20years&exam=DY0-001&question=dc4637ca>)

</details>

## <a id="q-c151ff9e"></a>Question 6 · ID c151ff9e

*Domain: Operations and processes*

A data scientist loads a production dataset into a pandas DataFrame and discovers that a revenue column was ingested as object type because it contains mixed entries including numeric values and text strings such as 'N/A' and 'pending'. The column must be converted to numeric type while preserving all rows for later imputation. Which of the following approaches should the data scientist use?

- **A.** df\['revenue'\].where(df\['revenue'\].str.isnumeric(), np.nan).astype(float) to filter non-numeric values
- **B.** df\['revenue'\].astype(float) to directly cast the entire column to float type
- **C.** pd.to\_numeric(df\['revenue'\], errors='coerce')
- **D.** df\['revenue'\].replace({'N/A': np.nan, 'pending': np.nan}).astype(float) to map known text to NaN

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** The str.isnumeric() method in pandas returns True only for strings composed of Unicode digit characters and does not recognize decimal points, negative signs, or scientific notation. Legitimate numeric entries like '12.5' or '-3.00' would be incorrectly replaced with NaN, corrupting valid revenue data during conversion. Reference: <https://pandas.pydata.org/docs/reference/api/pandas.Series.str.isnumeric.html>
- **B.** astype(float) performs a direct type cast without any error-handling mechanism for non-numeric strings. If any value such as 'N/A' or 'pending' cannot be converted to float, a ValueError is raised and execution halts entirely, making it unsuitable for columns with mixed data types that require graceful handling. Reference: <https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.astype.html>
- **C.** pd.to\_numeric() with errors='coerce' is the standard pandas approach for handling type mismatches in columns with mixed data. When errors='coerce' is specified, any value that cannot be parsed as a number is converted to NaN rather than raising an exception, preserving all rows in the DataFrame while flagging invalid entries for later imputation. Reference: <https://pandas.pydata.org/docs/reference/api/pandas.to_numeric.html>
- **D.** Using replace() with a dictionary only handles the specific text values that are explicitly enumerated. If the column contains other unanticipated non-numeric entries beyond 'N/A' and 'pending', the subsequent astype(float) call will still raise a ValueError on those unhandled values, making this approach fragile in production. Reference: <https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.replace.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDY0-001%20c151ff9e%5D%20A%20data%20scientist%20loads%20a%20production%20dataset%20into%20a%20pandas%20Da&exam=DY0-001&question=c151ff9e>)

</details>

## <a id="q-39d2c0ed"></a>Question 7 · ID 39d2c0ed

*Domain: Machine learning*

A data scientist has a fully grown decision tree that overfits a sensor-fault data set containing a meaningful proportion of mislabeled records. The tree reaches near-perfect training accuracy, yet its predictions shift drastically when only a handful of records are altered. A colleague recommends gradient boosting to tighten performance, but the scientist notes that the base learner already exhibits low bias and high variance and that the labels are noisy. Which of the following best describes the most appropriate ensemble choice and the reasoning behind it?

- **A.** A random forest is preferable because each fully grown tree adds bias to the ensemble, and that added bias counteracts the variance destabilizing the original model.
- **B.** Gradient boosting is preferable because each successive weak learner concentrates on the hardest residual cases, systematically eliminating both the bias and the variance of the ensemble while remaining fully robust to label noise in the training partition.
- **C.** A random forest is preferable because averaging many decorrelated high-variance trees reduces variance, whereas boosting could chase the noisy mislabeled records and worsen overfitting.
- **D.** Gradient boosting is preferable because sequentially reweighting misclassified records reduces variance faster than averaging independent bootstrap samples does.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Random forest helps by averaging away variance, not by adding bias. Individual trees remain low-bias; the ensemble keeps bias roughly constant while reducing variance, so the stated reasoning misidentifies the mechanism. Reference: <https://scikit-learn.org/stable/modules/ensemble.html#random-forests-and-other-randomized-tree-ensembles>
- **B.** Boosting cannot eliminate both error terms simultaneously, and it is notably sensitive to label noise because it repeatedly up-weights persistently misclassified points, many of which are the mislabeled records. This makes it a poor fit for the stated noisy, high-variance scenario. Reference: <https://scikit-learn.org/stable/modules/ensemble.html#gradient-boosting>
- **C.** The diagnosis is high variance with low bias, so the dominant need is variance reduction. Random forest averages many decorrelated trees grown on bootstrap samples, which directly lowers the variance term without raising bias. Boosting reweights misclassified records sequentially, so with noisy labels it tends to concentrate on mislabeled points and amplify overfitting. Reference: <https://scikit-learn.org/stable/modules/ensemble.html#random-forests-and-other-randomized-tree-ensembles>
- **D.** Boosting primarily reduces bias, not variance; the claim reverses the mechanisms. Sequential reweighting drives down systematic error by fitting residuals, but it does not stabilize a high-variance learner and can increase variance on noisy data. Reference: <https://scikit-learn.org/stable/modules/ensemble.html#gradient-boosting>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDY0-001%2039d2c0ed%5D%20A%20data%20scientist%20has%20a%20fully%20grown%20decision%20tree%20that%20overfi&exam=DY0-001&question=39d2c0ed>)

</details>

## <a id="q-948fe63d"></a>Question 8 · ID 948fe63d

*Domain: Operations and processes*

A data scientist writes a PySpark script for a batch ETL pipeline that reads a large dataset from cloud storage, applies several filter and join transformations, and assigns the result to a variable. The script returns almost instantly, but when a .write() call is added, the job takes significantly longer. Which of the following best explains this behavior?

- **A.** Spark uses lazy evaluation, so transformations build a logical plan and processing occurs only when an action like write is called.
- **B.** The filter and join operations process quickly in Spark's distributed engine, and the write call is slow due to output file formatting, compression, and partitioning overhead.
- **C.** The Spark driver pre-computes the transformation logic at definition time and defers network data transfers until the write operation is executed.
- **D.** The Spark cluster caches the filtered and joined results in memory, and the write call triggers additional serialization overhead to disk.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Apache Spark employs lazy evaluation, meaning that transformations such as filter and join do not execute immediately. Instead, Spark records these operations as a logical execution plan. Actual computation is triggered only when an action such as write, collect, or count is called, at which point Spark optimizes and executes the entire plan. This explains the instant return for transformations versus the longer execution for the write action. Reference: <https://spark.apache.org/docs/latest/rdd-programming-guide.html>
- **B.** While output formatting and compression do add some overhead, they do not explain why the script returns almost instantly for transformations but takes significantly longer for the write call. The transformations were not actually executed until the write action triggered Spark's lazy evaluation, meaning the entire computational workload runs during the write phase. Reference: <https://spark.apache.org/docs/latest/rdd-programming-guide.html>
- **C.** The Spark driver does not pre-compute transformation results at definition time. When transformations are defined, Spark constructs an abstract logical plan without executing any computation or data transfer. Both the computation and data movement occur together when an action triggers the execution of the complete plan, not as separate deferred steps. Reference: <https://spark.apache.org/docs/latest/rdd-programming-guide.html>
- **D.** Spark does not automatically cache intermediate transformation results in memory. Without an explicit cache or persist call, Spark does not materialize results until an action is triggered. The delay observed during the write call is due to the entire transformation pipeline executing at that point, not just disk serialization of previously cached data. Reference: <https://spark.apache.org/docs/latest/rdd-programming-guide.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDY0-001%20948fe63d%5D%20A%20data%20scientist%20writes%20a%20PySpark%20script%20for%20a%20batch%20ETL%20pip&exam=DY0-001&question=948fe63d>)

</details>

## <a id="q-92e14bd3"></a>Question 9 · ID 92e14bd3

*Domain: Mathematics and statistics*

A data scientist is evaluating feature splits in a decision tree using entropy as the impurity criterion. The parent node has an entropy of 0.94. After splitting on a candidate feature, the weighted average entropy of the resulting child nodes is 0.62. Which of the following represents the information gain from this split?

- **A.** 0\.94
- **B.** 0\.62
- **C.** 0\.32
- **D.** 1\.56

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** The value 0.94 is the entropy of the parent node before the split occurs, not the information gain. Information gain quantifies how much impurity is reduced by performing the split, calculated as the difference between parent and child entropy rather than the parent entropy itself. Reference: <https://www.itl.nist.gov/div898/handbook/>
- **B.** The value 0.62 is the weighted average entropy of the child nodes after the split, not the information gain itself. Information gain measures the reduction in entropy resulting from the split, requiring the subtraction of child entropy from parent entropy rather than using child entropy alone. Reference: <https://docs.scipy.org/doc/scipy/reference/stats.html>
- **C.** Information gain is calculated as the difference between the parent node entropy and the weighted average entropy of the child nodes: 0.94 - 0.62 = 0.32. A higher information gain indicates that the feature produces a more effective split by reducing uncertainty about class membership in the resulting child nodes. Reference: <https://scikit-learn.org/stable/modules/tree.html>
- **D.** The value 1.56 is obtained by adding the parent entropy and child entropy (0.94 + 0.62), which results from adding rather than subtracting these values. Information gain is defined as a subtraction operation, and adding entropies has no meaningful interpretation in the decision tree splitting context.

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDY0-001%2092e14bd3%5D%20A%20data%20scientist%20is%20evaluating%20feature%20splits%20in%20a%20decision%20&exam=DY0-001&question=92e14bd3>)

</details>

## <a id="q-3f5f0ba3"></a>Question 10 · ID 3f5f0ba3

*Domain: Specialized applications of data science*

A financial-crimes team maintains transaction records spanning millions of accounts, but only a few dozen confirmed fraud cases have ever been labeled, and investigators report that criminals continually invent new schemes bearing little resemblance to past confirmed cases. Leadership stresses that an undetected fraudulent transaction is far costlier than a flagged legitimate one. The lead data scientist must choose a modeling strategy that surfaces previously unseen suspicious behavior despite the near-total absence of labels. Which of the following approaches best fits these constraints?

- **A.** Apply unsupervised anomaly detection, which models normal account behavior and flags transactions that deviate from it, requiring no labeled fraud and surfacing novel schemes the team has never observed.
- **B.** Train a supervised binary classifier on the few dozen labeled fraud cases, since labeled examples always yield the most reliable predictions for future fraud.
- **C.** Build a deeply tuned gradient-boosted classifier on the labeled cases, aggressively oversample the minority class with SMOTE, add dozens of engineered interaction features, and rely on cross-validated accuracy to confirm the model generalizes to entirely new fraud schemes.
- **D.** Postpone modeling until investigators manually label several thousand additional fraud cases, then train a conventional supervised classifier on the enlarged labeled dataset.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** Unsupervised anomaly detection is correct because it learns a profile of normal behavior and scores deviations without needing labeled fraud, so it can surface entirely new schemes that no labeled example or supervised classifier ever encountered. This directly satisfies label scarcity, evolving tactics, and the goal of detecting previously unseen behavior. Reference: <https://scikit-learn.org/stable/modules/outlier_detection.html>
- **B.** A supervised classifier trained on only a few dozen labels would severely overfit and, more importantly, can only recognize patterns resembling its training labels. It is structurally unable to detect novel schemes that differ from past confirmed cases, making it a poor fit for evolving fraud. Reference: <https://scikit-learn.org/stable/modules/outlier_detection.html>
- **C.** This over-engineered pipeline still depends on the tiny labeled set, and no amount of synthetic oversampling or feature engineering teaches a supervised model to recognize schemes absent from training. Cross-validated accuracy is also misleading under extreme imbalance, so the approach cannot reliably catch unseen fraud. Reference: <https://scikit-learn.org/stable/modules/outlier_detection.html>
- **D.** Waiting for thousands of manual labels is impractical given the slow trickle of confirmations, leaves the business exposed to costly missed fraud in the interim, and still produces a model anchored to historical patterns rather than the novel schemes that are emerging. Reference: <https://scikit-learn.org/stable/modules/outlier_detection.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BDY0-001%203f5f0ba3%5D%20A%20financial-crimes%20team%20maintains%20transaction%20records%20spanni&exam=DY0-001&question=3f5f0ba3>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by CompTIA. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← CompTIA exams](../README.md) · [All exams](../../README.md)
