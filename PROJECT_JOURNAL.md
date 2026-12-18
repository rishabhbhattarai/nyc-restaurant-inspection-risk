# PROJECT JOURNAL — The 14-Point Cliff: What Drives NYC Restaurant Inspection Grades, and How Operators Can Prepare

## STATUS

Phase: 7 complete. Project closed.

NEXT_ACTION: none.

---

## Snapshot reference

**Pull date:** 2026-12-06

**Maximum RECORD DATE observed:** 2026-12-04

**Maximum INSPECTION DATE observed:** 2026-12-02

**Source endpoint:** data.cityofnewyork.us, dataset 43nn-pn8j

**Snapshot file:** `data/raw/DOHMH_New_York_City_Restaurant_Inspection_Results_20261206.csv.gz`

---

## Project kickoff

- Business problem, scope, solution type and methodology: per PROJECT_PLAN.md Sections 1, 2, 5, 7 and 9. No deviations from the plan as of this entry.
- Documentation created: PROJECT_PLAN.md and PROJECT_JOURNAL.md. README.md to be drafted in Phase 6 and finalised in Phase 7.

---

## Work log

### 2026-12-06

- Downloaded NYC Open Data dataset 43nn-pn8j as CSV. Raw file size 151 MB.
- Reviewed the DOHMH "About Restaurant Inspection Data" guidance document. Two findings affected the plan: (a) B and C grades are assigned at re-inspection, not initial inspection, so GRADE cannot define the outcome variable for initial inspections; (b) violation codes 15 to 22 carry zero points and do not contribute to SCORE or GRADE.
- Revised plan to use score bands as the outcome variable and to handle codes 15 to 22 separately.
- Compressed the raw CSV to gzip. Result: 29.2 MB.
- Set up git repository structure: `data/raw/`, `docs/`, `.gitignore`.
- Committed plan, data snapshot, data dictionary and DOHMH guidance document.

### 2026-12-12

- Imported the snapshot into Power Query. Extracted the `.gz` to CSV via 7-Zip, then loaded through Data → Get Data → From Text/CSV.
- Confirmed 294,754 rows and 27 columns. Nine columns beyond the documented 18 are Socrata geographic enrichment (Location, Latitude, Longitude, Community Board, Council District, Census Tract, BIN, BBL, NTA). Not used in the analysis.
- Profile A (inspection types): gradable strings match DOHMH documentation exactly. `Cycle Inspection / Initial Inspection` = 157,894 rows at violation grain.
- Profile B (actions): three gradable strings match DOHMH documentation exactly.
- Profile C1: 31,526 distinct CAMIS.
- Profile C2: inspection dates range 2007-08-10 to 2026-12-02. Year distribution shows 96.4% of records in 2023-2026 and a 0.6% pre-2023 tail. COVID pause window (2020-2021) overlaps 306 rows, 0.1% of the dataset.
- Profile C3: all 4,150 blank-`INSPECTION TYPE` rows are dated 1900-01-01. Confirmed as pre-inspection permit records.
- Profile C4: SCORE null = 17,540 (5.95%), SCORE zero = 2,495 (0.85%) across the full dataset. Initial-only rates to be confirmed in Phase 2.
- Profile C5: GRADE distribution across all rows: blank 150,208; A 97,842; B 17,767; C 12,602; N 10,290; Z 5,367; P 678. The 51% blank rate empirically confirms D-06: most initial inspections do not produce a grade.

### 2026-12-12 (continued)

- T1.3 grain check. Sampled CAMIS 50048350 on 2026-09-18 (27 violation rows). Finding: the same CAMIS and INSPECTION DATE can carry multiple INSPECTION TYPE values (Administrative Miscellaneous, Inter-Agency Task Force, Smoke-Free Air Act). SCORE varies by inspection type on the same date. Grain is therefore per-violation within an inspection, where an inspection is identified by CAMIS + INSPECTION DATE + INSPECTION TYPE. This finding is reflected in the T2.3 update.
- T1.3 clean-inspection check. Filtered ACTION to "No violations were recorded" (2,957 rows). 2,766 are single-row inspections with blank VIOLATION CODE, matching DOHMH documentation. 191 rows have non-blank codes, all in the 15-22, 19-xx, or 28-xx administrative range, and all carry zero points. These are interpreted as same-day special-program co-occurrences where the ACTION reflects a different inspection on the same date. They are excluded by the Cycle Initial filter and do not affect the analysis.
- Phase 1 complete. All verification items resolved except V-05 (Phase 3).

