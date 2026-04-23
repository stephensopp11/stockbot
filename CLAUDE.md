# CLAUDE.md — Quantitative Alpha Strategy: Technical Specification

**Version:** 2.0
**Last Updated:** April 2026
**Owner:** Stephen Sopp (solo developer, AI-assisted)
**Status:** Pre-build — specification phase complete

---

## 1. Project Overview

This project builds a systematic, quantitative equity trading strategy operated out of a personal margin brokerage account. The initial deployment is $5,000 in true cash with a planned scale-up to $25,000 over roughly 12 months if the strategy performs. The strategy holds 10–15 concentrated long positions selected from the Russell 1000, driven by two validated alpha signals (analyst revision momentum and factor residuals), with a VIX-based regime filter, bi-weekly rebalance, and formal kill-switch protections.

This is a v1 build focused explicitly on a long-only concentrated book. Shorting, market-neutral construction, additional signals, and scale-up infrastructure are out of scope for this document and will be addressed in a future revision if and when the strategy clears v1 validation criteria.

Data access during the build phase is provided through UNC Kenan-Flagler student subscriptions to Refinitiv and FactSet. This access is assumed to expire at or before graduation (May 2027), which is an explicit architectural constraint: the data layer must be abstracted to enable migration to alternative sources without touching signal code.

Execution is through Schwab (formerly TD Ameritrade) using the `schwab-py` Python API. ThinkorSwim paperMoney is used for mandatory paper trading validation before live capital deployment.

### Project Objectives (in priority order)

1. Generate returns on the $5,000 account (primary: beat SPY on absolute return or risk-adjusted basis)
2. Develop quantitative research and systematic trading skills applicable to post-MBA roles in energy investing, infrastructure finance, and quantitative strategy
3. Build a validated track record and technical portfolio piece for post-MBA recruiting
4. Create a maintainable codebase that can scale if capital and time permit

---

## 2. Goals & Success Criteria

### Primary Return Goal
Beat SPY on absolute total return or beta-adjusted risk-adjusted return over a rolling 12-month period.

### Secondary Goals
- Demonstrate positive walk-forward quintile-spread Sharpe on each signal independently before combining in the ensemble
- Complete a minimum 3-month paper trading period on ThinkorSwim paperMoney, with pass criteria met, before deploying live capital
- Build a modular Python codebase with clean abstractions enabling data source migration post-graduation
- Maintain operational reliability: zero data pipeline failures over rolling 2-week windows

### Paper Trading Promotion Criteria
Paper trading duration is 3 months minimum. Duration extends automatically until all criteria below are met. Criteria are non-negotiable:

- Annualized Sharpe ratio ≥ 1.0 over the paper period
- No single week drawdown exceeding 5% of NAV
- Combined signal quintile-spread return ≥ 0 over the paper period
- Execution fill rates ≥ 95% on limit orders placed at mid
- Zero data pipeline failures over the final 2-week window
- Zero unresolved kill switch triggers during the final 2-week window

---

## 3. Universe

**Index:** Russell 1000 (large and mid cap US equities)

**Point-in-Time Constituents:** Pull from Refinitiv Datastream using point-in-time historical constituent data. Backtest universe must reflect what was actually in the index on each historical date, never today's composition.

**Liquidity Filter:** Exclude any stock with 20-day average daily volume (ADV) below $50M. This filter is recalculated weekly. The $50M threshold is deliberately conservative for the $5K-$25K account size and ensures zero meaningful slippage at any realistic position size.

**Price Filter:** Exclude stocks below $5.00.

**Corporate Actions:** All price data must be adjusted for splits and dividends using Refinitiv corporate actions data. Use total return (dividend-adjusted) series for all signal construction.

**Rationale for Russell 1000 (not 3000):** At $5K-$25K account size, small-cap names in the Russell 2000 portion of the Russell 3000 introduce execution complexity (wider spreads, lower ADV relative to ideal position size, borrow issues when shorting is eventually added) without providing alpha diversification that matters at this scale. Russell 1000 with $50M ADV filter yields approximately 900 tradable names, which is more than sufficient universe breadth for a 10-15 position concentrated book.

---

## 4. Book Structure & Risk Parameters

### Book Structure
- **Style:** Concentrated long-only
- **Net Exposure:** 95-100% long (no cash buffer beyond margin maintenance requirements)
- **Gross Exposure:** 95-100% (no leverage in v1)
- **Position Count:** 10-15 long positions at any given time
- **Shorting:** Not used in v1. Margin account maintained for scale-up flexibility but not utilized.

### Position Sizing
Equal-weighted within the selected portfolio, with modest signal-strength tilt:

```
base_weight = 1 / N   (where N = number of positions, typically 10-15)
signal_tilt = signal_z_score[stock] / sum(|signal_z_scores| across portfolio)
final_weight = 0.7 * base_weight + 0.3 * signal_tilt
final_weight = clip(final_weight, 0.04, 0.10)   # 4% min, 10% max per position
```

