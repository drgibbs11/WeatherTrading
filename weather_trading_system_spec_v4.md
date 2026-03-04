# Weather Trading System v4 — Full Specification

## System Overview

An automated weather prediction trading system for Kalshi temperature markets. The system exploits the lag between NWS/GFS forecast model updates and market price adjustments by continuously monitoring forecasts across all open settlement dates, managing a portfolio of active positions with dynamic entry/exit logic, and sizing positions using Kelly-lite methodology.

### Architecture

Three distinct layers with clean separation of concerns:

1. **Python Engine** (Railway Worker, Pro plan) — Forecast ingestion, probability calculation, trade execution, position management
2. **Supabase** (Pro plan) — Relational data layer for markets, positions, forecasts, settlements, and analytics
3. **Netlify Dashboard** (Static site) — Real-time monitoring, position management, and BI-style performance analytics

### Tech Stack

| Component | Technology | Notes |
|-----------|-----------|-------|
| Trading engine | Python 3.11+ | Long-running worker process on Railway Pro |
| Database | Supabase (Postgres) | Pro plan — 8GB storage, daily backups, generous Realtime |
| Dashboard | React (Vite) + Tailwind + Recharts | Deployed on Netlify, auto-build from GitHub |
| AI Agent (build tool) | Kimi K2.5 / Kimi 2.5 Thinking via OpenRouter | Used to build this system from this spec |
| Search (agent tool) | Brave Search Pro | Available to agent during build for API docs, debugging |

### Repository Structure

```
weather-trader/
├── README.md
├── requirements.txt
├── .env.example
├── railway.toml
├── Procfile
│
├── src/
│   ├── __init__.py
│   ├── main.py                    # Entry point: startup sequence + poll loop
│   ├── config.py                  # Load env vars, define constants, validate config
│   ├── health.py                  # Health check HTTP server (secondary thread)
│   │
│   ├── data/
│   │   ├── __init__.py
│   │   ├── ensemble.py            # Open-Meteo ensemble API client (batch + single)
│   │   ├── nws.py                 # NWS API client (point forecasts)
│   │   ├── kalshi.py              # Kalshi API client (markets, orders, positions)
│   │   ├── settlement.py          # IEM CLI report fetching and parsing
│   │   └── stations.py            # Station mappings and lookups
│   │
│   ├── engine/
│   │   ├── __init__.py
│   │   ├── scheduler.py           # Model-release-aware state machine (DETECTION/BURST/MONITORING)
│   │   ├── detection.py           # New data detection: compare ensemble hashes
│   │   ├── probability.py         # Ensemble CDF calculation
│   │   ├── confidence.py          # Confidence weighting from ensemble spread
│   │   ├── fees.py                # Kalshi fee calculation and net edge adjustment
│   │   ├── direction.py           # YES/NO direction selection per bracket
│   │   ├── sizing.py              # Kelly-lite position sizing
│   │   ├── entry.py               # Entry condition evaluation
│   │   ├── exit.py                # Exit condition evaluation (all 5 types)
│   │   ├── rebalance.py           # Portfolio rebalancing / opportunity cost
│   │   └── circuit_breaker.py     # Circuit breaker logic
│   │
│   ├── db/
│   │   ├── __init__.py
│   │   ├── client.py              # Supabase client singleton
│   │   ├── positions.py           # Position CRUD operations
│   │   ├── signals.py             # Signal logging operations
│   │   ├── markets.py             # Market discovery and tracking
│   │   ├── snapshots.py           # Forecast snapshot storage
│   │   ├── daily_summary.py       # Daily aggregation operations
│   │   └── cleanup.py             # Data retention / pruning (batched, Supabase Pro)
│   │
│   └── utils/
│       ├── __init__.py
│       ├── retry.py               # Exponential backoff retry wrapper
│       ├── logging.py             # Structured JSON logging
│       └── time_helpers.py        # CT timezone helpers, settlement time calcs, model release schedule
│
├── migrations/
│   ├── 001_create_stations.sql
│   ├── 002_create_markets.sql
│   ├── 003_create_positions.sql
│   ├── 004_create_signals.sql
│   ├── 005_create_forecast_snapshots.sql
│   ├── 006_create_ensemble_member_performance.sql
│   ├── 007_create_daily_summary.sql
│   ├── 008_create_circuit_breaker_events.sql
│   ├── 009_create_system_health_log.sql
│   ├── 010_seed_stations.sql
│   ├── 011_create_rpc_functions.sql
│   └── 012_create_rls_policies.sql
│
├── dashboard/
│   ├── package.json
│   ├── vite.config.js
│   ├── netlify.toml
│   ├── tailwind.config.js
│   ├── src/
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   ├── lib/
│   │   │   └── supabase.js        # Single Supabase client instance (connection pooled)
│   │   ├── views/
│   │   │   ├── LiveConsole.jsx     # View 1: Live trading console
│   │   │   ├── MarketScanner.jsx   # View 2: Market scanner grid
│   │   │   └── Analytics.jsx       # View 3: BI performance dashboard
│   │   └── components/
│   │       ├── SystemStatus.jsx
│   │       ├── PortfolioCards.jsx
│   │       ├── PositionsTable.jsx
│   │       ├── SignalsFeed.jsx
│   │       ├── CityCell.jsx
│   │       ├── EnsembleHistogram.jsx
│   │       ├── CalibrationChart.jsx
│   │       ├── PnlCharts.jsx
│   │       └── CircuitBreakerReset.jsx   # Manual reset button with confirmation
│   └── public/
│
└── tests/
    ├── test_probability.py
    ├── test_confidence.py
    ├── test_direction.py
    ├── test_fees.py
    ├── test_sizing.py
    ├── test_entry.py
    ├── test_exit.py
    ├── test_settlement.py
    ├── test_pnl.py
    ├── test_detection.py          # Ensemble hash change detection
    └── test_scheduler.py          # State machine mode transitions
```

### Python Dependencies (requirements.txt)

```
# API clients
requests>=2.31.0
websockets>=12.0

# Supabase
supabase>=2.0.0

# Health check server
flask>=3.0.0

# Data processing
numpy>=1.26.0

# Timezone handling
pytz>=2024.1

# Logging
python-json-logger>=2.0.0

# Environment
python-dotenv>=1.0.0
```

### Railway Configuration

**railway.toml:**
```toml
[build]
builder = "nixpacks"

[deploy]
startCommand = "python -m src.main"
restartPolicyType = "ON_FAILURE"
restartPolicyMaxRetries = 5
```

**Service type: Worker.** The Python engine is a long-running poll loop, not an HTTP server. However, the health check endpoint runs on a secondary thread and binds to the PORT env var that Railway provides. This allows Railway to detect the service is alive while the primary thread runs the trading loop.

**Railway Pro plan** ensures the worker never sleeps due to inactivity. Confirm in Railway settings that the service is set to "always on" and not subject to idle timeouts.

---

## Layer 2: Supabase Database Schema

### 2.0 Migration Strategy

Migrations are plain SQL files in the `migrations/` directory, numbered sequentially. Run them against Supabase using the Supabase CLI or the SQL Editor in the Supabase dashboard.

```bash
# To run migrations via Supabase CLI:
supabase db push

# Or run each file manually in the Supabase SQL Editor in order:
# 001 through 012, sequentially
```

The seed file (010) must be run after all table creation scripts. RPC functions (011) and RLS policies (012) come last.

### 2.1 Table: stations

```sql
CREATE TABLE stations (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    city TEXT NOT NULL UNIQUE,
    icao_code TEXT NOT NULL,
    cli_code TEXT NOT NULL,
    latitude DECIMAL(8,4) NOT NULL,
    longitude DECIMAL(8,4) NOT NULL,
    verification_source TEXT NOT NULL,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMPTZ DEFAULT now()
);

CREATE INDEX idx_stations_city ON stations(city);
CREATE INDEX idx_stations_active ON stations(is_active) WHERE is_active = true;
```

### 2.2 Table: markets

```sql
CREATE TABLE markets (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    kalshi_ticker TEXT NOT NULL UNIQUE,
    city TEXT NOT NULL REFERENCES stations(city),
    settlement_date DATE NOT NULL,
    strike_type TEXT NOT NULL CHECK (strike_type IN ('greater', 'less', 'between')),
    floor_strike DECIMAL(5,1),    -- NULL for "less" brackets (open-ended lower)
    cap_strike DECIMAL(5,1),      -- NULL for "greater" brackets (open-ended upper)
    market_status TEXT NOT NULL DEFAULT 'open' CHECK (market_status IN ('open', 'closed', 'settled')),
    settlement_result BOOLEAN,
    actual_high_temp DECIMAL(5,1),
    discovered_at TIMESTAMPTZ DEFAULT now(),
    settled_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ DEFAULT now(),
    updated_at TIMESTAMPTZ DEFAULT now()
);

CREATE INDEX idx_markets_status ON markets(market_status);
CREATE INDEX idx_markets_city_date ON markets(city, settlement_date);
CREATE INDEX idx_markets_settlement ON markets(settlement_date) WHERE market_status = 'open';
```

### 2.3 Table: positions

```sql
CREATE TABLE positions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    market_id UUID NOT NULL REFERENCES markets(id),
    city TEXT NOT NULL,
    settlement_date DATE NOT NULL,
    strike_type TEXT NOT NULL CHECK (strike_type IN ('greater', 'less', 'between')),
    floor_strike DECIMAL(5,1),    -- NULL for "less" brackets
    cap_strike DECIMAL(5,1),      -- NULL for "greater" brackets
    direction TEXT NOT NULL CHECK (direction IN ('YES', 'NO')),

    -- Entry data
    entry_price DECIMAL(4,3) NOT NULL,
    entry_probability DECIMAL(4,3) NOT NULL,
    entry_edge DECIMAL(4,3) NOT NULL,          -- NET edge (fee-adjusted) at entry
    entry_confidence DECIMAL(3,2) NOT NULL,
    entry_ensemble_std DECIMAL(5,2) NOT NULL,
    entry_nws_forecast DECIMAL(5,1),
    contracts INTEGER NOT NULL,
    capital_at_risk DECIMAL(8,2) NOT NULL,
    entry_time TIMESTAMPTZ NOT NULL DEFAULT now(),

    -- Current state (updated each poll)
    current_price DECIMAL(4,3),
    current_probability DECIMAL(4,3),
    current_edge DECIMAL(4,3),                 -- Current NET edge
    unrealized_pnl DECIMAL(8,2),               -- Fee-adjusted unrealized PnL
    last_updated TIMESTAMPTZ,

    -- Exit data (filled on close)
    exit_price DECIMAL(4,3),
    exit_probability DECIMAL(4,3),
    exit_time TIMESTAMPTZ,
    exit_reason TEXT CHECK (exit_reason IN (
        'PROFIT_TARGET', 'FORECAST_DRIFT', 'EDGE_EVAPORATED',
        'TIME_DECAY_EXIT', 'OPPORTUNITY_COST_REBALANCE',
        'CIRCUIT_BREAKER', 'MARKET_CLOSE', 'SETTLEMENT', 'MANUAL'
    )),
    realized_pnl DECIMAL(8,2),                 -- Fee-adjusted realized PnL

    -- Settlement
    outcome TEXT CHECK (outcome IN ('WON', 'LOST', 'PENDING')),
    actual_high_temp DECIMAL(5,1),

    status TEXT NOT NULL DEFAULT 'OPEN' CHECK (status IN ('OPEN', 'CLOSED', 'SETTLED')),
    is_paper BOOLEAN NOT NULL DEFAULT true,

    created_at TIMESTAMPTZ DEFAULT now(),
    updated_at TIMESTAMPTZ DEFAULT now()
);

-- Partial unique index: prevent duplicate OPEN positions only.
-- Uses kalshi_ticker as the unique bracket identifier (already encodes city+date+bracket).
CREATE UNIQUE INDEX idx_positions_no_duplicate_open
    ON positions(city, settlement_date, strike_type, floor_strike, cap_strike, direction)
    WHERE status = 'OPEN';

CREATE INDEX idx_positions_status ON positions(status);
CREATE INDEX idx_positions_open ON positions(status) WHERE status = 'OPEN';
CREATE INDEX idx_positions_city ON positions(city, settlement_date);
CREATE INDEX idx_positions_settlement ON positions(settlement_date, status);
```