### 2026-12-13

- T2.1 complete. `Gradable_Inspections` = 264,491 rows; `CycleInitial_Inspections` = 157,872 rows. The 22 row reduction from the Profile A Cycle Initial count (157,894) is fully accounted for by the date filter, not the action filter.
- T2.2 complete. The 22 excluded Cycle Initial records are all pre-2010 (dates 2007-08-10, 2007-08-28, 2009-05-28), all with action "Violations were cited", all predating the letter grading program start (2010-07-27). These records use the pre-2010 violation code taxonomy and do not carry grades, confirming that the DOHMH date criterion correctly excludes them. The 4,150 pre-inspection (1/1/1900) records are excluded by the type filter, as documented in Phase 1.
- Minimum inspection date in `CycleInitial_Inspections` is 2014-03-06.
- T2.3 complete. Two analysis layers built from `CycleInitial_Inspections`:
  - `Inspections_CycleInitial`: 46,816 unique inspections, deduplicated on CAMIS + INSPECTION DATE + INSPECTION TYPE. Columns: CAMIS, DBA, BORO, CUISINE DESCRIPTION, INSPECTION DATE, ACTION, SCORE, GRADE, INSPECTION TYPE.
  - `Violations_CycleInitial`: 157,560 violation rows, filtered to the two violation-citing actions.
  - Action breakdown in the deduped layer: 45,892 "Violations were cited"; 612 "Establishment Closed by DOHMH"; 312 "No violations were recorded". Totals to 46,816.
  - Score band distribution (Q1): 0 = 372 (0.8%); 1-13 = 27,862 (59.5%); 14-27 = 10,249 (21.9%); 28+ = 8,333 (17.8%). Approximately 40% of Cycle Initial Inspections score 14 or higher, confirming the business framing around the 14-point threshold.
  - No null SCOREs remain in the deduped layer. Nulls in the full dataset were concentrated in non-gradable inspection types.
- T2.5 complete. Three data quality profiles:
  - Cuisine: no nulls. Top 22 cuisines (≥500 inspections) cover 84.2% of the data. 44 cuisines have under 100 inspections (1,597 rows total, 3.4%). Smallest entries are data artefacts (e.g. "Chimichurri" 1, "Haute Cuisine" 1, "Not Listed/Not Applicable" 12).
  - Borough: Manhattan 17,700; Brooklyn 12,047; Queens 10,833; Bronx 4,514; Staten Island 1,682; "0" 40 (0.09%). Totals to 46,816.
  - Score/GRADE consistency: 97.0% of 1-13 scores carry Grade A; 97.6% of 14+ scores carry blank grade. The 2-3% anomaly rate matches DOHMH's documented inconsistency. This empirically confirms D-06 and provides the README evidence that GRADE cannot be the outcome variable for initial inspections.
- T2.6 complete. `Inspections_CycleInitial` and `Violations_CycleInitial` loaded to the workbook Data Model for Phase 3 PivotTable use.

### 2026-12-15

