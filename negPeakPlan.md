# Plan: move every analysis to negative peaks, with one shared subject filter

Written 2026-12-02. Status key: OPEN / DECIDED / DONE (per phase and per decision).

## Goal

1. Every notebook analyzes `neg` peaks (the dlPFC voxel most anticorrelated with sgACC),
   including the original analysis in `main.ipynb`.
2. Subject filtering is done by one shared function in `statFunctions.py`. A notebook states
   *what* it analyzes (sign, parameter space, sessions required); it never writes its own filter.
3. Every notebook prints, near the top, a summary of the subjects being analyzed and the filters
   that produced them, and writes the same summary at the top of its `stats.txt`.

---

## Current state (2026-12-02), recorded so nothing is lost

### Data files
| File | What it holds | Signs |
|---|---|---|
| `coordinatesAll_original.csv` | Original analysis (`main.ipynb`). 3 sequences (`se_e2`, `se`, `me`) × sgACC mask (`seed`, `network`) × dlPFC mask (`erode_1`, `orig`, `dilate_5`) × 4 sessions, 87 subjects. From `peakScript.py`. | **`abs` only.** No `sign` or `peakZ` column. |
| `coordinatesAll_param.csv` | `corrScript.py` output, **`me` only**. Run tags: `param` (base run), 12 grid variants `param-b{fwhm}m{motion}` (fwhm 0/2/4/6 × motion 0.15/0.3/0.45), and untagged rows (older base run). | `abs`, `pos`, `neg` (untagged rows: `abs` only). |
| `subjectInterventions.csv` | Each subject's TBS arm (`itbs` / `ctbs`), derived from `References/InterventionVector.csv` (git-ignored). | - |

- A missing signed peak is a **row with blank X/Y/Z/peakZ**, not a missing row
  (`corrScript.py` writes `none` when the masked map has no cluster of that sign).
- Missing `neg` peaks: 157 rows over the grid variants, 21 subjects, 146 of them in the `network`
  sgACC mask. At the base settings (fwhm 4, motion 0.3): 15 rows, 10 subjects. Missing `pos`: 51 rows.
- `corrScript.py` searches signs only for `runTagVec = [param] + grid variants` and
  `seqTypeVec = ['me']` (`serverFunctions/analysisConfig.py`). **No signed peaks exist for the
  original runs or for `se_e2` / `se`.**

### Filtering today (`statFunctions.py`)
`select_subjects(base_df, param_df, mode, peak_sign='abs', match_sessions=True)`:
- **Base criteria** (original data): `drop_nan_subjects` → `design_subjects(BASE_CELL_VARS)`
  (>= 2 sessions in every cell, full design).
- **Param criteria**: `prep_param(peak_sign)` (one sign, grid variants only; asserts the grid
  matches `PARAM_GRID`) → `drop_nan_subjects` → `drop_partial_sessions` (if `match_sessions`)
  → `design_subjects(PARAM_CELL_VARS)`.
- `mode`: `base_only` / `param_only` / `both` (intersection).
- **All checks run over the full grid**, whatever cells the notebook goes on to analyze.
  `drop_nan_subjects` drops a whole subject for one missing peak anywhere.

### Sign per notebook today
| Notebook | Sign used for selection | Sign analyzed | Notes |
|---|---|---|---|
| `main.ipynb` | `abs` (default; not passed) | `abs` (its data has no sign) | |
| `main_paramGrid.ipynb` | `peakSign` variable (`'abs'`) | same | |
| `peakSignCheck.ipynb` | `abs` (hard-coded) | describes all three | default `subjectMode = 'all'` (no selection) |
| `tbs_effect.ipynb` | `peakSign` variable (`'neg'`) | same | `match_sessions=False`; **own** 4-scan completeness check in the notebook |
| `compareCoordinates.ipynb` | none (reads both CSVs directly) | - | check whether it should use the shared filter |

### Subject counts (`subjectMode = 'both'`)
| Sign / space | Subjects | cTBS / iTBS |
|---|---|---|
| `abs`, full grid | 81 | 38 / 43 |
| `neg`, full grid | 61 | 32 / 29 |
| `neg`, base settings only (fwhm 4, motion 0.3) | 72 | 36 / 36 |

