# Forest Fire Risk Prediction in Jendouba (North-West Tunisia)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jamila-coder/tunisia-natural-hazards-gee/blob/main/fire-risk-jendouba/notebook/Fire_Risk_Jendouba_ML_GEE.ipynb)

Monthly forest-fire susceptibility for the governorate of Jendouba, built from free satellite data in Google Earth Engine. The workflow compares **Random Forest, XGBoost and an artificial neural network (MLP)**, adapting and extending [Choi et al. (2025)](https://doi.org/10.3390/land14061155).

📄 **Full report:** [report/Fire_Risk_Jendouba_Report.pdf](report/Fire_Risk_Jendouba_Report.pdf)

<p align="center"><img src="figures/03_risk_ensemble_aug2025.png" width="60%" alt="Ensemble fire susceptibility, August 2025"></p>

## Questions

| | Question | Answer (short) |
|---|---|---|
| Q1 | Which model separates fire from non-fire best? | RF and XGBoost (test AUC ≈ 0.77–0.80); differences are within the uncertainty of the small test set |
| Q2 | Which predictors matter, and do they differ from South Korea? | Soil moisture, air temperature and humidity (fire weather), then population; in South Korea it was elevation, population and NDVI |
| Q3 | Where are the high-risk zones? | Southern Kroumirie (Aïn Draham–Fernana) and the Ghardimaou forests |
| Q4 | Does a monthly model beat a 4-year average? | Not in discrimination, but only the monthly model follows the fire season (r = 0.63 with monthly fire counts) |

## Data

| Group | Variables | Source (GEE) | Resolution |
|---|---|---|---|
| Fires | 120 forest fire events, 2020–2026 | NASA FIRMS VIIRS 375 m (S-NPP + NOAA-20) | points |
| Climate | temperature, humidity, wind, soil moisture | ERA5-Land daily aggregates | ~9 km |
| Rain | monthly rain, dry days | CHIRPS v3 daily | ~5 km |
| Vegetation, surface | NDVI, land-surface temperature | MODIS MOD13Q1, MOD11A1 | 250 m, 1 km |
| Terrain | elevation, slope, northness, eastness | SRTM | 30 m |
| Human | population density | WorldPop 2020 | 100 m |
| Land cover | tree and shrub fraction, forest mask | ESA WorldCover 2021 | 10 m |

All layers are put on a **250 m grid (UTM 32N)**. Each fire uses predictors from the **month before** it.

## Method

1. **Fires:** VIIRS detections with nominal or high confidence, May–October. Detections ≤1 km and ≤2 days apart are grouped into one event, and only events in cells that are ≥50 % forest are kept.
2. **Non-fire points:** random forest cells with a random fire-season month, at least 1 km from any fire, at a 1:2 ratio.
3. **Screening:** one predictor of each pair with |r| > 0.8 is dropped, which removes VPD, rain and LST.
4. **Models:** RF, XGBoost and MLP. They are first run with the paper's settings, then tuned with **leave-one-year-out** cross-validation on 2020–2023.
5. **Evaluation:** test on the unseen **2024–2025** seasons, with an external check on **2026**.
6. **Interpretation and outputs:** permutation importance, SHAP, risk maps, model disagreement, a monthly risk calendar and a delegation ranking.

## Results

| Model | Setting | F1 | Precision | Recall | ROC-AUC | PR-AUC |
|---|---|---|---|---|---|---|
| RF | baseline | 0.552 | 0.615 | 0.500 | **0.804** | **0.666** |
| XGBoost | baseline | **0.600** | 0.643 | 0.563 | 0.770 | 0.576 |
| ANN | baseline | 0.593 | 0.727 | 0.500 | 0.754 | 0.615 |
| RF | tuned | 0.467 | 0.500 | 0.438 | 0.771 | 0.555 |
| XGBoost | tuned | 0.571 | 0.667 | 0.500 | 0.773 | 0.617 |
| ANN | tuned | 0.581 | 0.600 | 0.563 | 0.709 | 0.556 |
| *Choi et al. 2025 (South Korea), XGBoost* | | *0.511* | | | *0.760* | |

The **2026 external season** gives AUC 0.793 (RF), 0.756 (ANN) and 0.723 (XGBoost).

<p align="center">
  <img src="figures/06_roc_pr.png" width="80%" alt="ROC and precision-recall curves">
</p>
<p align="center">
  <img src="figures/08_shap_summary.png" width="45%" alt="SHAP summary">
  <img src="figures/10_risk_calendar.png" width="53%" alt="Fire-season risk calendar">
</p>
<p align="center"><img src="figures/11_delegation_ranking.png" width="85%" alt="Delegation ranking"></p>

### Going beyond the paper
- **Spatial block CV:** holding out whole delegations lowers AUC by 0.02–0.07 compared with random CV, which shows that random splits are optimistic.
- **Buffer and class-ratio tests:** larger buffers around fires inflate the scores (AUC 0.93 at 3 km), so the 1 km buffer was kept as a realistic baseline.
- **Threshold and calibration:** the F1-optimal thresholds are 0.25–0.32. The outputs are susceptibility indices, not probabilities.

## Limitations

- **Few fires:** 109 events in 2020–2025 (16 in the test seasons), so differences between models are within ±0.15 AUC.
- **No distance to roads:** the OpenStreetMap Overpass servers failed during the run.
- **No burned-area validation:** MODIS MCD64A1 shows no burned forest pixel in 2024–2025, because recent fires were small.
- **Next step:** run with `STUDY = 'north5'` (Jendouba, Béja, Le Kef, Siliana, Bizerte) to get more than 300 events.

## Files

| Folder | Content |
|---|---|
| `notebook/` | `Fire_Risk_Jendouba_ML_GEE.ipynb`: the complete workflow |
| `results/` | test metrics, static vs monthly comparison, permutation importance, delegation ranking, fire events |
| `figures/` | all maps and charts used above and in the report |
| `report/` | 19-page scientific report (PDF) |