- T2.4 structural layer complete. `Violations_CycleInitial` (157,560 rows) exists with full violation detail for code-level analysis. Administrative code exclusion is handled by the filter in `Q2_ViolationRanking` (D-19) rather than by a separate step in the base layer, so the base retains all violations for flexibility.
- T3.1 complete. `ScoreBand` derived column added to both `Inspections_CycleInitial` and `Violations_CycleInitial`. Data Model refreshed. Q1 PivotTable built on the `Q1 Score Distribution` sheet: 0 (372, 0.8%); 1-13 (27,862, 59.3%); 14-27 (10,249, 21.9%); 28+ (8,333, 18.0%). Grand total 46,816. Approximately 40% of Cycle Initial Inspections score 14 or higher, confirming the business framing around the 14-point threshold.
- T3.2 complete. `Q2_ViolationRanking` built with frequency x mean score lift as primary criterion (D-17) and lift ratio as secondary discriminator. `Q2_Totals`: TotalInspections=46,816; Total14Plus=18,582; Total1to13=27,862; TotalSumSCORE=818,037.
- Top 10 codes by RankingScore: 08A 147,545; 02G 102,506; 02B 70,883; 04L 68,916; 06C 57,480; 04N 51,263; 05D 46,824; 04A 40,084; 04H 38,213; 06D 36,614. Score lift for 08A is 14.1 (inspections citing 08A average 14.1 points higher than inspections not citing it); lift ratio 4.3 (08A appears 4.3x more proportionally in 14+ than in 1-13). RankingScore is frequency x score lift, an associative measure, not a causal contribution; the README must state this.
- `Q2_AdminSummary` resolves V-08. Administrative codes present in Cycle Initial Inspections are 28-xx only: 28-06 (1,037 citations), 28-05 (278), 28-07 (11). The DOHMH "codes 15 to 22" range is absent from this population, concentrated in excluded inspection types (Smoke-Free Air Act, plastic straws, healthy-eating posting). D-18 recorded.
- `Q2_ViolationRanking` filtered to exclude hyphenated NN-NN codes and blank codes (D-19). Row count 67. `22F` (1 occurrence, ranking score 0) retained as an ambiguous old-format code, to be noted in README.
- D-18, D-19, V-08 added to journal.
- T3.3 complete. CRITICAL FLAG added to `Q2_CodeStats` grouping. Row count changed from 67 to 68 because code 09A appears in the data with both Critical and Not Critical flags (09A Critical: 179 citations; 09A Not Critical: 368). This is a data quality observation; 09A is a minor code and the split does not affect the top 15 ranking.
- Critical share by band (`Violations_CycleInitial`, n=157,560):
  - 0-13: 27,251 critical (44.8%), 33,503 not critical (55.2%)
  - 14+: 60,650 critical (62.7%), 36,154 not critical (37.3%)
  - Critical violations are 17.9 percentage points more prevalent in 14+ inspections. Q3 answered at aggregate level.
- Top critical codes by LiftRatio (CountAll >= 30): 05F 281.1; 04F 49.1; 05A 36.0; 05H 27.8; 06G 15.6; 05E 12.6; 05C 9.1; 03B 8.7; 03A 8.1; 04M 8.0. The 05x family (plumbing and sewage) dominates the top of the discrimination ranking. 05F appears in only 2 citations in the 1-13 band against 375 in 14+.
- T3.4 complete. Cuisine and borough segmentation with `TotalInspections >= 200` threshold (D-16). 34 cuisines pass; 5 boroughs pass; 40 records with BORO = "0" excluded.
- Cuisine 14+ rate ranges from 17.8% (Donuts) to 63.6% (Indian), a 45.8 pp spread. Borough 14+ rate ranges from 37.8% (Manhattan) to 44.9% (Staten Island), a 7.1 pp spread. Cuisine variation is roughly 6x the borough variation. Cuisine matters far more than location.
- Cuisine critical share ranges from 46.3% (Hamburgers) to 60.8% (Thai), a 14.5 pp spread. Borough critical share ranges from 54.8% (Bronx) to 60.2% (Staten Island), a 5.4 pp spread.
- Notable divergence: Coffee/Tea has a low 14+ rate (28.0%) but a middle critical share (54.0%). Donuts (17.8% / 50.0%) and Salads (22.5% / 50.5%) show the same pattern. Cuisines in this group have critical citations without accumulating to failure. Plausible explanation: critical citation mix concentrated in lower-point critical codes. Cannot confirm without condition-level point schedule (D-17). Worth noting in README.
- Borough story is mixed. Staten Island has the highest 14+ rate and critical share but is a small sample (n=1,682). Bronx has the lowest critical share but second-highest 14+ rate. Manhattan has the lowest 14+ rate but middle critical share. No clean borough narrative, which supports focusing operator guidance on cuisine rather than location.
- T4.1 complete. Concentration curve built on `Q2_ViolationRanking` (68 rows after the 09A split from T3.3). TotalRankingScore = 928,446.34. Cumulative share of total score association:
  - Top 5 codes: 48%
  - Top 10: 71%
  - Top 15: 83%
  - Top 20: 91%
  - Top 30: 97%
  - Top 50: 100%
