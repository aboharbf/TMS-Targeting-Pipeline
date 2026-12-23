# New run plan

What the next preprocessing / peak-search run must include. Started 2026-12-02.
Status key: OPEN / DECIDED / DONE.

## 1. Negative and positive peaks - OPEN

- `corrScript.py` already searches `abs`, `neg` and `pos` (`peakSignExpr` in
  `serverFunctions/analysisConfig.py`). Keep all three in the new run.
- So far it has run only on `me`, for run tag `param` and the grid variants. Decide whether the
  new run also covers `se_e2` and `se`, which `main.ipynb` needs for its sequence comparison on
  `neg` peaks (see `negPeakPlan.md`, D1).
- A missing peak of one sign comes through `mergeOutputs.py` as a row with blank X/Y/Z/peakZ.
  Keep it that way, since the shared filter relies on it.

## 2. Blip (distortion correction) in afni_proc - OPEN

- Add the `blip` block to `-blocks` in the afni_proc command in
  `serverFunctions/preprocScript.py`, with `-blip_reverse_dset` (the reverse phase-encoding EPI)
  and `-blip_forward_dset` if needed.
- Before submitting, confirm every subject / session has the reverse phase-encoding scan.
  **Check added (2026-12-02), as a note:**
  - `utils.rawSession` reports a `reverse PE` line per session, using `utils.reversePE`. It looks
    in the session folder and a BIDS-style `fmap/` subfolder for images named with a PA
    direction (`_pa_e1`, `dir-PA`, ...), or whose sidecar's `PhaseEncodingDirection` is the
    opposite of run-01's (e.g. `j` vs `j-`).
  - Status `found` lists the files; `note` means none were found. It never blocks a session yet.
  - To review: run `pipelineCheck.py` on the cluster and read `fileCheck_raw.txt`. Keep
    `reportFound = True`; otherwise notes on otherwise-complete sessions are left out.
  - The matches are returned as `rawSession(...)['reversePE']`, ready for `-blip_reverse_dset`.
  - Still to do: look at one session's files (`ls`) and adjust `PA_NAME` in `utils.py` if the
    naming differs; check a found scan's volume count, geometry and `PhaseEncodingDirection`
    against the resting-state run; once blip is added, make a missing reverse scan blocking
    (`missing` instead of `note`).
- **New run tag.** `analysisConfig.py`: changing the base run's preprocessing needs a new
  `runTag`, or `param` would name different data. The grid variants (`x07.blur_censor_param.csh`)
  are rebuilt from the base run, so they inherit blip.
- If the original sequences are re-run (item 1), their afni_proc scripts
  (`preproc/f06.afni_proc_rest*.csh`) need blip too.

## 3. ICC - OPEN

- Test-retest reliability of the target across the 4 sessions, alongside the mean pairwise
  distance.
- `References/ICC_dbICC.html` has notes on distance-based ICC (dbICC; Xu, Reiss & Cribben 2021),
  which works directly on 3D coordinates.
- Decide: dbICC on X/Y/Z per pipeline cell, plus classical ICC on peakZ (a single number).
- Run on the new run's `neg` peaks. This is analysis code, not a server step.

## 4. Volume-matched dlPFC masks - OPEN

Replace `erode_1` / `dilate_5` (`clustMaskVec` in `analysisConfig.py`) with masks that shrink and
grow `orig` by matched volumes, so the mask conditions show how target spread changes with mask size.
The names suggest 1 voxel of erosion vs. 5 of dilation (2 mm vs. 10 mm on the 2 mm grid), which is
far from symmetric. The masks live on the cluster (`maskDir`), not in this repo.

- **Measure the current masks first** (on the cluster, in `maskDir`):
  ```bash
  for m in orig erode_1 dilate_5; do
    echo "$m $(3dBrickStat -count -non-zero Parcels_MNI_222.resam.ldlpfc.neurosynth.$m.nii)"
  done
  ```
  Each count relative to `orig` shows how lopsided the current conditions are, which also matters
  for interpreting results already in hand.
- **Define "symmetric".** Same number of voxels removed and added (e.g. `orig` ± 25%;
  recommended), or same ratio (e.g. ×0.5 and ×2; symmetric on a log scale). Optionally use
  several steps each side (e.g. −50%, −25%, `orig`, +25%, +50%) to get distance as a function of
  volume, not just 3 points. Extra masks only add peak searches, which are cheap.
- **Build masks with exact volumes.** Whole-voxel erosion / dilation changes volume in big
  jumps, so rank voxels by distance instead:
  - shrink: remove the N voxels inside `orig` closest to its edge
  - grow: add the N voxels outside `orig` closest to it
  - break ties at the cut-off with a fixed, documented rule
  - restrict growth to a gray-matter mask in the same MNI space, so added voxels are cortex,
    not white matter, CSF or neighbouring regions (check whether `dilate_5`'s current peaks fall
    outside gray matter)
  - check that shrunk masks stay in one piece
  - tools: a short Python script (nibabel + scipy distance transform), run on the cluster
- **Pipeline.** The dlPFC mask only enters `corrScript.py`'s peak search, so new masks need no
  re-preprocessing: add them to `clustMaskVec` and re-run the peak search. New mask names
  become the `clustMask` field in output names and in the CSVs.
- **Notebooks.** Update the mask levels and display names (`orderDict` / `nameDict` in
  `main.ipynb`, and the mask levels in `main_paramGrid.ipynb`).
- **Analysis.** Compare each mask's observed target distance with the distance expected if peaks
  fell at random within that mask (the mean distance between two of its voxels). This separates
  "targets are less stable" from "there is more room".

Decisions:
- **M1.** Equal voxel counts or equal ratios, and how big a change (±25%? ±50%?).
- **M2.** One step each side, or several.
- **M3.** Restrict growth to gray matter, and which gray-matter mask.

## Related

- `negPeakPlan.md` - moving every analysis to `neg` peaks with one shared subject filter.
