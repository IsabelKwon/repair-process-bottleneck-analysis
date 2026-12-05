# Repair Process Event Log Analysis

A process mining project on a repair request event log (`repair2.csv`, 1,000 cases, 13,262 rows).
I cleaned the data, reconstructed the process flow, found bottlenecks and rework, checked which factors drive case duration, and proposed improvements.

| Topic | What it covers | Notebook |
|---|---|---|
| 1. Overview and preprocessing | Missing values, date errors, building a clean table | `01`, `02` |
| 2-1. Process flow | Transitions, variants, resource roles | `03`, `04` |
| 2-2. Bottlenecks and rework | Waiting time per transition, repeated repairs, WrongPlace | `03`, `04` |
| 2-3. Drivers of case duration | RepairType, contact, RepairCode, processing vs. waiting time | `03`, `04` |
| 3. Improvements | Ways to remove bottlenecks, expected impact (what-if) | Summarized below |

## Key findings

- **Cases spend far more time waiting than being worked on.** Processing time is similar across repair types (3–5 hours), but waiting makes up most of the case duration (E 96%, P 93%, B 62%).
- **There are two bottlenecks:** the wait before Survey starts (median about 2.3 days) and the wait before internal repair (InternRepair) starts (median about 11 hours).
- **Type E cases hit both bottlenecks.** Median case duration is 6.7 days for E, 3.1 days for P and 0.5 days for B (Kruskal-Wallis p < 0.001).
- **Team structure is linked to waiting time.** Each repair type (P, E, B) has its own dedicated team, and the B team's wait before Survey is 0 minutes. Processing hours per person follow the same order as waiting time (E 173 > P 137 > B 34 hours). Because each type maps to exactly one team, the effect of the repair itself cannot be separated from the effect of team workload.
- **Workload concentration on the busiest resources is not the cause.** Monica and Dian have the most records, but they handle intake and never perform Survey.
- **Contact channel has almost no effect.** Within the same repair type there is no meaningful difference (p ≈ 0.71 within E, p ≈ 0.44 within P).
- **40 of 337 repair cases (12%) were repaired more than once.** Only E cases take longer because of it (6.3 days with one repair vs. 10.3 days with two or more), and the differences between team members are not significant (p ≈ 0.40).
- **73 cases (7.5%) ended as WrongPlace**, closed after intake with only a notice to the client. They are spread evenly across contact channels and intake staff.
- **Expected impact (what-if, upper-bound estimate):** bringing the wait before Survey down to the P level (median about 2.2 days) would cut the median E case duration from 6.7 to 3.7 days, about 3 days shorter.

## Preprocessing summary

| Issue | Size | Handling |
|---|---|---|
| Missing taskID or eventtype | 7 cases | Excluded at case level |
| Missing date and time | 11 cases | Excluded at case level |
| Default timestamp 1905-05-23 00:00:00 (disguised missing value) | 4 cases | Excluded at case level |
| Rows dated 2020–2022 mixed into 1970 cases | 844 rows (6.5%), 578 cases | Rows kept and flagged `date_ok = false`; excluded only from time calculations |

- Missing values were judged per case rather than per row, because dropping single rows breaks the case flow and creates variants that never happened. In total, 22 cases (2.2%) were excluded.
- The 2020–2022 dates appear to have a correct time and a wrong date. 74.3% of these rows have a valid row with the exact same time in the same case, almost identical to the 74.6% baseline among valid rows. The errors are also spread evenly across activities and resources.
- The cleaned data is `repair_clean.parquet` (978 cases, 12,951 rows). Order-dependent time analysis uses the 400 cases with no date errors, and I checked that their repair type mix is similar to the remaining cases.

## Project structure

```
├── 01_data_overview.ipynb       Data size and structure
├── 02_preprocessing.ipynb       Missing values, date errors, cleaning
├── 03_process_analysis.ipynb    Flow, bottlenecks, rework, duration drivers, statistical tests
└── 04_visualization.ipynb       Charts: date distribution, resource roles, DFG, process map, processing vs. waiting
```

## Data

The data is not included in this repository. To run the notebooks, place the raw event log `repair2.csv` in the project root. The notebooks keep all outputs, so results and charts can be viewed without running them.

## How to run

Run the notebooks in order: `01` → `02` → `03` → `04`. `02` creates `repair_clean.parquet` from `repair2.csv`, and `03` and `04` read it.

```bash
pip install duckdb pandas pyarrow scipy matplotlib jupyter
# Only needed for the DFG chart in 04
pip install pm4py
conda install -c conda-forge graphviz
```

- Most queries are written in DuckDB SQL.
- The DFG cell in `04_visualization.ipynb` adds the graphviz (`dot`) folder to PATH using the author's local path. Change it to match your environment.
- Chart labels are in Korean, so matplotlib needs a Korean font.

## Assumptions and limitations

- Durations are measured in calendar time (24 hours), not working hours. Records are spread evenly across all hours of the day, so there is no basis for separating working hours.
- Case durations are skewed, so groups are compared by median rather than mean, using rank-based tests (Kruskal-Wallis, Mann-Whitney).
- Events with the same timestamp are ordered with complete before start. The true order is still unknown, so variants are summarized by repair steps.
- ExternRepair has only start events, so external repair time cannot be measured and is counted as waiting time.
- The wait before Survey may include time spent waiting for an appointment date agreed with the client. There is no appointment data to separate it.
- The meanings of P, E, B and RepairCode are not given in the data, so interpretations such as "dedicated B team" are hypotheses.
- Type B has few cases (46 of the 400), so its figures are for reference only.
