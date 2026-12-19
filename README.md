
# Indian Health Insurance Claims & Billing Audit Dashboard

An end-to-end data cleaning, SQL validation, and Power BI analytics project auditing **8,000 raw Indian health insurance claims** (yielding **7,970 validated claims** and **30 quarantined policy-rule exceptions**). The pipeline masks exposed personal data, isolates billing anomalies before reporting, and explains the real drivers behind hospital costs and patient out-of-pocket deductions.

---

## Executive Summary & Key Metrics

| Metric | Verified Baseline (7,970 Valid Claims) |
| :--- | :--- |
| **Raw Claims Audited** | 8,000 unique `policy_id` rows (0 exact duplicates) |
| **Validated / Clean Claims** | 7,970 (`cleaned_claims.csv`) |
| **Quarantined Anomalies** | 30 — 0.38% (`flagged_anomalies.csv`) |
| **Total Billed Hospital Charges** | ₹96.62 Cr (₹96,62,26,145.30) |
| **Total Claim Payouts** | ₹96.18 Cr (₹96,17,74,949.98) |
| **Total Out-of-Pocket (OOP) Deductions** | ₹19.97 Cr (₹19,97,37,082.45) |
| **Average Claim Cost (Median)** | ₹1,20,674.40 (₹1,11,617.24) |
| **Average OOP % (Total Billed %)** | 20.65% row-by-row (20.67% total) |
| **Average OOP per Claim (Median)** | ₹25,061.11 (₹22,858.77) |
| **Average Sum Insured Utilization** | 16.76% |
| **Clean-Table Bill Math Mismatches** | 74 rows (₹1.74 Cr gap; ₹3,40,897.57 avg claim) |

* **High OOP burden:** Over **42.8%** of claims (3,415) leave patients paying more than ₹25,000 out of pocket, and **392 claims** exceed ₹50,000.
* **Data hygiene & privacy:** 0 missing values and 0 unmasked Aadhaar numbers in the cleaned dataset.

---

## Business Problems Addressed

1. **Wrong Bills & Money Leaks:** 30 raw claims break basic policy rules (22 exceed `sum_insured` by ₹37.75 lakh total; 8 contain negative expenses). Another 74 claims inside the cleaned table fail basic bill-reconciliation math—inflating the payout gap by **₹1.74 Cr** (₹1,73,67,933.38).
2. **High Hospital Bills Without Knowing Why:** With an average claim cost of ₹1,20,674.40, leadership needs to separate true cost drivers (hospital tier, health risks) from false alarms (state, age, room category, payment channel).
3. **Customers Paying Too Much Out of Pocket:** Insurance deducts ~20.67% of total hospital rupees billed across the dataset—meaning higher bills translate directly into heavier cash hits for patients.

---

## Tech Stack & Pipeline

* **Python (Pandas):** Simple, line-by-line cleaning and privacy script (no custom functions or heavy loops) outputting `cleaned_claims.csv` and `flagged_anomalies.csv`.
* **SQL Server:** Schema loading, metric reconciliation, and anomaly bucket validation.
* **Power BI Desktop (Power Query):** 2-page interactive dashboard covering all three business problems with slicers and an interactive Root Cause Analysis (RCA) drill-down tree.

---

## Data Cleaning, Privacy & Quarantine Rules

### Cleaning & Privacy Pipeline (`cleaned_claims.csv`)
* **Text standardization:** Trim whitespace; standardize `gender` variants to `Female` / `Male`; format `marital_status` in Title Case (`Divorced`, `Married`, `Single`, `Widowed`).
* **PII masking:** Mask all **770 exposed 12-digit Aadhaar numbers** in `aadhaar_masked` to `XXXX-XXXX-<last 4 digits>`. Only masked IDs are loaded into SQL Server and Power BI.
* **Currency & unit fixes:** Strip `₹` symbols and commas from `hospital_bill_amount` (1,128 rows) and `total_claim_amount` (1,118 rows). Convert 634 `"LPA"` strings in `annual_income_inr` to full INR (× 100,000).
* **Date parsing:** Convert `policy_start_date` (2018-01-01 to 2024-01-01) and `claim_date` (2018-03-02 to 2029-05-24) to proper date types.
* **Missing value imputation:** Fill numeric nulls (`annual_income_inr`, `bmi`, `stress_level_score` — 560 missing each, 7.0%) with column medians; fill binary flags (`has_diabetes`: 383 missing; `has_hypertension`: 391 missing) with integer `0`.
* **Daycare retention:** Retain **138 zero-day stay claims** (`length_of_stay == 0`) representing valid daycare/OPD treatments, filterable via an inpatient-only slicer.