- The curve shows strong Pareto concentration. The top 10 codes account for 71% of the total, top 20 for 91%. This supports a focused operator checklist of roughly 15-20 codes rather than a comprehensive list. Q5 answered: risk association is highly concentrated.
- Chart built as scatter (X = rank, Y = cumulative share) on Q5 Concentration sheet.

### 2026-12-16

- T4.2 complete. Frequency-versus-severity matrix on `T4.2_FrequencySeverity` (68 rows). Quadrant boundaries: CountAll >= 500 separates high-frequency from low-frequency; ScoreLift > 10 separates high-severity from low-severity. Initial threshold of ScoreLift > 20 was too high and produced an empty high-frequency/high-severity quadrant; lowered to 10.
- Quadrant counts: High frequency, high severity = 14; Low frequency, high severity = 19; High frequency, low severity = 18; Low frequency, low severity = 17.
- Top 10 codes by ScoreLift (highest association with failing inspections): 03E (43.0), 07A (39.5), 05A (39.5), 04F (37.8), 05F (36.7), 05H (28.6), 05C (27.7), 05E (27.4), 05B (19.6), 05D (19.0). All critical. The 05x family (plumbing, sewage, hand washing) dominates the top of the severity ranking.
- Bottom codes by ScoreLift: 10F (-0.007), 04I (-1.14), 10I (-4.16), 22F (-7.47). 10F is the most common code (24,587 citations) and has essentially zero lift, confirming it is a background code that appears regardless of inspection outcome.
- Scatter chart built on Q6 Frequency Severity sheet: two series (Critical in red, Not Critical in blue), legend, axis titles, log scale on X axis to spread the low-frequency cluster.

### 2026-12-17

- T5.1 complete. Findings mapped to questions:

| Question | Finding | Source |
|----------|---------|--------|
| Q1 | 14+ rate on Cycle Initial = 39.7% (18,582 / 46,816). 59.3% score 1-13, 17.8% score 28+. | Q1 sheet, T2.3 |
| Q2 | Top 10 codes by frequency x score lift: 08A, 02G, 02B, 04L, 06C, 04N, 05D, 04A, 04H, 06D. | Q2_ViolationRanking |
| Q3 | Critical share: 62.7% in 14+ vs 44.8% in 0-13, a 17.9 pp difference. Top discriminating critical codes are 05x plumbing and sewage codes with LiftRatio 9 to 281. | T3.3_CriticalCodes |
| Q4 | Cuisine 14+ rate spans 17.8% to 63.6% (45.8 pp); borough spans 37.8% to 44.9% (7.1 pp). Cuisine matters about 6x more than borough. | Q4 Segmentation |
| Q5 | Top 10 codes account for 71% of total score association; top 20 for 91%. Strong concentration. | Q5 Concentration |
| Q6 | 19 codes are low-frequency high-severity, dominated by 05x plumbing and sewage codes. 10F is the most common code and has essentially zero lift. | Q6 Frequency Severity |

