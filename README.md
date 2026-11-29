# PSYC5010 Group Project

**Associations between Chronic Diseases and Life Satisfaction: The Moderating Role of Social Resources and the Mediating Role of Functional Limitation**

CHI Shuxuan, IP Ho Ching, YU Guo, DING Ruoxu, HUANG Hongyi
Department of Psychology, The Chinese University of Hong Kong · PSYC5010: Seminar in Research Methods I · Dr. XU Xingya

Repository: <https://github.com/DerrickHHY/PSYC_5010_Project>

---

## Overview

This repository accompanies our PSYC5010 group project report. Using data from **Round 11 of the European Social Survey (ESS11, edition 4.2)**, we examined whether the number of self-reported chronic conditions is associated with life satisfaction, whether this association is moderated by two facets of social resources (confidant availability and social contact frequency), and whether activity limitation mediates the association.

**Design at a glance**

- **Data:** ESS Round 11 (edition 4.2), face-to-face survey of residents aged 15+ in 30 European countries.
- **Sample:** 50,116 respondents initially; 827 excluded for failing the health-problem checklist and 1,499 by listwise deletion on focal variables → **final analytic sample N = 47,790**.
- **Weighting:** all models used the ESS post-stratification weight (`pspwght`); predictors were mean-centered; covariates were age, gender, and country fixed effects; α = .05, two-tailed.

**Hypotheses and key results**

| Hypothesis | Result |
|---|---|
| **H1** More chronic conditions → lower life satisfaction | **Supported** (b = −0.181, p < .001) |
| **H2a** Greater confidant availability → higher life satisfaction | **Supported** (b = 0.203, p < .001) |
| **H2b** More frequent social contact → higher life satisfaction | **Supported** (b = 0.237, p < .001) |
| **H3a** Confidant availability weakens the chronic-condition effect | **Supported** (interaction b = 0.018, p < .001); robust across all nine sensitivity analyses |
| **H3b** Social contact frequency weakens the chronic-condition effect | **Not supported** (b = 0.005, p = .121); unstable across sensitivity analyses |
| **H4** *(exploratory)* Activity limitation mediates the association | Partial mediation: indirect effect b = −0.092, p < .001; ≈ **50.7%** of the total association mediated (1,000 bootstrap resamples, seed 123) |

Details of all measures, tables (Tables 1–4), figures, and the nine sensitivity analyses are provided in the project manuscript and its Supplementary Material.

---

## Repository structure

```
.
├── README.md
├── Supplementary_Material.pdf        # Supplementary Material (compiled PDF)
├── Analysis_Output/
│   ├── ESS11e04_2.csv                 # raw ESS11 data
│   ├── ESS11e04_2 codebook.html       # official ESS codebook
│   ├── PSYC5010_Group_Project.Rmd     # full reproducible analysis script
│   └── PSYC5010_Group_Project.html    # knitted report of the script
└── Figures/
    ├── Figure_1.png                   # moderation + Johnson–Neyman figure
    └── Figure_2.png                   # mediation path diagram
```

| File | What it is / why it matters |
|---|---|
| `README.md` | This document: project overview, file guide, and instructions for reproducing the analysis. |
| `Supplementary_Material.pdf` | The compiled PDF of the Supplementary Material: full item-level measurement details, Tables 1–4, Figures 1–2 (embedded), and the complete specifications and results of the nine sensitivity analyses. |
| `Analysis_Output/ESS11e04_2.csv` | The raw data file (ESS Round 11 integrated file, edition 4.2) on which all analyses are based. It must stay in the same folder as the Rmd script, which reads it by a relative path. |
| `Analysis_Output/ESS11e04_2 codebook.html` | The official ESS codebook documenting every variable in the data file: question wording, response scales, and the non-substantive codes (77/88/99, 7/8/9, 999, 9) that the script recodes to missing. |
| `Analysis_Output/PSYC5010_Group_Project.Rmd` | The complete, reproducible analysis script: data cleaning, descriptive statistics, main-effect, moderation, and mediation models, figure generation, and the nine sensitivity analyses. |
| `Analysis_Output/PSYC5010_Group_Project.html` | The knitted output of the Rmd — a browsable report of the data preparation and every model result, for readers who do not want to run R themselves. |
| `Figures/Figure_1.png` | Figure 1 of the Supplementary Material: a 2×2 figure with simple-slope plots of the two interactions at −1 SD, mean, and +1 SD of each moderator (panels a–b) and Johnson–Neyman plots of the conditional slope of chronic conditions (panels c–d). |
| `Figures/Figure_2.png` | Figure 2 of the Supplementary Material: the path diagram of the mediation model (chronic conditions → activity limitation → life satisfaction, with the direct path c′). |