**No volatility targeting in v1.** GARCH-based vol targeting on 10-15 positions at $5K-$25K produces noise rather than risk management. Position sizing discipline comes from position count and per-name caps.

### Return Target
Beat SPY on absolute return OR beta-adjusted risk-adjusted return (Sharpe ratio) over rolling 12-month periods. Both metrics tracked from day one.

### Drawdown Framework
All drawdown thresholds trigger review actions, not automated liquidation.

| Threshold | Action |
|---|---|
| -8% from peak | Pause new entries. Run signal diagnostics. Confirm data pipeline integrity. Continue holding existing positions. |
| -15% from peak | Reduce gross exposure by 50%. Document drawdown in decision log. Continue with reduced exposure until recovery to within 10% of peak. |
| -25% from peak | Full halt. Comprehensive review. No re-entry without explicit go/no-go decision documented in decision log. |

---

## 5. Data Architecture

### 5.1 Data Sources (v1 Build Phase)

#### Refinitiv (Primary Price & Market Data)
- **Daily OHLCV:** Datastream. Adjusted total return series. Pull end-of-day after market close.
- **Point-in-Time Index Constituents:** Datastream historical constituent data.
- **Corporate Actions:** Datastream splits and dividend history.
- **Macro / Regime Data:** Datastream. VIX level for regime filter.
- **API:** `refinitiv-data` Python library. Authenticate via `REFINITIV_APP_KEY` environment variable.

#### FactSet (Primary Fundamental & Estimate Data)
- **Analyst Estimates:** FactSet Estimates API. EPS estimates (FY1, FY2) with full point-in-time revision history. Primary input for analyst revision momentum signal.
- **Point-in-Time Fundamentals:** FactSet Fundamentals with as-reported flags for factor residual construction.
- **Earnings Dates:** FactSet calendar for event risk overlay.
- **API:** FactSet API v3 with Python SDK. Authenticate via `FACTSET_API_KEY` environment variable.

### 5.2 Data Source Abstraction (Critical)

Data access from Refinitiv and FactSet is assumed to expire at or before May 2027 (MBA graduation). The data layer MUST be built with clean abstractions enabling migration to alternative sources without touching signal code.

**Interface contracts:**

```python
# src/data/interfaces.py
class PriceDataClient(Protocol):
    def get_daily_ohlcv(tickers, start, end) -> DataFrame
    def get_index_constituents(index, date) -> List[str]
    def get_corporate_actions(tickers, start, end) -> DataFrame

class EstimateDataClient(Protocol):
    def get_eps_estimates_history(ticker, start, end) -> DataFrame
    def get_revision_history(ticker, start, end) -> DataFrame

class FundamentalsDataClient(Protocol):
    def get_point_in_time_fundamentals(tickers, date) -> DataFrame

class CalendarDataClient(Protocol):
    def get_earnings_dates(tickers, start, end) -> DataFrame
```

Signal code references only these interfaces. Concrete implementations (`RefinitivPriceClient`, `FactSetEstimateClient`) live behind them.

**Migration timeline:** Migration to alternative data sources is scheduled for Q1 2027 as a dedicated sprint. Not built in parallel during v1. Candidate replacements identified but not prototyped: Polygon.io or EODHD for prices; Financial Modeling Prep or WRDS (via UNC alumni access if available) for estimates.

**Data archival:** Every daily pull writes to Parquet with date partitioning. By graduation, 13+ months of point-in-time data will be locally archived and cannot be taken away. This archived data becomes the foundation of the post-graduation historical dataset.

### 5.3 Database Architecture

**Primary stack:** ArcticDB + Parquet hybrid.

ArcticDB (the actively maintained successor to the original Arctic library) for live and recent data requiring fast symbol-level queries. Parquet files via `pyarrow` for large historical datasets written once and read many times.

Do not use a general-purpose relational database as the primary store.

**Directory structure:**
```
/data/
  /parquet/
    /prices/          # Daily OHLCV, partitioned by year
    /fundamentals/    # FactSet point-in-time fundamentals
    /estimates/       # FactSet revision history
    /macro/           # VIX, regime inputs
    /constituents/    # Point-in-time Russell 1000 membership
    /calendar/        # Earnings dates
  /arcticdb/          # Live/recent data (2-year rolling)
  /signals/           # Computed signal outputs, date-stamped
  /positions/         # Daily position snapshots
  /logs/              # Pipeline run logs
  /decisions/         # Decision log markdown files
```

**Key principle:** All data writes are append-only and date-stamped. Never overwrite historical data in place.

### 5.4 Data Pipeline Schedule

All times Eastern.