### Exception Quarantine Rules (`flagged_anomalies.csv`)
* **Coverage limit breach:** `total_claim_amount > sum_insured` (**22 rows**, ₹37.75 lakh over policy limits).
* **Negative expense / deduction:** Any value `< 0` in `pre_hospitalization_expense`, `post_hospitalization_expense`, `non_payable_items`, `deductible_amount`, or `co_pay_amount` (**8 rows**).

---

## Calculated Fields & Audit Flags

| Field Name | Formula | Purpose |
| :--- | :--- | :--- |
| **Total Deductions (OOP)** | `non_payable_items + deductible_amount + co_pay_amount` | Rupee share paid by patient |
| **Out-of-Pocket %** | `(Total Deductions / hospital_bill_amount) × 100` | % of hospital bill cut from payout |
| **Sum Insured Utilization %** | `(total_claim_amount / sum_insured) × 100` | Policy limit used (16.76% avg) |
| **Health Risk Score** | `has_diabetes + has_hypertension + (if tobacco_usage ≠ 'none' then 1 else 0)` | Stacked risk count (0–3) |
| **Expected Claim** | `hospital_bill_amount + pre_hospitalization_expense + post_hospitalization_expense - Total Deductions` | Bill-reconciliation formula |
| **Math Gap** | `total_claim_amount - Expected Claim` | Detects over-billed or glitched claims |
| **Bill Math Status** | If `|Math Gap| > 5` → `"Math Mismatch"`, else `"Normal Bill"` | Isolates 74 clean-table mismatches |

---

## Key Findings & Root Cause Analysis (RCA)

### Primary Drivers
* **Hospital tier pricing (main operational driver):** `private_corporate` hospitals account for **50.46%** (4,022) of claims and average **₹1,40,257.31**—**86.1% higher** than `govt` (1,191 claims, ₹75,364.81 avg) and above `private_small` (2,757 claims, ₹1,11,679.56 avg)—even though stay length (3.96–3.99 days) and ICU days (0.98–1.00) are virtually identical across tiers.
* **Compounding health & lifestyle risks (underwriting driver):** Tobacco use (~₹1,34,725 smoking/chewing vs. ₹1,09,591 none), diabetes (₹1,34,337 vs. ₹1,17,143), and hypertension (₹1,33,650 vs. ₹1,16,292) stack sharply: **0 risks** (2,598 claims) average **₹1,01,904.84**, while **3 risks** (175 claims) average **₹1,68,550.74** (**+65.4%**).
* **Flat OOP %, rising rupee burden:** Deduction % stays almost constant by tier (20.63%–20.67%), split across **Co-Pay (61.2%, ₹12.22 Cr)**, **Non-Payables (24.3%, ₹4.86 Cr)**, and **Deductibles (14.5%, ₹2.90 Cr)**. Because the % is flat, corporate hospital patients absorb **₹29,163.43** OOP vs. **₹15,583.38** at government hospitals (**+87.1%**).
* **False alarms ruled out:** `state`, `policy_type`, `room_category`, `cashless_claim` (69.59% cashless vs. 30.41% reimbursement), `agent_channel`, and `age` show minimal difference in average claim cost.

### Outlier & Anomaly Separation (All 8,000 Raw Rows)

| Bucket | Count | Pattern / Example | Root Cause |
| :--- | :--- | :--- | :--- |
| **Multiplied Bill Errors** | 80 (71 clean + 9 flagged) | Claim jumps 2.04×–4.96× vs. bill math (e.g., `IND105031`: ₹1.14L → ₹5.13L; `IND102869`: ₹52.7k → ₹2.19L; `IND107569`: ₹3.56L → ₹13.30L on ₹3L limit) | Appears random (~1.0%) across tiers, channels, and years—missing math-check gate at intake |
| **₹5,000 Floor Glitch** | 11 (8 flagged + 3 clean) | `hospital_bill = ₹5,000` & `total_claim = ₹5,000`; all 8 flagged rows show all 5 sub-columns negative simultaneously | Minimum-floor clamping bug when tiny claims hit ₹5,000 |
| **Under-Insured Breaches** | 13 (flagged) | Exact math (ratio = 1.00) exceeding ₹3,00,000 limit (11 `private_corporate`, 2 `private_small`) | Small base cover paired with private hospital costs |
| **Genuine High-Cost Stays** | 111 (clean > ₹2,61,076.31) | Exact math up to ₹4,48,298.07 (avg ₹2,94,899.13); 91.9% corporate, 7.77 avg stay days, 3.32 avg ICU days | Legitimate severe hospitalizations—retained in clean reporting |

