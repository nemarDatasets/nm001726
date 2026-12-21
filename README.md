[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001726-blue)](https://doi.org/10.82901/nemar.nm001726)

# HDOA (Castelnovo et al., 2022)

This is a derivative BIDS EEG dataset containing 20 four-minute segments extracted from two full-night sleep recordings of one participant with confusional arousal, a disorder of arousal from non-REM sleep. `DatasetType` is `derivative` in `dataset_description.json`, and this README uses the same classification.

## Source and provenance

- Upstream dataset: HDOA, Zenodo record 6501824, DOI [10.5281/zenodo.6501824](https://doi.org/10.5281/zenodo.6501824), version 1, deposited 2022-04-28.
- Associated publication: Castelnovo A et al., “High-density EEG power topography and connectivity during confusional arousal,” *Cortex* (2022), DOI [10.1016/j.cortex.2022.05.021](https://doi.org/10.1016/j.cortex.2022.05.021).
- Upstream source files were EEGLAB `.set`/`.fdt` files. They were converted to BrainVision `.vhdr`/`.vmrk`/`.eeg` files for BIDS compliance without filtering, re-referencing, or other signal processing.
- The upstream deposit contains 11 segments from the first recording night (`BSL`) and 9 from the second (`SAS`).

## Participants and sessions

- Exact subject inventory: `sub-01` (upstream participant label `P_18`); 1 participant total.
- Exact session inventory: `ses-BSL` (11 recordings, runs 01–11) and `ses-SAS` (9 recordings, runs 01–09).
- The session labels `BSL` and `SAS` are retained from the upstream source; Zenodo describes them as the first and second recording nights, respectively.

## Recordings

Every recording has 265 channels in its `*_channels.tsv` and BrainVision header: 257 EEG channels (E1–E256 plus Cz), 2 EOG channels (ROEG and LEOG), 5 EMG channels (CHIN, RLEG, LLEG, RARM, LARM), and 1 ECG channel (ECG). Every EEG sidecar reports a 500 Hz sampling frequency and a 239.998-second recording duration (the nominal segment duration is 240 seconds).

| Subject | Session | Run | Recording | Channels | Sampling rate |
|---|---|---:|---|---:|---:|
| sub-01 | ses-BSL | 01 | `sub-01_ses-BSL_task-sleep_run-01_eeg` | 265 | 500 Hz |
| sub-01 | ses-BSL | 02 | `sub-01_ses-BSL_task-sleep_run-02_eeg` | 265 | 500 Hz |
| sub-01 | ses-BSL | 03 | `sub-01_ses-BSL_task-sleep_run-03_eeg` | 265 | 500 Hz |
| sub-01 | ses-BSL | 04 | `sub-01_ses-BSL_task-sleep_run-04_eeg` | 265 | 500 Hz |
| sub-01 | ses-BSL | 05 | `sub-01_ses-BSL_task-sleep_run-05_eeg` | 265 | 500 Hz |
| sub-01 | ses-BSL | 06 | `sub-01_ses-BSL_task-sleep_run-06_eeg` | 265 | 500 Hz |
| sub-01 | ses-BSL | 07 | `sub-01_ses-BSL_task-sleep_run-07_eeg` | 265 | 500 Hz |
| sub-01 | ses-BSL | 08 | `sub-01_ses-BSL_task-sleep_run-08_eeg` | 265 | 500 Hz |
| sub-01 | ses-BSL | 09 | `sub-01_ses-BSL_task-sleep_run-09_eeg` | 265 | 500 Hz |
| sub-01 | ses-BSL | 10 | `sub-01_ses-BSL_task-sleep_run-10_eeg` | 265 | 500 Hz |
| sub-01 | ses-BSL | 11 | `sub-01_ses-BSL_task-sleep_run-11_eeg` | 265 | 500 Hz |
| sub-01 | ses-SAS | 01 | `sub-01_ses-SAS_task-sleep_run-01_eeg` | 265 | 500 Hz |
| sub-01 | ses-SAS | 02 | `sub-01_ses-SAS_task-sleep_run-02_eeg` | 265 | 500 Hz |
| sub-01 | ses-SAS | 03 | `sub-01_ses-SAS_task-sleep_run-03_eeg` | 265 | 500 Hz |
| sub-01 | ses-SAS | 04 | `sub-01_ses-SAS_task-sleep_run-04_eeg` | 265 | 500 Hz |
| sub-01 | ses-SAS | 05 | `sub-01_ses-SAS_task-sleep_run-05_eeg` | 265 | 500 Hz |
| sub-01 | ses-SAS | 06 | `sub-01_ses-SAS_task-sleep_run-06_eeg` | 265 | 500 Hz |
| sub-01 | ses-SAS | 07 | `sub-01_ses-SAS_task-sleep_run-07_eeg` | 265 | 500 Hz |
| sub-01 | ses-SAS | 08 | `sub-01_ses-SAS_task-sleep_run-08_eeg` | 265 | 500 Hz |
| sub-01 | ses-SAS | 09 | `sub-01_ses-SAS_task-sleep_run-09_eeg` | 265 | 500 Hz |

Segments span 3 minutes before to 1 minute after motor onset of a confusional arousal episode. Motor onset is therefore at 180 seconds from the start of each segment; no event marker encoding that onset is present in the source recordings.

## Ethics

The associated publication states: all study procedures were reviewed and approved by the local Independent Ethics Committee “Comitato Etico Cantonale” (2017-01788 e n.3282; approval date: 15.12.2017), according to the regulatory requirements of Switzerland. The child and his parents provided written consent before the study began. This verified approval is recorded in `dataset_description.json` under `EthicsApprovals`. The Zenodo record provides the data provenance and license but does not itself state the ethics approval.

## License and citation

This dataset is distributed under Creative Commons Attribution-NonCommercial 4.0 International (CC-BY-NC-4.0). Cite the associated Cortex publication and the Zenodo record when using the data.

## Derivative scope

Only the 20 extracted segments are included here. The original full-night recordings are not included. The conversion removed the EEGLAB boundary annotation because it marked the full segment and carried no clinical information; no filtering or re-referencing was applied.

## Directory layout

```text
.
├── CHANGES
├── LICENSE
├── README
├── dataset_description.json
├── participants.json
├── participants.tsv
├── sub-01/
│   ├── ses-BSL/
│   │   ├── sub-01_ses-BSL_scans.tsv
│   │   └── eeg/
│   │       ├── sub-01_ses-BSL_space-CapTrak_coordsystem.json
│   │       ├── sub-01_ses-BSL_space-CapTrak_electrodes.json
│   │       ├── sub-01_ses-BSL_space-CapTrak_electrodes.tsv
│   │       └── sub-01_ses-BSL_task-sleep_run-01 through run-11 files
│   └── ses-SAS/
│       ├── sub-01_ses-SAS_scans.tsv
│       └── eeg/
│           ├── sub-01_ses-SAS_space-CapTrak_coordsystem.json
│           ├── sub-01_ses-SAS_space-CapTrak_electrodes.json
│           ├── sub-01_ses-SAS_space-CapTrak_electrodes.tsv
│           └── sub-01_ses-SAS_task-sleep_run-01 through run-09 files
```

Each recording run has one `.eeg`, `.vhdr`, `.vmrk`, `.json`, and `_channels.tsv` file. There is no `derivatives/` directory in this dataset.

## References

- Castelnovo A et al. (2022). “High-density EEG power topography and connectivity during confusional arousal.” *Cortex*. DOI: [10.1016/j.cortex.2022.05.021](https://doi.org/10.1016/j.cortex.2022.05.021).
- Zenodo record HDOA, DOI: [10.5281/zenodo.6501824](https://doi.org/10.5281/zenodo.6501824).
- Appelhoff S et al. (2019). MNE-BIDS. *Journal of Open Source Software*, 4, 1896. DOI: [10.21105/joss.01896](https://doi.org/10.21105/joss.01896).
- Pernet CR et al. (2019). EEG-BIDS. *Scientific Data*, 6, 103. DOI: [10.1038/s41597-019-0104-8](https://doi.org/10.1038/s41597-019-0104-8).