### 2.4 Table: signals

```sql
CREATE TABLE signals (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    timestamp TIMESTAMPTZ NOT NULL DEFAULT now(),
    city TEXT NOT NULL,
    settlement_date DATE NOT NULL,
    strike_type TEXT NOT NULL,
    floor_strike DECIMAL(5,1),
    cap_strike DECIMAL(5,1),
    direction_selected TEXT CHECK (direction_selected IN ('YES', 'NO')),

    -- Forecast data
    ensemble_mean DECIMAL(5,2) NOT NULL,
    ensemble_std DECIMAL(5,2) NOT NULL,
    ensemble_min DECIMAL(5,1) NOT NULL,
    ensemble_max DECIMAL(5,1) NOT NULL,
    ensemble_members JSONB,                    -- Nullable: cleaned up after retention period
    true_probability DECIMAL(4,3) NOT NULL,
    confidence DECIMAL(3,2) NOT NULL,

    -- NWS sanity check
    nws_forecast DECIMAL(5,1),
    nws_divergence DECIMAL(5,2),
    nws_divergence_flag BOOLEAN,               -- NULL if NWS unavailable (not false)

    -- Market data (both sides)
    market_yes_price DECIMAL(4,3),
    market_no_price DECIMAL(4,3),
    market_volume_24h INTEGER,

    -- Edge (all values are NET / fee-adjusted)
    gross_edge DECIMAL(4,3) NOT NULL,
    net_edge DECIMAL(4,3) NOT NULL,
    fee_per_contract DECIMAL(4,4),

    -- Threshold flags (based on NET edge)
    clears_8pct BOOLEAN NOT NULL,
    clears_10pct BOOLEAN NOT NULL,
    clears_12pct BOOLEAN NOT NULL,
    clears_15pct BOOLEAN NOT NULL,
    clears_20pct BOOLEAN NOT NULL,

    -- Action
    action_taken TEXT NOT NULL CHECK (action_taken IN ('ENTER', 'EXIT', 'SKIP', 'HOLD')),
    skip_reason TEXT,
    position_id UUID REFERENCES positions(id),
    model_run TEXT,                             -- Which GFS run: '00Z', '06Z', '12Z', '18Z'
    engine_mode TEXT,                           -- 'TRADE_BURST' or 'MONITORING'

    created_at TIMESTAMPTZ DEFAULT now()
);

CREATE INDEX idx_signals_timestamp ON signals(timestamp);
CREATE INDEX idx_signals_city_date ON signals(city, settlement_date);
CREATE INDEX idx_signals_edge ON signals(net_edge DESC);
CREATE INDEX idx_signals_action ON signals(action_taken);
```

### 2.5 Table: forecast_snapshots

```sql
CREATE TABLE forecast_snapshots (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    timestamp TIMESTAMPTZ NOT NULL DEFAULT now(),
    city TEXT NOT NULL,
    target_date DATE NOT NULL,

    ensemble_members JSONB,                    -- Nullable: cleaned up after retention period
    ensemble_mean DECIMAL(5,2) NOT NULL,
    ensemble_std DECIMAL(5,2) NOT NULL,
    ensemble_min DECIMAL(5,1) NOT NULL,
    ensemble_max DECIMAL(5,1) NOT NULL,

    nws_forecast DECIMAL(5,1),
    hours_to_settlement DECIMAL(5,1),

    -- Backfilled after settlement
    actual_high DECIMAL(5,1),
    forecast_error DECIMAL(5,2),

    created_at TIMESTAMPTZ DEFAULT now()
);

CREATE INDEX idx_snapshots_city_date ON forecast_snapshots(city, target_date);
CREATE INDEX idx_snapshots_timestamp ON forecast_snapshots(timestamp);
```

### 2.6 Table: ensemble_member_performance

```sql
CREATE TABLE ensemble_member_performance (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    city TEXT NOT NULL,
    settlement_date DATE NOT NULL,
    member_index INTEGER NOT NULL CHECK (member_index >= 0 AND member_index <= 50),
    member_forecast DECIMAL(5,1) NOT NULL,
    actual_high DECIMAL(5,1) NOT NULL,
    absolute_error DECIMAL(5,2) NOT NULL,
    created_at TIMESTAMPTZ DEFAULT now()
);

CREATE INDEX idx_member_perf_member ON ensemble_member_performance(member_index);
CREATE INDEX idx_member_perf_city ON ensemble_member_performance(city);
```

### 2.7 Table: daily_summary

```sql
CREATE TABLE daily_summary (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    date DATE NOT NULL UNIQUE,

    positions_opened INTEGER DEFAULT 0,
    positions_closed INTEGER DEFAULT 0,
    positions_settled INTEGER DEFAULT 0,
    wins INTEGER DEFAULT 0,
    losses INTEGER DEFAULT 0,

    gross_pnl DECIMAL(8,2) DEFAULT 0,          -- PnL before fees
    total_fees DECIMAL(8,2) DEFAULT 0,          -- Total fees paid (entry + exit/settlement)
    net_pnl DECIMAL(8,2) DEFAULT 0,             -- gross_pnl - total_fees (the number that matters)
    unrealized_pnl DECIMAL(8,2) DEFAULT 0,
    total_capital_deployed DECIMAL(8,2) DEFAULT 0,

    total_signals INTEGER DEFAULT 0,
    signals_traded INTEGER DEFAULT 0,
    avg_net_edge_at_entry DECIMAL(4,3),
    avg_confidence_at_entry DECIMAL(3,2),

    brier_score DECIMAL(6,4),

    created_at TIMESTAMPTZ DEFAULT now(),
    updated_at TIMESTAMPTZ DEFAULT now()
);

CREATE INDEX idx_daily_summary_date ON daily_summary(date DESC);
```

### 2.8 Table: circuit_breaker_events

```sql
CREATE TABLE circuit_breaker_events (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    triggered_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    reason TEXT NOT NULL,
    daily_pnl_at_trigger DECIMAL(8,2),
    consecutive_losses_at_trigger INTEGER,
    reset_at TIMESTAMPTZ,
    reset_by TEXT,
    created_at TIMESTAMPTZ DEFAULT now()
);
```

### 2.9 Table: system_health_log

```sql
CREATE TABLE system_health_log (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    timestamp TIMESTAMPTZ NOT NULL DEFAULT now(),
    service TEXT NOT NULL CHECK (service IN ('supabase', 'kalshi', 'open_meteo', 'nws', 'iem')),
    status TEXT NOT NULL CHECK (status IN ('healthy', 'degraded', 'down')),
    error_message TEXT,
    response_time_ms INTEGER,
    created_at TIMESTAMPTZ DEFAULT now()
);

CREATE INDEX idx_health_log_timestamp ON system_health_log(timestamp);
CREATE INDEX idx_health_log_service ON system_health_log(service, timestamp);
```

### 2.10 RPC Functions (011_create_rpc_functions.sql)

```sql
-- Auto-update updated_at timestamp on row modification
CREATE OR REPLACE FUNCTION update_updated_at()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = now();
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- Apply trigger to tables with updated_at column
CREATE TRIGGER set_updated_at_positions
    BEFORE UPDATE ON positions
    FOR EACH ROW EXECUTE FUNCTION update_updated_at();

CREATE TRIGGER set_updated_at_markets
    BEFORE UPDATE ON markets
    FOR EACH ROW EXECUTE FUNCTION update_updated_at();

CREATE TRIGGER set_updated_at_daily_summary
    BEFORE UPDATE ON daily_summary
    FOR EACH ROW EXECUTE FUNCTION update_updated_at();


-- Circuit breaker reset (called from dashboard)
CREATE OR REPLACE FUNCTION reset_circuit_breaker()
RETURNS void AS $$
BEGIN
    UPDATE circuit_breaker_events
    SET reset_at = now(), reset_by = 'dashboard'
    WHERE reset_at IS NULL
    AND triggered_at >= (now() AT TIME ZONE 'America/Chicago')::date;
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;

-- Grant execute to anon role (for dashboard usage)
GRANT EXECUTE ON FUNCTION reset_circuit_breaker() TO anon;


-- Batched cleanup: null out ensemble_members in signals after retention period
CREATE OR REPLACE FUNCTION cleanup_signals_ensemble(cutoff_date TIMESTAMPTZ, batch_size INTEGER DEFAULT 500)
RETURNS INTEGER AS $$
DECLARE
    rows_updated INTEGER;
BEGIN
    WITH batch AS (
        SELECT id FROM signals
        WHERE timestamp < cutoff_date
        AND ensemble_members IS NOT NULL
        LIMIT batch_size
    )
    UPDATE signals SET ensemble_members = NULL
    WHERE id IN (SELECT id FROM batch);

    GET DIAGNOSTICS rows_updated = ROW_COUNT;
    RETURN rows_updated;
END;
$$ LANGUAGE plpgsql;


-- Batched cleanup: null out ensemble_members in forecast_snapshots
CREATE OR REPLACE FUNCTION cleanup_snapshots_ensemble(cutoff_date TIMESTAMPTZ, batch_size INTEGER DEFAULT 500)
RETURNS INTEGER AS $$
DECLARE
    rows_updated INTEGER;
BEGIN
    WITH batch AS (
        SELECT id FROM forecast_snapshots
        WHERE timestamp < cutoff_date
        AND ensemble_members IS NOT NULL
        LIMIT batch_size
    )
    UPDATE forecast_snapshots SET ensemble_members = NULL
    WHERE id IN (SELECT id FROM batch);

    GET DIAGNOSTICS rows_updated = ROW_COUNT;
    RETURN rows_updated;
END;
$$ LANGUAGE plpgsql;
```

### 2.11 RLS Policies (012_create_rls_policies.sql)

```sql
-- Enable RLS on all tables
ALTER TABLE stations ENABLE ROW LEVEL SECURITY;
ALTER TABLE markets ENABLE ROW LEVEL SECURITY;
ALTER TABLE positions ENABLE ROW LEVEL SECURITY;
ALTER TABLE signals ENABLE ROW LEVEL SECURITY;
ALTER TABLE forecast_snapshots ENABLE ROW LEVEL SECURITY;
ALTER TABLE ensemble_member_performance ENABLE ROW LEVEL SECURITY;
ALTER TABLE daily_summary ENABLE ROW LEVEL SECURITY;
ALTER TABLE circuit_breaker_events ENABLE ROW LEVEL SECURITY;
ALTER TABLE system_health_log ENABLE ROW LEVEL SECURITY;

-- Read-only policies for anon (dashboard reads via anon key)
CREATE POLICY "anon_read_stations" ON stations FOR SELECT TO anon USING (true);
CREATE POLICY "anon_read_markets" ON markets FOR SELECT TO anon USING (true);
CREATE POLICY "anon_read_positions" ON positions FOR SELECT TO anon USING (true);
CREATE POLICY "anon_read_signals" ON signals FOR SELECT TO anon USING (true);
CREATE POLICY "anon_read_snapshots" ON forecast_snapshots FOR SELECT TO anon USING (true);
CREATE POLICY "anon_read_ensemble" ON ensemble_member_performance FOR SELECT TO anon USING (true);
CREATE POLICY "anon_read_daily" ON daily_summary FOR SELECT TO anon USING (true);
CREATE POLICY "anon_read_circuit" ON circuit_breaker_events FOR SELECT TO anon USING (true);
CREATE POLICY "anon_read_health" ON system_health_log FOR SELECT TO anon USING (true);

-- Note: The Python engine uses the service_role key which bypasses RLS for all writes.
-- The dashboard uses anon key which is read-only (plus the reset_circuit_breaker RPC).
```