> Note: The 74 clean-table math-mismatch rows (73 positive, 1 negative) raise the overall mean claim by **₹2,063.90**—from **₹1,18,610.50** (on the 7,896 exact-math rows) to **₹1,20,674.40**.

---

## Recommended Business Actions

| Problem Area | Root Cause | Recommended Action |
| :--- | :--- | :--- |
| **High corporate claims** | 50.46% volume in `private_corporate` (+86.1% cost vs. `govt`) | Negotiate fixed package rates with corporate hospitals; guide routine stays to `private_small`. |
| **Stacked lifestyle costs** | Tobacco + diabetes + hypertension drive +65.4% higher claims | Launch preventive checkups, chronic-care coaching, and renewal discounts for managed risks. |
| **Customer OOP shock** | Co-pay (61.2%) + unbundled consumables (24.3%) | Cap consumable tariffs in network contracts and show upfront OOP estimates before admission. |
| **Wrong / inflated bills** | No intake checks for `sum_insured`, `≥ 0`, or bill math | Enforce SQL/ETL gates: block `claim > sum_insured`, reject negative expenses, and queue `|Math Gap| > ₹5` for TPA review. |

---

## Cleaned Schema Overview (38 Columns)

| Group | Columns | Key Rules / Types |
| :--- | :--- | :--- |
| **Customer & Location (11)** | `policy_id`, `customer_name`, `gender`, `age`, `marital_status`, `state`, `city`, `pincode`, `aadhaar_masked`, `occupation_type`, `annual_income_inr` | Unique `policy_id`; `gender` ∈ `{Female, Male}`; `pincode` as text; income in full INR |
| **Health & Lifestyle (9)** | `bmi`, `tobacco_usage`, `alcohol_units_per_week`, `physical_activity_level`, `diet_type`, `has_diabetes`, `has_hypertension`, `family_history_cardiac`, `stress_level_score` | Binary flags ∈ `{0, 1}`; `stress_level_score` 1–10; `tobacco_usage` ∈ `{none, smoking, chewing, both}` |
| **Policy & Channel (6)** | `policy_type`, `sum_insured`, `policy_start_date`, `claim_date`, `cashless_claim`, `agent_channel` | `claim_date ≥ policy_start_date`; `cashless_claim` ∈ `{yes, no}` |
| **Hospitalization (5)** | `hospital_name`, `hospital_tier`, `room_category`, `icu_days`, `length_of_stay` | `icu_days ≤ length_of_stay`; 0 days = daycare (138 rows) |
| **Financials — INR (7)** | `hospital_bill_amount`, `pre_hospitalization_expense`, `post_hospitalization_expense`, `non_payable_items`, `deductible_amount`, `co_pay_amount`, `total_claim_amount` | All expenses/deductions `≥ 0`; `total_claim_amount ≤ sum_insured` |

---


## Limitations & Assumptions

* **Synthetic future dates:** `claim_date` runs through `2029-05-24` due to synthetic dataset generation; time-series views should use a year/date slicer when separating historical vs. future years.
* **No diagnosis codes:** ICD-10 diagnosis and procedure codes are absent, so medical severity relies on `length_of_stay`, `icu_days`, and chronic risk flags.
* **Uniform deduction rates:** Unlike real Indian policies (with room-rent sub-limits and age/zonal co-pay rules), deductions here apply evenly (~20.65%) across tiers, ages, and room categories.
* **Policy riders not modeled:** In real records, payouts above base `sum_insured` can occasionally be valid if restoration or super top-up riders apply; manual review is recommended before treating all 13 under-insured breaches as errors.
* **Median imputation:** Replacing ~7% missing values with column medians preserves all 7,970 rows while slightly narrowing variance around the median.

## Out of Scope / Future Work

* Live connections to real-time hospital or Third-Party Administrator (TPA) claim systems.
* Automated claim approval/rejection without human review.
* Predictive machine learning pricing models (potential future phase).
