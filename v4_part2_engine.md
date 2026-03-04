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