| Job | Frequency | Time | Source | Output |
|---|---|---|---|---|
| Price & volume pull | Daily | 4:30 PM | Refinitiv Datastream | ArcticDB + Parquet |
| Constituent refresh | Weekly (Fri) | 5:00 PM | Refinitiv | Parquet |
| FactSet estimates | Daily | 5:30 PM | FactSet Estimates API | ArcticDB |
| FactSet fundamentals | Weekly (Fri) | 5:30 PM | FactSet | Parquet |
| Earnings calendar | Weekly (Fri) | 5:30 PM | FactSet | Parquet |
| Macro / VIX data | Daily | 5:15 PM | Refinitiv Datastream | Parquet |
| Signal computation | Daily | 6:00 PM | Local pipeline | /signals/ |
| Kill switch evaluation | Daily | 6:15 PM | Local pipeline | /logs/ |
| Order generation | Bi-weekly (Fri) | 6:30 PM | Signal output | /positions/ |
| Schwab order submission | Bi-weekly | MOC or next AM | schwab-py | Schwab API |

---

## 6. Signal Architecture

Two signals in v1. Both computed cross-sectionally across the filtered Russell 1000 universe. Each outputs a z-scored value per stock where positive = long candidate. Signals are validated independently before being combined.

### 6.1 Signal 1: Analyst Revision Momentum

**What it does:** Measures breadth and direction of analyst EPS estimate revisions over trailing 4 weeks. Stocks with improving revision breadth tend to outperform over 2-4 week horizons. Empirically one of the highest-signal metrics at this horizon.

**Implementation:**
1. Pull FY1 EPS estimates from FactSet for all analysts covering each stock
2. Compute revision breadth: `B = (# analysts raising FY1 EPS in trailing 20 trading days - # lowering) / total analysts`
3. Compute revision magnitude: `M = (consensus FY1 EPS today - consensus FY1 EPS 20 days ago) / |consensus 20 days ago|`
4. Combined raw signal: `S = 0.6 * z_score(B) + 0.4 * z_score(M)`, z-scored cross-sectionally within GICS sector
5. Use point-in-time data only. Never use current consensus to evaluate historical periods.

**Data required:** FactSet Estimates API, point-in-time revision history.

**Standalone validation target:** Walk-forward quintile-spread Sharpe ≥ 0.8, quintile monotonicity confirmed.

### 6.2 Signal 2: Factor Residuals (RMT-Cleaned PCA)

**What it does:** Strips common factor exposure from returns using PCA on a noise-cleaned covariance matrix, then identifies stocks whose idiosyncratic residuals exhibit mean reversion.

**Implementation:**
1. Compute sample covariance matrix Σ of daily returns for the universe over rolling 252-day window
2. Apply Random Matrix Theory (Marchenko-Pastur) filter: compute theoretical upper bound of noise eigenvalues `λ_max = σ²(1 + 1/√Q)²` where Q = T/N. Discard eigenvectors with eigenvalues below this threshold.
3. Reconstruct cleaned covariance matrix using only signal eigenvalues/vectors
4. Run PCA on cleaned matrix. Retain top K factors explaining 60% of variance (typically 5-15 factors)
5. Compute residuals: `ε_t = r_t - β * F_t`
6. Signal value = negative z-score of 20-day rolling mean of residuals divided by rolling std. Positive residual mean → weak signal. Negative residual mean → strong signal.

**Libraries:** `numpy`, `sklearn.decomposition.PCA`.

**Data required:** Refinitiv adjusted daily close prices.

**Standalone validation target:** Walk-forward quintile-spread Sharpe ≥ 0.6, quintile monotonicity confirmed.

### 6.3 Signal Correlation Guardrail

Before combining the two signals in the ensemble, verify rolling 63-day correlation of signal z-scores is below 0.5. If above 0.5, signals are capturing related alpha and the ensemble is effectively single-signal. Document correlation in every weekly review.

---

## 7. Regime Conditioning

### 7.1 VIX Threshold Filter

Simple VIX-level regime filter replaces the HMM approach from v1.0. Three regimes:

| Regime | VIX Level | Signal Weight | Gross Exposure |
|---|---|---|---|
| Normal | < 22 | 1.0x | 95-100% |
| Elevated | 22-30 | 0.7x | 75% |
| Stress | > 30 | 0.4x (no new entries) | 60% |

VIX level is read daily at 4:30 PM from Refinitiv. Regime transitions apply at the next bi-weekly rebalance unless an exposure reduction is triggered (move to Elevated or Stress), in which case action is taken same-day or next-day.

**Rationale for dropping HMM:** HMM classification on 4 states with correlation/dispersion features adds substantial infrastructure (hmmlearn, monthly re-fits, state probability tracking) for debatable out-of-sample benefit at this scale. VIX thresholds capture most of the regime value with a fraction of the complexity. If post-v1 research demonstrates clear alpha from more sophisticated regime detection, it can be added.

### 7.2 Removed from v1
- HMM regime classification (was Section 7.1 in v1.0)
- Bayesian change point detection (was Section 7.2)
- GARCH / DCC-GARCH volatility forecasting (was Section 7.3)

These were infrastructure for position sizing approaches (vol targeting) and signals (pairs trading) not included in v1. May return in future versions if warranted.

---

## 8. Ensemble Layer

### 8.1 Quintile-Spread Sharpe Weighting

Signal contributions to the final alpha vector are weighted by rolling quintile-spread Sharpe (not Information Coefficient):

