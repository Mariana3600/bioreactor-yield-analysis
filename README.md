# Bioreactor Yield Analysis

Exploratory analysis of simulated bioreactor batch data (14 runs) to investigate how operating conditions are associated with process yield.

📊 **[Download the Excel workbook]([Bioreactor_Yields.xlsx](https://github.com/Mariana3600/bioreactor-yield-analysis/blob/main/Bioreactor%20Yields.xlsx))**

## Objective
Assess the association between temperature, agitation speed, the presence of baffles and yield (%). Duration was constant (260 min), so its effect could not be assessed.

## Methods (Microsoft Excel)
- Mean yield with and without baffles
- Correlation of temperature and speed with yield
- Multiple linear regression, predicted values and residuals

## Results
| Measure | Value |
|---|---|
| Mean yield without baffles | 54.9% |
| Mean yield with baffles | 38.2% |
| Correlation: temperature vs yield | r = -0.75 |
| Correlation: speed vs yield | r = 0.54 |
| Regression R² | 0.87 |
| Standard error of the estimate | 4.7 percentage points |

**Model:** Yield (%) = 52.48 − 0.471 × Temperature (°C) + 0.0087 × Speed (rpm) − 9.09 × Baffles (1 = yes, 0 = no)

With the other variables held constant, the model associates:
- +1 °C with about 0.47 points lower yield
- +100 rpm with about 0.87 points higher yield
- baffles with about 9.1 points lower yield

## Limitations
- Small, simulated dataset (14 runs).
- These are associations, not proof of cause and effect.
- The model has not been validated on independent data and should not be extrapolated beyond 60–101 °C and 3300–4900 rpm.

## Data source
Simulated dataset "Bioreactor yields" from [OpenMV.net](https://openmv.net/info/bioreactor-yields), maintained by Kevin Dunn and used in the textbook *Process Improvement using Data*.
