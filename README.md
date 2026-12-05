# EV Adoption vs Public Charging Infrastructure: Forecasting UK Local Authorities to 2030

**Module:** UFCEKP-30-3 — Data Science and AI Individual Project  
**Institution:** University of the West of England (UWE Bristol)  
**Student:** Alexander Leonard Gotama  
**Supervisor:** Alireza Bolhari  
**Dataset:** [EVCI9001: Public EV charging devices: United Kingdom](https://www.gov.uk/government/statistical-data-sets/electric-vehicle-charging-infrastructure-statistics-data-tables-evci ) & [VEH0142: Licensed plug-in vehicles (PiVs) at the end of the quarter by body type, fuel type, keepership (private and company) and upper and lower tier local authority](https://www.gov.uk/government/statistical-data-sets/vehicle-licensing-statistics-data-tables)

## Overview
This project focuses on determining if the UK's 2030 Clean Power Action Plan can be achieved by the rapid Electric Vehicle (EV) adoption goal. However, this only works if there is sufficient Public Charging Infrastructure which is why a benchmark of 10 Registered Plug-in Vehicles (PIVs) per Public Charger (20:1) is set to test if public charging can keep up with EV growth in each of the UK's 361 Local Authorities (Areas).

## Aim
To determine if the UK's 2030 EV adoption goal can be supported by relying on public chargers alone, so forecasting is done to identify areas under the 20:1 benchmark by 2030 Q4.

## Objectives
- **RO1:** Create time-series forecasting model of EVs and public chargers for each area.
- **RO2:** Create tables to list areas failing the 20:1 benchmark by 2030 Q4, as well as the amount of chargers required to meet the benchmark.

## Data Sources
| Dataset | Provider | Use |
|---|---|---|
| **EVCI9001**: Public Charging Devices by Local Authority | Department for Transport (DfT) | Total Public Chargers per Area (Quarterly Snapshots) |
| **VEH0142**: Registered Plug-in Vehicles per Local Authority | Department for Transport (DfT) | Total Registered Plug-in Vehicles per Area (Quarterly) |

## Methods
1. **Feature Engineering:** Lag features are utilized for `Total EVs`, `Total Chargers`, `EVs per Charger`, and `Deficit Flag`, which features are developed within each area with lags of 1, 2, and 4 quarters back, building up memories for the model. Targets are then utilized for next quarter's status by classifying `AT-RISK` or `SAFE` for the next quarter's EV and charger growth.
2. **Time-Ordered Splitting:** Rows are split by target quarters, where training goes until 2025 Q2 and 2025 Q3 till 2026 Q2 is kept as a held-out test set. Therefore, validation is used across 4 folds inside the training period that is then validated on the next 2 quarters, ensuring that models are strictly training on set time period.
3.  **Model Training:** Classification models (`Logistic Regression`, `Decision Tree`, `Random Forest`) predicts the next quarter's status and tuned based off cross-validated `PR AUC`, while Growth Models predict EV and Charger Growth by tuning on cross-validated `MAE`. With this, these models is compared with a simple baseline of persistence (next status equals this status) and the last-quarter baseline (next growth equals last quarter's growth).
4. **Held-out Evaluation:** Classifiers are scored with `F1`, `PR AUC` to determine how well `AT-RISK` areas are ranked, and `ROC AUC` for how well `AT-RISK` and `SAFE` are separated. Growth models are then scored with `MAE` and `RMSE`, which penalizes large errors more.
5. **Recursive Backtest:** Recursive backtest utilizes trained models to predict four quarters ahead from 2025 Q3 to 2026 Q2, which each prediction becomes the next step's lag features, which is when results are compared against actual history. `Random Forest` is then tested against persistence and the last-quarter baseline.
6. **2030 Forecast:** `Random Forest` growth models are retrained on modelled rows to predict 18 quarters until 2030 Q4, with various rollout scenarios like slower (75%), modelled (100%), and faster (125%), to account for potential biases and changing real-rollout circumstances. Areas above 20 EVs per charger are then flagged AT-RISK, and the additional chargers needed are calculated.

## Key Results

**Model Selection**
| Model | CV PR AUC | Held-out F1 (AT-RISK) | Held-out PR AUC | Held-out ROC AUC |
|---|---|---|---|---|
| Persistence | 0.955 | 0.979 | 0.985 | 0.975 |
| Logistic Regression | 0.991 | 0.979 | 0.998 | 0.994 |
| Decision Tree | 0.987 | 0.981 | 0.997 | 0.995 |
| **Random Forest** | **0.992** | 0.980 | 0.998 | 0.995 |
- Persistence is a strong baseline, as only 43 out of 1,444 held-out rows actually change status next quarter so F1 cannot separate the models. This allows learned models to perform better on ranking quality through PR AUC and ROC AUC.
- Random Forest has the lowest growth error (`MAE`) for both targets seen through EV growth 0.0276 vs 0.0298 for the last-quarter baseline, and charger growth 0.0991 vs 0.1258.
- Random Forest was chosen for its consistency across validation, held-out, and backtest results, as nominal differences across the trained classifiers were minimal to pinpoint a clear performance advantage.

