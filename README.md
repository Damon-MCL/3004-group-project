# Six-hour-ahead AQHI prediction in Tuen Mun

CDS3004 Data Mining group project using hourly Air Quality Health Index (AQHI) records from Hong Kong's Environmental Protection Department (EPD).

The project asks whether recent AQHI readings can predict **moderate or higher risk, AQHI ≥4, exactly six hours later**. It compares five classifiers with a persistence baseline and retains the earlier AQHI ≥7 experiment for comparison.

For example, a forecast issued at 09:00 predicts the category at 15:00. The target is the reading at that time, rather than any threshold crossing during the next six hours.

The results are exploratory. The holdout period was inspected during development, including the change of the main target from ≥7 to ≥4. A later, untouched period is needed to confirm performance.

## Start here

| File | Purpose |
|---|---|
| [01_data.ipynb](01_data.ipynb) | Clean the monthly CSVs, check every hourly record against the source, and produce the modelling input. |
| [02_model_aqhi4.ipynb](02_model_aqhi4.ipynb) | Run the main ≥4 classification task and compare 3h, 6h, and 12h histories. |
| [02_model_aqhi7.ipynb](02_model_aqhi7.ipynb) | Run the preliminary ≥7 task, history comparison, and exploratory DBSCAN analysis. |
| [03_results.ipynb](03_results.ipynb) | Validate saved predictions and metrics, compare the two targets, and discuss errors and limitations. |
| [docs/data_preparation.md](docs/data_preparation.md) | Data preparation handoff, source conventions, and report material in Chinese. |

To read the findings without retraining, open `03_results.ipynb`. Its code checks the committed prediction files and does not fit models.

## Data and cleaning

The repository includes 15 monthly English CSVs covering April 2025 through June 2026. The cleaning notebook extracts the Tuen Mun station from each file.