1. For each signal, compute rolling 63-day quintile-spread return: sort stocks by signal value each rebalance period, compute return of top quintile minus bottom quintile
2. Compute rolling Sharpe of the quintile spread: `Sharpe_spread = mean(spread_returns) / std(spread_returns) * sqrt(26)` (annualized for bi-weekly observations)
3. Signals with rolling quintile-spread Sharpe < 0.3 have their weight set to zero until Sharpe recovers
4. Active signal weights proportional to `max(Sharpe_spread, 0)` across active signals, normalized to sum to 1

**Rationale:** Information Coefficient measures rank correlation but does not translate directly to portfolio economics. Quintile-spread Sharpe measures exactly the quantity that matters: how much risk-adjusted return the signal generates in a portfolio you could actually build. At two signals, this weighting also provides a cleaner fail-safe: if one signal breaks, its weight goes to zero without requiring cross-signal correlation analysis.

**Re-weight cadence:** Every other Friday after market close, coinciding with the bi-weekly rebalance.

### 8.2 Final Alpha Score Construction

```
alpha_raw[stock] = Σ (weight[signal] * z_score[signal][stock])
alpha_regime[stock] = alpha_raw[stock] * regime_multiplier[current_vix_regime]
alpha_final[stock] = cross_sectional_z_score(alpha_regime)
```

**Portfolio construction:** Select the top 10-15 stocks by `alpha_final`. No shorts. Apply position sizing formula from Section 4.

**Sector cap enforcement:** If selected portfolio violates the 35% single-sector max (Section 9.4), drop the lowest-alpha stock in the overweighted sector and substitute with the next-highest-alpha stock outside that sector. Repeat until compliant.

---

## 9. Risk Management

### 9.1 Position Sizing
See Section 4 for the formula. Rebalance only if a position drifts more than 25% from target weight between scheduled rebalances (turnover minimization).

### 9.2 Market Impact
At Russell 1000 with $50M ADV minimum and $5K-$25K account sizes, maximum position size is approximately 0.02% of ADV. Market impact is negligible. Impact filtering is not active in v1 but the placeholder function remains in the codebase for future scale-up.

### 9.3 Event Risk Overlay

Earnings dates pulled from FactSet weekly.

| Time to earnings | Action |
|---|---|
| Within 5 trading days | Reduce position size by 50%. No new entries in that stock. |
| Within 2 trading days | Close position entirely before earnings. |
| Beyond 15 trading days | No restriction. |

**FOMC overlay:** No action in v1. At 10-15 positions concentrated long, FOMC volatility is a systemic risk the portfolio accepts rather than tries to hedge.

### 9.4 Portfolio-Level Guardrails

| Rule | Threshold | Action |
|---|---|---|
| Single position max | 10% of NAV | Hard cap |
| Single position min | 4% of NAV | Floor (smaller positions dropped) |
| Single sector max | 35% of NAV | Scale back pro-rata at rebalance |
| Gross exposure | 100% cap | Hard cap, no leverage |
| Portfolio drawdown | See Section 4 | Review triggers |

### 9.5 Kill Switches

Automated kill switches halt trading and alert the operator via Pushover/Telegram. Evaluated daily as part of the 6:15 PM pipeline step. Once triggered, no new orders are generated until manual reset with documented decision log entry.

| Kill Switch | Trigger | Action |
|---|---|---|
| Signal performance divergence | Live 30-day quintile-spread Sharpe diverges from backtest by > 1.0 for 30 consecutive days | Halt new entries, alert |
| Turnover spike | Realized 4-week turnover > 2x backtest turnover | Halt, alert, require review |
| Slippage divergence | Realized slippage > 2x modeled slippage over 20 trade rolling window | Halt, alert |
| Data pipeline failure | Any data source returns errors or stale data for 2 consecutive days | Halt order generation, alert |
| Signal NaN rate | > 10% of universe has NaN signal value on any day | Halt, alert, investigate data quality |
| Position count deviation | Live position count differs from target by more than 2 | Alert, require reconciliation |
| OAuth / auth failure | Schwab OAuth refresh fails | Alert immediately, halt order submission |
| Signal correlation breach | Rolling 63-day correlation between signals exceeds 0.7 | Alert, flag for review |

Kill switch state persists across pipeline runs in `/data/logs/kill_switch_state.json`. Operator must explicitly clear a triggered kill switch via command-line tool (`python -m src.risk.kill_switches --clear <switch_name>`) with mandatory decision log entry.

---

## 10. Execution Layer

### 10.1 Broker
**Platform:** Schwab (formerly TD Ameritrade), margin account
**Paper Trading:** ThinkorSwim paperMoney (same codebase, toggled via `PAPER_TRADING` environment variable)

### 10.2 Python Execution Library

Use `schwab-py` for all API interactions. Confirm version and maintenance status before build; if deprecated or unmaintained, evaluate `schwabdev` or direct HTTP integration against Schwab's OAuth endpoints as fallbacks. Document the choice in a decision log entry before Phase 5.