- T5.2 complete. Three independent recomputations:
  - Total inspections: PivotTable count of CAMIS on the data model = 46,816. Matches T2.3.
  - 08A citations: direct filter on Violations_CycleInitial = 14,182 rows. Q2_CodeStats reported 14,169. Difference of 13 is exact duplicate rows on CAMIS + INSPECTION DATE + INSPECTION TYPE + VIOLATION CODE. Verified by inspecting 13 duplicate groups (all RowCount = 2) and one detail group (CAMIS 50152084, 2026-02-09, 08A), where all columns are identical. Dedup in Q2_CodeStats was correct: it counts inspections citing the code once, which is the intended grain for frequency and MeanCiting.
  - Critical share in 14+: filtered Violations_CycleInitial to ScoreBand 14-27 and 28+, grouped by CRITICAL FLAG. Critical 60,650; Not Critical 36,154; total 96,804; share 62.65%. Matches T3.3.

- T5.3 complete. Sample-size thresholds confirmed. Cuisine: 34 of 79 cuisines meet n>=200, covering 93.2% of inspections. Borough: all 5 boroughs meet n>=200; 40 BORO="0" records excluded. T3.3 critical codes: all reported have CountAll >= 30; codes with Count1to13 < 10 are flagged as "smoking guns" per D-20 rather than shown with raw LiftRatio.

- T5.4 complete. Limitations per finding:

  Q1: Score reflects post-adjudication values where adjudication has occurred; original inspection scores may differ. The dataset removes closed restaurants, so 14+ rates reflect surviving establishments active as of the 2026-12-06 pull.

  Q2: Score lift is associative, not causal. A code that appears in failing inspections often does so alongside other severe codes; the lift reflects co-occurrence, not the code's individual point contribution. The DOHMH point schedule assigns points per condition level (I-V), which is not recorded in the dataset (D-17). The ranking is a signal-strength measure, not a points-contribution measure.

  Q3: Critical flag is a binary DOHMH designation. It does not capture the number of critical violations per inspection or the condition level at which each was cited. Code 09A appears in the data with both Critical and Not Critical flags (data inconsistency, noted in T3.3).

  Q4: Cuisine description is self-reported and partly optional. 44 cuisines have fewer than 200 inspections and are excluded from the segmentation. Staten Island has a smaller sample (n=1,682); small-borough rates may be unstable. Borough and ZIP code disagree for some records. Cuisine and borough are not independent: certain cuisines concentrate in certain boroughs, and the segmentation does not control for this. Bivariate cuisine and borough comparisons are descriptive, not controlled.

  Q5: Concentration depends on the ranking criterion. Using frequency x score lift (D-17), the top 10 codes account for 71%. If the criterion were raw frequency, concentration would be lower. The concentration finding is specific to the severity-weighted measure, not a general property of violations.

  Q6: LiftRatio for codes with Count1to13 < 10 (for example 05F: 2 in 1-13, 375 in 14+) is arithmetically correct but driven by tiny denominators and is presented as "smoking gun" per D-20. These codes may not generalize to other datasets or time periods. The quadrant boundaries (CountAll >= 500, ScoreLift > 10) are analyst choices, not DOHMH-defined categories.

  Cross-cutting: Findings reflect the 2026-12-06 snapshot (D-07). The dataset updates daily and rolls a three-year window; exact counts and rankings will shift on refresh. The pipeline is reproducible against a new pull, but the reported figures are tied to the snapshot.

### 2026-12-17 (Phase 6)

- T6.1 complete. Operator Checklist sheet built with two loaded tables and four narrative blocks.
  - Priority codes: top 15 by RankingScore (from Q2_ViolationRanking via T4.2_FrequencySeverity). Ranked 1-15: 08A, 02G, 02B, 04L, 06C, 04N, 05D, 04A, 04H, 06D, 04M, 10B, 10G, 04K, 08C. Descriptions joined via VLOOKUP from T6 Lookup.
  - Smoking-gun codes: 5 critical codes with Count1to13 < 10 and CountAll >= 30. Codes: 05A, 04F, 05F, 05E, 06G. Descriptions joined.
  - Cuisine risk tier from T3.4: 8 cuisines above 50% 14+ rate, 8 below 35%, remaining moderate. Borough range 37.8% to 44.9%.
