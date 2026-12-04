# Rain-Triggered Landslide Detection on the Sidi Bou Saïd Hill (Tunis)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jamila-coder/tunisia-natural-hazards-gee/blob/main/landslide-sidi-bou-said/notebook/Landslide_SidiBouSaid_ML_GEE.ipynb)

> ⚠️ **Work in progress: the labels are provisional.** No verified inventory exists yet for this event. The models were trained on polygons produced automatically by a change-detection score, which is built from three of the input features. The accuracies below therefore show that the **pipeline works**. They do **not** measure real detection skill. See [Limitations](#limitations) and the report.

The heavy rains of **January 2026** reactivated ground movements on the Sidi Bou Saïd hill, a coastal cliff village of high heritage value. This project adapts **ML-LaDeCORsat** ([Peters et al., 2024](https://doi.org/10.3390/rs16101722)), originally designed for earthquake-triggered landslides, to this rain-triggered, urban case.

📄 **Full report:** [report/Landslide_Sidi_Bou_Said_Report.pdf](report/Landslide_Sidi_Bou_Said_Report.pdf)

<p align="center"><img src="figures/01_rainfall_event_dating.png" width="90%" alt="IMERG rainfall and image dates"></p>

## Method

| Step | Details |
|---|---|
| Event dating | GPM-IMERG V07 daily rain finds the 3-day peak automatically: **254 mm, ending 21 Jan 2026**. January 2026 (389 mm) is the wettest month since 2017. |
| Composites | Sentinel-2 SR with Cloud Score+ masking, median for pre (Oct 2025–Jan 2026) and post (Feb–Mar 2026) |
| Radar | Sentinel-1 VV and VH log ratio (dB), ascending and descending averaged, 20 m speckle filter |
| Feature stack | **32 bands at 10 m**: S2 post (10), S2 change (10), NDVI/BSI/NDWI post and change (6), S1 (2), terrain from the Copernicus DEM (4) |
| Mask | slope > 10° plus a 100 m buffer, so run-out zones stay in; water removed |
| Labels | verified GeoJSON inventory if available, otherwise **provisional** labels from a z-scored change score (top 3 %, ≥ 10 pixels) |
| Sampling | slide : outside : 100 m ring = 3 : 2 : 1, split 80/20 **by polygon** |
| Classifiers | CART, RF, GTB and SVM in GEE with the paper's settings, each **with and without radar** |
| Outputs | Gaussian-smoothed detection map, RF and GTB probability maps, uncertainty map, all-pixel error map, 2017–2026 monitoring series |

<p align="center"><img src="figures/02_pre_post_change.png" width="90%" alt="Pre/post composites, ΔNDVI, slope, S1 log ratio"></p>

## Results (with provisional labels)

| Classifier | Bands | OA | BA | Kappa | F1 | AUC |
|---|---|---|---|---|---|---|
| RF | S1 + S2 + terrain | **0.976** | **0.901** | **0.851** | **0.864** | 0.994 |
| CART | S1 + S2 + terrain | 0.956 | 0.812 | 0.711 | 0.734 | 0.961 |
| SVM | S1 + S2 + terrain | 0.912 | 0.561 | 0.193 | 0.216 | – |
| GTB | S1 + S2 + terrain | 0.906 | 0.508 | 0.028 | 0.031 | 0.995 |

- **Radar** improves RF (BA +0.088) and is the most important input. SVM gets worse with radar because the paper's SVM setting does not scale its inputs.
- **GTB** ranks points almost perfectly (AUC 0.995) but predicts almost no slides at the 0.5 threshold. With the paper's very small shrinkage (0.00095) and only ~14 % slide points, its scores never cross 0.5.
- **Diagnostics:** the three validation polygons on the cliff are missed in the all-pixel evaluation (recall 0). When the pre-event image is replaced by one from the same season a year earlier, BA collapses from 0.90 to 0.58. Both point to labels that are circular and dominated by changes on agricultural fields.

<p align="center">
  <img src="figures/07_detection_maps.png" width="90%" alt="Inventory, detection, error, probability and uncertainty maps">
</p>
<p align="center">
  <img src="figures/08_monitoring_2017_2026.png" width="70%" alt="Monthly rain, Sentinel-1 and NDVI monitoring 2017–2026">
</p>

## Limitations

1. **Provisional labels.** The labels are circular (built from input features) and partly cover farmland rather than slides.
2. **Scale.** At 10 m pixels, slides under ~0.1 ha and cracks under buildings are invisible. Slow movements on the hill need InSAR.
3. **Seasonality.** The post-event window falls in the winter green-up, which hides vegetation loss.
4. **Monitoring reference.** The reference zone in the monitoring chart includes the sea. It should be limited to stable land.

## Next steps

- Verify and correct `results/candidates_sidi_bou_said.geojson` in QGIS, digitise the slides it missed, and upload the result as the inventory.
- Use a same-season pre-event image (Feb–Mar 2025).
- Add InSAR deformation from the European Ground Motion Service or SBAS processing.
- Build a verified inventory for the spring 2026 slides in Jendouba (Kroumirie) and run the transfer test (`RUN_TRANSFER = True`).

## Files

| Folder | Content |
|---|---|
| `notebook/` | `Landslide_SidiBouSaid_ML_GEE.ipynb`: the complete workflow, which runs without an inventory |
| `results/` | classifier metrics, band importance, monthly series 2017–2026, candidate polygons (GeoJSON) |
| `figures/` | maps and charts |
| `report/` | 18-page scientific report (PDF) |