### 2.12 Supabase Pro: Data Retention Policy

Supabase Pro provides 8GB storage, 250GB bandwidth, and daily backups. Implement a nightly cleanup job with **batched operations** to maintain good data hygiene:

```python
def run_data_cleanup():
    """
    Run nightly. Processes in batches to avoid heavy DB operations.

    Retention policy (Supabase Pro — relaxed windows):
    - signals: Keep full data for 180 days, then drop ensemble_members JSONB.
      Delete rows older than 365 days.
    - forecast_snapshots: Keep full data for 90 days, then drop ensemble_members.
      Delete rows older than 365 days.
    - ensemble_member_performance: Keep indefinitely (small rows, key for Phase 2).
    - system_health_log: Delete rows older than 90 days.
    - daily_summary: Keep indefinitely (one row per day, tiny).
    - positions: Keep indefinitely (core analytics data).
    """
    now = datetime.utcnow()
    BATCH_SIZE = 500

    # Signals: null out ensemble_members after 180 days (batched)
    cutoff_180d = (now - timedelta(days=180)).isoformat()
    while True:
        result = db.rpc('cleanup_signals_ensemble', {
            'cutoff_date': cutoff_180d,
            'batch_size': BATCH_SIZE
        }).execute()
        rows_updated = result.data
        if rows_updated < BATCH_SIZE:
            break
        time.sleep(0.5)  # Brief pause between batches

    # Signals: delete rows older than 365 days (batched)
    cutoff_365d = (now - timedelta(days=365)).isoformat()
    db.table('signals').delete().lt('timestamp', cutoff_365d).execute()

    # Forecast snapshots: null out ensemble_members after 90 days (batched)
    cutoff_90d = (now - timedelta(days=90)).isoformat()
    while True:
        result = db.rpc('cleanup_snapshots_ensemble', {
            'cutoff_date': cutoff_90d,
            'batch_size': BATCH_SIZE
        }).execute()
        rows_updated = result.data
        if rows_updated < BATCH_SIZE:
            break
        time.sleep(0.5)

    # Forecast snapshots: delete older than 365 days
    db.table('forecast_snapshots').delete().lt('timestamp', cutoff_365d).execute()

    # System health log: delete older than 90 days
    db.table('system_health_log').delete().lt('timestamp', cutoff_90d).execute()

    log.info("Data cleanup complete.")
```

### 2.13 Seed Data: Station Mappings (010_seed_stations.sql)

```sql
INSERT INTO stations (city, icao_code, cli_code, latitude, longitude, verification_source) VALUES
    ('NYC',           'KNYC', 'NYC', 40.7829, -73.9654, 'Kalshi PDF + Reddit'),
    ('Chicago',       'KMDW', 'MDW', 41.7868, -87.7522, 'IEM verified'),
    ('Miami',         'KMIA', 'MIA', 25.7959, -80.2870, 'Kalshi PDF'),
    ('Denver',        'KDEN', 'DEN', 39.8561, -104.6737, 'Kalshi PDF'),
    ('Houston',       'KHOU', 'HOU', 29.6454, -95.2789, 'Kalshi PDF'),
    ('Austin',        'KAUS', 'AUS', 30.1944, -97.6700, 'IEM verified'),
    ('Philadelphia',  'KPHL', 'PHL', 39.8721, -75.2411, 'IEM verified'),
    ('DC',            'KDCA', 'DCA', 38.8512, -77.0402, 'IEM verified'),
    ('Los Angeles',   'KLAX', 'LAX', 33.9425, -118.4081, 'Kalshi PDF'),
    ('Seattle',       'KSEA', 'SEA', 47.4502, -122.3088, 'IEM verified'),
    ('Dallas',        'KDFW', 'DFW', 32.8998, -97.0403, 'IEM verified'),
    ('San Francisco', 'KSFO', 'SFO', 37.6213, -122.3790, 'IEM verified'),
    ('Atlanta',       'KATL', 'ATL', 33.6407, -84.4277, 'IEM verified'),
    ('Phoenix',       'KPHX', 'PHX', 33.4373, -112.0078, 'IEM verified'),
    ('Minneapolis',   'KMSP', 'MSP', 44.8848, -93.2223, 'IEM verified'),
    ('Detroit',       'KDTW', 'DTW', 42.2124, -83.3534, 'IEM verified')
ON CONFLICT (city) DO NOTHING;
```

---
## Layer 1: Python Engine

### 1.1 Startup Sequence

Railway redeploys the service on every push to main, which restarts the Python process. The engine MUST be stateless with respect to in-memory data. On startup:

```python
def main():
    """
    Entry point. Reconstruct all state from Supabase, then start polling.
    """
    # 1. Validate configuration
    config = load_and_validate_config()
    # Fail hard if any required env var is missing
    # Do NOT use defaults for API keys or Supabase credentials

    # 2. Test all external connections before entering poll loop
    connection_status = test_connections()

    if not connection_status['supabase']:
        log.critical("Cannot reach Supabase. Aborting startup.")
        sys.exit(1)  # Hard fail: no database = no state

    if not connection_status['kalshi']:
        log.critical("Cannot reach Kalshi API. Aborting startup.")
        sys.exit(1)  # Hard fail: no market data = no trading

    if not connection_status['open_meteo']:
        log.warning("Open-Meteo unreachable at startup. Will retry during poll cycles.")

    if not connection_status['nws']:
        log.warning("NWS unreachable at startup. Will skip sanity checks until available.")

    # 3. Reconstruct state from Supabase
    open_positions = db.positions.get_open()
    circuit_breaker = db.circuit_breaker.get_current_state()
    daily_summary = db.daily_summary.get_or_create(today_ct())

    log.info(f"Startup complete: {len(open_positions)} open positions, "
             f"circuit_breaker={'ACTIVE' if circuit_breaker.is_active else 'OFF'}, "
             f"daily_pnl={daily_summary.net_pnl}")

    # 4. Start health check server on secondary thread
    start_health_server()

    # 5. Enter poll loop
    start_poll_loop(config, open_positions, circuit_breaker, daily_summary)
```

**CRITICAL: All mutable state lives in Supabase.** The worker must be safe to kill and restart at any point without data loss, missed exits, or duplicate trades.

### 1.2 Core Architecture: Model-Release-Aware State Machine

The engine does NOT poll on a dumb timer. Instead, it operates as a state machine synchronized to GFS model release times. New forecast data only enters the system 4 times per day — when GFS ensemble runs complete and propagate to the Open-Meteo API. Between those events, the forecast is stale and the only variable that changes is market price.

The engine has three operating modes:

```
                    ┌──────────────┐
                    │   DETECTION  │ ← Poll Open-Meteo every 2 min
                    │   MODE       │   looking for new model data
                    └──────┬───────┘
                           │ New data detected!
                           ▼
                    ┌──────────────┐
                    │ TRADE BURST  │ ← Full analysis + trade execution
                    │   MODE       │   Re-poll every 3 min for 15 min
                    └──────┬───────┘
                           │ Burst window expires
                           ▼
                    ┌──────────────┐
                    │  MONITORING  │ ← Market prices only, exit checks
                    │   MODE       │   Every 15 min (5 min if near threshold)
                    └──────┬───────┘
                           │ Next detection window opens
                           ▼
                    ┌──────────────┐
                    │   DETECTION  │
                    │   MODE       │
                    └──────────────┘
```

### 1.3 GFS Model Release Windows

GFS runs 4 times daily. Data propagates to Open-Meteo with variable delay (typically 15-60 min after NOAA publishes). Detection windows start 30 minutes before the earliest expected arrival and extend until data is confirmed or the window expires.

| GFS Run | Init (UTC) | Earliest Data (CT) | Detection Window (CT) | Notes |
|---------|-----------|-------------------|----------------------|-------|
| 00Z | 00:00 UTC | ~3:30 AM CT | 3:00 AM - 6:00 AM | Before market opens. Prep for morning trading. |
| 06Z | 06:00 UTC | ~9:30 AM CT | 9:00 AM - 11:30 AM | Mid-morning update. |
| 12Z | 12:00 UTC | ~3:30 PM CT | 3:00 PM - 5:30 PM | **Prime edge window.** Fresh afternoon data, market may lag. |
| 18Z | 18:00 UTC | ~9:30 PM CT | 9:00 PM - 11:30 PM | Last chance before market close. |

### 1.4 Mode 1: Detection Mode

During each detection window, poll Open-Meteo every 2 minutes with a single batched API call for all 16 cities. Compare the returned ensemble data against the last known values to detect when new model data has propagated.

```python
# In-memory cache of last known ensemble data per city per date
# Keyed by (city, settlement_date) -> hash of ensemble members array
last_known_ensemble_hashes = {}

def detect_new_model_data(cities):
    """
    Fetch ensemble data and compare against cached hashes.
    Returns True if ANY city's ensemble data has changed.

    Detection is done by hashing the ensemble member arrays.
    If the hash changes, new model data has arrived.
    """
    batch_response = fetch_ensemble_batch(cities)

    new_data_detected = False
    changed_cities = []

    for city in cities:
        for target_date in batch_response[city]:
            members = batch_response[city][target_date]
            current_hash = hash(tuple(round(m, 2) for m in members))
            cache_key = (city, target_date)

            if cache_key in last_known_ensemble_hashes:
                if current_hash != last_known_ensemble_hashes[cache_key]:
                    new_data_detected = True
                    changed_cities.append(city)

            last_known_ensemble_hashes[cache_key] = current_hash

    if new_data_detected:
        log.info(f"NEW MODEL DATA DETECTED. Changed cities: {changed_cities}")
    else:
        log.debug("Detection poll: no new data yet.")

    return new_data_detected, batch_response


def is_in_detection_window(current_time_ct):
    """
    Check if current time falls within any GFS detection window.
    """
    DETECTION_WINDOWS = [
        (time(3, 0), time(6, 0)),     # 00Z window
        (time(9, 0), time(11, 30)),    # 06Z window
        (time(15, 0), time(17, 30)),   # 12Z window
        (time(21, 0), time(23, 30)),   # 18Z window
    ]

    current = current_time_ct.time() if hasattr(current_time_ct, 'time') else current_time_ct

    for window_start, window_end in DETECTION_WINDOWS:
        if window_start <= current <= window_end:
            return True
    return False


def get_current_detection_window(current_time_ct):
    """
    Return which GFS run we're detecting for, or None if not in a window.
    """
    current = current_time_ct.time() if hasattr(current_time_ct, 'time') else current_time_ct

    WINDOWS = {
        '00Z': (time(3, 0), time(6, 0)),
        '06Z': (time(9, 0), time(11, 30)),
        '12Z': (time(15, 0), time(17, 30)),
        '18Z': (time(21, 0), time(23, 30)),
    }

    for run_name, (start, end) in WINDOWS.items():
        if start <= current <= end:
            return run_name
    return None
```

**Detection mode only runs during detection windows.** Outside these windows, the engine is in monitoring mode. If a detection window closes without detecting new data (Open-Meteo is delayed), the engine logs a warning and continues in monitoring mode with stale data. It does NOT keep hammering Open-Meteo indefinitely.

### 1.5 Mode 2: Trade Burst Mode

The moment new data is detected, the engine immediately transitions to trade burst mode. This is the highest-value window — fresh forecast data that the market hasn't priced in yet.

