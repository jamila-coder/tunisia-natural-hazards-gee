# Natural Hazards in Tunisia from Space

**Machine learning on Google Earth Engine for forest-fire risk and landslide detection in northern Tunisia**

Author: **Jamila Abidi**, Geomatics Engineering student, Manouba School of Engineering (MSE), Université de la Manouba

Two reproducible Google Earth Engine (GEE) and Python workflows that run in Google Colab and use only free, open satellite data.

| Project | Hazard | Area | Method | Status |
|---|---|---|---|---|
| [**Forest fire risk**](fire-risk-jendouba/) | Forest fires | Jendouba governorate (3,094 km²) | VIIRS fires, monthly predictors at 250 m, RF / XGBoost / ANN | ✅ Complete, validated on unseen 2024–2026 seasons |
| [**Landslide detection**](landslide-sidi-bou-said/) | Rain-triggered landslides | Sidi Bou Saïd hill, Tunis (7 km²) | Sentinel-1 + Sentinel-2 + DEM, 32 bands at 10 m, CART / RF / GTB / SVM | 🚧 Pipeline complete, **labels provisional** |

<p align="center">
  <img src="fire-risk-jendouba/figures/03_risk_ensemble_aug2025.png" width="48%" alt="Fire susceptibility, Jendouba, August 2025">
  <img src="landslide-sidi-bou-said/figures/07_detection_maps.png" width="48%" alt="Landslide detection maps, Sidi Bou Saïd">
</p>

## Highlights

- **Fire risk:** ROC-AUC of 0.71–0.80 on the unseen 2024–2025 fire seasons and 0.72–0.79 on 2026. Each fire uses predictors from the month *before* it, so burn scars cannot leak into the inputs. The workflow adds spatial block cross-validation, SHAP explanations, a model-disagreement map, a monthly risk calendar and a ranking of delegations.
- **Landslides:** the event is dated automatically from GPM-IMERG rainfall (254 mm in 3 days ending 21 January 2026). Sentinel-1 and Sentinel-2 change features feed four GEE classifiers, which produce probability and uncertainty maps and a 2017–2026 radar/NDVI monitoring series. An unsupervised generator proposes candidate slides for manual verification.

## Repository layout

```
├── fire-risk-jendouba/
│   ├── notebook/   Colab notebook (GEE + scikit-learn + XGBoost)
│   ├── figures/    maps and charts
│   ├── results/    metrics and tables (CSV)
│   └── report/     scientific report (PDF)
└── landslide-sidi-bou-said/
    ├── notebook/   Colab notebook (GEE classifiers)
    ├── figures/
    ├── results/
    └── report/
```

## Run it

1. Open a notebook in Google Colab (an *Open in Colab* badge is in each project README).
2. Set `PROJECT` to your own Earth Engine Cloud project (a free noncommercial project works).
3. For the fire project, add a free [FIRMS MAP_KEY](https://firms.modaps.eosdis.nasa.gov/api/map_key/) to `FIRMS_MAP_KEY`. Without it, the notebook falls back to the MODIS fire archive in GEE.
4. Run all cells. Every intermediate table is cached in `/content/...`.

## References

- Choi, J., Yun, Y., Chae, H. (2025). Forest fire risk prediction in South Korea using Google Earth Engine: comparison of machine learning models. *Land*, 14(6), 1155. https://doi.org/10.3390/land14061155
- Peters, S., Liu, J., Keppel, G., Wendleder, A., Xu, P. (2024). Detecting coseismic landslides in GEE using machine learning algorithms on combined optical and radar imagery. *Remote Sensing*, 16(10), 1722. https://doi.org/10.3390/rs16101722

## License

Code under the [MIT License](LICENSE). Satellite data belong to their providers (NASA, ESA/Copernicus, ECMWF, UCSB-CHC, WorldPop, ESA WorldCover) and are used under their open licences.
