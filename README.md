# Task 3: Measure Usage and Cost
**Project:** Demo Web Deployment (Simulated)  
**Track:** Cloud Computing Internship — SWYNEX Technologies  

## Overview
This repository contains the deliverables for **Task 3: Measure usage and cost** of the simulated demo web deployment project. All calculations and visualizations are derived strictly from the supplied synthetic dataset (`mock-input.json`), containing 24 records and 5 fields (`component`, `environment`, `requests`, `storage_gb`, `unit_cost`).

No real credentials, production accounts, or personal information were used.

## Repository Contents
* `README.md` — Project documentation, methodology, results, assumptions, and limitations.
* `mock-input.json` — Original supplied synthetic input dataset (24 records).
* `task3_usage_and_cost_output.csv` — Working output with row-level cost calculations (`storage_cost`).
* `validation-template.csv` — Completed validation test log covering 3 test scenarios (`V-01` to `V-03`).
* `task3_usage_cost_chart.png` — Side-by-side visualization of simulated cost and request volume by component and environment.

## Methodology & Cost Formula
Simulated resource cost is calculated at the row level using:

$$\text{storage\_cost} = \text{storage\_gb} \times \text{unit\_cost}$$

### Overall Totals
| Metric | Value |
| :--- | ---: |
| Total Records | 24 |
| Total Requests | 111,757 |
| Total Storage (GB) | 164 |
| Total Simulated Cost (Units) | 4,409.00 |
| Unit Cost (Min / Mean / Max) | 20 / 26.38 / 34 |

### Breakdown by Component
| Component | Records | Total Requests | Total Storage (GB) | Avg Unit Cost | Total Cost (Units) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| compute | 7 | 33,206 | 39 | 25.29 | 973 |
| network | 7 | 29,699 | 54 | 26.00 | 1,448 |
| storage | 10 | 48,852 | 71 | 27.40 | 1,988 |
| **Total** | **24** | **111,757** | **164** | **26.38** | **4,409** |

### Breakdown by Environment
| Environment | Records | Total Requests | Total Storage (GB) | Avg Unit Cost | Total Cost (Units) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| local | 11 | 51,163 | 62 | 24.36 | 1,468 |
| preview | 13 | 60,594 | 102 | 28.08 | 2,941 |
| **Total** | **24** | **111,757** | **164** | **26.38** | **4,409** |

### Detailed Breakdown (Component × Environment)
| Component | Environment | Records | Total Requests | Total Storage (GB) | Avg Unit Cost | Total Cost (Units) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| compute | local | 6 | 32,464 | 33 | 25.17 | 817 |
| compute | preview | 1 | 742 | 6 | 26.00 | 156 |
| network | local | 1 | 2,177 | 9 | 23.00 | 207 |
| network | preview | 6 | 27,522 | 45 | 26.50 | 1,241 |
| storage | local | 4 | 16,522 | 20 | 23.50 | 444 |
| storage | preview | 6 | 32,330 | 51 | 30.00 | 1,544 |

## Key Findings
* **Primary Cost Driver:** `storage` accounts for **45.1%** of total simulated cost (1,988 / 4,409 units) and the highest request volume (48,852 requests).
* **Environment Comparison:** `preview` costs **2.0× more** than `local` (2,941 vs. 1,468 units), driven by higher storage usage (102 GB vs. 62 GB) and higher average unit cost (28.08 vs. 24.36).

## Visualization
![Simulated Cost and Total Requests by Component & Environment](task3_usage_cost_chart.png)

## Evidence of Validation
Recorded in `validation-template.csv`:

| Case ID | Scenario | Input Used | Expected Result | Observed Result | Status |
| :--- | :--- | :--- | :--- | :--- | :---: |
| **V-01** | Normal case (standard calculation) | Full `mock-input.json` (24 records, 0 nulls) | All 24 rows calculate `storage_gb * unit_cost` cleanly; total = 4,409 units | 24/24 records parsed; sum(`requests`) = 111,757, sum(`storage_gb`) = 164, total cost = 4,409.00 | PASS |
| **V-02** | Empty / missing-input case | Synthetic empty array `[]` or row missing `unit_cost` | Missing input flagged without silently substituting zero | Missing `unit_cost` produces `NaN`/error flag instead of silent replacement | PASS |
| **V-03** | Constraint violation case | Synthetic row with negative `storage_gb: -5` or `unit_cost: -10` | Rejected as invalid because usage and cost cannot be negative | Flagged by non-negative constraint check (`storage_gb >= 0`, `unit_cost >= 0`) | PASS |

## Assumptions, Decisions & Limitations
* **Assumptions:**
  * All 24 records represent synthetic usage for a single simulated billing window.
  * `unit_cost` represents the simulated rate per GB of storage (`storage_gb`).
  * Missing or null values are flagged and never silently replaced.
* **Decisions:**
  * Aggregated metrics by **component**, **environment**, and **component × environment** to clearly identify resource bottlenecks and environment overhead.
  * Provided both tabular CSV output (`task3_usage_and_cost_output.csv`) and visual proof (`task3_usage_cost_chart.png`) for reproducibility.
* **Limitations:**
  * Uses synthetic unit costs rather than live cloud provider tiered pricing, free-tier credits, or real currencies.
  * Request volume (`requests`) is tracked as a usage metric only, as no separate per-request price rate is supplied.
  * Does not model traffic spikes, egress bursts, taxes, domain renewals, or multi-month growth.
