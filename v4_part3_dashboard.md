## Layer 3: Netlify Dashboard

### 3.1 Tech Stack

- Framework: React (Vite)
- Styling: Tailwind CSS
- Charts: Recharts
- Data: Supabase JS client (real-time subscriptions for live updates)
- Deployment: Netlify (auto-deploy from GitHub)

### 3.2 Supabase Connection (Dashboard)

The dashboard uses the Supabase anon key (read-only via RLS policies). Use a SINGLE Supabase client instance across the entire app to avoid burning through connection limits.

**IMPORTANT: Supabase Pro has generous Realtime limits but connections are still finite.** The dashboard must:
- Use ONE `createClient()` call, shared across all components
- Subscribe to only the tables needed for the current view (unsubscribe when navigating away)
- Avoid opening excessive subscriptions from multiple tabs

```javascript
// dashboard/src/lib/supabase.js
import { createClient } from '@supabase/supabase-js'

// SINGLE instance — do not create additional clients anywhere
const supabase = createClient(
    import.meta.env.VITE_SUPABASE_URL,
    import.meta.env.VITE_SUPABASE_ANON_KEY
)

export default supabase
```

**Enable Realtime in Supabase dashboard for tables:** positions, signals, daily_summary, circuit_breaker_events, system_health_log.

### 3.3 Real-time Subscriptions

```javascript
// Subscribe to position changes for live console
const positionsChannel = supabase
    .channel('positions-changes')
    .on('postgres_changes', {
        event: '*',
        schema: 'public',
        table: 'positions'
    }, (payload) => {
        // Update local state
    })
    .subscribe()

// Subscribe to new signals for live feed
const signalsChannel = supabase
    .channel('signals-feed')
    .on('postgres_changes', {
        event: 'INSERT',
        schema: 'public',
        table: 'signals'
    }, (payload) => {
        // Prepend to signals feed
    })
    .subscribe()

// IMPORTANT: Unsubscribe when component unmounts
// supabase.removeChannel(positionsChannel)
```

### 3.4 Dashboard Views

#### View 1: Live Trading Console (Default View)

The primary monitoring screen.

**Top Bar: System Status**
- Engine mode indicator (DETECTION [00Z/06Z/12Z/18Z] / TRADE BURST [run] / MONITORING / OFFLINE)
- Service health dots (green/yellow/red for: Kalshi, Open-Meteo, NWS, Supabase)
- Last model detection time and which run (e.g., "12Z detected 4:47 PM CT")
- Next detection window countdown
- Current date and time (CT)
- Paper trading badge (prominent, until live)
- **Circuit Breaker Reset Button** (red, with confirmation dialog, only visible when circuit breaker is active)

**Circuit Breaker Reset Component:**
```
When circuit breaker is active:
  - Show red banner: "CIRCUIT BREAKER ACTIVE: {reason} — Trading halted"
  - Show "Reset Circuit Breaker" button
  - On click: show confirmation dialog:
    "Are you sure you want to reset the circuit breaker and resume trading?
     Daily PnL at trip: ${amount}
     Reason: {reason}
     [Cancel] [Confirm Reset]"
  - On confirm: call supabase.rpc('reset_circuit_breaker')
  - On success: hide banner, update status indicator
```

**Portfolio Summary Cards (Row of 5)**
- Today's Gross PnL (before fees, smaller font)
- Total Fees Paid Today
- Net PnL (gross - fees, GREEN/RED large font — this is the hero number)
- Unrealized PnL (across all open positions, fee-adjusted)
- Win Rate Today (wins / total settled)

**Open Positions Table**

Sortable, real-time updating table. ALL of these columns must be present:

| Column | Description |
|--------|------------|
| City | City name |
| Settlement Date | Date the contract settles |
| Bracket | e.g., ">75 deg F" |
| **Direction** | **YES or NO (color coded: YES=green, NO=red)** |
| Entry Price | Price paid per contract |
| Current Price | Live market price |
| Unrealized PnL | Fee-adjusted, color coded green/red |
| Entry Edge | Net edge at time of entry |
| Current Edge | Net edge now, with arrow showing direction vs entry |
| Confidence | Confidence score at entry |
| Time to Settlement | Countdown (hours:minutes) |
| Status | HOLD / EXIT PENDING / exit reason |

