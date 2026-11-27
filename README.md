# Forecasting U.S. Inflation with ARIMA and Prophet

## Objective
I fitted ARIMA and Prophet models to monthly U.S. inflation data, checked the ARIMA residuals for leftover autocorrelation, and compared both forecasts using MASE and an expanding-window backtest.

## Methodology
* Pulled monthly U.S. CPI (CPIAUCSL) from FRED from January 1990 to 2026-07-01, interpolated the one missing month (October 2025) on a regular monthly grid, and took natural logs.
* Plotted first-differenced log CPI alongside its ACF and PACF to inspect persistence before running automatic order selection.
* Held out the last 24 months as a test set and used `auto_arima` (non-seasonal, `d=1`) to select an order on the training months.
* Dropped the raw initial element from the ARIMA residual vector and ran the Ljung-Box test at lags 6, 12, 18, and 24 to check whether any autocorrelation remained.
* Fitted Prophet to the same training window and compared both 24-month forecasts against the actual test months using MAE and MASE.
* Wrote an `expanding_mae()` function that refits ARIMA before each of the 24 test months and forecasts one month ahead, comparing its error directly against a one-month naive forecast on the same months.

## Key Findings
* On the training window, `auto_arima` selected ARIMA(0, 1, 2) with an AIC of -3821.21.
* After removing element 0 from the residuals, the Ljung-Box test passed at lag 6 (p = 0.5795) but rejected white noise at lags 12, 18, and 24 (p-values 0.0033, 0.0013, and 0.0022), pointing to leftover correlation around the 12-month lag.
* Across the single-origin 24-month forecast, ARIMA achieved a MASE of 1.2680 compared with 1.9659 for Prophet; both exceeded 1 because a 24-month forecast error was divided by a 1-month training naive error.
