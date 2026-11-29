# AI-Based Karnataka Taluk-Wise Child Population Change and Rural–Urban Gap Analysis  
 
This project analyzes how the **child population share** changed across Karnataka taluks between 2001 and 2011. It compares rural and urban trends and evaluates how accurately each taluk’s 2011 total share can be estimated from its 2001 census indicators.

The project includes a baseline regression workflow and two tuning workflows that use **Artificial Immune System (AIS) clonal selection** and **Particle Swarm Optimization (PSO)** to select the regularization parameter for Ridge regression.

## Accuracy Visualization

![Percentage of held-out taluk predictions within each error threshold](accuracy_graph.png)

The graph shows the percentage of held-out predictions within **0.5, 1.0, and 2.0 percentage points** of the observed 2011 share. Higher values indicate that more predictions fall within the specified error threshold. For example, a prediction of 10.8% for an observed share of 11.2% has an absolute error of 0.4 percentage points.

The baseline workflow generates `accuracy_graph.png`. Keep it beside `README.md` so the image renders when the README is viewed on GitHub.

## Dataset

**Input file:** `2_2.4_b_0.csv`

The supplied dataset contains **227 taluk records** with total, rural, and urban child population shares for 2001 and 2011.

| Field | Description |
|---|---|
| `kgistalukname` | Taluk name |
| `Proportion of Childpopulation 2001_Total` | Overall child population share in 2001 |
| `Proportion of Childpopulation 2001_Rural` | Rural child population share in 2001 |
| `Proportion of Childpopulation 2001_Urban` | Urban child population share in 2001 |
| `Proportion of Childpopulation 2011_Total` | Overall child population share in 2011 |
| `Proportion of Childpopulation 2011_Rural` | Rural child population share in 2011 |
| `Proportion of Childpopulation 2011_Urban` | Urban child population share in 2011 |

## Objectives

- Measure the change in total, rural, and urban child population shares between the two census years.
- Calculate the rural–urban gap for each year and examine how it changed across taluks.
- Estimate 2011 total child population shares from 2001 census indicators.
- Compare untuned Ridge regression, Random Forest, and a mean baseline with AIS- and PSO-tuned Ridge.
- Export charts, evaluation metrics, per-taluk predictions, and reusable model files.

## Methodology

### 1. Data Preparation

The workflows validate required columns, taluk names, and percentage ranges. Rural and urban zeros are treated as missing pending verification against the dataset documentation. Descriptive outputs preserve missing values. Regression pipelines fill missing inputs using medians learned from the corresponding training split.

| Derived measure | Calculation |
|---|---|
| Change in child population share | 2011 share − 2001 share |
| Rural–urban gap | Rural share − urban share |
| Change in the rural–urban gap | 2011 gap − 2001 gap |

All three measures are expressed in **percentage points**. A positive rural–urban gap means the rural share is higher.

### 2. Regression Models

The prediction inputs are `total_2001`, `rural_2001`, and `urban_2001`. The target is `total_2011`.

| Model | Method |
|---|---|
| Mean baseline | Predicts the mean 2011 share observed in the training fold |
| Ridge regression | Fits a standardized linear model with `alpha=1.0` |
| Random Forest | Averages predictions across an ensemble of regression trees |
| AIS-tuned Ridge | Uses clonal selection to search for Ridge `alpha` |
| PSO-tuned Ridge | Uses particle positions, velocities, and best-known solutions to search for Ridge `alpha` |

Both optimizers search over `log10(alpha)` and minimize the mean validation **MAE**. AIS selects high-performing candidates, clones and mutates them, and introduces new candidates. PSO updates candidate positions using each particle’s personal best and the swarm’s best-known position.

### 3. Evaluation

The baseline comparison uses five-fold cross-validation. The AIS and PSO workflows use **nested cross-validation** with five outer folds and four inner folds. The inner folds select Ridge `alpha`. Each outer fold evaluates the selected model on held-out taluks. The AIS and PSO workflows then tune and fit separate reusable pipelines on all eligible records.

| Metric | Interpretation |
|---|---|
| MAE | Average absolute prediction error in percentage points |
| RMSE | Prediction error in percentage points, with greater weight on large errors |
| R² | Model fit relative to predicting a constant equal to the observed mean |
| Within-threshold accuracy | Percentage of taluks with absolute prediction error at or below the specified threshold |