Row highlighting: green tint if in profit, red tint if in loss, yellow if exit condition approaching.

**Today's Closed Positions Table**

Same columns as open positions, plus:

| Column | Description |
|--------|------------|
| Exit Price | Price received on exit |
| Exit Reason | PROFIT_TARGET, FORECAST_DRIFT, SETTLEMENT, etc. |
| Realized PnL | Fee-adjusted final PnL, color coded |
| Outcome | WON / LOST (for settled positions) |

Sortable by PnL, exit reason, city, direction.

**Recent Signals Feed**

Rolling feed of the last 20 signals (all >= 8% net edge), showing:
- Timestamp
- City + Bracket
- **Direction selected (YES/NO)**
- Net edge detected (and gross edge in smaller text)
- Action taken (ENTER / SKIP with reason)
- Threshold flags (which levels it cleared)

#### View 2: Market Scanner

Grid view of all 16 cities x all open settlement dates.

**Each cell shows:**
- City name
- Current ensemble mean forecast
- Current bracket with highest edge (e.g., "56-57°F")
- **Best direction (YES/NO) and its net edge**
- Ensemble spread (confidence indicator)
- Mini sparkline of edge over last 6 hours

Color coding: bright green = high edge opportunity, yellow = moderate, gray = no edge, red = position open and drifting against.

Clicking a cell opens a detail panel with:
- Full ensemble distribution histogram (51 members)
- Bracket thresholds overlaid
- NWS point forecast comparison
- Market price history for BOTH YES and NO sides
- Position history for this city + date (showing direction taken)

#### View 3: Performance Analytics (BI Dashboard)

**Section A: PnL Analysis**
- Cumulative Net PnL line chart (day over day), with gross PnL and fees as separate lines
- PnL by city (bar chart, sortable)
- PnL by bracket type (edge brackets vs range brackets, by strike_type)
- **PnL by direction (YES vs NO — are NO contracts more profitable?)**
- PnL by settlement date distance (same-day vs next-day vs day+2)
- PnL by time of entry (which hours produce best trades)
- PnL by exit reason (which exit types are most/least profitable)
- **Fees as percentage of gross PnL over time (are fees eating the edge?)**

**Section B: Calibration**
- Calibration curve: predicted probability (x-axis, bucketed 0-10%, 10-20%, etc.) vs actual outcome frequency (y-axis). Perfect calibration = diagonal line.
- Brier score over time (line chart, lower is better)
- Reliability diagram with confidence intervals
- Overconfidence/underconfidence analysis by city
- **Calibration split by direction (YES vs NO)**

**Section C: Edge Analysis**
- Edge at entry vs realized PnL scatter plot (does bigger edge = bigger profit?)
- Edge distribution histogram (how often do you find 10%, 15%, 20%+ edges?)
- **Gross edge vs net edge comparison (how much are fees costing per trade?)**
- Market reprice timing: after each GFS model release (00Z, 06Z, 12Z, 18Z), how quickly do Kalshi prices adjust? (line chart of average edge decay over minutes post-release)
- Edge by time of day (heatmap: hour vs edge size)
- **Edge by GFS model run (do 12Z or 18Z trades perform better than 00Z or 06Z?)**

**Section D: Ensemble Intelligence**
- Ensemble member accuracy ranking (bar chart: which of the 51 members has lowest MAE)
- Ensemble member accuracy by city (some members may be better for coastal vs inland)
- Ensemble spread vs forecast accuracy (scatter: does tighter spread actually predict better outcomes?)
- Ensemble mean error distribution by city (histogram: systematic over/under prediction?)

**Section E: Risk Metrics**
- Maximum drawdown (peak-to-trough PnL)
- Sharpe-like ratio (daily PnL mean / daily PnL std dev)
- Win rate over time (rolling 7-day, 30-day)
- **Win rate by direction (YES vs NO)**
- Circuit breaker events timeline
- Capital utilization (what percent of daily budget is being deployed)
- **System health timeline (when were services degraded?)**

---

## Deployment

| Component | Platform | Service Type | Trigger |
|-----------|----------|--------------|---------|
| Python Engine | Railway Pro | Worker (always-on) | GitHub push to main |
| Health Check | Railway Pro | Same worker, secondary thread | Always running |
| Database | Supabase Pro | Managed Postgres | SQL migrations |
| Dashboard | Netlify | Static site (React/Vite) | GitHub push to main (auto-build) |

