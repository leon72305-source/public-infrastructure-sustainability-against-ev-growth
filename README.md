# EV Adoption vs Public Charging Infrastructure: Forecasting UK Local Authorities to 2030

**Module:** UFCEKP-30-3 — Data Science and AI Individual Project  
**Institution:** University of the West of England (UWE Bristol)  
**Student:** Alexander Leonard Gotama  
**Supervisor:** Alireza Bolhari  
**Dataset:** [EVCI9001: Public EV charging devices: United Kingdom](https://www.gov.uk/government/statistical-data-sets/electric-vehicle-charging-infrastructure-statistics-data-tables-evci ) & [VEH0142: Licensed plug-in vehicles (PiVs) at the end of the quarter by body type, fuel type, keepership (private and company) and upper and lower tier local authority](https://www.gov.uk/government/statistical-data-sets/vehicle-licensing-statistics-data-tables)

---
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
## Key Results

**Model Selection**

| Model | CV PR AUC | Held-out F1 (AT-RISK) | Held-out PR AUC | Held-out ROC AUC |
|---|---|---|---|---|
| Persistence | 0.955 | 0.979 | 0.985 | 0.975 |
| Logistic Regression | 0.991 | 0.979 | 0.998 | 0.994 |
| Decision Tree | 0.987 | 0.981 | 0.997 | 0.995 |
| **Random Forest** | **0.992** | 0.980 | 0.998 | 0.995 |
---
**2030 Forecasts**
## Recommendations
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
## Installations
## Limitations
## Ethical Consideration
## Author
**Alexander Leonard Gotama**, BSc (Hons) Data Science, University of the West of England (UWE Bristol)
