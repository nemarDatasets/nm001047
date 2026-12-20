[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001047-blue)](https://doi.org/10.82901/nemar.nm001047)

# GammaOVModel: preprocessed human ECoG responses to grayscale visual patterns

## What this dataset is

Electrocorticography from three patients viewing 86 static grey-scale spatial patterns (500 ms stimulus, 500 ms grey screen), released with Hermes, Petridou, Kay & Winawer, eLife 2019. This copy is derived data: it holds the authors' preprocessed runs (published in the upstream OSF source release; this copy holds their BrainVision conversion under sub-*/ieeg/) for the visual-cortex electrodes they analysed (2 to 7 channels per participant), not the full raw grids.


## Citation and contact

Dora Hermes, Natalia Petridou, Kendrick Kay, Jonathan Winawer. OSF dataset release: "GammaOVModel" (https://doi.org/10.17605/osf.io/eqjxb, Version 1, CC-BY-4.0). Associated publication: Hermes et al. (2019), "An image-computable model for the stimulus selectivity of gamma oscillations", eLife 8:e47035 (https://doi.org/10.7554/eLife.47035).

## Source and license

- Source record: https://osf.io/eqjxb/ (doi:10.17605/osf.io/eqjxb)
- License: the OSF record carries CC-BY 4.0, which this copy uses. The source `dataset_description.json` says `CC BY`; the source README names the Public Domain Dedication and License v1.0.
- Paper: https://doi.org/10.7554/eLife.47035

## Conversion for NEMAR

Preprocessed runs were written to BrainVision as stored. Events, channel tables, participant table, task description, manufacturer, institution, reference and line frequency are copied from the source BIDS files. Electrode coordinates are copied from the source `electrodes.tsv` (participant-native MRI space, mm).

## Known limitations

- Derived, channel-selected data: the source BIDS `ieeg` folders hold sidecars only, and the signals exist in the release only as the preprocessed derivative.
- The amplitude is labelled uV; the conversion read no unit from the source preprocessing files.

## Ethics

> Subjects gave informed consent and the study was approved by the Institutional Review Board (IRB) at Stanford University (11354) and the Medisch Ethische Toetsingscommissie Utrecht (METC Utrecht) at the UMC Utrecht (14-420) in accordance with the 2013 provisions of the Declaration of Helsinki.

Source of this statement: Hermes et al. 2019, doi:10.7554/eLife.47035 (Europe PMC PMC6839904), checked verbatim on 2026-11-28.

## How to cite

Cite: Hermes D, Petridou N, Kay K, Winawer J. 2019. An image-computable model for the stimulus selectivity of gamma oscillations. eLife 8:e47035. doi:10.7554/eLife.47035

## Licence and ethics status (2026-12-02)

- Licence recorded for this deposit: CC-BY-4.0 (matching the open licence stated by the source record).
- Ethics approvals recorded in dataset_description.json: Subjects gave informed consent and the study was approved by the Institutional Review Board (IRB) at Stanford University (11354) and the Medisch Ethische Toetsingscommissie Utrecht (METC Utrecht) at the UMC Utrecht (14-420) in accordance with the 2013 provisions of the Declaration of Helsinki.

## At a glance

- 3 participant(s); task(s): soc.