- T6.2 complete. Concentration summary block added below chart on Q5 Concentration sheet: top 10 = 71%, top 20 = 91%, top 30 = 97%, top 50 = 100%.
- T6.3 complete. Method and Notes sheet built with eight sections: project overview, data source, filter logic, definitions, key decisions (D-06, D-07, D-13, D-17, D-18, D-20, D-21), QA verification, limitations, and refresh instructions. Workbook is now self-documenting.

### 2026-12-18

- T7.1 complete. README.md written and committed. Covers business context, the six questions, data and scope, approach, findings for Q1-Q6, operator checklist, validation, limitations, and reflection. Numbers cross-checked against journal outputs.
- T7.2 complete. Section 14 completion checklist ticked in PROJECT_PLAN.md. All fifteen items confirmed satisfied against the deliverable.
- T7.3 complete. Interview-readiness self-test run against the eight standard questions (why score bands not grades, what ScoreLift is and why it is not causal, why not point contribution, where 39.7% comes from, why 08A ranks first but 05F is the smoking gun, why cuisine matters more than borough, what the 13-row T5.2 discrepancy means, what Python would improve). All answered without reference to the workbook.
- Project closed.

---

## Decisions and reasoning

### D-01

Restrict analysis to Cycle Initial Inspections.

**Reasoning:** Inspection types are not comparable to each other. The initial inspection is the decision-relevant event for an operator, because it is the one that determines whether they stay in the A lane or get pushed into a re-inspection.

### D-02

Use Power Query for the transformation pipeline rather than manual filtering.

**Reasoning:** Every transformation is recorded as a named step, so a reviewer can see exactly what was done and re-run it against a fresh pull. Manual filtering leaves no such trail.

### D-03

Rank violations by an explicit criterion rather than raw frequency alone.

**Reasoning:** Frequency on its own mixes common small violations with rarer ones that carry more points. Q6 depends on keeping frequency and severity separate.

### D-04

Working title: "The 14-Point Cliff: What Drives NYC Restaurant Inspection Grades, and How Operators Can Prepare."

**Reasoning:** The 14-point threshold is the documented A cut-off on initial inspections and the point at which re-inspection is triggered. It is specific, it is factual, and it points at a decision. Subtitle to be revisited in Phase 3 once the findings are real.

### D-05

Analysis is scoped as a snapshot, not a live monitoring system.

**Reasoning:** The dataset updates daily and rolls a three-year window. Exact counts and rankings will drift on refresh. The dataset of record is the pull made on 2026-12-06. The pull date, maximum RECORD DATE and maximum INSPECTION DATE are recorded in the snapshot reference and reported in the README. Power Query remains refreshable, but the reported findings are tied to the snapshot.

### D-06

Analysis of initial inspections uses SCORE bands (0-13, 14-27, 28+), not the GRADE field.

**Reasoning:** DOHMH documentation states that on Cycle Initial Inspections, GRADE is populated as A only when SCORE is 13 or below. A B or C grade is assigned at re-inspection, not at initial inspection. Using GRADE to define "B/C outcomes" on initial inspections would misrepresent the data. Score bands are the correct outcome variable for initial-inspection analysis.

### D-07

Filter logic follows the full DOHMH gradable-inspection definition: INSPECTION TYPE, ACTION and INSPECTION DATE criteria applied together.

**Reasoning:** Inspection type alone is not sufficient. DOHMH specifies three combined criteria. The exact ACTION strings will be confirmed from the profile rather than assumed.

### D-08

Violation codes 15 to 22 are excluded from the point-contribution ranking and reported separately as an administrative and special-programs category.

**Reasoning:** DOHMH documentation states these codes do not contribute to SCORE or GRADE. Including them in a point-based ranking would produce false zeros and distort the operator checklist.

### D-09

The dataset window is defined by the maximum INSPECTION DATE in the data, not by calendar date.

**Reasoning:** DOHMH documentation describes the window as "up to three years prior to the most recent inspection," which is defined by the data rather than the calendar. Both the maximum RECORD DATE and the maximum INSPECTION DATE are recorded in the snapshot reference.

### D-10

