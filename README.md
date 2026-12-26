[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001283-blue)](https://doi.org/10.82901/nemar.nm001283)

# Modular control of human movement during running: an open access data set

## Overview

Continuous 1000 Hz wireless surface electromyography (sEMG) recordings from 13 right lower-limb muscles across all 135 healthy young adults (`78` males, `57` females; two 30-second treadmill running trials per participant, BIDS task `running` (`task-running`, runs `01`/`02`) = 270 recordings of 13 channels each, 2.25 total hours, 10,852 gait-stance event markers), converted to 24-bit BIDS-EMG (`*.bdf`, `DatasetType = "raw"`) from version-pinned Zenodo record `6655800` (`10.5281/zenodo.6655800`, Version `2.0.0`, concept `10.5281/zenodo.1254380`, `CC-BY-4.0`; Santuz et al., 2018, *Front. Physiol.*).

## Subset Scope and Repository Provenance

This NEMAR BIDS-EMG release includes all 135 participants (`sub-P0001` through `sub-P0135`) enrolled in Santuz et al. (2018) and converts the 270 continuous raw surface EMG time-series files (`EMG/Raw/ASCII/RAW_EMG_*.dat`) together with synchronized right-foot touchdown and stance-duration tables (`Gait cycle parameters/ASCII/CYCLE_TIMES_*.dat`) and participant metadata (`participants_data.dat`, mapping upstream `"n.a."` missing foot-strike entries for `sub-P0015`–`sub-P0032` to BIDS `"n/a"`). Upstream derived artifacts in `dataset.rar` and the record root—derived muscle-synergy non-negative matrix factorization weights and activations (`Muscle synergies/`, `SYNS*`), pre-filtered EMG tables (`FILT_EMG*`), `.RData` workspaces (`RAW_DATA.RData`, `participants_data.RData`), `Example.rar`, and R analysis scripts (`fun_synsNMFn.R` (in the upstream Zenodo archive `10.5281/zenodo.6655800`, not bundled here))—are omitted so this repository contains strictly raw BIDS-EMG recordings and event metadata.

## Directory layout

```
.
├── CHANGES
├── LICENSE
├── README.md
├── dataset_description.json
├── participants.tsv
├── participants.json
├── task-running_events.json
├── derivatives/
│   └── neuralreport/
│       ├── README.md
│       ├── dataset_description.json
│       ├── report.html
│       └── summary.json
└── sub-P0001 … sub-P0135/
    ├── sub-PXXXX_scans.tsv
    └── emg/
        ├── sub-PXXXX_task-running_run-01_channels.tsv
        ├── sub-PXXXX_task-running_run-01_emg.bdf
        ├── sub-PXXXX_task-running_run-01_emg.json
        ├── sub-PXXXX_task-running_run-01_events.tsv
        ├── sub-PXXXX_task-running_run-02_channels.tsv
        ├── sub-PXXXX_task-running_run-02_emg.bdf
        ├── sub-PXXXX_task-running_run-02_emg.json
        └── sub-PXXXX_task-running_run-02_events.tsv
```

Each `*_channels.tsv` lists the 13 EMG channels of its recording. Each `*_emg.bdf` is a git-annex symlink to its content object in `.git/annex`. `participants.tsv` has one row per participant (135 rows). Repository metadata (`.bidsignore`, `.gitattributes`, `.gitignore`, `.github/`, `.nemar/metadata.json`) is not BIDS data.

## Acquisition, Filter Provenance, and Upstream Unit Scaling

- **Hardware**: 16-channel wireless bipolar surface EMG system (`myon m320`, myon AG, Schwarzenberg, Switzerland) sampled at `1000 Hz` (`PowerLineFrequency = 50 Hz`), using wet-gel Ag/AgCl electrodes (Ambu BlueSensor N-00-S/25) placed according to SENIAM guidelines (`EMGPlacementScheme = "Other"`). Because neither Santuz et al. (2018, `PMC6216155`) nor Zenodo record `6655800` states analog hardware bandpass cutoff frequencies for the raw ASCII exports, `HardwareFilters` in `*_emg.json` and `low_cutoff` / `high_cutoff` in `*_channels.tsv` are set to `"n/a"`.
- **Channels (13 right lower-limb muscles)**: `ME` (Gluteus medius), `MA` (Gluteus maximus), `FL` (Tensor fasciae latae), `RF` (Rectus femoris), `VM` (Vastus medialis), `VL` (Vastus lateralis), `ST` (Semitendinosus), `BF` (Biceps femoris long head), `TA` (Tibialis anterior), `PL` (Peroneus longus), `GM` (Gastrocnemius medialis), `GL` (Gastrocnemius lateralis), and `SO` (Soleus).
- **Unit provenance (unconfirmed)**: Neither Santuz et al. (2018, `PMC6216155`) nor Zenodo record `6655800` labels the physical unit of `RAW_EMG_*.dat`. The upstream exports differ in amplitude scale by participant block: `98` participants (`sub-P0001`–`sub-P0047` and `sub-P0069`–`sub-P0119`, `196` runs) have peak running amplitudes of `~2–5`, whereas `37` participants (`sub-P0048`–`sub-P0068` and `sub-P0120`–`sub-P0135`, `74` runs) have peak amplitudes of `~1,500–4,800`. The converter applied a per-block scale factor (`1e-3` and `1e-6` respectively) when writing the BDF files, based on an inferred, unconfirmed nominal unit (millivolts vs. microvolts). The physical units are therefore not confirmed for any recording and are reported as `n/a` in `*_channels.tsv`; no claim is made that the recordings share a verified common physical unit.
- **Events**: Right-foot touchdown onset and stance duration (`trial_type = "gait_stance"`, documented in root `task-running_events.json`) were imported directly from `CYCLE_TIMES_<Code>_<run>.dat`.

## Ethics and Source Links

- **Ethics**: "This study was reviewed and approved by the Ethics Committee of the Humboldt-Universität zu Berlin. All the participants gave written informed consent for the experimental procedure, in accordance with the Declaration of Helsinki." (`10.3389/fphys.2018.01509`, `PMC6216155`)
- **Upstream Dataset (Version 2.0.0)**: https://zenodo.org/records/6655800 (`doi:10.5281/zenodo.6655800`, concept `doi:10.5281/zenodo.1254380`, `CC-BY-4.0`)
- **Companion Article**: https://doi.org/10.3389/fphys.2018.01509 (`PMC6216155`)

## Derivatives

- `derivatives/neuralreport/`: Automated quality-control summary (`report.html`, a self-contained HTML page of text and tables with no figures; `summary.json`, `dataset_description.json`, `README.md`; 0 external image assets) generated by NeuralReport. Its summary statistics (135 participants, 270 recordings, 2.25 hours, 13 channels, 1000 Hz) cover the full dataset, but the light-tier verdict (`no_signal_check`) was computed only on a 3-participant subset (`subject_index < 3`) and is not a signal-level validation of the full dataset.

## Physical units

Physical units in `*_channels.tsv` are marked `n/a` (unknown) because the upstream source does not confirm the original EMG export units across the two groups, so calibrated microvolts are not claimed.
