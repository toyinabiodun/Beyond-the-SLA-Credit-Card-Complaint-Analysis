# Beyond the SLA: Are Banks Responding or Resolving?

**A statistical analysis of response timeliness and reported relief in U.S. credit card complaints (2024–2025)**

Author: Toyin Abiodun

## Executive summary

An analysis of 165,967 credit card complaint records from two annual CFPB extracts investigates whether timely company responses are associated with reported monetary or non-monetary relief. Timely response rates exceeded 99% in both years, but reported relief declined from 39.01% to 33.22%. Timely complaints had higher relief rates in both years. This is an observational association, not proof of causation or successful resolution.

![Annual response and relief comparison](05_Visualisations/beyond_the_sla.png)

## Data and scope

- Source: [CFPB Consumer Complaint Database](https://www.consumerfinance.gov/data-research/consumer-complaints/) and [field reference](https://cfpb.github.io/api/ccdb/fields.html).
- Scope: credit card complaints, annual extracts labelled 2024 and 2025; 75,989 and 89,978 records, respectively. Results describe the supplied extracts, not necessarily all complaints in the market or the complete current CFPB database.
- Unit of analysis: complaint record, not unique customer. The dataset may include non-bank financial companies.
- Profiling: matching 15-column schemas; no exact duplicates or repeated complaint IDs within either year; no overlapping IDs across years; no missing values in the two main analytical variables. Missing optional fields were retained. Final full-row date and business-rule validation is not independently verified in this aggregate release.

## Methods

Python, pandas, Jupyter, SciPy and Matplotlib. Frequency distributions, row-normalised cross-tabulations, Boolean relief indicators, rate differences, risk ratios, odds ratios, and Pearson chi-square tests of independence (no continuity correction). Relief is defined as a recorded outcome of Closed with monetary relief or Closed with non-monetary relief. Other outcomes count as no recorded relief in the main descriptive analysis, not as failed resolution. A sensitivity analysis restricts the comparison to the three recorded closed outcome categories.

## Results

| Metric | 2024 | 2025 |
|---|---:|---:|
| Complaints | 75,989 | 89,978 |
| Timely response rate | 99.82% | 99.62% |
| Overall reported relief rate | 39.01% | 33.22% |
| Relief among timely complaints | 39.05% | 33.30% |
| Relief among non-timely complaints | 19.57% | 12.17% |
| Difference (percentage points) | 19.49 | 21.13 |
| Risk ratio | 2.00 | 2.74 |
| Odds ratio | 2.63 | 3.60 |
| Pearson chi-square (df=1) | 21.98 | 69.15 |
| p-value | 2.75e-6 | 9.12e-17 |
| Phi | 0.0170 | 0.0277 |

Complaint volume grew 18.41%, but recorded relief volume grew only 0.82%. The overall relief rate fell 5.79 percentage points. The tests reject independence at the 5% significance level under their assumptions. All expected cell counts exceed five. The small phi coefficients indicate a weak overall association; the non-timely groups are very small (138 and 345). Statistical significance does not imply large practical effects or prove that the association changed significantly between years.

### Sensitivity analysis

Excluding outcomes labelled Untimely response or In progress reduces the risk of conflating response status with relief status. Among the remaining recorded closed outcomes, relief rates for timely versus non-timely complaints were 39.05% versus 23.89% in 2024 (risk ratio 1.63; p=0.000966) and 33.30% versus 15.05% in 2025 (risk ratio 2.21; p=1.05e-10). The positive association persists but is smaller. Restricting to recorded closed cases changes the population and may introduce selection bias.

## Business recommendations

- Track reported relief alongside timeliness and appropriate closure quality measures; do not set a blanket target to maximise relief regardless of complaint merit.
- Investigate shifts in complaint mix, company mix and outcome classifications before attributing the decline to operational performance.
- Review non-timely cases for process bottlenecks and collect independent customer feedback and repeat-contact measures where available.

## Limitations

The CFPB database is not a representative sample of all consumers or complaints. Reported relief is not verified customer satisfaction or actual resolution. Explanations may be appropriate. Complaint-level independence is assumed by the chi-square tests; clustering by company or repeated consumers may affect inference. Complaint complexity, company mix and other confounders are not adjusted for. Actual company response timestamps and satisfaction are not present in the supplied extract. Results are descriptive and unadjusted; no causal claims or statistical test of the between-year change are made.

## Reproducibility and repository contents

- `02_Aggregate_Statistical_Analysis.ipynb`: executable notebook using the observed contingency counts supplied by the analyst, with displayed results.
- `05_Visualisations/beyond_the_sla.png`: publication figure.
- `06_Reports/statistical_results.csv`: numerical results for main and sensitivity analyses.

The aggregate notebook reproduces statistical results, not full row-level profiling. The original profiling notebook and collection log should be added by the analyst after completing local validation. Raw data can be obtained from the CFPB source; database snapshots may change. SQL, Power BI and adjusted modelling are possible future extensions, not completed deliverables.
## Data Visualisations

### 1. Annual Complaint Volume

![Complaint Volume](05_Visualisations/01_Complaint_Volume.png)

### 2. Response Timeliness vs Reported Relief

![Response vs Relief](05_Visualisations/02_Response_vs_Relief.png)

### 3. Complaint Outcome Distribution

![Complaint Outcomes](05_Visualisations/03_Complaint_Outcomes.png)

### 4. Reported Relief by Response Timeliness

![Conditional Relief Rates](05_Visualisations/04_Conditional_Relief_Rates.png)

### 5. Sensitivity Analysis

![Sensitivity Analysis](05_Visualisations/05_Sensitivity_Analysis.png)
