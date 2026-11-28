Forecasting U.S. Inflation with ARIMA and Prophet

Objective

I compared how accurately ARIMA and Prophet forecast the U.S. price level and tested whether updating ARIMA each month improved on using last month’s CPI.

Methodology

I put seasonally adjusted monthly CPI from FRED (CPIAUCSL) on a monthly grid from January 1990 through July 2026, interpolated the missing October 2025 observation, and took logs.

I held out the last 24 months, inspected the ACF and PACF of monthly log changes, and used AIC to select a nonseasonal ARIMA model on the training period.

I checked residual autocorrelation with Ljung–Box tests and fitted Prophet to the same training months. I scaled both models’ forecast errors by the average absolute one-month change in training log CPI.

I refitted ARIMA before each test month and compared its one-month-ahead MAE with the error from carrying forward last month’s value. I also applied the single-origin comparison to the unemployment rate (UNRATE).

Key findings

ARIMA(0, 1, 2) had an AIC of -3821.21. The Ljung–Box p-values at lags 6, 12, 18, and 24 were 0.580278, 0.003352, 0.001321, and 0.002197. Residual spikes at lags 11 and 12 suggest the model missed part of the annual pattern.

For the 24 forecasts made at one time, ARIMA had a MASE of 1.2564 and Prophet had a MASE of 1.9529. Both exceeded the typical one-month change in training. When I compared forecasts made one month ahead on the same test dates, ARIMA beat the naive forecast, with MAEs of 0.00140 and 0.00283 log points, respectively.

For unemployment, carrying forward the last rate gave a MASE of 0.6643. Forcing d=0 gave 4.0728, and Prophet gave 5.3815. The training period includes the pandemic unemployment spike, which increases the denominator used to scale all three errors.
