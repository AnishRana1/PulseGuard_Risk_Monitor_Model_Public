# Methodology

PulseGuard Crash Risk Monitor frames market-risk monitoring as a supervised risk-classification and overlay-evaluation problem.

## 1. Data layer

The private app uses real OHLCV data. This public version generates deterministic OHLCV-like data because shipping cached snapshots and generated artefacts would make the repository easier to copy.

## 2. Feature engineering

The public version includes a compact set of representative features:

- short- and medium-horizon returns;
- rolling annualised volatility;
- drawdown and drawdown speed;
- intraday range percentage;
- rolling volume anomaly;
- moving-average gap and momentum regime.

The deployed model uses 14 features covering returns, volatility, momentum, trend, drawdown, price range and volume anomalies.

## 3. Risk model

The public demo trains a Random Forest. In the deployed dashboard, XGBoost and LightGBM each estimate the probability of a downside event. The default model averages those probabilities. A temporal convolutional network (TCN) appears in the experimental settings and older screenshots, but contributes no scores in the default configuration.

The dashboard compares the resulting exposure strategy with buy-and-hold, a Z-score rule and Isolation Forest.

## 4. Risk overlay

The public overlay reduces exposure as forecast risk probability rises. The private implementation uses more detailed risk tiers, transaction-cost handling and return-constrained optimisation.

## 5. Evaluation

In holdout mode, the model starts scoring after the initial training period. Rolling mode refits the model periodically using past data. The full-period return includes the initial training period, when the strategy starts at its default exposure.

The dashboard can show saved optimisation results for a selected ticker, timeframe and prediction mode. The search uses strategy returns to select settings and baseline thresholds, so these comparisons describe the search period. An independent evaluation requires a separate period with the settings fixed in advance.
