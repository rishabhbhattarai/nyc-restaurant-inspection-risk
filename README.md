# The 14-Point Cliff: What Drives NYC Restaurant Inspection Grades, and How Operators Can Prepare

A descriptive analysis of 46,816 NYC Cycle Initial restaurant inspections, framed around the decision an operator actually faces: how to score below 14 on the first visit and avoid a re-inspection.

## Why this project

The NYC Department of Health inspects every permitted restaurant at least once a year. The inspection is scored, and lower is better. Score under 14 on the Cycle Initial Inspection and you get an A on the window. Score 14 or higher and the grade does not appear yet. You get a Grade Pending card, a re-inspection at least seven days later, and the B or C grade is only assigned at that re-inspection.

So the whole letter-grading story turns on a single number. Fourteen points on the first visit is the line between a clean A and the re-inspection cycle.

An operator preparing for that visit can find plenty of advice about food safety, but there is no evidence-based guide to which violations actually push scores over 14, or whether the answer depends on cuisine or borough. That is the gap this project tries to close.

Two stakeholders framed the work:

- A new or early-stage restaurant operator deciding where to spend staff training, cleaning routines, and infrastructure checks before the first graded visit.
- A restaurant group's operations team (or a public-health analyst) deciding whether risk is concentrated enough in specific cuisines, boroughs, or violation categories to allocate preventive resources differentially.

## The six questions

- **Q1.** On Cycle Initial Inspections, what share of inspections score 0-13, 14-27, or 28+?
- **Q2.** Which violation codes appear most often in inspections scoring 14 or higher, and how strongly is each associated with higher scores?
- **Q3.** Which critical violation codes are disproportionately present in inspections scoring 14+ compared to those scoring 0-13?
- **Q4.** Does the violation mix differ by cuisine type and borough, and in which segments is the difference supported by adequate sample size?
- **Q5.** What share of total score association is accounted for by the top-N violation codes? Is the association concentrated?
- **Q6.** Are there codes that are rare but strongly associated with high scores, meaning frequency alone underrepresents their severity?

## Data and scope

Source: DOHMH New York City Restaurant Inspection Results (NYC Open Data, dataset 43nn-pn8j). Snapshot pulled 2026-12-06. Maximum RECORD DATE in the snapshot is 2026-12-04. Maximum INSPECTION DATE is 2026-12-02. Committed to the repo as a gzipped CSV.

Raw snapshot: 294,754 rows, 27 columns. Nine columns beyond the documented 18 are Socrata geographic enrichment (Location, Latitude, Longitude, and so on) and are not used in the analysis.

Scope decisions worth knowing:

- Cycle Inspection / Initial Inspection records only. Pre-permit operational inspections are also gradable by DOHMH's definition, but they happen before the regular inspection cycle and reflect a different point in the restaurant's lifecycle.
- Full DOHMH gradable-inspection filter applied. Inspection type in the four documented values, action in the three documented values, and inspection date on or after 2010-07-27 (the letter grading program start date)..
- Outcome variable is SCORE band (0-13, 14-27, 28+), not the GRADE field. This is not a preference, it is a data fact. On initial inspections, DOHMH only issues an A when the score is 13 or below. B and C are assigned at re-inspection. Using GRADE as the outcome would misrepresent the data. Checked against the snapshot: 97.0% of 1-13 scores carry a grade A, and 97.6% of 14+ scores carry a blank grade.

After filtering and deduplicating on CAMIS + INSPECTION DATE + INSPECTION TYPE:

- 46,816 unique Cycle Initial Inspections
- 157,560 violation rows

Records excluded and documented in the journal: 22 pre-2010 Cycle Initial records (removed by the date criterion) and 4,150 pre-inspection permit records with blank inspection type.

## Approach

Power Query handled the pipeline. PivotTables and a couple of scatter charts handled the views. All in Excel.

Three decisions shaped the analysis.

**Score bands, not grades.** As above. If GRADE had been the outcome variable, the analysis would have collapsed to nothing. Most initial inspections do not produce a grade.