```
TRADE BURST SEQUENCE (triggered by new data detection):

  1. Use the ensemble data already fetched during detection (don't re-fetch)
  2. Discover all open markets on Kalshi
  2b. Validate discovered markets
  3. For each open market (city + settlement_date + bracket):
     a. Calculate empirical CDF probability from new ensemble
     b. Pull NWS point forecast as sanity check (if NWS available)
     c. Calculate ensemble spread (confidence metric)
     d. Fetch current Kalshi market price and volume for BOTH YES and NO sides
     e. Calculate fee-adjusted net edge for YES direction
     f. Calculate fee-adjusted net edge for NO direction
     g. Select best direction (YES or NO) based on highest net edge
     h. Log the signal (all signals >= 8% net edge)
  4. For each OPEN POSITION:
     a. Recalculate current probability and edge with NEW data
     b. Check exit conditions
     c. Execute exit if conditions met
  5. For new entry candidates:
     a. Filter by all entry conditions (net edge >= 15%, confidence, liquidity, etc.)
     b. Size position using Kelly-lite
     c. Execute entry if all conditions pass
  6. Log all decisions to Supabase
  7. Update daily_summary

  THEN: Continue polling at 3-minute intervals for 15 minutes.
  Each subsequent burst poll:
    - Do NOT re-fetch ensemble (data hasn't changed since detection)
    - DO re-fetch Kalshi market prices (prices are changing as market reacts)
    - Recalculate edge using stored ensemble + fresh market prices
    - Execute any new entries or exits based on updated edge
    - This catches opportunities that appear as the market reprices
```

```python
class TradeBurstState:
    """
    Tracks the state of a trade burst window.
    """
    def __init__(self, detected_at, ensemble_cache, gfs_run):
        self.detected_at = detected_at
        self.ensemble_cache = ensemble_cache  # Normalized: {(city, date): members}
        self.gfs_run = gfs_run                # Which model run: '00Z', '06Z', etc.
        self.burst_end = detected_at + timedelta(seconds=TRADE_BURST_DURATION)
        self.polls_completed = 0

    def is_active(self):
        return datetime.utcnow() < self.burst_end

    def should_poll(self):
        """Check if enough time has passed for next burst poll."""
        elapsed = (datetime.utcnow() - self.detected_at).total_seconds()
        expected_polls = int(elapsed / TRADE_BURST_INTERVAL)
        return expected_polls > self.polls_completed
```

### 1.6 Mode 3: Market Monitoring Mode

Between detection windows, the forecast data is stale. The engine's job shifts to managing existing positions — checking exit conditions based on market price changes.

```
MONITORING CYCLE (every 15 minutes, or 5 minutes for near-threshold positions):

  1. Fetch current Kalshi market prices for all open positions
  2. For each OPEN POSITION:
     a. Calculate unrealized PnL based on current market price
     b. Check exit conditions using STORED probability (from last model run)
        and CURRENT market price
     c. Execute exit if conditions met
  3. Update position records in Supabase (current_price, unrealized_pnl)
  4. Update daily_summary

  DO NOT:
  - Fetch new ensemble data (it hasn't changed)
  - Run signal detection for new entries (no new information to act on)
  - Recalculate probabilities (they're the same as last model run)
```

**Exception: Near-threshold monitoring.** If any open position's city has an ensemble mean within 3°F of a bracket threshold, increase monitoring frequency to every 5 minutes for that position's market price. This is for exit management only — tighter monitoring of market prices when the outcome is uncertain — NOT for new signal detection.

```python
def get_monitoring_interval(open_positions, ensemble_cache):
    """
    Determine monitoring poll interval.
    Default 15 min, but 5 min if any open position's bracket boundary
    is close to the ensemble mean (indicating the outcome is uncertain).
    """
    for pos in open_positions:
        cache_key = (pos['city'], pos['settlement_date'])
        if cache_key in ensemble_cache:
            ensemble_mean = statistics.mean(ensemble_cache[cache_key])
            # Check distance to the NEAREST bracket boundary
            distances = []
            if pos['floor_strike'] is not None:
                distances.append(abs(ensemble_mean - pos['floor_strike']))
            if pos['cap_strike'] is not None:
                distances.append(abs(ensemble_mean - pos['cap_strike']))
            if distances and min(distances) <= 3.0:
                return MONITORING_INTERVAL_TIGHT  # 5 minutes
    return MONITORING_INTERVAL_STANDARD  # 15 minutes
```

### 1.7 Main Loop: State Machine Implementation

```python
def start_poll_loop(config):
    """
    Main event loop. Runs continuously, switching between modes
    based on time and model data detection.
    """
    trade_burst = None  # Active TradeBurstState or None
    ensemble_cache = {}  # Last known ensemble data per (city, date)

    while True:
        now_ct = datetime.now(CT_TIMEZONE)

        # Check if outside market hours
        if not is_market_hours(now_ct):
            # Check for settlement verification at 7 AM CT
            if now_ct.time() >= time(7, 0) and now_ct.time() < time(7, 5):
                run_settlement_verification()
            time.sleep(60)
            continue

        # STATE 1: Trade Burst Mode (highest priority)
        if trade_burst and trade_burst.is_active():
            if trade_burst.should_poll():
                run_burst_poll(
                    ensemble_cache=trade_burst.ensemble_cache,
                    gfs_run=trade_burst.gfs_run
                )
                trade_burst.polls_completed += 1
            time.sleep(10)  # Check burst timing every 10s
            continue

        # Burst just expired — clear it
        if trade_burst and not trade_burst.is_active():
            log.info(f"Trade burst for {trade_burst.gfs_run} complete. "
                     f"{trade_burst.polls_completed} polls executed.")
            trade_burst = None

        # STATE 2: Detection Mode
        if is_in_detection_window(now_ct):
            new_data, batch_response = detect_new_model_data(
                list(STATION_MAPPINGS.keys())
            )

            if new_data:
                gfs_run = get_current_detection_window(now_ct)
                log.info(f"Entering TRADE BURST for {gfs_run} run")

                # Cache the new ensemble data, normalized to (city, date) tuple keys
                # batch_response comes back as {city: {date: members}}
                # Normalize to {(city, date): members} for consistent access everywhere
                ensemble_cache = {}
                for city in batch_response:
                    for target_date in batch_response[city]:
                        ensemble_cache[(city, target_date)] = batch_response[city][target_date]

                # Immediately run first full analysis
                trade_burst = TradeBurstState(
                    detected_at=datetime.utcnow(),
                    ensemble_cache=ensemble_cache,
                    gfs_run=gfs_run
                )
                run_full_analysis_cycle(ensemble_cache, gfs_run)
                trade_burst.polls_completed += 1
                continue

            # No new data yet — wait 2 minutes before next detection poll
            time.sleep(DETECTION_POLL_INTERVAL)
            continue

        # STATE 3: Monitoring Mode (between detection windows)
        open_positions = db.positions.get_open()

        if open_positions:
            interval = get_monitoring_interval(open_positions, ensemble_cache)
            run_monitoring_cycle(open_positions, ensemble_cache)
            time.sleep(interval)
        else:
            # No open positions, nothing to monitor
            time.sleep(MONITORING_INTERVAL_STANDARD)


def run_full_analysis_cycle(ensemble_cache, gfs_run):
    """
    Full signal detection + entry/exit evaluation.
    Only called during TRADE BURST mode with fresh ensemble data.

    ensemble_cache is keyed by (city, settlement_date) tuples.
    """
    # 0. Check system health
    strategy = system_health.get_poll_strategy()
    if not strategy['can_enter_new']:
        log.warning("Cannot enter new trades: critical service(s) down")

    # 1. Discover and validate markets
    markets = kalshi.get_open_markets()
    valid_markets = [m for m in markets if validate_market(m)[0]]

    # 2. For each market: full analysis pipeline
    for market in valid_markets:
        city = extract_city_from_ticker(market['ticker'])
        settlement_date = market['settlement_date']

        members = ensemble_cache.get((city, settlement_date))
        if members is None:
            continue

        # Calculate probability
        true_prob = calculate_probability(
            members, market['strike_type'], market.get('floor_strike'), market.get('cap_strike')
        )

        # Confidence (ensemble spread only, no time-based freshness needed
        # because we KNOW this is fresh data in burst mode)
        confidence = calculate_confidence(members, nws_forecast=get_nws_if_available(city))

        # Direction selection
        direction_result = select_direction(
            true_prob, market['yes_price'], market['no_price']
        )

        # Log signal if edge meets threshold
        if direction_result['net_edge'] >= SIGNAL_LOG_THRESHOLD:
            log_signal(market, direction_result, members, confidence)

        # Evaluate entry
        if (strategy['can_enter_new'] and
            direction_result['direction'] is not None and
            direction_result['net_edge'] >= EDGE_THRESHOLD):
            evaluate_and_execute_entry(market, direction_result, confidence, members)

    # 3. Check exit conditions on all open positions (with fresh data)
    for position in db.positions.get_open():
        check_and_execute_exits(position, ensemble_cache)

    # 4. Update daily summary
    db.daily_summary.update_aggregates(today_ct())


def run_burst_poll(ensemble_cache, gfs_run):
    """
    Burst follow-up poll: re-fetch market prices, recalculate edge,
    execute trades. Does NOT re-fetch ensemble data.

    ensemble_cache is keyed by (city, settlement_date) tuples.
    """
    markets = kalshi.get_open_markets()
    valid_markets = [m for m in markets if validate_market(m)[0]]

    for market in valid_markets:
        city = extract_city_from_ticker(market['ticker'])
        settlement_date = market['settlement_date']

        members = ensemble_cache.get((city, settlement_date))
        if members is None:
            continue

        true_prob = calculate_probability(
            members, market['strike_type'], market.get('floor_strike'), market.get('cap_strike')
        )
        confidence = calculate_confidence(members, nws_forecast=get_nws_if_available(city))
        direction_result = select_direction(
            true_prob, market['yes_price'], market['no_price']
        )

        if direction_result['net_edge'] >= SIGNAL_LOG_THRESHOLD:
            log_signal(market, direction_result, members, confidence)

        if (direction_result['direction'] is not None and
            direction_result['net_edge'] >= EDGE_THRESHOLD):
            evaluate_and_execute_entry(market, direction_result, confidence, members)

    # Check exits with fresh market prices
    for position in db.positions.get_open():
        check_and_execute_exits(position, ensemble_cache)

    db.daily_summary.update_aggregates(today_ct())
    log.info(f"Burst poll complete for {gfs_run}. Watching for market repricing...")


def run_monitoring_cycle(open_positions, ensemble_cache):
    """
    Monitoring mode: only check exit conditions on open positions.
    No new signal detection. No ensemble re-fetch.
    """
    for position in open_positions:
        # Fetch current market price for this position's market
        market_data = kalshi.get_market_price(position['market_id'])
        if market_data is None:
            continue

        # Use CACHED probability from last model run
        cache_key = (position['city'], position['settlement_date'])
        cached_members = ensemble_cache.get(cache_key)

        if cached_members:
            true_prob_for_direction = calculate_probability(
                cached_members, position['strike_type'], position.get('floor_strike'), position.get('cap_strike')
            )
            if position['direction'] == 'NO':
                true_prob_for_direction = 1.0 - true_prob_for_direction
        else:
            # No cached data (e.g., after restart). Use last known from Supabase.
            true_prob_for_direction = position['current_probability']

        current_data = {
            'true_prob_for_direction': true_prob_for_direction,
            'current_market_price': market_data['price'],
        }

        time_to_settlement = calculate_time_to_settlement(position['settlement_date'])
        should_exit, reason = check_exit_conditions(position, current_data, time_to_settlement)

        if should_exit:
            execute_exit(position, market_data['price'], reason)

        # Update position record with current market state
        unrealized = calculate_exit_pnl(position, market_data['price'])
        db.positions.update(position['id'], {
            'current_price': market_data['price'],
            'current_probability': true_prob_for_direction,
            'unrealized_pnl': unrealized,
            'last_updated': datetime.utcnow().isoformat(),
        })

    log.debug(f"Monitoring cycle complete. {len(open_positions)} positions checked.")
```

### 1.8 Forecast Data

