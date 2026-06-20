# Hypothesis Test Notes — Campaign Onboarding & Activation Experiment

## 1. Metric Being Tested

**Primary Metric: Paid Conversion Rate**  
(Users who converted to a paid plan / Total users in group)

**Reason for choosing this metric:**  
Paid Conversion Rate is the North Star metric for this experiment. The campaign was designed to increase the percentage of users who move from free/trial access to a paid subscription. All other funnel metrics (landing page visits, trial starts, onboarding completions) are intermediate steps that only matter if they ultimately produce paying customers. The launch decision hinges entirely on whether the treatment meaningfully improves this metric.

---

## 2. Hypotheses

**Null Hypothesis (H0):**  
The paid conversion rate in the Treatment group is equal to the paid conversion rate in the Control group. Any observed difference is due to random chance.

> H0: p_treatment = p_control

**Alternate Hypothesis (H1):**  
The paid conversion rate in the Treatment group is greater than the paid conversion rate in the Control group.

> H1: p_treatment > p_control

---

## 3. Test Type

**Test:** Chi-Square Test of Independence  
**Direction:** One-tailed (right-tailed)

**Reason:** Both variables are binary (Control/Treatment; Converted/Not Converted), making Chi-Square appropriate. A one-tailed test is used because the business question is directional — we want to know if the treatment is *better*, not just *different*.

---

## 4. Significance Level

**Alpha (alpha) = 0.05**  
Standard threshold. A 5% false positive rate is acceptable for this business decision. We are not in a life-or-safety critical domain, so 0.05 is appropriate.

---

## 5. Test Inputs

| Input | Control | Treatment |
|-------|---------|-----------|
| Total Users (n) | 690 | 710 |
| Converted Users | 22 | 50 |
| Conversion Rate | 3.19% | 7.04% |

**Contingency Table:**

|  | Converted | Not Converted |
|--|-----------|---------------|
| Control | 22 | 668 |
| Treatment | 50 | 660 |

---

## 6. Test Output

| Result | Value |
|--------|-------|
| Chi-Square Statistic | 9.9698 |
| Degrees of Freedom | 1 |
| P-Value (two-tailed) | 0.001672 |
| P-Value (one-tailed) | 0.000836 |
| Critical Value (alpha=0.05, df=1) | 3.8415 |

**Chi-Square Statistic (9.97) > Critical Value (3.84)**  
**P-Value (0.0017) < Significance Level (0.05)**

---

## 7. Decision Rule

If p-value < alpha (0.05), reject H0.  
If Chi-Square statistic > critical value (3.84), reject H0.

Both conditions are met. **We reject H0.**

---

## 8. Interpretation

There is statistically significant evidence that the Treatment group has a higher paid conversion rate than the Control group (7.04% vs 3.19%, a 120.9% relative lift). The probability of observing this difference by chance is only 0.17%, well below the 5% threshold.

**In business terms:**  
The new campaign onboarding experience meaningfully improves the likelihood that users convert to paid plans. This is not random fluctuation — it is a real, attributable effect.

**However, statistical significance alone does not mean we should launch.** The hypothesis test answers "Is this real?" not "Is this wise?" Guardrail metrics reveal that support ticket rates spiked +67.7% in the Treatment group, and revenue per converted user dropped by 52.7%. These factors must be weighed before making a final recommendation.

---

## 9. Additional Tests Performed

### Engagement Score (T-Test, Independent Samples)
- Control mean: 57.03 | Treatment mean: 62.94
- P-value: < 0.0001 — Highly significant
- Treatment users are significantly more engaged.

### Support Ticket Rate (Chi-Square)
- Control: 14.78% | Treatment: 24.79%
- P-value: < 0.001 — Highly significant
- Treatment group raises significantly more support tickets — GUARDRAIL CONCERN.

### Landing Page Visit Rate (Chi-Square)
- Control: 63.62% | Treatment: 72.39%
- P-value: < 0.001 — Significant
- Treatment successfully drives more users into the funnel.

### Onboarding Completion Rate (Chi-Square)
- Control: 15.65% | Treatment: 21.13%
- P-value: < 0.01 — Significant
- Treatment improves onboarding completion by 35%.

### Days to Convert (T-Test)
- Control mean: 8.86 days | Treatment mean: 6.40 days
- Treatment converts users ~2.5 days faster — positive signal.