Read the pipeline source from the committed gzip snapshot, not the live API.

**Reasoning:** The exact dataset is committed to the repository, so anyone can reproduce the analysis against identical data without a credential. The API endpoint is documented in the README as an optional refresh path for a reviewer who wants newer data. This makes the workbook credential-free and committable.

### D-11

Compress the raw CSV with gzip rather than using Git LFS or a GitHub Release asset.

**Reasoning:** Git LFS on a free personal account provides limited bandwidth, and each clone consumes it. A Release asset stays in the repo's release page but is not part of the repository, so a reviewer who clones does not automatically get the data. A committed `.gz` file is small (29.2 MB), stays in the repository, and decompresses cleanly in Power Query.

### D-12

Pre-permit (Operational) inspections are excluded from the analysis.

**Reasoning:** DOHMH classifies them as gradable, and they appear in the dataset with the same score and grade mechanics as Cycle Initial Inspections. However, they occur before a restaurant enters the regular inspection cycle, at a different point in its lifecycle. Including them would confound the analysis: a pre-permit operational inspection reflects a recently opened establishment that may still be in setup, not a running restaurant approaching its first annual cycle inspection. The business question is about the first Cycle Inspection, so the scope is restricted to it.

### D-13

The snapshot's maximum RECORD DATE (2026-12-04) lags the pull date (2026-12-06) by two days.

**Reasoning:** the dataset is a daily export, and the most recent record predates the pull by a small margin. The lag is an artefact of the export schedule, not an error. The snapshot reference records both dates so the exact state of the data at pull time is unambiguous.

### D-14

Deduplication to the inspection grain uses CAMIS + INSPECTION DATE + INSPECTION TYPE, not CAMIS + INSPECTION DATE alone.

**Reasoning:** T1.3 confirmed that the same restaurant can have multiple inspection types on the same date, each with its own score and its own violation rows. Within the Cycle Initial filter, INSPECTION TYPE is constant, so CAMIS + INSPECTION DATE would functionally suffice, but including INSPECTION TYPE in the key documents the true inspection grain and protects against accidental cross-type deduplication if the filter is later changed.

### D-15

The 22 pre-2010-07-27 Cycle Initial records are excluded by the date filter, not retained with a flag.

**Reasoning:** DOHMH's gradable-inspection definition explicitly sets INSPECTION DATE on or after July 27, 2010, because the letter grading program began on that date. The excluded records use a different violation code taxonomy (old three-character codes with shorter descriptions), carry no grades, and are not comparable to post-2010 inspections. Retaining them would require a special-casing rule with no analytical benefit.

### D-16

Cuisine segmentation uses a minimum sample-size threshold of 200 inspections per cuisine.

**Reasoning:** 34 cuisines meet this threshold, covering 93.2% of inspections. A threshold of 500 would exclude meaningful segments (Indian, Mediterranean, Middle Eastern, Thai) unnecessarily; a threshold of 100 would include cuisines with unstable rates. Cuisines under 200 are grouped into "Other cuisines (n < 200)" and flagged as such in any segmentation output.

### D-17

Q2 violation ranking uses frequency × average score lift as the primary criterion.

**Reasoning:** the DOHMH point schedule assigns points per violation based on condition level (I-V), but the dataset does not record the condition level for each citation. Exact point contribution per violation is therefore not computable. Frequency × score lift (the difference between the average inspection score when the code is present and when it is absent) measures total association with higher scores using data that is available. Lift (relative frequency in 14+ vs 1-13 inspections) is presented as a secondary discriminator. The limitation that this is associative, not causal, is stated in the README.

### D-18

The administrative code boundary in Cycle Initial Inspections is 28-xx, not the DOHMH "codes 15 to 22" range.

**Reasoning:** Q2_AdminSummary shows Cycle Initial Inspections cite only 28-xx administrative codes. The 15-22 codes documented in DOHMH guidance do not appear in this population because they are concentrated in inspection types excluded from this analysis (Smoke-Free Air Act, plastic straws, healthy-eating posting). The DOHMH range is not incorrect, but it is not applicable here. The empirical boundary within the Cycle Initial analysis is 28-xx, and those codes are excluded from the ranking per the plan.

