 # PROJECT PLAN — The 14-Point Cliff: What Drives NYC Restaurant Inspection Grades, and How Operators Can Prepare

## 1. Project background and business context

The NYC Department of Health and Mental Hygiene (DOHMH) inspects restaurants at least annually under Article 81 of the NYC Health Code. Inspections are scored, and a lower score is better. A score under 14 on an initial inspection produces a Grade A, which is the grade that appears on the window. A score of 14 or higher on an initial inspection does not produce a B or C directly. It triggers a re-inspection no less than seven days later, and the B or C grade is only assigned at that point. The restaurant is issued a Grade Pending card in the meantime.

So for an operator, the practical target is simple to state: score under 14 on the first visit and avoid the re-inspection cycle. What is less clear is which violation categories push a score to 14 or higher, and whether the answer differs by cuisine or borough. Most operators have no systematic, evidence-based view of this, and the first graded visit is a stressful event with real reputational and operational consequences.

At the same time, DOHMH and multi-site operators face a resource allocation question. If violation risk is concentrated in a small number of codes or in particular segments, preventive effort can be directed more efficiently than a blanket "be more careful" message.

This project addresses both questions from a single analytical foundation.

---

## 2. Business problem

Two connected stakeholders and decisions:

Primary: restaurant operator (new or early-stage). Decision: where should we concentrate staff training, cleaning routines and infrastructure checks before our first graded Cycle Inspection, so that we score under 14 and avoid re-inspection?

Secondary: operations or policy analyst (restaurant group, DOHMH-adjacent, or public-health analyst). Decision: are there violation categories, cuisines or boroughs where risk is structurally concentrated, such that preventive resources should be allocated differentially?

---

## 3. Objectives

- O1. Establish the distribution of scores on Cycle Initial Inspections, and the proportion of inspections falling in the 0-13, 14-27 and 28+ bands.

- O2. Identify the violation codes that most often appear in inspections scoring 14 or higher, ranked by an explicit, defensible criterion.

- O3. Quantify the association between critical violation codes and scoring 14 or higher.

- O4. Determine whether the violation mix differs meaningfully by cuisine type and borough, and identify where segmentation is supported by sufficient sample size.

- O5. Test whether violation risk is concentrated (a small number of codes accounting for a large share of the total score association) and whether frequency and severity diverge, meaning some less common codes carry disproportionate score association.

- O6. Translate O1-O5 into an operator-facing decision-support checklist and a risk-concentration summary.

---

## 4. Analytical questions

Tier 1 (operator-facing):

- Q1. On Cycle Initial Inspections, what share of inspections score 0-13, 14-27, or 28+?

- Q2. Which violation codes appear most often in inspections scoring 14 or higher, and how strongly is each associated with higher scores? Administrative NN-NN codes are reported separately.

- Q3. Which critical violation codes are disproportionately present in inspections scoring 14+ compared to those scoring 0-13?

- Q4. Does the violation mix differ by cuisine type and borough, and in which segments is the difference supported by adequate sample size?

Tier 2 (risk-concentration overlay):

Q5. What share of total score association is accounted for by the top-N violation codes? Is the association concentrated?

- Q6. Are there codes that are rare but strongly associated with high scores or closures, meaning frequency alone underrepresents their severity?

---

## 5. Scope

**In scope:**

- Cycle Inspection / Initial Inspection records only.
- Violation-level analysis of codes, descriptions, critical flag and point contribution.
- Segmentation by cuisine and borough where sample size permits.
- Descriptive and associative analysis.
- Decision-support workbook and operator checklist.

**Out of scope:**

- Year-over-year trend analysis. DOHMH documentation states explicitly that the dataset is not appropriate for historical comparison because closed restaurants are removed and scores are revised through adjudication.
- Predictive modeling or risk scoring of individual restaurants.
- Causal claims linking a violation to a score outcome.
- Naming or ranking individual establishments.
- Re-inspection, compliance, smoke-free-air, trans-fat and pre-permit inspections.
- Administrative codes in the NN-NN format in the score-lift ranking. These are analysed as a separate administrative category. The exact boundary of the category is identified empirically from the data rather than assumed from DOHMH's documented "codes 15 to 22" shorthand.

---

## 6. Data sources and suitability

**Primary source:** DOHMH New York City Restaurant Inspection Results (NYC Open Data, dataset 43nn-pn8j), published under an open data licence.

**Secondary source:** "About Restaurant Inspection Data from NYC Open Data," a DOHMH guidance document that defines gradable inspections, explains the letter-grading program, and documents known data quality issues. This is the authoritative reference for how the data should be interpreted.

