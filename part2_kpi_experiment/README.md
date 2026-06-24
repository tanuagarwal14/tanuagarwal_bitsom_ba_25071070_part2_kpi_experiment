# Part 2: KPI Framework, Business Experiment Analysis & Decision Recommendation

## Task 1: Business Problem Statement

The purpose of this experiment is to determine whether the new onboarding and activation campaign should be launched to all users or if the company should continue with the existing onboarding experience.

This decision will impact the product team, marketing team, business leadership, and both current and future users of the subscription-based digital product.

The main metric expected to improve is the **Paid Conversion Rate**, as the objective of the new onboarding experience is to convert more users into paying customers. Early user engagement can also be considered as an important supporting metric because it reflects how effectively users interact with the product during the initial stages of their journey.

While evaluating the experiment, it is important to monitor risks such as higher refund requests, increased support tickets, lower engagement scores, longer conversion times, and poor performance across different user segments. An improvement in conversion alone is not enough if it negatively affects the overall user experience or business performance.

Before making a final recommendation, the company should analyze the experiment data using KPI analysis, hypothesis testing, guardrail metrics, and segment-level comparisons. The recommendation should be based on the results of the experiment and should clearly show whether the treatment performs better than the control group without creating additional business risks.

-------

## Task 2: North Star Metric

### Selected North Star Metric

**North Star Metric:** Paid Conversion Rate

The Paid Conversion Rate has been selected as the North Star metric because the main objective of this experiment is to determine whether the new onboarding and activation campaign helps convert more users into paying customers. Since the company operates on a subscription-based business model, increasing the number of paid users has a direct impact on business success.

Other metrics such as Landing Page Visit Rate, Trial Start Rate, Onboarding Completion Rate, Revenue per User, Engagement Score, Refund Rate, and Support Ticket Rate are important, but they are supporting metrics. These metrics help explain *why* the Paid Conversion Rate increased or decreased and whether the improvement is sustainable. They provide additional context but do not directly represent the primary goal of the experiment.

The Paid Conversion Rate is closely connected to business growth because a higher percentage of paying customers can increase subscription revenue and improve the overall performance of the business. A successful onboarding experience should encourage more users to complete the journey from signup to becoming paying customers.

However, this metric should not be optimized without considering other business metrics. For example, a higher Paid Conversion Rate may not be beneficial if it also results in more refund requests, lower user engagement, higher support tickets, or poor performance for certain user segments. For this reason, guardrail metrics should always be evaluated before making the final recommendation.

---------

## Task 4: Data Cleaning and Preparation

Before analyzing the experiment results, the dataset was checked for any data quality issues.

| Data Quality Check | Result | Action Taken |
|--------------------|--------|--------------|
| Missing Values | device_type: 18 (1.3%), traffic_source: 24 (1.7%), days_to_convert: 1336 (94.9%), engagement_score: 14 (1.0%), all other columns: 0 | The missing values were left as they are because no data was changed before the analysis. |
| Group Counts | Control: 693, Treatment: 715, Total: 1408 | The group counts were checked and both groups were used for comparison. |
| Duplicate User IDs | Total rows: 1408, Unique User IDs: 1400, Duplicate User IDs: 8 | No records were removed. |
| Invalid Binary Values | All binary columns contain only valid values (0 or 1). | No issues were found. |
| Revenue Outliers | Minimum revenue: $0.00, Maximum revenue: $8,610.72, Potential outliers identified: 27 | The outliers were kept in the dataset. |
| Segment Distribution | Region distribution was checked for both the Control and Treatment groups. | The distribution was reviewed before continuing with the analysis. |


---------


# Part 2: KPI Framework, Business Experiment Analysis & Decision Recommendation (Overall description of what all is covered in this Part)

## Business Context

The company runs a subscription-based digital product. They launched a new onboarding and activation campaign to see if it would help more users convert to paid subscriptions. The main question was: should this new experience be rolled out to everyone, or stick with the existing onboarding?

Two groups were tested:
- Control group: existing onboarding (693 users)
- Treatment group: new campaign (715 users)

The experiment needed to show whether the new experience was actually better, while also checking that it didn't create other problems like more refunds or support issues.

---

## Dataset Description