**Score lift, not point contribution.** The natural way to rank violations is by how many points each one contributes. That is not computable from this dataset. DOHMH's point schedule (NYC Health Code Chapter 23, Appendix 23-A) assigns points per condition level (I through V), and the condition level of each citation is not recorded. What is recorded is the inspection's total SCORE. So a measure was built that could be defended:

- `MeanCiting` = average SCORE across inspections that cite the code
- `MeanNotCiting` = average SCORE across inspections that do not
- `ScoreLift` = `MeanCiting` minus `MeanNotCiting`
- `RankingScore` = `Count14Plus` × `ScoreLift` (primary ranking criterion)
- `LiftRatio` = `(Count14Plus / Total14Plus) / (Count1to13 / Total1to13)` (secondary discriminator)

ScoreLift is an association, not a causal contribution. The limitation is restated in the limitations section.

**Admin codes handled separately.** DOHMH guidance says violation codes 15 to 22 carry zero points. In the Cycle Initial population, no 15-22 codes appear. Only 28-xx codes appear, and 28-xx also carries zero points. Hyphenated NN-NN codes were excluded from the ranking and reported separately: 1,326 such citations, all from 28-06, 28-05, and 28-07.

## Findings

### Q1: 39.7% of Cycle Initial Inspections score 14 or higher

| Score band            | Inspections | Share |
|-----------------------|---:|---:|
| 0 (zero points)  | 372 | 0.8% |
| 1-13 (A range)        | 27,862 | 59.5% |
| 14-27 (re-inspection) | 10,249 | 21.9% |
| 28+ (severe)          | 8,333 | 17.8% |
| **Total**             | **46,816** | **100%** |

The 14-point cliff is real. Nearly 4 in 10 first visits cross it. And 17.8% score 28 or higher, which is worse than the middle band.

### Q2: The top 15 codes

Ranked by RankingScore (frequency × mean score lift):

| Rank | Code | Violation | Citations | ScoreLift | LiftRatio |
|---:|---|---|---:|---:|---:|
| 1 | 08A | Harborage or conditions conducive to vermin | 14,169 | 14.1 | 4.3 |
| 2 | 02G | Cold TCS food above 41°F | 11,531 | 12.4 | 3.8 |
| 3 | 02B | Hot TCS food below 140°F | 8,787 | 11.3 | 3.7 |
| 4 | 04L | Evidence of mice | 7,595 | 12.0 | 4.7 |
| 5 | 06C | Food not protected from contamination | 10,464 | 9.3 | 2.2 |
| 6 | 04N | Flies | 6,564 | 11.0 | 3.7 |
| 7 | 05D | Hand washing facility issues | 2,988 | 19.0 | 7.3 |
| 8 | 04A | Food Protection Certificate not held | 3,931 | 13.0 | 5.5 |
| 9 | 04H | Adulterated or contaminated food | 3,792 | 13.3 | 4.7 |
| 10 | 06D | Food contact surface not sanitized | 11,630 | 5.8 | 1.8 |
| 11 | 04M | Live roaches | 2,737 | 14.7 | 8.0 |
| 12 | 10B | Plumbing or backflow issues | 10,432 | 4.7 | 1.5 |
| 13 | 10G | Dishwashing deficiencies | 4,214 | 7.3 | 2.4 |
| 14 | 04K | Evidence of rats | 1,473 | 14.2 | 7.5 |
| 15 | 08C | Pesticide not properly used | 3,015 | 8.6 | 2.5 |

Two families dominate: temperature control (02G, 02B) and vermin (08A, 04L, 04N, 04M, 04K, 08C). Hand washing and food protection show up as high-lift codes with lower frequency.

One note on the top entry. 08A has a LiftRatio of 4.3, meaning it appears proportionally 4.3x more often in 14+ inspections than in 1-13. Inspections citing 08A average 14.1 points higher than inspections that do not.

### Q3: Critical violations are 17.9 percentage points more prevalent in failing inspections

| Band | Critical | Not Critical | Critical share |
|---|---:|---:|---:|
| 0-13 | 27,251 | 33,503 | 44.8% |
| 14+ | 60,650 | 36,154 | 62.7% |

