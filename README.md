# Goliath Grouper Trophic Dynamics

Data and code for:

> Malinowski, C.R., Stallings, C.D., Cusick, J.A., Ellis, R.D., McKenzie, R.,
> Tzadik, O.E., Coleman, F.C., and Koenig, C.C. *When recovery becomes
> controversial: reconciling perceptions and trophic evidence for a recovering
> marine predator.* In preparation.

C.R. Malinowski and C.D. Stallings contributed equally.

The analyses use stomach contents from 775 adult Goliath Grouper
(*Epinephelus itajara*) sampled non-lethally off the Atlantic and Gulf coasts
of Florida (2010 to 2015), plus white muscle stable isotope (δ¹⁵N) values
compared against published values for Florida groupers and snappers.

## Repository structure

```
.
├── 01_data_prep.qmd                  Clean raw diet data; writes data/df_diet_clean.rds
├── 02_region_diet_comparison.qmd     PERMANOVA + CAP, Gulf vs. Atlantic
├── 03_sex_diet_comparison.qmd        PERMANOVA + CAP, female vs. male vs. transitional
├── 04_EI_logistic_regression.qmd     Logistic regression, EI prey presence ~ sex × region
├── 05_equivalence_tests.qmd          One-sided bootstrap equivalence tests on %FO and %W
├── 06_collection_map.qmd             Map of collection locations
├── 07_prey_table.qmd                 Prey species %FO table (renders to .docx)
├── 08_trophic_step_comparison.qmd    δ¹⁵N trophic step test vs. Florida reference fishes
├── data/                             Input data (see below)
├── outputs/                          Figures and tables written by 08
└── GG_Trophic_Dynamics.Rproj
```

Each `.qmd` renders to a self-contained `.html` report (except `07`, which
renders to `.docx`) that shows the code, results, and figures. Rendered
reports are not tracked in this repository; render the scripts locally to
produce them (see below).

## Manuscript items by script

| Manuscript item | Script |
|---|---|
| Figure 1 (map panel) | `06_collection_map.qmd` |
| Figure 3 | `05_equivalence_tests.qmd` (section "%FO including empty stomachs") |
| Figure 4 | `08_trophic_step_comparison.qmd` (`outputs/trophic_step_overview_d15N.png`) |
| Table S1, Figures S1 to S3 | `03_sex_diet_comparison.qmd` |
| Table S2, Figures S4 to S6 | `02_region_diet_comparison.qmd` |
| Tables S3 and S4 | `04_EI_logistic_regression.qmd` |
| Table S5 | `07_prey_table.qmd` |

Figure 2 contains photographs only and has no associated code.

## Data

| File | Description |
|---|---|
| `data/df_diet.xlsx` | Raw stomach contents, long format: one row per prey item per fish. Fish with empty stomachs have one row with blank prey fields. |
| `data/df_diet_clean.rds` | Cleaned version of the above, written by `01_data_prep.qmd` and read by scripts 02 to 07. |
| `data/df_sia_gg_prey.csv` | Stable isotope values measured in this study, one row per sample. `sample_type` is `goliath_grouper` (white muscle δ¹³C and δ¹⁵N) or `prey` (δ¹⁵N of prey items recovered from Goliath Grouper stomachs). |
| `data/df_sia_literature.csv` | Published stable isotope summaries (species-level mean, SD, and n of δ¹³C and δ¹⁵N) for Gulf of Mexico and South Atlantic fishes, one row per species per study, with full citations and DOIs. |

Key columns in `df_sia_gg_prey.csv`: `sample_type`, `fish_id` (matches
`df_diet.xlsx`; blank for 8 prey items whose stomach could not be linked to a
fish), `source_specimen_id` (the label used when prey were processed, as tag
number and date), `region`, `collection_date` (YYYYMMDD), `gg_tl_cm` (total
length of the Goliath Grouper), `tissue`, `prey_code`, `prey_species`, `d13C`,
`d15N` (‰). Two fish carry implausible white muscle values (δ¹⁵N about 160‰)
that are removed by the quality control filter in script 08.

Key columns in `df_sia_literature.csv`: `source_compilation`,
`region_reported`, `taxonomic_group`, `scientific_name`, `common_name_notes`,
`n`, `tissue_type`, `d13C_mean`, `d13C_sd`, `d15N_mean`, `d15N_sd` (‰),
`study_location`, `full_citation`, `doi_link`, `methodological_notes`.

Key columns in `df_diet.xlsx`: `fish_id`, `age_class`, `collection_date`,
`collection_site`, `latitude`, `longitude`, `sex`, `region`, `tl_cm`,
`age_years`, `stomach_contents`, `prey_code`, `prey_species`,
`prey_common_name`, `prey_broad_taxonomy`, `prey_family`, `prey_weight_g`,
`prey_num_individuals`, `fish_invert_category` (fish or invertebrate crossed
with economically important (EI) or not (NEI)), `economically_important`,
`fishing_gear`, `fishing_gear_weight_g`.

## Reproducing the analyses

**Requirements:** R (≥ 4.5) and Quarto (≥ 1.4). Analyses were run with
R 4.5.3; the full package versions are printed in the *Session info* section
at the end of each rendered report.

R packages: `tidyverse`, `openxlsx`, `skimr`, `janitor`, `vegan`, `ggrepel`,
`car`, `emmeans`, `broom`, `knitr`, `patchwork`, `rphylopic`, `maps`,
`flextable`, `officer`.

```r
install.packages(c(
  "tidyverse", "openxlsx", "skimr", "janitor", "vegan", "ggrepel", "car",
  "emmeans", "broom", "knitr", "patchwork", "rphylopic", "maps",
  "flextable", "officer"
))
```

**Run order:** open `GG_Trophic_Dynamics.Rproj` (or set the working directory
to the repository root) and render `01_data_prep.qmd` first. Scripts 02 to 08
are independent of one another and can be rendered in any order. From a
terminal:

```bash
quarto render 01_data_prep.qmd
quarto render 02_region_diet_comparison.qmd
# ... and so on for 03 to 08
```

**Notes:**

- All random procedures (PERMANOVA permutations and bootstrap resampling)
  use fixed seeds, so results reproduce exactly.
- `05_equivalence_tests.qmd` downloads prey silhouettes from
  [PhyloPic](https://www.phylopic.org/) and needs an internet connection.

## License

TBD

## Citation

TBD (add the Zenodo DOI once the archive is minted).
