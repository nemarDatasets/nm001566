# Nine-day continuous recording of EEG and 2-hour of high-density EEG under chronic sleep restriction in mice

This derivative BIDS dataset (the HD-EEG recordings were down-sampled from 1 kHz to 500 Hz after recording) contains EEG recordings from nine male mice (*Mus musculus*) of C57BL/6 and 129S4/SvJae hybrid varieties. The animals were 12 weeks old at surgery. The study recorded sleep and sleep restriction across nine experimental days, including baseline, five chronic sleep-restriction days, and recovery days. The source paper reports 18 hours of sleep restriction on five consecutive days, with freely available food and water.

## Recordings

There are 156 EEGLAB recordings (`.set` with associated `.fdt`) from subjects `sub-01` through `sub-09` and sessions `ses-01` through `ses-09`. The screw EEG was digitized at 500 Hz during acquisition. The HD-EEG was acquired at 1 kHz and down-sampled to 500 Hz after recording, as stated in the source paper. The deposited sampling rate of every recording is 500 Hz, as reported by its JSON sidecar and channel TSV.

- 81 screw recordings: four stored channels per recording — two EEG channels (`Frontal_Screw`, `Parietal_Screw`), one accelerometer channel (`ACC`), and one trigger/event channel (`event`). The JSON sidecars classify these as 2 EEG, 1 EMG/accelerometer, and 1 miscellaneous channel. These are the continuous 24-hour recordings.
- 75 high-density EEG recordings: 36 EEG channels per recording (`Ch01`–`Ch36`). These are intermittent 2-hour recordings. No HD-EEG recording is present for `ses-08` for `sub-01`–`sub-04`, `sub-06`, or `sub-07`, matching the source dataset's missing second recovery-day HD-EEG data.

All recordings have matching JSON sidecars, channel TSVs, and event TSVs. HD-EEG event TSVs are empty placeholders; screw event TSVs contain the source event annotations where present. Channels flagged as bad in the source data are kept in the recordings and marked `bad` in the channel TSVs (546 channel rows across the dataset).

## Session mapping

The nine sessions correspond to the source recording days as follows: `ses-01` baseline (`BL`), `ses-02` first sleep-restriction day (`SR1`), `ses-03` second sleep-restriction day (`SR2`), `ses-04` third sleep-restriction day (`SR3`), `ses-05` fourth sleep-restriction day (`SR4`), `ses-06` fifth sleep-restriction day (`SR5`), `ses-07` first recovery day (`R1`), `ses-08` second recovery day (`R2`), and `ses-09` third recovery day (`R3`).

## Source

Source dataset: GIN repository `hiobeen/Mouse_EEG_ChronicSleepRestriction_Kim_et_al`, version 2.0.4, <https://gin.g-node.org/hiobeen/Mouse_EEG_ChronicSleepRestriction_Kim_et_al>. Associated paper DOI: [10.1038/s41597-022-01354-x](https://doi.org/10.1038/s41597-022-01354-x).

## Provenance, ethics, and license

The upstream source is the GIN repository [Mouse_EEG_ChronicSleepRestriction_Kim_et_al](https://gin.g-node.org/hiobeen/Mouse_EEG_ChronicSleepRestriction_Kim_et_al), version 2.0.4. The associated publication is Han, Hio-Been; Kim, Bowon; Kim, Youngsoo; Jeong, Yong; and Choi, Jee Hyun, “Nine-day continuous recording of EEG and 2-hour of high-density EEG under chronic sleep restriction in mice,” *Scientific Data* 9, 225 (2022), [doi:10.1038/s41597-022-01354-x](https://doi.org/10.1038/s41597-022-01354-x). All animal experimental procedures were approved by the Institutional Animal Care and Use Committee at Korea Institute of Science and Technology (AP-2014L7002).

The dataset is distributed under the [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/) license.

## Directory layout

```text
dataset_description.json
participants.tsv
participants.json
README.md
CHANGES
LICENSE
.bidsignore
montage.csv
sub-01/ ... sub-09/
  ses-01/ ... ses-09/
    eeg/
      *.set
      *.fdt
      *_<task>.json          (e.g. sub-01-BL_screw.json)
      *_<task>_eeg_channels.tsv
      *_<task>_eeg_events.tsv
```

`montage.csv` is a source montage table retained at the dataset root and excluded from BIDS validation by `.bidsignore`. No code directory is present in this checkout.

## License

Upstream GIN license file: https://gin.g-node.org/hiobeen/Mouse_EEG_ChronicSleepRestriction_Kim_et_al/raw/master/LICENSE
