# Walmart Weekly Sales Analysis and Forecasting

Exploratory analysis and sales forecasting for 45 Walmart stores using weekly data from 2010 to 2012.

## Features
- Data quality checks and outlier visualisation
- Correlation of sales with unemployment, CPI and temperature
- Holiday vs non-holiday comparison
- Monthly trend and seasonal decomposition
- Store performance ranking
- SARIMAX modelling and 12-week store-wise forecasts with Prophet

## Dataset
`Walmart DataSet.csv`: 6,435 rows with Store, Date, Weekly_Sales, Holiday_Flag, Temperature, Fuel_Price, CPI and Unemployment.

## Tech Stack
Python, pandas, NumPy, Matplotlib, Seaborn, SciPy, statsmodels, pmdarima, Prophet

## How to Run
1. Install the dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn scipy scikit-learn statsmodels pmdarima prophet jupyter
   ```
2. The notebook expects the CSV at `/content/Walmart DataSet.csv` (Google Colab). Change the path if running locally.
3. Open `Walmart.ipynb` and run the cells. Skip the two pseudo-code note cells near the forecasting section.

## Key Findings
- Holiday weeks average about 7.8% higher sales.
- Store 20 had the highest total sales and Store 33 the lowest.
- Store 4 has the highest 12-week forecast and Store 36 the lowest.
- Overall correlations with unemployment, CPI and temperature are weak.

## Limitations
- Forecasts have not been validated against held-out data.
- SARIMAX and decomposition treat all stores as a single series.
- Forecast dates fall on Sundays, while the data is dated Fridays.

## Future Work
- Back-test with MAPE against a last-year baseline
- Model total and store-level sales separately
- Use an actual holiday calendar
