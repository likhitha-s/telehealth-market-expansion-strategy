# Telehealth Market Expansion Strategy

## Overview

This project analyzed nationwide county-level health data to advise **GetBetterHealth.com (GBH)** on two strategic growth paths: expanding telehealth services (physical and mental health) into underserved counties, and launching a community-level consulting practice to help counties and states address root causes of poor health outcomes. Completed as a group project for NC State's MBA 551 (Predictive Analytics).

## Problem

GBH needed to know three things before committing to these strategies: what actually drives health outcomes across U.S. counties, whether healthcare access (not just health behaviors) measurably affects those outcomes, and which regions would benefit most from telehealth expansion versus root-cause consulting. Without this, GBH risked expanding into markets where the underlying constraint wasn't access to care at all.

## Motivation

The team was engaged as an extension of an earlier efficiency analysis of the U.S. healthcare system, with GBH now asking follow-on questions tied to concrete market-entry decisions. The project offered:

- **Applied predictive modeling** on a real, messy county-level dataset requiring data cleaning, type validation, and missing-value imputation.
- **Business framing under constraints**: findings had to be communicated to senior GBH executives, prioritizing clarity and confidence over technical exhaustiveness.
- **Access vs. behavior**: separating how much of the variation in health outcomes is explained by healthcare access specifically, versus behavioral and socioeconomic factors.

## Approach

**Dataset**: 2024 county-level data from [County Health Rankings](https://www.countyhealthrankings.org/health-data/methodology-and-sources/data-documentation), covering up to 3,195 counties across all 50 states (sample size varies slightly by model depending on data completeness for the variables used).

**Outcomes modeled**: Life Expectancy, Poor Physical Health Days, Poor Mental Health Days.

**Methodology**:
- Verified data types (continuous/nominal/ordinal) and addressed missing values through screening and imputation.
- Used bivariate analysis (Fit Y by X) to assess individual predictor strength (R², RMSE).
- Used Fit Model (multiple regression) to evaluate predictor strength, direction, and significance across all variables simultaneously.
- Used Predictor Screening to rank candidate predictors by contribution for each outcome.
- Compared Stepwise Linear Regression, Boosted Tree, and Bootstrap Forest models for each outcome to confirm the best fit.
- Calculated state- and region-level aggregates (means of county values) in JMP and Tableau for geographic comparison.
- Segmented counties into telehealth-need tiers (physical and mental, separately) based on illness burden, provider shortages, and insurance access.

## Findings

**Life Expectancy** (R² = 0.98, RMSE ≈ 0.4): strongest predictors were Premature Age-Adjusted Mortality, % Age 65 and Older, Premature Death, Poor or Fair Health, and Poor Physical Health Days.

**Poor Physical Health Days** (R² = 0.98, RMSE ≈ 0.07): strongest predictors were Frequent Physical Distress, Poor or Fair Health, Adult Smoking, Poor Mental Health Days, and Frequent Mental Distress.

**Poor Mental Health Days** (R² = 0.90, RMSE ≈ 0.17): strongest predictors were Frequent Mental Distress, Poor Physical Health Days, Frequent Physical Distress, and Excessive Drinking.

**Access matters, measurably**: counties with more primary care physicians had significantly fewer poor physical health days; counties with more mental health providers had significantly fewer mental distress days; higher broadband access (a proxy for telehealth capability) was significantly associated with higher life expectancy. These relationships held at p < 0.0001 across bivariate and multiple regression models.

**Regional disparities**: the South had significantly worse outcomes than every other region on all three metrics (lowest life expectancy, most poor physical health days, most poor mental health days). Hawaii ranked best or near-best on all three. High-need counties were heavily concentrated in the Deep South (MS, AL, LA, AR, GA, SC) and Central Appalachia (WV, KY, TN), with Oklahoma also in the top 10.

**Telehealth opportunity segmentation** *(my contribution — Section 1, Question 5)*: counties were segmented into tiers separately for physical and mental telehealth need, based on illness burden, provider shortages, and insurance access. Tier 1 counties (highest illness burden + severe provider shortages) represent the strongest expansion opportunity; Tier 2 counties reflect either underinsurance-driven or provider-shortage-driven strain; Tier 3 counties have the lowest urgency, where telehealth would supplement rather than fill a gap.

## Impact

The findings gave GBH a data-backed case for prioritizing telehealth expansion in Tier 1 and Tier 2 counties (concentrated in the South and Central Appalachia) rather than nationwide rollout, and pointed the consulting arm toward the same high-need regions with a specific focus: expanding primary and mental health access, growing telehealth capacity, strengthening obesity/prevention programs, addressing income and unemployment barriers, and improving rural health infrastructure and data participation.

## My Role

I led **Section 1, Question 5**: identifying the telehealth opportunities created by the team's health-outcome findings. This included building the physical and mental telehealth need segmentation (tiering counties by illness burden, provider shortages, and insurance access), contributing to the broader analytical modeling and predictor screening work, and building the Tableau visualizations used to present geographic patterns to GBH's executives.

## Tools

- **SAS JMP** — data cleaning, imputation, bivariate/multivariate regression, predictor screening, decision trees, Bootstrap Forest and Boosted Tree modeling
- **Tableau** — state/region-level geographic visualizations
- **PowerPoint** — executive presentation

## Repository Structure

| Path | Purpose |
|---|---|
| `report/project-brief.pdf` | Original project brief and question set from GBH |
| `report/presentation.pdf` | Final executive presentation delivered to GBH |
| `analysis/group-project-with-imputations.jmp` | Shared team JMP file: cleaned/imputed dataset and full regression models for all three outcomes |
| `q5-telehealth-segmentation/project-q5.jmp` | My individual analysis file for Question 5 (telehealth opportunity segmentation) |
| `q5-telehealth-segmentation/project-q5.xlsx` | Supporting spreadsheet for Question 5 |
| `q5-telehealth-segmentation/decision-tree-physical-telehealth-need.jrp` | JMP decision tree output, physical telehealth need tiers |
| `q5-telehealth-segmentation/decision-tree-mental-telehealth-need.jrp` | JMP decision tree output, mental telehealth need tiers |
| `q5-telehealth-segmentation/distribution.jrp` | JMP distribution analysis supporting the segmentation |

## Data Description

- **Source**: [County Health Rankings 2024](https://www.countyhealthrankings.org/health-data/methodology-and-sources/data-documentation), county-level health and socioeconomic indicators, with the variable set reduced for coverage and relevance.
- **Sample size**: up to 3,195 counties across all 50 U.S. states, varying slightly by model depending on missing-data patterns for the specific variables used.
- **Key outcome variables**: Life Expectancy raw value, Poor Physical Health Days raw value, Poor Mental Health Days raw value.
- **Key predictor categories**: health behaviors (smoking, physical/mental distress), socioeconomic factors (income, unemployment), healthcare access (primary care and mental health provider availability, broadband access as a telehealth proxy), and demographic/environmental factors.

## Contributors

- Lexi O'Donnell
- Peyton Forrest
- Hasham Khan
- Wesam Hyasat
- Likhitha Srinivas