- Of the 20 subjects `neg` (full grid) loses vs `abs`: 9 lack a `neg` peak at the base settings;
  11 lack one only at other grid settings. Example: subject 008 has all 24 base-setting `neg`
  peaks, but is missing `neg` peaks at fwhm 6 (network, erode_1).
- Subject 100: session 03 lacks the motion 0.15 variants, so `drop_partial_sessions` drops that
  session over the full grid; it is complete at the base settings.

### Other open items found along the way
- `pairwise_distances()` labels `session_i` / `session_j` by **row position**, not session.
  Rows are in session order in only 68 of 1,566 cells, so `output/pairwise_distances.csv` can't be
  used for session-specific analyses. Mean distances are unaffected (order-free).
- Earlier outputs: `output_abs/` (Oct 29) and `output_neg/paramGrid/` (Nov 2). Check what produced
  `output_neg/` before relying on or overwriting it.
- Uncommitted work: `main.ipynb` (intervention, per-arm rainclouds, Welch's t-test),
  `main_paramGrid.ipynb` (intervention), `pyproject.toml` / `uv.lock` (pingouin),
  `tbs_effect.ipynb` (new).

---

## Phase 0: Before changing anything - OPEN

- [ ] Commit the uncommitted work above (separate commits), so the changes below are clean diffs.
- [ ] Copy the current `output/` stats files (`stats.txt`, `paramGrid/stats_paramGrid.txt`,
      `tbsEffect/stats.txt`) to a dated folder, e.g. `output_abs_2026-12-02/`, as the baseline
      for the regression check in Phase 5.

## Phase 1: Signed peaks for the original analysis (server) - OPEN, blocks `main.ipynb` only

`main.ipynb` can't analyze `neg` peaks until they exist for its three sequences.

- [ ] Decide how to produce them (**D1**).
- [ ] Run the signed search on the cluster, merge with `mergeOutputs.py`, and add the result as a
      **new** CSV (e.g. `coordinatesAll_original_signed.csv`) with a `sign` column, leaving
      `coordinatesAll_original.csv` untouched.
- [ ] Check that the new file's `abs` rows reproduce `coordinatesAll_original.csv` exactly (same
      search, same inputs). Any difference has to be understood before using its `neg` rows.
- [ ] Count missing `neg` peaks per sequence / mask, as above for the param data.
- Note (`pendingQuestions.md` item 2): the older untagged results in `~/pipeline/results/` may
  include f06-derived data. Confirm which errts the original runs used.

Until this is done, `main.ipynb` can use `neg` only to **select** subjects, and its summary must
say that its peaks are `abs`.

## Phase 2: Shared filtering in `statFunctions.py` - OPEN

- [ ] **One default sign.** `PEAK_SIGN = 'neg'` constant, used as the default by `select_subjects`
      and `prep_param`. Notebooks drop their own `peakSign` variables and override only on purpose.
- [ ] **Parameter space argument.** `select_subjects(..., space=...)`: for each factor, the levels
      analyzed (e.g. `{'fwhm': [4], 'motion': [0.3]}`; unspecified factors keep all levels).
      The default is the full design, so existing behavior is unchanged when it's omitted.
      Raise an error if a requested level isn't in the data (e.g. a typo like `0.30`).
- [ ] **Restrict first, then filter.** Narrow each dataset to its space *before*
      `drop_nan_subjects`, `drop_partial_sessions` and `design_subjects`, so every check only sees
      cells the analysis uses.
