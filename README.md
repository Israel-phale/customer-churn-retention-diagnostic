# Customer Churn & Retention Risk Predictor

<a href="https://www.agensi.io/skills/customer-churn-retention-risk-predictor" target="_blank" rel="noopener" style="display:inline-flex;align-items:center;gap:8px;padding:8px 14px;border-radius:9999px;background:#1f6feb;color:#fff;font-family:system-ui,-apple-system,Segoe UI,Roboto,sans-serif;font-size:14px;text-decoration:none;line-height:1;border:1px solid #1a5fcc"><span style="font-weight:600">Customer Churn &amp; Retention Risk Predictor</span><span style="opacity:.85">on Agensi</span></a>

A deterministic, privacy-first customer churn diagnostic and retention ROI ranker packaged as a universal `SKILL.md` AI agent skill (compatible with Claude Code, Cursor, Codex CLI, and Gemini CLI).

**Live Marketplace Skill:** [Customer Churn & Retention Risk Predictor on Agensi](https://www.agensi.io/skills/customer-churn-retention-risk-predictor)

## Overview
Most churn workflows stop at uncalibrated risk scores, causing businesses to waste retention discounts on customers who were never going to leave—or cannot be saved. This pipeline audits customer CSV exports locally, calibrates churn probabilities, and ranks active accounts strictly by **Expected Net Savings**:

`Expected Net Savings = (P(churn) × 12-Month Value × Save Rate) − Offer Cost`

## Key Engineering Features
- **Automated Schema Mapping:** Normalizes common CRM, Stripe, and e-commerce column aliases (`customer_id`, `tenure_months`, `monthly_spend`, `total_spend`, `churned`) with zero manual renaming.
- **Calibrated Probability Modeling:** Uses a `ColumnTransformer` preprocessing pipeline with sigmoid probability calibration (`CalibratedClassifierCV`) so expected dollar savings reflect realistic attrition odds.
- **Small-Dataset RFM Fallback:** Automatically switches to a calibrated Recency-Frequency-Monetary heuristic when datasets have fewer than 100 rows or fewer than 15 historical churn events.
- **Privacy-First Local Execution:** Processes customer records locally via CLI so sensitive PII never enters the LLM context window.

## Sample Output & Benchmark Results
Evaluated on a 500-customer subscription dataset (337 active accounts, 163 historical churns):
- **Validation Performance:** `ROC-AUC: 0.8113` | `Brier Score: 0.1623`
- **Targeting Efficiency:** **3.28x lift** in expected net savings when targeting the Top 10% at-risk cohort ($5,881.36) versus random outreach ($1,792.58) at a $15 offer cost and 25% save rate.

| Targeting Strategy | Cohort Size | Expected Net Savings | Efficiency Lift |
| :--- | :--- | :--- | :--- |
| **Targeted Top 10% At-Risk** | 34 customers | **$5,881.36** | **3.28x Lift** |
| Random 10% Outreach | 34 customers | $1,792.58 | 1.00x Baseline |

## Open-Source Code Reference
To inspect my end-to-end Python implementation of calibrated churn modeling, SHAP feature attribution, and expected-value retention scoring, view my open-source repository: [Telco Customer Churn & Retention Engine](https://github.com/Israel-phale/telco-churn).