- [Official EPD dataset](https://data.gov.hk/en-data/dataset/hk-epd-airteam-past-record-of-air-quality-health-index-en)
- [Monthly source URLs and checksums](data/processed/source_manifest.csv)
- [Field definitions and quality report](data/processed/tuen_mun_aqhi_quality.md)

| Check | Result |
|---|---:|
| Hourly records retained | 10,944 |
| Daily maximum summary rows excluded | 456 |
| Available AQHI readings | 10,926 |
| Missing readings retained as empty fields | 18 |
| Duplicate timestamps | 0 |
| Absent hours | 0 |
| Substitute readings | 1,083, or 9.90% of hourly rows |
| Full source comparisons | 10,944 |
| Documented spot checks | 93 |

The modelling input is [data/processed/tuen_mun_aqhi.csv](data/processed/tuen_mun_aqhi.csv), with three fields:

| Field | Meaning |
|---|---|
| `timestamp` | Hour endpoint in Hong Kong time, UTC+08:00. Source hour 24 becomes midnight on the following day. |
| `aqhi` | AQHI category code. `11` represents the official `10+` category. Blank and dash entries become missing values. |
| `is_substituted` | Whether EPD marked the reading with an asterisk as a substitute reading. |

The timestamp range is 1 April 2025 at 01:00 through 1 July 2026 at 00:00 HKT. `11` is an ordinal project code, not an exact continuous AQHI measurement. Models retain substitute readings and exclude samples with missing required inputs or targets. They do not interpolate missing readings. The substitution flag supports quality checks and subgroup evaluation; it is not a classifier input.

The data handoff documents still mark explicit confirmation of the `10+` and hour-24 conventions as pending. The modelling notebooks implement those conventions.

`tuen_mun_aqhi_hourly.csv` is an earlier intermediate handoff. Use `tuen_mun_aqhi.csv` to reproduce modelling.

## Prediction design

The positive class is `AQHI(t + 6 hours) ≥4` in the main study and `≥7` in the preliminary study. On the official scale, ≥4 means moderate or higher risk, while ≥7 means high or higher risk. These are different prediction tasks.

### Inputs and history windows

The models use AQHI history and time of day. They do not include weather or individual pollutant measurements.

| History | Inputs | Feature count |
|---|---|---:|
| 3h | Current AQHI, hourly lags 1–3, 3h change, and hour sine and cosine | 7 |
| 6h | The 3h set plus hourly lags 4–6 and 6h change | 11 |
| 12h | The 6h set plus hourly lags 7–12 and 12h change | 18 |

A change feature subtracts an earlier reading from the current reading. Sine and cosine represent the hour cyclically, keeping 23:00 close to 00:00. All history windows predict **six hours ahead**. The windows change how far back the model looks.

### Models and evaluation

The five classifiers are Decision Tree, Random Forest, Logistic Regression, K-Nearest Neighbours (KNN), and an RBF Support Vector Machine (SVM). The persistence baseline predicts that the future class equals the current class.

- Training inputs and their future targets must both precede 1 April 2026 at 00:00 HKT.
- Test inputs begin at that boundary. Their targets extend through 1 July 2026 at 00:00 HKT.
- Three expanding chronological validation folds use a six-row gap and explicit target-time checks.
- Logistic Regression, KNN, and SVM fit scaling within each training fold.
- Parameters and model-score thresholds are selected using pooled validation F1, with precision as a tie-breaker. Each target and history is tuned separately.
- The random seed is `3004`. Saved settings record parameters, thresholds, feature names, and runtime details.

The matched history comparison uses **8,714 training samples and 2,134 test samples**, requiring complete twelve-hour histories for every version. There are 581 positive test targets for ≥4 and 34 for ≥7.

The standalone 3h runs use 8,732 training samples and 2,153 test samples because they require fewer past readings. Use the matched comparison folders when comparing history windows or targets.

Data-quality tables group midnight by the source reporting date. Their 8,751 and 2,175 valid-reading counts describe available measurements, not final model samples. The calendar split is approximately 80:20, with exclusions changing the final counts.

## Recorded results

The table below reports the **main ≥4 task with six-hour history** on the matched 2,134 test samples. Values are rounded to three decimals.

| Method | Precision | Recall | F1 | True positives | Misses | False alerts |
|---|---:|---:|---:|---:|---:|---:|
| Decision Tree | 0.578 | 0.921 | 0.710 | 535 | 46 | 390 |
| Random Forest | 0.681 | 0.812 | 0.741 | 472 | 109 | 221 |
| Logistic Regression | 0.711 | 0.728 | 0.719 | 423 | 158 | 172 |
| KNN | 0.642 | 0.840 | 0.728 | 488 | 93 | 272 |
| SVM | 0.680 | 0.771 | 0.723 | 448 | 133 | 211 |
| Persistence baseline | 0.692 | 0.692 | 0.692 | 402 | 179 | 179 |

Random Forest has the highest observed test F1 among these configurations. Compared with persistence, it adds 70 detections and 42 false alerts. Decision Tree detects more positive targets but produces more false alerts. No history length improves every classifier.

The configuration selected by validation across the main history comparison is **12h Logistic Regression**. This differs from the highest observed test F1, **6h Random Forest**. The test ranking is an exploratory observation, not the validation selection rule.

For the preliminary ≥7 task with six-hour history, Logistic Regression has the highest observed test F1, **0.267**. It detects 10 of 34 positive targets and misses 24. Its persistence baseline F1 is **0.176**. Higher F1 for ≥4 describes a broader class with more positives; it does not demonstrate improved detection of ≥7 events.

Sources: [main matched metrics](outputs/aqhi4-lookback-comparison/test_metrics.csv), [preliminary matched metrics](outputs/model-evaluation/lookback_comparison/test_metrics.csv), and [main model settings](outputs/aqhi4-lookback-comparison/settings.json).

![Six-hour F1 comparison for the two target definitions](outputs/results-discussion/threshold_f1_6h.png)

## DBSCAN exploration

`02_model_aqhi7.ipynb` also groups similar AQHI conditions using DBSCAN. It uses current AQHI, three-hour change, and cyclic hour features, scaled on training data only. The reference setting is `eps=0.75` and `min_samples=30`, alongside a training-only sensitivity grid.

DBSCAN is not a sixth supervised predictor and does not filter observations out of the classification experiments. Future labels are used only after clustering to describe associations. Test observations receive the nearest training core point's cluster if they are within `eps`; otherwise they receive `-1`. This is a custom assignment rule, not a native DBSCAN `predict` method.

See [DBSCAN settings](outputs/model-evaluation/dbscan/settings.json) and [cluster summaries](outputs/model-evaluation/dbscan/cluster_summary.csv).

## Reproduce the analysis

### Set up Python

Use Python 3.10–3.12 with the pinned scientific dependencies. Install Jupyter separately for the notebook interface.

```bash
git clone https://github.com/Damon-MCL/3004-group-project.git
cd 3004-group-project
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m pip install notebook ipykernel
python -m ipykernel install --user --name cds3004 --display-name "Python (CDS3004)"
```

On Windows, activate with `.venv\Scripts\Activate.ps1` in PowerShell. Install `tzdata` if the system cannot resolve `Asia/Hong_Kong`.

### Run the notebooks

Run commands and notebook kernels from the repository root so relative paths resolve.

1. Rebuild and audit the cleaned data:

   ```bash
   python scripts/run_data_notebook.py
   ```

   The runner executes `01_data.ipynb`, saves its outputs, and updates the audit files. Successful output includes `Full source checks 10944, spot checks 93` and `Handoff CSV changed: False` for the unchanged source data. It raises an error if the handoff differs from the existing CSV.

2. Start the notebook interface:

   ```bash
   python -m notebook
   ```

   Select the **Python (CDS3004)** kernel. Run all cells in `02_model_aqhi4.ipynb` and `02_model_aqhi7.ipynb`. The latter also runs DBSCAN. Both notebooks write metrics, predictions, settings, and figures into `outputs/`.

3. Rebuild the discussion figures from the saved predictions:

   ```bash
   python scripts/create_results_discussion_figures.py
   ```

4. Run all cells in `03_results.ipynb`. The validation output should include:

   ```text
   Metric rows checked: 36 / 36; all counts and rates match: True
   ```

Reruns overwrite generated files and can change notebook outputs, execution records, and figure files. Review the diff before committing. The committed model settings record Python 3.9.6, NumPy 1.26.4, pandas 2.3.3, and scikit-learn 1.6.1. The data audit records a separate environment. Exact hashes and numerical results can depend on the environment and CSV serialization.

## Output locations

| Folder | Contents |
|---|---|
| `data/raw/` | Original monthly EPD CSVs |
| `data/processed/` | Modelling CSV, intermediate handoff, quality summaries, source checks, and run record |
| `outputs/aqhi4-3h/` | Standalone ≥4 run using three-hour history |
| `outputs/aqhi4-lookback-comparison/` | Matched ≥4 history comparison, row-level predictions, settings, and metrics |
| `outputs/model-evaluation/` | Standalone ≥7 run, its figures, and DBSCAN outputs |
| `outputs/model-evaluation/lookback_comparison/` | Matched ≥7 history comparison |
| `outputs/results-discussion/` | Cross-target, error-count, precision-recall, and selected-case figures |

The modelling notebooks keep fitted estimators in memory. They export CSV and JSON results, but do not save a deployable model file.

## Limitations

- One station and a three-month test period limit conclusions about other locations and seasons.
- Only 34 matched test targets meet ≥7. Adjacent positive hours may belong to the same episode and are not independent events.
- Substitute readings are retained. June 2026 contains 596 substituted readings out of 720 source-month hourly rows, so the test period needs particular care.
- Inputs omit weather, pollutant concentrations, and emissions. The predefined feature sets are not a formal feature-selection study.
- Repeated holdout inspection and the revised target require confirmation on unseen future data. Pooled validation also selects score thresholds, so validation F1 is a tuning score.
- The study evaluates hourly classification. It does not establish operational warning performance, episode detection, or health benefits.

## Team responsibilities

| Member | Responsibility |
|---|---|
| Member 1 | Data collection, cleaning, source verification, and quality documentation |
| Damon | Features, model training, validation, and prediction experiments |
| Member 3 | Result checks, comparisons, discussion, and conclusions |

Use GitHub commits and pull requests to record contributions. For a changed experiment, include the target, history window, settings, and relevant output changes. Keep original source files unchanged.
