# Conceptual, Machine Learning, and Hybrid Models for High-Flow Streamflow Prediction

## Project Summary

This project compares conceptual, machine learning, and hybrid approaches for predicting daily streamflow and high-flow events in a CAMELS basin. I first built a physically interpretable storage-runoff model based on precipitation input, evapotranspiration loss, storage dynamics, and runoff partitioning. I then compared this conceptual model against meteorological machine learning baselines using linear regression and random forest. Finally, I tested a hybrid residual-correction model that uses the conceptual model as a physical backbone and machine learning to learn remaining model error.

The goal is not to prove that one modeling framework is universally superior, but to evaluate the tradeoff between predictive skill, high-flow event performance, and physical interpretability.

## Research Question

Can a low-dimensional, physically interpretable storage-runoff model reproduce daily streamflow and high-flow events? How does its performance compare with meteorological machine learning baselines and a hybrid residual-correction model?

## Data

This project uses daily basin-scale meteorological and streamflow data from CAMELS-US for one basin. The processed dataset covers 1980–2014 and includes daily precipitation, temperature, solar radiation, vapor pressure, snow water equivalent, and observed streamflow converted to runoff depth in mm/day.

Key variables include:

- `prcp_mm_day`: daily precipitation
- `tmean_c`: mean daily temperature
- `q_mm_day`: observed streamflow converted to runoff depth
- `prcp_3d`, `prcp_7d`, `prcp_30d`: antecedent precipitation features
- `swe_mm`: snow water equivalent
- `day_of_year`, `month`: seasonal timing variables

## Modeling Workflow

The project uses a model hierarchy:

1. **Naive baselines**
   - Mean-flow baseline
   - Persistence baseline: `Q(t) = Q(t-1)`

2. **Conceptual physical models**
   - Model 1: linear quickflow and storage drainage
   - Model 2: wetness-dependent quickflow

3. **Meteorological machine learning baselines**
   - Linear regression
   - Random forest

4. **Hybrid residual-correction model**
   - Uses Conceptual Model 2 as a physical backbone
   - Trains a random forest to predict the residual error:
     `residual(t) = Q_obs(t) - Q_physics(t)`
   - Final prediction:
     `Q_hybrid(t) = Q_physics(t) + ML_residual(t)`

## Conceptual Model

The conceptual model is based on a daily water-balance equation. Basin storage increases when precipitation enters the system and decreases when water leaves through evapotranspiration and runoff:

```text
S(t+1) = max(0, S(t) + P(t) - ET(t) - Q(t))
```

where:

- `S(t)` is basin storage
- `P(t)` is precipitation
- `ET(t)` is evapotranspiration loss
- `Q(t)` is modeled runoff or streamflow

To represent evapotranspiration, I used a simple temperature-based PET proxy:

```text
PET_proxy(t) = max(0, aT(t))
ET(t) = PET_proxy(t) * S(t)/(S(t) + h)
```

Model 1 separates runoff into direct quickflow and slow drainage from storage:

```text
Q_fast(t) = cP(t)
Q_slow(t) = kS(t)
Q(t) = Q_fast(t) + Q_slow(t)
```

Model 2 adds wetness-dependent quickflow, allowing the same rainfall amount to produce more runoff when basin storage is already high:

```text
wetness_factor(t) = S(t)/(S(t) + m)
Q_fast(t) = cP(t) * wetness_factor(t)
Q_slow(t) = kS(t)
Q(t) = Q_fast(t) + Q_slow(t)
```

Here, `a` controls temperature-to-ET scaling, `h` controls storage limitation on ET, `c` controls quickflow response, `k` controls storage drainage, and `m` controls how quickly quickflow sensitivity increases with storage.

## Hybrid Residual-Correction Model

The hybrid residual-correction model uses Conceptual Model 2 as the physical backbone and trains a random forest to predict the remaining model error:

```text
residual(t) = Q_obs(t) - Q_physics(t)
Q_hybrid(t) = Q_physics(t) + ML_residual(t)
```

In code, this was implemented by adding the predicted residual back onto `phys_Q_model` and clipping negative predictions to zero.

## Evaluation

Models were evaluated on the held-out test period from 2001–2014 using daily runoff prediction metrics, high-flow detection metrics, and event-level peak metrics.

Daily runoff performance was measured using:

- RMSE
- MAE
- Nash-Sutcliffe Efficiency, NSE
- Mean predicted runoff
- Maximum predicted runoff

High-flow days were defined as days when observed runoff exceeded the 95th percentile of daily runoff.

High-flow detection was evaluated using:

- Hits
- Misses
- False alarms
- Recall
- Precision
- False alarm ratio

Event-level performance was evaluated by comparing observed and predicted peak runoff within independent high-flow events.

These metrics were used to compare predictive skill, high-flow detection ability, peak-magnitude performance, and the tradeoff between accuracy and physical interpretability.

## Key Results