#### Primary: Open-Meteo Ensemble API

```
Endpoint: https://ensemble-api.open-meteo.com/v1/ensemble
Parameters:
  - latitude, longitude (per station, comma-separated for batch)
  - models=gfs_seamless
  - daily=temperature_2m_max
  - forecast_days=3
  - temperature_unit=fahrenheit
Returns: 51 ensemble member forecasts per day per location
```

CRITICAL: Verify the date index in the response matches the target settlement date. Index [0] = today, [1] = tomorrow, [2] = day+2. Be aware of UTC/CT boundary issues when polling late at night.

**Batch all 16 cities into a single API call:**

```python
def fetch_ensemble_batch(cities):
    """
    Batch multiple cities into a single Open-Meteo API call.
    Reduces 16 API calls to 1 per cycle.
    """
    lats = ','.join(str(STATION_MAPPINGS[c]['lat']) for c in cities)
    lons = ','.join(str(STATION_MAPPINGS[c]['lon']) for c in cities)

    params = {
        'latitude': lats,
        'longitude': lons,
        'models': 'gfs_seamless',
        'daily': 'temperature_2m_max',
        'forecast_days': 3,
        'temperature_unit': 'fahrenheit',
    }

    response = api_call_with_retry(
        lambda: requests.get(OPEN_METEO_ENSEMBLE_URL, params=params)
    )

    # Response contains array of results, one per location
    return parse_batch_response(response.json(), cities)
```

#### Secondary: NWS API (Sanity Check Only)

```
Endpoint: https://api.weather.gov/gridpoints/{office}/{gridX},{gridY}/forecast
Returns: Point forecast with confidence intervals
```

NWS is NOT used for probability calculation. It serves as a divergence alarm only. If the NWS point forecast diverges from the ensemble mean by more than 4 deg F, flag the signal and reduce confidence weighting. If NWS is unavailable, skip the divergence check and proceed with ensemble data alone (log a warning).

**NWS requires a User-Agent header:**
```python
NWS_HEADERS = {
    'User-Agent': '(WeatherTrader, your-email@example.com)',
    'Accept': 'application/geo+json',
}
```

### 1.9 Probability Calculation (Ensemble Empirical CDF)

Kalshi weather markets use **range brackets**, NOT simple above/below thresholds. Each event
has ~6 mutually exclusive brackets: the middle 4 are typically 2°F wide, with an open-ended
lower edge bracket and an open-ended upper edge bracket.

The Kalshi API provides three fields per market that define the bracket:
- `strike_type`: one of `"greater"`, `"less"`, `"between"` (and possibly `"greater_or_equal"`, `"less_or_equal"`)
- `floor_strike`: numeric lower bound (present for `"between"` and `"greater"`)
- `cap_strike`: numeric upper bound (present for `"between"` and `"less"`)

Example event for NYC on March 5 (forecast high 55°F):
```
Ticker: KXHIGHNY-26MAR05-B53     subtitle: "53° or lower"     strike_type: "less"      floor_strike: null   cap_strike: 53
Ticker: KXHIGHNY-26MAR05-B53.5   subtitle: "54° to 55°"       strike_type: "between"   floor_strike: 53     cap_strike: 55
Ticker: KXHIGHNY-26MAR05-B55.5   subtitle: "56° to 57°"       strike_type: "between"   floor_strike: 55     cap_strike: 57
Ticker: KXHIGHNY-26MAR05-B57.5   subtitle: "58° to 59°"       strike_type: "between"   floor_strike: 57     cap_strike: 59
Ticker: KXHIGHNY-26MAR05-B59.5   subtitle: "60° to 61°"       strike_type: "between"   floor_strike: 59     cap_strike: 61
Ticker: KXHIGHNY-26MAR05-B62     subtitle: "62° or higher"    strike_type: "greater"   floor_strike: 62     cap_strike: null
```

**CRITICAL**: Bracket boundaries are exclusive thresholds. For `"between"`, a bracket with
`floor_strike=55, cap_strike=57` means the high temperature is >55 AND <=57, i.e., 56°F or 57°F.
For `"less"` with `cap_strike=53`, it means <=53°F (53° or lower). For `"greater"` with
`floor_strike=62`, it means >62°F, but displayed as "62° or higher" which means >=62°F.

**IMPORTANT**: The exact boundary semantics (inclusive vs exclusive, integer rounding) can vary.
The agent MUST inspect a sample of live market subtitles during implementation to confirm boundary
conventions. For example, if `floor_strike=55` and `cap_strike=57` has subtitle "56° to 57°", that
tells us floor_strike is exclusive (>55) and cap_strike is inclusive (<=57). These semantics must be
verified against actual API data. The code below assumes floor exclusive, cap inclusive for "between",
and adjustable for edge brackets.

```python
def calculate_probability(ensemble_members, strike_type, floor_strike, cap_strike):
    """
    Calculate probability from ensemble empirical CDF for any bracket type.

    Args:
        ensemble_members: list of 51 float values (deg F)
        strike_type: "greater", "less", or "between" (from Kalshi API)
        floor_strike: float or None (lower bound, exclusive for "between")
        cap_strike: float or None (upper bound, inclusive for "between" and "less")

    Returns:
        probability: float 0.0 to 1.0

    NOTE: boundary semantics (inclusive/exclusive) MUST be verified against live
    Kalshi market subtitles during implementation. The below assumes:
      - "less" with cap_strike=53 means actual_high <= 53  →  "53° or lower"
      - "between" with floor=53, cap=55 means 53 < actual_high <= 55  →  "54° to 55°"
      - "greater" with floor_strike=62 means actual_high > 61 (i.e. >= 62)  →  "62° or higher"
    Adjust comparisons if subtitle inspection reveals different conventions.
    """
    n = len(ensemble_members)
    assert n == 51, f"Expected 51 ensemble members, got {n}"

    if strike_type == "greater":
        # Open-ended upper bracket: temp > floor_strike  (e.g., "62° or higher" → >61)
        count = sum(1 for m in ensemble_members if m > floor_strike)
    elif strike_type == "less":
        # Open-ended lower bracket: temp <= cap_strike (e.g., "53° or lower")
        count = sum(1 for m in ensemble_members if m <= cap_strike)
    elif strike_type == "between":
        # Range bracket: floor_strike < temp <= cap_strike
        count = sum(1 for m in ensemble_members if floor_strike < m <= cap_strike)
    else:
        raise ValueError(f"Unknown strike_type: {strike_type}")

    probability = count / n
    return probability
```

Granularity: 1/51 = approx 1.96%. For probabilities near 0% or 100% (fewer than 3 members on one side), consider the estimate low-confidence and reduce position sizing.

### 1.10 Direction Selection (YES vs NO)

For every bracket, evaluate BOTH sides and select the direction with the highest fee-adjusted net edge. This is critical because weather markets often have asymmetric mispricing — retail bettors tend to buy YES on dramatic outcomes, making NO contracts systematically underpriced on extreme brackets.

```python
def select_direction(true_prob, market_yes_price, market_no_price):
    """
    Evaluate both YES and NO sides of a bracket.
    Select the direction with the highest fee-adjusted net edge.

    Args:
        true_prob: float 0.0 to 1.0, our calculated probability of YES outcome
        market_yes_price: float, current YES contract price (0.01 to 0.99)
        market_no_price: float, current NO contract price (0.01 to 0.99)

    Returns:
        dict with keys: direction, gross_edge, net_edge, entry_price, true_prob_for_direction
    """
    # YES side: we think probability is higher than market implies
    yes_gross_edge = true_prob - market_yes_price
    yes_net_edge = calculate_net_edge(
        true_prob=true_prob,
        entry_price=market_yes_price,
        direction='YES'
    )

    # NO side: we think probability of YES is lower than market implies
    # Which means probability of NO is higher than (1 - market_yes_price)
    no_true_prob = 1.0 - true_prob
    no_gross_edge = no_true_prob - market_no_price
    no_net_edge = calculate_net_edge(
        true_prob=no_true_prob,
        entry_price=market_no_price,
        direction='NO'
    )

    # Select the side with higher net edge
    if yes_net_edge >= no_net_edge and yes_net_edge > 0:
        return {
            'direction': 'YES',
            'gross_edge': yes_gross_edge,
            'net_edge': yes_net_edge,
            'entry_price': market_yes_price,
            'true_prob_for_direction': true_prob,
        }
    elif no_net_edge > 0:
        return {
            'direction': 'NO',
            'gross_edge': no_gross_edge,
            'net_edge': no_net_edge,
            'entry_price': market_no_price,
            'true_prob_for_direction': no_true_prob,
        }
    else:
        return {
            'direction': None,  # No edge on either side
            'gross_edge': max(yes_gross_edge, no_gross_edge),
            'net_edge': max(yes_net_edge, no_net_edge),
            'entry_price': None,
            'true_prob_for_direction': None,
        }
```

### 1.11 Kalshi Fee Calculation and Net Edge

Kalshi charges fees on trades. All edge calculations must be fee-adjusted. Gross edge is meaningless for profitability — only net edge matters.

```python
# Kalshi fee structure (verified against official fee schedule, effective Feb 5, 2026)
# TAKER FEE: fees = round_up(0.07 * C * P * (1-P))
# MAKER FEE: fees = round_up(0.0175 * C * P * (1-P))
# where P = contract price in dollars, C = number of contracts
# round_up = rounds to the next cent
#
# NOTE: No settlement fee. No membership fee. No ACH fee.
# S&P500/Nasdaq-100 markets use 0.035 instead of 0.07 — not relevant for weather.
# Some markets have maker fees (limit orders). Our bot uses market orders = taker.
# VERIFY fee_multiplier field from GET /series response to confirm 0.07 for weather.

KALSHI_TAKER_FEE_MULTIPLIER = float(os.environ.get('KALSHI_TAKER_FEE_MULTIPLIER', 0.07))

def calculate_kalshi_fee(entry_price, num_contracts=1):
    """
    Calculate the Kalshi TAKER fee for a trade.

    Kalshi uses a QUADRATIC fee formula: fee = ceil(multiplier * C * P * (1-P))
    This means fees peak at P=0.50 and approach zero at P=0.01 or P=0.99.

    Args:
        entry_price: float, price paid per contract in dollars (e.g., 0.30)
        num_contracts: int, number of contracts

    Returns:
        total_fee: float, total fee in dollars
    """
    import math
    fee = KALSHI_TAKER_FEE_MULTIPLIER * num_contracts * entry_price * (1.0 - entry_price)
    # Round UP to the next cent
    fee = math.ceil(fee * 100) / 100.0
    return fee

def calculate_kalshi_fee_per_contract(entry_price):
    """
    Calculate the Kalshi taker fee for a single contract.
    Used in edge calculations.
    """
    import math
    fee = KALSHI_TAKER_FEE_MULTIPLIER * entry_price * (1.0 - entry_price)
    fee = math.ceil(fee * 100) / 100.0
    return fee


def calculate_net_edge(true_prob, entry_price, direction):
    """
    Calculate fee-adjusted net edge.

    Gross edge = true_prob - entry_price (for the relevant direction)
    Net edge = gross edge - fee impact on expected value

    The fee reduces your expected profit, so it reduces your effective edge.
    """
    fee_per_contract = calculate_kalshi_fee_per_contract(entry_price)

    # Expected value WITHOUT fees:
    # If we buy at entry_price, we win (1 - entry_price) with prob true_prob
    # and lose entry_price with prob (1 - true_prob)
    # EV = true_prob * (1 - entry_price) - (1 - true_prob) * entry_price
    # EV = true_prob - entry_price = gross_edge

    gross_edge = true_prob - entry_price

    # Fee reduces expected profit:
    # Fee is charged on every trade (buy and sell/settle).
    # At entry: fee on entry_price.
    # At settlement win: fee on $1.00 (=0, since 1.0*(1-1.0)=0). NO settlement fee!
    # At settlement loss: no payout, no fee.
    # At exit (sell before settlement): fee on exit_price.
    #
    # For edge calculation at entry, the entry fee is the known cost:
    # Net edge = gross_edge - fee_per_contract
    # (simplified: fee always reduces EV by fee amount per contract)
    net_edge = gross_edge - fee_per_contract

    return round(net_edge, 4)


def calculate_settlement_pnl(position, won):
    """
    Calculate realized PnL for a position HELD TO SETTLEMENT.

    Kalshi fee model (verified Feb 2026):
    - TAKER fee = ceil(0.07 * C * P * (1-P)) where P = contract price
    - NO settlement fee (confirmed in fee schedule)
    - Fee is charged ONLY at time of trade, not at settlement
    - When contract settles at $1.00, fee on $1.00 = ceil(0.07 * 1 * 1.0 * 0.0) = $0.00
    - When contract settles at $0.00, no transaction occurs, no fee

    For positions held to settlement:
        If WON: pnl = (1.0 - entry_price) * contracts - entry_fee
        If LOST: pnl = -(entry_price * contracts) - entry_fee

    Args:
        position: dict with entry_price, contracts, direction
        won: bool, whether the position's direction was correct

    Returns:
        realized_pnl: float (positive = profit, negative = loss)
    """
    entry_price = position['entry_price']
    contracts = position['contracts']
    entry_fee = calculate_kalshi_fee(entry_price, contracts)

    if won:
        gross_profit = (1.0 - entry_price) * contracts
        return round(gross_profit - entry_fee, 2)
    else:
        gross_loss = entry_price * contracts
        return round(-(gross_loss + entry_fee), 2)


def calculate_exit_pnl(position, exit_price):
    """
    Calculate realized PnL for a position EXITED BEFORE SETTLEMENT (sold on market).

    Fee model: fee charged on both the buy trade and the sell trade.
    Entry fee was charged at buy time. Exit fee charged at sell time.

    pnl = (exit_price - entry_price) * contracts - entry_fee - exit_fee

    Args:
        position: dict with entry_price, contracts, direction
        exit_price: float, price received when selling

    Returns:
        realized_pnl: float
    """
    entry_price = position['entry_price']
    contracts = position['contracts']

    gross_pnl = (exit_price - entry_price) * contracts

    entry_fee = calculate_kalshi_fee(entry_price, contracts)
    exit_fee = calculate_kalshi_fee(exit_price, contracts)
    total_fees = entry_fee + exit_fee

    return round(gross_pnl - total_fees, 2)
```

