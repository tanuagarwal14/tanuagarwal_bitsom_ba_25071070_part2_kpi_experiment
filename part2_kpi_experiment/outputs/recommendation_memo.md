# Task 8: Guardrail Metrics Analysis

## Purpose

The Treatment group showed a statistically significant improvement in the Paid Conversion Rate (6.99% compared to 3.17% in the Control group). However, the launch decision should not be based on the primary metric alone. Additional guardrail metrics were reviewed to identify any potential risks associated with the new onboarding experience.

---

## Guardrail Metric 1: Refund Rate

| Metric      | Control | Treatment |                  Change |
| ----------- | ------: | --------: | ----------------------: |
| Refund Rate |   0.00% |     0.42% | +0.42 percentage points |

**Finding:** The Refund Rate increased slightly in the Treatment group.

**Risk Assessment:** Although the refund rate increased, the overall percentage remains low. It does not appear to be a major concern but should continue to be monitored after implementation.

---

## Guardrail Metric 2: Support Ticket Rate

| Metric              | Control | Treatment |                  Change |
| ------------------- | ------: | --------: | ----------------------: |
| Support Ticket Rate |   9.24% |    16.08% | +6.84 percentage points |

**Finding:** A higher percentage of users in the Treatment group raised support tickets compared to the Control group.

**Risk Assessment:** This is the main risk identified during the experiment. The increase suggests that some users may have experienced difficulties or needed additional support while using the new onboarding experience. It would be useful to review the onboarding flow and identify areas where clearer guidance or help resources could improve the user experience.

---

## Guardrail Metric 3: Average Engagement Score

| Metric                   | Control | Treatment | Change |
| ------------------------ | ------: | --------: | -----: |
| Average Engagement Score |   57.03 |     62.93 |  +5.90 |

**Finding:** Users in the Treatment group recorded a higher average engagement score.

**Risk Assessment:** This is a positive outcome. Higher engagement indicates that users interacted more with the product after completing the onboarding process.

---

## Guardrail Metric 4: Average Days to Convert

| Metric                  |   Control | Treatment |     Change |
| ----------------------- | --------: | --------: | ---------: |
| Average Days to Convert | 8.86 days | 6.40 days | -2.46 days |

**Finding:** Users in the Treatment group converted to paid subscriptions faster than users in the Control group.

**Risk Assessment:** This is another positive outcome because a shorter conversion time allows the business to generate revenue sooner and suggests that the new onboarding experience is more effective.

---

## Overall Guardrail Assessment

The guardrail metrics provide a broader view of the experiment beyond the Paid Conversion Rate. The Treatment group showed stronger engagement, faster conversion, and maintained a low Refund Rate. The only noticeable concern is the increase in the Support Ticket Rate, which indicates that some users may have required additional assistance during onboarding.

Overall, the guardrail analysis suggests that the Treatment group performed well across most business metrics. While the increase in support tickets should be monitored and investigated further, the results do not indicate any major issue that would prevent the treatment from being considered in the final recommendation.


----------------


# Task 9: Recommendation Memo

## Executive Summary

This experiment compared the existing onboarding experience (Control) with the new onboarding campaign (Treatment) to determine whether the new experience should be launched to all users. Based on the analysis, the Treatment group performed better on the primary business metric and showed positive results across most supporting metrics. Although the Support Ticket Rate increased, the overall results suggest that the new onboarding experience is more effective.

---

## North Star Metric

The North Star Metric for this experiment is **Paid Conversion Rate**.

This metric was selected because it directly measures the percentage of users who become paying customers. Improving this metric supports business growth by increasing the number of subscriptions.

---

## KPI Tree Summary

The KPI tree shows how the Paid Conversion Rate is influenced by different stages of the user journey.

The main drivers include:
- Landing Page Visit Rate
- Trial Start Rate
- Onboarding Completion Rate

Guardrail metrics such as Refund Rate, Support Ticket Rate, Engagement Score, and Days to Convert were also reviewed to ensure that improvements in conversion did not negatively affect the overall user experience.

---

## Experiment Results

The Treatment group outperformed the Control group across several important metrics.

- Paid Conversion Rate increased from **3.17%** to **6.99%**.
- Average Revenue per User increased from **51.75** to **53.88**.
- Average Engagement Score increased from **57.03** to **62.93**.
- Average Days to Convert decreased from **8.86 days** to **6.40 days**.

These results suggest that the new onboarding experience helped users become paying customers more effectively.

---

## Hypothesis Test Interpretation

A one-tailed Two-Sample t-Test Assuming Unequal Variances was performed to compare the Paid Conversion Rate between the two groups.

The p-value obtained from the test was **0.00053**, which is lower than the significance level of **0.05**.

Therefore, the null hypothesis was rejected. This indicates that the Treatment group achieved a statistically significant improvement in Paid Conversion Rate compared to the Control group.

---

## Guardrail Analysis

The guardrail metrics were reviewed to identify any potential risks.

The Treatment group showed improvements in user engagement, revenue generation, and conversion speed. The Refund Rate increased slightly but remained low throughout the experiment.

The Support Ticket Rate increased from **9.24%** to **16.08%**, making it the main area of concern. This suggests that some users required additional assistance while using the new onboarding experience. Although this does not outweigh the positive results, it should be monitored after implementation.

---

## Segment-Level Insight

The Treatment group generally performed better across different user segments, including Region, Device Type, Traffic Source, and Plan Type. The improvement in Paid Conversion Rate was observed across multiple segments, indicating that the treatment was effective for a broad range of users rather than a single group.

---

## Final Recommendation

**Recommendation: Launch (with monitoring)**

The new onboarding experience should be launched to all users because the statistically significant improvement in Paid Conversion Rate (6.99% vs 3.17%) and positive results in engagement and conversion speed outweigh the increased support ticket volume.

The Support Ticket Rate increase from 9.24% to 16.08% indicates that some users need additional guidance. This should be addressed post-launch through improved documentation or tutorials, but it is not a reason to delay launch.

---

## Risks and Limitations

The experiment was conducted using the available dataset, and the analysis was based on the recorded user behaviour during the test period.

The increase in the Support Ticket Rate suggests that some users may require additional guidance during onboarding. This should continue to be monitored after launch.

In addition, future experiments could evaluate the long-term impact of the onboarding experience on customer retention and subscription renewal.

---

## Next Steps

- Launch the new onboarding experience for all users.
- Monitor the Support Ticket Rate and Refund Rate after launch.
- Collect user feedback to identify areas where the onboarding experience can be improved.
- Continue tracking the Paid Conversion Rate and other key business metrics to measure long-term performance.