Critical violations do not guarantee failure, but their share in failing inspections is substantial. The codes with the strongest discrimination (LiftRatio) are almost all critical and almost all in the 05x family:

- **05F** (insufficient hot or cold holding equipment): 375 citations in 14+, 2 in 1-13. LiftRatio 281.
- **04F** (sewage-contaminated area): 131 in 14+, 4 in 1-13. LiftRatio 49.
- **05A** (sewage disposal system): 120 in 14+, 5 in 1-13. LiftRatio 36.
- **05H** (refillable container SOP): 241 in 14+, 13 in 1-13. LiftRatio 28.
- **06G** (HACCP plan not approved): 73 in 14+, 7 in 1-13. LiftRatio 16.

These are what the checklist calls "smoking guns." If they show up on a pre-inspection walkthrough, the inspection is likely going badly.

### Q4: Cuisine matters far more than borough

Cuisine: 17.8% (Donuts) to 63.6% (Indian), a 45.8 percentage point spread.

Borough: 37.8% (Manhattan) to 44.9% (Staten Island), a 7.1 percentage point spread.

Cuisine variation is about 6x the borough variation.

**High-risk cuisines (>50% at 14+):** Indian 63.6%, Thai 59.8%, Asian/Asian Fusion 56.5%, Caribbean 54.8%, Spanish 54.2%, Latin American 52.2%, Chinese 51.1%, Greek 50.8%.

**Low-risk cuisines (<35% at 14+):** Sandwiches 33.4%, Frozen Desserts 32.0%, Coffee/Tea 28.0%, Other 24.9%, Tex-Mex 23.5%, Salads 22.5%, Hamburgers 21.6%, Donuts 17.8%.

One divergence worth noting. Coffee/Tea has a low 14+ rate (28.0%) but a middle critical share (54.0%). Donuts and Salads show the same pattern. These cuisines have critical citations but fewer accumulated points. A plausible explanation is a mix skewed toward lower-point critical codes, but that cannot be confirmed without condition-level point values, so it is flagged as a limitation rather than claimed as a finding.

Borough differences exist but do not follow a clean story. Staten Island has the highest 14+ rate and the highest critical share, but its sample is small (n = 1,682). Manhattan has the lowest 14+ rate but a middle critical share. This is one reason the checklist is organized by cuisine and by code, not by borough.

### Q5: Risk is concentrated. Top 10 codes = 71% of total score association

| Top N codes | Cumulative share of score association |
|---:|---:|
| 5 | 48% |
| 10 | 71% |
| 15 | 83% |
| 20 | 91% |
| 30 | 97% |
| 50 | 100% |

The curve flattens around rank 20. That is why the checklist covers 15 codes rather than trying to be exhaustive. The remaining 48 codes contribute 9% combined.

### Q6: A fourth quadrant in the frequency-severity matrix

Scatter of all 68 codes, frequency on X, ScoreLift on Y, colored by critical flag. Quadrant boundaries are CountAll ≥ 500 (frequency) and ScoreLift > 10 (severity).

- **High frequency, high severity: 14 codes.** The top of the ranking. Codes an operator will most likely see on any walkthrough.
- **Low frequency, high severity: 19 codes.** The smoking guns. Rare, but if present, the inspection is going badly.
- **High frequency, low severity: 18 codes.** Background violations.
- **Low frequency, low severity: 17 codes.** The long tail.

10F (non-food contact surface) is the interesting entry. It is the most common code in the dataset (24,587 citations) and has a ScoreLift of -0.007. It appears in passing and failing inspections at effectively equal rates. High frequency does not equal high risk.

## The operator checklist

The full checklist is on the `Operator Checklist` sheet in the workbook. Structure:

1. **What the data shows.** Four headline figures: 39.7% at 14+, 17.8% at 28+, 62.7% critical share in failing inspections, top 10 = 71% of total score association.
2. **Priority codes.** Top 15 by RankingScore, with descriptions.
3. **Smoking-gun codes.** Five critical codes almost exclusively in 14+ inspections.
4. **Cuisine risk tier.** Three bands (>50%, 35-50%, <35%) with cuisine names.