---

## The analysis script: `PSYC5010_Group_Project.Rmd`

### What the script contains

1. **Setup** — loads all required packages (see [Software requirements](#software-requirements) below).
2. **Data load and clean**
   - reads `ESS11e04_2.csv` (only the columns used in the project);
   - builds the chronic-condition count (0–12): the 11 dichotomous health-problem items plus *current* cancer;
   - drops respondents who failed the health-problem checklist (refusal / don't know / no answer);
   - recodes all non-substantive response codes (77/88/99, 7/8/9, 999, 9) to missing;
   - listwise-deletes cases missing on any focal variable;
   - creates factors (gender, education), reverse-codes activity limitation (`hlthhmp_re`), and centers predictors at their weighted grand means.
3. **Descriptive statistics** — unweighted and weighted (`pspwght`) means/SDs, ranges, gender composition, and country counts → **Table 1**.
4. **Main effects (H1, H2a, H2b)** — survey-weighted OLS regressions of life satisfaction on chronic conditions, confidant availability, and social contact frequency (age, gender, country fixed effects as covariates) → **Table 2**, Models 1–2b.
5. **Moderation (H3a, H3b)** — adds the chronic × confidant and chronic × social-contact interaction terms, with a helper function reporting b, SE, t, p, 95% CI, R², and model F; computes ΔR² and Cohen's f² for each interaction → **Table 2**, Models 3a–3b.
6. **Mediation (H4)** — estimates the path model with `lavaan` (sem), with 1,000 bootstrap resamples (seed 123) and sampling weights; reports paths a, b, c′, the indirect and total effects, and the proportion mediated → **Table 3**.
7. **Figures** — simple slopes at ±1 SD and ±1.5 SD of the moderators, Johnson–Neyman intervals on the original scales, the combined 2×2 `Figure_1.png` (via `patchwork`), and the `Figure_2.png` path diagram (via `DiagrammeR` + `rsvg`).
8. **Sensitivity analyses (SA1–SA9)** — robustness checks of the moderation findings (see [Sensitivity analyses](#sensitivity-analyses)).

### How to use the script

1. **Download or clone** the repository.
2. Keep `PSYC5010_Group_Project.Rmd` and `ESS11e04_2.csv` **in the same folder** — the script reads the data with the relative path `read_csv("ESS11e04_2.csv")`.
3. Install R ≥ 4.4.1 (RStudio recommended) and the packages listed under [Software requirements](#software-requirements).
4. Open `PSYC5010_Group_Project.Rmd` in RStudio and click **Knit** (or run the chunks interactively). Knitting re-renders `PSYC5010_Group_Project.html` and re-generates the plots as PNG files in the working directory (the folder containing the Rmd when knitting from RStudio): `interaction_H3a.png`, `interaction_H3b.png`, `jn_H3a.png`, `jn_H3b.png`, `Figure_1.png`, and `Figure_2.png`.
5. If you re-run the script, copy the regenerated `Figure_1.png` and `Figure_2.png` into `Figures/` to keep the repository in sync (the intermediate `interaction_*.png` and `jn_*.png` files are by-products and are not part of the repository).
6. To view the results without running anything, simply open `Analysis_Output/PSYC5010_Group_Project.html` in a browser.

> **Note:** the mediation model runs 1,000 bootstrap resamples and can take a few minutes to finish.

---

## Software requirements

The script was written and tested with:

- **R version 4.4.1 (2024-06-14 ucrt)**

| Package | Version | Used for |
|---|---|---|
| `tidyverse` | 2.0.0 | data import and wrangling (`readr`, `dplyr`, `tidyr`) |
| `interactions` | 1.2.0 | simple slopes, interaction plots, Johnson–Neyman analyses |
| `performance` | 0.20.0 | intraclass correlation (ICC) for the multilevel models |
| `lavaan` | 0.7.3 | bootstrap SEM for the mediation model (H4) |
| `lme4` | 1.1.37 | multilevel models with country random intercepts (SA5) |
| `lmerTest` | 3.1.3 | p-values for the `lme4` models |
| `estimatr` | 1.0.6 | cluster-robust standard errors clustered by country (SA8) |
| `patchwork` | 1.3.2 | combining the four panels into `Figure_1.png` |
| `DiagrammeR` | 1.0.12 | drawing the mediation path diagram (`Figure_2.png`) |
| `rsvg` | 2.7.0 | converting the SVG path diagram to PNG |

Install all of them at once with:

```r
install.packages(c("tidyverse", "interactions", "performance", "lavaan",
                   "lme4", "lmerTest", "estimatr", "patchwork",
                   "DiagrammeR", "rsvg"))
```

---

## Figures

- **`Figures/Figure_1.png`** — Moderation and Johnson–Neyman results. Panels (a) and (b) show the chronic-conditions × confidant-availability (H3a) and × social-contact-frequency (H3b) interactions at −1 SD, mean, and +1 SD of the moderator with 95% confidence bands; panels (c) and (d) show the Johnson–Neyman plots of the conditional slope of chronic conditions across the observed moderator range. The slope was significantly negative across the entire observed range in both cases.
- **`Figures/Figure_2.png`** — Path diagram of the mediation model: chronic conditions → activity limitation (a = 0.131***), activity limitation → life satisfaction (b = −0.699***), and the direct path (c′ = −0.089***); both equations control for age, gender, and country fixed effects.

---

## Sensitivity analyses

Nine sensitivity analyses probed the robustness of the moderation findings. The confidant-availability buffering effect (H3a) was significant in all nine analyses; the social-contact-frequency effect (H3b) was specification-dependent and was not regarded as robust.

| # | Analysis |
|---|---|
| SA1 | Both moderators in one joint model (including their mutual interaction) |
| SA2 | Education and household income added as covariates (N = 38,460) |
| SA3 | Cancer excluded from the condition count (11-item count) |
| SA4 | Respondents with zero conditions excluded (N = 32,510) |
| SA5 | Multilevel models with country random intercepts (null-model ICC = .108) |
| SA6 | Moderators recoded into three categories (joint F tests) |
| SA7 | Alternative weighting: analysis weight (`anweight`) and unweighted |
| SA8 | Cluster-robust standard errors clustered by country |
| SA9 | Core-disease count (heart/circulation, high blood pressure, breathing, diabetes) |

---

## Data and citation

Data: European Social Survey Round 11, integrated file, edition 4.2 — <https://doi.org/10.21338/ess11e04_2>.

If you use the data, please cite:

> European Social Survey European Research Infrastructure (ESS ERIC) (2023). *ESS Round 11: European Social Survey Round 11 Data. Data file edition 4.2.* Sikt – Norwegian Agency for Shared Services in Education and Research, Norway – Data Archive and distributor of ESS data for ESS ERIC. doi:10.21338/ess11e04_2

The data file is redistributed here solely so that the reported analyses can be reproduced and verified; the data remain the property of ESS ERIC.

---

## Authors and course

- CHI Shuxuan, IP Ho Ching, YU Guo, DING Ruoxu, HUANG Hongyi
- Department of Psychology, The Chinese University of Hong Kong
- PSYC5010: Seminar in Research Methods I, Dr. XU Xingya
- November 2026
