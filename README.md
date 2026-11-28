# Forecasting U.S. Inflation with ARIMA and Prophet

## Objective

I compared ARIMA and Prophet forecasts of U.S. inflation and tested whether ARIMA improves on a naive one-month-ahead forecast.

## Methodology

- Pulled monthly CPI from FRED from January 1990 through July 2026
- Interpolated the missing October 2025 observation and took logarithms
- Used ACF and PACF plots to examine the differenced series
- Held out the final 24 months for testing
- Selected an ARIMA order with `auto_arima`
- Fitted Prophet on the same training period
- Checked ARIMA residuals with the Ljung–Box test
- Compared forecasts using MAE and MASE
- Wrote an expanding-window function that refitted ARIMA before each test month

## Key Findings

`auto_arima` selected ARIMA(0,1,2) with an AIC of -3821.21. The Ljung–Box p-values at lags 6, 12, 18, and 24 were 0.5803, 0.0034, 0.0013, and 0.0022, indicating remaining autocorrelation near the annual frequency.

For the single-origin 24-month forecast, ARIMA had a MASE of 1.2564, compared with 1.9529 for Prophet. In the expanding-window comparison, refitted ARIMA had an MAE of 0.00140, while the one-month naive forecast had an MAE of 0.00283.

For the unemployment-rate challenge, automatic selection chose ARIMA(0,1,0) without an intercept. Its MASE was 0.6643, compared with 5.3815 for Prophet. Forcing no differencing produced an ARIMA MASE of 4.0728.