One note on reading the checklist. The priority codes are the same for every operator, regardless of cuisine. Cuisine tier adds context (whether the operator's category typically scores better or worse) but does not change which violations matter. Do not read the checklist as "if you're an American restaurant, focus on X." The data does not support that level of targeting at the current sample sizes.

## Validation

Three headline figures were recomputed by independent methods in Phase 5.

1. **Total inspection count.** PivotTable count of CAMIS on the data model = 46,816. Matches T2.3.
2. **08A citations.** Direct filter on `Violations_CycleInitial` = 14,182 rows. `Q2_CodeStats` reported 14,169. The difference of 13 turned out to be exact duplicate rows on CAMIS + INSPECTION DATE + INSPECTION TYPE + VIOLATION CODE. 13 duplicate groups were checked (all RowCount = 2), along with one detail group (CAMIS 50152084, 2026-02-09, 08A), where every column is identical. Deduplication was correct: it counts inspections citing the code once.
3. **Critical share in 14+.** Filtered `Violations_CycleInitial` to ScoreBand 14-27 and 28+, grouped by CRITICAL FLAG. Critical 60,650, Not Critical 36,154, total 96,804, share 62.65%. Matches T3.3.

Sample-size thresholds: 34 of 79 cuisines meet n ≥ 200 (covering 93.2% of inspections). All 5 boroughs meet n ≥ 200. All T3.3 critical codes have CountAll ≥ 30.

## Limitations

Each finding has a limitation worth reading before using it.

**Q1 (39.7% at 14+).** SCORE reflects post-adjudication values where adjudication has occurred. Original scores may differ. The dataset removes closed restaurants, so the 14+ rate reflects surviving establishments active as of the 2026-12-06 pull.

**Q2 (ranking).** ScoreLift is associative, not causal. A code that appears in failing inspections usually appears alongside other severe codes. Part of the gap between MeanCiting and MeanNotCiting reflects co-occurrence and establishment-level quality, not the individual code's point value. The DOHMH point schedule assigns points per condition level (I-V), and the condition level is not recorded.

**Q3 (critical share).** Critical flag is binary. It does not capture the number of critical violations per inspection or the condition level at which each was cited. Code 09A appears in the data with both Critical and Not Critical flags, a data inconsistency.

**Q4 (cuisine and borough).** Cuisine description is self-reported and partly optional. Staten Island (n = 1,682) is a small sample and its rates are less stable than the other boroughs. Borough and ZIP code disagree for some records. Cuisine and borough are not independent: certain cuisines concentrate in certain boroughs, and the analysis does not control for this. Bivariate comparisons are descriptive.

**Q5 (concentration).** The 71% figure is specific to the severity-weighted measure (frequency × score lift). If the criterion were raw frequency, concentration would be lower.

**Q6 (smoking guns).** LiftRatio for codes with fewer than 10 citations in the 1-13 band is arithmetically correct but driven by tiny denominators. 05F (2 in 1-13, 375 in 14+) has a LiftRatio of 281. The signal is real, the precision is not. The checklist presents these as "appears almost exclusively in 14+" rather than showing the raw ratio. Quadrant boundaries (CountAll ≥ 500, ScoreLift > 10) are analyst choices, not DOHMH-defined categories.

**Cross-cutting (snapshot).** Findings reflect the 2026-12-06 snapshot. The dataset updates daily and rolls a three-year window. Exact counts and rankings will shift on refresh. The pipeline is reproducible against a new pull.

## What I would do differently

Two things.

**Move to Python.** Excel worked, but the workbook is slow. Power Query on 157,000 rows with six dependent queries, plus PivotTables reading from the data model, takes 60-120 seconds per full refresh. pandas plus matplotlib would be faster, more readable, and easier to test. Excel 2019 was also missing XLOOKUP, dynamic arrays, LET, and Lambda, which forced awkward workarounds in the derived columns. The pipeline logic itself (the filter chain, the score lift formula, the quadrant assignment) would translate directly.

**Condition-level point values.** The dataset does not record the condition level of each citation, so the correct per-violation point contribution is not computable. NYC Health Code Appendix 23-A defines point values per condition level (I-V), but the data has only the total inspection score. ScoreLift was the honest alternative, but it is associative rather than causal. If a source with condition-level detail became available, that would be the cleaner ranking.

A third, smaller item. Cuisine and borough are not independent. A multivariate model (logistic regression on the 14+ outcome, or a controlled comparison of cuisine-level rates holding borough constant) would let me separate cuisine's effect from borough's. That is outside the scope of a descriptive project, but it would be the next analytical step.

## Repository structure

```
nyc-restaurant-inspection-risk/
├── PROJECT_PLAN.md
├── PROJECT_JOURNAL.md
├── README.md
├── nyc-restaurant-inspection-risk.xlsx
├── data/
│   └── raw/
│       └── DOHMH_New_York_City_Restaurant_Inspection_Results_20261206.csv.gz
├── docs/
│   ├── DOHMH_Data_Dictionary.xlsx
│   ├── DOHMH_About_Restaurant_Inspection_Data.docx
│   └── NYC_Health_Code_Chapter23_Violation_Points.pdf
└── .gitignore
```

## Workbook structure

- **Operator Checklist.** Decision-support output. Two loaded tables (priority codes, smoking-gun codes) plus four narrative blocks.
- **Q1 Score Distribution.** PivotTable of the four score bands.
- **Q4 Segmentation.** 34 cuisines and 5 boroughs ranked by 14+ rate and critical share.
- **Q5 Concentration.** Concentration curve scatter chart plus a summary block.
- **Q6 Frequency Severity.** Scatter plot of all 68 codes, frequency vs ScoreLift, colored by critical flag.
- **Method and Notes.** Methodology, definitions, QA summary, limitations, refresh instructions.
- **T6 Lookup.** Code-to-description lookup used by the VLOOKUP on the checklist.

## How to reproduce

The committed `.gz` snapshot is the data of record. To rerun against the same data:

1. Clone the repo.
2. Open `nyc-restaurant-inspection-risk.xlsx`.
3. The `Raw_Inspections` query has the project folder path hardcoded. If the file is not at that path on your machine, update it: right-click `Raw_Inspections` in the Queries & Connections pane, edit the source step, change the `File.Contents(...)` path to your local path.
4. Data → Refresh All. Expect 60-120 seconds.

To run against a newer pull: download from https://data.cityofnewyork.us/api/views/43nn-pn8j/rows.csv?accessType=DOWNLOAD, gzip it, place in `data/raw/`, and update the path in `Raw_Inspections`.

The original CSV is about 151 MB uncompressed. The committed `.gz` is 29.2 MB. Do not commit the uncompressed CSV, `.gitignore` excludes it.

## Methodology and sources

- CRISP-DM as the project lifecycle. Business Understanding, Data Understanding, Data Preparation, Modeling (not applicable, documented as adapted), Evaluation, Deployment.
- DAMA-DMBOK principles applied to data quality and metadata management.

Sources:

- DOHMH New York City Restaurant Inspection Results (NYC Open Data, dataset 43nn-pn8j)
- "About Restaurant Inspection Data from NYC Open Data" (DOHMH guidance, in `docs/`)
- NYC Health Code Chapter 23, Appendix 23-A (violation point schedule, in `docs/`)
- DOHMH Data Dictionary for dataset 43nn-pn8j (in `docs/`)

## Notes for a reviewer

- The business framing came first. The 14-point cliff is the specific decision an operator faces, not a topic that fell out of the data because it was easy to chart.
- Analytical choices are honest about what the data supports. Score bands instead of grades. Score lift instead of point contribution. Cuisine instead of borough. Each came from looking at the data before writing the query, not after.
- The pipeline is auditable. Every filter and transformation is a named Power Query step. The Method and Notes sheet carries definitions and the QA summary. The journal documents decisions and reasons.
- Three headline figures were independently recomputed. One discrepancy (08A, 14,182 vs 14,169) turned out to be exact duplicate rows and is documented rather than quietly reconciled.