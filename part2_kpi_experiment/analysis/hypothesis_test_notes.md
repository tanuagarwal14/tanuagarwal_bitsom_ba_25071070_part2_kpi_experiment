# Task 6: Hypothesis Test Notes

## Business Decision

The purpose of this experiment is to determine whether the new onboarding experience should be launched to all users based on its impact on the Paid Conversion Rate.

---

## Primary Metric Being Tested

**Paid Conversion Rate**

Formula:

Paid Conversion Rate = Converted Users / Total Users

This metric was selected because it directly measures how many users become paying customers. It is also the North Star Metric selected for this experiment.

---

## Null Hypothesis (H₀)

There is no significant difference in the Paid Conversion Rate between the Control group and the Treatment group.

H₀: Paid Conversion Rate (Treatment) = Paid Conversion Rate (Control)

---

## Alternative Hypothesis (H₁)

The Treatment group has a higher Paid Conversion Rate than the Control group.

H₁: Paid Conversion Rate (Treatment) > Paid Conversion Rate (Control)

---

## Type of Test

One-tailed hypothesis test.

A one-tailed test was chosen because the objective is to determine whether the new onboarding experience performs better than the existing one.

---

## Significance Level

A significance level of **0.05** was used for this analysis.

---

## Statistical Method

A **Two-Sample t-Test Assuming Unequal Variances** was performed to compare the Paid Conversion Rate between the Control and Treatment groups.

---

## Decision Rule

- If the p-value is less than 0.05, reject the null hypothesis.
- If the p-value is greater than or equal to 0.05, fail to reject the null hypothesis.

---

## Business Interpretation

If the null hypothesis is rejected, it means the Treatment group has a significantly higher Paid Conversion Rate than the Control group. If the null hypothesis is not rejected, there is not enough statistical evidence to conclude that the new onboarding experience performs better.

The final recommendation will also consider the guardrail metrics before deciding whether the treatment should be launched to all users.

--------------------

# Task 7: Hypothesis Test Results

## Test Inputs

- Metric Tested: Paid Conversion Rate
- Control Group Size: 693 users
- Treatment Group Size: 715 users
- Test Type: One-tailed Two-Sample t-Test Assuming Unequal Variances
- Significance Level (α): 0.05

---

## Test Output

| Measure | Value |
|---------|------:|
| Control Mean Conversion Rate | 0.0317 (3.17%) |
| Treatment Mean Conversion Rate | 0.0699 (6.99%) |
| t Statistic | -3.2801 |
| One-tailed p-value | 0.00053 |

---

## Decision Rule

Reject the null hypothesis if the p-value is less than 0.05.

---

## Result

The p-value (0.00053) is lower than the significance level of 0.05. Therefore, the null hypothesis is rejected.

---

## Business Interpretation

The Treatment group achieved a significantly higher Paid Conversion Rate than the Control group. The conversion rate increased from **3.17%** in the Control group to **6.99%** in the Treatment group.

This indicates that the new onboarding experience improved user conversion. However, the final recommendation should also consider the guardrail metrics, including Refund Rate, Support Ticket Rate, Average Revenue per User, Engagement Score, and Average Days to Convert, before deciding whether the treatment should be launched to all users.