### 10.3 OAuth Robustness Requirements
- Token refresh runs every hour during market hours (9:30 AM - 4:00 PM ET) regardless of API activity
- Token refresh failures trigger immediate Pushover/Telegram alert
- Fallback token-from-file flow with manual re-auth path documented in README
- OAuth failure triggers the "OAuth / auth failure" kill switch automatically

### 10.4 Rate Limit Handling
- All Schwab API calls routed through a centralized client wrapper (`src/execution/schwab_client.py`)
- Exponential backoff on rate limit responses (starting at 2s, capped at 60s)
- Request queue with configurable rate cap (default: 2 requests/second)
- Market data pulls use Refinitiv, not Schwab. Schwab API is used only for: account balance, positions, order submission, order status, and (post-v1) borrow availability when shorting is added.

### 10.5 Order Type & Timing
- **Default order type:** Market-on-Close (MOC) for rebalance trades at Russell 1000 liquidity levels
- **Entry orders:** Limit orders at mid for new positions; convert to MOC if unfilled by 3:45 PM ET
- **Exit orders:** Limit at mid with 2-hour patience window, then MOC
- **Rebalance frequency:** Bi-weekly (every other Friday MOC)
- **Intraweek orders triggered only by:** drawdown guardrail breach, earnings event proximity rule, position drift > 25% from target, or kill switch reset with manual override

### 10.6 Order Generation Workflow

```
6:00 PM (daily) — Signal pipeline runs → produces alpha_final[] vector
6:15 PM — Kill switches evaluated → abort if any triggered
6:20 PM (rebalance Fridays only) — Position target calculator runs → target_positions[]
6:25 PM — Diff target vs current positions → order_list[]
6:30 PM — Event overlay runs → adjust for earnings proximity
6:35 PM — Orders submitted to Schwab API for next-day or MOC execution
6:40 PM — Order confirmation logged, decision log entry appended
```

---

## 11. Backtesting Framework

### 11.1 Walk-Forward Validation

Never use k-fold or random splits on financial time series.

- **Training window:** 3 years (expanding)
- **Test window:** 6 months (out-of-sample)
- **Gap:** 1 month between training end and test start
- **Minimum periods:** At least 4 walk-forward periods before trusting aggregate metrics

### 11.2 Backtest Realism Requirements

All backtests must incorporate:
- Point-in-time Russell 1000 constituents (no survivorship bias)
- Point-in-time fundamental data with FactSet as-reported flags
- Realistic slippage: 3 bps per trade for Russell 1000 names (conservative for the $50M ADV universe)
- Spread cost: modeled from historical bid-ask where available, default 2 bps
- Commissions: $0 (Schwab post-2019)
- No look-ahead: all computations use only data available as of the signal date
- Never use future-known corporate actions to backfill historical returns
- Version control tag on every backtest run: git commit SHA + data snapshot ID + parameter hash stored in backtest output metadata

### 11.3 Primary Evaluation Metrics

| Metric | Target | Reject If |
|---|---|---|
| Annualized return (net of costs) | Beats SPY | Underperforms SPY by > 3% annualized |
| Sharpe ratio | ≥ 1.0 | < 0.7 |
| Max drawdown | ≤ 25% | > 35% |
| Quintile-spread Sharpe (each signal) | ≥ 0.8 (Signal 1), ≥ 0.6 (Signal 2) | < 0.5 |
| Quintile monotonicity | D1 < D2 < ... < D10 directionally | Non-monotonic middle deciles |
| Turnover (annualized) | ≤ 400% | > 600% |
| Beta to SPY | 0.7 - 1.1 | Outside range |
| Alpha vs SPY | > 0 | < 0 |
| Turnover-adjusted information ratio | Monitored | — |

### 11.4 Robustness Testing

Before paper trading deployment, the strategy must pass all of the following:

**Parameter sensitivity:** Shift each parameter (position count, revision window length, factor retention count, VIX thresholds, rebalance frequency) by ±20%. Strategy Sharpe must remain above 0.7 across all perturbations.

**Subset stability:** Re-run backtest excluding (a) top 3 contributing stocks, (b) any single GICS sector, (c) most recent 12 months. Strategy Sharpe must remain above 0.6 in all cases.

**Cost stress test:** Double modeled slippage and spread costs. Strategy must still beat SPY.

**Monte Carlo bootstrap:** Block bootstrap (20-day blocks) of historical returns 1,000 times. Report 5th and 95th percentile Sharpe. 5th percentile must be above 0.3.

**Multiple testing correction:** Document every strategy variant tested during development in the decision log. Apply a 30-50% haircut to reported Sharpe when projecting backtest to expected live performance. If backtest Sharpe minus haircut is below 1.0, strategy is not deployable.

### 11.5 Signal Decay Monitoring

Compute each signal's quintile-spread Sharpe on 1-month, 3-month, and 6-month rolling windows. Flag any signal where 3-month spread Sharpe has decayed by more than 40% relative to 6-month. Flagged signals trigger a review cycle before the next bi-weekly reweight.

