# altdata-panel-gmv-estimator
End-to-end alternative data pipeline using PySpark, Spark SQL, and Gemini to estimate e-commerce GMV and correct panel expansion bias.

# Alternative Data Pipeline: Estimating GMV & Controlling Panel Bias (PySpark + Gemini)

## Overview
End-to-end data product prototype for alternative data & institutional investment analytics: processing **42.4M+ raw e-commerce events** in **PySpark**, normalizing messy merchant strings via an **LLM + confidence guardrail**, enforcing automated **Data QA checks**, and separating true cohort growth from **panel expansion bias**.

## Key Findings (Oct 2019 Sample: 647,951 Valid Purchases)
- **Raw Panel GMV:** Grew from **$80.94M** (138,031 active users in P1: Oct 1–15) to **$120.35M** (202,898 active users in P2: Oct 16–31), showing a **+48.68%** jump.
- **Constant Cohort GMV (Joined Oct 1):** Grew from **$80.94M** (138,031 users) to **$86.46M** (145,683 users), showing a **+6.82%** increase.
- **Takeaway:** Relying on raw panel totals without cohort controls overstates P2 GMV growth by **+41.86 percentage points** due to sample expansion.

![Panel Bias Comparison](panel_bias_comparison.png)

## Pipeline Architecture & QA
1. **Scale & Storage (`PySpark` + `Parquet`):** Filtered valid purchases (`price > 0`) from 42,448,764 raw records and persisted processed datasets in Parquet.
2. **AI Normalization with Guardrails (`Gemini`):** Standardized distinct brand strings into structured records (`clean_brand`, `confidence`) and flagged items below the `0.85` confidence threshold (`39/40` auto-approved in sample run).
3. **Automated Data QA:** Enforced zero invalid prices (`price <= 0` or null) and zero inconsistent dates (`panel_join_date > event_date`), failing fast via assertions when violated.
4. **Panel Methodology (`Spark SQL`):** Compared raw period aggregations against a constant-entry cohort (`panel_join_date = 2019-10-01`) to avoid misleading investor signals.

## Limitations & Trade-Offs
- Synthetic `panel_join_date` assignment and brand noise injection were simulated to model panel growth and dirty receipt strings on public REES46 e-commerce data.
- Single-month (`2019-Oct`) window illustrates within-month cohort dynamics; multi-month/YoY analysis is the natural next extension.
