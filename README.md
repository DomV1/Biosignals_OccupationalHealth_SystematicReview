# Biosignals_OccupationalHealth_SystematicReview

**Biosignals in Occupational Health: A Systematic Review of Monitoring, Analysis, and Artificial Intelligence-Related Techniques**

Radana Vilimkova Kahankova, Martina Ladrova, Katerina Barnova, Michal Magiera, Radek Martinek, Dominik Vilimek

Department of Cybernetics and Biomedical Engineering, Faculty of Electrical Engineering and Computer Science, VSB–Technical University of Ostrava, Czechia

Corresponding author: Dominik Vilimek (dominik.vilimek@vsb.cz)

This repository holds the open research materials of the systematic review named above: the complete search strategy, the selection criteria and record counts, and the study-level appraisal of all included publications (Supplementary Table S1). The manuscript is currently under peer review; the reference to the published article will be added here once it is available.

## Repository contents

| Path | Content |
|---|---|
| [`search/search_strategy.md`](search/search_strategy.md) | Databases, search date, full query string, and the filters applied in each database |
| [`data/Supplementary_Table_S1.csv`](data/Supplementary_Table_S1.csv) | Supplementary Table S1: descriptive methodological appraisal of the 72 included publications |
| [`CITATION.cff`](CITATION.cff) | Citation metadata for this repository |
| [`LICENSE.md`](LICENSE.md) | Licence terms |

## Scope of the review

The review examines the use of biosignals for the monitoring, analysis, and prevention of work-related health risks. The search was designed primarily around the electrophysiological signals most frequently used in occupational health monitoring (EMG, ECG, EEG). General terms such as biosignal analysis, signal analysis, and signal processing were added so that studies of other physiological modalities would not be overlooked. The review is therefore a focused synthesis of electrophysiological biosignals in occupational health, complemented by other modalities found through the broader terminology. It is not an exhaustive mapping of all biosignal types.

## Search

Three databases were searched: PubMed, IEEE Xplore, and Scopus, covering biomedical, engineering, and multidisciplinary literature. The last search was performed on 9 November 2026. In all databases the results were limited to publications from 2010 to 2026 written in English. The full query string and the database-specific filters are given in [`search/search_strategy.md`](search/search_strategy.md).

## Selection

Records were organised and screened in [Rayyan](https://www.rayyan.ai/). Duplicates across databases were removed before screening. Screening started with the abstracts; publications that could not be excluded on the basis of the abstract were assessed in full text. The selection was confirmed by an independent blinded check by the supervising author. Conflicts were resolved by discussion and a repeated full-text assessment.

Exclusion criteria:

| Code | Criterion |
|---|---|
| R1 | Appropriate topic, but purely visual analysis of image or video data |
| R2 | Appropriate topic, but without biosignal processing |
| R3 | Appropriate topic, but biosignals used only as supporting evidence (not focused on biosignals) |
| R4 | Topic outside the scope of occupational-health assessment |
| R5 | Other issues (ineligible publication type or language) |

Record counts (reported in the manuscript as an adapted PRISMA 2020 flow diagram):

| Stage | Records |
|---|---|
| Identified in PubMed, IEEE Xplore, and Scopus | 419 |
| Duplicates removed | 75 |
| Remaining after duplicate removal | 344 |
| Full text not retrieved | 9 |
| Excluded under criteria R1–R5 (abstract and/or full-text screening) | 263 |
| **Included in the review** | **72** |

Included publications were categorised by type of biosignal (ECG, EMG, EEG, EOG, SpO2, respiration, blood pressure, body temperature, speech), area of interest (stress, muscle strain, respiration, ergonomics, kinematics, mental strain, etc.), and goals and results (measurement system, device, novel approach, methodology analysis, etc.).

## Supplementary Table S1

[`data/Supplementary_Table_S1.csv`](data/Supplementary_Table_S1.csv) contains a descriptive appraisal of each included publication, based on its full text. No standardized quality-assessment or risk-of-bias tool was applied, and the appraisal was not used as an additional exclusion criterion.

File format: CSV, semicolon-delimited (`;`), UTF-8 with byte-order mark, text fields quoted where they contain semicolons.

Structure: one header row, followed by 72 rows (one per included publication), one empty row, and a block of 32 abbreviations used in the table (abbreviation in the first column, meaning in the second).

| Column | Description |
|---|---|
| `DOI` | Digital object identifier of the publication. For the one publication without a DOI, the field contains `NR` followed by the title. |
| `Sample and representativeness` | Number and type of participants and how well they represent the target working population |
| `Acquisition quality` | Recording conditions, duration, reference measurements, and reported acquisition parameters |
| `Processing reproducibility` | Completeness of the reported processing settings and methods |
| `Validation and reference standard` | Validation approach and the reference standard used |
| `Outcome relevance` | Relation of the measured outcome to occupational-health endpoints |
| `Generalizability` | Transferability of the findings to other workplaces and populations |

`NR` means not reported or insufficiently reported; `NA` means not applicable. The remaining abbreviations are listed at the end of the file.

Example of loading the study rows in Python:

```python
import pandas as pd

table = pd.read_csv("data/Supplementary_Table_S1.csv", sep=";", encoding="utf-8-sig", nrows=72)
```

## How to cite

Please cite the article once it is published (the reference will be added here). Until then, cite this repository using the metadata in [`CITATION.cff`](CITATION.cff).

## Licence

The materials in this repository are made available under the Creative Commons Attribution 4.0 International licence (CC BY 4.0). See [`LICENSE.md`](LICENSE.md).