### Health Check Endpoint

Runs on a secondary thread within the Railway worker. Binds to the PORT env var. Includes 24-hour error history.

```python
from flask import Flask, jsonify
import threading, time, os

health_app = Flask(__name__)

@health_app.route('/health')
def health():
    summary = system_health.get_health_summary()
    return jsonify({
        'status': 'healthy' if summary['all_critical_healthy'] else 'degraded',
        'engine_mode': current_engine_mode,    # 'DETECTION', 'TRADE_BURST', 'MONITORING', 'OFFLINE'
        'detection_window': current_detection_window,  # '00Z', '06Z', '12Z', '18Z', or None
        'last_model_detection': last_model_detection_time,  # When new data was last detected
        'last_poll_time': last_poll_timestamp,
        'open_positions': open_position_count,
        'circuit_breaker': circuit_breaker_active,
        'daily_pnl': daily_net_pnl,
        'services': summary['services'],
        'errors_last_24h': summary['errors_last_24h'],
        'last_error_time': summary['last_error_time'],
        'uptime_seconds': time.time() - start_time,
    })

def start_health_server():
    port = int(os.environ.get('PORT', 8080))
    threading.Thread(
        target=lambda: health_app.run(host='0.0.0.0', port=port),
        daemon=True
    ).start()
```

Point UptimeRobot (free tier) at the health endpoint. Alert conditions:
- Health check fails (service down)
- `last_poll_time` stale beyond expected interval for current mode
- `engine_mode` stuck in DETECTION for > 3 hours (Open-Meteo not updating)
- `errors_last_24h` exceeds threshold (e.g., > 20)
- `circuit_breaker` is active

### API Rate Limiting and Retry Logic

All API calls use exponential backoff with jitter:

```python
import time, random

def api_call_with_retry(fn, max_retries=3, base_delay=1.0):
    for attempt in range(max_retries):
        try:
            response = fn()
            if hasattr(response, 'status_code') and response.status_code == 429:
                delay = base_delay * (2 ** attempt) + random.uniform(0, 1)
                log.warning(f"Rate limited, backing off {delay:.1f}s (attempt {attempt+1})")
                time.sleep(delay)
                continue
            if hasattr(response, 'status_code') and response.status_code >= 500:
                delay = base_delay * (2 ** attempt) + random.uniform(0, 1)
                log.warning(f"Server error {response.status_code}, retrying in {delay:.1f}s")
                time.sleep(delay)
                continue
            return response
        except Exception as e:
            if attempt == max_retries - 1:
                log.error(f"API call failed after {max_retries} attempts: {e}")
                raise
            delay = base_delay * (2 ** attempt) + random.uniform(0, 1)
            log.warning(f"API error, retrying in {delay:.1f}s: {e}")
            time.sleep(delay)
```

**Per-API rate considerations:**

| API | Rate Limit | Strategy |
|-----|-----------|----------|
| Open-Meteo | 10,000/day free tier | Batched: 1 call per poll. Detection: ~300 calls/day (4 windows × ~75 polls). Burst: ~20/day. Monitoring: ~50/day. Total ~370/day, well under limit. |
| NWS | Reasonable use, requires User-Agent | Space requests 100ms apart. If down, skip sanity check (not critical path). |
| Kalshi | Check current docs | Respect limits. Prioritize open position data over new market scanning if rate limited. |
| Supabase | Generous on Pro plan | Batch signal inserts. Use upserts for position updates. |

### Logging Strategy

Dual logging: stdout for Railway (real-time debugging) and Supabase for permanent analytics.

```python
import logging, json

class JSONFormatter(logging.Formatter):
    def format(self, record):
        log_data = {
            'timestamp': self.formatTime(record),
            'level': record.levelname,
            'module': record.module,
            'message': record.getMessage(),
        }
        if hasattr(record, 'extra_data'):
            log_data.update(record.extra_data)
        return json.dumps(log_data)

handler = logging.StreamHandler()  # stdout -> Railway logs
handler.setFormatter(JSONFormatter())
logger = logging.getLogger('weather_trader')
logger.addHandler(handler)
logger.setLevel(logging.INFO)
```

---

## System Configuration (Environment Variables)