**IMPORTANT:** The KALSHI_TAKER_FEE_MULTIPLIER must be verified against Kalshi's current fee schedule before deploying with real capital. Fee structures change. The GET /series endpoint returns a `fee_type` and `fee_multiplier` field — the agent should read these values at startup and confirm they match our configured value. If they differ, log a CRITICAL warning and halt trading.

### 1.12 Confidence Weighting (Ensemble Spread)

Confidence is based on ensemble spread and NWS divergence only. Forecast freshness is no longer a multiplier — instead, the state machine ensures we only run signal detection when data IS fresh (trade burst mode). There is no concept of "stale confidence" because monitoring mode never evaluates new entries.

```python
def calculate_confidence(ensemble_members, nws_forecast=None):
    """
    Confidence metric based on ensemble spread.
    Tighter spread = higher confidence = larger position sizing.

    Returns:
        confidence: float 0.0 to 1.0
    """
    ensemble_mean = statistics.mean(ensemble_members)
    std_dev = statistics.stdev(ensemble_members)

    # Base confidence from ensemble spread
    if std_dev <= 2.0:
        confidence = 1.0    # High confidence: tight ensemble agreement
    elif std_dev <= 4.0:
        confidence = 0.75   # Medium confidence
    elif std_dev <= 6.0:
        confidence = 0.5    # Low confidence
    else:
        confidence = 0.25   # Very low confidence: wide disagreement

    # NWS divergence penalty (only if NWS data available)
    if nws_forecast is not None:
        nws_divergence = abs(nws_forecast - ensemble_mean)
        if nws_divergence > 4.0:
            confidence *= 0.5

    return round(confidence, 3)
```

### 1.13 Liquidity Filter

```python
def passes_liquidity_filter(market_data):
    """
    Filter out illiquid markets where entry would move the price.
    Checks BOTH YES and NO sides.
    """
    MIN_VOLUME = 50          # Minimum contracts traded in last 24h
    MAX_SPREAD = 0.10        # Maximum bid-ask spread (10 cents)

    if market_data.get('volume_24h', 0) < MIN_VOLUME:
        return False

    # Check the side we intend to trade
    bid = market_data.get('bid', 0)
    ask = market_data.get('ask', 0)
    if bid == 0 or ask == 0:
        return False  # No market maker, skip
    if ask - bid > MAX_SPREAD:
        return False

    return True
```

### 1.14 Position Sizing (Kelly-Lite)

```python
def calculate_position_size(true_prob, market_price, confidence, net_edge, portfolio_state):
    """
    Kelly-lite position sizing: fractional Kelly scaled by confidence.
    USES NET EDGE (fee-adjusted), not gross edge.

    Kelly fraction = (bp - q) / b
    where:
        b = net odds (payout after fees / risk)
        p = true probability of winning
        q = 1 - p

    We use 1/4 Kelly to be conservative.
    """
    if market_price <= 0 or market_price >= 1:
        return 0
    if net_edge <= 0:
        return 0  # No edge after fees

    fee = calculate_kalshi_fee_per_contract(market_price)

    # Adjusted odds accounting for fees
    b = (1 - market_price - fee) / market_price
    p = true_prob
    q = 1 - p

    kelly_fraction = (b * p - q) / b

    if kelly_fraction <= 0:
        return 0

    # Quarter Kelly, scaled by confidence
    position_fraction = kelly_fraction * 0.25 * confidence

    # Apply portfolio constraints
    max_position = min(
        portfolio_state['daily_budget_remaining'],
        portfolio_state['per_position_max'],
        portfolio_state['per_city_max'] - portfolio_state['city_exposure'],
    )

    position_size = min(position_fraction * portfolio_state['total_capital'], max_position)

    # Floor: minimum position size to be worth the trade after fees
    MIN_POSITION = float(os.environ.get('MIN_POSITION_SIZE', 1.00))
    if position_size < MIN_POSITION:
        return 0

    return round(position_size, 2)
```

### 1.15 Trade Entry Conditions

ALL of the following must be true to enter a position:

```
1. net_edge >= EDGE_THRESHOLD (15% during paper trading, dynamic later)
   NOTE: This is NET edge (after Kalshi fees), not gross edge.
2. confidence >= 0.5 (medium or higher)
3. direction is not None (at least one side has positive net edge)
4. passes_liquidity_filter() == True
5. portfolio daily exposure < DAILY_MAX ($25 during paper trading)
6. city exposure < CITY_MAX ($15 during paper trading)
7. circuit_breaker.is_active == False
8. NWS divergence flag == False (or acknowledged with reduced sizing)
9. position_size >= MIN_POSITION ($1.00)
10. No duplicate: not already holding same city + settlement_date + bracket + direction with status OPEN
```

### 1.16 Exit Conditions

On every poll cycle, evaluate ALL open positions against these exit triggers:

```python
def check_exit_conditions(position, current_data, time_to_settlement_hours):
    """
    Returns: (should_exit: bool, reason: str)

    All edge comparisons use NET edge (fee-adjusted).

    IMPORTANT: position['entry_probability'] stores the probability FOR THE
    DIRECTION TAKEN. If direction=YES, it's P(YES). If direction=NO, it's P(NO).
    Similarly, current_data['true_prob_for_direction'] is the current probability
    for the same direction as the position.
    """
    # Calculate "what would the net edge be if entering this position NOW?"
    # This tells us whether the market still offers value on our side.
    current_market_net_edge = calculate_net_edge(
        true_prob=current_data['true_prob_for_direction'],
        entry_price=current_data['current_market_price'],
        direction=position['direction']
    )

    # Unrealized PnL accounts for both entry and exit fees
    unrealized_pnl = calculate_exit_pnl(position, current_data['current_market_price'])

    # EXIT 1: Profit Target
    profit_threshold = calculate_profit_threshold(time_to_settlement_hours)
    if unrealized_pnl > 0 and unrealized_pnl >= profit_threshold * position['contracts']:
        return True, "PROFIT_TARGET"

    # EXIT 2: Forecast Drift (Stop Loss)
    # Both YES and NO positions store entry_probability as the prob for their direction.
    # So the check is the same regardless of direction: has our directional probability
    # dropped below 60% of what it was when we entered?
    if current_data['true_prob_for_direction'] < position['entry_probability'] * 0.6:
        return True, "FORECAST_DRIFT"

    # EXIT 3: Edge Evaporated
    # If the current market no longer offers meaningful edge on our direction
    if abs(current_market_net_edge) < 0.03:
        return True, "EDGE_EVAPORATED"

    # EXIT 4: Time Decay Tightening
    if time_to_settlement_hours < 2:
        if abs(current_market_net_edge) < 0.08:
            return True, "TIME_DECAY_EXIT"

    # EXIT 5: Opportunity Cost (handled at portfolio level in rebalance_portfolio)

    return False, "HOLD"
```

#### Time Decay: Dynamic Profit Thresholds

```python
def calculate_profit_threshold(time_to_settlement_hours):
    """
    Profit-taking threshold tightens as settlement approaches.
    Returns per-contract threshold.
    """
    if time_to_settlement_hours > 12:
        return 0.08   # Need 8 cent gain per contract
    elif time_to_settlement_hours > 6:
        return 0.05
    elif time_to_settlement_hours > 2:
        return 0.03
    else:
        return 0.02   # 2 cent gain (tight, near settlement)
```

### 1.17 Portfolio Rebalancing (Opportunity Cost)

```python
def rebalance_portfolio(open_positions, new_candidates, portfolio_state):
    """
    Compare expected value per dollar at risk across all positions.
    Only triggers when capital-constrained.
    Uses NET edge for all comparisons.
    """
    if portfolio_state['daily_budget_remaining'] > 0:
        return None  # Not capital-constrained, no need to rebalance

    all_opportunities = []

    for pos in open_positions:
        if pos['capital_at_risk'] <= 0:
            continue
        ev_per_dollar = pos['current_net_edge'] * pos['confidence'] / pos['capital_at_risk']
        all_opportunities.append({
            'type': 'existing',
            'position': pos,
            'ev_per_dollar': ev_per_dollar
        })

    for candidate in new_candidates:
        if candidate['proposed_size'] <= 0:
            continue
        ev_per_dollar = candidate['net_edge'] * candidate['confidence'] / candidate['proposed_size']
        all_opportunities.append({
            'type': 'candidate',
            'candidate': candidate,
            'ev_per_dollar': ev_per_dollar
        })

    all_opportunities.sort(key=lambda x: x['ev_per_dollar'], reverse=True)

    existing = [o for o in all_opportunities if o['type'] == 'existing']
    candidates = [o for o in all_opportunities if o['type'] == 'candidate']

    if existing and candidates:
        weakest = existing[-1]
        strongest_new = candidates[0]
        if strongest_new['ev_per_dollar'] > weakest['ev_per_dollar'] * 1.5:
            return {
                'close': weakest['position'],
                'open': strongest_new['candidate'],
                'reason': 'OPPORTUNITY_COST_REBALANCE'
            }

    return None
```

### 1.18 Circuit Breaker