The persistence baseline had the lowest overall error, but it uses previous-day observed runoff, so it is not a process-based or meteorological-only model. Among models driven only by meteorological inputs, the random forest performed best.

The conceptual models retained explicit storage, evapotranspiration, runoff partitioning, and water-balance structure, but they were weaker at detecting high-flow days. The hybrid residual-correction model was used to test whether machine learning could improve model error while keeping Conceptual Model 2 as the physical backbone.

## Interpretation

The results show a tradeoff between predictive performance and physical interpretability. The conceptual storage models provide a transparent water-balance framework, but they substantially underpredict high-flow magnitudes and miss many high-flow days. Meteorological ML baselines improve predictive skill, especially the random forest, but they do not explicitly conserve water or represent physical state variables such as storage, evapotranspiration, quickflow, or slow drainage.

The hybrid residual-correction model tests whether a physical model can provide the backbone while ML learns systematic remaining error. This does not prove that PIML is necessary, but it motivates hybrid modeling as a reasonable next experiment.

## Repository Structure

```text
physics-informed-hydro-ode/
│
├── README.md
├── .gitignore
│
├── data/
│   └── processed/
│       ├── camels_01022500_clean_daily.csv
│       └── camels_01022500_hydroclimate_diagnostics.csv
│
├── notebooks/
│   ├── 00_environment_test.ipynb
│   ├── 01_load_camels_data.ipynb
│   ├── 02_high_flow_hydroclimate_diagnostics.ipynb
│   ├── 03_conceptual_storage_model.ipynb
│   ├── 04_ml_baseline_model.ipynb
│   ├── 05_model_comparison.ipynb
│   └── 06_hybrid_residual_model.ipynb
│
└── results/
    ├── camels_01022500_high_flow_event_summary.csv
    ├── camels_01022500_pre_peak_lag_summary.csv
    ├── notebook04_ml_daily_highflow_metrics.csv
    ├── notebook04_ml_event_peak_summary.csv
    ├── notebook04_random_forest_feature_importance.csv
    ├── notebook05_combined_model_comparison.csv
    ├── notebook05_model_interpretability_table.csv
    ├── notebook06_comparison_with_hybrid.csv
    ├── notebook06_hybrid_daily_highflow_metrics.csv
    ├── notebook06_hybrid_event_peak_summary.csv
    └── notebook06_hybrid_residual_feature_importance.csv
```

## How to Run

This project was developed in Python using Jupyter notebooks.

### 1. Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/physics-informed-hydro-ode.git
cd physics-informed-hydro-ode
```

Replace `YOUR-USERNAME` with your GitHub username.

### 2. Create or activate a Python environment

If using `conda`, create an environment with the needed packages:

```bash
conda create -n hydro-piml python=3.11 numpy pandas scipy matplotlib scikit-learn jupyterlab ipykernel
conda activate hydro-piml
```

If you already have the environment created, activate it:

```bash
conda activate hydro-piml
```

### 3. Open Jupyter Lab

```bash
jupyter lab
```

Then open the notebooks from the `notebooks/` folder.

### 4. Run the notebooks in order

Run the notebooks in this sequence:

```text
00_environment_test.ipynb
01_load_camels_data.ipynb
02_high_flow_hydroclimate_diagnostics.ipynb
03_conceptual_storage_model.ipynb
04_ml_baseline_model.ipynb
05_model_comparison.ipynb
06_hybrid_residual_model.ipynb
```

Each notebook builds on the previous one. The processed data files are stored in `data/processed/`, and model outputs are saved in `results/`.

### 5. Reproduce the final comparison

The main comparison outputs are:

```text
results/notebook05_combined_model_comparison.csv
results/notebook06_comparison_with_hybrid.csv
```

These files summarize the performance of the naive baselines, conceptual physical models, meteorological machine learning baselines, and hybrid residual-correction model.

## Limitations

- The project uses one CAMELS basin, so results do not establish regional generalization.
- The conceptual models are intentionally low-dimensional and do not include full snowmelt, groundwater, routing, or land-cover processes.
- The ML models are trained and tested on historical data only.
- The random forest improves prediction but is not water-balance constrained.
- The hybrid residual model should be interpreted as an exploratory physics-guided correction model, not a fully validated PIML framework.
- The project does not perform climate-change attribution or future projection.

## Future Work

Possible extensions include:

- Testing the workflow across multiple CAMELS basins
- Adding snowmelt and groundwater process terms
- Evaluating transferability across climate regions
- Testing high-flow-specific loss functions
- Comparing against sequence models such as LSTMs
- Adding uncertainty estimates or prediction intervals
- Using climate-model forcing for conditional sensitivity experiments

## Skills Demonstrated

This project demonstrates:

- Hydrologic data preprocessing
- Unit conversion from streamflow to runoff depth
- High-flow event diagnostics
- Conceptual water-balance modeling
- Parameter calibration
- Machine learning baselines
- Model comparison and evaluation
- Event-level peak analysis
- Physical interpretability assessment
- Reproducible notebook-based workflow
