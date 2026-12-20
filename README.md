# Multi-Asset London Opening Range Breakout (ORB) Research Pipeline

A systematic, risk-first quantitative research repository validating an intraday **London Session Opening Range Breakout (ORB)** portfolio across **EUR/USD**, **USD/JPY**, and **XAU/USD (Gold)**—engineered specifically around proprietary trading firm drawdown governance.

---

## Executive Summary

Rather than curve-fitting parameters to a single historical backtest, every asset and structural hypothesis in this repository undergoes a **four-stage quantitative validation gate** before promotion to `main`:

1. **Maximum Adverse Excursion (MAE) Audit:** Empirical measurement of intra-trade floating drawdown (`MAE_R`) to determine optimal stop-loss placement without clipping winning setups.
2. **Minimax Walk-Forward Optimization (`Optuna`):** Parameter selection restricted strictly to **2024–2025 In-Sample data**, maximizing worst-fold stability (`min(Profit Factor - 0.05 × Max DD)`) across overlapping chronological regimes.
3. **Blind Out-of-Sample Holdout (`2026`):** Zero-touch verification on unseen **2026** market data (`2026-01-01` to `2026-12-18`) with realistic round-trip ECN transaction costs baked in.
4. **Correlation-Preserving Monte Carlo Stress Testing (`10,000` Runs):** Bootstrap resampling of active trading days with synthetic live slippage drag (`0.10R` on 25% of trades) to quantify 95th/99th percentile drawdown tail risk and prop-firm challenge pass probabilities.

### Finalized 3-Asset Portfolio Highlights (London Open `07:00–12:00 UTC`)
* **Blind `2026` Out-of-Sample Return (`Tier 2`):** **+14.68%** | **Max Drawdown:** **-2.57%** | **Worst Single Day:** **-0.86%**
* **Full-Period Synchronized Return (`2024–2026`):** **+31.49%** | **Max Drawdown:** **-3.03%** | **Worst Single Day:** **-1.25%**
* **Cross-Asset Daily Return Correlation:** **`0.019` to `0.033`** (87.4% of active days trade a single asset; only 1 triple-overlap day in 33 months)
* **Optimal 2-Step Challenge Sizing (`Tier 3: 0.90% / 0.60% / 0.60%`):** **92.8% Pass Probability** (`+8%` Ph1 $\rightarrow$ `+5%` Ph2 before `-10%` DD) in **3.8 to 6.1 months** (Phase 1)
* **Optimal 1-Step Challenge Sizing (`Tier 2: 0.65% / 0.45% / 0.45%`):** **89.5% Pass Probability** (`+10%` target before `-6%` DD) with **`-6.03%` 1-year 95th-percentile drawdown**

---

## Repository Architecture & Experimental Progression

Every hypothesis was isolated on its own feature branch. Only experiments that cleared all out-of-sample and Monte Carlo risk thresholds were merged into `main`:

