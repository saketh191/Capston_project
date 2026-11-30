# Subscriber Churn Prediction Project

## Business Case & Framing Questions

| Framing Question | Answer |
| :--- | :--- |
| **What decision the prediction drives** | Which high-risk subscribers should receive proactive retention offers before their next cycle. |
| **Who acts and what they do differently** | The retention desk acts differently by reaching out with targeted discounts or free add-ons to high-risk churners rather than letting them churn silently. |
| **The exact target column** | `churned` |
| **Whether the target is a number, a category or absent** | Category (Binary: `1` for Churned, `0` for Retained) |
| **What a wrong prediction costs** | • **False Negative (Missing a subscriber who leaves)**: **INR 1,200** (lost revenue)<br>• **False Positive (Offering a deal to a subscriber who would stay)**: **INR 300** (needless retention discount) |

## Class Balance
- **Total Subscribers**: 2,400
- **Churned Subscribers**: 514 (21.42%)
- **Non-Churned Subscribers**: 1,886 (78.58%)