Use `results.csv`, `ais_results.csv`, and `pso_results.csv` for the computed metrics. Use the corresponding prediction CSVs to inspect individual taluks and their errors.

## Setup and Execution

### Requirements

- Python 3 and Jupyter Notebook or JupyterLab
- The input CSV in the project directory
- The baseline, AIS, and PSO code cells

Install dependencies from a notebook cell:

```python
%pip install pandas numpy "scikit-learn>=1.2" matplotlib seaborn h5py joblib pyyaml
```

### Run the Workflows

1. Place `2_2.4_b_0.csv` in the project folder.
2. Set `PROJECT_DIR` in each cell to that folder. For the supplied Windows setup, use:

   ```python
   from pathlib import Path

   PROJECT_DIR = Path(
       r"C:\Users\sagni\Downloads\Karnataka Taluk-Wise Child Population Change and Rural–Urban Gap Analysis"
   )
   ```

3. Run the baseline visualization and regression cell to generate the unprefixed CSV and PNG files, including `accuracy_graph.png`.
4. Run the AIS cell to generate the `ais_` outputs.
5. Run the PSO cell to generate the `pso_` outputs.
6. Run the separate K-means export cell if you also want the unprefixed `child_population` files. That workflow groups taluks by census shares and decade changes.

## Output Files

### Charts and Evaluation Tables

| Baseline file | AIS file | PSO file | Contents |
|---|---|---|---|
| `accuracy_graph.png` | `ais_accuracy_graph.png` | `pso_accuracy_graph.png` | Share of held-out predictions within each error threshold |
| `heatmap.png` | `ais_heatmap.png` | `pso_heatmap.png` | Correlations between observed census shares and rural–urban gaps |
| `comparison_graph.png` | `ais_comparison_graph.png` | `pso_comparison_graph.png` | MAE and RMSE by model |
| `result_graph.png` | `ais_result_graph.png` | `pso_result_graph.png` | Taluks with the largest observed changes in overall share |
| `prediction_graph.png` | `ais_prediction_graph.png` | `pso_prediction_graph.png` | Observed versus held-out predicted 2011 shares |
| `results.csv` | `ais_results.csv` | `pso_results.csv` | Model-level evaluation metrics |
| `predictions.csv` | `ais_predictions.csv` | `pso_predictions.csv` | Per-taluk observed values, held-out predictions, and errors |

### Model and Data Exports

| Format | K-means analysis | AIS regression | PSO regression |
|---|---|---|---|
| HDF5 | `child_population.h5` | `ais_child_population.h5` | `pso_child_population.h5` |
| Pickle | `child_population.pkl` | `ais_child_population.pkl` | `pso_child_population.pkl` |
| YAML | `child_population.yaml` | `ais_child_population.yaml` | `pso_child_population.yaml` |
| JSON | `child_population.json` | `ais_child_population.json` | `pso_child_population.json` |

The unprefixed `.pkl` stores the fitted K-means pipeline. The `ais_` and `pso_` `.pkl` files store fitted Ridge regression pipelines with their input feature order. Their HDF5 exports contain structured results and model parameters, their YAML files record configuration, and their JSON files include predictions and optimization histories.

## Reuse a Trained Regression Model

Run this from the project directory after generating the PSO outputs. To use the AIS model, change the filename to `ais_child_population.pkl`.

```python
import joblib
import pandas as pd

artifact = joblib.load("pso_child_population.pkl")

taluk = pd.DataFrame([{
    "total_2001": 11.39,
    "rural_2001": 11.31,
    "urban_2001": 11.56,
}])

estimate = artifact["pipeline"].predict(taluk[artifact["feature_order"]])[0]
print(f"Estimated 2011 total child population share: {estimate:.2f}%")
```

## Interpretation and Limitations

- The dataset contains two census snapshots. Model scores describe **historical estimation across held-out taluks**. Evaluating forecasts for later census years requires later observations.
- A change in child population **share** can occur even when the number of children rises. Comparing headcounts requires the underlying population totals.
- Rural–urban gaps depend on both component shares being available. Verify the meaning of zero entries before drawing conclusions about individual taluks.
- The AIS and PSO workflows tune the same Ridge parameter. Compare their held-out MAE and RMSE against untuned Ridge to assess whether tuning improved performance on this dataset.