| File / Branch | Scope & Hypothesis | Status | Empirical Finding |
| :--- | :--- | :--- | :--- |
| `01_eurusd_london_orb_baseline.ipynb` (`main`) | Initial Multi-TF Baseline | **Superseded** | First EUR/USD London ORB prototype prior to spread/slippage stress testing. |
| `02`–`07` EUR/USD Iterative Audits (`main`) | Spread, Partial BE & MAE Audits | **Superseded** | Step-by-step refinement establishing 1.0-pip ECN friction, partial profit + breakeven rules, and MAE stop depth. |
| `08_eurusd_london_orb_oos_montecarlo.ipynb` (`main`) | **EUR/USD** Core London ORB | **Promoted (Core)** | Tight `0.70` Asian box stop cuts **33.96%** of losses while clipping only **5.26%** of winners; **2.88 PF** in blind 2026. |
| `07_gbpusd_london_orb_oos_montecarlo.ipynb` (`feat/gbpusd-validation`) | **GBP/USD** London ORB | **Rejected** | Wide London open stop-hunt wicks force `0.90` SL; flat in-sample (`-0.12%`) and `23.03%` breach risk under MC slippage. |
| `09_usdjpy_london_orb_oos_montecarlo.ipynb` (`main`) | **USD/JPY** London ORB | **Promoted (Sleeve 2)** | Selective quiet-Tokyo breakouts deliver **3.27 full-period PF** (`2.37` blind 2026) and **0.00% breach risk** at `0.50%` funded risk. |
| `10_xauusd_london_orb_oos_montecarlo.ipynb` (`main`) | **XAU/USD** (Gold) London ORB | **Promoted (Sleeve 3)** | Full `1.00` Asian box stop absorbs London liquidity sweeps; **4.35 PF** and **75.00% win rate** in blind 2026. |
| `11_multi_asset_portfolio_montecarlo.ipynb` (`main`) | **3-Asset Portfolio** Baseline | **Promoted (Portfolio)** | Combines EUR/USD + USD/JPY + XAU/USD; intraday floating MAE 95th pct `-0.63%`, correlation `0.019–0.033`. |
| `11_multi_asset_15m_execution.ipynb` (`feat/15m-breakout-entries`) | **15-Minute (`15M`)** Breakout Entries | **Held (Branch)** | 60-day diagnostic showed higher drawdown drag (`-2.29%` DD for `+2.25%` return); held pending multi-year M15 tick export. |
| `12_dual_session_london_ny_orb.ipynb` (`feat/dual-session-ny-orb`) | **Dual-Session** (London + NY Open) | **Rejected** | Adding `13:00–16:00 UTC` NY entries degraded EUR/USD (`0.89` PF) and cut 1-year challenge pass rate from `93.63%` to `53.81%`. |
| `13_cross_asset_expansion_aud_cad_gbpjpy.ipynb` (`feat/uncorrelated-crosses`) | **AUD/USD, USD/CAD, GBP/JPY** | **Rejected** | Non-London liquidity pairs failed OOS screening (`0.64`, `1.06`, and `0.98` full-period PF). |
| `14_accelerated_portfolio_eval_sprint.ipynb` (`main`) | **Evaluation Sprint Sizing** Matrix | **Promoted (Governance)** | Identified **Tier 3 (`0.90%/0.60%/0.60%`)** as mathematical ceiling for 2-Step challenges (`92.8%` pass) and **Tier 2** for 1-Step (`89.5%`). |
| `production/London_ORB_3Asset_Scanner.pine` (`main`) | **TradingView v5 Scanner** | **Production** | Unified single-chart Pine Script v5 indicator monitoring all 3 validated assets with Android push alerts & Phase 4 risk tiers. |

---

## Core Strategy Rules (Zero-Lookahead Architecture)

All three promoted sleeves share identical structural market mechanics with **strict prevention of lookahead bias**:

* **Higher-Timeframe Trend Filter:** 50-period EMA on the Daily (`1D`) chart shifted by one full day (`shift(1)`), ensuring hourly execution candles only observe the prior closed daily trend.
* **Pre-London Asian Range Box:** Measures the session high and low from `00:00–06:59 UTC` (`03:00–09:59 AM EAT`) and locks levels at `07:00 UTC` (`10:00 AM EAT`).
* **Volatility Regime Gate:** Filters out dead ranges and exhausted overnight trends by requiring `0.20 × ATR(14) < Asian Range < 1.80 × ATR(14)` on the 1-hour chart.
* **London Breakout Entry Window:** Executes at most one setup per asset per day between `07:00–12:00 UTC` (`10:00 AM–3:00 PM EAT`) on hourly close confirmation above/below the Asian box in alignment with the daily 50-EMA.
* **Active Trade Management & Hard Session Cutoff:**
  * Scales out partial profit (`partial_pct`) and moves the stop-loss on the remaining runner to breakeven once price reaches `+be_trigger_r`.
  * Hard-closes all open exposure at **`20:00 UTC` (`11:00 PM EAT`)** to eliminate overnight rollover spread spikes, swap drag, and weekend gap risk.

---

## 7-Asset Screening & Out-of-Sample Matrix

