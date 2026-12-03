# What OnlyFans management agencies disclose on their websites

Aggregated counts from a reading of the public websites of agencies that manage creators on OnlyFans and similar platforms (Fansly, MYM and others). Published by Allyela, an independent directory of what such agencies disclose.

- Report and latest figures: https://allyela.com/directory/figures
- French version: https://allyela.com/fr/annuaire/chiffres
- Reading date of this edition: 2026-12-03 (300 agency websites; 234 were read on 2026-11-23 and not read again, 66 were read on 2026-12-03)

## Files

- `figures.csv`: one row per count.
- `figures.json`: the same rows, with the source, licence and reading date.
- `figures-chart.svg`: a bar chart of the five disclosure counts.

The current files are always at:

- https://allyela.com/directory/figures.csv
- https://allyela.com/directory/figures.json
- https://allyela.com/directory/figures-chart.svg

## Columns

| Column | Meaning |
|---|---|
| `section` | The table the row belongs to: `disclosure`, `rating`, `control`, `country`, `platform` or `service` |
| `item` | What is counted, in English |
| `agencies` | The number of agencies it applies to |
| `total` | The number of agencies whose websites were read |
| `share_percent` | `agencies` out of `total`, as a whole percentage |
| `reading_date` | The date of the reading (ISO 8601) |

## Method

Up to eight pages of each agency's public website were read, and only what the pages state was recorded, each fact with the passage it comes from. A fact that could not be found is counted as not published. Legal records come from official company registers, matched by registration number.

## What these figures do not show

- They count what an agency's website says, not what the agency does. An agency may offer terms it does not publish, or publish terms it does not follow.
- A fact that sits on a page that was not read, or only in a message to a creator, is not counted.
- Every figure is a reading on one date. Websites change; the date is part of the figure.

## What is not in this dataset

No agency is named and no row describes a single agency. The dataset holds counts only, and nothing about any person.

## Licence and citation

The counts and the chart are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Please cite:

> Allyela, "OnlyFans agency statistics 2026: what 300 agencies disclose", reading of 2026-12-03, https://allyela.com/directory/figures, https://doi.org/10.5281/zenodo.24727205

The same files are on [Zenodo](https://doi.org/10.5281/zenodo.24727205) (the DOI always points to the newest version), [Hugging Face](https://huggingface.co/datasets/allyela/onlyfans-agency-disclosure-statistics-2026), [Kaggle](https://www.kaggle.com/datasets/allyella/onlyfans-agency-disclosure-statistics-2026) and [GitHub](https://github.com/data-allyela/onlyfans-agency-disclosure-data).

Some agency names and website addresses used to find the websites came from the OFAgencies open dataset, used under CC BY 4.0.

## Contact

privacy@allyela.com