**2030 Area Status Forecast**
| Scenario | AT-RISK Areas | AT-RISK Areas (%)|
|---|---|---|
| 2026 Q2 | 275 | 76.2% |
| Faster Rollout (125%) | 281 | 77.8% |
| **Modelled Rollout (100%)** | **311** | **86.1%** |
| Slower Rollout (75%) | 328 | 90.9% |
- The national ratio of EVs per Charger rises from 33 to 39 in 2030, as EVs growth from 3.16 million to 10.7 million, while chargers go from 94,595 to 271,700
- Areas meeting the benchmark go from 24% to 14%, while areas within the 40-80 EVs per Charger range go from 31% to 56%
- By 2030, 36 areas become AT-RISK, 50 stays SAFE, and none becomes SAFE.
- 296,131 additional chargers becomes the amount required to bring failing areas to the 20:1 benchmark, with 16 areas hitting past the 100 EVs per Charger mark accounting for 27.6% of chargers required. However, areas with bloated EV counts can be accounted for company fleet and leasing registrations, so infrastructure development should always look into actual resident usage numbers.

## Recommendations
- **Optimize Rollout Speed**: From the scenarios forecasted, 25% faster rollout enables 281 areas that fail to reach the 20:1 benchmark instead of 311 from the modelled pace. This signifies the importance of rollout speed to reduce the amount of areas that fail the benchmark.
- **Early Rollout for Areas Close to Benchmark**: As the growth of areas with 40-80 EVs per charger from 31% to 56%, early rollout could focus on these areas that require fewer additional chargers rather than more severe ones, this helps in ensuring that more areas meet the benchmark before tackling areas with major deficit and large resource requirements.
- **Focus on Large Deficit Regions**: As regions outside of London are responsible for additional chargers required, additional efforts should be put into its rollout speed, while these larger regions should still be monitored and kept within a steady rollout to maintain its 20:1 benchmark status.
- **Checking on Fleet-Heavy Areas**: As areas with extreme deficits tend to be associated with company fleet and leasing registrations, infrastructure planning should be done by verifying amount of actual local EV adoption to prevent over-building when vehicles are not in local use.

## Repository Structure
```
├── infrastructure_sustainability_against_ev_growth.ipynb   # Full analysis notebook
├── 1st Model Iteration.ipynb                               # Model draft
├── DataSet/                                                
│   ├── evci9001.csv
│   └── veh0142.csv
├── README.md
└── requirements.txt                                        # NOT DONE
```
## How to Run
1. Open the notebook in Google Colab or Apps that support Jupyter Notebooks.
2. Update the `from google.colab import drive drive.mount("/content/drive/")` line depending if DataSet is uploaded to session files (delete the line) or uploaded to personal Google Drive (keep the line).
3. Update `folder_path` in config cells to actual folder holding CSV dataset files.
4. Users can then run the notebook to run the full data pipeline, analysis, and modelling.

## Limitations
- Total EV numbers includes plug-in hybrids and company fleets, affecting massive EV-to-Charger ratios that are seen.
- Total Charger numbers does not include at-home and workplace charging but only public chargers, so actual EV-to-charger ratios for each region might not be reflected.
- Forecasted EV growth compounds at around 7% per quarter, so ratios and shares are more reliable than raw 2030 counts itself.
- As models perform similarly, the chosen model was picked based off stability and consistency rather than clear marginal differences in performance.
- Model over-forecasts charger growths, so it could under-count AT-RISK areas.

## Ethical Consideration
- **No Personal Data:** Datasets used are public as it is published under the Open Government License, so there is no handling of sensitive data as no individual vehicle owners are identifiable.
- **Fair Interpretation:** Forecasts can influence funding plans, so results are presented as scenarios instead of predictions, as this model lacks actual conditions like actual rollout speed, development budget, and second hand adoptions, so this limitation is explicitly stated to prevent data being presented as actual.
- **Data Biases:** Company fleet and leasing registrations may make areas look worse than actual conditions, so extreme deficit areas should be verified before further development.
- **Equity:** 20:1 benchmark is a rule of thumb, so low number of chargers per vehicle does not show who is actually underserved, which is why results should be combined with local knowledge before taking action.
## Author
**Alexander Leonard Gotama**, BSc (Hons) Data Science, University of the West of England (UWE Bristol)
