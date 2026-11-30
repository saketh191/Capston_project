### 1. Problem Framing Questions

| Question | Answer |
| :--- | :--- |
| **What decision does the prediction drive?** | Whether to proactively offer a retention incentive to a subscriber who is likely to churn. |
| **Who acts and what do they do differently?** | The customer success/marketing team acts by offering a retention deal worth INR 300 to flagged subscribers instead of taking no action. |
| **What is the exact target column?** | The target column representing whether a customer churns (typically named `churn` or `status`). |
| **Is the target a number, a category, or absent?** | A category (binary classification: Churn vs. Retained). |
| **What does a wrong prediction cost?** | • **False Negative** (missing a subscriber who then leaves): **INR 1,200** (lost revenue).<br>• **False Positive** (offering a retention deal to a subscriber who would have stayed anyway): **INR 300** (unnecessary discount/incentive cost). |

### 2. Class Balance Reference
* **Minority Class (Churned):** 514 / 2,400 (21.42%)
* **Majority Class (Retained):** 1,886 / 2,400 (78.58%)

To ensure complete methodological integrity and prevent target leakage or feature lookup contamination, the execution and data consumption pipelines strictly followed these constraints:

1. **Execution and Modeling Order**:
   * **Train Set Partitioning**: All exploratory statistics, imputation strategy definitions (median and mode lookups), and scaling metrics (such as the standard scaler means and standard deviations) were calculated solely using the designated training partition (`X_train`).
   * **Hyperparameter & Pipeline Tuning**: Cross-validation loops (`GridSearchCV` with 5-fold `StratifiedKFold`) were executed entirely on the training rows to configure classifier parameters without exposure to validation or test boundaries.
   * **Threshold Optimization**: Once parameters were locked, optimal decision thresholds were derived entirely using prediction probability variations against actual outcomes on the **Validation Set** (`X_val`).
   * **Unbiased Generalization Holdout**: The **Test Set** (`X_test`) was accessed strictly as a final-stage benchmark. No imputer, scaler, encoder, parameter sweep, or threshold search ever saw or was influenced by the test records.

2. **Business Interpretations of Feature Signals**:
   * **`support_calls_90d` (Positive coefficient / High importance)**: A higher volume of support calls strongly indicates unresolved customer pain points, resulting in a higher likelihood of churn. Each support call reflects an active friction point with the subscription service.
   * **`tenure_months` (Negative coefficient / High importance)**: Long-standing subscription tenure acts as an anchor for customer loyalty; as the duration of active subscription months increases, the baseline likelihood of churn drops significantly.
   * **`n_failed_6m` (Positive coefficient)**: Repeat failures in processing auto-recharge payments represent direct transactional friction. Subscribers experiencing failed payment cycles are far more prone to lapse and abandon service.