**Reference:** DOHMH data dictionary for dataset 43nn-pn8j, included in the repository at `docs/DOHMH_Data_Dictionary.xlsx`. Used to confirm column definitions, allowable values, and field semantics.

**Committed snapshot:** `data/raw/DOHMH_New_York_City_Restaurant_Inspection_Results_20261206.csv.gz`. The file is gzip-compressed to stay within repository size limits and is decompressed within the Power Query pipeline. It is a static pull from the NYC Open Data endpoint and is not refreshed by the analysis itself.

**Record grain:** one row per cited violation per inspection. Restaurants with no violations appear as a single row with the ACTION field indicating no violations recorded.

**Key fields:** CAMIS, DBA, BORO, CUISINE DESCRIPTION, INSPECTION DATE, INSPECTION TYPE, ACTION, VIOLATION CODE, VIOLATION DESCRIPTION, CRITICAL FLAG, SCORE, GRADE, GRADE DATE. GRADE is retained for reference but is not used as the outcome variable.

**Data quality considerations carried into preparation:**

- Initial inspections only issue an A grade when SCORE is 13 or below. A B or C is assigned at re-inspection, not at initial inspection. Using GRADE to define "B/C outcomes" on initial inspections would misrepresent the data.
- SCORE and GRADE can be inconsistent due to upstream administrative corrections. DOHMH documents this.
- SCORE reflects post-adjudication values where adjudication has occurred, and pre-adjudication values otherwise.
- Violation codes 15 to 22 carry zero points and do not contribute to SCORE or GRADE.
- Inspection type must be filtered using all three DOHMH gradable-inspection criteria: INSPECTION TYPE, ACTION and INSPECTION DATE.
- Borough and ZIP code may disagree for some records.
- Inspection dates of 1/1/1900 indicate the establishment has not yet been inspected.
- Cuisine description is self-reported and partly optional.
- The dataset covers "up to three years prior to the most recent inspection," which is defined by the data rather than the calendar.

**Items to verify during profiling rather than assume:**

- V-01: actual row count and distinct CAMIS count.
- V-02: exact INSPECTION TYPE strings in the data match DOHMH documentation.
- V-03: exact ACTION strings in the data match DOHMH documentation.
- V-04: minimum and maximum INSPECTION DATE, to confirm the COVID pause (March 2020 to July 2021) does not overlap the analysis window.
- V-05: share of violations accounted for by top-N codes.
- V-06: SCORE null rate on initial inspections, and how N, Z and P grades behave in the data.

---

## 7. Methodology

**Primary lifecycle:** CRISP-DM.

- **Business Understanding:** Sections 1 through 6 of this plan. The phase outputs are the business context, the two stakeholder decisions, the objectives, the analytical questions, the scope, and the data suitability assessment. The plan itself is the phase deliverable.
- **Data Understanding:** import and profile in Power Query. Confirm inspection-type distribution, action-value distribution, score distribution, null rates, and record grain.
- **Data Preparation:** apply the full DOHMH gradable-inspection criteria (inspection type, action, date), deduplicate to one row per inspection for the score-level layer, preserve violation detail for the code-level layer, exclude codes 15 to 22 from point ranking, derive helper fields, validate.
- **Modeling:** not applicable. This is a descriptive and associative analysis, not a predictive one. The phase is documented as adapted rather than omitted.
- **Evaluation:** validate each finding against the originating question, recompute headline figures by a second method.
- **Deployment:** delivery of the decision-support workbook and README. "Deployment" here means handing over a working analyst deliverable, not running a live system.

**Supporting framework:** DAMA-DMBOK.

- **Data Quality Management:** profiling and validation rules applied during preparation, documented in the workbook and journal.
- **Metadata Management:** every derived field and filter documented so a reviewer can trace any figure back to the source.
- Other knowledge areas are applied only where they materially improve the work, not for their own sake.

---

## 8. Tools and technologies

Excel desktop for the analysis and the deliverable workbook. Power Query for the import and transformation pipeline. PivotTables and PivotCharts for aggregation and presentation.

Power Query is preferred over manual filtering because every transformation is recorded as a step. Anyone opening the workbook can see exactly what was done and re-run it against a fresh pull. That matters for a project that claims reproducibility.

---

## 9. Expected solution and deliverables

Deliverable 1, decision-support workbook (Excel):

- Reproducible Power Query pipeline with the full DOHMH gradable-inspection criteria visible as steps.
- Score distribution summary (Q1).
- Ranked violation analysis for inspections scoring 14 or higher (Q2), using frequency x mean score lift as the ranking criterion, with administrative NN-NN codes reported separately.
- Critical-flag comparison, 0-13 vs 14+ (Q3).
- Cuisine and borough segmentation with small-sample segments flagged (Q4).
- Concentration and frequency-versus-severity views (Q5, Q6).
- Operator checklist derived from the above.

