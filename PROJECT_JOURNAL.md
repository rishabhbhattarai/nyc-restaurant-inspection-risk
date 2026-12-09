# PROJECT JOURNAL — The 14-Point Cliff: What Drives NYC Restaurant Inspection Grades, and How Operators Can Prepare

## STATUS

Phase: 0 complete, ready to begin Phase 1.

NEXT_ACTION: T1.1a. After import, record maximum RECORD DATE and maximum INSPECTION DATE in the snapshot reference. Then run T1.1b, connecting Power Query to the committed local snapshot at `data/raw/DOHMH_New_York_City_Restaurant_Inspection_Results_20261206.csv.gz`.

---

## Snapshot reference

Pull date: 2026-12-06

Maximum RECORD DATE observed: [record after T1.1]

Maximum INSPECTION DATE observed: [record after T1.1]

Source endpoint: data.cityofnewyork.us, dataset 43nn-pn8j

Snapshot file: `data/raw/DOHMH_New_York_City_Restaurant_Inspection_Results_20261206.csv.gz`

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

---

## Pending verification

V-01. Actual row count and distinct CAMIS count in the current export.

V-02. Exact INSPECTION TYPE strings in the data match DOHMH documentation.

V-03. Exact ACTION strings in the data match DOHMH documentation.

V-04. Minimum and maximum INSPECTION DATE, to confirm whether the COVID pause (March 2020 to July 2021) overlaps the analysis window.

V-05. Share of violations accounted for by top-N codes.

V-06. SCORE null rate on initial inspections, and how N, Z and P grades behave in the data.

V-07. Row count from the imported gzip snapshot matches the row count of the raw CSV export, confirming decompression integrity.

---