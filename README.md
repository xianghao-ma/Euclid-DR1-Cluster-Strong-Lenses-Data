# Euclid DR1 Cluster Strong Lenses

This catalogue accompanies *Strongly Lensed Images in Galaxy Clusters from Euclid DR1: A Gold Sample for High-Precision Lens Modelling*.

We identified **1,051 strong-lens candidates** in 33,101 Euclid DR1 galaxy cluster fields, including 719 Grade A and 332 Grade B candidates.

[![Figure 2. A six-by-six grid of Euclid DR1 strong-lens candidates grouped by lens scale.](figures/figure2.jpg)](figures/figure2.jpg)

**Figure 2.** Thirty-six Grade A candidates. The top two rows show extended cluster-scale lenses, the middle two compact cluster-scale lenses and the bottom two galaxy-scale lenses. [View full resolution](figures/figure2.jpg)

## Repository structure

```text
Euclid-DR1-Cluster-Strong-Lenses-Data/
├── candidates_AB.csv
├── parent_sample.csv
├── regions.csv
├── literature_matches.csv
├── prompts.json
├── figures/
│   └── figure2.jpg
└── README.md
```

## Data files

| File | Rows | Contents |
| --- | ---: | --- |
| [candidates_AB.csv](candidates_AB.csv) | 1,051 | One primary candidate per Grade A or B field, with lens coordinates, votes, lensing probability, grade, lens scale and arc radius where measured. |
| [parent_sample.csv](parent_sample.csv) | 33,101 | One row per screened field, with parent catalogue information, screening score and selection status. |
| [regions.csv](regions.csv) | 2,899 | Pixel and sky coordinates for 2,593 arc traces and 306 candidate image positions. |
| [literature_matches.csv](literature_matches.csv) | 1,051 | Previous lens reports and archival HST and JWST imaging coverage for each candidate. |
| [prompts.json](prompts.json) | — | Prompts and inference settings for cutout selection, initial screening and multi-agent reassessment. |

## Table relationships

- `field_id` links each candidate in `candidates_AB.csv` to its field in `parent_sample.csv`.
- `lens_id` links each candidate to one row in `literature_matches.csv` and one or more rows in `regions.csv`.

Sky coordinates are in ICRS degrees and angular separations are in arcseconds. Appendix A of the paper describes the table columns and search prompts.