```python
class CircuitBreaker:
    """
    Emergency stop that halts all trading when losses accumulate.
    State persisted in Supabase, not in memory.
    """
    def __init__(self, db_client):
        self.db = db_client
        self.daily_loss_limit = float(os.environ.get('CIRCUIT_DAILY_LOSS_LIMIT', 15.00))
        self.consecutive_loss_limit = int(os.environ.get('CIRCUIT_CONSECUTIVE_LOSS_LIMIT', 5))

    def check(self, portfolio_state):
        if portfolio_state['daily_net_pnl'] <= -self.daily_loss_limit:
            self._trip("DAILY_LOSS_LIMIT", portfolio_state)
            return True

        if portfolio_state['consecutive_losses'] >= self.consecutive_loss_limit:
            self._trip("CONSECUTIVE_LOSSES", portfolio_state)
            return True

        return False

    def _trip(self, reason, portfolio_state):
        self.db.table('circuit_breaker_events').insert({
            'reason': reason,
            'daily_pnl_at_trigger': portfolio_state['daily_net_pnl'],
            'consecutive_losses_at_trigger': portfolio_state['consecutive_losses'],
        }).execute()
        log.critical(f"CIRCUIT BREAKER TRIPPED: {reason}")

    def is_active(self):
        """Check Supabase for unresolved circuit breaker events today."""
        today = today_ct()
        events = self.db.table('circuit_breaker_events') \
            .select('*') \
            .gte('triggered_at', today) \
            .is_('reset_at', 'null') \
            .execute()
        return len(events.data) > 0

    def reset(self, reset_by='manual'):
        """
        Reset the circuit breaker. Can be called from dashboard via RPC.
        """
        today = today_ct()
        self.db.table('circuit_breaker_events') \
            .update({'reset_at': datetime.utcnow().isoformat(), 'reset_by': reset_by}) \
            .gte('triggered_at', today) \
            .is_('reset_at', 'null') \
            .execute()
        log.info(f"Circuit breaker reset by: {reset_by}")
```

### 1.19 Settlement Verification

```python
def verify_settlement(city, settlement_date):
    """
    Pull CLI report from IEM archive and verify actual high.
    Run daily at 7:00 AM CT (after NWS publishes CLI at approx 6 AM CT).

    If CLI report is not yet available, retry at 7:30 AM, 8:00 AM, 8:30 AM.
    After 4 failures, log an alert and skip (manual review required).
    """
    cli_station = STATION_MAPPINGS[city]['cli_code']
    url = f"https://mesonet.agron.iastate.edu/cgi-bin/request/cli.py?station={cli_station}&date={settlement_date}"

    response = api_call_with_retry(
        lambda: requests.get(url),
        max_retries=4,
        base_delay=1800  # 30 min between retries for settlement
    )

    actual_high = parse_cli_high(response.text)

    if actual_high is None:
        log.error(f"Could not parse CLI high for {city} on {settlement_date}. Manual review required.")
        # Mark positions as needing manual review
        for position in db.positions.get_by_city_date(city, settlement_date, status='OPEN'):
            db.positions.update(position['id'], {'exit_reason': 'MANUAL'})
        return

    # Update the market record
    db.markets.update_settlement(city, settlement_date, actual_high)

    # Resolve all positions for this city + date
    for position in db.positions.get_by_city_date(city, settlement_date, status='OPEN'):
        # Determine if the actual high falls within this bracket
        bracket_hit = check_bracket_hit(
            actual_high,
            position['strike_type'],
            position['floor_strike'],
            position['cap_strike']
        )

        if position['direction'] == 'YES':
            won = bracket_hit
        else:
            won = not bracket_hit

        pnl = calculate_settlement_pnl(position, won)

        db.positions.update(position['id'], {
            'status': 'SETTLED',
            'actual_high_temp': actual_high,
            'outcome': 'WON' if won else 'LOST',
            'realized_pnl': pnl,
            'exit_reason': 'SETTLEMENT',
            'exit_time': datetime.utcnow().isoformat(),
        })

    # Backfill ensemble member performance
    backfill_ensemble_performance(city, settlement_date, actual_high)
```

### 1.20 Verified Station Mappings

```python
STATION_MAPPINGS = {
    'NYC':           {'icao': 'KNYC', 'cli': 'NYC', 'lat': 40.7829, 'lon': -73.9654, 'source': 'Kalshi PDF + Reddit'},
    'Chicago':       {'icao': 'KMDW', 'cli': 'MDW', 'lat': 41.7868, 'lon': -87.7522, 'source': 'IEM verified'},
    'Miami':         {'icao': 'KMIA', 'cli': 'MIA', 'lat': 25.7959, 'lon': -80.2870, 'source': 'Kalshi PDF'},
    'Denver':        {'icao': 'KDEN', 'cli': 'DEN', 'lat': 39.8561, 'lon': -104.6737, 'source': 'Kalshi PDF'},
    'Houston':       {'icao': 'KHOU', 'cli': 'HOU', 'lat': 29.6454, 'lon': -95.2789, 'source': 'Kalshi PDF'},
    'Austin':        {'icao': 'KAUS', 'cli': 'AUS', 'lat': 30.1944, 'lon': -97.6700, 'source': 'IEM verified'},
    'Philadelphia':  {'icao': 'KPHL', 'cli': 'PHL', 'lat': 39.8721, 'lon': -75.2411, 'source': 'IEM verified'},
    'DC':            {'icao': 'KDCA', 'cli': 'DCA', 'lat': 38.8512, 'lon': -77.0402, 'source': 'IEM verified'},
    'Los Angeles':   {'icao': 'KLAX', 'cli': 'LAX', 'lat': 33.9425, 'lon': -118.4081, 'source': 'Kalshi PDF'},
    'Seattle':       {'icao': 'KSEA', 'cli': 'SEA', 'lat': 47.4502, 'lon': -122.3088, 'source': 'IEM verified'},
    'Dallas':        {'icao': 'KDFW', 'cli': 'DFW', 'lat': 32.8998, 'lon': -97.0403, 'source': 'IEM verified'},
    'San Francisco': {'icao': 'KSFO', 'cli': 'SFO', 'lat': 37.6213, 'lon': -122.3790, 'source': 'IEM verified'},
    'Atlanta':       {'icao': 'KATL', 'cli': 'ATL', 'lat': 33.6407, 'lon': -84.4277, 'source': 'IEM verified'},
    'Phoenix':       {'icao': 'KPHX', 'cli': 'PHX', 'lat': 33.4373, 'lon': -112.0078, 'source': 'IEM verified'},
    'Minneapolis':   {'icao': 'KMSP', 'cli': 'MSP', 'lat': 44.8848, 'lon': -93.2223, 'source': 'IEM verified'},
    'Detroit':       {'icao': 'KDTW', 'cli': 'DTW', 'lat': 42.2124, 'lon': -83.3534, 'source': 'IEM verified'},
}
```

### 1.21 Signal Logging (All Signals >= 8% Net Edge)

Every signal detected gets logged, regardless of whether a trade is executed:

```python
signal_log = {
    'timestamp': datetime.utcnow().isoformat(),
    'city': city,
    'settlement_date': str(settlement_date),
    'strike_type': market['strike_type'],
    'floor_strike': market.get('floor_strike'),
    'cap_strike': market.get('cap_strike'),
    'direction_selected': direction_result['direction'],  # 'YES', 'NO', or None
    'ensemble_mean': round(mean(ensemble), 2),
    'ensemble_std': round(stdev(ensemble), 2),
    'ensemble_min': min(ensemble),
    'ensemble_max': max(ensemble),
    'ensemble_members': ensemble,
    'true_probability': round(true_prob, 3),
    'confidence': round(confidence, 2),
    'nws_forecast': nws_point,
    'nws_divergence': round(abs(nws_point - mean(ensemble)), 2) if nws_point else None,
    'nws_divergence_flag': nws_divergence_flag,
    'market_yes_price': yes_price,
    'market_no_price': no_price,
    'market_volume_24h': volume,
    'gross_edge': round(direction_result['gross_edge'], 4),
    'net_edge': round(direction_result['net_edge'], 4),
    'fee_per_contract': round(fee, 4),
    'clears_8pct': direction_result['net_edge'] >= 0.08,
    'clears_10pct': direction_result['net_edge'] >= 0.10,
    'clears_12pct': direction_result['net_edge'] >= 0.12,
    'clears_15pct': direction_result['net_edge'] >= 0.15,
    'clears_20pct': direction_result['net_edge'] >= 0.20,
    'action_taken': action,
    'skip_reason': skip_reason,
    'position_id': position_id,
    'model_run': gfs_run,                # Which GFS run: '00Z', '06Z', '12Z', '18Z'
    'engine_mode': engine_mode,          # 'TRADE_BURST' or 'MONITORING'
}
```

### 1.21b Kalshi API Structure (Series → Events → Markets)

Kalshi organizes data in a three-level hierarchy. Understanding this is critical for market discovery.

**Series** (template): e.g., `KXHIGHNY` = "Highest temperature in NYC today?"
- Recurring, one per city. Contains settlement sources, fee type, fee multiplier.
- Endpoint: `GET /series/KXHIGHNY`
- Key fields: `fee_type` ("quadratic"), `fee_multiplier` (e.g., 0.07)

**Events** (specific date instance): e.g., `KXHIGHNY-26MAR05` = "What will the high temp be in NYC on Mar 5?"
- One per city per date. Contains `mutually_exclusive: true` (confirming range brackets).
- Endpoint: `GET /events?series_ticker=KXHIGHNY&status=open`
- With `with_nested_markets=true`, returns all bracket markets in one call.

**Markets** (individual bracket): e.g., `KXHIGHNY-26MAR05-B53.5` = "54° to 55°"
- Each bracket within an event is a separate binary market.
- Key fields for trading: `strike_type`, `floor_strike`, `cap_strike`, `yes_bid`, `yes_ask`,
  `no_bid`, `no_ask`, `volume`, `open_interest`, `status`, `subtitle`.
- Endpoint: `GET /markets?series_ticker=KXHIGHNY&status=open` (returns all active markets)

**Market discovery strategy:**
```python
WEATHER_SERIES = {
    'NYC':           'KXHIGHNY',
    'Chicago':       'KXHIGHCHI',
    'Miami':         'KXHIGHMIA',
    'Austin':        'KXHIGHAUS',
    'Denver':        'KXHIGHDEN',
    'Houston':       'KXHIGHHOU',
    'Philadelphia':  'KXHIGHPHL',
    'DC':            'KXHIGHDC',
    'Los Angeles':   'KXHIGHLA',
    'Seattle':       'KXHIGHSEA',
    'Dallas':        'KXHIGHDFW',
    'San Francisco': 'KXHIGHSFO',
    'Atlanta':       'KXHIGHATL',
    'Phoenix':       'KXHIGHPHX',
    'Minneapolis':   'KXHIGHMSP',
    'Detroit':       'KXHIGHDTW',
}
# NOTE: Series tickers must be verified against live API. The above are INFERRED
# from the naming pattern (KXHIGH + city code). The agent MUST call
# GET /series?category=Climate+and+Weather to discover actual series tickers at build time.
# If a series doesn't exist, remove that city.

def get_open_markets():
    """
    Discover all open weather temperature markets.
    Uses series_ticker filter to get only our target markets.
    Handles pagination via cursor.
    """
    all_markets = []
    for city, series_ticker in WEATHER_SERIES.items():
        cursor = None
        while True:
            params = {
                'series_ticker': series_ticker,
                'status': 'open',
                'limit': 200,
            }
            if cursor:
                params['cursor'] = cursor
            resp = kalshi_api_get('/markets', params=params)
            markets = resp.get('markets', [])
            all_markets.extend(markets)
            cursor = resp.get('cursor', '')
            if not cursor:
                break
    return all_markets
```

**Price fields**: The API returns prices in cents (integer) and dollars (string).
Use the `_dollars` variants for accuracy: `yes_bid_dollars`, `yes_ask_dollars`,
`no_bid_dollars`, `no_ask_dollars`. Convert to float for calculations.
The `yes_bid`/`yes_ask` fields are integers in cents (e.g., 65 = $0.65).

