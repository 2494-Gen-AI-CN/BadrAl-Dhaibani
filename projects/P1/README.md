**Forecasting VFV Volatility with a Neural Network**

Revature 2494 Gen-AI-Project 1: Neural Network Families, Option 1: Tabular regression (Dense network)

**Problem**

Predict the annualized realized volatility of VFV (Vanguard S&P 500 ETF, CAD) over the nest 20 trading days. Volatility is risk: knowing whether the next month is likely to be calm or rough helps Canadian investors with position sizing and timing regular buys.

The model is judged against a naive baseline: "the next 20 days will be as volatile as the last 20."

**Dataset**
- Daily prices from Yahoo Finance for VFV.TO and VIX index
- VFV: https://finance.yahoo.com/quote/VFV.TO
- VIX: https://finance.yahoo.com/quote/%5EVIX
- January 2013 to November 2026 (end date frozen), about 3,400 usable trading days after feature reation
- Loaded by code from Yahoo's chart API (no manual upload)

**Approach**
- Features (7): VFV's past 5/10/20/60-day volatility, daily return, VIX level, VIX 5-day change
- Target: VFV's realized volatility over the next 20 trading days
- Split: chronological 70/15/15 with 20-day gaps to prevent leakage; scaler fit on train only
- Model: Dense(64,ReLU) -> Dense(32,ReLU) -> Dense(1), MSE loss, Adam optimizer, early stopping
- Improvement attempt: added Dropout(0.2) after each hidden layer

**Results**

Validation (used for model selection), MAE:
- Naive baseline: about 0.029
- Dense v1: about 0.026
- Dense + Dropout (final): about 0.024

Test (used once, final model locked beforehand):
- Naive baseline: MSE about 0.0090, MAE about 0.064
- Dense + Dropout (final): MSE about 0.0057, MAE about 0.044

The final model's average miss is about 30% smaller than the baseline's on unseen data. Both miss sudden shocks (e.g. April 2025), but the baseline lags 20 days behind and keeps predicting high volatility after spikes have passed, while the model recovers within weeks.

Exact values vary slightly in the 4th decimal place between runs due to Colab CPU non-determinism.

**How to run**

1. Open Badr_Al-Dhaibani_P1.ipynb in Google Colab (CPU runtime)
2. Runtime > Run all. The data downloads automatically (internet required), and training takes about a minute.
3. The final model is saved as vfv_vol_model.keras

**Files**
- Badr_Al-Dhaibani_P1.ipynb: full notebook with outputs
- vfv_vol_model.keras: saved final model (Dense + Dropout)
- README.md: this file

**Limitations**
- Can't foresee news-driven shocks out of calm markets
- Pull predictions toward the average, underestimating extreme volatility
- Trained on one ETF over 2013 to 2026; may not generalize to other assets
- The saved model expects features scaled with the training scaler, which is recreated by running the notebook
