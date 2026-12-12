# PROJECT JOURNAL — The 14-Point Cliff: What Drives NYC Restaurant Inspection Grades, and How Operators Can Prepare

## STATUS

Phase: 0 complete, ready to begin Phase 1.

NEXT_ACTION: T1.3. Confirm record grain by inspecting sample CAMIS with multiple violations in one inspection. Then close Phase 1 and commit.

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

---

## Pending verification

V-01. Resolved 2026-12-12. 294,754 rows; 31,526 distinct CAMIS.

V-02. Resolved 2026-12-12. Inspection type strings match DOHMH documentation exactly. Four gradable types present: Cycle Inspection / Initial Inspection (157,894); Cycle Inspection / Re-inspection (56,600); Pre-permit (Operational) / Initial Inspection (39,755); Pre-permit (Operational) / Re-inspection (10,269).

V-03. Resolved 2026-12-12. Action strings match DOHMH documentation exactly. Three gradable values present: Violations were cited (273,923); Establishment Closed by DOHMH (10,924); No violations were recorded (2,957). Two non-gradable lifecycle values present: re-opened (1,580); re-closed (1,220).

V-04. Resolved 2026-12-12. Inspection dates range 2007-08-10 to 2026-12-02. Year distribution shows 96.4% of records in 2023-2026 and a 0.6% pre-2023 tail. COVID pause window (2020-2021) overlaps 306 rows, 0.1%. Negligible; no filter applied.

V-05. Pending. Resolved in Phase 3 (T4.1).

V-06. Resolved in aggregate 2026-12-12. SCORE null 17,540 (5.95%); SCORE zero 2,495 (0.85%) across the full dataset. GRADE blank 150,208 (51%). Initial-only rates to be confirmed in Phase 2 after the type and action filters are applied.

V-07. Resolved 2026-12-12. CSV extracted from the gzip snapshot loaded into Power Query with 294,754 rows, matching the extraction count. Decompression integrity confirmed.

---