```
# Kalshi API
KALSHI_API_KEY=
KALSHI_API_SECRET=
KALSHI_BASE_URL=https://api.elections.kalshi.com
KALSHI_FEE_MULTIPLIER=0.07

# Supabase
SUPABASE_URL=
SUPABASE_ANON_KEY=
SUPABASE_SERVICE_KEY=

# Open-Meteo (no key needed)
OPEN_METEO_ENSEMBLE_URL=https://ensemble-api.open-meteo.com/v1/ensemble

# NWS API (no key needed, but requires User-Agent)
NWS_API_BASE=https://api.weather.gov
NWS_USER_AGENT=(WeatherTrader, your-email@example.com)

# Trading Parameters
EDGE_THRESHOLD=0.15
SIGNAL_LOG_THRESHOLD=0.08
DAILY_EXPOSURE_MAX=25.00
PER_POSITION_MAX=10.00
PER_CITY_MAX=15.00
KELLY_FRACTION=0.25
CONFIDENCE_MIN=0.50
MIN_POSITION_SIZE=1.00

# State Machine: Model-Release-Aware Scheduling
DETECTION_POLL_INTERVAL=120              # 2 min: how often to check for new model data during detection windows
TRADE_BURST_INTERVAL=180                 # 3 min: polling interval during trade burst mode
TRADE_BURST_DURATION=900                 # 15 min: how long trade burst mode lasts after detection
MONITORING_INTERVAL_STANDARD=900         # 15 min: monitoring interval between detection windows
MONITORING_INTERVAL_TIGHT=300            # 5 min: monitoring interval when position is near threshold
NEAR_THRESHOLD_DISTANCE=3.0             # Degrees F: triggers tight monitoring for exit management
MARKET_HOURS_START=03:00                 # Starts at 3 AM CT to catch 00Z detection window
MARKET_HOURS_END=23:30                   # Ends at 11:30 PM CT to catch end of 18Z window
SETTLEMENT_CHECK_TIME=07:00

# Circuit Breaker
CIRCUIT_DAILY_LOSS_LIMIT=15.00
CIRCUIT_CONSECUTIVE_LOSS_LIMIT=5

# Railway
PORT=8080
HEALTH_CHECK_ENABLED=true
HEALTH_STALE_THRESHOLD_MONITORING=1200   # 20 min: alert if no monitoring poll in 20 min
HEALTH_STALE_THRESHOLD_DETECTION=300     # 5 min: alert if detection poll stalls during window

# System
TIMEZONE=America/Chicago
IS_PAPER_TRADING=true
LOG_LEVEL=INFO

# Data Retention (days) — Supabase Pro: relaxed windows
SIGNALS_FULL_RETENTION=180
SIGNALS_DELETE_AFTER=365
SNAPSHOTS_FULL_RETENTION=90
SNAPSHOTS_DELETE_AFTER=365
HEALTH_LOG_RETENTION=90
```

All env vars must be set in Railway dashboard for the Python engine, and in Netlify dashboard (VITE_ prefixed) for the frontend.

---

## Phase 2 (Future)

Items deferred from initial build:

1. **Cross-market correlation matrix** — Identify correlated city pairs and adjust Kelly sizing to account for portfolio correlation
2. **Recalibration triggers** — Automated detection of systematic probability bias with rules for when to adjust the model
3. **Ensemble member weighting** — Weight ensemble members by historical accuracy rather than treating all 51 equally
4. **Multi-model ensembles** — Add ECMWF, NAM, HRRR models alongside GFS for improved probability estimates
5. **Automated Brier-based threshold tuning** — Use calibration data to dynamically adjust EDGE_THRESHOLD
6. **Brave Search integration** — Monitor severe weather alerts and unusual conditions that ensemble models might miss (tropical storms, heat domes, cold fronts)
7. **NOMADS direct ingestion** — Bypass Open-Meteo entirely by pulling GFS ensemble data directly from NOAA's NOMADS servers in GRIB2 format. Eliminates 15-60 minute propagation delay. Requires cfgrib/xarray for parsing. Ultimate speed advantage over anyone using third-party APIs.

---

## Appendix A: GFS Model Release Schedule and Detection Windows

