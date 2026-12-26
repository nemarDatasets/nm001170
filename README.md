[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001170-blue)](https://doi.org/10.82901/nemar.nm001170)

# EEG Dataset for Grip-Force-Level Motor Imagery

## What this dataset is

BIDS (raw) EEG dataset: EEG Dataset for Grip-Force-Level Motor Imagery. This deposit contains 1 participant(s); 3 EEG recording(s); task(s): gripforce (2 runs), rest (1 recording). Source record: https://zenodo.org/doi/10.5281/zenodo.21470456.
This BIDS dataset contains 3 recordings from 1 subject label, 0.9 h of data in total (measured from the file headers).


## Citation and contact

Zhao, Jialing. "EEG Dataset for Grip-Force-Level Motor Imagery". https://zenodo.org/doi/10.5281/zenodo.21470456. This deposit is a BIDS conversion of that release (recordings rewritten as BrainVision float32; see What was converted).

## Source
Upstream record: EEG Dataset for Grip-Force-Level Motor Imagery, https://doi.org/10.5281/zenodo.21470456 (CC-BY-4.0), retrieved 2026-12-05.
Associated publication: https://doi.org/10.21203/rs.3.rs-10454191/v1
Participant count: the preprint reports 12 participants; the upstream record holds three files for one participant, and only those are here.

## What was converted
- Every recording file of the type above found in the upstream record, one BIDS recording per upstream file. The task label `gripforce` is taken from the study title and protocol, `rest` from the upstream file name marked REST, and run numbers from the upstream file names.
- The 3 upstream recording files (Neuroscan CNT) were read with `mne.io.read_raw_cnt` and rewritten as BrainVision files (`.vhdr/.vmrk/.eeg`, IEEE float32) with MNE-Python and mne-bids. Sampling rate, channel names and units come from the source files (calibrated µV stored in the CNT header); sampling rate(s) in this release: 1000 Hz. Read back from the BrainVision files, the first and the last 30 000 samples of every recording agree with the source to float32 precision (largest relative difference 4.1e-08).
- No filtering, resampling, re-referencing or channel removal was applied here. All channels are typed EEG.
- Recording dates and subject fields were removed from the headers. Electrode coordinates that the file readers derive from default layouts are not included.
- 300 event markers stored in the source files are written to `events.tsv` and the `.vmrk` files. Their values are the codes stored in the files; neither the upstream record nor the preprint says which code means which condition.

## Ethics
From the associated preprint (https://doi.org/10.21203/rs.3.rs-10454191/v1): "The study was approved by the Ethics Committee of Tianjin University of Technology and Education (approval no. 2025-08)." The preprint also states that all participants provided written informed consent.

## What was left out
Everything in the upstream record that is not one of the recording files above (see the record for its file list). See the upstream record above for those files. No per-subject demographics were added: `participants.tsv` lists the subject labels only.

## Conversion

Packaged as BIDS EEG (`DatasetType`: `raw`) with BIDS sidecars; signal values were carried over to float32 as described in What was converted. Sidecar sampling frequency: 1000.0 Hz.

## Licence and ethics status (2026-12-05)

- Licence recorded for this deposit: CC-BY-4.0 (matching the open licence stated by the source record).
- Ethics approvals recorded in dataset_description.json: the approval quoted under Ethics.

## At a glance

- 1 participant(s); 3 EEG recording(s); task(s): gripforce, rest; device (sidecar): Neuroscan; sampling 1000.0 Hz (values carried over to float32; details in What was converted).

## File layout

- Channels per recording (rows of `channels.tsv`): 60 channels in 3 recording(s).
- `sub-<label>/eeg/`: recordings with `eeg.json`, `channels.tsv`, `events.tsv` and `events.json`; `sub-<label>/sub-<label>_scans.tsv` lists them.
- `derivatives/neuralreport/`: automated quality-control report.
- `dataset_description.json`, `participants.tsv`, `participants.json`, `CHANGES`, `LICENSE`.