---

## 12. Infrastructure & Environment

### 12.1 Language & Runtime
- **Language:** Python 3.11+
- **Package manager:** `pip` with pinned `requirements.txt`
- **Virtual environment:** Required (`venv` or `conda`)

### 12.2 Core Library Stack

```
# Data & compute
numpy>=1.26
pandas>=2.1
scipy>=1.11
pyarrow>=14.0          # Parquet I/O
arcticdb>=4.0          # Time-series store (successor to Arctic)

# Statistical models
statsmodels>=0.14
scikit-learn>=1.3      # PCA

# Data APIs
refinitiv-data>=1.5
fds.sdk.utils>=0.0.10

# Execution
schwab-py>=1.0         # Verify current maintenance status before build

# Utilities
loguru>=0.7
python-dotenv>=1.0
pytest>=7.4
httpx>=0.25            # For Pushover/Telegram alerts
```

**Removed from v1 stack (vs v1.0 spec):** `arch` (GARCH), `hmmlearn` (HMM), `pykalman` (Kalman), `ruptures` (change point), `copulas`, `pyinform` (transfer entropy), `transformers` and `torch` (NLP). These belong to signals and methodologies not included in v1.

**Note on `schwab-py`:** The Schwab API has been a moving target since the TDA sunset in 2024. Before starting Phase 5, verify `schwab-py` maintenance status, OAuth flow reliability, and rate limit behavior. If the library is deprecated or unreliable, evaluate `schwabdev` or a direct httpx-based OAuth client as alternatives. Document the choice in a decision log entry.

### 12.3 Environment Variables

Store all credentials in a `.env` file. Never commit to version control. Add `.env` to `.gitignore`.

```
REFINITIV_APP_KEY=...
FACTSET_API_KEY=...
SCHWAB_API_KEY=...
SCHWAB_APP_SECRET=...
SCHWAB_REDIRECT_URI=...
SCHWAB_PAPER_ACCOUNT_ID=...
SCHWAB_LIVE_ACCOUNT_ID=...
PAPER_TRADING=true       # Explicit false required to touch live capital
DATA_DIR=/data
LOG_DIR=/data/logs
PUSHOVER_TOKEN=...
PUSHOVER_USER=...
```

### 12.4 Project Directory Structure

```
/quant-alpha/
  /data/                       # All data (gitignored)
    /parquet/
    /arcticdb/
    /signals/
    /positions/
    /logs/
    /decisions/
  /src/
    /data/
      interfaces.py             # PriceDataClient, EstimateDataClient, etc.
      refinitiv_client.py       # Refinitiv implementation
      factset_client.py         # FactSet implementation
      pipeline.py               # Daily data pull orchestration
    /signals/
      revision_momentum.py      # Signal 1
      factor_residuals.py       # Signal 2
    /regime/
      vix_filter.py             # VIX threshold regime classification
    /ensemble/
      quintile_spread_weighting.py
    /risk/
      position_sizing.py
      event_overlay.py
      guardrails.py
      kill_switches.py
    /execution/
      schwab_client.py          # OAuth + rate-limited wrapper
      order_generator.py
      order_submission.py
      alerts.py                 # Pushover/Telegram notifications
    /backtest/
      engine.py                 # Walk-forward runner
      metrics.py                # Quintile spread, Sharpe, drawdown, beta
      robustness.py             # Sensitivity, subset, cost stress, bootstrap
      signal_decay.py
  /notebooks/                   # Exploratory only, never production
  /tests/                       # pytest suite
  /decisions/                   # Decision log (markdown per decision)
  main.py                       # Daily production entry point
  requirements.txt
  .env                          # Gitignored
  .gitignore
  README.md
  CLAUDE.md                     # This file
```

### 12.5 Cloud Compute

**v1 production host:** Hetzner Cloud CX22 (~$5/month). 2 vCPU, 4GB RAM, Ubuntu 22.04 LTS. Runs daily pipeline, ArcticDB instance, signal computation, order submission.

**Backtest compute:** Ephemeral AWS EC2 c5.2xlarge spun up on-demand for full walk-forward runs. Shut down when job completes. Expected cost: $2-3 per full backtest run, $20-30 total for initial v1 validation, $10-15/quarter ongoing.

**Scheduling:** `systemd` timers on the Hetzner instance (not cron — better logging and dependency management).

**Backup:** Weekly Hetzner snapshots. Monthly download of full `/data` directory to local machine (`/Users/stephensopp/Desktop/Claude/quant-alpha-backups/`) as off-cloud backup. Critical for the graduation data cliff: archived Refinitiv and FactSet data must be retrievable independent of any cloud provider.

**Alerts:** Pushover (primary) for kill switch triggers and OAuth failures. Telegram (secondary) for daily pipeline success confirmation.

**Migration path:** At $25K+ account size or if Hetzner operational issues arise, migrate to AWS Lightsail 2GB ($12/month) for ecosystem consistency with planned future infrastructure.

