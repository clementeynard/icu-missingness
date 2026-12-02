# Clinical measurement patterns and ICU mortality prediction

Team: Olga Piskunova, Clément Eynard

## Research question

Do machine learning models predict ICU mortality primarily from patients'
physiological characteristics, or do they also exploit patterns of missing
clinical measurements (a proxy for clinical decisions and hospital practices)?

Hypothesis: missingness indicators add substantial predictive information under
random validation, but their contribution decreases when models are evaluated on
hospitals never seen during training.

## Data

WiDS Datathon 2020 ICU dataset (GOSSIS initiative), 91,713 labelled ICU
encounters (`training_v2.csv`), first 24 hours of ICU stay.

The data are **not included in this repository** (restricted-access PhysioNet
licence). To reproduce:

1. Create a PhysioNet account and sign the data use agreement at
   https://physionet.org/content/widsdatathon2020/1.0.0/
   (DOI: 10.13026/vc0e-th79).
2. Download `training_v2.csv` and `WiDS_Datathon_2020_Dictionary.csv`.
3. Place them in the local `data/` folder (git-ignored).

Expected layout:

```
data/
├── training_v2.csv
└── WiDS_Datathon_2020_Dictionary.csv
```

## Setup

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter lab
```

## Repository structure

```
icu-missingness/
├── README.md
├── requirements.txt
├── .gitignore
├── data/            # local only, never committed
├── src/             # reusable code (preprocessing, features, validation)
├── notebooks/       # exploration (one notebook per person where possible)
└── reports/         # proposal, literature review, preliminary results
```

## Planned experiments

- Three feature sets: (1) physiological/clinical measurements, (2) missingness
  indicators only, (3) both combined.
- Models: logistic regression, gradient-boosted trees (LightGBM).
- APACHE IVa probability: as provided, recalibrated, extended with missingness
  indicators.
- Validation: stratified random split vs. hospital-grouped split
  (`hospital_id` used for grouping only, never as a feature).
- Metrics: AUROC, AUPRC, Brier score, calibration curves.
- All imputation, recalibration and hyperparameter selection fitted on training
  folds only (no data leakage).

## Generative AI disclosure

Generative AI tools (Claude, Anthropic) were used for literature exploration,
brainstorming, and coding/debugging support. All outputs were reviewed by the
authors, who take responsibility for the content. (To complete: precise list of
uses per deliverable.)

## References

See `reports/` (proposal and literature review).
