Business Analyst Assignment – Part 2

 Objective

This project analyzes the results of an A/B experiment conducted for a subscription-based digital product. The objective is to determine whether a new onboarding campaign (Treatment group) performs better than the existing onboarding experience (Control group) and should be launched to all users.



Business Problem

The company launched a new onboarding and activation campaign to improve user conversion and early engagement. Users were divided into two groups:

Control Group: Existing onboarding experience
Treatment Group: New onboarding experience

The business decision is whether the Treatment experience should be rolled out to all users based on experiment results.



 North Star Metric

Paid Conversion Rate

This metric measures the percentage of users who become paying customers. It directly reflects business growth and revenue generation.

 Supporting Metrics

 Landing Page Visit Rate
 Trial Start Rate
 Onboarding Completion Rate
 Average Revenue per User

 Guardrail Metrics

 Refund Rate
 Support Ticket Rate
 User Satisfaction



 Data Quality Checks

The following checks were completed before analysis:

 Checked missing values.
 Counted users in Control and Treatment groups.
 Identified duplicate User IDs using Conditional Formatting and COUNTIF.
 Verified binary columns contained only valid values (0 and 1).
 Reviewed revenue values for potential outliers.
 Compared segment distribution using Pivot Tables.



 Experiment Summary

The Treatment group showed improvement across multiple business metrics, including:

 Higher Landing Page Visit Rate
 Higher Trial Start Rate
 Higher Paid Conversion Rate
 Higher Average Revenue per User

A hypothesis test was performed to determine whether the improvement in Paid Conversion Rate was statistically significant.



 Recommendation

Based on the experiment analysis, the Treatment group performed better than the Control group on the primary business metric.

It is recommended to launch the new onboarding experience while continuing to monitor Refund Rate and Support Ticket Rate as guardrail metrics.


 Repository Structure


part2/
│
├── analysis/
│   ├── experiment_analysis.xlsx
│   └── hypothesis_test_notes.md
│
├── data/
│   └── campaign_experiment_data.xlsx
│
├── outputs/
│   ├── experiment_summary.xlsx
│   ├── recommendation_memo.md
│   └── kpi_tree.png
│
├── screenshots/
│   ├── summary_metrics.png
│   ├── hypothesis_test_output.png
│   └── kpi_tree_preview.png
│
└── README.md


 Tools Used

* Google Sheets
* Pivot Tables
* Conditional Formatting
* COUNTIF
* CHISQ.TEST
* GitHub


 Conclusion
The analysis indicates that the new onboarding campaign improves business performance. Based on the statistical evidence and improved conversion metrics, the Treatment experience is recommended for rollout while monitoring key guardrail metrics.
