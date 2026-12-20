# Effect of time-restricted eating on neurovascular coupling response in older adults: A pilot trial

NEMAR copy of a public fNIRS data release, converted to BIDS-NIRS (BIDS 1.10, SNIRF). Please cite the original release.

## Original description (repository metadata, shortened)

Aging results in significant impairment of cerebromicrovascular endothelial function, which promotes neurovascular coupling (NVC) dysfunction and is linked to the genesis of cognitive decline. Time-restricted eating (TRE) can improve macrovascular endothelial function, but its effect on [...]


## Citation and contact

Langley, Ana Clara, Yabluchanskiy, Andriy. "Effect of time-restricted eating on neurovascular coupling response in older adults: A pilot trial". https://data.mendeley.com/datasets/d68zj7z7nf. This deposit is a BIDS-NIRS conversion of that release.

## Source

- Repository: mendeley (mendeley:d68zj7z7nf)
- Dataset DOI: https://doi.org/10.17632/d68zj7z7nf
- URL: https://data.mendeley.com/datasets/d68zj7z7nf
- Creators (repository metadata): Langley, Ana Clara; Yabluchanskiy, Andriy
- Publication year: 2024
- Licence stated by the source: CC-BY-4.0 (https://creativecommons.org/licenses/by/4.0/legalcode)
- Candidate paper (census link probable, not confirmed): doi:10.1093/geroni/igae098.3956 (EFFECT OF TIME-RESTRICTED EATING ON NEUROVASCULAR COUPLING AND METABOLIC PROFILE IN OLDER ADULTS)


## Licence and ethics status (2026-12-01)

- Licence recorded for this deposit: CC-BY-4.0 (matching the open licence declared by the source repository).
- Ethics approvals recorded in dataset_description.json: University of Oklahoma Health Campus IRB approved protocol #14856..


## At a glance

- 6 participant(s); 2 sessions per participant (`ses-V1`, `ses-V2`); 12 SNIRF recording(s) total; 96 `NIRSCWAMPLITUDE` channels per recording (48 source-detector pairs at 760 and 850 nm); task(s): unknown; device (sidecar): NIRx Medizintechnik GmbH NIRScoutX 64x32; sampling 3.90625 Hz (rounded to 3.91 Hz in BIDS summaries) (conversion preserves the original signal values in BIDS-NIRS format; details in Conversion below).

## Contents of this copy

- Recordings converted: 12 of 12 selected (nirx files in the release); subjects: 6; total duration: 1.441 h.
- fNIRS recording files found by the census, by format: {'nirx': 12}. Only the nirx files were converted.
- Other files in the release, not converted (file type: count, from the census inventory): {'mat': 12, 'ds_store': 2}. They stay available from the source repository.
- Not converted: NIRx side files (.dat, .avg, .set, .inf, .tpl, _config.txt) and the _probeInfo.mat probe files; short-separation detector columns outside the S-D-Mask are not converted. They stay available from the source repository.
- Tasks (BIDS task labels): unknown.
- Device (census): NIRx.
- Wavelengths (census, nm): 760; 850.
- Signal type (census): raw CW intensity (NIRx .wl1/.wl2).
- BIDS channel types in the converted files: 96 `NIRSCWAMPLITUDE` channels per recording (48 source-detector pairs x 2 wavelengths; 1,152 channel entries across 12 recordings). `channels.tsv` units are `n/a` unless the SNIRF file states a dataUnit.

## Participants

- participants.tsv lists the 6 converted subjects. Only participant_id is given as a column; see the notes below for what the release states about the participants.
- Sessions: ses-V1 = visit before the time-restricted-eating intervention (release folder Before), ses-V2 = visit after it (release folder After).

## Conversion

- NIRx exports (.hdr + .wl1/.wl2) were written to SNIRF 1.1: channels are the S-D-Mask pairs in S-D-Key order, time = sample index / SamplingRate, events from the header marker table (or .evt file); durations are n/a.
- Subject labels: plain source codes are kept; other source codes (names, initials, dates in folder names) are replaced by p###. The source-file -> BIDS mapping is kept by the depositor and not included.
- No signal was filtered, resampled, cropped or rescaled. The conversion was checked by re-reading every output SNIRF and comparing samples, time vector and channel list with the source file (all equal), and by counting events independently in the source.
- Notes from the readers: NIRx export: events from hdr; positions taken from probeInfo.mat (see Optode positions); header Detectors=16 inconsistent with the data columns (368 = 16 sources x 23 detectors); columns read source-major over 23 detectors, the detector grid stated by the header GainSettings matrix (16 x 23), S-D-Mask channels (mean |x| 0.185 vs 0.0447 elsewhere); header Detectors=16 inconsistent with the data columns (368 = 16 sources x 23 detectors); columns read source-major over 23 detectors, the detector grid stated by the header GainSettings matrix (16 x 23), S-D-Mask channels (mean |x| 0.26 vs 0.0313 elsewhere); header Detectors=16 inconsistent with the data columns (432 = 16 sources x 27 detectors); columns read source-major over 27 detectors, the detector grid stated by the header GainSettings matrix (16 x 27), S-D-Mask channels (mean |x| 0.28 vs 0.0934 elsewhere); short-separation bundles declared in the header.

## Optode positions

- The recording files now carry 3D optode positions (SNIRF probe/sourcePos3D and detectorPos3D, millimetres) and optodes.tsv lists the same coordinates.
- Source: the NIRStar `*_probeInfo.mat` files of the release (mendeley:d68zj7z7nf; NIRStar *_probeInfo.mat files; fields probeInfo.probes.coords_s3 and coords_d3; probeInfo.headmodel = 'NIRx'). All 12 probeInfo files of the release hold the same optode coordinates (16 sources, 16 detectors), so one layout is used for every recording.
- These are template positions of the cap layout on a standard head model written by the acquisition software. They were not digitised per participant. The probeInfo files carry no unit field; the values are centimetres (the convention of this NIRx format, as read by MNE-Python's NIRx reader, and the only reading under which the distances match the nominal values of the NIRStar headers) and are written here in millimetres. coordsystem.json says Other because the files do not state the exact template variant or coordinate frame.
- Source-detector distances computed from these positions: 25.6-46.8 mm for the regular channels (the NIRStar headers give nominal 30 mm).
- The 2D layout coordinates of probeInfo (coords_s2/coords_d2, unitless drawing coordinates) are not converted.

## Events

- 48 events over all runs, one events.tsv per run with events; trial_type is the stimulus name in the source file.
- Condition labels found by the census (in the release files; not necessarily in events.tsv): 1; 2; 3; 4.

## Ethics

- Approval: University of Oklahoma Health Campus IRB approved protocol #14856.

## Known gaps

- three V2 NIRx exports state Detectors=16 in the header while their data have more detector columns: one with 432 columns (16 sources x 27) and two with 368 (16 x 23). Each is read source-major over the detector grid of its data: the header's own GainSettings matrix has exactly 16 rows x 27 (resp. 23) columns in each of these files, the two other 432-column exports of the release state Detectors=27 with the same 16 x 27 Gains matrix, and the S-D-Mask channels are brighter than the other columns (3.0 x for the 432-column file, 4-8 x for the 368-column files). The probeInfo.mat files of the release describe the 16 x 16 montage only (nSource0 16, nDetector0 16, 48 channels) and do not address the extra detector columns; the extra columns are not converted (outside the S-D-Mask).

## Derivatives and excluded directories

- `derivatives/neuralreport/`: automated NeuralReport signal quality and feasibility report (`README.md`, `dataset_description.json`, `report.html`, `summary.json`).
- No `sourcedata/` or conversion script directories are included in this repository.
- Associated paper (not included as PDF due to licence): https://doi.org/10.1093/pnasnexus/pgae505

## Paper and verification

- Paper: Ana Clara da C. Pinaffi‐Langley (first author) (2024). Energy metabolism dysregulation, cerebrovascular aging, and time-restricted eating: Current evidence and proof-of-concept findings. PNAS Nexus. https://doi.org/10.1093/pnasnexus/pgae505
- Association with this dataset: confirmed: the paper cites this dataset in its Data Citations ("Langley AC, Yabluchanskiy A. 2024. Effect of time-restricted eating on neurovascular coupling response in older adults: a pilot trial [dataset]. Mendeley Data. V1. Amsterdam: Elsevier. [Updated 2024 Nov 7]. 10.17632/d68zj7z7nf.1") and describes the same pilot: 6 participants (100% female, mean age 60.2 years) with NIRScout recordings before and after 6 months of time-restricted eating, matching the 6 subjects and 2 sessions per subject (12 recordings total) here.
- Verified against the associated PNAS Nexus paper (no conversion scripts directory is included in this deposit).
- Agrees (6): device.make (NIRx); device.model (NIRScout); device.wavelengths_nm (760, 850); placement.n_sources (16); placement.n_detectors (16); participants.n (6).
- Filled in from the paper (1): ReferencesAndLinks = https://doi.org/10.1093/pnasnexus/pgae505 in dataset_description.json (the paper).
- Stated by the paper, not in the BIDS metadata of this deposit (not written into data or participant files) (6): placement.anchors_10_20 (F3, AF7, AF3, Fz, Fpz, AF4, F4, AF8, FC6, C4, FC2, CP2, FC1, CP1, C3, FC5, F5, F [...]); placement.regions (prefrontal cortex, motor cortex); participants.age_mean (60.2); participants.age_sd (3.9); participants.age_unit (years); participants.population (older adults).
- Disagrees (0): nothing.
## SNIRF container notes
- All 12 files open with `mne.io.read_raw_snirf` (MNE-Python 1.13.2) and pass the pysnirf2 validator; the data arrays are identical to the previous version.

## File Layout

- `dataset_description.json`, `participants.tsv`, `participants.json`, `task-unknown_events.json`, `CHANGES`, `README.md`, `LICENSE`: BIDS root metadata, root event definitions, and official CC-BY-4.0 license text.
- `sub-TRE001/`, `sub-TRE003/`, `sub-TRE004/`, `sub-TRE005/`, `sub-TRE006/`, `sub-TRE008/`: Each contains `ses-V1/` and `ses-V2/` session directories with `ses-*_scans.tsv` (acquisition dates scrubbed) and `nirs/` holding `*_task-unknown_nirs.snirf`, `*_nirs.json`, `*_channels.tsv`, `*_events.tsv`, `*_optodes.tsv`, and `*_coordsystem.json` (12 SNIRF recordings total, 96 channels each at 3.91 Hz).
- `derivatives/neuralreport/`: Quality-control report (`report.html`, `summary.json`, `dataset_description.json`, `README.md`).
