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