### D-19

Q2_ViolationRanking is filtered to exclude hyphenated (NN-NN) codes and blank-code rows.

**Reasoning:** the plan's separation of administrative codes requires the ranking to contain only scored codes. The hyphenated format is the empirical marker of the admin category in this population. 22F remains in the ranking (single occurrence, ranking score 0, no effect) as an ambiguous old-format code; its status is noted in the README.

### D-20

In the T6.1 operator checklist, critical codes with Count1to13 < 10 are presented as "smoking gun" codes rather than with a raw LiftRatio.

**Reasoning:** LiftRatio for such codes is arithmetically valid but driven by tiny denominators. 05F appears in 2 citations in the 1-13 band and 375 in 14+, giving a LiftRatio of 281.1. Presenting the raw number gives false precision. The substantive signal, that the code is essentially absent from passing inspections, is what matters operationally. The checklist will present these codes as "appears almost exclusively in 14+ inspections" rather than a numeric lift ratio.

### D-21

Frequency-versus-severity quadrant boundary uses CountAll >= 500 for frequency and ScoreLift > 10 for severity.

**Reasoning:** CountAll = 500 separates the 20 highest-frequency codes from the long tail (natural gap in the frequency distribution). ScoreLift > 10 identifies the 33 codes whose presence is associated with a 10-point or higher mean score difference. An earlier threshold of ScoreLift > 20 produced an empty high-frequency/high-severity quadrant, which contradicted the T3.2 ranking where the top codes have ScoreLift of 11-19. Lowering to 10 places the T3.2 leaders in the correct quadrant and produces a balanced 14/19/18/17 distribution.

---

## Pending verification

V-01. Resolved 2026-12-12. 294,754 rows; 31,526 distinct CAMIS.

V-02. Resolved 2026-12-12. Inspection type strings match DOHMH documentation exactly. Four gradable types present: Cycle Inspection / Initial Inspection (157,894); Cycle Inspection / Re-inspection (56,600); Pre-permit (Operational) / Initial Inspection (39,755); Pre-permit (Operational) / Re-inspection (10,269).

V-03. Resolved 2026-12-12. Action strings match DOHMH documentation exactly. Three gradable values present: Violations were cited (273,923); Establishment Closed by DOHMH (10,924); No violations were recorded (2,957). Two non-gradable lifecycle values present: re-opened (1,580); re-closed (1,220).

V-04. Resolved 2026-12-12. Inspection dates range 2007-08-10 to 2026-12-02. Year distribution shows 96.4% of records in 2023-2026 and a 0.6% pre-2023 tail. COVID pause window (2020-2021) overlaps 306 rows, 0.1%. Negligible; no filter applied.

V-05. Resolved 2026-12-15. Top 10 codes account for 71% of total score association; top 20 for 91%.

V-06. Resolved in aggregate 2026-12-12. SCORE null 17,540 (5.95%); SCORE zero 2,495 (0.85%) across the full dataset. GRADE blank 150,208 (51%). Initial-only rates to be confirmed in Phase 2 after the type and action filters are applied.

V-07. Resolved 2026-12-12. CSV extracted from the gzip snapshot loaded into Power Query with 294,754 rows, matching the extraction count. Decompression integrity confirmed.

V-08. Resolved 2026-12-15. Administrative code boundary determined empirically. The DOHMH "codes 15 to 22" range is absent from Cycle Initial Inspections; only 28-xx codes appear (28-06: 1,037 citations; 28-05: 278; 28-07: 11). Codes 22F (1) and blank (2) are also present but negligible. The 15-22 codes appear predominantly in inspection types excluded from this analysis (Smoke-Free Air Act, plastic straws, healthy-eating posting). Administrative NN-NN codes and blank codes are excluded from Q2_ViolationRanking; 28-xx codes are reported in Q2_AdminSummary.

---