| Asset | Feed & ECN Cost | OOS-Locked Parameters | In-Sample (`2024–2025`) PF | Blind `2026` OOS PF | Full-Period PF | Completed Setups | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **EUR/USD** | `EURUSD=X` (`1.0` pip) | `SL: 0.70` \| `RR: 1.8` \| `BE: 0.8` \| `Part: 30%` | 2.77 | **2.88** | 2.81 | 110 (~3.3/mo) | **PROMOTED** |
| **USD/JPY** | `USDJPY=X` (`1.2` pips) | `SL: 0.90` \| `RR: 2.6` \| `BE: 1.0` \| `Part: 50%` | **4.55** | **2.37** | 3.27 | 39 (~1.2/mo) | **PROMOTED** |
| **XAU/USD** | `GC=F` (`$0.40`/oz) | `SL: 1.00` \| `RR: 2.6` \| `BE: 1.0` \| `Part: 40%` | 2.83 | **4.35** | **3.39** | 31 (~1.1/mo) | **PROMOTED** |
| **GBP/USD** | `GBPUSD=X` (`1.2` pips) | `SL: 0.90` \| `RR: 2.6` \| `BE: 1.0` \| `Part: 50%` | 1.54 | 2.40 | 1.78 | 128 (~3.9/mo) | Rejected |
| **USD/CAD** | `USDCAD=X` (`1.3` pips) | `SL: 0.80` \| `RR: 2.6` \| `BE: 1.2` \| `Part: 40%` | 1.17 | 0.87 | 1.06 | 174 (~5.2/mo) | Rejected |
| **GBP/JPY** | `GBPJPY=X` (`1.8` pips) | `SL: 0.80` \| `RR: 2.6` \| `BE: 1.2` \| `Part: 40%` | 1.09 | 0.85 | 0.98 | 75 (~2.3/mo) | Rejected |
| **AUD/USD** | `AUDUSD=X` (`1.2` pips) | `SL: 0.80` \| `RR: 2.6` \| `BE: 1.2` \| `Part: 40%` | 0.52 | 0.87 | 0.64 | 29 (~0.9/mo) | Rejected |

---

## Phase 4: Prop-Firm Risk Governance & Sprint Sizing Matrix

Evaluated across **10,000 correlation-preserving Monte Carlo simulations** (`159` active portfolio trading days, `~4.75` active days/month) with `0.10R` live slippage drag injected on 25% of active days:

| Risk Tier | Risk Split (`EUR / JPY / XAU`) | 1Y 95th-Pct DD | 99th-Pct Daily Loss | Fast / Median `+8%` (Mos) | Fast / Median `+10%` (Mos) | 1-Step Pass (`6%` DD Cap) | 2-Step Pass (`10%` DD Cap) | Recommended Use Case |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Tier 1: Funded Safe** | `0.40% / 0.25% / 0.25%` | **-3.70%** | **-0.82%** | 10.3 / 13.7m | 12.8 / 16.4m | 74.1% | 50.2% | **Live Funded Accounts** (payout preservation) |
| **Tier 2: Baseline Eval** | `0.65% / 0.45% / 0.45%` | **-6.03%** | **-1.38%** | 5.7 / 8.4m | 7.4 / 10.3m | **89.5%** | 86.1% | **1-Step Challenges** (`6%` trailing/static max DD) |
| **Tier 3: Balanced Sprint** | `0.90% / 0.60% / 0.60%` | **-8.24%** | **-1.88%** | **3.8 / 6.1m** | **4.6 / 6.9m** | 83.9% | **92.8%** | **2-Step Challenges** (`10%` static max DD) |
| **Tier 4: Aggressive Sprint** | `1.15% / 0.75% / 0.75%` | -10.42% | -2.38% | 2.7 / 4.6m | 3.4 / 4.8m | 76.4% | 92.0% | Not recommended (`95th DD` breaches `10%` cap) |

---

## Live Alert Execution (TradingView Pine Script v5)

The repository includes **`production/London_ORB_3Asset_Scanner.pine`**, a single-chart TradingView v5 indicator that monitors **EUR/USD, USD/JPY, and XAU/USD** simultaneously and dispatches mobile push notifications with exact **Entry, SL, Breakeven/Partial, TP, and Risk %** values:

1. Open **EUR/USD on the 1-Hour (`1H`)** chart in TradingView and add **`production/London_ORB_3Asset_Scanner.pine`**.
2. Select your active **Phase 4 Risk Tier** (`Tier 3` for 2-Step challenges, `Tier 2` for 1-Step challenges, or `Tier 1` once funded).
3. Create **one alert** (`Condition: London ORB 3-Pair Unified Scanner` $\rightarrow$ `Any alert() function call` $\rightarrow$ `Notify in app`).

---

## Methodological Caveats & Live Execution Notes

1. **Sample Size Horizon (`730` Days):** Yahoo Finance hourly feeds cap at 730 calendar days (~33 months / 159 active portfolio days). Extending validation across a 10-year tick/M1 dataset is recommended prior to scaling institutional capital.
2. **Intrabar Path Granularity:** Hourly OHLC bars do not resolve sub-minute tick sequences when both a `+be_trigger_r` level and initial stop-loss fall inside the same 60-minute candle.
3. **High-Impact Macroeconomic Releases:** Live execution should incorporate an economic calendar pause around scheduled **FOMC, US NFP, US CPI, ECB, and BoJ** releases.

---

## Quickstart

```bash
git clone https://github.com
cd london_orb_multi_tf_several_currency_pairs_backtest
pip install yfinance backtesting pandas numpy optuna