**API base URL**: `https://api.elections.kalshi.com/trade-api/v2` (this URL serves ALL markets, not just elections).

**Authentication**: RSA key-based. See Kalshi API docs for current auth flow.
Public endpoints (market data, orderbook) require NO authentication.
Trading endpoints (orders, portfolio) require auth headers.

**Rate limits**: Check `/account/api-limits` endpoint. Implement exponential backoff.

**DST important note**: NWS Climate Reports use Local Standard Time (LST).
During Daylight Saving Time, the daily temperature window runs from 1:00 AM to 12:59 AM
the following day, NOT midnight-to-midnight. This affects settlement timing.

### 1.22 Market Validation

```python
def validate_market(market):
    """
    Validate a discovered Kalshi market before processing.
    Skip markets with unrecognized formats to prevent crashes if Kalshi
    introduces new bracket types, cities, or contract structures.

    The Kalshi API provides these key fields per market:
    - ticker: e.g. "KXHIGHNY-26MAR05-B53.5"
    - event_ticker: e.g. "KXHIGHNY-26MAR05"
    - subtitle: e.g. "54° to 55°" or "53° or lower" or "62° or higher"
    - strike_type: "greater", "less", or "between"
    - floor_strike: numeric lower bound (may be null for "less")
    - cap_strike: numeric upper bound (may be null for "greater")
    - yes_bid, yes_ask, no_bid, no_ask: prices in cents (or _dollars variants)
    - mutually_exclusive: true (on the parent event, confirming range brackets)

    Returns: (is_valid: bool, skip_reason: str or None)
    """
    # Check city is in our station mappings
    city = extract_city_from_ticker(market['ticker'])
    if city not in STATION_MAPPINGS:
        log.warning(f"Unknown city in market {market['ticker']}: {city}")
        return False, 'UNKNOWN_CITY'

    # Check strike_type is recognized
    strike_type = market.get('strike_type')
    if strike_type not in ('greater', 'less', 'between'):
        log.warning(f"Unknown strike_type in market {market['ticker']}: {strike_type}")
        return False, 'UNKNOWN_BRACKET_FORMAT'

    # Validate strike values are present and reasonable
    floor_strike = market.get('floor_strike')
    cap_strike = market.get('cap_strike')

    if strike_type == 'between':
        if floor_strike is None or cap_strike is None:
            log.warning(f"Range bracket missing bounds in {market['ticker']}")
            return False, 'MISSING_BRACKET_BOUNDS'
        if floor_strike < -50 or cap_strike > 150 or floor_strike >= cap_strike:
            log.warning(f"Invalid bracket bounds in {market['ticker']}: {floor_strike}-{cap_strike}")
            return False, 'INVALID_BRACKET_BOUNDS'
    elif strike_type == 'greater':
        if floor_strike is None or floor_strike < -50 or floor_strike > 150:
            log.warning(f"Invalid floor_strike in {market['ticker']}: {floor_strike}")
            return False, 'INVALID_THRESHOLD'
    elif strike_type == 'less':
        if cap_strike is None or cap_strike < -50 or cap_strike > 150:
            log.warning(f"Invalid cap_strike in {market['ticker']}: {cap_strike}")
            return False, 'INVALID_THRESHOLD'

    # Check market has price data
    if market.get('yes_bid') is None and market.get('yes_ask') is None:
        return False, 'NO_PRICE_DATA'

    return True, None
```

### 1.22b Bracket Hit Check (used for settlement and monitoring)

```python
def check_bracket_hit(actual_temp, strike_type, floor_strike, cap_strike):
    """
    Determine if an actual temperature falls within a bracket.

    NOTE: boundary semantics (inclusive/exclusive) MUST match calculate_probability().
    See the note in Section 1.9 about verifying these against live subtitle data.

    Args:
        actual_temp: float, the recorded high temperature
        strike_type: "greater", "less", or "between"
        floor_strike: float or None
        cap_strike: float or None

    Returns:
        bool: True if the actual temp falls within this bracket
    """
    if strike_type == "greater":
        return actual_temp > floor_strike
    elif strike_type == "less":
        return actual_temp <= cap_strike
    elif strike_type == "between":
        return floor_strike < actual_temp <= cap_strike
    else:
        raise ValueError(f"Unknown strike_type: {strike_type}")
```

### 1.23 Duplicate Trade Prevention

```python
def is_duplicate_position(city, settlement_date, strike_type, floor_strike, cap_strike, direction):
    """
    Check if we already hold an identical OPEN position.
    Uses code-level check + database partial unique index as belt-and-suspenders.
    """
    existing = db.positions.get_open_by_params(
        city=city,
        settlement_date=settlement_date,
        strike_type=strike_type,
        floor_strike=floor_strike,
        cap_strike=cap_strike,
        direction=direction
    )
    return len(existing) > 0
```

### 1.24 Idempotent Trade Execution

```python
def execute_entry(trade_params):
    """
    Execute a trade entry with idempotency guard.
    """
    if is_duplicate_position(
        trade_params['city'],
        trade_params['settlement_date'],
        trade_params['strike_type'],
        trade_params['floor_strike'],
        trade_params['cap_strike'],
        trade_params['direction']
    ):
        log.warning(f"Duplicate position detected, skipping: {trade_params}")
        return None

    # Execute on Kalshi (or log as paper trade)
    if config.IS_PAPER_TRADING:
        order_id = f"PAPER-{uuid.uuid4()}"
        fill_price = trade_params['entry_price']  # Use selected direction's price
    else:
        order_result = kalshi.place_order(trade_params)
        order_id = order_result['order_id']
        fill_price = order_result['fill_price']

    # Record in Supabase
    position = db.positions.create({
        'market_id': trade_params['market_id'],
        'city': trade_params['city'],
        'settlement_date': str(trade_params['settlement_date']),
        'strike_type': trade_params['strike_type'],
        'floor_strike': trade_params['floor_strike'],
        'cap_strike': trade_params['cap_strike'],
        'direction': trade_params['direction'],
        'entry_price': fill_price,
        'entry_probability': trade_params['true_prob_for_direction'],
        'entry_edge': trade_params['net_edge'],
        'entry_confidence': trade_params['confidence'],
        'entry_ensemble_std': trade_params['ensemble_std'],
        'entry_nws_forecast': trade_params.get('nws_forecast'),
        'contracts': trade_params['contracts'],
        'capital_at_risk': trade_params['position_size'],
        'current_price': fill_price,
        'current_probability': trade_params['true_prob_for_direction'],
        'current_edge': trade_params['net_edge'],
        'unrealized_pnl': 0,
        'status': 'OPEN',
        'outcome': 'PENDING',
        'is_paper': config.IS_PAPER_TRADING,
    })

    bracket_desc = format_bracket_description(
        trade_params['strike_type'], trade_params['floor_strike'], trade_params['cap_strike']
    )
    log.info(f"ENTRY: {trade_params['direction']} {trade_params['city']} "
             f"{bracket_desc} "
             f"@ {fill_price} | net_edge={trade_params['net_edge']:.1%} | "
             f"size=${trade_params['position_size']:.2f}")

    return position


def format_bracket_description(strike_type, floor_strike, cap_strike):
    """Human-readable bracket description for logging."""
    if strike_type == 'less':
        return f"<={cap_strike}°F"
    elif strike_type == 'greater':
        return f">{floor_strike}°F"
    elif strike_type == 'between':
        return f"{floor_strike}-{cap_strike}°F"
    return f"unknown({strike_type})"
```

---

## Layer 1.5: Graceful Degradation

The system must handle partial failures without crashing. Each external dependency has a degradation strategy:

### Degradation Hierarchy

| Dependency | If Unavailable | Impact | Action |
|-----------|---------------|--------|--------|
| Supabase | CRITICAL: Halt all trading | No state, no logging | Exit process. Railway will restart. Log to stdout only. |
| Kalshi API | CRITICAL: Halt new trades | Cannot execute or monitor prices | Do NOT exit. Keep polling forecasts. Log signals. Resume trading when Kalshi returns. Manage existing positions by forecast-only exit logic. |
| Open-Meteo | HIGH: Skip probability calculation | Cannot calculate edge | Skip entry signals for this cycle. For open positions, use last known probability from Supabase. Do NOT exit positions based on stale data. |
| NWS | LOW: Skip sanity check | No divergence detection | Proceed with ensemble data alone. Set nws_divergence_flag = null (not false). Log warning. |
| IEM (settlement) | MEDIUM: Delay settlement | Cannot verify outcomes | Retry with backoff (30 min intervals, max 4 attempts). If all fail, mark positions as PENDING manual review. |

### Implementation

```python
class SystemHealth:
    """
    Track health of all external dependencies.
    Updated each poll cycle. Persisted to system_health_log in Supabase.
    """
    def __init__(self):
        self.status = {
            'supabase': {'healthy': True, 'last_success': None, 'consecutive_failures': 0, 'last_error': None},
            'kalshi': {'healthy': True, 'last_success': None, 'consecutive_failures': 0, 'last_error': None},
            'open_meteo': {'healthy': True, 'last_success': None, 'consecutive_failures': 0, 'last_error': None},
            'nws': {'healthy': True, 'last_success': None, 'consecutive_failures': 0, 'last_error': None},
        }
        self.errors_last_24h = 0
        self.last_error_time = None

    def record_success(self, service):
        self.status[service]['healthy'] = True
        self.status[service]['last_success'] = datetime.utcnow()
        self.status[service]['consecutive_failures'] = 0
        self.status[service]['last_error'] = None

    def record_failure(self, service, error):
        self.status[service]['consecutive_failures'] += 1
        self.status[service]['last_error'] = str(error)
        self.errors_last_24h += 1
        self.last_error_time = datetime.utcnow()
        if self.status[service]['consecutive_failures'] >= 3:
            self.status[service]['healthy'] = False
            log.error(f"{service} marked UNHEALTHY after 3 consecutive failures: {error}")

    def get_poll_strategy(self):
        """
        Determine what the current poll cycle can do based on available services.
        """
        can_trade = self.status['supabase']['healthy'] and self.status['kalshi']['healthy']
        can_calculate = self.status['open_meteo']['healthy']
        can_sanity_check = self.status['nws']['healthy']

        return {
            'can_enter_new': can_trade and can_calculate,
            'can_exit_existing': can_trade,
            'can_calculate_probability': can_calculate,
            'can_sanity_check': can_sanity_check,
            'should_use_stale_data': not can_calculate and can_trade,
        }

    def get_health_summary(self):
        """For the health check endpoint."""
        return {
            'services': self.status,
            'errors_last_24h': self.errors_last_24h,
            'last_error_time': self.last_error_time.isoformat() if self.last_error_time else None,
            'all_critical_healthy': (
                self.status['supabase']['healthy'] and
                self.status['kalshi']['healthy'] and
                self.status['open_meteo']['healthy']
            ),
        }
```

### Kalshi API Specific Error Handling

```python
def handle_kalshi_error(error, context):
    """
    Handle Kalshi-specific errors gracefully.
    """
    error_str = str(error).lower()

    if 'market_not_found' in error_str or '404' in error_str:
        log.warning(f"Market not found: {context}. Marking position for manual review.")
        if context.get('position_id'):
            db.positions.update(context['position_id'], {
                'status': 'CLOSED',
                'exit_reason': 'MANUAL',
                'exit_time': datetime.utcnow().isoformat(),
            })
        return 'MARKET_GONE'

    if 'insufficient_balance' in error_str:
        log.error("Insufficient Kalshi balance. Halting new entries.")
        return 'NO_BALANCE'

    if 'maintenance' in error_str or '503' in error_str:
        log.warning("Kalshi appears to be in maintenance. Will retry next cycle.")
        return 'MAINTENANCE'

    log.error(f"Unhandled Kalshi error: {error} | Context: {context}")
    return 'UNKNOWN'
```

---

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
