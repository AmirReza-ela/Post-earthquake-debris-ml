# Post-Earthquake Debris Extent Prediction

Trained machine learning models that accompany the paper:

> Elahi, A. R., Cardoni, A., Cimellaro, G. P. *Predicting Post-Earthquake Debris Extent of Reinforced Concrete and Masonry Buildings Using Machine Learning.*

This repository contains the trained regression models and the preprocessing parameters needed to apply them to new cases. The compiled image dataset used to train the models cannot be redistributed because part of it was sourced from copyrighted post-earthquake reconnaissance reports.

## Scope

The models are trained on a curated dataset of 212 reinforced concrete and masonry buildings damaged or collapsed in past earthquakes. Application to other structural typologies (steel, timber, adobe, hybrid systems) is not validated and would require additional training data.

## Repository Contents

```
.
├── models/
│   ├── DT_medae.joblib              Decision Tree
│   ├── EN_mae.joblib                Elastic Net
│   ├── KNN_r2.joblib                K-Nearest Neighbours
│   ├── KRR_mae.joblib               Kernel Ridge Regression
│   ├── RF_r2.joblib                 Random Forest
│   ├── SVR_rscore.joblib            Support Vector Regression
│   └── XGB_medae.joblib             XGBoost
├── preprocessing/
│   └── transformation_parameters.joblib   Box-Cox parameters and StandardScalers
├── docs/
│   ├── feature_definitions.md       Feature names, units, expected ranges
│   └── hyperparameters.md           Optimised hyperparameters per model
├── requirements.txt
├── LICENSE
└── README.md
```

## Installation

```bash
git clone https://github.com/AmirReza-ela/Post-earthquake-debris-ml.git
cd Post-earthquake-debris-ml
pip install -r requirements.txt
```

The `requirements.txt` pins the Python package versions used to train the models. Using different versions may cause models to fail to load or produce different predictions.


## Usage

The trained models and preprocessing parameters are provided in the `models/` and `preprocessing/` directories. They can be loaded with `joblib.load()` and applied to new cases using the Box-Cox plus z-score pipeline described in the paper. A worked example script will be added in a subsequent release of this repository.

Users applying the models should:

1. Match the input feature order and units shown in the table below.
2. Apply the Box-Cox transform (with the saved shift) to the eight features listed in `transformation_parameters.joblib` under the `boxcox_params` key.
3. Apply the z-score transform stored in the `z_scaler` key to the full feature matrix.
4. Pass the transformed inputs to the model's `predict()` method.
5. Inverse-transform the prediction using the `y_scaler` and the EOD Box-Cox parameters.

## Input Features

The models expect 12 features, in the following order:

| # | Name | Units | Description |
|---|------|-------|-------------|
| 1 | Height | m | Building height |
| 2 | Age | years | Building age at the time of the earthquake |
| 3 | SS | – | Structural system: 0 = reinforced concrete, 1 = masonry |
| 4 | Regularity | – | 0 = regular, 1 = irregular |
| 5 | Delta | km | Epicentral distance |
| 6 | Magnitude | Mw | Moment magnitude |
| 7 | ED | km | Epicentre depth |
| 8 | FT_s-s | – | Strike-slip fault indicator: 1 if strike-slip, 0 otherwise |
| 9 | PGA | cm/s² | Peak ground acceleration |
| 10 | Tp | s | Predominant period |
| 11 | Ia | cm/s | Arias intensity |
| 12 | UD | s | Uniform duration |

See `docs/feature_definitions.md` for ranges and feature engineering notes.

## Output

The model predicts EOD (Extent of Debris), the horizontal distance in metres between the building footprint and the outer edge of the debris field.

## Citation

If you use these models, please cite the paper:

```bibtex
@article{elahi2026debris,
  title   = {Predicting Post-Earthquake Debris Extent of Reinforced Concrete and Masonry Buildings Using Machine Learning},
  author  = {Elahi, Amir Reza and Cardoni, Alessandro and Cimellaro, Gian Paolo},
  journal = {[journal]},
  year    = {[year]},
  doi     = {[doi]}
}
```

## Authors

- **Amir Reza Elahi**, Politecnico di Torino — amir.elahi@polito.it — [ORCID 0009-0003-5052-6676](https://orcid.org/0009-0003-5052-6676)
- **Alessandro Cardoni**, Politecnico di Torino — alessandro.cardoni@polito.it — [ORCID 0000-0002-9972-2702](https://orcid.org/0000-0002-9972-2702)
- **Gian Paolo Cimellaro**, Politecnico di Torino (corresponding author) — gianpaolo.cimellaro@polito.it — [ORCID 0000-0001-6474-3493](https://orcid.org/0000-0001-6474-3493)

## Licence

Released under the MIT Licence. See `LICENSE` for the full text. Citation of the paper is requested when the models are used in published work.

## Contact

For questions about the models or feature definitions, contact Gian Paolo Cimellaro at gianpaolo.cimellaro@polito.it.
