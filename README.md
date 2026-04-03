# Sensor-Calibration-using-AI
This project applies machine learning to cross-sensor calibration using the [Seoul Air Pollution dataset](https://www.kaggle.com/datasets/bappekim/air-pollution-in-seoul) (six pollutants, 25 stations, 2017–2019, 647,511 hourly records).
 
Calibration is framed as supervised regression: given readings from a target station (Station 102), predict what a reference station (Station 101) would measure. Three spiral iterations progressively improve the feature set from 3 to 40 dimensions, evaluating Linear Regression, Random Forest, and XGBoost.
 
**Best results:** R² up to 0.860 (PM₂.₅) and MAPE as low as 11.4% (PM₁₀).