Deliverable 2, README.md: business context, problem, questions, analysis, findings, solution, limitations, and how to reproduce.

The workbook is a validated descriptive analysis and a proposed decision-support tool. It is not an implemented intervention. No business outcome will be claimed.

---

## 10. Project phases and tasks

**Phase 0, Initialization**

- T0.1 Agree business problem and stakeholders.
- T0.2 Agree scope, success criteria, deliverables.
- T0.3 Incorporate DOHMH guidance.
- T0.4 Create PROJECT_PLAN.md and PROJECT_JOURNAL.md.


**Phase 1, Data Understanding**

- T1.1a Record pull date. After import, record maximum RECORD DATE and maximum INSPECTION DATE in the journal as the snapshot reference.
- T1.1b Connect Power Query to the local snapshot at `data/raw/DOHMH_New_York_City_Restaurant_Inspection_Results_20261206.csv.gz`
- T1.2 Profile: row count, distinct CAMIS, inspection-type distribution, action-value distribution, date range, null rates on key fields.
- T1.3 Confirm record grain by inspecting a sample of CAMIS with multiple violations in one inspection.
- T1.4 Record profile findings in the journal and resolve V-01 to V-06.

**Phase 2, Data Preparation**

- T2.1 Apply the full DOHMH gradable-inspection criteria: INSPECTION TYPE in (Cycle Inspection / Initial Inspection, Cycle Inspection / Re-inspection, Pre-permit (Operational) / Initial Inspection, Pre-permit (Operational) / Re-inspection), ACTION in the three documented values, INSPECTION DATE on or after July 27, 2010. Restrict to Cycle Initial Inspection for this project.
- T2.2 Confirm 1/1/1900 records are excluded by the date criterion. Document the count.
- T2.3 Build one-row-per-inspection layer, deduplicating on CAMIS + INSPECTION DATE + INSPECTION TYPE. Within the Cycle Initial filter, INSPECTION TYPE is constant, so this is functionally equivalent to CAMIS + INSPECTION DATE, but the explicit key documents the inspection grain and prevents accidental cross-type deduplication if the filter ever changes. Score, cuisine, borough, and inspection metadata are retained. Grade is retained for reference only.
- T2.4 Preserve violation detail as a parallel layer for code-level analysis. Exclude codes 15 to 22 from this layer for point ranking; keep them in a separate administrative table.
- T2.5 Data-quality checks: SCORE/GRADE consistency, missing cuisine, borough/ZIP mismatches, null SCORE rate. Document accepted and rejected records with counts.
- T2.6 Output clean tables to the workbook data model.

**Phase 3, Tier 1 analysis**

- T3.1 Score distribution and band shares (0-13, 14-27, 28+) for Q1.
- T3.2 Violation frequency, mean score lift, and frequency x score lift in 14+ inspections. Administrative NN-NN codes excluded from the ranking and reported separately. Lift ratio (relative frequency in 14+ versus 1-13) reported as a secondary discriminator (Q2).
- T3.3 Critical-flag comparison, 0-13 vs 14+ (Q3).
- T3.4 Cuisine and borough segmentation with a minimum sample-size threshold and small segments flagged (Q4). The threshold is set at the start of this task and documented in the journal before segmentation output is reported.

**Phase 4, Tier 2 analysis**

- T4.1 Concentration curve: cumulative share of total score association (frequency x score lift) by ranked code (Q5).
- T4.2 Frequency-versus-severity matrix: frequency on one axis, mean score lift or share of 28+ inspections on the other, to identify low-frequency high-association codes (Q6).

**Phase 5, Evaluation**

- T5.1 Map each finding back to its originating question.
- T5.2 Independently recompute at least three headline figures by a second method (manual filter plus COUNTIFS vs Power Query or PivotTable).
- T5.3 Confirm all reported segments meet the sample-size threshold or are explicitly flagged.
- T5.4 Write a limitations paragraph for each finding.

**Phase 6, Solution development**

- T6.1 Build the operator checklist from T3.2 to T3.4 and T4.2.
- T6.2 Build the risk-concentration summary from T4.1 and T4.2.
- T6.3 Format and finalise the workbook. Add a method-and-notes sheet so the analysis is self-documenting.

**Phase 7, Documentation and portfolio review**

- T7.1 Draft and finalise README.md.
- T7.2 Final completion review against the Section 14 completion checklist.
- T7.3 Interview-readiness check: can every method used be explained from first principles?

---

## 11. Success criteria

- S1. Analysis is restricted to Cycle Initial Inspections using the full DOHMH gradable-inspection criteria, and the filter is visible in the Power Query pipeline.

