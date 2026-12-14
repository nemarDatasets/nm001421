[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001421-blue)](https://doi.org/10.82901/nemar.nm001421)

# Data from: Speech motor cortex enables BCI cursor control and click

## Overview

Processed derivative intracortical electrophysiological (`ieeg`) BIDS conversion of 10 ms binned spike-band power (`100 Hz`) recordings from human BrainGate2 clinical trial participant `sub-T15` (4 x 64-channel Utah microelectrode arrays, 256 channels in ventral precentral gyrus `vPCG`), converted from Dryad (`doi:10.5061/dryad.prr4xgxzq`, version `5`, `CC0-1.0`) and Singer-Clark et al. (2025, *Journal of Neural Engineering*, `doi:10.1088/1741-2552/add0e5`).

Upstream Dryad data provide 10 ms binned `spike_band_power` and `threshold_crossings` rather than raw 30 kHz broadband voltages; this NEMAR conversion packages all 52 continuous block `.mat` recordings (2.5952 header-measured hours across 3 post-implant day sessions) into BrainVision BIDS-iEEG format.

## Scope: Converted vs Omitted

- **Converted**: All 52 `.mat` task blocks (2.5952 h at 100 Hz across 256 Utah-array channels `UTAH001`-`UTAH256`) stored in `sub-T15/ses-day*/ieeg/` with per-electrode array labels (`electrodes.tsv` `group`) and trial timing/prompt `*_events.tsv`.
- **Omitted**: Secondary `threshold_crossings` and online kinematics/decoder arrays (`cursor_position`, `target_position`, `cursor_decoder_output`, `click_decoder_output`, `assist_amount`) remain at the pinned Dryad release (`doi:10.5061/dryad.prr4xgxzq`); no audio or video files exist in this release.

## Tasks and Labels

- `task-radial8calibration`: Radial-8 target cursor calibration blocks (21 runs).
- `task-speechcursor` (`acq-verbal` / `acq-control`): Simultaneous speech and cursor control blocks (21 runs).
- `task-gridevaluation`: Dense grid cursor and click evaluation blocks (9 runs).
- `task-words`: Day 202 words cursor/click block (1 run).
- `ses-day00039`, `ses-day00202`, `ses-day00468`: Post-implant trial day sessions.

## Ethics

> This research was conducted as part of the BrainGate2 clinical trial (NCT00912041). Permission for the trial was granted by the U.S. Food and Drug Administration under an Investigational Device Exemption (Caution: Investigational device. Limited by federal law to investigational use). This study was approved by the Institutional Review Board at Mass General Brigham (#2009P000505) and at the University of California, Davis (protocol #1843264).

Source: Singer-Clark et al. (2025), *Journal of Neural Engineering*, `doi:10.1088/1741-2552/add0e5`.

## Limitations

- Signals are 10 ms binned `spike_band_power` at `100 Hz` (`units = n/a`); 3D stereotactic electrode coordinates are not provided (`x/y/z = n/a`), with array region labels in `*_electrodes.tsv`.

## At a glance

- 1 participant (`sub-T15`); 3 sessions; 52 continuous BrainVision iEEG recordings; 256 channels at 100 Hz; 2.5952 h total.