**Do not run production on a local machine.** Power outages, Wi-Fi hiccups, and OS updates are strategy-threatening risks at any capital level.

---

## 13. Phased Build Roadmap

### Phase 1: Foundation & Data Layer
**Goal:** Clean data abstraction with Refinitiv and FactSet implementations tested and running reliably.

1. Project directory structure, venv, pinned requirements
2. Data interfaces defined in `src/data/interfaces.py`
3. Refinitiv client implementation (prices, constituents, corporate actions, VIX)
4. FactSet client implementation (estimates, fundamentals, earnings calendar)
5. ArcticDB + Parquet storage layer
6. Daily data pipeline on Hetzner with systemd timer
7. Unit tests on data clients, integration tests on pipeline
8. Pushover/Telegram alert integration

**Exit criteria:** 30 consecutive days of zero-failure daily data pulls. Data archival verified. Alerts functional.

### Phase 2: Signal 1 (Revision Momentum)
**Goal:** Revision momentum signal validated independently out-of-sample.

1. Implement signal computation
2. Walk-forward backtest on 5 years of data
3. Quintile monotonicity check
4. Robustness testing (parameter sensitivity, subset stability, cost stress, bootstrap)
5. Decision log entry with full results

**Exit criteria:** Walk-forward quintile-spread Sharpe ≥ 0.8, monotonic quintiles, all robustness tests pass.

### Phase 3: Signal 2 (Factor Residuals)
**Goal:** Factor residuals signal validated independently out-of-sample.

1. Implement RMT filter + PCA decomposition
2. Residual signal computation
3. Walk-forward backtest
4. Robustness testing
5. Signal correlation check vs Signal 1 (must be < 0.5)
6. Decision log entry

**Exit criteria:** Walk-forward quintile-spread Sharpe ≥ 0.6, monotonic quintiles, correlation with Signal 1 < 0.5, robustness tests pass.

### Phase 4: Ensemble, Regime, Risk Layer
**Goal:** Full strategy logic operational in backtest with all protections active.

1. VIX regime filter
2. Quintile-spread Sharpe ensemble weighting
3. Position sizing and portfolio construction
4. Event overlay (earnings)
5. Portfolio guardrails
6. Kill switch logic with test harness
7. Full combined backtest with all robustness tests

**Exit criteria:** Full strategy beats SPY on backtest with Sharpe ≥ 1.0 post-30% haircut, all robustness tests pass, all kill switches unit-tested.

### Phase 5: Execution Integration & Paper Trading
**Goal:** Paper trading live on ThinkorSwim paperMoney for minimum 3 months, passes all Section 2 criteria.

1. Verify `schwab-py` status and select execution library (decision log entry)
2. Schwab client with robust OAuth and rate limiting
3. Order generator and submission layer
4. Alert system (Pushover + Telegram)
5. Kill switch enforcement in production
6. Deploy to Hetzner with `PAPER_TRADING=true`
7. Monitor daily. Review weekly. Document in decision log.

**Exit criteria:** 3 months minimum paper trading with all Section 2 paper trading criteria met.

### Phase 6: Live Deployment
**Goal:** $5,000 live capital deployed with ongoing monitoring.

1. Set `PAPER_TRADING=false`
2. Fund Schwab margin account with $5,000
3. Deploy strategy to live
4. Weekly review cadence; monthly signal decay review; quarterly full robustness re-test
5. Document all decisions in decision log

### Out of Scope for This Document
- Scale-up to $25K+ capital (future revision)
- Addition of third signal (future revision after v1 validation)
- Short-side / market-neutral construction (future revision)
- Post-graduation data source migration (scheduled Q1 2027, separate project)

---

## 14. AI Agent Operating Guide

This project is built solo with AI assistance (primarily Claude Opus 4.7 for architecture and review, Claude Sonnet 4.6 for parallel sub-agent work, via Claude Code). The following rules govern how agents are used to preserve code quality and prevent silent bugs in a codebase handling real capital.

### 14.1 Parallelizable Work (Sub-agents Allowed)

The following tasks are well-suited to parallel sub-agents given clear specifications:
- Independent data client implementations (Refinitiv, FactSet) once interfaces are defined
- Independent signal implementations behind established interface contracts
- Test case generation against documented specifications
- Documentation maintenance (docstrings, README updates)
- Routine code refactoring with explicit targets

Parallel sub-agents must:
- Work only behind defined interfaces
- Include unit tests that pass before task completion
- Follow all conventions documented in this file
- Never touch files under `/src/execution/` or `/src/risk/kill_switches.py`

### 14.2 Single-Threaded Work (Human + Primary Agent Only)

The following must be handled in the main development conversation with full strategy context:
- Architectural decisions (data layer design, ensemble methodology)
- Signal research and validation methodology
- Any code under `/src/execution/` (order generation, submission, OAuth)
- Kill switch logic and risk guardrails
- Backtest framework and robustness testing design
- Any change to `CLAUDE.md` or decision log structure
- Any decision about live capital deployment

### 14.3 Review Requirements