- S2. The violation ranking criterion is stated explicitly and applied consistently.

- S3. Every segmentation reported meets a declared minimum sample size or is flagged.

- S4. Tier 2 produces a genuine analytical extension (concentration or frequency-versus-severity), not an unrelated chart.

- S5. Headline figures are independently recomputed and agree.

- S6. README tells a coherent story from business context to limitations, and cites DOHMH guidance where relevant.

- S7. Every method and figure can be explained and defended without reference to the workbook.

---

## 12. Assumptions and constraints

- A1. Cycle Initial Inspection records are comparable across cuisines and boroughs for score-based analysis.

- A2. The SCORE field, despite adjudication revisions, is a usable ordinal measure of inspection outcome.

- A3. Cuisine description, though self-reported, is usable for segmentation with the small-sample caveat.

- A4. The analysis is a snapshot, not a live feed. Findings are tied to the pull date recorded during Phase 1.

- A5. Initial and re-inspection records are distinct populations. This project analyses initial inspections only. Re-inspection analysis is out of scope unless the plan is revised.

- C1. The analysis is descriptive and associative. No causal or predictive claim is made.

---

## 13. Risks and limitations

- R1. The dataset is commonly used in portfolio work, so the framing must remain differentiated. Mitigated by the operator-facing focus and the frequency-versus-severity overlay.

- R2. Adjudication revisions may bias scores downward relative to the inspector's original view. Acknowledged as a limitation and not correctable with this dataset.

- R3. Small segment sample sizes could produce unstable rankings. Mitigated by S3.

- R4. Power Query transformation errors could silently change record counts. Mitigated by T2.5 and T5.2.

- R5. "Deployment" here means delivery of a workbook, not a live system. The README must use that language consistently.

- R6. Using GRADE as the outcome variable on initial inspections would misrepresent the data, because B and C grades are assigned at re-inspection.

- R7. Score lift is an associative measure, not a causal contribution. A code may appear in high-scoring inspections because it co-occurs with other severe codes, not because it itself drives points. Mitigated by stating the limitation explicitly in the README and by reporting lift ratio as a discriminator alongside frequency x lift.
---

## 14. Completion checklist

The project is complete when all of the following are true. Each item maps to the success criteria in Section 11.

**Business and scope**
- [ ] Business problem and stakeholders are stated clearly in the README and match Sections 1 and 2 of this plan. (S6)
- [ ] Analytical questions in the README match Q1 to Q6 in Section 4.

**Data**
- [ ] The analysis is restricted to Cycle Initial Inspections using the full DOHMH gradable-inspection criteria. (S1)
- [ ] The filter is visible as a step in the Power Query pipeline. (S1)
- [ ] Accepted and rejected record counts are documented in the journal. (R4)

**Analysis**
- [ ] The violation ranking criterion is stated explicitly and applied consistently. (S2)
- [ ] Administrative NN-NN codes are handled as a separate category and excluded from the ranking. (S2)
- [ ] Every reported segment meets the minimum sample-size threshold or is explicitly flagged. (S3)
- [ ] Tier 2 produces a genuine concentration or frequency-versus-severity view, not an unrelated chart. (S4)

**Quality**
- [ ] At least three headline figures have been independently recomputed and agree. (S5)
- [ ] Limitations are recorded for each finding in the README.

**Deliverables**
- [ ] Decision-support workbook is complete, formatted, and includes a method-and-notes sheet.
- [ ] README tells a coherent business-context-to-limitations story and cites DOHMH guidance. (S6)
- [ ] No business outcome is claimed that the analysis has not produced.

**Portfolio**
- [ ] Every method and figure can be explained and defended without reference to the workbook. (S7)
- [ ] No credential is present in any published file. The pipeline reads from the committed `.gz` snapshot.

---

## 15. Change log

- Initial plan drafted.
- Revised after plan review. Added data dictionary and committed snapshot references to Section 6. Clarified Business Understanding outputs in Section 7. Added ranking-criterion candidates to Q2 and a sample-size threshold note to T3.4. Added S7 and Section 14 completion checklist. Section numbering shifted.
- T2.3 deduplication key clarified to include INSPECTION TYPE, following the T1.3 grain check. The prior wording was not wrong within the filtered data, but was semantically incomplete.
- Q2, Q5, O5, T3.2, T4.1, T4.2, Section 5, Section 9 and Section 14 revised to use score association (frequency x mean score lift) rather than point contribution. Reason: the DOHMH point schedule (NYC Health Code Chapter 23, Appendix 23-A) assigns points per condition level (I-V), which is not recorded in the dataset. Administrative code boundary revised from the imprecise "codes 15 to 22" to NN-NN format, determined empirically in T3.2. New risk R7 added.

---