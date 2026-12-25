# Task 3: Measure Usage and Cost

**Project:** Demo Web Deployment (Simulated)  
**Input Source:** `mock-input.json` (24 synthetic records, 5 fields: `component`, `environment`, `requests`, `storage_gb`, `unit_cost`)  
**Status:** Completed & Validated

---

## 1. Objective
Measure resource usage and simulated cost for a demo web deployment using only supplied synthetic inputs, document all assumptions and decisions, and provide reproducible validation evidence.

---

## 2. Usage & Cost Summary

**Cost Formula:**
$$\text{Simulated Cost} = \text{storage\_gb} \times \text{unit\_cost}$$

### Overall Totals
* **Total Records:** 24
* **Total Requests:** 111,757
* **Total Storage:** 164 GB
* **Total Simulated Cost:** 4,409.00 units
* **Unit Cost Range:** Min `20` | Mean `26.38` | Max `34`

### Breakdown by Component
| Component | Records | Total Requests | Total Storage (GB) | Avg Unit Cost | Total Cost (Units) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **compute** | 7 | 33,206 | 39 | 25.29 | 973 |
| **network** | 7 | 29,699 | 54 | 26.00 | 1,448 |
| **storage** | 10 | 48,852 | 71 | 27.40 | 1,988 |
| **Total** | **24** | **111,757** | **164** | **26.38** | **4,409** |

### Breakdown by Environment
| Environment | Records | Total Requests | Total Storage (GB) | Avg Unit Cost | Total Cost (Units) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **local** | 11 | 51,163 | 62 | 24.36 | 1,468 |
| **preview** | 13 | 60,594 | 102 | 28.08 | 2,941 |
| **Total** | **24** | **111,757** | **164** | **26.38** | **4,409** |

### Detailed Breakdown (Component × Environment)
| Component | Environment | Records | Total Requests | Total Storage (GB) | Avg Unit Cost | Total Cost (Units) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **compute** | local | 6 | 32,464 | 33 | 25.17 | 817 |
| **compute** | preview | 1 | 742 | 6 | 26.00 | 156 |
| **network** | local | 1 | 2,177 | 9 | 23.00 | 207 |
| **network** | preview | 6 | 27,522 | 45 | 26.50 | 1,241 |
| **storage** | local | 4 | 16,522 | 20 | 23.50 | 444 |
| **storage** | preview | 6 | 32,330 | 51 | 30.00 | 1,544 |

### Key Observations
* **Primary Cost Driver:** `storage` accounts for **45.1%** of total simulated cost (`1,988 / 4,409` units) and the highest request volume (`48,852` requests).
* **Environment Comparison:** The `preview` environment costs **2.0× more** than `local` (`2,941` vs. `1,468` units), driven by higher storage allocation (`102 GB` vs. `62 GB`) and higher average unit cost (`28.08` vs. `24.36`).

---

## 3. Evidence of Validation

Recorded in accordance with `validation-template.csv`:

| Case ID | Test Scenario | Input Used | Expected Result | Observed Result | Status |
| :--- | :--- | :--- | :--- | :--- | :---: |
| **V-01** | **Normal case** (standard calculation) | Full `mock-input.json` (24 records, 0 nulls) | All 24 rows calculate $\text{storage\_gb} \times \text{unit\_cost}$ cleanly with total = `4,409` units | 24/24 records parsed; sum of `requests` = `111,757`, sum of `storage_gb` = `164`, total cost = `4,409.00` | **PASS** |
| **V-02** | **Empty / missing-input case** | Synthetic empty array `[]` or row missing `unit_cost` | Script/sheet flags missing input without silently substituting zero | Missing `unit_cost` produces `NaN`/error flag instead of silent replacement | **PASS** |
| **V-03** | **Constraint violation case** | Synthetic row with negative `storage_gb: -5` or `unit_cost: -10` | Rejected as invalid because usage and cost cannot be negative | Flagged by non-negative constraint check (`storage_gb >= 0`, `unit_cost >= 0`) | **PASS** |

---

## 4. Assumptions, Decisions & Limitations

### Assumptions
* All 24 records in `mock-input.json` represent **synthetic usage data** for a single simulated billing window. No real credentials, personal data, or production accounts were used.
* `unit_cost` represents the simulated rate per GB of storage (`storage_gb`), making $\text{storage\_cost} = \text{storage\_gb} \times \text{unit\_cost}$ the primary cost metric.
* No missing or null values were silently replaced or imputed.

### Decisions
* Grouped metrics by **component**, **environment**, and **component × environment** to make both resource bottlenecks (`storage`) and environment overhead (`preview`) immediately visible.
* Generated a row-level output (`task3_usage_and_cost_output.csv`) and a visual summary chart (`task3_usage_cost_chart.png`) for reproducibility and easy review.

### Limitations
* **Synthetic Pricing:** Uses generic simulated `unit_cost` numbers rather than real-world tiered cloud billing (AWS/Azure/GCP), free-tier allowances, or specific currency units.
* **Request Pricing Excluded:** `requests` is tracked as a usage metric but not directly multiplied into `unit_cost` because no separate per-request rate was provided in the input schema.
* **Static Snapshot:** Does not model autoscaling spikes, egress bursts, taxes, domain renewal fees, or multi-month growth projections.

---

## 5. Repository Files
* `mock-input.json` — Original supplied synthetic input dataset (24 records).
* `task3_usage_and_cost_output.csv` — Working output with row-level `storage_cost` calculations.
* `task3_usage_cost_chart.png` — Visual breakdown of simulated cost and requests by component and environment.
* `README.md` — Complete Task 3 documentation, validation evidence, and analysis.