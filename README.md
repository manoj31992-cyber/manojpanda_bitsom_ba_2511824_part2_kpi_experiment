# Campaign KPI Experiment Analysis

## Repository: studentname_studentid_part2_kpi_experiment

---

## Business Context

A subscription-based digital product company launched a new onboarding and activation campaign with the goal of improving user conversion and early engagement. Users were randomly split into two groups:

- **Control Group:** Existing onboarding experience
- **Treatment Group:** New campaign-driven onboarding experience

**Business Problem Statement:**

Leadership needs to decide whether to roll out the Treatment (new campaign) to all users. The decision directly impacts revenue growth for the subscription business. The primary metric that must improve is **Paid Conversion Rate** (the percentage of users who convert from free/trial to a paid plan). Key risks to monitor include support ticket spike (indicating user friction), revenue quality decline, and segment-level variation. The evidence required before recommending a full launch includes: statistically significant improvement in paid conversion rate, stable or improving guardrail metrics, and consistent segment-level performance.

---

## Dataset Description

**File:** `data/campaign_experiment_data.xlsx`  
**Rows:** 1,408 (1,400 after deduplication)  
**Columns:** 16

| Column | Type | Description |
|--------|------|-------------|
| user_id | String | Unique user identifier |
| signup_date | Date | User signup date (Jan–May 2025) |
| experiment_group | String | Control or Treatment |
| region | String | North, South, East, West |
| device_type | String | Mobile, Desktop, Tablet |
| traffic_source | String | Organic, Paid Search, Social, Referral, Email |
| plan_type | String | Free, Basic, Premium |
| visited_landing_page | Binary (0/1) | Whether user visited landing page |
| started_trial | Binary (0/1) | Whether user started a trial |
| completed_onboarding | Binary (0/1) | Whether user completed onboarding |
| converted_to_paid | Binary (0/1) | Whether user converted to paid (North Star) |
| revenue_30d | Float | Revenue generated in 30 days |
| support_tickets_30d | Integer | Number of support tickets raised |
| refund_requested | Binary (0/1) | Whether user requested a refund |
| days_to_convert | Float | Days from signup to paid conversion (null if not converted) |
| engagement_score | Float | Engagement score (0–100) |

---

## North Star Metric Selected

**Paid Conversion Rate** — the percentage of users who convert from free/trial to a paid plan.

This metric directly measures the experiment's primary objective: whether the new campaign converts more users into paying customers. All other funnel metrics are intermediate drivers. Paid conversion rate connects most directly to subscription revenue and business growth.

---

## KPI Tree Summary

The KPI tree (see `outputs/kpi_tree.png`) organizes the North Star into three primary drivers:

1. **Funnel Progression Efficiency** — Landing page visit rate, trial start rate, onboarding completion rate
2. **User Engagement & Activation** — Engagement score, days to convert, feature adoption
3. **Revenue Quality & Retention** — ARPU, revenue per converted user, refund rate

Four guardrail metrics protect against blind optimization: Refund Rate, Support Ticket Rate, Revenue per Converted User, and Segment-Level Conversion Decline.

---

## Experiment Analysis Approach

### Data Cleaning Steps (documented in `analysis/experiment_analysis.xlsx`)
- Removed 8 duplicate user_id records (kept first occurrence)
- Filled 18 missing device_type values with "Unknown"
- Filled 24 missing traffic_source values with "Unknown"
- Retained 14 missing engagement_score values as NaN (excluded from averages)
- Retained 1,336 null days_to_convert values (expected — only populated for converted users)
- Identified 3 revenue outliers (>$3,000) — retained as valid high-value users (likely Premium plan)
- Validated all binary columns (visited_landing_page, started_trial, converted_to_paid, etc.) — all valid

**Final dataset: 1,400 rows | Control: 690 | Treatment: 710**

---

## Hypothesis Test Summary

**Test:** Chi-Square Test of Independence  
**Metric:** Paid Conversion Rate  
**H0:** Conversion rate is equal across groups  
**H1:** Treatment conversion rate > Control conversion rate  
**Alpha:** 0.05  

**Result:**
- Chi-Square Statistic: 9.97
- P-Value: 0.0017
- **Decision: Reject H0 — Result is statistically significant**

The Treatment group's conversion rate (7.04%) is significantly higher than Control (3.19%). This is not due to chance.

See full details in `analysis/hypothesis_test_notes.md` and screenshot in `screenshots/hypothesis_test_output.png`.

---

## Guardrail Metrics Considered

| Guardrail | Control | Treatment | Risk |
|-----------|---------|-----------|------|
| Refund Rate | 0.00% | 0.42% | LOW |
| Support Ticket Rate | 14.78% | 24.79% | MEDIUM-HIGH |
| Revenue per Converted User | $1,630 | $770 | MEDIUM |
| Engagement Score | 57.0 | 62.9 | POSITIVE |

The support ticket spike (+67.7%) and revenue quality drop are the two primary guardrail concerns.

---

## Final Recommendation

**CONDITIONAL LAUNCH** — Deploy Treatment to high-performing segments (Mobile, Referral/Organic traffic, Free plan users, North/South regions) while investigating the support ticket spike and revenue quality issue. Do not launch to Social traffic. Validate LTV at 60–90 days before full rollout.

See full decision rationale in `outputs/recommendation_memo.md`.

---

## Assumptions and Limitations

- Users are assumed to be randomly assigned to groups (randomization validity assumed, not verified)
- Revenue figures are 30-day snapshots; LTV is not observable in this dataset
- Engagement score definition is not provided — assumed to be a composite product usage metric
- Seasonal effects (Jan–May 2025) may not generalize to H2 performance
- Social traffic anomaly (Treatment underperforms) is unexplained and flagged for follow-up

---

## Screenshots Included

| Screenshot | Contents |
|------------|----------|
| `screenshots/summary_metrics.png` | Control vs Treatment summary table with all key metrics |
| `screenshots/hypothesis_test_output.png` | Chi-Square test calculation, p-value, and distribution visualization |
| `screenshots/kpi_tree_preview.png` | KPI tree showing North Star, drivers, sub-drivers, and guardrails |

---

## File Structure

```
part2_kpi_experiment/
├── data/
│   └── campaign_experiment_data.xlsx
├── analysis/
│   ├── experiment_analysis.xlsx
│   └── hypothesis_test_notes.md
├── outputs/
│   ├── kpi_tree.png
│   ├── experiment_summary.xlsx
│   └── recommendation_memo.md
├── screenshots/
│   ├── summary_metrics.png
│   ├── hypothesis_test_output.png
│   └── kpi_tree_preview.png
└── README.md
```
