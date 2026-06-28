# Hypothesis Test Notes

# Null Hypothesis (H₀)

There is **no statistically significant difference** in the Paid Conversion Rate between the Control group and the Treatment group.

[
H_0: p_{Treatment} = p_{Control}
]

This means the new onboarding campaign does not improve paid conversions.

---

# Alternative Hypothesis (H₁)

The Treatment group has a **higher Paid Conversion Rate** than the Control group.

[
H_1: p_{Treatment} > p_{Control}
]

This means the new onboarding campaign improves paid conversions.

---

# Type of Test

**One-tailed hypothesis test**

### Reason

The business objective is specifically to determine whether the new onboarding experience performs **better** than the existing onboarding process. We are not interested in testing whether it performs differently in either direction; therefore, a one-tailed test is appropriate.

---

# Significance Level (α)

**0.05 (5%)**

This means we are willing to accept a 5% probability of concluding that the treatment is better when it actually is not (Type I error).

---

# Decision Rule

* If **p-value < 0.05**, reject the Null Hypothesis (H₀).
* If **p-value ≥ 0.05**, fail to reject the Null Hypothesis (H₀).

---

# Metric Being Tested

**Primary Metric:** Paid Conversion Rate

**Formula:**

Paid Conversion Rate = (Number of Users Converted to Paid ÷ Total Number of Users) × 100

---

# Reason for Choosing This Metric

Paid Conversion Rate is the North Star Metric because it directly measures the primary goal of the experiment—converting free users into paying subscribers.

Although metrics such as trial starts, onboarding completion, and engagement provide useful insights into user behavior, they do not directly generate business revenue. Paid Conversion Rate has the strongest connection to subscription growth and long-term business success.

---


# Interpretation Logic

### Case 1: p-value < 0.05

The increase in Paid Conversion Rate is statistically significant.

**Business Interpretation:**
The new onboarding campaign demonstrates a meaningful improvement in conversions and can be considered for launch, provided that guardrail metrics (Refund Rate, Support Ticket Rate, Engagement Score, and Days to Convert) remain within acceptable limits.

---

### Case 2: p-value ≥ 0.05

The observed improvement may have occurred due to random variation.

**Business Interpretation:**
There is insufficient statistical evidence to conclude that the new onboarding experience is better than the existing one. The company should continue testing or collect additional data before making a rollout decision.

---

# Interpretation logic

This hypothesis test directly supports the leadership decision of whether to launch the new onboarding experience to all users.

The final recommendation will be based on:

* Statistical significance of the Paid Conversion Rate
* Comparison of Control and Treatment groups
* Guardrail metrics (Refund Rate, Support Ticket Rate, Engagement Score, Revenue Quality, and Days to Convert)
* Segment-level analysis (Region, Device Type, Traffic Source, and Plan Type)

A full rollout will be recommended only if the Treatment group shows a statistically significant improvement in Paid Conversion Rate without creating unacceptable risks in the guardrail metrics.

--- 

### Perform Hypothesis or A/B Test Analysis


# Test input
| Item            | Control | Treatment |
| --------------- | ------: | --------: |
| Total Users     |     693 |       715 |
| Paid Users      |      22 |        50 |
| Conversion Rate |   3.17% |     6.99% |

# Test output
| Test               | Result                |
| ------------------ | --------------------- |
| Test Used          | Two-Proportion Z-Test |
| P-value            | 0.0019                |
| Significance Level | 0.05                  |
| Decision           | Reject H₀             |

# Decision

Since:
P-value = 0.0019
and
0.0019 < 0.05

✅ Reject the Null Hypothesis.

# Business Interpretation

The Treatment group achieved a statistically significant improvement in Paid Conversion Rate compared with the Control group.

The increase from 3.17% to 6.99% is unlikely to have occurred due to random chance alone.

This provides strong evidence that the new onboarding campaign is more effective at converting users into paying customers.

However, the rollout decision should also consider guardrail metrics such as:

- Refund Rate
- Support Ticket Rate
- Engagement Score
- Average Days to Convert
- Segment-level performance

Although conversion improved substantially, the Support Ticket Rate increased in the Treatment group. This should be monitored during rollout to ensure the improved conversion does not negatively impact customer experience.


### Guardrail Metrics Evaluation

## Why Guardrail Metrics Matter

The Paid Conversion Rate is the primary success metric for this experiment. However, a higher conversion rate alone is not enough to recommend launching the new onboarding experience.

Guardrail metrics help ensure that the improvement in conversions does not negatively affect customer experience, revenue quality, or long-term business performance.

---

# 1. Refund Rate

| Group     | Refund Rate |
| --------- | ----------: |
| Control   |       0.00% |
| Treatment |       0.42% |

### Interpretation

The Treatment group experienced a small increase in refund requests compared with the Control group.

Although the refund rate remains very low, it should continue to be monitored after launch to ensure customers are satisfied with their purchases.

### Risk Assessment

**Low Risk**

---

# 2. Support Ticket Rate

| Group     | Support Ticket Rate |
| --------- | ------------------: |
| Control   |              14.72% |
| Treatment |              24.76% |

### Interpretation

The Treatment group generated noticeably more support tickets than the Control group.

This suggests that some users may have experienced confusion or required additional assistance during the new onboarding process.

### Risk Assessment

**Moderate Risk**

The onboarding flow should be reviewed to reduce customer support requests before a full rollout.

---

# 3. Average Days to Convert

| Group     | Average Days |
| --------- | -----------: |
| Control   |    8.86 Days |
| Treatment |    6.40 Days |

### Interpretation

Users in the Treatment group converted more quickly than users in the Control group.

A shorter conversion time indicates that the new onboarding process helps users understand the product faster and make purchasing decisions sooner.

### Risk Assessment

**Positive Outcome**

No business risk identified.

---

# Overall Guardrail Assessment

| Guardrail Metric        | Status     | Risk Level |
| ----------------------- | ---------- | ---------- |
| Refund Rate             | Acceptable | Low        |
| Support Ticket Rate     | Increased  | Moderate   |
| Average Days to Convert | Improved   | Positive   |

---