The dataset contains 1,408 user records across two experiment groups. Each record includes:
- User signup and conversion information
- Device type and traffic source
- Onboarding completion status
- Revenue generated in first 30 days
- Support tickets and refund requests
- Engagement scores

Data was checked for missing values, duplicates, and outliers. Some columns had expected missing values (like days_to_convert which only applies to converted users). No records were removed during cleaning.

---

## North Star Metric

**Paid Conversion Rate** was selected as the main success metric.

This measures what percentage of users convert to paying customers. Since the company's business depends on subscriptions, improving this directly impacts revenue and growth. Other metrics like engagement and support tickets are important for context, but conversion rate is the primary goal.

---

## KPI Tree Summary

The KPI Tree was built around the North Star Metric (Paid Conversion Rate). It shows how user acquisition, activation, and revenue performance contribute to paid conversion. Guardrail metrics such as Refund Rate, Support Ticket Rate, and Engagement Score were also included to ensure that improvements in conversion did not negatively affect the user experience.

---

## Experiment Analysis Approach

The experiment compared Control vs Treatment across multiple metrics:

1. **Primary metric:** Paid Conversion Rate
2. **Supporting metrics:** Revenue per user, days to convert, engagement
3. **Guardrail metrics:** Refund rate, support tickets
4. **Segments:** Analyzed by region and device type

Data was checked for quality issues before analysis. All records were retained (no deletion) but flagged where needed.

---

## Hypothesis Test Summary

A two-sample t-test was used to compare conversion rates.

**Test Setup:**
- Null hypothesis: No difference between Control and Treatment
- Alternative hypothesis: Treatment has higher conversion
- Significance level: 0.05 (5%)

**Results:**
- Control conversion: 3.17%
- Treatment conversion: 6.99%
- p-value: 0.00053 (much less than 0.05)

**Conclusion:** The null hypothesis was rejected. Treatment had a statistically significant improvement in conversion.

---

## Guardrail Metrics Considered

Four guardrail metrics were reviewed to ensure the improvement didn't create problems:

| Metric | Control | Treatment | Assessment |
|--------|---------|-----------|------------|
| Refund Rate | 0.00% | 0.42% | Low risk - still very low |
| Support Ticket Rate | 9.24% | 16.08% | Moderate risk - users needed more help |
| Engagement Score | 57.03 | 62.93 | Positive - users more engaged |
| Days to Convert | 8.86 days | 6.40 days | Positive - faster conversion |

The increased support tickets are the main concern as it suggests that some users may have required additional assistance during onboarding. But this doesn't outweigh the benefits.

---

## Final Recommendation

**Launch (with monitoring)**

The new onboarding should be launched to all users because:
- Conversion improved significantly (3.17% → 6.99%, statistically proven)
- Users are more engaged with the product
- Conversion happens faster
- Refund rate stayed low

The Support Ticket Rate increase (9.24% → 16.08%) means some users need more guidance. This should be fixed after launch with better documentation or tutorials, but it's not a reason to delay.

---

## Assumptions and Limitations

**Assumptions:**
- The analysis is based on the provided dataset.
- The dataset accurately represents the experiment results.
- Support ticket rate is a good indicator of onboarding difficulty
- No additional business information was available.

**Limitations:**
- We can't see how users perform over a longer period (retention, churn)
- The experiment was time-limited; patterns might change seasonally
- We don't know why support tickets increased (unclear instructions? Too many steps?)
- Some data was missing (days_to_convert only for converted users, engagement scores for 14 users)
- We have not removed the exact duplicates, hence there may be a slight variation in the values when compared to the data without the duplicates.

---

## Screenshots Included

- **summary_metrics.png:** Control vs Treatment comparison table
- **hypothesis_test_output.png:** T-test results and p-value
- **kpi_tree_preview.png:** Visual diagram of the KPI tree

---

## Files in This Repository

- `data/campaign_experiment_data.xlsx` - Original dataset
- `analysis/experiment_analysis.xlsx` - Data cleaning checks
- `analysis/hypothesis_test_notes.md` - Test setup and interpretation 
- `outputs/experiment_summary.xlsx` - Summary tables and segment analysis
- `outputs/kpi_tree.png` - KPI tree diagram
- `outputs/recommendation_memo.md` - Full recommendation memo and Guardrail metrics review
- `screenshots/` - Evidence screenshots