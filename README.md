[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001566-blue)](https://doi.org/10.82901/nemar.nm001566)

# Dataset of high-density and screw EEG recordings under chronic sleep restriction in mice

This derivative contains 156 EEGLAB recordings from nine male mice during baseline, chronic sleep restriction and recovery. The source authors downsampled high-density EEG from 1 kHz to 500 Hz. Screw EEG was acquired at 500 Hz. Both streams are stored at 500 Hz and overlap in time.

## Source

Han, Hio-Been, Kim, Bowon, Kim, Youngsoo, and Choi, Jee Hyun. [Dataset of high-density and screw EEG recordings under chronic sleep restriction in mice](https://doi.org/10.12751/g-node.mvi0dp). DataCite registers the dataset as version 2.0. The [GIN repository](https://gin.g-node.org/hiobeen/Mouse_EEG_ChronicSleepRestriction_Kim_et_al) identifies the source snapshot as 2.0.4 in its README.

The [data descriptor by Han et al. (2022)](https://doi.org/10.1038/s41597-022-01354-x) describes the acquisition, animal care and sleep scoring. The nine mice were 12 weeks old at surgery. Sleep restriction lasted 18 hours per day for five consecutive days.

## Scope and labels

The conversion includes all 81 screw and 75 high-density recording pairs in the deposited tree, their channel and event tables, and the source montage table (`montage.csv`). The upstream tutorial notebook and figures are excluded. The BIDS filenames pair each `.set` header with its same-stem `.fdt` signal file. The original headers retain their source filenames. Use a reader that resolves a renamed pair by matching stems, such as MNE-Python.

| Sessions | Task labels | Condition |
| --- | --- | --- |
| 01 | BL | Baseline |
| 02–06 | SR1–SR5 | Successive sleep restriction days |
| 07–09 | R1–R3 | Successive recovery days |

* `acq-screw` covers approximately 24 hours per day. All files contain frontal and parietal EEG (µV) and one accelerometer channel (G). The reference electrode was on the interparietal bone. Only 51 files also contain a fourth trigger channel. The other 30 have three channels. The channel tables follow the EEGLAB header counts. The accelerometer is classified as miscellaneous.
* `acq-hdeeg` covers approximately two hours per session with 36 EEG channels (µV). The paper describes the second recovery day as missing. The deposited tree has three HD recordings for that day and nine for each other day. Across both acquisitions, the channel tables flag 546 channel rows as bad. The authors describe zero padding of bad signals.
* The source event tables contain sleep labels in 52 screw sessions and only column headings in the other 29 and in all HD sessions. Each scored recording has 8,640 stages lasting ten seconds each. The source onset and sample fields advance by only one second per row. The [GIN tutorial, section 3-4](https://gin.g-node.org/hiobeen/Mouse_EEG_ChronicSleepRestriction_Kim_et_al) distributes the stage rows evenly across the screw recording. Following that method, row zero starts at sample zero and each subsequent row starts 5,000 samples (10 seconds) later. The original timing columns are available as `source_onset` and `source_sample`. Stage order, durations and labels are unchanged. Use the BIDS event tables for this alignment. The embedded EEGLAB events retain the source timing.

## Directory layout

Each mouse has nine session folders. Within each `sub-*/ses-*/eeg/` directory, the task and acquisition labels link each EEGLAB pair to its recording sidecar, channel table and event table.

```text
dataset_description.json
participants.tsv
participants.json
events.json
channels.json
montage.csv
sub-*/ses-*/eeg/
    *_eeg.set
    *_eeg.fdt
    *_eeg.json
    *_channels.tsv
    *_events.tsv
derivatives/neuralreport/
    report.html
    summary.json
```

## Quality control

The NeuralReport in `derivatives/neuralreport/` covers the 18 baseline recordings from all nine mice. Each mouse contributes one screw and one high-density recording. The 234 recording-hours include overlapping streams. The other 138 recordings from sleep restriction and recovery were outside the QC sample. This report used the original baseline files and source event timing. Use the corrected BIDS tables for stage alignment.

## Ethics

The data descriptor states, “All animal experimental procedures were approved by the Institutional Animal Care and Use Committee at Korea Institute of Science and Technology (AP-2014L7002).”

## License

The [GIN license](https://gin.g-node.org/hiobeen/Mouse_EEG_ChronicSleepRestriction_Kim_et_al/raw/master/LICENSE) is Creative Commons Attribution 4.0 International (CC-BY-4.0). See LICENSE for the terms.