Every file committed to main must be read line-by-line by the human operator before merge. Budget review time at 2-3x generation time. Code that has not been understood is technical debt that becomes dangerous when something breaks at 7 PM on a Thursday.

A dedicated review agent (separate Claude Code session with a review-focused system prompt) must scan every signal or data layer change for:
- Lookahead bias (any use of future data to make past decisions)
- Survivorship bias (use of current universe composition for historical dates)
- As-reported vs as-revised data handling
- Hardcoded credentials or API keys
- Silent NaN handling that masks data quality issues
- Missing point-in-time guards

Execution layer changes require explicit human review with no agent review shortcut. Branch protection on main for paths under `/src/execution/` and `/src/risk/kill_switches.py` enforced via Git hooks.

### 14.4 Decision Log Convention

Every architectural or methodology decision gets a markdown file in `/decisions/` named `YYYY-MM-DD-short-description.md`. Template:

```
# Decision: [Title]
Date: YYYY-MM-DD
Status: Accepted | Superseded | Deprecated
Context: [What problem required a decision]
Options considered: [At least 2-3 alternatives]
Decision: [What was chosen]
Consequences: [What this enables, what it rules out, what risks it introduces]
```

This prevents re-opening decided questions and provides context when returning to the codebase months later or when debugging unexpected behavior.

### 14.5 Consistency Requirements

All agent-generated code must follow these conventions. These are enforced via linting, not optional style:

- **Naming:** `snake_case` for functions and variables, `PascalCase` for classes, `SCREAMING_SNAKE` for module-level constants
- **Logging:** `loguru` only. No `print()` statements in `/src/`. Log levels: DEBUG for dev, INFO for pipeline milestones, WARNING for recoverable issues, ERROR for failures, CRITICAL for kill-switch-worthy events
- **Error handling:** No bare `except:` clauses. All exceptions logged with context. Data pipeline errors trigger appropriate kill switch.
- **Docstrings:** Google style. Required on every public function in `/src/`.
- **Type hints:** Required on all function signatures in `/src/`. `mypy` runs in CI.
- **Testing:** `pytest`. Minimum 80% coverage on `/src/signals/`, `/src/risk/`, `/src/execution/`.

### 14.6 Model Selection Guidance

- **Claude Opus 4.7:** Architecture, signal research, execution code, adversarial review, any change to this file, any decision about live capital
- **Claude Sonnet 4.6:** Parallel sub-agents on bounded tasks, routine code generation, test generation, documentation updates
- **Claude Haiku:** Not appropriate for any work in this project. The cost of a subtle bug far exceeds token savings.

### 14.7 Human Bottleneck on Live Capital

No agent ever submits a commit that touches execution code without explicit human review. The operator is the final gate between the codebase and the brokerage account. This is a non-negotiable invariant.

---

## 15. Key Principles for All AI Assistants & Developers Working on This Project

1. **Never use as-revised data in backtests.** Always use FactSet point-in-time as-reported flags. Violating this silently inflates backtest performance in ways that are hard to detect.
2. **Always use walk-forward validation.** Never use k-fold or random splits on financial time series.
3. **Survivorship bias is the default enemy.** Every backtest must use point-in-time Russell 1000 constituents from Refinitiv. Using current constituents invalidates the backtest entirely.
4. **Credentials are never hardcoded.** All API keys come from environment variables via `python-dotenv`. Add `.env` to `.gitignore` before the first commit.
5. **`PAPER_TRADING=true` is the default.** The flag must be explicitly set to `false` to touch live capital. Any code change that touches the execution layer must be tested in paper mode first.
6. **Signals are validated independently before combination.** Do not add a signal to the ensemble until its standalone walk-forward quintile-spread Sharpe has been measured and documented.
7. **Signal decay is monitored continuously.** A signal that was valid 12 months ago may be arbitraged out. Decay monitoring is not optional.
8. **Position sizing always goes through the formula in Section 4.** Never size positions by intuition or ad hoc reasoning.
9. **All data writes are append-only.** Never overwrite historical data. Date-stamp all signal outputs and position snapshots.
10. **The entry point is `main.py`.** All production runs originate from this file. Notebooks are for exploration only and must never be run in production.
11. **Data source abstraction is mandatory.** Refinitiv and FactSet access expires around graduation. Signal code references only interfaces from `src/data/interfaces.py`, never concrete client implementations.
12. **Every decision goes in the decision log.** Future-you will not remember why you chose Arctic over ArcticDB, or why the VIX threshold is 22 and not 20. Write it down at the time of the decision.
13. **Kill switches are not optional.** If a kill switch triggers, trading halts until the operator explicitly clears it with a decision log entry. No automatic resets.
14. **When in doubt between simpler and more complex, choose simpler.** Complexity compounds debug time geometrically. Every added component in a solo quant project is a future 7 PM Thursday debugging session.
15. **Apply the Sharpe haircut.** Reported backtest Sharpe gets a 30-50% haircut before being used for live deployment decisions. Anything less is fooling yourself.