| Run | Init (UTC) | Data Available (approx CT) | Detection Window (CT) | Trading Impact |
|-----|-----------|---------------------------|----------------------|----------------|
| 00Z | 00:00 UTC | ~3:30-5:30 AM CT | 3:00 AM - 6:00 AM | Pre-market prep. Sets up morning trading positions. |
| 06Z | 06:00 UTC | ~9:30-11:00 AM CT | 9:00 AM - 11:30 AM | Mid-morning update. Catches shifts from overnight models. |
| 12Z | 12:00 UTC | ~3:30-5:00 PM CT | 3:00 PM - 5:30 PM | **Prime edge window.** Fresh afternoon data, market often lags. |
| 18Z | 18:00 UTC | ~9:30-11:00 PM CT | 9:00 PM - 11:30 PM | Last chance. Final model update before overnight. |

The system enters DETECTION mode 30 minutes before the earliest expected data arrival. It polls Open-Meteo every 2 minutes, comparing ensemble hashes to detect new data. The moment new data lands, it transitions to TRADE BURST mode for 15 minutes of aggressive analysis and trading. Between windows, it runs in lightweight MONITORING mode (exit checks only).

## Appendix B: Agent Instructions

This spec is designed for implementation by an AI coding agent (Kimi K2.5 via OpenRouter). When handing this spec to the agent:

1. **Build order:** Migrations first (Layer 2), then Python engine (Layer 1), then dashboard (Layer 3). Each layer should be testable independently.
2. **Do not deviate from the schema.** Table names, column names, types, and constraints are specified exactly. Do not rename or restructure.
3. **Do not deviate from the repo structure.** File paths are specified. Create files in the locations shown.
4. **Use the exact Python dependencies** listed in requirements.txt. Do not add unnecessary packages.
5. **All trading logic must be implemented as specified.** The probability calculation, confidence weighting, direction selection, fee calculation, Kelly sizing, entry conditions, exit conditions, and circuit breaker logic are defined with exact thresholds and formulas. Implement them as written.
6. **All edge values throughout the system are NET (fee-adjusted).** The EDGE_THRESHOLD, all comparisons, all logging, and all dashboard displays use net edge. Gross edge is logged for analytics but never used for trade decisions.
7. **Paper trading mode must be the default.** The IS_PAPER_TRADING flag must be true by default. When true, no real orders are placed on Kalshi. Simulated fills use the market mid price for the selected direction.
8. **Every function must have error handling.** No bare except clauses. Log the specific error and the context (which city, which market, which position).
9. **Test each module.** Write basic tests for probability.py, confidence.py, direction.py, fees.py, sizing.py, entry.py, exit.py, settlement.py, and PnL calculations using the test files specified in the repo structure.
10. **Verify Kalshi fee structure** using Brave Search before implementing fees.py. The KALSHI_FEE_MULTIPLIER may have changed. Confirm by calling GET /series/KXHIGHNY and checking the `fee_type` and `fee_multiplier` fields. The spec assumes quadratic taker fees: `ceil(0.07 * C * P * (1-P))` with no settlement fee (settling at $1.00 or $0.00 triggers fee = $0.00 because P*(1-P) = 0 at both extremes). Maker fees are `ceil(0.0175 * C * P * (1-P))` but we use market orders = taker. If the fee_multiplier differs from 0.07, update the KALSHI_FEE_MULTIPLIER env var. ALL PnL functions use the same fee model.
11. **Direction (YES/NO) must be prominently displayed** in every position table, signal feed, and trade log throughout the dashboard. It is the most fundamental attribute of any position.
12. **Market validation is mandatory.** Every market discovered from Kalshi must pass validate_market() before processing. Never assume market data formats are stable — Kalshi may add new cities, bracket types, or contract structures at any time. Log and skip unrecognized markets, do not crash.
13. **The engine is a state machine, not a timer.** New signal detection and trade entries ONLY happen during TRADE BURST mode (triggered by new model data detection). MONITORING mode ONLY checks exit conditions on existing positions. Never run signal detection during monitoring mode — the forecast data hasn't changed. This is the core architectural principle of the system.
14. **Ensemble change detection must be reliable.** The hash comparison in detect_new_model_data() is the trigger for all trading activity. If it false-positives (detects change when there is none), you get unnecessary burst cycles. If it false-negatives (misses real changes), you miss trading windows entirely. Test this function thoroughly. Use hash(tuple(round(m, 2) for m in members)) to avoid floating point noise triggering false detections.
