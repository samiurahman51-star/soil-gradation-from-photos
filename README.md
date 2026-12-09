# Predicting soil grain-size curves from smartphone photos

Can a smartphone photo of a soil tray replace a lab sieve analysis?
This project predicts a soil's full **grain-size distribution curve** (% passing at 11 sieves, 0.002–200 mm) from photos of the soil surface.
It uses frozen deep features, a physics-based **digital sieve**, and a k-nearest-neighbour model, and it is tested with a deliberately strict evaluation.

> Data: Kaggle competition *Predicting Soil Grain Size Distributions from Images* (BOKU, Institute of Geotechnical Engineering).
> The dataset is **not** included in this repository (see [Data and licence](#data-and-licence)).

---

## Key results

| | EMD ↓ | ≈ error per sieve | R² |
|---|---|---|---|
| **Final model: k-NN (k = 6) on ResNet50 + digital sieve** | **39.3** | **≈ 7.9 % points** | **0.67** |
| Ridge regression (ResNet50) | 45.2 | ≈ 9.0 % points | 0.63 |
| Copy the most similar soil (lookup) | 49.4 | ≈ 9.9 % points | 0.43 |
| Average-curve baseline | 96.5 | ≈ 19.3 % points | −0.26 |

*Strict test: every soil is predicted with itself **and all soils with a near-identical lab curve** hidden from training (see [Evaluation](#evaluation)).*

- About **2.5× more accurate** than the average-curve baseline. Better than the baseline on **22 of 24 soils**.
- **Median EMD 29.6**: a typical soil is off by about **6 % points per sieve**.
- **Robust to the camera**: trained on one phone and tested on the other, the error barely changes (EMD 41.5 → 41.4).
- Characteristic sizes are off by about **2.2× (D50)**, **2.8× (Cu)** and **1.6× (Cc)**, against 12×, 5× and 4× for the baseline.

![Final model on all 24 soils](figures/final_model_all_soils.png)
*All 24 soils under the strict test, sorted from best (top left) to worst (bottom right). Black: lab curve. Red: final model. Blue dashed: Ridge. Grey dotted: average curve.*

---

## Data

- **127 photos** of **24 soils**, taken with 3 phones (Motorola Edge: 69, Samsung A52: 55, Motorola Edge 60 Fusion: 3).
- For every soil, a lab gradation curve: % passing at 0.002, 0.0063, 0.02, 0.063, 0.2, 0.63, 2, 6.3, 20, 63 and 200 mm.
- Two annotation files made for this project:
  - **Soil boxes**: a hand-drawn box around the soil in every photo (makesense.ai), so tray walls and background are excluded.
  - **Phone scale (PPM)**: pixels per mm for each phone, measured on the tray.

## Method

**1. Real-world scale.** Every photo is cropped to its soil box and rescaled to the same scale: **1 pixel = 0.22 mm**. The measured tray length (≈ 298–329 mm) agrees for all phones, which confirms the calibration.

**2. Deep features (ResNet50, frozen, ImageNet weights).**
Each photo is cut into 224 × 224 px patches (≈ 49 × 49 mm, 3,871 in total), and a smaller **whole view** of the tray is made.
Per photo: patch average + patch spread + whole view = **6,144 numbers**.

**3. Digital sieve (no training).**
Morphological grey-scale opening/closing at 13 sizes from 0.63 to 63 mm.
This removes all bright or dark grains smaller than each size and measures how much of the image disappears, like shaking the photo through a sieve stack.
Result: **52 numbers per photo**. They correlate strongly with lab gravel content (|r| up to 0.94).

![Digital sieve: finest vs coarsest soil](figures/digital_sieve_fine_vs_coarse.png)
*Digital-sieve curves from the photos of the finest soil (blue, 90 % fines) and the coarsest soil (red, 77 % gravel). They separate clearly.*

**4. k-nearest neighbours (final model).**
For each soil, the 6 most similar soils (cosine similarity of the standardized ResNet50 + sieve features, each block weighted equally) are found among the allowed training soils.
Their lab curves are blended, weighted by similarity. Predictions are therefore always realistic curve shapes, and each prediction can be explained by the soils it was built from.

## Evaluation

**Metric.** The main score is a log-weighted **EMD**: the area between the predicted and lab curves on a log grain-size axis. EMD ÷ 5 is roughly the average error in % points per sieve. MAE, RMSE, R², fines/sand/gravel errors and D10–D60, Cu and Cc factors are also reported.

![Error per sieve](figures/error_per_sieve_ridge_vs_baseline.png)
*First model (Ridge, leave-one-soil-out): error per sieve against the average-curve baseline. The largest remaining errors are in the fine-sand range (0.063–0.63 mm).*

**Why a strict test?** In leave-one-soil-out testing, simply copying the most similar-looking soil scored as well as Ridge regression (40.3 vs 41.6). Some soils have **near-twins**: other soils with an almost identical lab curve that can be copied.

**Strict test.** For each soil, a hide list contains the soil **plus every soil within EMD ≤ 15** of its lab curve (≈ 3 % points per sieve). All of them are removed from training, including when choosing settings. Every result above uses this test.

**Cross-phone test.** The model is trained only on photos from one phone and tested on photos from the other.

## Results

| Model (strict test) | EMD | R² | New-phone EMD |
|---|---|---|---|
| **k-NN (k = 6), ResNet50 + sieve** | **39.3** | 0.67 | **41.4** (−0.2) |
| k-NN (k = 6), sieve only | 38.3 | 0.69 | 47.2 (+5.6) |
| Ridge, ResNet50 | 45.2 | 0.63 | 50.9 (+0.6) |
| Ridge, ResNet50 + sieve | 46.3 | 0.63 | 47.2 (+0.6) |
| Ridge, sieve only | 48.2 | 0.62 | 50.6 (+3.6) |
| Lookup (copy 1 soil) | 49.4 | 0.43 | – |
| Average curve | 96.5 | −0.26 | – |

- The two k-NN versions tie on the same phone. **ResNet50 + sieve** was chosen because it keeps its accuracy on an unseen phone, while the sieve alone loses 5.6 EMD.
- Numbers of neighbours from k = 4 to 6 give similar results (EMD 37.5–39.3). Fewer neighbours (k ≤ 2) are clearly worse (≈ 45).

### Experiments that did not improve the model

| Experiment | Strict EMD | Outcome |
|---|---|---|
| Texture types (KMeans on patch features, K = 8/16/32) + sieve | 47.3–48.0 | no gain; clusters also split strongly by phone |
| Grain counting (Otsu threshold + watershed) added | 48.1 | worse; touching grains are not separated reliably |
| ConvNeXt-Tiny instead of ResNet50 (+ sieve, k-NN) | 39.2 | same accuracy, slightly less accurate on a new phone (42.5) |
| 50/50 ensemble of ResNet50 and ConvNeXt-Tiny | 39.2 | no gain; both models make the same mistakes |
| Blurring all photos to the same sharpness | – | smaller phone gap, but no better on a new phone |

## Limitations

- **Invisible gravel.** Two soils (H037, H038) look fine-grained in the photos, but the lab measured 37–48 % gravel. No image model can predict what the camera does not see. These are the largest errors.
- **Very uniform soils** with a step-like curve (for example H616, F827) are smoothed out by blending neighbours.
- **Fines (< 0.063 mm) are smaller than one pixel.** They are predicted only indirectly, from colour and texture.
- **Small dataset**: 24 soils. Differences of about 2 EMD between models are within noise. The number of neighbours was chosen after a scan on the same test, so the final number is slightly optimistic.
- The deep features also carry the **phone's image style** (visible in the similarity map and the texture clusters). The cross-phone test shows the final model is robust to it, but only two phones were tested.

## Repository

```
├── Predicting_soil_grain-size_curves_from_smartphone_photos.ipynb   # full analysis, with explanations and observations
├── annotations/
│   ├── README.md              # what the two files contain
│   ├── Soil-databox.csv       # hand-drawn soil box per photo (own work)
│   └── ppm_updated.csv        # pixels per mm per phone (own work)
├── figures/                   # figures used in this README
├── requirements.txt
├── LICENSE
└── README.md
```

The notebook is organised in sections: data and scale → patches and deep features → first model (Ridge) → near-twin soils and the strict test → digital sieve → cross-phone test → texture types → model comparison and k-NN → final model and failure analysis → experiments → summary.
Each output is followed by a short written observation.

## How to run

1. Join the Kaggle competition *Predicting Soil Grain Size Distributions from Images* and accept its rules to get the data.
2. Open the notebook on Kaggle (GPU on, Internet on for the ResNet50 weights) and attach the competition data and the two files from `annotations/`.
3. Change the input paths in the first cells to your own Kaggle input paths.
4. Run all cells. A full run takes about 40–50 minutes on a Kaggle GPU (most of it in the texture, grain-counting and ConvNeXt experiments).

Main libraries: TensorFlow/Keras, OpenCV, scikit-learn, scikit-image, NumPy, pandas, Matplotlib, Plotly.

## Data and licence

- The **dataset belongs to the competition organisers** and is **not included** here. Under the competition rules it may be used for non-commercial purposes, including academic research and education. This project is a non-commercial, educational portfolio project.
- The few example photos and lab curves shown in the notebook and figures are for illustration only and remain the property of the organisers.
- The **code** in this repository is released under the MIT License (see `LICENSE`). The licence covers only the code, not the competition data.

## Citation

Data source:

> Lukas Leibold, Enrico Soranzo. *Predicting Soil Grain Size Distributions from Images.* https://www.kaggle.com/competitions/soil-grain-size-from-photos, 2026. Kaggle.

## Author

**Md Samiur Rahman Surid**: B.Sc. in Civil Engineering, Bangladesh University of Engineering and Technology (BUET), focusing on geotechnical engineering.