- [ ] **Minimum sessions argument.** `min_sessions` (default 2, today's rule), passed through to
      `design_subjects` / `complete_design`. `tbs_effect.ipynb` passes 4.
- [ ] **Data-integrity checks move into the shared code**: no duplicate subject × session × cell
      rows, and only expected session labels (both currently live in `tbs_effect.ipynb`).
- [ ] **Sign on the original data.** Once Phase 1 lands, the base criteria apply the same sign.
      Until then they stay `abs`, and the summary says so.
- [ ] **Selection record.** `select_subjects` returns the cleaned data **and** a record of what it
      did: files, sign and space per dataset, `min_sessions`, `match_sessions`, `mode`, subject
      counts after each step, final subjects (with TBS arm split), and each excluded subject with
      the reason (missing peak - in which cells; too few sessions; partial session dropped; failed
      the other dataset's criteria). The summary in Phase 3 is built from this record, so it
      reports what actually happened rather than recomputing it.
- [ ] Update every caller in the same change (only these notebooks call it), rather than keeping
      compatibility shims.

## Phase 3: Baseline summary function - OPEN

- [ ] `describe_selection(record)` returns a text block; notebooks print it and write it at the top
      of `stats.txt`. It lists:
  - data files used
  - peak sign per dataset (and an explicit warning if a dataset is `abs` only)
  - the parameter space: levels per factor, number of cells, sessions
  - `min_sessions`, `match_sessions`, `subjectMode` (and what it means)
  - subjects at each step (start → missing peaks → sessions → mode) per dataset
  - final N, with the cTBS / iTBS split
  - excluded subjects and why
- [ ] Each notebook gets an **"Analysis space"** cell right after loading the data, before any
      analysis, that prints this summary.

## Phase 4: Notebook updates - OPEN

- [ ] `main.ipynb`: default sign; full base design; param space per **D2**. Add the summary cell and
      the `stats.txt` header. Re-check the TBS-arm cells (per-arm rainclouds, Welch's t-test): arm
      counts change. Switch to the signed original data once Phase 1 lands.
- [ ] `main_paramGrid.ipynb`: remove `peakSign`; default sign; full grid. Summary cell and header.
- [ ] `tbs_effect.ipynb`: `space={'fwhm': [4], 'motion': [0.3]}` (per **D3**), `min_sessions=4`.
      Remove `match_sessions=False` and the in-notebook completeness and integrity checks.
      Summary cell and header.
- [ ] `peakSignCheck.ipynb`: keeps describing all three signs; selection per **D5**. Summary cell.
- [ ] `compareCoordinates.ipynb`: decide whether it should go through the shared filter (**D6**).

## Phase 5: Verification - OPEN

- [ ] **Regression.** With `sign='abs'` and default arguments, `select_subjects` keeps the same 81
      subjects, and each notebook's `stats.txt` matches the Phase 0 copy line for line (apart from
      the new header).
- [ ] **Expected counts.** `neg` full grid → 61; `neg` at the base settings → 72; base settings with
      `min_sessions=4` → 72. Subject 008 is kept at the base settings and dropped over the full grid;
      subject 100 is kept at the base settings.
- [ ] **Consistency.** Notebooks given the same sign and space print identical subject lists.
- [ ] Every notebook runs top to bottom, with the summary cell printed before any analysis.

## Phase 6: Documentation and loose ends - OPEN

- [ ] README / notebook markdown: state that analyses use `neg` peaks and how subjects are filtered.
- [ ] Update `futureChecks.md` (peak sign item) with the outcome.
- [ ] Fix `pairwise_distances()` to record real session labels.
- [ ] Note in the methods that subjects without a `neg` peak are excluded, and that they are mostly
      missing in the `network` sgACC mask (see **D4**).

---

## Decisions

- **D1 - How to get `neg` peaks for the original analysis. OPEN.**
  (a) Run `corrScript.py`'s signed search on the original runs for all three sequences (add their
  run tag(s) and `se_e2` / `se` to the search). Only the peak search changes, so any difference from
  today's `main.ipynb` results is due to the sign. (b) Re-preprocess `se_e2` / `se` under the
  `param` base run. Recommendation: (a).
- **D2 - Which param space `main.ipynb` matches under `subjectMode='both'`. OPEN.**
  Full grid (61 subjects, the same as `main_paramGrid.ipynb`) or base settings (72, the same as
  `tbs_effect.ipynb`). Recommendation: full grid, so the two main notebooks share one subject list.
- **D3 - `tbs_effect.ipynb`'s space. OPEN.** Base settings (72 subjects, more power, a different
  list from the main notebooks) or the full grid (61, the same list). Recommendation: base
  settings, with the difference stated in its summary, unless its results sit next to the main
  figures.
- **D4 - Missing `neg` peaks. OPEN.** Excluding the subject is required for the full repeated-measures
  design. The excluded subjects are not random (likely weaker anticorrelation, mostly in the
  `network` mask), so report the exclusion and compare the excluded subjects' `abs` results with
  the rest.
- **D5 - `peakSignCheck.ipynb` selection sign. OPEN.** Its job is comparing signs, so `abs`
  selection (or `'all'`) may be right there. Decide, and make the summary say which.
- **D6 - `compareCoordinates.ipynb`. OPEN.** Whether it should use the shared filter.
