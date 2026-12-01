[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm000550-blue)](https://doi.org/10.82901/nemar.nm000550)

# Functional Near Infrared Spectroscopy_AAT_Healthy

Source: doi:10.7910/DVN/U57AK0 (CC0-1.0). Authors as listed by the source: Karin Hediger, Rahel Marti.
References: https://doi.org/10.1371/journal.pone.0274833

Prefrontal cerebral oximetry (two forehead sensors, one sample every 4 s) during therapy sessions with and without a dog.

This BIDS-NIRS conversion holds 119 recording(s) from 20 participant label(s). Dataset type: derivative.

## What the data are
- Device as named in the paper: SenSmart Model X-100 oximeter, wavelengths 730, 760, 810 and 880 nm (written to probe/wavelengths), 0.25 Hz.
- One recording per upstream session (column SN); sessions are numbered per participant in upstream order.
- Data channels: rSO2 of sensor 1 and 2 (label StO2, unit %). Aux channels: HbI_1/HbI_2 (g/dL) and Ref_1/Ref_2 as given.
- Events: segments of the upstream 'phase' column (phase_a..phase_e) and non-empty 'Marker' cells. scans.tsv carries the upstream condition and dog columns.

## What was changed in conversion
- Rows converted to SNIRF; values unchanged.
- Time is built from the row order and the sampling rate stated in the paper ('measurements were recorded at a frequency of 0.25 Hz'); the source's time column is not used because, as exported, it advances 96 s per row and wraps at midnight.
- The date column, the time column and the 'file' and 'folder' columns are not copied.

## Not stated by the source (left n/a, NaN or nominal)
- Optode positions (NaN). The paper places the two sensors right and left of the midline on the forehead, corresponding to F1, F3, F2 and F4; it does not give per-sensor coordinates.
- Meaning of the Ref channels beyond 'Ref channel 1/2'.

## Reading the files
StO2 has no channel type in released MNE (1.13.2), which cannot open these files; mne-python PR #14608 reads them as misc.

## Ethics
Ethics statement, verbatim from Europe PMC full text PMC9534402 (doi:10.1371/journal.pone.0274833, the article the dataset accompanies), Methods:

> The study design was approved by the local ethics committee, Ethics Commission Northwest and Central Switzerland (Project ID 2017–00540), and by the Veterinary Office of the Canton of Basel-Stadt, Switzerland (No. 2713) and was registered at clinicaltrials.gov (NCT03341325).

## Coverage vs the paper

The paper reports 21 healthy adults x 6 sessions (3 live dog, 3 plush animal; 126 sessions). This conversion contains 20 participants and 119 sessions: sub-02, 03, 04, 05, 06, 07, 09, 11, 12, 13, 14, 15, 16, 17, 19, 23, 24, 27, 28 with 6 sessions each (3 AAT/live-dog + 3 control/plush) and sub-25 with 5 sessions (2 AAT + 3 control). Upstream session numbers run 001-132 with 091-102 and 120 absent. The source workbook and paper do not state why these sessions/participants are absent; whether the absent sessions were excluded upstream or in conversion is not stated in this deposit. Original Dataverse title: "Functional Near Infrared Spectroscopy_AAT_Healthy" (doi:10.7910/DVN/U57AK0, CC0-1.0).
