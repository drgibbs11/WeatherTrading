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
