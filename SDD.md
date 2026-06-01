# Software Design Description (SDD)

**Project:** trading-bot
**Lifecycle phase:** Phase 3 — SDD
**Status:** Approved — Phase 4 (Test Plan) gate is open
**SRS revision under design:** 7424909 (approved 2026-04-29)
**SDS revision under design:** 26ce913 (approved 2026-04-29)
**References:** [SRS](SRS), [SDS](SDS), [`TASKS.md`](https://github.com/lfazio/trading-bot/blob/main/TASKS.md), [Home](Home)

> **Lifecycle rule (REQ_NF_LIF_001).** This SDD specifies algorithms, type
> shapes, function signatures, and pseudo-code at a level that maps 1:1 to
> Python implementation. No code is committed yet; only the design.
> After approval, any change reopens the lifecycle from this phase
> (REQ_NF_LIF_002).

---

## 1. Introduction

### 1.1 Scope
Refines every SDS module (per `sds.md` §3) into:
- concrete data types with fields, invariants, and ID prefixes;
- algorithm pseudo-code with explicit numerical defaults;
- adapter / interface signatures;
- configuration schema fragments;
- design choices that the Phase 5 implementation MUST follow verbatim.

§13 introduces SDD-level requirements (`REQ_SDD_*`) that capture detailed
choices the code must satisfy and that tests will verify.

### 1.2 Pseudo-code conventions
- Python 3.11+ typing; `Money` is a dataclass-like, not `float`.
- `@frozen` ≡ `@dataclass(frozen=True, slots=True)`.
- `Protocol` from `typing` is used for adapter contracts (runtime-checkable
  unless marked otherwise).
- `Result[T, E]` ≡ a tagged union `Ok(value: T) | Err(reason: str, code: str)`;
  no exceptions for control flow at module boundaries.
- `now()` denotes the injected `Clock.now()`; no module calls
  `datetime.now()` directly (REQ_SDS_ARC_006).
- `Decimal` from `decimal`, not `float`, for any monetary or
  percentage-of-capital quantity (REQ_SDD_TYP_001).

### 1.3 Numerical defaults referenced throughout
| Symbol | Default | Source |
|---|---|---|
| `TAX_RATE` | `Decimal("0.30")` | `tax.yaml` (REQ_SDD_CFG_001) |
| `GATE_MULT` | `5` | `tax.yaml` (REQ_SDD_CFG_002) |
| `PHASE_BOUNDS` | `[3_000, 10_000, 50_000, 200_000, 1_000_000]` | `phases.yaml` (REQ_SDD_CFG_003) |
| `PHASE_HYSTERESIS` | `0.10` | `phases.yaml` (REQ_SDD_ALG_002) |
| `KO_MIN_DIST` | `0.05` | `turbos.yaml` |
| `KO_SPREAD_MAX` | `0.015` | `turbos.yaml` |
| `STRUCTURED_CAP` | `0.10` | `structured.yaml` |
| `WF_WIN_BASE` | `train=24m valid=6m oos=6m` | `meta_loop.yaml` (REQ_SDD_ALG_004) |
| `WF_WIN_PHASE5+` | `train=60m valid=12m oos=24m` | `meta_loop.yaml` (REQ_SDD_ALG_004) |
| `RAPID_DECLINE` | `−10% over 5 trading days` | `kill_switch.yaml` (REQ_SDD_ALG_007) |
| `SINGLE_DAY_LOSS` | `−5%` | `kill_switch.yaml` (REQ_SDD_ALG_006) |
| `VOL_TARGET` | `Phase 5 = 0.12 ann · Phase 6 = 0.08 ann` | `risk.yaml` (REQ_SDD_ALG_009) |

---

## 2. Type System (`models/`)

All types are immutable unless marked `@mutable`. Validation runs in
`__post_init__`; invalid construction raises `ValueError` (the only place we
raise — at type boundaries) — REQ_SDS_MOD_002.

### 2.1 Money & identifiers — REQ_SDD_TYP_001..003
```python
class Currency(StrEnum):
    EUR = "EUR"; USD = "USD"; GBP = "GBP"; CHF = "CHF"

@frozen
class Money:
    amount: Decimal           # invariant: not NaN, not infinite
    currency: Currency
    def __add__(self, o): assert o.currency == self.currency; ...
    def __mul__(self, k: Decimal | int): ...
    def __lt__(self, o): assert o.currency == self.currency; ...

OrderId      = NewType("OrderId", str)
TradeId      = NewType("TradeId", str)
InstrumentId = NewType("InstrumentId", str)
StrategyId   = NewType("StrategyId", str)
SnapshotId   = NewType("SnapshotId", str)
```

### 2.2 Instruments — REQ_F_BRK_001, REQ_F_TRB_006
```python
class InstrumentClass(StrEnum):
    STOCK = "stock"; TURBO = "turbo"; STRUCTURED = "structured"; CASH = "cash"

@frozen
class Instrument:
    id: InstrumentId; symbol: str; exchange: str; currency: Currency
    cls: InstrumentClass

@frozen
class Stock(Instrument):
    isin: str; sector: str; country: str   # cls == STOCK

@frozen
class Turbo(Instrument):
    underlying: InstrumentId               # cls == TURBO
    direction: Literal["LONG", "SHORT"]
    leverage: Decimal                      # > 1
    knockout: Decimal                      # absolute price
    spread_pct: Decimal                    # >= 0

@frozen
class StructuredProduct(Instrument):
    underlying: InstrumentId               # cls == STRUCTURED
    payoff: Literal["AUTOCALL","BARRIER","CAPITAL_PROT","LEV_CERT"]
    issuer: str
    barriers: list[Decimal]
    notional: Money
```

### 2.3 Orders, trades, positions — REQ_SDD_DAT_001..002
```python
class Side(StrEnum): BUY = "buy"; SELL = "sell"
class OrderType(StrEnum): MARKET = "market"; LIMIT = "limit"; STOP = "stop"
class OrderStatus(StrEnum):
    PENDING = "pending"; FILLED = "filled"; PARTIAL = "partial"
    CANCELED = "canceled"; REJECTED = "rejected"

@frozen
class StopLoss:
    price: Decimal                         # mandatory; never None — REQ_SDD_DAT_001
    trailing_pct: Decimal | None = None

@frozen
class Order:
    id: OrderId; instrument: Instrument; side: Side
    quantity: Decimal; type: OrderType
    limit_price: Decimal | None
    stop_loss: StopLoss                    # required (REQ_F_CAP_014, REQ_SDD_DAT_001)
    created_at: datetime
    source_strategy: StrategyId

@frozen
class Trade:
    id: TradeId; order_id: OrderId
    executed_at: datetime; price: Decimal
    quantity_filled: Decimal
    fees: Money; slippage: Decimal

@frozen
class Position:                            # REQ_SDD_DAT_002
    instrument: Instrument
    quantity: Decimal                      # signed: + long, − short
    avg_price: Decimal                     # tax basis
    opened_at: datetime
    stop_loss: StopLoss
```

### 2.4 Phase, regime, capital flow — REQ_F_CAP_*, REQ_F_CFL_*
```python
class Phase(IntEnum):
    ONE = 1; TWO = 2; THREE = 3; FOUR = 4; FIVE = 5; SIX = 6

class AllocationBucket(StrEnum):                         # REQ_SDD_TYP_004
    STOCK = "stock"           # core long-term equities
    TACTICAL = "tactical"     # tactical-strategy equity exposure
    STRUCTURED = "structured" # structured-products overlay
    TURBO = "turbo"           # leveraged certificates
    CASH = "cash"             # may be negative when turbos overlay

@frozen
class PhaseConstraints:
    max_positions: int
    max_trades_per_month: int
    allocation_targets: dict[AllocationBucket, Decimal]  # sums to 1
    turbo_exposure_max: Decimal                          # 0 disables
    risk_per_trade_band: tuple[Decimal, Decimal]         # (lo, hi)
    max_drawdown: Decimal
    portfolio_vol_cap: Decimal | None                    # Phase 5+ only

class MarketRegime(StrEnum):
    BULL = "bull"; BEAR = "bear"; SIDEWAYS = "sideways"; HIGH_VOL = "high_vol"

@frozen
class Injection:
    amount: Money; at: datetime; source: str

@frozen
class EquityPoint:                                       # REQ_SDD_DAT_003
    at: datetime
    equity_gross: Money
    equity_after_tax: Money
    drawdown_pct: Decimal
```

### 2.5 Kill switch & meta-loop — REQ_S_KS_*, REQ_F_MTO_*
```python
class KillSwitchState(StrEnum):
    ACTIVE = "active"; DEGRADED = "degraded"; KILL = "kill"

class TriggerCategory(StrEnum):
    FINANCIAL = "financial"; STRATEGY = "strategy"
    EXECUTION = "execution"; INTEGRITY = "integrity"

@frozen
class KillSwitchTrigger:
    category: TriggerCategory; code: str; message: str
    severity: Literal["DEGRADE", "KILL"]
    raised_at: datetime; snapshot_id: SnapshotId

@frozen
class ImprovementReport:                                 # REQ_F_MTO_007
    cycle_id: str; best_strategy_id: StrategyId | None
    deltas: dict[str, Decimal]                           # return / dd / sharpe
    risk_assessment: str
    rejected: list[StrategyId]
    rejection_reasons: dict[StrategyId, str]
    generated_at: datetime
```

### 2.6 Trade proposal & validation
```python
@frozen
class TradeProposal:
    instrument: Instrument; side: Side
    size_pct_of_capital: Decimal                         # 0..1
    expected_net_profit: Money
    expected_fees: Money
    stop_loss: StopLoss
    source_strategy: StrategyId

@frozen
class ValidationResult:
    passed: bool
    reasons: list[str] = ()
    @classmethod
    def reject(cls, *r): return cls(False, list(r))
    @classmethod
    def accept(cls): return cls(True, [])
```

---

## 3. Adapter Contracts

### 3.1 `BrokerAdapter` — REQ_SDS_INT_001, REQ_F_BRK_001..005
```python
class BrokerAdapter(Protocol):
    def submit(self, order: Order) -> Result[OrderId, str]: ...
    def cancel(self, order_id: OrderId) -> Result[bool, str]: ...
    def positions(self) -> list[Position]: ...
    def account_state(self) -> Account: ...
    def instrument(self, symbol: str) -> Instrument | None: ...
    def subscribe(self, symbols: list[str], on_tick: Callable[[Tick], None]) -> Subscription: ...
```

A shared **conformance test suite** (`tests/adapters/conformance.py`) runs
identical scenarios against `LocalBrokerAdapter` and any future concrete
live-broker adapter once added (REQ_F_BRK_002, REQ_F_BRK_003) —
REQ_SDS_INT_001.

### 3.2 `MarketDataProvider` — REQ_SDS_INT_002
```python
class Timeframe(StrEnum):
    M1 = "1m"; M5 = "5m"; H1 = "1h"; D1 = "1d"

@frozen
class Bar:
    at: datetime; open: Decimal; high: Decimal; low: Decimal
    close: Decimal; volume: Decimal

@frozen
class Fundamentals:                                      # REQ_F_SCR_001
    yield_: Decimal; payout_ratio: Decimal
    free_cash_flow: Money; debt_equity: Decimal
    dividend_history_years: int

class MarketDataProvider(Protocol):
    def bars(self, instr: Instrument, tf: Timeframe,
             start: datetime, end: datetime) -> list[Bar]: ...
    def latest(self, instr: Instrument) -> Bar: ...
    def dividends(self, instr: Instrument, year: int) -> list[Dividend]: ...
    def fundamentals(self, instr: Instrument) -> Fundamentals: ...
```

### 3.3 `AlertChannel` — REQ_SDS_INT_003
```python
class AlertChannel(Protocol):
    def deliver(self, severity: str, payload: dict) -> Result[None, str]: ...
    # MUST retry with exponential backoff up to 3 attempts; logs every attempt.
```

### 3.4 `Clock` — REQ_SDS_ARC_006
```python
class Clock(Protocol):
    def now(self) -> datetime: ...

class WallClock: ...                # live
class EventClock: ...               # backtest; advances on tick consumption
```

### 3.5 `YFinanceMarketDataProvider` (CR-009) — REQ_F_DAT_001..010, REQ_NF_DAT_001, REQ_SDS_DAT_001..004

Backtest-only concrete `MarketDataProvider`. Sub-modules under
`data/yfinance/`: `provider`, `cache`, `mappers`, `symbols`. Cache is
the system of record for replay determinism (REQ_NF_DAT_001).

```python
# data/yfinance/cache.py

@dataclass(slots=True)
class CacheKey:                                    # REQ_SDD_DAT_010
    symbol: str
    timeframe: str                                 # Timeframe.value
    start: datetime
    end: datetime

class YFinanceCache:                               # REQ_SDS_DAT_002
    """Filesystem-backed JSON Lines store. v1 backend; CR-008
    (persistence) migrates to SQLite when In-Progress.

    CR-021 (2026-05-23): get_bars is two-pass.
    REQ_SDD_DAT_014 / REQ_NF_DAT_004 — exact-key first, then
    envelope scan; sliced read SHALL be byte-equal to an exact-key
    recorder run."""
    def get_bars(self, key: CacheKey) -> Option[list[Bar]]:
        # 1) Exact-key fast path.
        if path_for(key).exists():
            return Some(read_bars(path_for(key)))
        # 2) Envelope scan — REQ_SDD_DAT_014.
        candidates = []
        for path in symbol_tf_dir(key).glob("*_bars.jsonl"):
            window = parse_filename_window(path.name)
            if window and window[0] <= key.start and window[1] >= key.end:
                candidates.append((window[1] - window[0], path))
        candidates.sort(reverse=True)         # widest envelope wins
        for _, path in candidates:
            bars = read_bars(path)
            return Some([b for b in bars if key.start <= b.at <= key.end])
        return Nothing()

    def put_bars(self, key: CacheKey, bars: list[Bar]) -> Result[None, str]: ...
    def get_dividends(self, symbol: str, year: int) -> Option[list[Dividend]]: ...
    def put_dividends(self, symbol: str, year: int,
                      divs: list[Dividend]) -> Result[None, str]: ...

# data/yfinance/mappers.py — REQ_SDS_DAT_003

def bars_from_yf(df, instrument: Instrument) -> list[Bar]:
    """yfinance DataFrame -> list[Bar]. Decimal-only at the boundary
    (REQ_F_DAT_007); Bar.close is the UNADJUSTED close (REQ_F_DAT_008)."""
    out: list[Bar] = []
    for row in df.itertuples():
        out.append(Bar(
            at=row.Index.to_pydatetime(),
            open=Decimal(str(row.Open)),               # str() avoids float repr
            high=Decimal(str(row.High)),
            low=Decimal(str(row.Low)),
            close=Decimal(str(row.Close)),             # unadjusted
            volume=Decimal(str(int(row.Volume))),
        ))
    return out                                          # ordering preserved

def dividends_from_yf(series, instrument: Instrument,
                      currency: Currency) -> list[Dividend]:
    """Per-share dividends; the simulator multiplies by holdings
    (REQ_F_DAT_003, SDD §6.3 contract)."""
    out: list[Dividend] = []
    for ts, amount in series.items():
        ex = ts.to_pydatetime()
        out.append(Dividend(
            instrument=instrument.id,
            ex_date=ex,
            pay_date=ex,                                # Yahoo collapses ex/pay
            amount_gross=Money(Decimal(str(amount)), currency),
        ))
    return out

# data/yfinance/symbols.py

def yahoo_symbol_for(instr: Instrument) -> str:        # REQ_SDD_DAT_011
    """Yahoo-suffix lookup. Common cases: AS / PA / DE / L; bare
    symbol for US listings; raises a categorized Err in provider
    code when an instrument's exchange has no known mapping."""
    ...

# data/yfinance/provider.py — REQ_F_DAT_001, REQ_F_DAT_009

@dataclass(slots=True)
class YFinanceMarketDataProvider:
    cache: YFinanceCache
    allow_network: bool = False                        # REQ_F_DAT_006
    run_mode: str = "backtest"                         # REQ_F_DAT_009

    def __post_init__(self) -> None:
        if self.run_mode == "live":                    # REQ_SDS_DAT_004
            raise RuntimeError(
                "YFinanceMarketDataProvider forbidden in live mode")

    def bars(self, instr, tf, start, end) -> Result[list[Bar], str]:
        symbol = yahoo_symbol_for(instr)               # REQ_SDD_DAT_011
        key = CacheKey(symbol, tf.value, start, end)
        match self.cache.get_bars(key):
            case Some(bars): return Ok(bars)           # REQ_F_DAT_005
            case Nothing():
                if not self.allow_network:
                    return Err(f"data:cache_miss_offline:{symbol}")
                # REQ_SDD_DAT_012 — single-attempt with categorised Err
                # mapping; transient errors retried with backoff up to 3
                # attempts (REQ_SDD_ERR_005-style discipline).
                df = _yf_download(symbol, tf, start, end)
                if df is None or df.empty:
                    return Err(f"data:not_found:{symbol}")
                bars = bars_from_yf(df, instr)
                self.cache.put_bars(key, bars)
                return Ok(bars)

    def dividends(self, instr, year) -> Result[list[Dividend], str]:
        # Same cache-first shape as `bars`, keyed on (symbol, year).
        ...

    def latest(self, instr) -> Result[Bar, str]:
        # REQ_SDD_DAT_013 — `latest` SHALL return the cache's last
        # bar for the instrument's most-recent cached range; backtest
        # callers SHOULD use `bars(...)` directly. No implicit
        # network call; obeys `allow_network`.
        ...

    def fundamentals(self, instr) -> Result[Fundamentals, str]:
        # REQ_F_DAT_010 — fundamentals NOT sourced from yfinance.
        return Err("data:not_supported:fundamentals_via_yfinance")

    def fetch_live_bars(self, instr, tf, start, end) -> Result[list[Bar], str]:
        # CR-022 / REQ_SDD_DAT_015 — paper-trading live-poll path.
        # Bypasses the CR-021 envelope cache; calls the network on
        # allow_network=True. Falls back to the envelope cache on
        # network failure or allow_network=False so the paper
        # runtime's REQ_F_PAP_002 degradation path keeps working.
        symbol = yahoo_symbol_for(instr)
        key = CacheKey(symbol, tf.value, start, end)
        if not self.allow_network:
            match self.cache.get_bars(key):
                case Some(bars): return Ok(bars)
                case Nothing():  return Err(f"data:cache_miss_offline:{symbol}")
        net = _download_bars(instr, tf, start, end, key, symbol)
        if isinstance(net, Ok):
            self._latest_cache.pop(symbol, None)
            return net
        # Network failed; serve from cache when possible.
        match self.cache.get_bars(key):
            case Some(bars) if bars: return Ok(bars)
            case _:                  return net
```

Error categories (`REQ_SDD_DAT_012`):
- `data:cache_miss_offline:<symbol>` — cache miss with `allow_network=False`.
- `data:not_found:<symbol>` — Yahoo returned no rows (delisted / wrong suffix).
- `data:rate_limited:<symbol>` — Yahoo HTTP 429; caller may retry after backoff.
- `data:network:<reason>` — transport failure.
- `data:cache_corrupt:<key>` — cache file unreadable; the cache layer
  is the boundary that wraps `json.JSONDecodeError` etc. into `Err`.

Retry policy: transient errors (`data:rate_limited`, `data:network`) are
retried with exponential backoff up to 3 attempts inside `_yf_download`,
mirroring `REQ_SDD_ERR_005`. Cache-miss-offline and not-found are
terminal and propagate immediately.

---

## 4. Engines (L3)

### 4.1 `tax/` — REQ_F_TAX_001..006, REQ_SDS_MOD_003
```python
TAX_RATE: Decimal = config.tax.rate                # default 0.30
GATE_MULT: int   = config.tax.gate_multiplier      # default 5

def net_gain(gross: Money) -> Money:
    return Money(round_half_up(gross.amount * (1 - TAX_RATE), 2),
                 gross.currency)                   # REQ_SDD_ALG_001

def net_dividend(gross: Money) -> Money:
    return Money(round_half_up(gross.amount * (1 - TAX_RATE), 2),
                 gross.currency)

def trade_passes_gate(expected_net_profit: Money,
                      total_fees: Money) -> bool:
    """REQ_F_TAX_003: expected_net_profit > GATE_MULT * total_fees AFTER tax."""
    assert expected_net_profit.currency == total_fees.currency
    return expected_net_profit.amount > total_fees.amount * GATE_MULT
```

**Tax-loss harvester (Phase 5+) — REQ_F_TAX_006**
```python
def harvest_losses(realized_ledger: list[Realization],
                   fiscal_year: int,
                   capital_gains_so_far: Money) -> list[HarvestSuggestion]:
    eligible_losses = [r for r in realized_ledger
                       if r.fiscal_year == fiscal_year and r.gross < 0]
    suggestions = []
    remaining_gains = capital_gains_so_far.amount
    for loss in sorted(eligible_losses, key=lambda r: r.gross.amount):
        if remaining_gains <= 0: break
        suggestions.append(HarvestSuggestion(loss.position_id, loss.gross))
        remaining_gains += loss.gross.amount      # loss is negative
    return suggestions
```

### 4.2 `phase_engine/` — REQ_F_CAP_002..013, REQ_SDS_MOD_004
```python
@frozen
class PhaseEngine:
    bounds: list[Decimal]            # [b1..b5] separating 6 phases
    constraints: dict[Phase, PhaseConstraints]
    hysteresis: Decimal              # 0..1, default 0.10
    _current: Phase                  # @mutable internal

    def resolve(self, total_capital: Money) -> Phase:
        amt = total_capital.amount
        target = _phase_for_amount(amt, self.bounds)        # natural phase
        if target > self._current:                          # upgrade: immediate
            self._current = target
        elif target < self._current:                        # downgrade: hysteresis
            lower_bound_of_current = self.bounds[self._current.value - 2] \
                                     if self._current > Phase.ONE else Decimal(0)
            if amt < lower_bound_of_current * (1 - self.hysteresis):
                self._current = target
        return self._current

    def constraints_for(self, p: Phase) -> PhaseConstraints:
        return self.constraints[p]


def _phase_for_amount(amt: Decimal, bounds: list[Decimal]) -> Phase:
    # bounds = [3_000, 10_000, 50_000, 200_000, 1_000_000] → 6 phases
    for i, b in enumerate(bounds, start=1):
        if amt < b: return Phase(i)
    return Phase.SIX
```

Phase constraint table (`config/phases.yaml`, defaults; REQ_F_CAP_006..011):

| Phase | Pos | Trades/mo | Allocation (S/T/St/Tu/Cash) | Turbo cap | Risk/trade | Max DD | Vol cap |
|---|---:|---:|---|---:|---|---:|---:|
| 1 | 3   | 4   | 90/10/0/0/0  | 0     | 0.01–0.02   | 0.15 | – |
| 2 | 6   | 8   | 70/30/0/5/−5 | 0.05  | 0.01–0.02   | 0.15 | – |
| 3 | 12  | 20  | 60/40/0/15/− | 0.15  | 0.01–0.02   | 0.20 | – |
| 4 | 20  | 40  | 50/30/10/20/−| 0.20  | 0.01–0.015  | 0.20 | – |
| 5 | 30  | 60  | 55/15/15/10/5| 0.15  | 0.005–0.01  | 0.15 | 0.12 |
| 6 | 50  | 100 | 60/15/10/10/5| 0.10  | 0.0025–0.0075| 0.12 | 0.08 |

### 4.3 `capital_flow/` — REQ_F_CFL_001..004, REQ_SDS_MOD_005
```python
class CapitalFlow:
    initial: Money
    injections: list[Injection]                    # ordered by .at

    def total_capital(self) -> Money:
        return self.initial + sum(i.amount for i in self.injections)

    def cumulative_injected_at(self, t: datetime) -> Money:
        return sum_amount(i.amount for i in self.injections if i.at <= t)

    def equity_excl_injections(
        self, curve: list[EquityPoint]
    ) -> list[Decimal]:
        """REQ_F_CFL_002: subtract cumulative injections at each point."""
        out = []
        for p in curve:
            inj = self.cumulative_injected_at(p.at).amount
            out.append(p.equity_after_tax.amount - inj)
        return out

    def observe(self, tx: Trade | Dividend | Injection) -> None:
        if isinstance(tx, Injection):
            self.injections.append(tx)
            self.injections.sort(key=lambda i: i.at)
```

### 4.4 `screener/` — REQ_F_SCR_001..002
```python
@frozen
class ScreenerConfig:
    yield_min: Decimal = Decimal("0.03")
    yield_max: Decimal = Decimal("0.07")
    payout_max: Decimal = Decimal("0.70")
    debt_equity_max: Decimal = Decimal("1.5")
    min_history_years: int = 5
    weights: tuple[Decimal, Decimal, Decimal] = (Decimal("0.5"),
                                                 Decimal("0.3"),
                                                 Decimal("0.2"))
    stability_full_years: int = 20         # ramp saturates here

@frozen
class ScoreBreakdown:                      # REQ_SDD_DAT_009
    stability: Decimal                     # in [0, 1]
    yield_quality: Decimal                 # in [0, 1]
    valuation: Decimal                     # in [0, 1]

@frozen
class ScoredStock:                         # REQ_SDD_DAT_009
    stock: Stock
    score: Decimal                         # weighted total in [0, 1]
    breakdown: ScoreBreakdown              # per-component, kept for diagnostics

@frozen
class FilterRule:                          # REQ_SDD_ALG_021
    name: str
    predicate: Callable[[Fundamentals, ScreenerConfig], bool]

# Public, immutable; rule order pinned to REQ_SDD_ALG_018.
FILTER_RULES: tuple[FilterRule, ...] = (
    FilterRule("yield",          _yield_in_band),
    FilterRule("payout",         _payout_below_max),
    FilterRule("free_cash_flow", _free_cash_flow_positive),
    FilterRule("debt_equity",    _debt_equity_below_max),
    FilterRule("history",        _history_at_least),
)

def screen(universe: Sequence[Stock], data: MarketDataProvider,
           cfg: ScreenerConfig) -> list[ScoredStock]:
    out: list[ScoredStock] = []
    for s in universe:
        match data.fundamentals(s):        # REQ_SDD_ALG_022
            case Err(_): continue          # unknown -> drop, do not panic
            case Ok(f):
                if not _passes(f, cfg): continue
                total, breakdown = _score(f, cfg)
                out.append(ScoredStock(s, total, breakdown))
    out.sort(key=lambda x: x.score, reverse=True)
    return out                             # stable sort -> ties keep universe order

def _passes(f: Fundamentals, cfg: ScreenerConfig) -> bool:
    # all() over a generator gives short-circuit semantics in REQ_SDD_ALG_018 order.
    return all(rule.predicate(f, cfg) for rule in FILTER_RULES)

# --- Score helpers (REQ_SDD_ALG_023) -------------------------------
# The score helpers use only fields actually present on Fundamentals
# (yield, payout_ratio, FCF, debt/equity, dividend_history_years).
# They are pragmatic stand-ins for the richer SDD pseudo-code hints
# (dividend-growth std-dev, P/FCF multiple) that the data type does
# not yet carry; the public Protocol stays stable so the next data-
# layer enrichment can swap formulas without API churn.

def stability_score(f: Fundamentals, cfg: ScreenerConfig) -> Decimal:
    # Linear ramp on history; saturates at cfg.stability_full_years.
    return clamp01(Decimal(f.dividend_history_years) /
                   Decimal(cfg.stability_full_years))

def yield_quality_score(f: Fundamentals, cfg: ScreenerConfig) -> Decimal:
    # Lower payout -> safer dividend; clamped to [0, 1].
    return clamp01(Decimal(1) - f.payout_ratio / cfg.payout_max)

def valuation_score(f: Fundamentals, cfg: ScreenerConfig) -> Decimal:
    # Lower leverage -> better valuation proxy in the absence of
    # explicit P/E or P/FCF inputs.
    return clamp01(Decimal(1) - f.debt_equity / cfg.debt_equity_max)

def _score(f, cfg) -> tuple[Decimal, ScoreBreakdown]:
    breakdown = ScoreBreakdown(
        stability=stability_score(f, cfg),
        yield_quality=yield_quality_score(f, cfg),
        valuation=valuation_score(f, cfg),
    )
    w = cfg.weights
    total = w[0]*breakdown.stability + w[1]*breakdown.yield_quality + w[2]*breakdown.valuation
    return clamp01(total), breakdown
```

The previous SDD revision used ``de_max`` for the debt-to-equity
threshold and only sketched the score helpers. This revision pins
``debt_equity_max`` (matching the ``Fundamentals.debt_equity`` field
name), introduces ``ScoreBreakdown`` as a first-class diagnostic
type, surfaces ``FilterRule`` / ``FILTER_RULES`` so the
REQ_SDD_ALG_018 order is observable, and concretizes the score
helpers with formulas that depend only on data the system actually
has. New requirements in §13.2 / §13.3 capture each of those
decisions.

### 4.5 `risk/` — REQ_F_RSK_001..005, REQ_SDS_MOD_009
```python
@frozen
class RiskEngine:
    risk_cfg: RiskConfig
    safety: SafetyLayer

    def pre_trade(self, p: TradeProposal, portfolio: Portfolio,
                  pc: PhaseConstraints, regime: MarketRegime
    ) -> ValidationResult:
        if self.safety.must_halt():                     # REQ_S_KS_011
            return ValidationResult.reject("kill_switch_active")
        lo, hi = pc.risk_per_trade_band
        if not (lo <= p.size_pct_of_capital <= hi):
            return ValidationResult.reject("risk_per_trade_out_of_band")
        if p.stop_loss is None:                          # REQ_F_CAP_014
            return ValidationResult.reject("stop_loss_required")
        cls_exposure_after = portfolio.exposure_pct(p.instrument.cls) \
                             + p.size_pct_of_capital
        if cls_exposure_after > pc.allocation_targets[p.instrument.cls]:
            return ValidationResult.reject("class_cap_breach")
        if portfolio.correlation_to(p.instrument) > self.risk_cfg.corr_max:
            return ValidationResult.reject("correlation_breach")
        if regime in self.risk_cfg.forbidden_regimes_for(p.instrument.cls):
            return ValidationResult.reject("regime_forbidden")
        return ValidationResult.accept()

    def post_trade(self, equity_curve: list[EquityPoint],
                   pc: PhaseConstraints) -> None:
        # REQ_SDD_ALG_005
        if drawdown_now(equity_curve) > pc.max_drawdown:
            self.safety.raise_trigger(KillSwitchTrigger(
                category=FINANCIAL, code="dd_breach",
                severity="KILL", ...))
        if pc.portfolio_vol_cap is not None:             # Phase 5+
            if portfolio_vol_ann(equity_curve) > pc.portfolio_vol_cap:
                self.safety.raise_trigger(KillSwitchTrigger(
                    category=FINANCIAL, code="vol_cap_breach",
                    severity="DEGRADE", ...))
```

```python
def drawdown_now(curve: list[EquityPoint]) -> Decimal:
    """REQ_SDD_ALG_005: 1 - (current / peak)."""
    if not curve: return Decimal(0)
    peak = max(p.equity_after_tax.amount for p in curve)
    cur  = curve[-1].equity_after_tax.amount
    return Decimal(1) - cur / peak if peak > 0 else Decimal(0)
```

### 4.6 `turbo_selector/` — REQ_F_TRB_001..006
```python
def select(candidates: list[Turbo], data: MarketDataProvider,
           pc: PhaseConstraints, threshold: Decimal) -> Turbo | None:
    eligible = [c for c in candidates if not _filter_reject(c, data, pc)]
    if not eligible: return None
    scored = [(c, _score(c, data)) for c in eligible]
    best, best_score = max(scored, key=lambda x: x[1])
    return best if best_score >= threshold else None      # REQ_F_TRB_004

def _filter_reject(c: Turbo, data: MarketDataProvider,
                   pc: PhaseConstraints) -> bool:
    px = data.latest(c.underlying).close
    ko_dist = abs(px - c.knockout) / px
    vol = realized_vol(data.bars(c.underlying, D1, ..., now()), 30)
    liq = avg_volume(data.bars(c, D1, ..., now()), 20)
    return (ko_dist < KO_MIN_DIST                         # REQ_F_TRB_002
            or c.spread_pct > KO_SPREAD_MAX
            or c.leverage > pc.turbo_exposure_max * 100
            or liq < cfg.turbos.min_liquidity
            or vol > cfg.turbos.max_vol)

def _score(c: Turbo, data: MarketDataProvider) -> Decimal:
    return (Decimal("0.35") * knockout_distance_score(c, data)  # REQ_F_TRB_003
          + Decimal("0.25") * leverage_efficiency(c)
          + Decimal("0.20") * cost_score(c)
          + Decimal("0.20") * expected_move_capture(c, data))

def knockout_distance_score(c, data) -> Decimal:
    """REQ_SDD_ALG_011: sigmoid centred at KO_MIN_DIST."""
    px = data.latest(c.underlying).close
    d = abs(px - c.knockout) / px
    return Decimal(1) / (Decimal(1) + (-(d - KO_MIN_DIST) * 50).exp())
```

### 4.7 `structured_products/` — REQ_F_STP_001..007, REQ_SDS_MOD_008
```python
@frozen
class Decomposition:                                      # REQ_SDD_ALG_012
    equity_equiv: Decimal
    hidden_leverage: Decimal
    worst_case_loss: Decimal
    break_even_prob: Decimal

PAYOFF_DECOMPOSERS: dict[str, Callable[[StructuredProduct], Decomposition | None]] = {
    "AUTOCALL":      _decompose_autocall,    # conditional equity + short vol
    "BARRIER":       _decompose_barrier,     # synthetic stock position
    "CAPITAL_PROT":  _decompose_capital_prot,# bond + call
    "LEV_CERT":      _decompose_lev_cert,    # leveraged derivative exposure
}

def admit(p: StructuredProduct, regime: MarketRegime,
          portfolio: Portfolio) -> Result[Decomposition, str]:
    if regime not in {BULL, SIDEWAYS}:                    # REQ_F_STP_003/004
        return Err("regime_forbidden")
    decomp = PAYOFF_DECOMPOSERS.get(p.payoff, lambda _: None)(p)
    if decomp is None:                                    # REQ_F_STP_002
        return Err("not_decomposable")
    if portfolio.has_turbo_on(p.underlying):              # REQ_F_STP_007
        return Err("stack_with_turbo")
    if portfolio.exposure_pct(STRUCTURED) + p.allocation_pct > STRUCTURED_CAP:
        return Err("cap_breach")
    if portfolio.issuer_concentration(p.issuer) + p.allocation_pct > Decimal("0.25"):
        return Err("issuer_concentration")                # REQ_SDD_ALG_014
    if not stress_pass(decomp):                           # REQ_F_STP_005
        return Err("stress_failed")
    return Ok(decomp)

def stress_pass(d: Decomposition) -> bool:
    """REQ_SDD_ALG_013: −20% crash, vol×3, correlation→1."""
    crash_pnl = d.equity_equiv * Decimal("-0.20") * (Decimal(1) + d.hidden_leverage)
    vol_pnl   = -d.equity_equiv * Decimal("0.30")
    corr_pnl  = -d.equity_equiv * Decimal("0.15")
    return all(p > -d.worst_case_loss for p in (crash_pnl, vol_pnl, corr_pnl))
```

### 4.8 `safety/` (kill switch) — REQ_S_KS_*, REQ_SDS_MOD_010
```python
class StateManager:                                       # single writer
    _state: KillSwitchState = ACTIVE
    _last_transition: datetime = ...
    _audit: AuditSink

    def must_halt(self) -> bool: return self._state == KILL  # O(1) — REQ_SDD_API_003

    def state(self) -> KillSwitchState: return self._state

    def transition(self, target: KillSwitchState,
                   trigger: KillSwitchTrigger) -> None:
        snap = self._audit.snapshot(...)                  # REQ_NF_AUD_001
        self._audit.record_transition(self._state, target, trigger, snap)
        self._state = target
        self._alerts.deliver("ks_state_change", {...})    # REQ_S_KS_007

    def request_recovery(self, op_token: OperatorToken,
                         conditions: RecoveryConditions) -> Result[None, str]:
        if not op_token.valid(): return Err("token_invalid")
        if not conditions.all_met(): return Err("conditions_unmet")
        self.transition(ACTIVE, KillSwitchTrigger(
            INTEGRITY, "manual_recovery", "operator", "DEGRADE", now(), snap.id))
        return Ok(None)


class Monitor:
    def evaluate_financial(self, eq: list[EquityPoint], pc: PhaseConstraints):
        if drawdown_now(eq) > pc.max_drawdown:
            self.sm.transition(KILL, ...)                 # REQ_S_KS_003
        if single_day_loss(eq) > SINGLE_DAY_LOSS:
            self.sm.transition(KILL, ...)                 # REQ_SDD_ALG_006
        if rapid_decline(eq, days=5, pct=Decimal("0.10")):
            self.sm.transition(KILL, ...)                 # REQ_SDD_ALG_007

    def evaluate_strategy_instability(self, registry, recent):
        if backtest_degradation(recent): trigger(STRATEGY, ...)        # REQ_S_KS_004
        if walk_forward_collapse(registry, recent): trigger(STRATEGY, ...)
        if optimizer_reward_collapse(recent): trigger(STRATEGY, ...)

    def evaluate_execution(self, broker_log):
        if rejection_rate(broker_log) > cfg.exec.rejection_threshold:  # REQ_S_KS_005
            trigger(EXECUTION, ...)
        if slippage_anomaly(broker_log): trigger(EXECUTION, ...)
        if missing_data_feed(): trigger(EXECUTION, ...)

    def evaluate_integrity(self, risk_engine, validator, registry):
        if not risk_engine.healthy(): trigger(INTEGRITY, ...)          # REQ_S_KS_006
        if not validator.healthy(): trigger(INTEGRITY, ...)
        if registry.corrupted(): trigger(INTEGRITY, ...)
```

### 4.9 `milestone_controller/` — REQ_F_MIL_001..004, REQ_SDS_MOD_012
```python
DEFAULT_MILESTONES: list[Money] = [Money(d, EUR) for d in [
    2_000, 5_000, 10_000, 20_000, 50_000, 100_000,
    200_000, 500_000, 1_000_000, 2_000_000, 5_000_000]]

@frozen
class MilestoneCrossing:
    target: Money; exposure_increase_pct: Decimal      # 0.10..0.20

class MilestoneController:
    def __init__(self, ms: list[Money], cfg: MilestoneConfig): ...

    def evaluate(self, equity: Money, capflow: CapitalFlow,
                 recent_ks: list[KillSwitchTrigger],
                 perf: PerformanceMetrics) -> MilestoneCrossing | None:
        next_ms = self._next_above(capflow.total_capital() + equity)
        if next_ms is None or equity < next_ms: return None
        if not (perf.stable_returns and perf.low_drawdown
                and perf.strategy_consistency): return None
        if recent_ks: return None                          # REQ_F_MIL_002
        if self._fake_growth(perf):                        # REQ_F_MIL_004
            return None
        return MilestoneCrossing(next_ms,
                                 exposure_increase_pct=Decimal("0.10"))

    def _fake_growth(self, perf: PerformanceMetrics) -> bool:
        """REQ_SDD_ALG_015."""
        return (perf.gain_30d > Decimal("0.30")
                or perf.largest_trade_pct > Decimal("0.50")
                or perf.realized_vol > 2 * perf.rolling_vol_avg)
```

---

## 5. Strategies

### 5.1 Common interface — REQ_SDS_MOD_006
```python
@frozen
class MarketState:
    at: datetime
    portfolio: Portfolio
    constraints: PhaseConstraints
    regime: MarketRegime
    screener_ranking: list[ScoredStock]
    market: MarketDataProvider                  # read-only

class Strategy(Protocol):
    id: StrategyId
    def evaluate(self, state: MarketState) -> list[TradeProposal]: ...
    # REQ_SDD_API_001: read-only over state; no mutation
```

### 5.2 `CoreStrategy` — REQ_F_STR_001
```python
class CoreStrategy:
    id = StrategyId("core_v1")
    def evaluate(self, st: MarketState) -> list[TradeProposal]:
        target = st.constraints.allocation_targets[STOCK]
        cur    = st.portfolio.exposure_pct(STOCK)
        gap    = target - cur
        if gap <= cfg.core.rebalance_band: return []        # low turnover
        # buy from top-ranked screener until gap closes
        proposals: list[TradeProposal] = []
        budget_pct = min(gap, cfg.core.tick_budget_pct)
        for ss in st.screener_ranking:
            if budget_pct <= 0: break
            size = min(budget_pct, cfg.core.max_position_pct)
            proposals.append(self._make(ss.stock, size, st))
            budget_pct -= size
        return proposals
```

### 5.3 `TacticalStrategy` — REQ_F_STR_002
```python
class TacticalStrategy:
    id = StrategyId("tactical_v1")
    def evaluate(self, st: MarketState) -> list[TradeProposal]:
        out = []
        for instr in self._tactical_universe(st):
            sig = self._signal(instr, st)            # trend/breakout/pullback
            if sig is None: continue
            sl = self._stop_loss(sig, st)
            size = self._size_for_risk(sig.target, sl, st)
            out.append(TradeProposal(instr, sig.side, size,
                                     expected_net_profit=tax.net_gain(sig.target_profit),
                                     expected_fees=cost(instr, size, st),
                                     stop_loss=sl,
                                     source_strategy=self.id))
        return out

    def _signal(self, instr, st):
        bars = st.market.bars(instr, D1, st.at-90d, st.at)
        if trend_break(bars) and confirmed(bars):  return Sig(LONG, ...)
        if pullback_to_support(bars):              return Sig(LONG, ...)
        return None
```

### 5.4 `EnsembleStrategy` (Phase 6) — REQ_F_STR_004, REQ_SDD_ALG_010
```python
class EnsembleStrategy:
    id = StrategyId("ensemble_v1")
    def __init__(self, members: list[Strategy], target_vol: Decimal):
        self.members = members
        self.target_vol = target_vol

    def evaluate(self, st: MarketState) -> list[TradeProposal]:
        weights = self._risk_parity_weights()              # REQ_SDD_ALG_010
        scaler  = self.target_vol / portfolio_vol_ann(st.portfolio.curve())
        out = []
        for s, w in zip(self.members, weights):
            for p in s.evaluate(st):
                out.append(p.scaled(w * scaler))
        return out

    def _risk_parity_weights(self) -> list[Decimal]:
        vols = [s.realized_vol() for s in self.members]
        inv  = [Decimal(1) / v for v in vols]
        z    = sum(inv)
        return [i / z for i in inv]
```

---

## 6. Backtesting (`backtesting/`) — REQ_F_BCT_001..009, REQ_SDS_MOD_013

### 6.1 Engine skeleton
```python
@frozen
class BacktestConfig:
    seed: int                                              # REQ_SDS_ARC_005
    start: datetime; end: datetime
    starting_capital: Money
    injection_schedule: list[Injection]                    # REQ_F_BCT_007
    fee_model: FeeModelCfg
    slippage_model: SlippageModelCfg
    tax: TaxConfig

class Backtest:
    def __init__(self, cfg, strategies, data, broker_mock):
        self.clock     = EventClock()                      # REQ_SDS_ARC_006
        self.market    = MarketReplay(data, cfg.start, cfg.end, seed=cfg.seed)
        self.fees      = FeeModel(cfg.fee_model)
        self.slip      = SlippageModel(cfg.slippage_model, seed=cfg.seed)
        self.knockout  = KnockoutSimulator()
        self.divs      = DividendSimulator()
        self.tax       = TaxApply(cfg.tax)
        self.injsched  = InjectionScheduler(cfg.injection_schedule)
        self.portfolio = Portfolio.empty(cfg.starting_capital)
        self.capflow   = CapitalFlow(cfg.starting_capital, [])
        self.strategies = strategies
        # safety + risk reused from L3, but fed by mock broker

    def run(self) -> BacktestResult:
        random.seed(self.cfg.seed)                         # REQ_SDD_ALG_001/005
        for tick in self.market.stream(self.clock):
            self.injsched.maybe_apply(tick.at, self.capflow)
            self.divs.maybe_apply(tick.at, self.portfolio, self.tax)
            for s in self.strategies:
                for p in s.evaluate(self._state(tick)):
                    if not self._gates_pass(p): continue
                    trade = self._simulate(p, tick)
                    self.portfolio.apply(trade, self.tax)  # REQ_F_BCT_006
            self.knockout.maybe_trigger(self.portfolio, tick)  # REQ_F_BCT_004
        return self._result()
```

### 6.2 Walk-forward — REQ_F_BCT_008/009, REQ_SDD_ALG_004
```python
@frozen
class WalkForwardWindow:
    train: timedelta; valid: timedelta; oos: timedelta

WF_BASE     = WalkForwardWindow(train=24m, valid=6m, oos=6m)
WF_PHASE5P  = WalkForwardWindow(train=60m, valid=12m, oos=24m)

def walk_forward(strategy: Strategy, data, period,
                 win: WalkForwardWindow,
                 cfg: BacktestConfig) -> WFResult:
    results = []
    cur = period.start
    while cur + win.train + win.valid + win.oos <= period.end:
        train_r = backtest(strategy, data, cur, cur+win.train, cfg)
        valid_r = backtest(strategy, data, cur+win.train,
                                       cur+win.train+win.valid, cfg)
        oos_r   = backtest(strategy, data, cur+win.train+win.valid,
                                       cur+win.train+win.valid+win.oos, cfg)
        results.append((train_r, valid_r, oos_r))
        cur += win.valid                       # rolling step
    return WFResult(results, collapsed=detect_oos_collapse(results))

def detect_oos_collapse(results) -> bool:
    """OOS Sharpe < 0.5× train Sharpe in any window → collapse."""
    return any(oos.sharpe < Decimal("0.5") * train.sharpe
               for train, _, oos in results)
```

### 6.3 Fee, slippage, dividend, knockout — REQ_F_BCT_002..005
```python
class FeeModel:
    """Broker-parameterized: spread (bps) + commission (% or flat min)."""
    def fees(self, order: Order) -> Money: ...

class SlippageModel:
    """Random component seeded; deterministic for a given seed."""
    def slip(self, order: Order, bar: Bar) -> Decimal: ...

class DividendSimulator:
    """``Dividend.amount_gross`` is **per-share**; the simulator
    multiplies by ``pos.quantity`` before crediting the portfolio.
    Cash is credited gross; the implicit tax liability is captured in
    ``dividends_gross - dividends_after_tax`` and deducted by
    ``equity_after_tax`` (REQ_F_PRT_001). Idempotent on
    ``(instrument_id, pay_date)``."""
    def maybe_apply(self, t, portfolio, tax):
        for pos in portfolio.positions:
            if pos.quantity <= 0: continue
            for d in market.dividends(pos.instrument, t.year):
                if d.pay_date == t:
                    gross_total = d.amount_gross * pos.quantity
                    portfolio.apply_dividend(pos.instrument.id,
                                             gross_total, tax)

class KnockoutSimulator:
    def maybe_trigger(self, portfolio, tick):
        for pos in [p for p in portfolio.positions if isinstance(p.instrument, Turbo)]:
            if barrier_breached(pos.instrument, tick):
                portfolio.close_at_zero(pos)               # REQ_F_TRB_005
```

---

## 7. `strategy_lab/` — REQ_F_MTO_001..008, REQ_SDS_MOD_014

### 7.1 Pipeline orchestration
```python
class LoopController:
    def cycle(self) -> ImprovementReport:
        cands  = self.generator.propose(N=cfg.candidates)        # step 1
        results = [self.backtester.run(c) for c in cands]        # step 2
        evals  = [self.evaluator.compute(r) for r in results]    # step 3 metrics
        kept   = [c for c, e in zip(cands, evals)
                  if self.risk_guard.pass_(e)]                   # step 3 hard gate
        kept   = [c for c in kept
                  if not detect_oos_collapse(c.wf)]              # step 4
        scored = [(c, _score(self.evaluator.metrics_of(c))) for c in kept]
        ranked = sorted(scored, key=lambda x: -x[1])             # step 5
        accepted = self.optimizer.accept(ranked,
                                         baseline=self.registry.current()) # step 6
        for c in accepted:
            self.registry.store(c, self._registry_entry(c))      # step 7
        return self._report(cands, accepted, ranked)             # step 8

def _score(m: Metrics) -> Decimal:
    """REQ_F_MTO_003."""
    return (Decimal("0.4") * m.net_after_tax_return
          + Decimal("0.3") * m.sharpe
          + Decimal("0.2") * m.stability
          + Decimal("0.1") * m.dd_penalty)
```

### 7.2 Risk guard, optimizer, registry
```python
class RiskGuard:
    def pass_(self, m: Metrics) -> bool:
        return (m.max_drawdown <= cfg.dd_phase_limit
                and m.turnover <= cfg.turnover_max
                and m.regime_stability >= cfg.regime_stability_min  # REQ_F_MTO_008
                and m.leverage <= cfg.leverage_cap
                and m.parameter_sensitivity <= cfg.sens_max)        # overfit proxy

class Optimizer:
    def accept(self, ranked, baseline: Metrics | None) -> list[Candidate]:
        out = []
        for c, _ in ranked[: cfg.top_k]:                            # 1..3
            m = c.metrics
            if baseline is None: out.append(c); continue
            if (m.risk <= baseline.risk                             # REQ_F_MTO_006
                and (m.return_ / m.risk) > (baseline.return_/baseline.risk)):
                out.append(c)
        return out

class Registry:
    def store(self, candidate, entry: RegistryEntry) -> None:
        # immutable on validated; experimental flagged separately — REQ_F_MTO_005
        if entry.validated and self._exists_validated(entry.id):
            raise RuntimeError("validated entries are immutable")
        self._db.put(entry)

@frozen
class RegistryEntry:                                                # REQ_SDD_DAT_004
    id: StrategyId; sha: str; config_hash: str; seed: int
    metrics: Metrics; validated: bool; created_at: datetime
```

### 7.3 Generator
```python
class Generator:
    """Claude-assisted. Runtime never invokes — REQ_SDS_MOD_014."""
    def propose(self, N: int) -> list[Candidate]:
        # Reads existing registry, produces N variants.
        # Constraint: structural risk MUST NOT increase (REQ_C_CLA_001).
        ...
```

---

## 8. `portfolio/` — REQ_F_PRT_001..003, REQ_SDS_MOD_011

```python
class Portfolio:
    cash: Money
    positions: dict[InstrumentId, Position]
    realized_gross: Money
    realized_after_tax: Money
    dividends_gross: Money
    dividends_after_tax: Money
    equity_curve: list[EquityPoint]                    # primary = after-tax
    issuer_amounts: dict[str, Money]                   # for SP issuer cap

    def apply(self, t: Trade, tax_engine: TaxApply) -> None:
        pos = self.positions.get(t.order.instrument.id)
        # ...update or open position; on realization compute gross & net
        if realization:
            self.realized_gross     += gross_pnl
            self.realized_after_tax += tax_engine.net_gain(gross_pnl)
        self.cash -= t.price * t.quantity_filled + t.fees
        self._record_equity(now())

    def equity_after_tax(self) -> Money:               # REQ_F_PRT_001
        marked = sum_marked(self.positions, self.market)
        # Cash captures every gross flow (BUY pays out, SELL takes in
        # gross proceeds, dividends credit gross). The implicit tax
        # liability on realized gains and dividends is settled
        # annually in the France CTO regime, not at sale; this method
        # subtracts the unpaid liability so the canonical equity
        # series is what the operator would walk away with after tax.
        tax_owed = (self.realized_gross - self.realized_after_tax) \
                 + (self.dividends_gross - self.dividends_after_tax)
        return self.cash + marked - tax_owed

    def exposure_pct(self, cls: InstrumentClass) -> Decimal:
        marked_cls = sum(self.market.value(p) for p in self.positions.values()
                         if p.instrument.cls == cls)
        eq = self.equity_after_tax().amount
        return Decimal(marked_cls) / eq if eq else Decimal(0)

    def attribution(self) -> list[AttributionRow]:     # Phase 6 — REQ_F_PRT_002
        ...
```

---

## 9. `analytics/` & `dashboard/`

```python
class Analytics:                                       # REQ_NF_LOG_001
    def equity_curve(self) -> list[EquityPoint]: ...
    def drawdown_series(self) -> list[Decimal]: ...
    def exposure_by_class(self) -> dict[InstrumentClass, Decimal]: ...
    def attribution(self) -> list[AttributionRow]: ...

class Dashboard:                                       # REQ_F_DSH_001, REQ_SDS_MOD_015
    """Read-only over Analytics. No trade-execution actions exposed."""
    def render(self) -> View: ...
```

---

## 10. Configuration Schemas (`config/`)

`tax.yaml` — REQ_SDS_CFG_001
```yaml
tax:
  rate: 0.30                 # REQ_SDD_CFG_001
  gate_multiplier: 5         # REQ_SDD_CFG_002
```

`phases.yaml` — REQ_SDS_CFG_001, REQ_SDD_CFG_003
```yaml
phases:
  bounds: [3000, 10000, 50000, 200000, 1000000]
  hysteresis: 0.10
  constraints:
    1: {max_positions: 3,  max_trades_per_month: 4,  ...}
    2: {max_positions: 6,  max_trades_per_month: 8,  ...}
    # ... 3..6 per §4.2 table
```

`kill_switch.yaml` — REQ_SDS_CFG_003, REQ_S_KS_010
```yaml
kill_switch:
  financial:
    single_day_loss: 0.05
    rapid_decline:   {pct: 0.10, days: 5}
  execution:
    rejection_threshold: 0.20
  recovery:
    require_manual_token: true
# loaded once at startup; setattr is rejected at runtime
```

(Other YAMLs follow the same schema-validated pattern; full schemas in
`config/schemas/`.)

---

## 11. `main.py` — Orchestration — REQ_O_001..003

```python
def main() -> int:
    cfg = Config.load_or_exit()                        # REQ_SDS_MOD_001
    clock      = WallClock() if cfg.run.live else EventClock()
    broker     = build_broker(cfg.broker)              # REQ_F_BRK_004
    data       = build_data(cfg.data)
    safety     = SafetyLayer(cfg.kill_switch)
    capflow    = CapitalFlow(cfg.run.starting_capital, [])  # REQ_F_CAP_001
    portfolio  = Portfolio.empty(cfg.run.starting_capital)
    phase_eng  = PhaseEngine(cfg.phases)
    risk       = RiskEngine(cfg.risk, safety)
    tax_eng    = TaxApply(cfg.tax)
    screener   = Screener(cfg.screener)
    strategies = build_strategies(cfg, registry=Registry.read_only())
    monitor    = Monitor(safety, audit=AuditSink(cfg.audit))
    analytics  = Analytics()

    for tick in data.subscribe(cfg.run.symbols):
        with safety.guard():                           # REQ_SDS_ARC_003
            phase = phase_eng.resolve(capflow.total_capital()
                                      + portfolio.equity_after_tax())
            pc = phase_eng.constraints_for(phase)
            ranked = screener.screen(...)
            state = MarketState(tick.at, portfolio, pc, regime_now(),
                                ranked, data)
            for s in strategies:
                for p in s.evaluate(state):
                    if not tax_eng.trade_passes_gate(             # REQ_F_TAX_003
                        p.expected_net_profit, p.expected_fees): continue
                    if not risk.pre_trade(p, portfolio, pc, regime_now()).passed:
                        continue
                    if safety.must_halt(): break
                    res = broker.submit(p.to_order())
                    if res.is_ok():
                        portfolio.apply(broker.fill(res.value), tax_eng)
                        capflow.observe(broker.last_trade())
            risk.post_trade(portfolio.equity_curve, pc)
            monitor.evaluate_all(portfolio, broker, registry, ...)
            analytics.record(...)
    return 0
```

---

## 11.5 Sector Rotation (`wealth_ops/sector_rotator/`) — REQ_F_SCT_001..007, REQ_NF_SCT_001, REQ_SDS_SCT_001..003 (CR-010)

Phase-5+ engine that tilts equity exposure across sectors as the
market regime evolves. Off below phase 5; the phase engine is the
single authority that activates it (REQ_SDS_SCT_002).

```python
# wealth_ops/sector_rotator/taxonomy.py — REQ_F_SCT_005

@dataclass(frozen=True, slots=True)
class SectorTaxonomy:
    """Operator-supplied canonical sector vocabulary. Loaded at
    startup; runtime-immutable (REQ_SDS_INT_004)."""
    allowed: frozenset[str]

    def validate(self, sector: str) -> Result[None, str]:
        if sector in self.allowed:
            return Ok(None)
        return Err(f"data:unknown_sector:{sector}")


# wealth_ops/sector_rotator/regime_sector_bias.py — REQ_F_SCT_002

@dataclass(frozen=True, slots=True)
class RegimeSectorBias:
    """`MarketRegime -> dict[Sector, RelativeWeight]`. Loaded from
    config; mutation forbidden at runtime (REQ_SDS_INT_004)."""
    table: dict[MarketRegime, dict[str, Decimal]]

    def __post_init__(self) -> None:
        for regime, weights in self.table.items():
            total = sum(weights.values(), start=Decimal(0))
            if abs(total - Decimal(1)) > Decimal("1e-9"):
                raise ValueError(
                    f"RegimeSectorBias: weights for {regime} must sum to "
                    f"1.0 +/- 1e-9, got {total}")


# wealth_ops/sector_rotator/policy.py — REQ_F_SCT_003 / 004 / 006

@dataclass(frozen=True, slots=True)
class RotationPolicy:
    min_holding_days: int = 60
    max_rotations_per_quarter: int = 1
    whipsaw_dampener: int = 1   # at most N direction-changes per regime episode

@dataclass(slots=True)
class HoldingState:
    """REQ_SDS_SCT_003 — single mutable cursor; persistable.

    last_entry: when the rotator last assigned weight to a sector.
    last_exit:  when it last removed weight.
    rotations_this_quarter: counter; reset on quarter rollover.
    regime_episode: rolling (MarketRegime, started_at) so the
    whipsaw dampener can detect direction-flips inside one episode.
    """
    last_entry: dict[str, datetime] = field(default_factory=dict)
    last_exit:  dict[str, datetime] = field(default_factory=dict)
    rotations_this_quarter: int = 0
    quarter_started_at: datetime | None = None
    regime_episode: tuple[MarketRegime, datetime] | None = None
    direction_changes_in_episode: int = 0


# models/meta.py extension — REQ_F_SCT_007

@dataclass(frozen=True, slots=True)
class RotationProposal:
    source_regime: MarketRegime
    source_weights: dict[str, Decimal]   # sector -> current relative weight
    dest_weights:   dict[str, Decimal]   # sector -> target  relative weight
    decided_at: datetime
    policy_id: str                       # opaque identity for audit replay


# wealth_ops/sector_rotator/rotator.py

@dataclass(slots=True)
class SectorRotator:
    bias: RegimeSectorBias
    taxonomy: SectorTaxonomy
    policy: RotationPolicy
    state: HoldingState
    policy_id: str

    def evaluate(self, st: MarketState, phase: Phase) -> tuple[RotationProposal, ...]:
        # REQ_SDS_SCT_002: phase engine is the single activator.
        if phase < Phase.FIVE: return ()

        regime = st.regime
        target = self.bias.table.get(regime)
        if target is None: return ()                  # unknown regime: silent

        # REQ_F_SCT_005: drop unknown sectors emitted by the screener.
        current = self._current_weights(st.portfolio, st.screener_ranking)
        for sector in current:
            if isinstance(self.taxonomy.validate(sector), Err):
                return ()                             # surface as a config error elsewhere

        # REQ_F_SCT_004: whipsaw dampener.
        self._update_regime_episode(regime, st.at)
        if self.state.direction_changes_in_episode > self.policy.whipsaw_dampener:
            return ()

        # REQ_F_SCT_006: rotation-cap check.
        self._roll_quarter(st.at)
        if self.state.rotations_this_quarter >= self.policy.max_rotations_per_quarter:
            return ()

        # REQ_F_SCT_003: holding-period check on each sector flagged
        # for exit.
        flagged_for_exit = [s for s, w in current.items()
                            if target.get(s, Decimal(0)) < w]
        for sector in flagged_for_exit:
            since_entry = (st.at - self.state.last_entry.get(sector, EPOCH)).days
            if since_entry < self.policy.min_holding_days:
                return ()                             # at least one exit blocks the whole rotation

        # Build the provenance-rich proposal (REQ_F_SCT_007).
        proposal = RotationProposal(
            source_regime=regime,
            source_weights=dict(current),
            dest_weights=dict(target),
            decided_at=st.at,
            policy_id=self.policy_id,
        )
        # Mutate the cursor (REQ_SDS_SCT_003 — single writer).
        self.state.rotations_this_quarter += 1
        for sector, w in target.items():
            if w > current.get(sector, Decimal(0)):
                self.state.last_entry[sector] = st.at
            elif w < current.get(sector, Decimal(0)):
                self.state.last_exit[sector] = st.at
        return (proposal,)
```

The proposal is consumed by the strategy layer the same way it
consumes `TradeProposal` rows: the existing risk / tax / safety
gates evaluate per-sector trades implied by the rotation, and the
broker fills them. The rotator never calls `BrokerAdapter.submit`
directly (REQ_SDS_FLO_001 / REQ_SDS_SCT_001).

---

## 11.6 Persistence Layer (`persistence/`) — REQ_F_PER_001..010, REQ_NF_PER_001, REQ_SDS_PER_001..004 (CR-008)

SQLite-backed system-of-record. Single DB file; WAL mode; one
writer (the trading process) plus N readers (web UI / inspection).
The only module that imports `sqlite3` is `connection.py`
(REQ_F_PER_010 / REQ_SDS_PER_001).

```python
# persistence/connection.py — REQ_SDS_PER_004
import sqlite3            # the ONLY sqlite3 import in the codebase
from pathlib import Path

@dataclass(slots=True)
class Connection:
    """Thin wrapper around sqlite3.Connection with PRAGMA setup
    + categorised-Err translation."""
    db_path: Path
    busy_timeout_ms: int = 5000

    @classmethod
    def open(cls, db_path: Path, *, busy_timeout_ms: int = 5000) -> Result[Connection, str]:
        db_path.parent.mkdir(parents=True, exist_ok=True)
        try:
            raw = sqlite3.connect(str(db_path), isolation_level=None, timeout=busy_timeout_ms / 1000)
            raw.execute("PRAGMA journal_mode=WAL")
            raw.execute("PRAGMA synchronous=NORMAL")
            raw.execute("PRAGMA foreign_keys=ON")
            raw.execute(f"PRAGMA busy_timeout={busy_timeout_ms}")
        except sqlite3.Error as e:
            return Err(f"persistence:open_failed:{db_path}:{e}")
        return Ok(cls(db_path=db_path, busy_timeout_ms=busy_timeout_ms, _raw=raw))


# persistence/migrations/runner.py — REQ_SDS_PER_003 + REQ_F_PER_004
@dataclass(slots=True)
class MigrationRunner:
    """Idempotent + SHA-locked migration runner."""
    conn: Connection
    migrations_dir: Path

    def run(self, *, dry_run: bool = False) -> Result[list[str], str]:
        """Apply all pending migrations in lexicographic order.
        Returns the list of applied filenames (or would-be applied
        on dry_run). Refuses to start if any already-applied
        migration's SHA-256 has changed."""
        # 1. ensure schema_migrations table exists.
        # 2. read applied: dict[filename, sha256] from the table.
        # 3. for each on-disk file in sorted(glob("*.sql")):
        #    - if filename in applied and sha != applied[filename]:
        #          return Err("persistence:migration_sha_mismatch:<file>")
        #    - if filename in applied: skip.
        #    - else: pending.append((filename, sha, sql))
        # 4. if dry_run: return Ok([f for f, _, _ in pending])
        # 5. for each pending: execute inside transaction, record
        #    in schema_migrations on success.
        ...


# persistence/repositories.py — REQ_F_PER_002 + REQ_SDS_PER_002
@dataclass(slots=True)
class PortfolioRepository:
    """One read method per query the engine issues; one write
    method per state transition."""
    conn: Connection

    def append_equity_point(self, account_id: AccountId, point: EquityPoint) -> Result[None, str]: ...
    def equity_curve(self, account_id: AccountId) -> Result[tuple[EquityPoint, ...], str]: ...
    def upsert_position(self, account_id: AccountId, pos: Position) -> Result[None, str]: ...
    def positions(self, account_id: AccountId) -> Result[dict[InstrumentId, Position], str]: ...
    # Each method wraps writes in BEGIN IMMEDIATE ... COMMIT (REQ_F_PER_003);
    # sqlite3 exceptions translated to "persistence:locked" / "integrity"
    # / "not_found" / "corrupt" (REQ_SDS_PER_002).


@dataclass(slots=True)
class RegistryRepository:
    """REQ_F_PER_006 — operator-token-authenticated promotion."""
    conn: Connection
    token_verifier: HmacOperatorTokenVerifier

    def request_promotion(
        self,
        strategy_id: StrategyId,
        account_id: AccountId,
        operator_token: str,
        rationale: str,
    ) -> Result[None, str]:
        if not self.token_verifier.verify(operator_token):
            return Err("registry:token_invalid")
        # 1. fetch entry.
        # 2. mark validated=True.
        # 3. append audit row to registry_promotions:
        #    (strategy_id, account_id, promoted_by, promoted_at,
        #     promoter_token_hash, promotion_rationale).
        # 4. commit.
        ...


@dataclass(slots=True)
class BacktestResultRepository:
    """REQ_F_PER_007 — archive keyed on (strategy_id, git_sha,
    config_hash, seed). Identical tuple SHALL return an identical
    BacktestResult on read."""
    conn: Connection

    def archive(self, account_id: AccountId, result: BacktestResult,
                git_sha: str, config_hash: str, seed: int) -> Result[None, str]: ...
    def lookup(self, strategy_id: StrategyId, git_sha: str,
               config_hash: str, seed: int) -> Result[BacktestResult, str]: ...


@dataclass(slots=True)
class KillSwitchSnapshotRepository:
    """REQ_F_PER_008 — drop-in replacement for FileSnapshotSink
    behind the existing SnapshotSink Protocol."""
    conn: Connection

    def write(self, snapshot: AuditSnapshot) -> Result[None, str]: ...
    def get(self, snapshot_id: SnapshotId) -> Result[AuditSnapshot, str]: ...


# persistence/mappers.py — REQ_F_PER_005
def equity_point_to_row(p: EquityPoint, account_id: AccountId) -> dict:
    return {
        "account_id": account_id,
        "at":          p.at.isoformat(),
        "equity_gross_amount": str(p.equity_gross.amount),
        "equity_gross_currency": p.equity_gross.currency.value,
        "equity_after_tax_amount": str(p.equity_after_tax.amount),
        "equity_after_tax_currency": p.equity_after_tax.currency.value,
        "drawdown_pct": str(p.drawdown_pct),
    }

def row_to_equity_point(row: dict) -> EquityPoint:
    return EquityPoint(
        at=datetime.fromisoformat(row["at"]),
        equity_gross=Money(Decimal(row["equity_gross_amount"]),
                           Currency(row["equity_gross_currency"])),
        equity_after_tax=Money(Decimal(row["equity_after_tax_amount"]),
                               Currency(row["equity_after_tax_currency"])),
        drawdown_pct=Decimal(row["drawdown_pct"]),
    )


# persistence/migrations/0001_init.sql — REQ_F_PER_009 (account_id everywhere)
CREATE TABLE schema_migrations (
    filename TEXT PRIMARY KEY,
    sha256   TEXT NOT NULL,
    applied_at TEXT NOT NULL
);

CREATE TABLE equity_points (
    account_id TEXT NOT NULL DEFAULT 'default',
    at TEXT NOT NULL,
    equity_gross_amount TEXT NOT NULL,
    equity_gross_currency TEXT NOT NULL,
    equity_after_tax_amount TEXT NOT NULL,
    equity_after_tax_currency TEXT NOT NULL,
    drawdown_pct TEXT NOT NULL,
    PRIMARY KEY (account_id, at)
);

CREATE TABLE strategy_registry (
    account_id TEXT NOT NULL DEFAULT 'default',
    strategy_id TEXT NOT NULL,
    git_sha TEXT NOT NULL,
    config_hash TEXT NOT NULL,
    seed INTEGER NOT NULL,
    metrics_json TEXT NOT NULL,
    validated INTEGER NOT NULL DEFAULT 0,
    created_at TEXT NOT NULL,
    notes TEXT NOT NULL DEFAULT '',
    PRIMARY KEY (account_id, strategy_id)
);

CREATE TABLE registry_promotions (
    account_id TEXT NOT NULL DEFAULT 'default',
    strategy_id TEXT NOT NULL,
    promoted_by TEXT NOT NULL,
    promoted_at TEXT NOT NULL,
    promoter_token_hash TEXT NOT NULL,
    promotion_rationale TEXT NOT NULL,
    PRIMARY KEY (account_id, strategy_id, promoted_at)
);

CREATE TABLE backtest_results (
    account_id TEXT NOT NULL DEFAULT 'default',
    strategy_id TEXT NOT NULL,
    git_sha TEXT NOT NULL,
    config_hash TEXT NOT NULL,
    seed INTEGER NOT NULL,
    result_json TEXT NOT NULL,
    archived_at TEXT NOT NULL,
    PRIMARY KEY (account_id, strategy_id, git_sha, config_hash, seed)
);

-- ... ks_snapshots, trade_rationales, holding_state, fundamentals,
-- hypotheses, capital_flow_injections — same shape: account_id +
-- aggregate-specific columns.
```

The Phase-5 implementation slice ships the connection wrapper,
the migration runner, the `0001_init.sql` migration, and the four
load-bearing repositories (Portfolio, Registry, KillSwitchSnapshot,
BacktestResult) plus the FileSnapshotSink migration shim. The
remaining repositories (TradeRationale / HoldingState /
Fundamentals / Hypothesis) land alongside their consuming CRs
(CR-015 / CR-010-followup / CR-014 / CR-002 implementation in
Phase 6).

---

## 11.7 Multi-Account Orchestration (`accounts/`) — REQ_F_ACC_001..010, REQ_NF_ACC_001, REQ_SDS_ACC_001..004 (CR-006, design-only)

`accounts/` is the L7 fan-out introduced by CR-006. The Phase-6
implementation lands the code; this section pins the data shapes,
the dispatch algorithm, and the Protocol boundaries so the Phase-6
slice can begin without re-litigating design.

```python
# trading_system/accounts/account.py
@dataclass(frozen=True, slots=True)
class Account:
    """Top-level container for a single account's pipeline.

    The frozen-identity fields are immutable; the runtime references
    cursors (broker handle, portfolio, capital_flow, milestone state)
    live on separately-owned mutable objects whose lifecycle is
    bounded by the AccountRegistry.
    """
    id: AccountId                       # REQ_F_ACC_001
    broker: BrokerAdapter
    portfolio: Portfolio
    capital_flow: CapitalFlow
    phase_engine: PhaseEngine           # per-account phase (REQ_F_ACC_004)
    tax_model: TaxModel                 # per-account tax (REQ_F_ACC_005)
    risk_overlay: RiskConfig            # tightenable; floored by system (REQ_F_ACC_006)
    operator_token_account_id: str      # token-claim binding (REQ_F_ACC_010)
```

```python
# trading_system/accounts/tax_model.py — REQ_SDS_ACC_003
@runtime_checkable
class TaxModel(Protocol):
    def apply_realized(self, gain: Money, position_meta: PositionMeta)\
        -> Result[Money, str]: ...
    def apply_dividend(self, amount: Money, position_meta: PositionMeta)\
        -> Result[Money, str]: ...

@dataclass(frozen=True, slots=True)
class FranceCTOTaxModel:
    """REQ_C_TAX_001 default — 30% flat PFU on realized gains and
    dividends. Unchanged from Phase-5 tax/ semantics; the dataclass
    is the Protocol-conforming wrapper so per-account dispatch picks
    the right implementation."""
    rate: Decimal = Decimal("0.30")
    def apply_realized(self, gain, _meta):
        if gain.amount <= 0:
            return Ok(gain)           # losses pass through gross
        net = gain * (Decimal(1) - self.rate)
        return Ok(net)
    def apply_dividend(self, amount, _meta):
        net = amount * (Decimal(1) - self.rate)
        return Ok(net)
```

```python
# trading_system/accounts/registry.py — REQ_F_ACC_002, REQ_SDS_ACC_002
@dataclass(slots=True)
class AccountRegistry:
    _accounts: dict[AccountId, Account]

    def tick(self, now: datetime) -> None:
        # Deterministic lex-by-id fan-out (REQ_F_ACC_002).
        for acct_id in sorted(self._accounts):
            acct = self._accounts[acct_id]
            run_account_pipeline(acct, now)
        # Household aggregation runs AFTER every per-account tick
        # so cross-account state observable inside the tick is the
        # previous tick's snapshot (REQ_SDS_ACC_002).
        self._refresh_portfolio_group()

    def add(self, account: Account) -> Result[None, str]:
        if account.id in self._accounts:
            return Err(f"accounts:duplicate_id:{account.id}")
        self._accounts[account.id] = account
        return Ok(None)

    def get(self, account_id: AccountId) -> Option[Account]:
        a = self._accounts.get(account_id)
        return Some(a) if a is not None else Nothing()
```

```python
# trading_system/accounts/group.py — REQ_F_ACC_007, REQ_SDS_ACC_002
@dataclass(slots=True)
class PortfolioGroup:
    """Read-only household aggregator. No mutation methods —
    rebuilds from the registry on each call so it cannot drift
    from per-account state."""
    registry: AccountRegistry

    def household_equity(self) -> Money:
        # Currency-normalised sum across accounts. The base currency
        # is the system default (config/system.yaml); per-account
        # values are converted via FX at the household tick boundary.
        total = Money(Decimal(0), system_base_currency())
        for acct in self.registry.list():
            total = total + fx_convert(
                acct.portfolio.equity_after_tax(), system_base_currency()
            )
        return total

    def household_drawdown(self) -> Decimal:
        curve = self._aggregate_curve()
        return drawdown_from_curve(curve)

    def exposure_by_instrument(self) -> dict[InstrumentId, Decimal]:
        out: dict[InstrumentId, Decimal] = {}
        for acct in self.registry.list():
            for inst_id, exposure in acct.portfolio.exposure_by_instrument():
                out[inst_id] = out.get(inst_id, Decimal(0)) + exposure
        return out
```

```python
# trading_system/accounts/cross_account_risk.py — REQ_F_ACC_008, REQ_SDS_ACC_004
def gate(
    proposal: TradeProposal,
    *,
    target_account: Account,
    group: PortfolioGroup,
    cap_pct: Decimal,
) -> Result[None, str]:
    """Single-asset concentration check across the household.

    Runs AFTER per-account RiskEngine.pre_trade so the per-account
    gates short-circuit cheaper failures first. In a single-account
    deployment (one entry in the registry) the function is a no-op
    — REQ_NF_ACC_001 backwards compatibility.
    """
    if group.registry.size() == 1:
        return Ok(None)
    instr = proposal.instrument.id
    current = group.exposure_by_instrument().get(instr, Decimal(0))
    projected = current + proposal.signed_exposure()
    eq = group.household_equity().amount
    if eq <= 0:
        return Err(f"risk:cross_account_concentration:{instr}:zero_equity")
    if abs(projected) / eq > cap_pct:
        return Err(f"risk:cross_account_concentration:{instr}")
    return Ok(None)
```

```python
# trading_system/accounts/household_drawdown_trigger.py — REQ_F_ACC_009
@dataclass(slots=True)
class HouseholdDrawdownTrigger:
    group: PortfolioGroup
    degrade_pct: Decimal     # default 0.12
    kill_pct: Decimal        # min of active accounts' phase drawdown floors

    def evaluate(self) -> Option[KillSwitchTrigger]:
        dd = self.group.household_drawdown()
        if dd >= self.kill_pct:
            return Some(KillSwitchTrigger(
                category=TriggerCategory.FINANCIAL,
                severity="KILL",
                code="financial:household_drawdown:kill",
                message=f"household dd {dd} >= {self.kill_pct}",
            ))
        if dd >= self.degrade_pct:
            return Some(KillSwitchTrigger(
                category=TriggerCategory.FINANCIAL,
                severity="DEGRADE",
                code="financial:household_drawdown:degrade",
                message=f"household dd {dd} >= {self.degrade_pct}",
            ))
        return Nothing()
```

**Single-account backwards compatibility (REQ_F_ACC_003 / REQ_NF_ACC_001).**
On startup `main.py` looks for `config/accounts.yaml`; when absent,
it constructs a single `Account(id=AccountId("default"), …)` from
the legacy `system.yaml` + `phases.yaml` + `risk.yaml` files and
registers it. The dashboard's existing single-account view renders
unchanged. The persistence layer's `account_id` columns already hold
`"default"` (REQ_F_PER_009 / REQ_SDD_PER_008), so no migration runs
when CR-006's Phase-6 code lands.

---

## 11.8 Remote Notifications (`notifications/`) — REQ_F_NOT_001..008, REQ_NF_NOT_001..003, REQ_SDS_NOT_001..004 (CR-001, design-only)

Design-only — code lands in Phase 6. This section pins the
Protocol shapes, the payload union, the approval-gate state
machine, and the fan-out retry policy so the Phase-6 slice
opens against settled contracts.

```python
# trading_system/notifications/payloads.py — REQ_F_NOT_001 / REQ_NF_NOT_003
@dataclass(frozen=True, slots=True)
class KillSwitchEvent:
    snapshot_id: SnapshotId
    state_from: KillSwitchState
    state_to: KillSwitchState
    trigger_code: str
    severity: Literal["DEGRADE", "KILL", "RECOVERY"]
    summary: str            # minimum-necessary; rationale lives in persistence

@dataclass(frozen=True, slots=True)
class TradeApprovalRequest:
    request_id: str          # deterministic: SHA256(account_id|proposal_hash)
    account_id: AccountId
    instrument: InstrumentId
    side: Side
    quantity: Decimal
    expected_loss: Money
    rationale_digest: str    # one line; full text in persistence (CR-015)
    requested_at: datetime
    expires_at: datetime

@dataclass(frozen=True, slots=True)
class ApprovalResponse:
    request_id: str
    approved: bool
    operator_token: str      # HMAC; never persisted raw (REQ_F_NOT_005)
    responded_at: datetime

@dataclass(frozen=True, slots=True)
class Summary:
    schedule: Literal["daily", "weekly", "monthly"]
    account_id: AccountId
    as_of: datetime
    equity_after_tax: Money
    exposure: Mapping[InstrumentClass, Decimal]
    top_realizations: tuple[RealizationLine, ...]
    pending_milestones: tuple[str, ...]
    last_improvement_digest: str

@dataclass(frozen=True, slots=True)
class AnomalyAlert:
    code: str                # e.g. "broker:rejection_rate_spike"
    severity: Literal["INFO", "WARN", "URGENT"]
    account_id: AccountId
    message: str
    at: datetime

@dataclass(frozen=True, slots=True)
class Error:
    code: str
    detail: str
    at: datetime

NotificationPayload = (
    KillSwitchEvent | TradeApprovalRequest | Summary | AnomalyAlert | Error
)
```

```python
# trading_system/notifications/channel.py — REQ_F_NOT_001 / REQ_SDS_NOT_001
@runtime_checkable
class NotificationChannel(Protocol):
    def deliver(self, payload: NotificationPayload) -> Result[None, str]: ...

# AlertChannel becomes a narrowed sub-Protocol for the safety layer.
@runtime_checkable
class AlertChannel(Protocol):
    """Restricted contract consumed by `safety/`. Implementations of
    NotificationChannel that accept KillSwitchEvent SHALL satisfy this
    Protocol structurally."""
    def deliver(self, payload: KillSwitchEvent) -> Result[None, str]: ...
```

```python
# trading_system/notifications/approval.py — REQ_F_NOT_004 / REQ_F_NOT_005
@dataclass(slots=True)
class ApprovalGate:
    fanout: NotificationFanOut
    verifier: HmacOperatorTokenVerifier
    response_inbox: ResponseInbox      # poll-or-webhook source
    approval_threshold: Money          # configurable per phase
    timeout_seconds: int = 60

    def evaluate(
        self,
        proposal: TradeProposal,
        *,
        account_id: AccountId,
    ) -> Result[None, str]:
        # Gate only kicks in for high-stakes proposals.
        if proposal.expected_loss <= self.approval_threshold:
            return Ok(None)
        req = build_request(proposal, account_id)
        self.fanout.dispatch(req)               # async / fire-and-forget
        deadline = now() + timedelta(seconds=self.timeout_seconds)
        while now() < deadline:
            resp = self.response_inbox.poll(req.request_id)
            match resp:
                case Some(response):
                    return self._verify(response, req)
                case Nothing():
                    sleep_short()
        return Err(f"notifications:approval_timeout:{req.request_id}")  # default-deny

    def _verify(
        self,
        response: ApprovalResponse,
        req: TradeApprovalRequest,
    ) -> Result[None, str]:
        # HMAC verification with account-id claim (REQ_SDD_ACC_007).
        match self.verifier.verify(response.operator_token, account_id=req.account_id):
            case False:
                return Err("registry:token_invalid")
            case True:
                pass
        if not response.approved:
            return Err(f"notifications:approval_denied:{req.request_id}")
        # Persist audit row with SHA-256(token) — never the raw token.
        token_hash = hashlib.sha256(response.operator_token.encode("utf-8")).hexdigest()
        approvals_repo.record(req, response, token_hash)
        return Ok(None)
```

```python
# trading_system/notifications/fanout.py — REQ_F_NOT_008 / REQ_SDS_NOT_004
@dataclass(slots=True)
class NotificationFanOut:
    channels: tuple[NotificationChannel, ...]
    retry_policy: RetryPolicy = RetryPolicy(max_attempts=3, base_delay=1.0)

    def dispatch(self, payload: NotificationPayload) -> None:
        # Parallel one-task-per-channel; observation order is sorted by
        # channel name so test logs are deterministic.
        ordered = sorted(self.channels, key=lambda c: c.__class__.__name__)
        for ch in ordered:
            spawn(self._deliver_with_retry, ch, payload)

    def _deliver_with_retry(self, ch, payload):
        for attempt in range(self.retry_policy.max_attempts):
            match ch.deliver(payload):
                case Ok(_):
                    return
                case Err(reason):
                    log_structured(
                        channel=ch.__class__.__name__,
                        payload_kind=type(payload).__name__,
                        attempt=attempt,
                        error_category=categorise(reason),
                    )
                    sleep(self.retry_policy.delay_for(attempt))
        # Permanently failed; engine path is unaffected (REQ_NF_NOT_001).
```

```python
# trading_system/notifications/digest.py — REQ_F_NOT_006 / REQ_NF_NOT_002
@dataclass(slots=True)
class SummaryPublisher:
    schedules: tuple[Literal["daily", "weekly", "monthly"], ...]
    portfolio_reader: PortfolioReader      # read-only
    analytics: Analytics                    # read-only
    registry_reader: RegistryReader        # read-only

    def render(
        self,
        schedule: Literal["daily", "weekly", "monthly"],
        *,
        now: datetime,
        account_id: AccountId,
    ) -> Summary:
        # Deterministic: same inputs ⇒ byte-identical Summary after
        # canonicalisation (sorted keys, fixed ISO timestamp format,
        # Decimal as canonical string). REQ_NF_NOT_002 verified by
        # snapshot tests.
        equity = self.analytics.equity_after_tax(account_id=account_id, as_of=now)
        exposure = self.analytics.exposure_by_class(account_id=account_id, as_of=now)
        ...
        return Summary(
            schedule=schedule,
            account_id=account_id,
            as_of=now,
            equity_after_tax=equity,
            exposure=exposure,
            top_realizations=...,
            pending_milestones=...,
            last_improvement_digest=...,
        )
```

**Bundled channel adapters (REQ_F_NOT_002).**
- `channels/local_log.py` — `LocalLogChannel(path)`: writes one JSON line per
  payload; the conformance baseline always satisfies `NotificationChannel`.
- `channels/email.py` — `EmailNotificationChannel(smtp_host, port, user,
  password_env, from_addr, recipients)`: stdlib `email.message` + `smtplib`;
  payload rendered through `payloads.render_for_email(payload)`.
- `channels/slack.py` — `SlackNotificationChannel(webhook_url_env)`: posts
  Block Kit JSON to the Slack incoming-webhook URL via `urllib.request`
  (no `requests` / `aiohttp` dependency — matches the
  `EmailNotificationChannel` stdlib-only pattern). The constructor takes
  the env-var *name* (default `TRADING_BOT_SLACK_WEBHOOK_URL`); the URL is
  read lazily so the value never appears in logs (REQ_NF_NOT_003 /
  REQ_SDD_NOT_007). Per-payload Block Kit layouts are documented + closed
  in this section so two deployments produce identical message bodies
  for identical payloads (parallel to REQ_NF_NOT_002's canonical-body
  determinism). Rate limits handled by the fan-out's exponential-backoff
  retry (REQ_F_NOT_008 mirror of REQ_SDD_ERR_005).

**Wiring with `safety/alert_system.py`.** The KS path keeps its existing
`AlertChannel`-narrowed surface — `safety/` consumes a `NotificationFanOut`
filtered to channels whose `deliver` accepts `KillSwitchEvent`. Operators
running today's KS-only config keep working unchanged (REQ_F_NOT_003).

**Persistence integration.** Approval-flow audit rows persist through a new
`TradeApprovalAuditRepository` under `persistence.repositories.approvals`,
created when CR-001 Phase-6 code lands. The schema slot is reserved here so
the migration runs as `0002_approvals.sql` against CR-008's already-shipped
foundation (no Phase-5 migration runs now — schema is design-only).

---

## 11.9 Web Interface (`webui/`) — REQ_F_WEB_001..010, REQ_NF_WEB_001..002, REQ_SDS_WEB_001..004 (CR-004, design-only)

Design-only — code lands in Phase 6. This section pins the HTTP server
shape, the route catalogue, the auth wiring, the async-job pattern, and
the idempotency / canonical-response invariants so the Phase-6 slice
opens against settled contracts.

```python
# trading_system/webui/auth.py — REQ_F_WEB_005 / REQ_SDD_ACC_007
@dataclass(slots=True)
class WebAuth:
    """HMAC-verifier wrapper that knows about CR-006 account-id claims."""

    verifier: HmacOperatorTokenVerifier

    def require_account(self, request: Request, account_id: AccountId)\
        -> Result[None, str]:
        token = request.headers.get("Authorization", "").removeprefix("Bearer ")
        if not self.verifier.verify(token, account_id=account_id):
            return Err("registry:token_invalid")
        return Ok(None)

    def require_household(self, request: Request) -> Result[None, str]:
        token = request.headers.get("Authorization", "").removeprefix("Bearer ")
        # "household" is the sentinel claim defined by REQ_SDD_ACC_007.
        if not self.verifier.verify(token, account_id="household"):
            return Err("registry:token_invalid")
        return Ok(None)
```

```python
# trading_system/webui/schemas.py — REQ_NF_WEB_002 canonical serialisation
@dataclass(frozen=True, slots=True)
class LiveStateResponse:
    account_id: AccountId
    as_of: datetime
    ks_state: KillSwitchState
    phase: Phase
    open_positions_count: int
    equity_after_tax: str   # canonical Decimal string
    recent_decisions: tuple[DecisionLine, ...]

# All response dataclasses ship with a render_canonical() helper that
# produces sorted-key JSON with fixed timestamp + Decimal formatting,
# so REQ_NF_WEB_002 byte-identical replays are exact.
```

```python
# trading_system/webui/routes/registry.py — REQ_F_WEB_004 / REQ_SDS_WEB_002
def post_promote(
    request: Request,
    strategy_id: StrategyId,
    *,
    auth: WebAuth,
    registry: RegistryRepository,
    verifier: HmacOperatorTokenVerifier,
    fanout: NotificationFanOut,
    idempotency: IdempotencyRepository,
) -> JsonResponse:
    body = request.json()
    account_id = AccountId(body["account_id"])

    # Idempotency check (REQ_F_WEB_008).
    idem_key = request.headers.get("Idempotency-Key", "")
    if idem_key:
        prior = idempotency.lookup(account_id=account_id, key=idem_key)
        if isinstance(prior, Ok):
            return JsonResponse.from_canonical(prior.value)

    # Auth check (REQ_F_WEB_005 / REQ_SDS_WEB_002).
    match auth.require_account(request, account_id):
        case Err(reason):
            return JsonResponse.error(401, reason)
        case Ok(_):
            pass

    operator_token = request.headers["X-Operator-Token"]
    rationale = body["rationale"]

    # Delegate to the persistence layer; HTTP does NOT inline semantics.
    res = registry.request_promotion(
        strategy_id,
        operator_token,
        verifier=verifier,
        operator_id=body["operator_id"],
        rationale=rationale,
        account_id=account_id,
    )
    match res:
        case Err(reason):
            return JsonResponse.error(403 if reason == "registry:token_invalid" else 409, reason)
        case Ok(_):
            pass

    # Notify operators (REQ_F_WEB_006).
    fanout.dispatch(AnomalyAlert(
        code="webui:registry_promotion",
        severity="INFO",
        account_id=account_id,
        message=f"strategy {strategy_id} validated by {body['operator_id']}",
        at=now(),
    ))

    # Build canonical response + record idempotency.
    response = {"promoted": True, "strategy_id": str(strategy_id)}
    if idem_key:
        idempotency.record(account_id=account_id, key=idem_key, response=response)
    return JsonResponse.from_canonical(response)
```

```python
# trading_system/webui/job_queue.py — REQ_F_WEB_009 / REQ_SDS_WEB_003
@dataclass(slots=True)
class JobQueue:
    """In-process v1 (single-operator MVP). Jobs persist through CR-008
    so the queue survives a restart."""

    repo: BacktestJobRepository           # CR-008 Phase-6 slot
    backtest_repo: BacktestResultRepository
    engine: BacktestEngine                # offline; never touches BrokerAdapter

    def submit(self, spec: BacktestSpec, *, account_id: AccountId) -> JobId:
        job_id = JobId(uuid4().hex)
        self.repo.create(job_id, spec, account_id=account_id, status="queued")
        spawn(self._run, job_id)
        return job_id

    def status(self, job_id: JobId) -> Result[JobStatus, str]:
        return self.repo.get_status(job_id)

    def _run(self, job_id: JobId) -> None:
        spec = self.repo.get_spec(job_id).unwrap()
        self.repo.set_status(job_id, "running")
        try:
            result = self.engine.run(spec)
        except Exception as e:
            self.repo.set_status(job_id, f"failed:{e}")
            return
        # Persist through the existing repository (REQ_F_PER_007).
        self.backtest_repo.archive(
            result,
            strategy_id=spec.strategy_id,
            git_sha=spec.git_sha,
            config_hash=spec.config_hash,
            seed=spec.seed,
            account_id=spec.account_id,
        )
        self.repo.set_status(job_id, "succeeded")
```

```python
# trading_system/webui/idempotency.py — REQ_F_WEB_008 / REQ_SDS_WEB_004
@dataclass(slots=True)
class IdempotencyStore:
    """CR-008-backed; survives restarts."""

    repo: IdempotencyRepository           # CR-008 Phase-6 slot
    ttl_seconds: int = 86_400

    def lookup(
        self, *, account_id: AccountId, key: str
    ) -> Result[dict, str]:
        return self.repo.get(account_id=account_id, key=key, ttl_seconds=self.ttl_seconds)

    def record(
        self, *, account_id: AccountId, key: str, response: dict
    ) -> Result[None, str]:
        return self.repo.put(account_id=account_id, key=key, response=response)
```

**HTTP server shape (REQ_F_WEB_001 / REQ_SDS_WEB_001).** The bundled
implementation is `wsgiref.simple_server` (dev) and `http.server` (thin
worker). The trading process spawns the HTTP server in a child process /
thread so an HTTP crash does not propagate (REQ_NF_WEB_001). A
kill-the-webui regression test SHALL kill the HTTP child while the
trading process runs and verify trade decisions continue unaffected.

**Import-graph audit (REQ_F_WEB_007).** A test SHALL walk every `.py` file
under `trading_system/webui/` and assert that none of them import from
`trading_system.execution`, `BrokerAdapter`, or any concrete broker
adapter class. Mirrors the existing REQ_F_PER_010 audit for the
persistence layer.

**Persistence integration (REQ_F_WEB_010).** Two new repositories join
CR-008 in Phase 6: `BacktestJobRepository` (job header / status) and
`IdempotencyRepository` (idempotency-store). The schema slots are
reserved here; Phase-6 migration adds `0003_webui.sql` against the
already-shipped CR-008 foundation. No Phase-5 migration runs now.

---

## 11.10 Quant Hypothesis Layer (`strategy_lab/quant/`) — REQ_F_QNT_001..006, REQ_NF_QNT_001..002, REQ_SDS_QNT_001..004 (CR-002, design-only)

Design-only — code lands in Phase 6. This section pins the dataclass
shapes, the five-gate validator ordering, the overfitting helpers, and
the library state machine so Phase-6 implementation has zero design
surface to relitigate.

```python
# trading_system/strategy_lab/quant/hypothesis.py — REQ_F_QNT_001
HypothesisId = NewType("HypothesisId", str)

class HypothesisState(StrEnum):
    PENDING = "pending"
    VALIDATED = "validated"
    REJECTED = "rejected"

class Direction(StrEnum):
    POSITIVE = "positive"
    NEGATIVE = "negative"
    TWO_TAILED = "two_tailed"

@dataclass(frozen=True, slots=True)
class DatasetWindow:
    start: datetime
    end: datetime
    frequency: str    # e.g. "1d", "1h"

@dataclass(frozen=True, slots=True)
class Hypothesis:
    id: HypothesisId
    claim: str                         # operator-readable claim
    falsification_criterion: str       # what would falsify the claim
    dataset_window: DatasetWindow
    metric: str                        # e.g., "adjusted_sharpe"
    expected_direction: Direction
    operator_rationale: str
    created_at: datetime
    state: HypothesisState = HypothesisState.PENDING

    def __post_init__(self) -> None:
        for f in ("claim", "falsification_criterion", "metric",
                  "operator_rationale"):
            if not getattr(self, f).strip():
                raise ValueError(f"Hypothesis.{f} must be non-empty")
        if self.dataset_window.end <= self.dataset_window.start:
            raise ValueError("DatasetWindow.end must be > start")

@dataclass(frozen=True, slots=True)
class HypothesisResult:
    hypothesis_id: HypothesisId
    outcome: HypothesisState           # always VALIDATED or REJECTED
    confidence_band: tuple[Decimal, Decimal]  # lower / upper
    decided_at: datetime
    rejection_reason: str = ""          # empty when outcome=VALIDATED
```

```python
# trading_system/strategy_lab/quant/validator.py — REQ_F_QNT_004 / REQ_SDS_QNT_002
@dataclass(slots=True)
class HypothesisValidator:
    """Five gates in strict order — first-fail short-circuits the rest."""

    bounds_table: Mapping[str, tuple[Decimal, Decimal]]
    metric_vocabulary: frozenset[str]   # legal `Hypothesis.metric` values
    min_window_for_intraday_days: int = 1

    def validate(self, h: Hypothesis) -> Result[None, str]:
        # Gate 1: structural — every required field non-empty (enforced
        # by Hypothesis.__post_init__, but re-verified here for defence
        # in depth and to surface a categorised Err rather than a panic).
        if not _structural_ok(h):
            return Err(f"hypothesis:structural:{_missing_field(h)}")
        # Gate 2: bounds — every numeric parameter cited in claim is in
        # the operator-configured plausible range.
        match _check_bounds(h, self.bounds_table):
            case Err(field):
                return Err(f"hypothesis:bounds:{field}")
            case Ok(_):
                pass
        # Gate 3: falsifiable — criterion is testable.
        if not _is_falsifiable(h):
            return Err("hypothesis:not_falsifiable")
        # Gate 4: metric alignment — claim metric matches Hypothesis.metric
        # and is in the engine's metric vocabulary.
        if h.metric not in self.metric_vocabulary:
            return Err(f"hypothesis:metric_mismatch:unknown_metric:{h.metric}")
        if not _claim_mentions_metric(h):
            return Err(f"hypothesis:metric_mismatch:claim_metric_drift")
        # Gate 5: dataset sanity — window non-empty, ends ≤ now, long enough.
        if h.dataset_window.end > now():
            return Err("hypothesis:bad_window:future_end")
        if _window_too_short(h, self.min_window_for_intraday_days):
            return Err("hypothesis:bad_window:too_short_for_timescale")
        return Ok(None)
```

```python
# trading_system/strategy_lab/quant/library.py — REQ_F_QNT_002 / REQ_SDS_QNT_003
@dataclass(slots=True)
class HypothesisLibrary:
    """Append-only registry over CR-008's HypothesisRepository."""

    repo: HypothesisRepository

    def store(self, h: Hypothesis) -> Result[None, str]:
        match self.repo.get(h.id):
            case Ok(Some(_)):
                return Err(f"hypothesis:duplicate_id:{h.id}")
            case _:
                pass
        # Only PENDING insertions are allowed at this entry point.
        if h.state is not HypothesisState.PENDING:
            return Err(f"hypothesis:bad_initial_state:{h.state}")
        return self.repo.append(h)

    def transition(
        self,
        hypothesis_id: HypothesisId,
        new_state: HypothesisState,
        reason: str,
    ) -> Result[None, str]:
        if new_state is HypothesisState.PENDING:
            return Err("hypothesis:bad_transition:cannot_revert_to_pending")
        # Persisted as a new audit row linked to the original id.
        return self.repo.record_transition(hypothesis_id, new_state, reason)

    def get(self, hypothesis_id: HypothesisId) -> Result[Option[Hypothesis], str]:
        return self.repo.get(hypothesis_id)

    def list_by_state(
        self, state: HypothesisState
    ) -> Result[tuple[Hypothesis, ...], str]:
        # Deterministic iteration by created_at ASC (REQ_NF_QNT_002).
        return self.repo.list_by_state(state, order_by="created_at ASC")

    def list_for_strategy(
        self, strategy_id: StrategyId
    ) -> Result[tuple[Hypothesis, ...], str]:
        # Cross-join through the ImprovementReport.hypothesis_ids tuple
        # persisted alongside RegistryEntry.
        return self.repo.list_for_strategy(strategy_id)
```

```python
# trading_system/strategy_lab/quant/runner.py — REQ_SDS_QNT_002
@dataclass(slots=True)
class HypothesisRunner:
    """Orchestrates validator → backtester → evaluator → library
    transition. Wraps the existing strategy_lab.backtester so the
    runtime view of the meta-loop is unchanged."""

    validator: HypothesisValidator
    backtester: BacktesterWrapper       # offline; reuses backtesting/
    evaluator: Evaluator                # consumes REQ_F_QNT_006 overfitting metrics
    library: HypothesisLibrary

    def run(
        self, hypothesis: Hypothesis, *, dataset: Dataset, seed: int
    ) -> Result[HypothesisResult, str]:
        # Step 1: validator (REQ_F_QNT_004) — first-fail short-circuit.
        match self.validator.validate(hypothesis):
            case Err(reason):
                self.library.transition(
                    hypothesis.id, HypothesisState.REJECTED, reason
                )
                return Ok(HypothesisResult(
                    hypothesis_id=hypothesis.id,
                    outcome=HypothesisState.REJECTED,
                    confidence_band=(Decimal(0), Decimal(0)),
                    decided_at=now(),
                    rejection_reason=reason,
                ))
            case Ok(_):
                pass
        # Step 2: backtester — deterministic Python simulation.
        bt_result = self.backtester.run(hypothesis, dataset=dataset, seed=seed)
        # Step 3: evaluator — applies REQ_F_QNT_006 overfitting gates.
        metrics = self.evaluator.evaluate(bt_result, hypothesis)
        # Step 4: classify outcome.
        decided = _decide(metrics, hypothesis)        # PASS / FAIL / INCONCLUSIVE
        if decided is HypothesisState.VALIDATED:
            self.library.transition(
                hypothesis.id, HypothesisState.VALIDATED,
                f"backtest passed; adjusted_sharpe={metrics.adjusted_sharpe}",
            )
        else:
            reason = f"overfitting_or_metric_fail:{_decision_reason(metrics)}"
            self.library.transition(
                hypothesis.id, HypothesisState.REJECTED, reason
            )
        return Ok(HypothesisResult(
            hypothesis_id=hypothesis.id,
            outcome=decided,
            confidence_band=metrics.confidence_band(),
            decided_at=now(),
            rejection_reason=("" if decided is HypothesisState.VALIDATED
                              else reason),
        ))
```

```python
# trading_system/strategy_lab/quant/overfitting.py — REQ_F_QNT_006 / REQ_SDS_QNT_004
def parameter_to_data_ratio(metrics: StrategyMetrics) -> Decimal:
    """Returns n_params / n_train_periods; the optimizer rejects > ratio_max."""
    if metrics.n_train_periods <= 0:
        return Decimal("Infinity")
    return Decimal(metrics.n_params) / Decimal(metrics.n_train_periods)

def adjusted_sharpe(metrics: StrategyMetrics) -> Decimal:
    """Degrees-of-freedom Sharpe adjustment per REQ_F_QNT_006."""
    ratio = parameter_to_data_ratio(metrics)
    denom_sq = Decimal(1) + Decimal("0.5") * ratio
    return metrics.sharpe / denom_sq.sqrt()

def information_coefficient(
    train_metrics: StrategyMetrics, oos_metrics: StrategyMetrics
) -> Decimal:
    """Pearson IC between train and OOS for the metric vector."""
    return _pearson(
        _vector(train_metrics),
        _vector(oos_metrics),
    )

def overfitting_gate(
    metrics: StrategyMetrics,
    *,
    ratio_max: Decimal = Decimal("0.10"),
    ic_floor: Decimal = Decimal("0.30"),
) -> Result[None, str]:
    if parameter_to_data_ratio(metrics) > ratio_max:
        return Err(f"overfitting:parameter_to_data_ratio:{ratio_max}")
    if metrics.information_coefficient < ic_floor:
        return Err(f"overfitting:low_information_coefficient:{ic_floor}")
    return Ok(None)
```

**StrategyMetrics extension (REQ_F_QNT_006).** Three new fields land on
`StrategyMetrics` in Phase 6: `n_params: int` (count of free parameters),
`n_train_periods: int` (sample size of the training window),
`information_coefficient: Decimal` (Pearson IC between train and OOS).
Existing fields are unchanged; the `parameter_sensitivity` field
becomes computable from the IC instead of being hand-set.

**`ImprovementReport.hypothesis_ids` (REQ_F_QNT_005).** The
`ImprovementReport` dataclass gains a `hypothesis_ids: tuple[HypothesisId,
...]` field. The registry promotion path SHALL refuse to promote a
strategy whose backing `ImprovementReport` has an empty `hypothesis_ids`
tuple — enforced server-side in `RegistryRepository.request_promotion`
when CR-002 Phase-6 code lands. The traceability matrix gains a
warning for any registry entry whose `hypothesis_ids` is empty.

**Loop integration (REQ_SDS_QNT_002).** `strategy_lab/loop_controller.py`
gains a step-zero hook:

```python
def cycle(self) -> Result[ImprovementReport, str]:
    # Step 0 (new, CR-002): drain PENDING hypotheses through the runner.
    pending = self.library.list_by_state(HypothesisState.PENDING).unwrap()
    for h in pending:
        self.runner.run(h, dataset=self.dataset, seed=self.seed)
    # Steps 1-8 unchanged — generator now consumes VALIDATED hypotheses.
    ...
```

**Operator notification (REQ_NF_QNT_001 / CR-001 integration).** A
rejected hypothesis SHALL trigger a CR-001 `AnomalyAlert` with
`code="mto:hypothesis_rejected"`, `severity="INFO"`, and a body
carrying `(hypothesis_id, rejection_reason)`. The fan-out is
fire-and-forget — meta-loop cycles SHALL NOT block on the
notification.

**Persistence schema (Phase 6 migration 0004_quant.sql).** Two tables:
`hypotheses` (id PRIMARY KEY, account_id, claim, falsification_criterion,
dataset_window_start, dataset_window_end, dataset_window_frequency,
metric, expected_direction, operator_rationale, created_at, current_state);
`hypothesis_transitions` (audit log: hypothesis_id, new_state, reason,
transitioned_at, PRIMARY KEY (hypothesis_id, transitioned_at)). The
schema slot is reserved here; no Phase-5 migration runs.

**Offline-only invariant (REQ_NF_QNT_001).** An import-graph audit
SHALL walk every `.py` file in `trading_system/` and assert that no
file outside `trading_system/strategy_lab/` imports
`trading_system.strategy_lab.quant`. Mirrors the existing
`strategy_lab/` runtime boundary (REQ_SDS_MOD_014). The traceability
tool's `--check` mode SHALL include this audit when the Phase-6 code
lands.

---

## 11.11 Regime Detection (`regime/`) — REQ_F_RGM_001..006, REQ_NF_RGM_001, REQ_SDS_RGM_001..002 (CR-013)

Pseudo-code for the Phase-5 implementation slice. The detector is a
pure function over bars + config; the transition tracker carries the
single mutable cursor; the only side effect is the
`SafetyLayer.raise_trigger` call when a transition is confirmed.

```python
# trading_system/regime/config.py — REQ_F_RGM_006
@dataclass(frozen=True, slots=True)
class RegimeConfig:
    ma_short: int = 50
    ma_long: int = 200
    vol_window: int = 60
    vol_high_percentile: Decimal = Decimal("0.90")
    vol_low_percentile: Decimal = Decimal("0.75")
    sideways_threshold: Decimal = Decimal("0.02")
    confirmation_periods: int = 2
    bar_source: str = "synthetic_eu"

    def __post_init__(self) -> None:
        if self.ma_short >= self.ma_long:
            raise ValueError(
                f"RegimeConfig.ma_short ({self.ma_short}) must be < ma_long ({self.ma_long})"
            )
        if not (Decimal(0) <= self.vol_low_percentile <= self.vol_high_percentile <= Decimal(1)):
            raise ValueError("RegimeConfig vol percentile ordering invalid")
        if self.confirmation_periods < 1:
            raise ValueError(
                f"RegimeConfig.confirmation_periods must be >= 1, got {self.confirmation_periods}"
            )
```

```python
# trading_system/regime/detector.py — REQ_F_RGM_001..003, REQ_NF_RGM_001
# Public tie-break ordering — tests assert on this constant directly.
RULE_ORDER: tuple[str, ...] = ("HIGH_VOL", "BEAR", "BULL", "SIDEWAYS")

@dataclass(slots=True)
class RegimeDetector:
    config: RegimeConfig

    def evaluate(self, bars: Sequence[Bar]) -> Result[MarketRegime, str]:
        if len(bars) < self.config.ma_long:
            return Err(f"regime:insufficient_bars:{len(bars)}<{self.config.ma_long}")
        closes = [b.close for b in bars]
        ma_s = _mean(closes[-self.config.ma_short:])
        ma_l = _mean(closes[-self.config.ma_long:])
        vol_today = _realized_volatility(closes[-self.config.vol_window:])
        vol_hist = _rolling_vol_series(closes, self.config.vol_window)
        vol_high = _percentile(vol_hist, self.config.vol_high_percentile)
        latest_price = closes[-1]
        # Tie-break order: HIGH_VOL > BEAR > BULL > SIDEWAYS.
        if vol_today > vol_high:
            return Ok(MarketRegime.HIGH_VOL)
        if ma_s < ma_l:
            return Ok(MarketRegime.BEAR)
        # BULL gate: MA crossover up AND vol below the "noisy" band.
        vol_low = _percentile(vol_hist, self.config.vol_low_percentile)
        if ma_s > ma_l and vol_today < vol_low:
            return Ok(MarketRegime.BULL)
        # SIDEWAYS: tight MA convergence relative to price.
        if abs(ma_s - ma_l) < self.config.sideways_threshold * latest_price:
            return Ok(MarketRegime.SIDEWAYS)
        # Default fall-through: BULL if MA up (even with vol mid-band), else BEAR.
        return Ok(MarketRegime.BULL if ma_s >= ma_l else MarketRegime.BEAR)
```

```python
# trading_system/regime/transition.py — REQ_F_RGM_004, REQ_F_RGM_005
@dataclass(frozen=True, slots=True)
class TransitionEvent:
    from_regime: MarketRegime
    to_regime: MarketRegime
    at: datetime
    confirmation_periods: int

@dataclass(slots=True)
class TransitionTracker:
    """Single mutable cursor over (current_regime, consecutive_count).
    REQ_SDS_RGM_002 — only mutable element of the package."""

    confirmation_periods: int
    _current: MarketRegime | None = None
    _candidate: MarketRegime | None = None
    _candidate_count: int = 0

    def observe(self, regime: MarketRegime, at: datetime) -> Option[TransitionEvent]:
        if self._current is None:
            # First observation: seed cursor; no transition yet.
            self._current = regime
            return Nothing()
        if regime == self._current:
            # Stable — reset the candidate window.
            self._candidate = None
            self._candidate_count = 0
            return Nothing()
        # Different from current — count consecutive same-flavour observations.
        if self._candidate == regime:
            self._candidate_count += 1
        else:
            self._candidate = regime
            self._candidate_count = 1
        if self._candidate_count >= self.confirmation_periods:
            event = TransitionEvent(
                from_regime=self._current,
                to_regime=regime,
                at=at,
                confirmation_periods=self.confirmation_periods,
            )
            self._current = regime
            self._candidate = None
            self._candidate_count = 0
            return Some(event)
        return Nothing()
```

```python
# trading_system/regime/bar_source.py — REQ_F_RGM_006 default source
@runtime_checkable
class BarSource(Protocol):
    def bars(self, *, end: datetime, window: int) -> Sequence[Bar]: ...

@dataclass(slots=True)
class SyntheticEUComposite:
    """Derives a synthetic 'EU equity composite' from the screener's
    universe — equal-weight average of the screener's top-N stocks
    over the requested window. No extra data dependency."""
    screener: Screener
    universe: tuple[Stock, ...]
    data: MarketDataProvider
    top_n: int = 20

    def bars(self, *, end: datetime, window: int) -> Sequence[Bar]:
        scored = self.screener.screen(self.universe, self.data, ...)
        top = scored[: self.top_n]
        # Average close of the top-N stocks per timestamp; OHLCV
        # aggregated likewise.
        return _composite_bars(top, self.data, end=end, window=window)
```

```python
# Wiring into safety/ — REQ_F_RGM_005
# main.py / loop step (executed after market-data ingestion, before strategies):
bars = bar_source.bars(end=clock.now(), window=detector.config.ma_long + detector.config.vol_window)
match detector.evaluate(bars):
    case Ok(regime):
        match transition_tracker.observe(regime, at=clock.now()):
            case Some(event):
                safety_layer.raise_trigger(KillSwitchTrigger(
                    category=TriggerCategory.STRATEGY,
                    code="regime_transition",
                    message=f"regime transitioned from {event.from_regime} to {event.to_regime}",
                    severity="DEGRADE",
                    snapshot_id=safety.snapshot.write(...).unwrap(),
                ))
            case Nothing():
                pass
        # Hand the regime to the rest of the runtime.
        sector_rotator.evaluate(market_state.with_regime(regime), phase=...)
        structured_products.admit(product, regime=regime, ...)
    case Err(reason):
        # Insufficient history → skip regime gating this tick.
        log_structured(reason=reason, category="regime:insufficient_history")
```

**Persistence integration.** A new `TransitionRepository` joins CR-008
under `persistence.repositories.regime` in the implementation slice.
Schema (`0002_regime.sql`):
```sql
CREATE TABLE transitions (
    account_id            TEXT NOT NULL DEFAULT 'default',
    at                    TEXT NOT NULL,
    from_regime           TEXT NOT NULL,
    to_regime             TEXT NOT NULL,
    confirmation_periods  INTEGER NOT NULL,
    snapshot_id           TEXT NOT NULL,
    PRIMARY KEY (account_id, at)
);
```

**Restart rehydration.** On startup, `TransitionTracker.from_persistence(repo,
account_id)` SHALL read the most-recent transition row and seed
`_current` with that row's `to_regime`. Subsequent bars run through
the detector + tracker normally — no special handling for the first
tick after restart beyond seeding the cursor.

---

## 11.12 Fundamentals Provider (`data/fundamentals/`) — REQ_F_FND_001..005, REQ_NF_FND_001, REQ_SDS_FND_001 (CR-014)

Phase-5 implementation pseudo-code. The provider satisfies the existing
`MarketDataProvider` Protocol so the screener consumes fundamentals
through the same surface it already uses; CR-014 adds no new Protocol
boundary.

```python
# trading_system/data/fundamentals/config.py — REQ_F_FND_003
@dataclass(frozen=True, slots=True)
class FundamentalsConfig:
    csv_path: Path = Path("data/seed_fundamentals.csv")
    max_age_days: int = 547    # ~18 months

    def __post_init__(self) -> None:
        if self.max_age_days < 1:
            raise ValueError(
                "FundamentalsConfig.max_age_days must be >= 1, "
                f"got {self.max_age_days}"
            )
```

```python
# trading_system/data/fundamentals/csv_provider.py — REQ_F_FND_001..005
@dataclass(slots=True)
class CSVFundamentalsProvider:
    """CSV-backed implementation of MarketDataProvider's
    `fundamentals(...)` only. Every other method returns
    `Err("data:not_supported:csv_only")` so a mis-wired caller fails
    fast rather than receiving silent empties."""

    config: FundamentalsConfig
    _snapshot: dict[InstrumentId, Fundamentals] = field(default_factory=dict, init=False)

    def __post_init__(self) -> None:
        self._snapshot = _load_csv(self.config)

    def refresh(self) -> Result[None, str]:
        """Re-read the CSV — the only mutation hook (REQ_NF_FND_001).
        Intended for operator tooling / tests; the runtime should
        instantiate the provider once at startup."""
        try:
            self._snapshot = _load_csv(self.config)
        except _CsvLoadError as e:
            return Err(str(e))
        return Ok(None)

    def fundamentals(self, instrument: Instrument) -> Result[Fundamentals, str]:
        f = self._snapshot.get(instrument.id)
        if f is None:
            return Err(f"data:not_found:fundamentals:{instrument.id}")
        return Ok(f)

    # Unsupported MarketDataProvider methods — fail fast (REQ_F_FND_001).
    def bars(self, instrument, timeframe, start, end):
        return Err("data:not_supported:csv_only")
    def latest(self, instrument):
        return Err("data:not_supported:csv_only")
    def dividends(self, instrument, year):
        return Err("data:not_supported:csv_only")
```

```python
# trading_system/data/fundamentals/composite.py — REQ_F_FND_004
@dataclass(slots=True)
class CompositeFundamentalsProvider:
    """Try each delegate in registration order; first Ok wins.
    If every delegate fails, return the LAST Err so the operator
    sees the most-specific error category."""

    delegates: tuple[MarketDataProvider, ...]

    def fundamentals(self, instrument: Instrument) -> Result[Fundamentals, str]:
        if not self.delegates:
            return Err("data:not_supported:composite_empty")
        last_err: str = ""
        for d in self.delegates:
            match d.fundamentals(instrument):
                case Ok(f):
                    return Ok(f)
                case Err(reason):
                    last_err = reason
        return Err(last_err)

    # Other methods follow the same first-Ok / last-Err pattern.
    def bars(self, instrument, timeframe, start, end):
        return _first_ok_last_err(
            d.bars(instrument, timeframe, start, end) for d in self.delegates
        )
    # ... latest / dividends analogous
```

**CSV schema + load semantics (REQ_F_FND_002 / REQ_F_FND_003).**
The loader uses stdlib `csv.DictReader`, validates the header against
the required column set, and for each row:

  1. Parses `instrument_id` (stripped, non-empty).
  2. Parses each numeric column via `Decimal(value.strip())`; failure
     surfaces as `data:csv_malformed:<instrument_id>:<column>`.
  3. Constructs a `Money(free_cash_flow_amount, Currency(currency))`.
  4. Parses `as_of_date` via `datetime.date.fromisoformat`.
  5. Rejects rows where `(today - as_of_date).days > max_age_days`
     with `data:stale:<instrument_id>:<as_of_date>`.
  6. Constructs a `Fundamentals(...)` dataclass — the dataclass'
     `__post_init__` catches negative values.

Schema-drift errors (missing header column, mistyped column) SHALL be
raised at construction time, not at query time (REQ_F_FND_005). The
loader raises `_CsvLoadError` for these cases; the public constructor
re-raises so the operator sees a fail-fast startup.

**Persistence joins (REQ_SDS_FND_001 / CR-008 follow-up).** Once a
`FundamentalsRepository` lands in CR-008 (slot is reserved in §3.22),
operators can opt into a "load CSV once into SQLite, query from
SQLite thereafter" wiring — useful for the CR-004 web UI's
fundamentals view. The CSV path stays canonical for v1 replay; the
SQLite path is an indexed-read companion.

---

## 11.13 Trade Rationale Audit Trail (CR-015) — REQ_F_RAT_001..005, REQ_SDS_RAT_001

Phase-5 v1: in-memory `TradeRationale` rows alongside the `Trade` log
on `BacktestResult`. The live-mode persistence target is CR-008's
`TradeRationaleRepository` slot (Phase-6 follow-up).

```python
# trading_system/models/rationale.py — REQ_F_RAT_001..005
@dataclass(frozen=True, slots=True)
class TradeRationale:
    trade_id: TradeId
    strategy_id: StrategyId
    strategy_version: str        # git SHA or registry-entry id
    signal_reason: str           # strategy's free-form rationale
    risk_approval: Mapping[str, str]   # gate-name -> verdict reason
    tax_gate_decision: str       # "<gross> > 5 * <fees> after tax = pass"
    improvement_report_id: str   # empty when hand-curated
    decided_at: datetime

    def __post_init__(self) -> None:
        if not self.trade_id:
            raise ValueError("TradeRationale.trade_id must be non-empty")
        if not self.strategy_id:
            raise ValueError("TradeRationale.strategy_id must be non-empty")
```

```python
# trading_system/backtesting/result.py — REQ_F_RAT_004
@dataclass(frozen=True, slots=True)
class BacktestResult:
    # ... existing fields ...
    rationales: tuple[TradeRationale, ...] = ()

    def __post_init__(self) -> None:
        # Existing invariants ...
        if self.rationales and len(self.rationales) != len(self.trades):
            raise ValueError(
                "BacktestResult.rationales length must match trades length "
                f"(rationales={len(self.rationales)}, trades={len(self.trades)})"
            )
```

```python
# trading_system/analytics/engine.py extension — REQ_SDS_RAT_001
def rationale_for(
    result: BacktestResult, trade_id: TradeId
) -> Option[TradeRationale]:
    """Public read surface — consumers go through analytics rather
    than reaching into BacktestResult.rationales directly, so the
    lookup stays stable across persistence transitions (in-memory
    v1 → CR-008's TradeRationaleRepository live-mode)."""
    for r in result.rationales:
        if r.trade_id == trade_id:
            return Some(r)
    return Nothing()
```

**Gate-name vocabulary (REQ_SDD_RAT_002).** The risk engine's
`risk_approval` mapping uses these stable keys so audit consumers
can rely on a fixed taxonomy:

  - `tax_gate` — `expected_net_profit > 5 × fees` decision.
  - `kill_switch` — `safety.must_halt()` short-circuit verdict.
  - `risk_per_trade` — per-trade risk band check.
  - `stop_loss` — mandatory stop-loss presence.
  - `class_cap` — allocation-bucket cap check.
  - `correlation` — correlation-with-existing-positions gate.
  - `regime` — regime-engine gate (consumes CR-013's `MarketRegime`).
  - `cross_account_concentration` — CR-006's household gate (when
    enabled by the registry size).

Each value SHALL be a free-form string but SHALL conventionally
follow `"<metric>=<value>; threshold=<value>; verdict=<pass|reject>"`.
The dashboard / web UI render these unchanged.

**Persistence join (REQ_SDS_RAT_001).** v1 ships in-memory only —
`BacktestResult.rationales` lives for the lifetime of the result
object. The CR-008 `TradeRationaleRepository` slot (reserved in
§11.6) lands in a Phase-6 migration `0003_rationale.sql` schema
`trade_rationales(account_id, trade_id PRIMARY KEY, strategy_id,
strategy_version, signal_reason, risk_approval_json,
tax_gate_decision, improvement_report_id, decided_at)`. The
in-memory v1 mappers are designed so a future repository row is a
1:1 mapping — `risk_approval` serialises to a JSON string for the
SQLite column.

---

## 11.14 Currency Hedging (`wealth_ops/fx_hedger/`) — REQ_F_FXH_001..006, REQ_NF_FXH_001, REQ_SDS_FXH_001..002 (CR-011)

Phase-5 v1: pure-function exposure + proposals + an append-only
ledger of `FXForward` rows. The risk engine + dashboard wiring is a
Phase-6 follow-up; v1 ships the algorithmic core + the data shape.

```python
# trading_system/wealth_ops/fx_hedger/forward.py — REQ_F_FXH_005
class FXForwardState(StrEnum):
    OPEN = "open"
    CLOSED = "closed"

ForwardId = NewType("ForwardId", str)

@dataclass(frozen=True, slots=True)
class HedgeProposal:
    currency: Currency           # the non-base currency being hedged
    base_currency: Currency
    exposure_amount: Money       # base-currency notional being hedged
    target_hedge_ratio: Decimal  # 0 < ratio <= 1 from policy
    decided_at: datetime

    def hedged_notional(self) -> Money:
        return self.exposure_amount * self.target_hedge_ratio


@dataclass(frozen=True, slots=True)
class FXForward:
    id: ForwardId
    currency: Currency
    base_currency: Currency
    notional: Money                # in base currency
    entry_fx_rate: Decimal         # 1 base = entry_fx_rate target
    opened_at: datetime
    state: FXForwardState
    exit_fx_rate: Decimal | None = None
    closed_at: datetime | None = None

    def __post_init__(self) -> None:
        if self.currency == self.base_currency:
            raise ValueError("FXForward currency must differ from base_currency")
        if self.entry_fx_rate <= 0:
            raise ValueError(f"FXForward.entry_fx_rate must be > 0, got {self.entry_fx_rate}")
        if self.state is FXForwardState.CLOSED:
            if self.exit_fx_rate is None or self.closed_at is None:
                raise ValueError("CLOSED FXForward requires exit_fx_rate + closed_at")
            if self.exit_fx_rate <= 0:
                raise ValueError(f"FXForward.exit_fx_rate must be > 0, got {self.exit_fx_rate}")
```

```python
# trading_system/wealth_ops/fx_hedger/policy.py — REQ_F_FXH_004
@dataclass(frozen=True, slots=True)
class HedgePolicy:
    threshold_pct: Decimal = Decimal("0.05")
    target_hedge_ratio: Decimal = Decimal("0.80")
    rebalance_frequency: Literal["daily", "weekly", "monthly"] = "monthly"

    def __post_init__(self) -> None:
        if not (Decimal(0) <= self.threshold_pct <= Decimal(1)):
            raise ValueError(...)
        if not (Decimal(0) < self.target_hedge_ratio <= Decimal(1)):
            raise ValueError(...)
```

```python
# trading_system/wealth_ops/fx_hedger/exposure.py — REQ_F_FXH_002
def compute_fx_exposure(
    positions: Sequence[MarkedPosition],
    *,
    base_currency: Currency,
    household_equity: Money,
) -> Mapping[Currency, Decimal]:
    """Pure function. Returns share of household_equity (in
    base_currency terms) held in each non-base currency. Zero-share
    currencies are omitted. The caller is responsible for marking
    positions to base_currency *before* invocation — this function
    does NOT do FX conversion."""
    out: dict[Currency, Decimal] = {}
    for pos in positions:
        if pos.currency == base_currency:
            continue
        share = pos.value_in_base.amount / household_equity.amount
        out[pos.currency] = out.get(pos.currency, Decimal(0)) + share
    return {c: s for c, s in out.items() if s > 0}
```

```python
# trading_system/wealth_ops/fx_hedger/hedger.py — REQ_F_FXH_003
@dataclass(slots=True)
class FXHedger:
    policy: HedgePolicy

    def propose_hedges(
        self,
        exposures: Mapping[Currency, Decimal],
        *,
        household_equity: Money,
        base_currency: Currency,
        now: datetime,
    ) -> tuple[HedgeProposal, ...]:
        proposals: list[HedgeProposal] = []
        # Iterate by currency code so the proposal tuple is
        # deterministic across runs (REQ_NF_FXH_001).
        for currency in sorted(exposures, key=lambda c: c.value):
            share = exposures[currency]
            if share <= self.policy.threshold_pct:
                continue
            exposure_amount = household_equity * share
            proposals.append(
                HedgeProposal(
                    currency=currency,
                    base_currency=base_currency,
                    exposure_amount=exposure_amount,
                    target_hedge_ratio=self.policy.target_hedge_ratio,
                    decided_at=now,
                )
            )
        return tuple(proposals)
```

```python
# trading_system/wealth_ops/fx_hedger/ledger.py — REQ_F_FXH_005, REQ_F_FXH_006
@dataclass(slots=True)
class FXHedgeLedger:
    """Append-only ledger; single mutable element of the package."""

    _forwards: list[FXForward] = field(default_factory=list)
    _next_id: int = 1

    def open(
        self,
        proposal: HedgeProposal,
        *,
        entry_fx_rate: Decimal,
        opened_at: datetime,
    ) -> FXForward:
        forward = FXForward(
            id=ForwardId(f"fwd-{self._next_id}"),
            currency=proposal.currency,
            base_currency=proposal.base_currency,
            notional=proposal.hedged_notional(),
            entry_fx_rate=entry_fx_rate,
            opened_at=opened_at,
            state=FXForwardState.OPEN,
        )
        self._forwards.append(forward)
        self._next_id += 1
        return forward

    def close(
        self,
        forward_id: ForwardId,
        *,
        exit_fx_rate: Decimal,
        closed_at: datetime,
    ) -> Result[Money, str]:
        for i, f in enumerate(self._forwards):
            if f.id != forward_id:
                continue
            if f.state is FXForwardState.CLOSED:
                return Err(f"fxh:already_closed:{forward_id}")
            closed = FXForward(
                id=f.id, currency=f.currency, base_currency=f.base_currency,
                notional=f.notional, entry_fx_rate=f.entry_fx_rate,
                opened_at=f.opened_at, state=FXForwardState.CLOSED,
                exit_fx_rate=exit_fx_rate, closed_at=closed_at,
            )
            self._forwards[i] = closed
            pnl = mark(closed, exit_fx_rate)
            return Ok(pnl)
        return Err(f"fxh:not_found:{forward_id}")

    def realized_pnl_gross(self) -> Money: ...
    def realized_pnl_after_tax(self, *, tax_rate: Decimal = Decimal("0.30")) -> Money:
        gross = self.realized_pnl_gross()
        if gross.amount > 0:
            return gross * (Decimal(1) - tax_rate)
        return gross   # losses pass through pre-tax (REQ_F_FXH_006)


def mark(forward: FXForward, current_fx_rate: Decimal) -> Money:
    """Daily mark-to-market in base currency (REQ_F_FXH_005).
    Pure function: identical inputs ⇒ identical output."""
    delta = current_fx_rate / forward.entry_fx_rate - Decimal(1)
    return forward.notional * delta
```

**Persistence path (Phase-6 follow-up).** CR-008's
`FXHedgeLedgerRepository` slot SHALL persist every `FXForward` row
to a `fx_forwards(account_id, forward_id PRIMARY KEY, currency,
base_currency, notional_amount, notional_currency, entry_fx_rate,
opened_at, state, exit_fx_rate, closed_at)` schema in migration
`0005_fxh.sql`. v1 ships in-memory only — the row shape is
designed for a 1:1 mapping when the migration lands.

---

## 11.15 Portfolio Management (`portfolio_manager/`) — REQ_F_PMG_001..008, REQ_SDS_PMG_001..002 (CR-005)

Phase-5 v1: algorithmic core only. The runtime trade-decision
wiring is a Phase-6 follow-up alongside CR-006.

```python
# trading_system/portfolio_manager/proposal.py — REQ_F_PMG_001 / REQ_F_PMG_006
Cadence = Literal["intraday", "daily", "weekly", "monthly", "quarterly"]
RebalanceDirection = Literal["increase", "decrease"]

@dataclass(frozen=True, slots=True)
class RebalanceProposal:
    """Higher-level proposal: bring a bucket's exposure back to its
    phase target. A downstream sizer (Phase-6 runtime wiring)
    converts this into per-instrument TradeProposal rows."""
    bucket: AllocationBucket
    current_pct: Decimal
    target_pct: Decimal
    drift: Decimal                 # current - target (signed)
    direction: RebalanceDirection
    cadence: Cadence

    def __post_init__(self) -> None:
        if not (Decimal(0) <= self.current_pct <= Decimal(1)):
            raise ValueError(...)
        if not (Decimal(0) <= self.target_pct <= Decimal(1)):
            raise ValueError(...)
```

```python
# trading_system/portfolio_manager/rebalancer.py — REQ_F_PMG_002
@dataclass(slots=True)
class Rebalancer:
    drift_band: Decimal = Decimal("0.05")
    cadence: Cadence = "monthly"

    def propose(
        self,
        portfolio: PortfolioView,
        *,
        phase_targets: Mapping[AllocationBucket, Decimal],
    ) -> tuple[RebalanceProposal, ...]:
        """Pure function. One proposal per bucket whose drift
        STRICTLY exceeds the band (matches the SRS wording — below
        the band is left alone, not down-sized)."""
        proposals: list[RebalanceProposal] = []
        for bucket in sorted(phase_targets, key=lambda b: b.value):
            target = phase_targets[bucket]
            current = portfolio.exposure_pct(bucket)
            drift = current - target
            if abs(drift) <= self.drift_band:
                continue
            direction = "decrease" if drift > 0 else "increase"
            proposals.append(
                RebalanceProposal(
                    bucket=bucket,
                    current_pct=current,
                    target_pct=target,
                    drift=drift,
                    direction=direction,
                    cadence=self.cadence,
                )
            )
        return tuple(proposals)
```

```python
# trading_system/portfolio_manager/sector_rotator_facade.py — REQ_F_PMG_003
@dataclass(slots=True)
class SectorRotatorFacade:
    """Converts CR-010 RotationProposal rows into TradeProposal-shaped
    rows that the existing risk engine consumes."""

    cadence: Cadence = "quarterly"  # matches CR-010 rotation cap

    def propose(
        self,
        rotation_proposals: tuple[RotationProposal, ...],
        *,
        portfolio: PortfolioView,
        instrument_lookup: Mapping[Sector, tuple[Instrument, ...]],
    ) -> tuple[TradeProposal, ...]:
        if not rotation_proposals:
            return ()    # phase-1..4: no-op
        out: list[TradeProposal] = []
        for rot in rotation_proposals:
            # For each sector whose target weight differs from current,
            # emit BUY / SELL proposals for the instruments in that
            # sector. (The exact sizing math is the Phase-6 sizer's
            # job; v1 emits proposals carrying the intent.)
            for sector, target_weight in rot.dest_weights.items():
                current_weight = portfolio.sector_weight(sector)
                if target_weight == current_weight:
                    continue
                for instrument in instrument_lookup.get(sector, ()):
                    side = Side.BUY if target_weight > current_weight else Side.SELL
                    out.append(_build_trade_proposal(
                        instrument, side,
                        rationale=f"sector_rotation:{sector}:{current_weight}->{target_weight}",
                        cadence=self.cadence,
                    ))
        return tuple(out)
```

```python
# trading_system/portfolio_manager/tax_harvester_facade.py — REQ_F_PMG_004
@dataclass(slots=True)
class TaxHarvesterFacade:
    cadence: Cadence = "monthly"

    def propose(
        self,
        harvest_suggestions: tuple[HarvestSuggestion, ...],
        *,
        portfolio: PortfolioView,
    ) -> tuple[TradeProposal, ...]:
        out: list[TradeProposal] = []
        held = portfolio.held_instrument_ids()    # frozenset[InstrumentId]
        for suggestion in harvest_suggestions:
            if suggestion.instrument_id not in held:
                # Stale suggestion (the position was already closed).
                # Silently drop — operator audit log captures it
                # separately.
                continue
            out.append(_harvest_to_trade_proposal(
                suggestion, cadence=self.cadence,
            ))
        return tuple(out)
```

```python
# trading_system/portfolio_manager/attribution.py — REQ_F_PMG_005
@dataclass(frozen=True, slots=True)
class AttributionDecomposition:
    """Multi-scope decomposition of household NAV."""
    by_strategy: Mapping[StrategyId, Money]
    by_sector: Mapping[str, Money]    # 'other' bucket for non-equity
    by_class: Mapping[InstrumentClass, Money]
    by_region: Mapping[str, Money]    # ISO country code

    def __post_init__(self) -> None:
        """Each scope SHALL sum to household NAV ± 1e-9 (REQ_SDD_ALG_020)."""
        nav = sum_money(self.by_class.values())
        for scope_name, scope in (
            ("by_strategy", self.by_strategy),
            ("by_sector", self.by_sector),
            ("by_class", self.by_class),
            ("by_region", self.by_region),
        ):
            total = sum_money(scope.values())
            if abs(total.amount - nav.amount) > Decimal("1e-9"):
                raise ValueError(
                    f"AttributionDecomposition.{scope_name} sum "
                    f"{total} differs from NAV {nav} beyond tolerance"
                )


def attribution_decomposition(
    portfolio: PortfolioView,
    *,
    scopes: tuple[Literal["by_strategy", "by_sector", "by_class", "by_region"], ...] = (
        "by_strategy", "by_sector", "by_class", "by_region",
    ),
) -> AttributionDecomposition:
    ...   # pure aggregation over positions + trade log
```

**Phase-6 wiring (REQ_F_PMG_008).** The trade-decision pipeline
becomes `strategies/` → `portfolio_manager/` → `risk/` → execution.
The Phase-6 follow-up touches `Backtest.assemble` (to take a
`portfolio_manager` argument) and `main.py` (to construct + wire
the manager). v1 ships none of that wiring; the algorithmic core
is callable end-to-end against an immutable portfolio view +
phase targets, but the live pipeline still goes strategy → risk
directly.

---

## 11.18 Report Artifacts + Operator CLI (`analytics/report.py`, `trading_system/cli.py`) — REQ_F_RPT_001..003, REQ_NF_RPT_001, REQ_O_004, REQ_SDS_RPT_001..002, REQ_SDS_CLI_001..002 (CR-016)

CR-016 cascade Phase 3. Plumbing only — no new decisioning code
path. The pseudo-code below pins the artefact shapes + the CLI
dispatcher so the MVP-v1 implementation queue lands against
settled contracts.

### Layout

```
trading_system/
├── analytics/
│   ├── report.py            # REQ_F_RPT_001 — write_report entry
│   ├── trades_csv.py        # REQ_F_RPT_002 — pure CSV renderer
│   ├── equity_chart.py      # PNG + base64-embedded HTML
│   ├── summary_json.py      # canonical-JSON dashboard payload
│   └── manifest_json.py     # REQ_F_RPT_003 — manifest
└── cli.py                   # REQ_O_004 — argparse dispatcher
```

### `analytics/report.py` — public surface

```python
@dataclass(frozen=True, slots=True)
class ReportError:
    """Categorised Err — REQ_SDD_ERR_002 family.

    Closed set:
      webui:report_dir_exists:<path>        # protective; never overwrites
      webui:report_io:<path>:<reason>       # filesystem write failed
      webui:report_render:<file>:<reason>   # matplotlib / CSV / JSON serialiser
    """
    category: str
    detail: str


def write_report(
    result: BacktestResult,
    *,
    config_hash: str,
    out_dir: Path,
    seed: int,
    start_at: datetime,
    end_at: datetime,
    data_provider: Literal["mock", "yfinance"],
) -> Result[Path, ReportError]:
    """Emit the five-file report directory at ``out_dir``.

    Refuses to overwrite an existing populated directory (protective
    against accidental double-writes). Returns ``Ok(out_dir)`` on
    success; the caller can then print the path to the operator's
    terminal.
    """
    if out_dir.exists() and any(out_dir.iterdir()):
        return Err(ReportError(
            f"webui:report_dir_exists:{out_dir}", ""
        ))
    out_dir.mkdir(parents=True, exist_ok=True)

    # Step 1: trades.csv — REQ_F_RPT_002.
    csv_text = render_trades_csv(result.trades)
    _atomic_write(out_dir / "trades.csv", csv_text)

    # Step 2: equity chart (PNG + HTML wrapper).
    png_bytes = render_equity_png(result.equity_curve)
    _atomic_write_bytes(out_dir / "equity-curve.png", png_bytes)
    html_text = render_equity_html(png_bytes)
    _atomic_write(out_dir / "equity-curve.html", html_text)

    # Step 3: summary.json — REQ_F_RPT_001's dashboard payload.
    summary = build_summary(result)
    _atomic_write(out_dir / "summary.json", canonical_json_line(summary))

    # Step 4: manifest.json — REQ_F_RPT_003.
    png_sha = hashlib.sha256(png_bytes).hexdigest()
    manifest = {
        "config_hash": config_hash,
        "seed": seed,
        "start_at": start_at.isoformat(),
        "end_at": end_at.isoformat(),
        "data_provider": data_provider,
        "report_schema_version": "1",
        "png_sha256": png_sha,
    }
    _atomic_write(out_dir / "manifest.json", canonical_json_line(manifest))
    return Ok(out_dir)
```

### `analytics/trades_csv.py`

```python
_HEADER = (
    "at",
    "instrument_id",
    "side",
    "quantity",
    "price",
    "fees",
    "gross_pnl",
    "net_pnl",
    "strategy_id",
)


def render_trades_csv(trades: tuple[Trade, ...]) -> str:
    """REQ_F_RPT_002 — UTF-8, comma-separated, ISO-8601 datetimes,
    Decimal-as-TEXT, chronological-by-(at, instrument_id) sort.
    Empty trades tuple ⇒ header-only output."""
    rows = sorted(trades, key=lambda t: (t.at, str(t.instrument_id)))
    buf = io.StringIO()
    w = csv.writer(buf)
    w.writerow(_HEADER)
    for t in rows:
        w.writerow([
            t.at.isoformat(),
            str(t.instrument_id),
            t.side.value,
            str(t.quantity),
            str(t.price),
            str(t.fees),
            str(t.gross_pnl),
            str(t.net_pnl),
            str(t.strategy_id),
        ])
    return buf.getvalue()
```

### `analytics/equity_chart.py`

```python
# CR-020 — Plotly + Kaleido replace matplotlib. Plotly's JS bundle
# is inlined via include_plotlyjs="inline" so the HTML opens
# offline with no CDN reference (preserves REQ_SDS_FAS_003 /
# REQ_NF_WEB2_001 no-Node invariant). Kaleido handles the
# static-export PNG side at fixed 1000 × 400 px @ 100 DPI.

import plotly.graph_objects as go


def _build_equity_figure(curve: tuple[EquityPoint, ...]) -> go.Figure:
    if not curve:
        fig = go.Figure()
        fig.add_annotation(
            text="No equity-curve data — backtest produced zero trades",
            xref="paper", yref="paper", x=0.5, y=0.5, showarrow=False,
        )
    else:
        xs = [p.at for p in curve]
        ys = [float(p.equity_after_tax.amount) for p in curve]
        currency = curve[0].equity_after_tax.currency.value
        fig = go.Figure(
            data=[go.Scatter(
                x=xs, y=ys, name="Equity (after tax)",
                line=dict(color="#1f77b4"),
            )]
        )
        fig.update_layout(
            xaxis_title="Date",
            yaxis_title=f"Equity ({currency})",
        )
        fig.update_xaxes(rangeslider_visible=True)  # interactive range selector
    fig.update_layout(
        title="trading-bot — equity curve",
        width=1000, height=400,
        template="plotly_white",
        margin=dict(l=60, r=20, t=50, b=40),
    )
    return fig


def render_equity_png(curve: tuple[EquityPoint, ...]) -> bytes:
    """Static PNG via Plotly's Kaleido backend (CR-020). Fixed
    dims for replay determinism."""
    fig = _build_equity_figure(curve)
    # Kaleido produces deterministic bytes for a pinned Plotly +
    # Kaleido version. The PNG sha256 is recorded in manifest.json.
    return fig.to_image(format="png", width=1000, height=400, scale=1)


def render_equity_html(curve: tuple[EquityPoint, ...]) -> str:
    """Self-contained interactive Plotly chart (CR-020).

    The Plotly JS bundle is inlined (include_plotlyjs="inline")
    so the HTML opens without network access — preserves the
    no-Node invariant (REQ_SDS_FAS_003 / REQ_NF_WEB2_001). The
    operator gets pan / zoom / hover / range slider /
    download-PNG / download-SVG from Plotly's default toolbar.

    Note the signature change from the pre-CR-020 surface
    (which took png_bytes and base64-embedded them). Call sites
    in write_report() are updated accordingly.
    """
    fig = _build_equity_figure(curve)
    # full_html=True wraps in <html><body>... so the file opens
    # standalone; include_plotlyjs="inline" inlines the JS so no
    # CDN is needed.
    return fig.to_html(full_html=True, include_plotlyjs="inline")


def render_equity_comparison_html(
    curves: list[tuple[str, tuple[EquityPoint, ...]]]
) -> str:
    """CR-019 compare-two-runs panel — overlay two equity curves
    on a single Plotly figure with the legend toggle. Each entry
    in ``curves`` is ``(label, points)``."""
    fig = go.Figure()
    for label, curve in curves:
        if not curve:
            continue
        xs = [p.at for p in curve]
        ys = [float(p.equity_after_tax.amount) for p in curve]
        fig.add_trace(go.Scatter(x=xs, y=ys, name=label, mode="lines"))
    fig.update_layout(
        title="trading-bot — backtest comparison",
        xaxis_title="Date", yaxis_title="Equity (after tax)",
        width=1000, height=420, template="plotly_white",
    )
    fig.update_xaxes(rangeslider_visible=True)
    return fig.to_html(full_html=True, include_plotlyjs="inline")
```

### `trading_system/cli.py` — argparse dispatcher

```python
def main(argv: Sequence[str] | None = None) -> int:
    """REQ_O_004 — operator entry point.

    Bad subcommand / bad args ⇒ usage banner + exit non-zero
    (REQ_SDS_CFG_002 fail-fast).
    """
    parser = argparse.ArgumentParser(prog="trading-bot", ...)
    subparsers = parser.add_subparsers(dest="cmd", required=True)

    bt = subparsers.add_parser("backtest", help="Run a backtest")
    bt.add_argument("--universe", required=True)
    bt.add_argument("--start", required=True)
    bt.add_argument("--end", required=True)
    bt.add_argument("--report-dir", type=Path, default=None)
    bt.add_argument("--with-slippage", action="store_true")
    bt.set_defaults(func=_run_backtest)

    rd = subparsers.add_parser("record-data", help="Populate yfinance cache")
    rd.add_argument("--universe", required=True)
    rd.add_argument("--start", required=True)
    rd.add_argument("--end", required=True)
    rd.add_argument("--cache-root", type=Path, default=None)
    rd.set_defaults(func=_run_record_data)

    vc = subparsers.add_parser("validate-config", help="Validate every YAML in config/")
    vc.add_argument("--config-dir", type=Path, default=Path("config"))
    vc.add_argument("-v", "--verbose", action="store_true")
    vc.set_defaults(func=_run_validate_config)

    args = parser.parse_args(argv)
    return args.func(args)


def _run_backtest(args) -> int:
    # Delegate to trading_system.main.run. Plumbing only —
    # NO decisioning code lives here.
    ...

def _run_record_data(args) -> int:
    # Load the universe preset; loop tools.yfinance_recorder.record
    # over each symbol.
    ...

def _run_validate_config(args) -> int:
    # Delegate to trading_system.config.validate_all.
    ...
```

### Detailed-design rules — §13.28

- **REQ_SDD_RPT_001** — `write_report` SHALL refuse to overwrite an existing populated directory (returns `Err("webui:report_dir_exists:<path>")`). Empty existing directories SHALL be accepted (operators may pre-create the timestamp dir for permission reasons). Atomic writes SHALL use the `os.replace` pattern (write to a `.tmp` sibling + rename) so a partial write SHALL NOT leave a half-formed file in the report dir. *Derives from: REQ_F_RPT_001, REQ_SDS_RPT_002.* *V: T*
- **REQ_SDD_RPT_002** — `render_trades_csv` row order SHALL be `sorted(trades, key=lambda t: (t.at, str(t.instrument_id)))`. The header SHALL be the closed 9-column tuple documented in §11.18. Empty trades tuple SHALL produce a header-only file (one row total). All `Decimal` fields SHALL be string-encoded via `str(value)` (no float intermediate); all datetimes SHALL be `value.isoformat()`. *Derives from: REQ_F_RPT_002, REQ_F_PER_005.* *V: T*
- **REQ_SDD_RPT_003** — `manifest.json` SHALL carry exactly the seven keys: `config_hash`, `seed`, `start_at`, `end_at`, `data_provider`, `report_schema_version` (`"1"` in MVP-v1), `png_sha256`. The serialiser SHALL be `notifications.canonical.canonical_json_line` so two runs with identical inputs produce byte-identical manifest bytes (REQ_NF_RPT_001 / REQ_NF_NOT_002 family). *Derives from: REQ_F_RPT_003, REQ_NF_RPT_001.* *V: T*
- **REQ_SDD_CLI_001** — `cli.py.main(argv)` SHALL be the single CLI entry. Each subcommand handler SHALL be a `(Namespace) -> int` callable returning the exit code. Handlers SHALL NOT call `sys.exit` directly — they SHALL `return` the integer so unit tests can drive the dispatcher without subprocess gymnastics. *Derives from: REQ_O_004, REQ_SDS_CLI_001.* *V: T*
- **REQ_SDD_CLI_002** — The `trading-bot` console script SHALL be registered via `pyproject.toml`'s `[project.scripts]` table mapping to `trading_system.cli:main`. A structural test SHALL load `pyproject.toml` + assert the entry is present (TC_CLI_005). The CLI SHALL NOT import `execution.*` / `safety.*` / `risk.*` / `strategy_lab.*` — AST audit per `tests/cli/test_structural.py`. *Derives from: REQ_O_004, REQ_SDS_CLI_001..002.* *V: T, I*

---

## 11.17 Hedge Overlay Manager (`institutional/hedge_overlay/`) — REQ_F_HOV_001..005, REQ_NF_HOV_001, REQ_SDS_HOV_001..002 (CR-012, design-only)

CR-012 cascade Phase 3. Design-only — code lands Phase 6. The
module is a portfolio-level overlay that emits at most one
`OverlayProposal` per rebalance cycle when household beta exits
the policy band; v1 ships **index futures only** (linear delta
hedge — option overlays defer to a follow-up CR). EUR-denominated
overlays only in v1 so CR-011 coordination stays out of scope.

### Layout

```
institutional/
└── hedge_overlay/
    ├── __init__.py        # public surface
    ├── exposure.py        # compute_portfolio_beta (pure)
    ├── overlay.py         # HedgeOverlay.size (pure)
    ├── policy.py          # OverlayPolicy frozen dataclass + load_or_exit
    ├── instruments.py     # IndexFuturePosition + OverlayProposal frozen rows
    ├── ledger.py          # OverlayLedger (mutable cursor; append-only)
    └── errors.py          # OverlayError category set
```

### Public surface

```python
# errors.py
@dataclass(frozen=True, slots=True)
class OverlayError:
    category: str  # hov:insufficient_history:<observed>/<required>,
                   # hov:degenerate_benchmark, hov:phase_below_6,
                   # hov:band_satisfied, hov:cap_exceeded,
                   # hov:not_found:<id>, hov:already_closed:<id>
    detail: str

# policy.py — REQ_F_HOV_004
@dataclass(frozen=True, slots=True)
class OverlayPolicy:
    target_beta: Decimal = Decimal("0.5")
    target_vol: Decimal = Decimal("0.12")
    beta_band: Decimal = Decimal("0.05")
    hedge_ratio: Decimal = Decimal("1.0")
    rebalance_frequency: Literal["daily", "weekly", "monthly"] = "weekly"
    max_overlay_pct: Decimal = Decimal("0.10")
    benchmark: str = "EUROSTOXX50"
    carry_pct_per_year: Decimal = Decimal("0.005")

    def __post_init__(self) -> None:
        if not (Decimal("0") <= self.target_beta <= Decimal("2")):
            raise ValueError("hov:target_beta_out_of_bounds")
        if not (Decimal("0") < self.target_vol <= Decimal("1")):
            raise ValueError("hov:target_vol_out_of_bounds")
        if not (Decimal("0") < self.beta_band <= Decimal("0.5")):
            raise ValueError("hov:beta_band_out_of_bounds")
        if not (Decimal("0") < self.hedge_ratio <= Decimal("1")):
            raise ValueError("hov:hedge_ratio_out_of_bounds")
        if not (Decimal("0") < self.max_overlay_pct <= Decimal("0.10")):
            raise ValueError("hov:max_overlay_pct_exceeds_phase6_cap")
        if self.carry_pct_per_year < 0:
            raise ValueError("hov:carry_pct_negative")

# instruments.py
class OverlayPositionState(StrEnum):
    OPEN = "OPEN"
    CLOSED = "CLOSED"

@dataclass(frozen=True, slots=True)
class IndexFuturePosition:
    id: int
    benchmark: str
    notional: Decimal
    entry_index_level: Decimal
    entry_at: datetime
    state: OverlayPositionState = OverlayPositionState.OPEN
    exit_index_level: Decimal | None = None
    closed_at: datetime | None = None

    def __post_init__(self) -> None:
        if self.entry_index_level <= 0:
            raise ValueError("hov:entry_index_non_positive")
        if self.state is OverlayPositionState.OPEN:
            if self.exit_index_level is not None or self.closed_at is not None:
                raise ValueError("hov:open_with_exit_fields")
        else:  # CLOSED
            if self.exit_index_level is None or self.closed_at is None:
                raise ValueError("hov:closed_missing_exit_fields")

@dataclass(frozen=True, slots=True)
class OverlayProposal:
    benchmark: str
    side: Literal["short", "long"]   # short to hedge long beta
    notional: Decimal
    target_beta_delta: Decimal       # current_beta - target_beta
    cadence: Literal["weekly", "monthly"]

# exposure.py — REQ_F_HOV_002
def compute_portfolio_beta(
    portfolio_returns: tuple[Decimal, ...],
    *,
    benchmark_returns: tuple[Decimal, ...],
    window: int = 60,
) -> Result[Decimal, OverlayError]:
    observed = min(len(portfolio_returns), len(benchmark_returns))
    if observed < window:
        return Err(OverlayError(
            f"hov:insufficient_history:{observed}/{window}", ""
        ))
    p = portfolio_returns[-window:]
    b = benchmark_returns[-window:]
    mean_b = sum(b) / Decimal(window)
    var_b = sum((bi - mean_b) ** 2 for bi in b) / Decimal(window)
    if var_b == 0:
        return Err(OverlayError("hov:degenerate_benchmark", ""))
    mean_p = sum(p) / Decimal(window)
    cov_pb = sum((pi - mean_p) * (bi - mean_b) for pi, bi in zip(p, b)) / Decimal(window)
    return Ok(cov_pb / var_b)

# overlay.py — REQ_F_HOV_003
@dataclass(slots=True)
class HedgeOverlay:
    def size(
        self,
        *,
        portfolio: PortfolioView,    # read-only; supplies household_equity
        current_beta: Decimal,
        policy: OverlayPolicy,
        phase: int,
        household_equity: Decimal,
    ) -> Result[tuple[OverlayProposal, ...], OverlayError]:
        # Phase gate FIRST — REQ_SDS_HOV_002.
        if phase < 6:
            return Ok(())
        beta_delta = current_beta - policy.target_beta
        if abs(beta_delta) <= policy.beta_band:
            return Ok(())
        raw_notional = abs(beta_delta) * household_equity * policy.hedge_ratio
        cap = policy.max_overlay_pct * household_equity
        notional = min(raw_notional, cap)
        side: Literal["short", "long"] = (
            "short" if beta_delta > 0 else "long"
        )
        return Ok((
            OverlayProposal(
                benchmark=policy.benchmark,
                side=side,
                notional=notional,
                target_beta_delta=beta_delta,
                cadence=policy.rebalance_frequency,
            ),
        ))

# ledger.py — REQ_F_HOV_005
@dataclass(slots=True)
class OverlayLedger:
    base_currency: Currency
    tax_rate: Decimal = Decimal("0.30")
    _positions: list[IndexFuturePosition] = field(default_factory=list)
    _next_id: int = 1

    def open(self, *, benchmark: str, notional: Decimal,
             entry_index_level: Decimal, at: datetime) -> IndexFuturePosition:
        pos = IndexFuturePosition(
            id=self._next_id,
            benchmark=benchmark,
            notional=notional,
            entry_index_level=entry_index_level,
            entry_at=at,
        )
        self._positions.append(pos)
        self._next_id += 1
        return pos

    def close(self, *, id: int, exit_index_level: Decimal,
              at: datetime) -> Result[IndexFuturePosition, OverlayError]:
        for i, p in enumerate(self._positions):
            if p.id != id:
                continue
            if p.state is OverlayPositionState.CLOSED:
                return Err(OverlayError(f"hov:already_closed:{id}", ""))
            closed = IndexFuturePosition(
                id=p.id, benchmark=p.benchmark, notional=p.notional,
                entry_index_level=p.entry_index_level, entry_at=p.entry_at,
                state=OverlayPositionState.CLOSED,
                exit_index_level=exit_index_level, closed_at=at,
            )
            self._positions[i] = closed
            return Ok(closed)
        return Err(OverlayError(f"hov:not_found:{id}", ""))

    def mark(self, *, position: IndexFuturePosition,
             current_index_level: Decimal) -> Decimal:
        # Deterministic mark — REQ_F_HOV_005.
        return position.notional * (
            current_index_level / position.entry_index_level - Decimal(1)
        )

    def carry_cost(self, *, position: IndexFuturePosition,
                   elapsed_days: int, policy: OverlayPolicy) -> Decimal:
        return position.notional * policy.carry_pct_per_year * (
            Decimal(elapsed_days) / Decimal(365)
        )

    def realized_pnl_gross(self) -> Decimal:
        total = Decimal(0)
        for p in self._positions:
            if p.state is OverlayPositionState.CLOSED:
                total += p.notional * (
                    p.exit_index_level / p.entry_index_level - Decimal(1)
                )
        return total

    def realized_pnl_after_tax(self) -> Decimal:
        # Gains × (1 - tax); losses pass through pre-tax (REQ_C_TAX_001 family).
        total = Decimal(0)
        for p in self._positions:
            if p.state is not OverlayPositionState.CLOSED:
                continue
            pnl = p.notional * (p.exit_index_level / p.entry_index_level - Decimal(1))
            if pnl > 0:
                total += pnl * (Decimal(1) - self.tax_rate)
            else:
                total += pnl
        return total
```

### Boundaries

- **REQ_SDD_HOV_001** — `institutional/hedge_overlay/` SHALL import from `models`, `portfolio` (read-only `PortfolioView` Protocol), `tax`, and `result` only. It SHALL NOT import `risk`, `execution`, `safety`, `strategy_lab`, `accounts`, `notifications`, `webui`, or `backtesting.monte_carlo` (the MC integration is a follow-up sub-CR that lives in `strategy_lab/loop_controller.py`, not here). AST audit at `tests/institutional/hedge_overlay/test_structural.py` SHALL fail if the import set grows. *Derives from: REQ_SDS_HOV_001, REQ_SDS_ARC_001.* *V: T, I*
- **REQ_SDD_HOV_002** — `HedgeOverlay.size` SHALL check `phase < 6` **before** reading `current_beta`, `policy`, or `household_equity`. A property test SHALL run the sizer over the Cartesian product of `phase ∈ {1, 2, 3, 4, 5}` × arbitrary values for the other inputs and assert every call returns `Ok(())`. The clamp `notional = min(raw_notional, max_overlay_pct × household_equity)` SHALL fire when `raw_notional` exceeds the cap; the test fixture pins a `current_beta=2.0`, `target_beta=0.5`, `hedge_ratio=1.0`, `household_equity=Decimal("1_000_000")`, `max_overlay_pct=0.10` ⇒ `raw_notional=1_500_000`; the test asserts the emitted notional is `100_000`. *Derives from: REQ_F_HOV_003, REQ_SDS_HOV_002, REQ_F_CAP_011.* *V: T*
- **REQ_SDD_HOV_003** — `compute_portfolio_beta` SHALL be a pure function: no rolling-state cache, no global RNG, no clock reads, no benchmark-data fetches (the caller supplies `benchmark_returns`). The function SHALL allow `window` to be parameterised but SHALL reject `window < 2` with `ValueError("hov:bad_window:<value>")` at the call site — beta needs at least two observations for the variance computation to be meaningful. Two consecutive calls with the same `(portfolio_returns, benchmark_returns, window)` SHALL return the same `Result` row (the determinism TC). *Derives from: REQ_F_HOV_002, REQ_NF_HOV_001, REQ_NF_DET_001.* *V: T*
- **REQ_SDD_HOV_004** — `OverlayLedger.mark` SHALL implement exactly `notional × (current_index_level / entry_index_level - 1)` — no rounding, no fee deduction, no clamping. `OverlayLedger.carry_cost` SHALL implement exactly `notional × carry_pct_per_year × (elapsed_days / 365)`. Both formulas SHALL preserve `Decimal` precision (no float intermediate). `OverlayLedger.realized_pnl_after_tax` SHALL apply `gain × (1 - tax_rate)` for `pnl > 0` and pass through unchanged for `pnl <= 0` (REQ_C_TAX_001 family — losses are not tax-deductible at the brokerage level for France CTO). A TC SHALL verify both formulas against hand-computed examples to byte-exact `Decimal` equality. *Derives from: REQ_F_HOV_005, REQ_C_TAX_001, REQ_NF_HOV_001.* *V: T*

---

## 11.16 Monte Carlo Simulation (`backtesting/monte_carlo/`) — REQ_F_MCS_001..006, REQ_NF_MCS_001, REQ_SDS_MCS_001..004 (CR-007, design-only)

CR-007 cascade Phase 3. Design-only — code lands Phase 6/7. The
module composes the existing deterministic backtest engine
(`backtesting/engine.py`) over N synthetic price paths and emits
**summary percentiles only** (per-path histories are explicitly
out-of-scope in v1; see REQ_F_MCS_004 / REQ_SDS_MCS_003). The runner
does not modify or fork `engine.py`; it consumes the public
`Backtest` surface like any other caller.

### Layout

```
backtesting/
└── monte_carlo/
    ├── __init__.py        # public surface
    ├── runner.py          # MonteCarloRunner — per-path seeding + composition
    ├── generator.py       # MCGenerator Protocol + 3 concrete generators
    ├── config.py          # MCConfig frozen dataclass + RNGSeed NewType
    ├── result.py          # MonteCarloResult frozen dataclass
    └── errors.py          # MonteCarloError category set
```

### Public surface

```python
# config.py
from typing import NewType

RNGSeed = NewType("RNGSeed", int)

@dataclass(frozen=True, slots=True)
class GBMParams:
    mu: Decimal
    sigma: Decimal

    def __post_init__(self) -> None:
        if self.sigma < 0:
            raise ValueError("GBMParams.sigma must be >= 0")

@dataclass(frozen=True, slots=True)
class MCConfig:
    generator: Literal["block_bootstrap", "gbm", "regime_stitched"]
    n_paths: int
    seed: RNGSeed
    block_length: int | None = None          # block_bootstrap / regime_stitched only
    gbm_params: GBMParams | None = None      # gbm only
    regime_window: int | None = None         # regime_stitched only

    def __post_init__(self) -> None:
        if not (100 <= self.n_paths <= 100_000):
            raise ValueError(
                "MCConfig.n_paths must be in [100, 100_000], "
                f"got {self.n_paths}"
            )
        # Generator/field cross-check — REQ_F_MCS_003.
        if self.generator == "block_bootstrap" and self.block_length is None:
            raise ValueError("mc:config_mismatch:block_length")
        if self.generator == "gbm" and self.gbm_params is None:
            raise ValueError("mc:config_mismatch:gbm_params")
        if self.generator == "regime_stitched" and self.regime_window is None:
            raise ValueError("mc:config_mismatch:regime_window")

# errors.py
@dataclass(frozen=True, slots=True)
class MonteCarloError:
    category: str   # mc:config_mismatch:<field>, mc:n_paths_out_of_bounds,
                    # mc:bad_block_length, mc:gbm_params_missing,
                    # mc:regime_window_missing, mc:generator_failed:<reason>
    detail: str

# generator.py — REQ_F_MCS_002
class MCGenerator(Protocol):
    """REQ_F_MCS_002, REQ_SDS_MCS_004 — single-method surface."""
    def generate(
        self,
        historical_bars: tuple[Bar, ...],
        *,
        seed: int,
        n_steps: int,
    ) -> Result[tuple[Bar, ...], MonteCarloError]: ...

# result.py
_QUINTILE_KEYS: tuple[Decimal, ...] = (
    Decimal("0.05"), Decimal("0.25"), Decimal("0.50"),
    Decimal("0.75"), Decimal("0.95"),
)

@dataclass(frozen=True, slots=True)
class MonteCarloResult:
    equity_percentiles: Mapping[Decimal, Decimal]
    drawdown_percentiles: Mapping[Decimal, Decimal]
    sharpe_percentiles: Mapping[Decimal, Decimal]
    kill_switch_trip_rate: Decimal
    n_paths: int
    config_hash: str

    def __post_init__(self) -> None:
        for name in ("equity_percentiles", "drawdown_percentiles",
                     "sharpe_percentiles"):
            m = getattr(self, name)
            if set(m.keys()) != set(_QUINTILE_KEYS):
                raise RuntimeError(f"mc:percentile_invariant:{name}:keyset")
            vals = [m[k] for k in _QUINTILE_KEYS]
            if vals != sorted(vals):
                raise RuntimeError(f"mc:percentile_invariant:{name}:monotonicity")

# runner.py
@dataclass(slots=True)
class MonteCarloRunner:
    backtest_factory: Callable[[Strategy, tuple[Bar, ...]], Backtest]
    regime_detector: RegimeDetector | None = None   # only for regime_stitched

    def run(
        self,
        strategy: Strategy,
        historical_bars: tuple[Bar, ...],
        mc_config: MCConfig,
    ) -> Result[MonteCarloResult, MonteCarloError]: ...
```

### Algorithms

**Per-path seeding — REQ_SDS_MCS_002.** The runner derives a per-
path seed via SHA-256:

```python
def seed_for_path(seed: RNGSeed, path_index: int) -> int:
    payload = int(seed).to_bytes(8, "big") + path_index.to_bytes(8, "big")
    return int.from_bytes(hashlib.sha256(payload).digest()[:8], "big")
```

Two parallel callers passing the same `(seed, path_index)` see the
same 64-bit derived seed. The runner threads this through
`generator.generate(..., seed=derived_seed, n_steps=len(historical_bars))`.
No generator reads process-global RNG state; every concrete generator
constructs a `random.Random(derived_seed)` (or numpy-compatible
equivalent) and reads only from it.

**Per-generator algorithms:**

- `BlockBootstrapGenerator(block_length=20)` — draws
  `ceil(n_steps / block_length)` blocks from the historical-returns
  series with i.i.d. replacement using `Random.choice`, concatenates,
  trims to `n_steps`. The return series is reconstructed into bars
  by compounding from the historical close price at `t=0`. Marginal
  moments approximately match the historical sample as
  `block_length → ∞` (verified by TC).

- `GBMGenerator(gbm_params=GBMParams(mu, sigma))` — one-step
  transition: `r_t = mu + sigma * z_t` where `z_t ~ N(0,1)` via
  `Random.gauss(0, 1)`. The bar series is reconstructed by
  compounding from the historical close at `t=0`.

- `RegimeStitchedGenerator(regime_window=60)` — labels each
  historical bar with a `MarketRegime` by running
  `RegimeDetector.evaluate` over a `regime_window`-bar rolling
  window. Partitions historical returns by regime label. Generates
  paths by sampling per-regime sub-blocks. Composes with REQ_F_RGM_001's
  deterministic detector — REQ_NF_RGM_001 inherits.

**Runner loop:**

```python
def run(self, strategy, historical_bars, mc_config) -> Result[MonteCarloResult, MonteCarloError]:
    gen = self._make_generator(mc_config)  # returns Err on mismatch
    if isinstance(gen, Err):
        return gen
    paths_results: list[BacktestResult] = []
    for i in range(mc_config.n_paths):
        derived_seed = seed_for_path(mc_config.seed, i)
        path_bars = gen.unwrap().generate(
            historical_bars,
            seed=derived_seed,
            n_steps=len(historical_bars),
        )
        if isinstance(path_bars, Err):
            return path_bars  # surface first failure
        bt = self.backtest_factory(strategy, path_bars.unwrap())
        paths_results.append(bt.run())
    return Ok(self._aggregate(paths_results, mc_config))
```

`_aggregate` extracts per-path final equity, max drawdown, Sharpe,
and the boolean "did KS trip during the path" from each
`BacktestResult`, then computes the 5/25/50/75/95 percentiles
(linear interpolation between sample points) and the trip rate as
`sum(trips) / n_paths`.

### Boundaries

- **REQ_SDD_MCS_001** — `backtesting/monte_carlo/` SHALL import from
  `backtesting.engine`, `backtesting.result`, `regime` (CR-013),
  `data` (Bar / MarketDataProvider), `result` (Ok/Err/Some/Nothing
  unions). It SHALL NOT import `risk`, `execution`, `safety`,
  `strategy_lab`, `portfolio_manager`, `accounts`, `notifications`,
  `webui`. AST-audited by a structural test.
- **REQ_SDD_MCS_002** — The runner SHALL NOT modify or fork
  `backtesting.engine`. Per-path backtests SHALL use the same
  factory the walk-forward harness uses. A grep audit asserts no
  `backtesting/engine.py` symbols are re-defined inside
  `backtesting/monte_carlo/`.
- **REQ_SDD_MCS_003** — Per-path RNG seeding SHALL match the
  documented `seed_for_path(seed, path_index)` formula exactly
  (REQ_SDS_MCS_002). The runner SHALL pass derived seeds to every
  generator's `generate(seed=...)` entry; generators SHALL NOT
  read process-global state. A determinism test runs the runner
  twice with the same config + bars and asserts byte-identical
  `MonteCarloResult` rows (REQ_NF_MCS_001).
- **REQ_SDD_MCS_004** — `MonteCarloResult` percentile maps SHALL
  use the closed quintile keyset only (REQ_SDS_MCS_003);
  constructor panics with `mc:percentile_invariant:<field>:<reason>`
  on key-set or monotonicity violation. The mapping field SHALL
  iterate in `_QUINTILE_KEYS` order under the `__post_init__`
  sorting (`dict` insertion order suffices in CPython 3.7+).
- **REQ_SDD_MCS_005** — `MonteCarloResultRepository` (CR-008 slot)
  SHALL key archives on `(strategy_sha, config_hash, seed, n_paths)`;
  the JSON mapper SHALL serialise percentile maps as
  `Decimal`-as-TEXT per REQ_F_PER_005. Archive round-trip SHALL
  preserve bit-identical equality (REQ_NF_PER_001 family). v1 ships
  the repository against the persistence-only `sqlite3` import
  boundary (REQ_F_PER_010); the runtime gateway is toggleable to
  in-memory through `backtesting.mc_archive: memory | persistence`.

### Meta-loop integration — REQ_F_MCS_005

`strategy_lab/loop_controller.py` (CR-007 Phase-6 follow-up) gains
an optional post-walk-forward step:

```python
if loop_config.mc is not None:
    mc_result = runner.run(candidate, historical_bars, loop_config.mc)
    if isinstance(mc_result, Err):
        report.rejection_reasons += (mc_result.unwrap_err().category,)
        continue
    p5_dd = mc_result.unwrap().drawdown_percentiles[Decimal("0.05")]
    phase_floor = risk_config.max_drawdown_per_phase[phase].pct
    if p5_dd > phase_floor:
        report.rejection_reasons += ("mc:p5_drawdown_exceeds_phase_floor",)
        continue
```

When `loop_config.mc is None`, the loop bypasses the MC step
entirely — additive only, no load-bearing change to the existing
REQ_F_MTO_006 flow.

### Determinism — REQ_NF_MCS_001

The triple `(strategy, historical_bars, MCConfig)` SHALL produce
identical `MonteCarloResult` rows across runs and across parallel
callers. The runner SHALL NOT use `os.urandom`, `time.time_ns`, or
any process-global RNG; the only source of entropy is `MCConfig.seed`
combined with `path_index` via the documented SHA-256 derivation.
The regime-stitched generator's regime labels SHALL come from the
CR-013 detector's deterministic `evaluate` (REQ_NF_RGM_001 family).
Archive round-trip via CR-008 SHALL be bit-identical (REQ_NF_PER_001
family) — the JSON mapper is reversible because `Decimal`-as-TEXT
serialisation is exact.

---

## 11.19 FastAPI Webapp + Container Deployment (`trading_system/webapp/` + `Dockerfile`) — REQ_F_FAS_001..007, REQ_NF_FAS_001..002, REQ_SDS_FAS_001..004 (CR-017)

CR-017 cascade Phase 3 — graduates the CR-004 stdlib `webui/` HTTP surface to FastAPI + uvicorn + pydantic paired with an HTMX-driven server-rendered frontend (Jinja2 templates; **no node_modules**, no SPA build step). Pairs with a multi-stage Dockerfile so `docker compose up webapp` is the production deploy path.

### Layout

```
trading_system/
└── webapp/
    ├── __init__.py
    ├── app.py                  # create_app(config) -> FastAPI
    ├── health.py               # GET /health for the container HEALTHCHECK
    ├── lifespan.py             # async context manager (startup + shutdown)
    ├── sse.py                  # live-state SSE stream via sse-starlette
    ├── job_queue.py            # Protocol + InProcessJobQueue (ProcessPoolExecutor)
    ├── auth_deps.py            # FastAPI DI wrappers (Bearer + cookie session)
    ├── schemas.py              # pydantic v2 request/response models
    ├── routers/
    │   ├── __init__.py
    │   ├── api/
    │   │   ├── live_state.py
    │   │   ├── summary.py
    │   │   ├── registry.py
    │   │   ├── backtests.py
    │   │   └── improvement_reports.py
    │   └── views/
    │       ├── dashboard.py
    │       ├── equity_curve.py
    │       ├── registry.py
    │       └── backtests.py
    ├── templates/
    │   ├── base.html           # navigation chrome + shared <head>
    │   ├── dashboard.html
    │   ├── equity_curve.html
    │   ├── registry.html
    │   ├── backtests.html
    │   └── partials/           # HTMX hx-get fragments
    └── static/
        ├── htmx.min.js         # bundled offline (v1 pinned)
        └── tailwind.css        # optional, bundled

Dockerfile                       # multi-stage; runtime non-root @ python:3.12-slim-bookworm
.dockerignore
compose.yaml                     # webapp + persistence-volume
requirements.lock                # pinned + SHA-256 hashed deps
config/webapp.yaml               # 18th YAML; default enabled: false
```

### Public surface — FastAPI app

```python
# app.py
def create_app(config: WebappConfig) -> FastAPI:
    """REQ_F_FAS_001 — FastAPI app factory.

    Wires routers, templates, static files, lifespan, auth dependencies.
    """
    app = FastAPI(
        title="trading-bot webapp",
        version=_GIT_SHA,
        lifespan=lifespan_factory(config),
        # OpenAPI auto-generated at /docs + /redoc + /openapi.json (REQ_F_FAS_004).
    )
    app.mount(
        "/static",
        StaticFiles(directory=_PACKAGE_DIR / "static"),
        name="static",
    )
    _templates = Jinja2Templates(directory=_PACKAGE_DIR / "templates")
    app.state.templates = _templates

    # API routers (canonical JSON; byte-identical replay per REQ_NF_FAS_001).
    app.include_router(live_state_router, prefix="/api")
    app.include_router(summary_router, prefix="/api")
    app.include_router(registry_router, prefix="/api")
    app.include_router(backtests_router, prefix="/api")
    app.include_router(improvement_reports_router, prefix="/api")

    # HTMX view routers — server-rendered HTML responses.
    app.include_router(dashboard_view, prefix="")
    app.include_router(equity_curve_view, prefix="")
    app.include_router(registry_view, prefix="/registry")
    app.include_router(backtests_view, prefix="/backtests")

    # SSE live-state push channel (REQ_F_FAS_003).
    app.include_router(live_state_sse_router, prefix="/events")

    app.include_router(health_router)  # /health
    return app


# schemas.py — canonical Pydantic v2 base
class CanonicalModel(BaseModel):
    """All response models inherit this so model_dump_json is canonical."""

    model_config = ConfigDict(
        json_encoders={Decimal: str, datetime: lambda v: v.isoformat()},
        # sort_keys=True is applied at the dump callsite — Pydantic v2
        # doesn't expose it via ConfigDict; helpers below apply it.
    )

    def to_canonical_bytes(self) -> bytes:
        """Sorted-keys + Decimal-as-string ⇒ byte-identical replay."""
        return self.model_dump_json(sort_keys=True).encode("utf-8")


# routers/api/live_state.py
@live_state_router.get("/live-state", response_class=Response)
def get_live_state(
    account_id: AccountId = Depends(require_account_token),
    reader: LiveStateReader = Depends(get_live_state_reader),
) -> Response:
    """REQ_F_FAS_001 + REQ_NF_FAS_001 — byte-identical JSON per (account_id, as_of)."""
    state = reader.read(account_id)
    response = LiveStateResponse.from_domain(state)
    return Response(
        content=response.to_canonical_bytes(),
        media_type="application/json",
    )


# routers/views/dashboard.py
@dashboard_view.get("/", response_class=HTMLResponse)
def get_dashboard(
    request: Request,
    account_id: AccountId = Depends(require_account_token),
    reader: LiveStateReader = Depends(get_live_state_reader),
) -> HTMLResponse:
    """REQ_F_FAS_002 — server-rendered HTMX page."""
    state = reader.read(account_id)
    return request.app.state.templates.TemplateResponse(
        "dashboard.html",
        {"request": request, "state": state, "account_id": account_id},
    )


# sse.py — REQ_F_FAS_003
@live_state_sse_router.get("/live-state")
async def live_state_stream(
    account_id: AccountId = Depends(require_account_token),
    reader: LiveStateReader = Depends(get_live_state_reader),
) -> EventSourceResponse:
    async def gen() -> AsyncIterator[dict]:
        async for snapshot in reader.subscribe(account_id):
            yield {
                "id": snapshot.as_of.isoformat(),
                "event": "live-state",
                "data": LiveStateResponse.from_domain(snapshot).to_canonical_bytes().decode(),
            }
    return EventSourceResponse(gen())


# job_queue.py — Protocol + InProcessJobQueue
class JobQueue(Protocol):
    def submit(self, spec: JobSpec) -> Result[JobId, str]: ...
    def status(self, job_id: JobId) -> Option[JobState]: ...
    async def stream(self, job_id: JobId) -> AsyncIterator[JobEvent]: ...


class InProcessJobQueue:
    """v1 — runs jobs in a ProcessPoolExecutor so REQ_NF_WEB_001
    child-process isolation holds. Jobs persist through CR-008's
    BacktestResultRepository so a webapp restart resumes pending work."""
    def __init__(self, *, workers: int, archive: BacktestResultRepository) -> None: ...
```

### Public surface — HTMX templates

```html
<!-- templates/base.html — REQ_F_FAS_002 -->
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>{% block title %}trading-bot{% endblock %}</title>
  <link rel="stylesheet" href="{{ url_for('static', path='tailwind.css') }}" />
  <script src="{{ url_for('static', path='htmx.min.js') }}" defer></script>
  <script src="{{ url_for('static', path='htmx-sse.min.js') }}" defer></script>
</head>
<body>
  <nav>...</nav>
  <main>{% block content %}{% endblock %}</main>
</body>
</html>

<!-- templates/dashboard.html — live-state via SSE -->
{% extends "base.html" %}
{% block content %}
<section hx-ext="sse" sse-connect="/events/live-state">
  <h1>trading-bot — live state</h1>
  <div hx-get="/api/live-state" hx-trigger="sse:live-state" hx-swap="innerHTML">
    {{ state | as_html }}
  </div>
</section>
{% endblock %}
```

### Dockerfile + compose

```dockerfile
# Dockerfile — REQ_F_FAS_007, REQ_NF_FAS_002, REQ_SDS_FAS_004
ARG BASE_DIGEST=sha256:<pinned-digest>
FROM python:3.12-slim-bookworm@${BASE_DIGEST} AS builder

RUN apt-get update && apt-get install -y --no-install-recommends \
    gcc libssl-dev libffi-dev \
 && rm -rf /var/lib/apt/lists/*

WORKDIR /build
COPY pyproject.toml requirements.lock ./
COPY trading_system/ ./trading_system/
RUN pip wheel --require-hashes --no-deps --wheel-dir /wheels \
    -r requirements.lock \
 && pip wheel --no-deps --wheel-dir /wheels .

# ---------- runtime stage ----------
FROM python:3.12-slim-bookworm@${BASE_DIGEST} AS runtime

RUN apt-get update && apt-get install -y --no-install-recommends \
    libssl3 libffi8 ca-certificates \
 && rm -rf /var/lib/apt/lists/* \
 && useradd --no-create-home --shell /usr/sbin/nologin --uid 10001 trading

COPY --from=builder /wheels /wheels
RUN pip install --no-index --no-deps /wheels/*.whl && rm -rf /wheels

WORKDIR /app
USER trading
EXPOSE 8000

HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD python -c "import urllib.request,sys; \
    sys.exit(0 if urllib.request.urlopen('http://localhost:8000/health', timeout=2).status==200 else 1)"

ENV TRADING_BOT_CONFIG_DIR=/config
ENTRYPOINT ["uvicorn"]
CMD ["trading_system.webapp.app:app", "--host", "0.0.0.0", "--port", "8000"]
```

```yaml
# compose.yaml — REQ_F_FAS_007
services:
  webapp:
    build: .
    image: trading-bot:${VERSION:-latest}
    ports:
      - "8000:8000"
    volumes:
      - ./config:/config:ro
      - trading-data:/data
    environment:
      TRADING_BOT_CONFIG_DIR: /config
    restart: unless-stopped

volumes:
  trading-data:
```

### Detailed-design rules — §13.29

(See §13.29 below.)

## 11.20 Operator-Grade Webapp + Paper-Trading Runtime — REQ_F_WEB2_001..010, REQ_NF_WEB2_001..005, REQ_F_PAP_001..005, REQ_SDS_WEB2_001..004 (CR-019)

CR-019's load-bearing slice. Detailed design for the operator-grade webapp expansion (§3.38) + the paper-trading runtime (§3.39).

### 11.20.1 HTMX-fragment Protocol (REQ_SDD_WEB2_001)

Every view route SHALL accept a `fragment: bool = False` query
parameter. When `fragment=True`, the response body is the
partial template (no `<html>` chrome); when `fragment=False`,
the response body is the full page rendered via `base.html`.

```
@router.get("/paper-trading", response_class=HTMLResponse)
def paper_trading(request: Request, fragment: bool = False) -> HTMLResponse:
    panel = templates.TemplateResponse(
        "panels/paper_trading.html",
        context={"request": request, ...},
    )
    if fragment:
        return panel
    return templates.TemplateResponse(
        "pages/paper_trading_page.html",
        context={"request": request, "panel_html": panel.body.decode("utf-8")},
    )
```

The dashboard's mode-switch + tab nav uses `hx-get` + `?fragment=1`
+ `hx-swap="innerHTML"` so the chrome stays mounted; only the
panel content swaps. Falls back gracefully if HTMX fails to load
(every link is a real `<a href>` — operator can navigate without
JS).

### 11.20.2 Onboarding wizard state machine (REQ_SDD_WEB2_002)

Three-step linear flow, server-rendered, no JS state machine:

```
Step 1 — capital + universe  →  POST /onboarding/step2
Step 2 — strategy            →  POST /onboarding/step3
Step 3 — confirm + start     →  POST /onboarding/finish
```

Each `POST` validates the partial form, persists the wizard
state in an `httponly` `wizard-state` cookie (signed by the
existing `AccountScopedTokenVerifier`), and HTMX-swaps the
next step. Cancel button clears the cookie + redirects to `/`.

The wizard SHALL trap keyboard focus inside the modal
container (`role="dialog"` + `aria-modal="true"` +
`tabindex="-1"` on the outermost element). The Cancel and
"Back" controls SHALL be Tab-reachable.

### 11.20.3 Paper-trading runtime — class layout (REQ_SDD_WEB2_003)

```python
@dataclass(slots=True)
class PaperTradingSession:
    account_id: AccountId       # "paper-<utc-iso-timestamp>"
    universe: str               # CR-016 universe id
    strategy_id: StrategyId
    started_at: datetime
    mode_tag: Literal["paper"] = "paper"

@dataclass(slots=True)
class PaperTradingRuntime:
    session: PaperTradingSession
    adapter: LocalBrokerAdapter  # the simulation surface
    data: MarketDataProvider     # CR-009 YFinanceProvider
    engine: Backtest             # existing Backtest engine
    repository: PortfolioRepository  # CR-008 persistence
    poll_interval_seconds: int = 60

    def tick_once(self) -> Result[EquityPoint, str]: ...
    def stop(self) -> None: ...
    def is_alive(self) -> bool: ...

@dataclass(slots=True)
class RuntimeRegistry:
    _live: dict[AccountId, PaperTradingRuntime] = field(default_factory=dict)

    def start(self, session: PaperTradingSession) -> Result[None, str]:
        if session.account_id in self._live:
            return Err(f"paper:already_live:{session.account_id}")
        ...

    def stop(self, account_id: AccountId) -> Result[None, str]: ...
    def status(self, account_id: AccountId) -> Option[PaperTradingRuntime]: ...
    def resume_from_persistence(self) -> int: ...  # returns count resumed
```

`tick_once` is the unit of work: poll the next bar, drive one
engine step, write the result to the persistence repository,
push the snapshot through the SSE channel. The runtime is
driven by an `asyncio` task created by `RuntimeRegistry.start`;
the task wakes every `poll_interval_seconds`.

### 11.20.4 Yfinance degradation banner (REQ_SDD_WEB2_004)

When the runtime's poll returns `Err("data:upstream_blocked")`
or `Err("network:timeout")`, the runtime SHALL:

1. Read the most recent bar from the CR-009 cache.
2. Set a `degraded_since: datetime` field on the runtime.
3. Emit a `KillSwitchEvent` of severity `DEGRADE` through the
   safety state manager (this is the documented anomaly path
   from REQ_S_KS_005).
4. Render an operator-visible banner on the dashboard:
   "Paper-trading running in CACHED-ONLY mode — yfinance fetch
   failed at {timestamp}. Tick stream continues against cached
   bars."

The runtime SHALL NOT silently halt. If the cache is empty
(no historical fetch has ever succeeded), the runtime returns
`Err("paper:no_cached_data")` from `start()` so the wizard
can surface the failure before the operator sees a blank
dashboard.

### 11.20.5 Session resume across webapp restart (REQ_SDD_WEB2_005)

On `default_app()` boot:

```python
async def lifespan(app: FastAPI):
    registry = RuntimeRegistry()
    n = registry.resume_from_persistence()
    if n > 0:
        log.info(f"paper-trading: resumed {n} session(s) from persistence")
    app.state.runtime_registry = registry
    yield
    for runtime in list(registry._live.values()):
        runtime.stop()
```

`resume_from_persistence()` reads every `account_id` matching
the `paper-*` prefix from the CR-008 portfolio repository,
sorts by `started_at` descending, and resumes only the
most-recent session per account (REQ_F_PAP_005's one-
live-ticking-session-per-account discipline).

### 11.20.6 Accessibility audit — color contrast (REQ_SDD_WEB2_006)

A test under `tests/webapp/test_accessibility.py` SHALL compute
the WCAG 2.1 relative-luminance contrast ratio against every
documented foreground/background pair in `static/app.css`:

```python
def relative_luminance(rgb: tuple[int, int, int]) -> float:
    def channel(c):
        c /= 255
        return c / 12.92 if c <= 0.03928 else ((c + 0.055) / 1.055) ** 2.4
    r, g, b = (channel(x) for x in rgb)
    return 0.2126 * r + 0.7152 * g + 0.0722 * b

def contrast_ratio(fg: tuple, bg: tuple) -> float:
    l1, l2 = relative_luminance(fg), relative_luminance(bg)
    if l2 > l1:
        l1, l2 = l2, l1
    return (l1 + 0.05) / (l2 + 0.05)
```

The test SHALL parse `static/app.css` for the documented
foreground/background token pairs (status badges, body text,
muted text, button states) and assert each pair clears the
WCAG threshold:

- **4.5:1** — body text (`--text` on `--bg`, `--text` on `--surface`)
- **3:1** — large text (≥ 18 px or ≥ 14 px bold), status
  badges (success/warn/error/info/accent backgrounds with
  their text), button states.

The list of audited pairs SHALL be a closed dict in the test
file; adding a new color combination to `app.css` without
extending the audit triggers a separate AST audit's "untested
token" failure.

### 11.20.7 Keyboard navigation + focus trap (REQ_SDD_WEB2_007)

Modal dialogs (onboarding wizard, recovery wizard, compare-runs
overlay) SHALL implement focus trapping via a small inline JS
helper (~30 LOC, no library):

```javascript
function trapFocus(modal) {
  const focusable = modal.querySelectorAll(
    'a, button, input, select, textarea, [tabindex]:not([tabindex="-1"])'
  );
  const first = focusable[0], last = focusable[focusable.length - 1];
  modal.addEventListener('keydown', (e) => {
    if (e.key !== 'Tab') return;
    if (e.shiftKey && document.activeElement === first) {
      e.preventDefault(); last.focus();
    } else if (!e.shiftKey && document.activeElement === last) {
      e.preventDefault(); first.focus();
    }
  });
  first?.focus();
}
```

Mounted on `htmx:afterSwap` for every fragment whose root
carries `role="dialog"`. The helper SHALL release focus back
to the trigger element when the modal is closed (HTMX's
`hx-on::after-request` carries the previous focus reference).

### 11.20.8 prefers-reduced-motion gate (REQ_SDD_WEB2_008)

`app.css` SHALL declare:

```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
  /* Disable polling spinners; SSE remains the live channel. */
  [data-spinner] { display: none; }
}
```

The dashboard's polling (`hx-trigger="every 2s"`) SHALL be
swapped for `hx-trigger="sse:live-state"` when
`prefers-reduced-motion` is set (the SSE handler runs without
visible animation). This is a `<meta name="hx-trigger-override">`
read at server-side render time; the operator's preference is
inferred from the request's `Sec-CH-Prefers-Reduced-Motion`
client hint where available, otherwise defaults to
non-reduced-motion (the safer default).

### 11.20.9 aria-label discipline (REQ_SDD_WEB2_009)

Every status badge in the dashboard chrome SHALL carry an
`aria-label` matching its semantic content, not its glyph:

```html
<span class="badge status-kill" aria-label="Kill switch state: KILL">⛔</span>
<span class="badge regime-bull" aria-label="Market regime: BULL">📈</span>
```

A test SHALL walk the rendered HTML for `class="badge"` and
assert every badge has a non-empty `aria-label`. Adding a new
badge type to the design system without an `aria-label`
trips the audit.

### 11.20.10 Notifications inbox ring buffer (REQ_SDD_WEB2_010)

The webapp registers an `InboxChannel` (satisfying the CR-001
`NotificationChannel` Protocol) on the application's
`NotificationFanOut` at boot. The channel writes to a
`collections.deque(maxlen=100)` on `app.state.notification_inbox`.
The notifications-panel route reads the deque (no mutation), so
the operator sees the last 100 events the bot emitted in the
current process lifetime.

The buffer is NOT persisted across restarts (REQ_NF_WEB2_001
no-new-schema constraint). A Phase-2 follow-up can promote the
buffer to a CR-008-backed repository if operators ask for
across-restart history.

### Detailed-design rules — §13.30

(See §13.30 below.)

---

## 12. Logging & Audit (`analytics/`, `safety/`)

JSON-line log schema — REQ_SDS_CRS_001:
```json
{"ts": "...", "category": "trade|decision|ks_event|phase_change|improvement_report|error",
 "corr_id": "tick-12345", "payload": {...}}
```

KS snapshot artifact — REQ_NF_AUD_001, REQ_SDS_CRS_002:
```json
{"snapshot_id": "...", "at": "...", "state_from": "ACTIVE", "state_to": "KILL",
 "trigger": {...}, "positions": [...], "pending_orders": [...],
 "equity_after_tax": 12345.67, "recent_decisions": [...] }
```

---

## 13. Detailed-Design Requirements (`REQ_SDD_*`)

These are the SDD's own decisions — the code SHALL implement them as
specified, and the test plan SHALL verify each.

### 13.1 Type system — `REQ_SDD_TYP`

- **REQ_SDD_TYP_001** — All monetary and percentage-of-capital quantities SHALL use `decimal.Decimal`, never `float`. *Derives from: REQ_NF_DET_001.* *V: T*
- **REQ_SDD_TYP_002** — Domain identifiers (`OrderId`, `TradeId`, `InstrumentId`, `StrategyId`, `SnapshotId`) SHALL be `NewType` aliases over `str` to prevent cross-type assignment. *Derives from: REQ_NF_TRC_001.* *V: I*
- **REQ_SDD_TYP_003** — Enumerations (`Currency`, `Side`, `OrderType`, `OrderStatus`, `Phase`, `MarketRegime`, `KillSwitchState`, `TriggerCategory`, `InstrumentClass`) SHALL be defined as `StrEnum` or `IntEnum`; raw strings/ints are forbidden at module boundaries. *Derives from: REQ_NF_TRC_001.* *V: I, T*
- **REQ_SDD_TYP_004** — `AllocationBucket` SHALL be a `StrEnum` with the five values `STOCK / TACTICAL / STRUCTURED / TURBO / CASH`. It is the key type for `PhaseConstraints.allocation_targets`. The bucket is *strategy-allocation*, not instrument-class — `STOCK` and `TACTICAL` both hold equity instruments but are budgeted separately so the core long-term and tactical strategies each have an explicit capital share. *Derives from: REQ_F_CAP_006, REQ_F_CAP_007, REQ_F_CAP_008, REQ_F_CAP_009, REQ_F_CAP_010, REQ_F_CAP_011, REQ_SDD_TYP_003.* *V: I, T*

### 13.2 Algorithms — `REQ_SDD_ALG`

- **REQ_SDD_ALG_001** — Tax computations SHALL round to 2 decimal places using ROUND_HALF_UP. *Derives from: REQ_F_TAX_001, REQ_F_TAX_002.* *V: T*
- **REQ_SDD_ALG_002** — Phase-engine downgrade hysteresis SHALL default to 10% below the lower-phase upper bound and SHALL be configurable in `phases.yaml`. *Derives from: REQ_F_CAP_005, REQ_SDS_MOD_004.* *V: T*
- **REQ_SDD_ALG_003** — Strategy stability score SHALL be a 12-month rolling Sharpe with at least 100 observations; below the observation floor the score SHALL be `None` and the candidate SHALL be rejected as immature. *Derives from: REQ_F_MTO_004, REQ_F_STR_003.* *V: T*
- **REQ_SDD_ALG_004** — Walk-forward windows SHALL default to (train=24m, valid=6m, oos=6m) for phases 1–4 and (train=60m, valid=12m, oos=24m) for phases 5–6; OOS Sharpe < 0.5× train Sharpe in any window SHALL flag collapse. *Derives from: REQ_F_BCT_008, REQ_F_BCT_009, REQ_F_MTO_004.* *V: T*
- **REQ_SDD_ALG_005** — Drawdown SHALL be computed as `1 − current_equity_after_tax / peak_equity_after_tax`, taken from the canonical equity curve in `portfolio/`. *Derives from: REQ_F_RSK_001, REQ_F_PRT_001.* *V: T*
- **REQ_SDD_ALG_006** — Single-day loss kill-switch threshold SHALL default to 5% of after-tax equity. *Derives from: REQ_S_KS_003.* *V: T*
- **REQ_SDD_ALG_007** — Rapid-decline detection SHALL trip on a ≥10% drawdown over 5 trading days (configurable). *Derives from: REQ_S_KS_003.* *V: T*
- **REQ_SDD_ALG_008** — Correlation guard SHALL use 60-day rolling Pearson correlation between candidate-instrument returns and the existing-portfolio return series; threshold default 0.85. *Derives from: REQ_F_RSK_003.* *V: T*
- **REQ_SDD_ALG_009** — Portfolio-level annualized volatility cap SHALL default to 12% in Phase 5 and 8% in Phase 6, and SHALL trip a DEGRADE-severity kill-switch trigger on breach. *Derives from: REQ_F_RSK_004, REQ_F_CAP_012.* *V: T*
- **REQ_SDD_ALG_010** — Phase-6 ensemble weights SHALL be inverse-volatility normalized (risk parity), with a global vol-targeting scaler. *Derives from: REQ_F_STR_004.* *V: T*
- **REQ_SDD_ALG_011** — Turbo knockout-distance score SHALL be a sigmoid centred at the configured minimum knockout distance (default 5%). *Derives from: REQ_F_TRB_002, REQ_F_TRB_003.* *V: T*
- **REQ_SDD_ALG_012** — Structured-product decomposition rules SHALL map: AUTOCALL → conditional equity + short vol; BARRIER → synthetic stock; CAPITAL_PROT → bond + call; LEV_CERT → leveraged derivative. *Derives from: REQ_F_STP_002.* *V: T*
- **REQ_SDD_ALG_013** — Structured-product stress scenarios SHALL include −20% crash, vol×3, correlation→1; failure of any single scenario SHALL cause admission rejection. *Derives from: REQ_F_STP_005.* *V: T*
- **REQ_SDD_ALG_014** — Structured-product issuer concentration SHALL be capped at 25% of the structured-product allocation, before the 10% portfolio cap is applied. *Derives from: REQ_F_STP_006.* *V: T*
- **REQ_SDD_ALG_015** — Fake-growth detection SHALL trip on any of: 30-day cumulative gain > 30%, single trade > 50% of capital, or realized vol > 2× rolling vol average. *Derives from: REQ_F_MIL_004.* *V: T*

### 13.3 Data structures — `REQ_SDD_DAT`

- **REQ_SDD_DAT_001** — `Order` and `Position` SHALL carry a non-optional `StopLoss` field; constructors SHALL reject `None`. *Derives from: REQ_F_CAP_014.* *V: T*
- **REQ_SDD_DAT_002** — `Position.opened_at` and `Position.avg_price` SHALL be set at construction and SHALL be the tax-basis source for realization-time net-gain computation. *Derives from: REQ_F_TAX_001, REQ_F_PRT_001.* *V: T*
- **REQ_SDD_DAT_003** — `EquityPoint` SHALL store `(at, equity_gross, equity_after_tax, drawdown_pct)`; the after-tax field is the canonical reference for downstream metrics. *Derives from: REQ_F_PRT_001, REQ_F_TAX_004.* *V: T*
- **REQ_SDD_DAT_004** — `RegistryEntry` SHALL store `(strategy_id, git_sha, config_hash, seed, metrics, validated_flag, created_at)`; validated entries SHALL be immutable in the registry store. *Derives from: REQ_F_MTO_005, REQ_NF_REP_001, REQ_SDS_CRS_003.* *V: T*

### 13.4 API & contracts — `REQ_SDD_API`

- **REQ_SDD_API_001** — `Strategy.evaluate(state)` SHALL be read-only over `state`; mutation of `state.portfolio` or any sub-object SHALL be a defect. *Derives from: REQ_SDS_MOD_006.* *V: T*
- **REQ_SDD_API_002** — Adapter contracts (`BrokerAdapter`, `MarketDataProvider`, `AlertChannel`, `Clock`) SHALL be declared as `typing.Protocol` and SHALL be runtime-checkable in tests via `isinstance` against a `@runtime_checkable` flag. *Derives from: REQ_SDS_INT_001, REQ_SDS_INT_002, REQ_SDS_INT_003.* *V: T*
- **REQ_SDD_API_003** — `SafetyLayer.must_halt()` SHALL be O(1) — a single atomic read of the state field — and SHALL NOT acquire locks or perform I/O. *Derives from: REQ_SDS_MOD_010.* *V: T*
- **REQ_SDD_API_004** — `Config` SHALL be a `@dataclass(frozen=True)` value; runtime mutation attempts SHALL raise `dataclasses.FrozenInstanceError`. *Derives from: REQ_SDS_INT_004, REQ_SDS_CFG_003.* *V: T*

### 13.5 Configuration defaults — `REQ_SDD_CFG`

- **REQ_SDD_CFG_001** — Default tax rate SHALL be `0.30` in `tax.yaml`. *Derives from: REQ_F_TAX_001, REQ_C_TAX_001.* *V: I*
- **REQ_SDD_CFG_002** — Default trade-gate multiplier SHALL be `5` in `tax.yaml`. *Derives from: REQ_F_TAX_003.* *V: I*
- **REQ_SDD_CFG_003** — Default phase boundaries SHALL be `[3000, 10000, 50000, 200000, 1000000]` (EUR) in `phases.yaml`. *Derives from: REQ_F_CAP_006, REQ_F_CAP_007, REQ_F_CAP_008, REQ_F_CAP_009, REQ_F_CAP_010, REQ_F_CAP_011.* *V: I*
- **REQ_SDD_CFG_004** — Default turbo scoring weights SHALL be `0.35 / 0.25 / 0.20 / 0.20` in `turbos.yaml`. *Derives from: REQ_F_TRB_003.* *V: I*
- **REQ_SDD_CFG_005** — Default meta-loop scoring weights SHALL be `0.4 / 0.3 / 0.2 / 0.1` in `meta_loop.yaml`. *Derives from: REQ_F_MTO_003.* *V: I*

### 13.6 Logging schema — `REQ_SDD_LOG`

- **REQ_SDD_LOG_001** — Trade log entries SHALL include `(trade_id, order_id, strategy_id, instrument_id, side, qty, price, fees, slippage, gross_pnl, net_pnl, tax_amount)`. *Derives from: REQ_NF_LOG_001, REQ_SDS_CRS_001.* *V: T*
- **REQ_SDD_LOG_002** — Kill-switch event log entries SHALL include `(snapshot_id, state_from, state_to, trigger_category, trigger_code, severity, message, raised_at)`. *Derives from: REQ_NF_AUD_001, REQ_SDS_CRS_002.* *V: T*
- **REQ_SDD_LOG_003** — `ImprovementReport` log entries SHALL include `(cycle_id, best_strategy_id, deltas, risk_assessment, rejected_ids, rejection_reasons, generated_at)`. *Derives from: REQ_F_MTO_007.* *V: T*

### 13.7 Module structure & implementation — `REQ_SDD_IMP`

- **REQ_SDD_IMP_001** — Source-tree layout SHALL match the SDS module decomposition exactly: every module named in SDS §3 SHALL exist as a top-level package directory under `trading_system/`, and no directory outside that list SHALL appear in the runtime tree. *Derives from: REQ_NF_TRC_001, REQ_SDS_ARC_001.* *V: T*
- **REQ_SDD_IMP_002** — Each module SHALL declare an `__all__` listing its public surface; symbols not in `__all__` SHALL be considered internal and SHALL NOT be imported by other modules. *Derives from: REQ_NF_TRC_001, REQ_SDS_ARC_001.* *V: T*
- **REQ_SDD_IMP_003** — The dependency graph between top-level packages SHALL be acyclic; an automated check (`tools/check_imports.py`) SHALL run in CI and fail on any cycle. *Derives from: REQ_SDS_ARC_001.* *V: T*
- **REQ_SDD_IMP_004** — Each module's package docstring SHALL list the SRS / SDS / SDD requirement IDs it implements; the traceability tool SHALL fail if a module exists with no REQ references in its source. *Derives from: REQ_NF_TRC_001.* *V: T*
- **REQ_SDD_IMP_005** — The runtime tree (`trading_system/`) SHALL NOT import from `strategy_lab/` outside of `strategy_lab/registry/` (read-only); the import-graph check SHALL enforce this. *Derives from: REQ_SDS_MOD_014, REQ_SDS_FLO_004.* *V: T*
- **REQ_SDD_IMP_006** — Engine modules (`tax/`, `risk/`, `phase_engine/`, `screener/`, `turbo_selector/`, `structured_products/`, `capital_flow/`, `safety/`) SHALL contain no top-level I/O calls and no module-level mutable state. *Derives from: REQ_SDS_ARC_002.* *V: T*

### 13.8 Error handling — `REQ_SDD_ERR`

- **REQ_SDD_ERR_001** — Validation failures at type construction SHALL raise `ValueError`; all other module-boundary failures SHALL return `Result[T, E]`. Exceptions SHALL NOT be used for control flow inside the engine layer. *Derives from: REQ_NF_DET_001, REQ_SDS_MOD_002.* *V: T*
- **REQ_SDD_ERR_002** — `BrokerAdapter` and `MarketDataProvider` errors SHALL be mapped to `Result[T, str]` with a category prefix (`broker:`, `data:`, `network:`, `auth:`); raw third-party exceptions SHALL NOT escape the adapter layer. *Derives from: REQ_F_BRK_005, REQ_S_KS_005.* *V: T*
- **REQ_SDD_ERR_003** — Any internal inconsistency in `risk/` (e.g., contradictory verdicts on the same proposal) SHALL raise a kill-switch INTEGRITY trigger — silent recovery is forbidden. *Derives from: REQ_F_RSK_005, REQ_S_KS_006, REQ_SDS_MOD_009.* *V: T*
- **REQ_SDD_ERR_004** — Configuration validation errors SHALL include the file path, the offending key path, and a human-readable reason; the process SHALL exit with code 2 (config error) without entering DEGRADED mode. *Derives from: REQ_SDS_CFG_002.* *V: T*
- **REQ_SDD_ERR_005** — A failed `AlertChannel.deliver` SHALL retry with exponential backoff up to 3 attempts; failure after 3 SHALL be logged and SHALL NOT block the calling module. *Derives from: REQ_SDS_INT_003.* *V: T*

### 13.9 Performance & complexity — `REQ_SDD_PER`

- **REQ_SDD_PER_001** — `SafetyLayer.must_halt()` SHALL execute in O(1) time and SHALL NOT acquire locks or perform I/O; benchmarked to < 1µs on commodity hardware. *Derives from: REQ_SDS_MOD_010, REQ_SDD_API_003.* *V: T*
- **REQ_SDD_PER_002** — `PhaseEngine.resolve()` SHALL execute in O(N) where N is the number of phases (6 by default), i.e., effectively O(1). *Derives from: REQ_F_CAP_002.* *V: T*
- **REQ_SDD_PER_003** — `RiskEngine.pre_trade()` SHALL execute in O(P) where P is the number of open positions; correlation lookup SHALL be cached per tick. *Derives from: REQ_F_RSK_003.* *V: T*
- **REQ_SDD_PER_004** — Backtest throughput on the mock provider SHALL achieve ≥ 10,000 ticks/second per strategy on a single CPU core for the deterministic seeded path. *Derives from: REQ_F_BCT_001, REQ_SDS_FLO_003.* *V: T*
- **REQ_SDD_PER_005** — Portfolio mutation paths (`apply()`, equity recording) SHALL be O(1) amortized; the equity curve SHALL be append-only. *Derives from: REQ_F_PRT_001.* *V: T*

### 13.10 Testability & fixtures — `REQ_SDD_TST`

- **REQ_SDD_TST_001** — A shared `BrokerAdapter` conformance test suite (`tests/adapters/conformance.py`) SHALL parameterize over every concrete adapter; `LocalBrokerAdapter` SHALL pass it as the lifecycle's reference baseline, and any future live-broker adapter SHALL pass the identical scenarios before being shipped. *Derives from: REQ_F_BRK_002, REQ_F_BRK_003, REQ_SDS_INT_001.* *V: T*
- **REQ_SDD_TST_002** — `MockMarketDataProvider` SHALL produce identical bar series for identical (seed, symbol, timeframe, range) tuples; this SHALL be verified by a property test. *Derives from: REQ_NF_DET_001, REQ_SDS_INT_002.* *V: T*
- **REQ_SDD_TST_003** — Tax-engine tests SHALL include boundary cases: zero gain, exact gate threshold (`5 × fees`), one cent above and below threshold, and round-half-up tie-breakers. *Derives from: REQ_F_TAX_003, REQ_SDD_ALG_001.* *V: T*
- **REQ_SDD_TST_004** — Phase-engine tests SHALL include a hysteresis-flapping fixture that traverses each boundary in both directions; no boundary SHALL produce more than one transition per traversal. *Derives from: REQ_F_CAP_005, REQ_SDD_ALG_002.* *V: T*
- **REQ_SDD_TST_005** — Kill-switch tests SHALL cover every trigger code (financial, strategy, execution, integrity); every state transition SHALL produce a non-empty audit snapshot. *Derives from: REQ_S_KS_003, REQ_S_KS_004, REQ_S_KS_005, REQ_S_KS_006, REQ_NF_AUD_001.* *V: T*
- **REQ_SDD_TST_006** — Backtest reproducibility SHALL be asserted by running each shipped strategy twice with the same `(seed, config_hash, data)` and diffing trade logs and equity curves; any difference SHALL fail the build. *Derives from: REQ_NF_REP_001, REQ_F_MTO_005, REQ_SDS_CRS_003.* *V: T*

### 13.11 Naming & conventions — `REQ_SDD_NAM`

- **REQ_SDD_NAM_001** — Type names SHALL be `PascalCase`; function and variable names SHALL be `snake_case`; constants SHALL be `UPPER_SNAKE_CASE`. Linter (`ruff`) configured to enforce. *Derives from: REQ_NF_TRC_001.* *V: T*
- **REQ_SDD_NAM_002** — Concrete adapter classes SHALL end in `Adapter` (e.g., `LocalBrokerAdapter`); abstract / protocol equivalents SHALL be the unsuffixed name (`BrokerAdapter` is the protocol). *Derives from: REQ_SDS_INT_001.* *V: I*
- **REQ_SDD_NAM_003** — Configuration record types SHALL end in `Config` (e.g., `ScreenerConfig`, `RiskConfig`); the loaded root object SHALL be the singleton `Config`. *Derives from: REQ_SDS_INT_004, REQ_SDD_API_004.* *V: I*
- **REQ_SDD_NAM_004** — Result-returning function names SHALL describe the outcome (`trade_passes_gate`, `must_halt`, `decompose`); functions returning `Result` SHALL NOT be named with side-effect verbs. *Derives from: REQ_SDD_ERR_001.* *V: I*

### 13.12 Additional algorithmic decisions — `REQ_SDD_ALG` (continued)

- **REQ_SDD_ALG_016** — `RiskEngine.pre_trade` SHALL evaluate gates in this order and SHALL short-circuit on the first failure: kill-switch → risk-per-trade-band → stop-loss-presence → class-cap → correlation → regime. *Derives from: REQ_F_RSK_001, REQ_S_KS_011, REQ_SDS_FLO_001.* *V: T*
- **REQ_SDD_ALG_017** — `CapitalFlow.observe` SHALL maintain `injections` sorted by `at` ascending; out-of-order insertion SHALL re-sort, never silently corrupt, the timeline. *Derives from: REQ_F_CFL_001, REQ_F_CFL_004.* *V: T*
- **REQ_SDD_ALG_018** — `Screener` SHALL evaluate filters in this order (cheapest first): yield band → payout ratio → free cash flow → debt/equity → dividend history; this is observable in test traces. *Derives from: REQ_F_SCR_001.* *V: T*
- **REQ_SDD_ALG_019** — `Backtest` tick ordering SHALL be deterministic by `(timestamp ASC, instrument_id ASC, sequence_id ASC)`; replays with the same seed and inputs SHALL produce bit-identical orderings. *Derives from: REQ_NF_DET_001, REQ_F_BCT_001.* *V: T*
- **REQ_SDD_ALG_020** — `PhaseConstraints.allocation_targets` SHALL sum to `1.0 ± 1e-9`; deviations SHALL fail config validation. *Derives from: REQ_F_CAP_006, REQ_F_CAP_007, REQ_F_CAP_008, REQ_F_CAP_009, REQ_F_CAP_010, REQ_F_CAP_011, REQ_SDS_MOD_001.* *V: T*
- **REQ_SDD_ALG_021** — Screener filter rules SHALL be exposed as a public immutable `FILTER_RULES: tuple[FilterRule, ...]` whose order pins the REQ_SDD_ALG_018 evaluation sequence (`yield -> payout -> free_cash_flow -> debt_equity -> history`). The order SHALL be observable from outside without instrumenting predicate calls. *Derives from: REQ_SDD_ALG_018, REQ_F_SCR_001.* *V: T*
- **REQ_SDD_ALG_022** — `screen(universe, data, cfg)` SHALL treat an `Err` from `data.fundamentals(stock)` as a silent drop (unknown fundamentals = the screener cannot vouch for the candidate); it SHALL NOT panic, SHALL NOT emit the candidate, and SHALL NOT propagate the `Err` upward. The output sort SHALL be stable so ties keep universe order. *Derives from: REQ_F_SCR_002, REQ_SDD_ERR_001, REQ_SDD_API_002.* *V: T*
- **REQ_SDD_ALG_023** — Screener score helpers (`stability_score`, `yield_quality_score`, `valuation_score`) SHALL each return a `Decimal` clamped to `[0, 1]` and SHALL depend only on fields present on `Fundamentals`. The default formulas are: stability = `min(history_years / stability_full_years, 1)` (default 20-year saturation); yield_quality = `clamp(1 - payout_ratio / payout_max)`; valuation = `clamp(1 - debt_equity / debt_equity_max)`. Future data-layer enrichment MAY substitute richer formulas but SHALL keep the same Protocol surface. *Derives from: REQ_F_SCR_002.* *V: T*

### 13.13 Additional data-structure rules — `REQ_SDD_DAT` (continued)

- **REQ_SDD_DAT_005** — `Trade.fees` SHALL be the executed fee amount returned by the adapter, never an estimate; estimates live on `TradeProposal.expected_fees` only. *Derives from: REQ_F_BCT_002.* *V: T*
- **REQ_SDD_DAT_006** — `Order.quantity` and `Position.quantity` magnitude SHALL be strictly positive at construction; zero or negative magnitudes SHALL raise `ValueError`. *Derives from: REQ_F_RSK_001.* *V: T*
- **REQ_SDD_DAT_007** — `Phase` enum values SHALL be the integers 1..6; constructors SHALL reject any other value. *Derives from: REQ_F_CAP_003.* *V: T*
- **REQ_SDD_DAT_008** — `KillSwitchTrigger.snapshot_id` SHALL be a non-empty string referencing an existing audit-log artifact; transitions SHALL refuse to advance state without one. *Derives from: REQ_NF_AUD_001, REQ_S_KS_007.* *V: T*
- **REQ_SDD_DAT_009** — Screener output types SHALL be: `ScoreBreakdown(stability, yield_quality, valuation)` with each component a `Decimal` in `[0, 1]`; `ScoredStock(stock, score, breakdown)` with a `Decimal` total `score` in `[0, 1]`. Both SHALL validate the `[0, 1]` range at construction. The `breakdown` field SHALL travel with every `ScoredStock` so downstream consumers can audit the score composition. *Derives from: REQ_F_SCR_002, REQ_NF_LOG_001.* *V: T*
- **REQ_SDD_DAT_010** — `YFinanceCache.CacheKey` SHALL be `(symbol, timeframe, start, end)` where `symbol` is the Yahoo-suffixed string and `timeframe` is the `Timeframe.value` (e.g., `"1d"`); two CacheKeys are equal iff every component is equal at full timestamp precision. *Derives from: REQ_F_DAT_004, REQ_NF_DAT_001.* *V: T*
- **REQ_SDD_DAT_011** — `data/yfinance/symbols.yahoo_symbol_for(instr)` SHALL map an `Instrument` to its Yahoo suffix using its `exchange` field; coverage SHALL include at minimum AS / PA / DE / L (Euronext, Deutsche Börse, LSE) and bare symbols for US listings; an unknown exchange SHALL return `Err("data:unknown_exchange:<exchange>")` from any caller, never silently substitute. *Derives from: REQ_F_DAT_002.* *V: T*
- **REQ_SDD_DAT_012** — Adapter error categories SHALL be the closed set `{data:cache_miss_offline, data:not_found, data:rate_limited, data:network, data:cache_corrupt, data:unknown_exchange, data:not_supported}` — each prefixed with `data:`; transient categories (`data:rate_limited`, `data:network`) SHALL be retried with exponential backoff up to 3 attempts inside the network-call boundary, mirroring `REQ_SDD_ERR_005`. *Derives from: REQ_F_DAT_001, REQ_SDD_ERR_002, REQ_SDD_ERR_005.* *V: T*
- **REQ_SDD_DAT_013** — `YFinanceMarketDataProvider.latest(instr)` SHALL NOT open a network connection regardless of `allow_network`; it SHALL return the most recent bar already in the cache for the instrument's most-recent cached range, or `Err("data:not_found:...")` if none exists. Callers driving backtests SHOULD prefer `bars(...)` over `latest(...)`. *Derives from: REQ_F_DAT_005, REQ_F_DAT_006, REQ_NF_DAT_001.* *V: T*
- **REQ_SDD_DAT_014** — **CR-021 (2026-05-23).** `YFinanceCache.get_bars(key)` SHALL perform a two-pass lookup: (1) the exact-key path returns the file at `<root>/<symbol>/<timeframe>/<CacheKey.filename()>` when it exists; (2) on miss it SHALL scan `<root>/<symbol>/<timeframe>/*_bars.jsonl`, parse each filename's `(file_start, file_end)`, and serve the request from any cached file whose stored window envelopes `[key.start, key.end]` after slicing to `key.start <= bar.at <= key.end`. The widest enveloping file SHALL win when several candidates match. Corrupted files SHALL be skipped silently and the next candidate tried. *Derives from: REQ_F_DAT_005, REQ_SDD_DAT_010.* *V: T*
- **REQ_NF_DAT_004** — **CR-021 (2026-05-23).** The bars returned by `REQ_SDD_DAT_014`'s envelope path SHALL be bit-identical (same Bar values, same order) to what an exact-key recorder run for `[key.start, key.end]` would have produced. The slice predicate SHALL be inclusive on both endpoints. *Derives from: REQ_NF_DAT_001, REQ_SDD_DAT_014.* *V: T*
- **REQ_SDD_DAT_015** — **CR-022 (2026-05-23).** `YFinanceMarketDataProvider.fetch_live_bars(instr, tf, start, end)` SHALL bypass the cache lookup and call the network when `allow_network=True`, persisting the downloaded bars to the cache before returning. On network failure (`data:network:*` / `data:rate_limited:*`) it SHALL fall back to `YFinanceCache.get_bars(key)` (which includes the `REQ_SDD_DAT_014` envelope search) so the paper runtime's `REQ_F_PAP_002` graceful-degradation path keeps working. When `allow_network=False` it SHALL skip the network attempt entirely and serve from cache or return `data:cache_miss_offline:<symbol>`. The backtest path SHALL continue to call `bars(...)` (cache-first) so `REQ_NF_DAT_001` replay determinism is unaffected. *Derives from: REQ_F_PAP_002, REQ_F_PAP_010, REQ_F_DAT_005, REQ_F_DAT_006.* *V: T*
- **REQ_SDD_DAT_016** — **CR-023 (2026-05-30).** `YFinanceCache.get_bars_overlap(key)` SHALL be a THIRD-pass lookup helper exposed alongside `get_bars`. Semantics: scan `<root>/<symbol>/<timeframe>/*_bars.jsonl`, parse each filename's `(file_start, file_end)`, and serve from any cached file whose stored window *intersects* (not strictly envelopes) `[key.start, key.end]`. The returned bars SHALL be sliced to `max(file_start, key.start) <= bar.at <= min(file_end, key.end)`. When the intersection is empty (no cached file overlaps the requested window) the helper SHALL return `Nothing()`. The widest-intersection file SHALL win; lexicographic filename order breaks ties (mirrors `REQ_SDD_DAT_014`'s envelope discipline). The helper is **fallback-only**: `fetch_live_bars`'s network-failure path SHALL invoke `get_bars_overlap` (not the strict envelope) so the paper-trading runtime surfaces the cached prefix when `file_end < now()` instead of treating the partial coverage as a miss. The strict-envelope `REQ_SDD_DAT_014` path remains the backtest engine's contract (`Backtest.run()` calls `bars()` which is unchanged) so `REQ_NF_DAT_001` replay determinism is preserved. *Derives from: REQ_F_PAP_002, REQ_SDD_DAT_014, REQ_SDD_DAT_015.* *V: T*

### 13.14 Additional API contracts — `REQ_SDD_API` (continued)

- **REQ_SDD_API_005** — `Strategy.id` SHALL be unique within the registry; attempting to store a second validated entry under the same id SHALL raise. *Derives from: REQ_F_MTO_005.* *V: T*
- **REQ_SDD_API_006** — `BrokerAdapter.submit` and `BrokerAdapter.cancel` SHALL be idempotent for at-most-once semantics: re-submission with the same client-side order id SHALL return the original `OrderId`. *Derives from: REQ_F_BRK_001, REQ_S_KS_005.* *V: T*
- **REQ_SDD_API_007** — `MarketDataProvider.bars` SHALL return bars in strictly ascending `at` order; out-of-order data SHALL be flagged as a corrupted-feed kill-switch trigger. *Derives from: REQ_S_KS_005, REQ_SDS_INT_002.* *V: T*

### 13.15 Sector rotation — `REQ_SDD_SCT` (CR-010)

- **REQ_SDD_SCT_001** — `RegimeSectorBias.table` weights SHALL sum to `1.0 +/- 1e-9` per regime; the constructor SHALL reject any regime row that violates the invariant. *Derives from: REQ_F_SCT_002, REQ_SDD_ALG_020.* *V: T*
- **REQ_SDD_SCT_002** — `SectorRotator.evaluate(state, phase)` SHALL short-circuit to `()` when `phase < Phase.FIVE`; the implementation SHALL NOT consult the regime, screener output, or `HoldingState` in that branch. *Derives from: REQ_F_SCT_001, REQ_SDS_SCT_002.* *V: T*
- **REQ_SDD_SCT_003** — `SectorTaxonomy.validate(sector)` SHALL return `Err("data:unknown_sector:<sector>")` for any sector not in `allowed`; the rotator SHALL drop a rotation cycle on any unknown sector encountered in the screener output rather than silently substituting. *Derives from: REQ_F_SCT_005, REQ_SDD_DAT_012.* *V: T*
- **REQ_SDD_SCT_004** — `RotationProposal` SHALL be a `@dataclass(frozen=True, slots=True)` carrying `(source_regime, source_weights, dest_weights, decided_at, policy_id)`; runtime mutation SHALL raise `FrozenInstanceError`. *Derives from: REQ_F_SCT_007, REQ_SDD_API_004.* *V: T*
- **REQ_SDD_SCT_005** — `HoldingState` SHALL be the single mutable cursor for the rotator; reads from outside the rotator SHALL go through accessors that return frozen copies. The cursor's `quarter_started_at` SHALL be reset on quarter rollover so `rotations_this_quarter` resets together. *Derives from: REQ_F_SCT_006, REQ_SDS_SCT_003.* *V: T*
- **REQ_SDD_SCT_006** — A regime episode SHALL be the half-open interval `[entered_at, regime_change_at)`; the whipsaw dampener counts direction-changes inside one episode. Crossing into a new regime SHALL reset both the episode tuple and the direction-change counter. *Derives from: REQ_F_SCT_004.* *V: T*
- **REQ_SDD_SCT_007** — `min_holding_days` SHALL be enforced on every sector flagged for exit (target weight < current weight); if any flagged sector has `since_entry < min_holding_days`, the entire rotation cycle SHALL be skipped. *Derives from: REQ_F_SCT_003.* *V: T*

### 13.16 Persistence layer — `REQ_SDD_PER` (CR-008)

- **REQ_SDD_PER_001** — `persistence.connection.Connection` SHALL be the only module that calls `sqlite3.connect`. PRAGMAs SHALL be applied in order: `journal_mode=WAL`, `synchronous=NORMAL`, `foreign_keys=ON`, `busy_timeout=<configured>`. Construction failures SHALL surface as `Err("persistence:open_failed:<path>:<reason>")` — engine modules SHALL never see a raw `sqlite3.Error`. *Derives from: REQ_F_PER_010, REQ_SDS_PER_001, REQ_SDS_PER_004.* *V: T*
- **REQ_SDD_PER_002** — Repository writes SHALL be wrapped in `BEGIN IMMEDIATE` / `COMMIT` (or `ROLLBACK` on `Err`). The trading process SHALL hold a single writer connection; concurrent readers (CR-004 web UI, inspection scripts) SHALL open their own connections per process. The repository SHALL NOT auto-reconnect on a closed connection — that signals a programmer error and panics. *Derives from: REQ_F_PER_003, REQ_SDS_PER_004.* *V: T*
- **REQ_SDD_PER_003** — Mapper functions SHALL be pure — `domain -> row dict` and `row dict -> domain` — with no I/O or globals. Every numeric field SHALL go through `Decimal(str(...))` on read; every timestamp SHALL be `datetime.fromisoformat`. The closed error set for the persistence boundary SHALL be `{persistence:locked, persistence:integrity, persistence:not_found, persistence:corrupt, persistence:open_failed, persistence:migration_sha_mismatch, persistence:migration_failed, registry:token_invalid}`. *Derives from: REQ_F_PER_005, REQ_SDS_PER_002, REQ_SDD_ERR_002.* *V: T*
- **REQ_SDD_PER_004** — `MigrationRunner.run(dry_run=False)` SHALL: (a) ensure `schema_migrations` exists; (b) load the applied-set `{filename -> sha256}`; (c) for each on-disk migration in lexicographic order, refuse to proceed if a previously-applied file's SHA-256 has changed (`Err("persistence:migration_sha_mismatch:<filename>")`); (d) execute each pending migration's SQL inside a transaction and record the row on success. `dry_run=True` SHALL return the list of would-be-applied filenames without touching the DB. *Derives from: REQ_F_PER_004, REQ_SDS_PER_003, REQ_NF_PER_001.* *V: T*
- **REQ_SDD_PER_005** — `RegistryRepository.request_promotion` SHALL verify the operator HMAC token via the same `HmacOperatorTokenVerifier` that backs the KS recovery flow (`REQ_S_KS_009`); failure surfaces as `Err("registry:token_invalid")`. On success the repository SHALL atomically (a) mark the entry validated and (b) append a row to `registry_promotions` carrying `promoted_by` (operator id from the verified token), `promoted_at` (server time), `promoter_token_hash` (SHA-256 of the presented token; the token itself SHALL NEVER be persisted), and `promotion_rationale`. *Derives from: REQ_F_PER_006, REQ_S_KS_009.* *V: T*
- **REQ_SDD_PER_006** — `BacktestResultRepository.lookup(strategy_id, git_sha, config_hash, seed)` SHALL return `Ok(BacktestResult)` for the exact tuple match and `Err("persistence:not_found:...")` otherwise; the stored shape SHALL round-trip through `mappers.backtest_result_*` so the read-back `BacktestResult` is `==` to the originally-archived value (REQ_NF_PER_001). *Derives from: REQ_F_PER_007, REQ_NF_PER_001, REQ_NF_REP_001.* *V: T*
- **REQ_SDD_PER_007** — `KillSwitchSnapshotRepository.write(snapshot)` SHALL be the default `SnapshotSink` Protocol implementation (replacing `FileSnapshotSink`); `KillSwitchSnapshotRepository.get(snapshot_id)` SHALL retrieve the snapshot by id. The migration from `FileSnapshotSink` SHALL be a configuration toggle (`safety.snapshot_backend: filesystem | persistence`) so the old JSON-lines path remains available as an export option. *Derives from: REQ_F_PER_008, REQ_NF_AUD_001.* *V: T*
- **REQ_SDD_PER_008** — Every schema table SHALL carry an `account_id` column with `DEFAULT 'default'`. Repositories SHALL accept an `account_id` parameter on every read and write; the single-account default fills `'default'`. CR-006's Phase-6 implementation SHALL be a code-only change to the repository call sites (no schema migration). *Derives from: REQ_F_PER_009.* *V: T*

### 13.17 Multi-account orchestration — `REQ_SDD_ACC` (CR-006)

Design-only. Code lands in Phase 6; these rules constrain the
Phase-6 implementation slice.

- **REQ_SDD_ACC_001** — `Account` SHALL be a `@dataclass(frozen=True, slots=True)` with the eight identity fields enumerated in §11.7. Mutable per-account state (open positions, equity curve, capital ledger, milestone cursor) SHALL live on the referenced objects (`Portfolio`, `CapitalFlow`, `MilestoneController`), not on `Account` itself; `Account` SHALL never gain a mutating method. *Derives from: REQ_F_ACC_001, REQ_SDD_DAT_001.* *V: I, T*
- **REQ_SDD_ACC_002** — `AccountRegistry.tick(now)` SHALL iterate `sorted(self._accounts)` and call each account's pipeline sequentially. `PortfolioGroup` snapshots SHALL be rebuilt by `_refresh_portfolio_group()` AFTER the last per-account pipeline returns. A snapshot read by an account during its own pipeline SHALL therefore observe the previous tick's household state — never the in-flight one. *Derives from: REQ_F_ACC_002, REQ_SDS_ACC_002, REQ_NF_DET_001.* *V: T*
- **REQ_SDD_ACC_003** — `TaxModel.apply_realized(gain, position_meta)` SHALL return `Ok(gross)` unchanged when `gain.amount <= 0` (losses pass through pre-tax in every model). Models SHALL NOT consult any state outside their own constructed fields and `position_meta`; runtime swaps of the model are forbidden (the per-account binding is fixed at startup per REQ_SDS_ACC_003). `FranceCTOTaxModel.rate` SHALL default to `Decimal("0.30")`. *Derives from: REQ_F_ACC_005, REQ_C_TAX_001.* *V: T*
- **REQ_SDD_ACC_004** — `PortfolioGroup` SHALL expose READ methods only — `household_equity`, `household_drawdown`, `exposure_by_instrument`, `exposure_by_class`, and `equity_curve`. Any attempt to add a write method SHALL fail design review. Currency normalisation SHALL happen at the household-tick boundary against `config.system.base_currency`; missing FX rates SHALL surface as `Err("accounts:fx_missing:<from>:<to>")` from the household-level FX helper, never as a silent zero. *Derives from: REQ_F_ACC_007.* *V: T, I*
- **REQ_SDD_ACC_005** — `cross_account_risk.gate(proposal, target_account, group, cap_pct)` SHALL run AFTER the per-account `RiskEngine.pre_trade` and BEFORE order submission. When `group.registry.size() == 1` the function SHALL return `Ok(None)` without computing aggregates (single-account no-op, REQ_NF_ACC_001). Otherwise it SHALL sum the household's `exposure_by_instrument()` for the candidate symbol, add `proposal.signed_exposure()`, and reject with `Err("risk:cross_account_concentration:<symbol>")` when `|projected| / household_equity > cap_pct`. *Derives from: REQ_F_ACC_008, REQ_SDS_ACC_004, REQ_SDS_FLO_001.* *V: T*
- **REQ_SDD_ACC_006** — `HouseholdDrawdownTrigger.evaluate()` SHALL be called from `safety/` at the end of every tick boundary (after `_refresh_portfolio_group()`). The DEGRADE threshold SHALL default to `0.12`; the KILL threshold SHALL be the minimum of every active account's per-phase drawdown floor (so a household with one Phase-1 account and one Phase-5 account uses the Phase-1 15% floor, not the Phase-5 15% / Phase-6 12% mix). Operator may tighten via `config/accounts.yaml`; loosening SHALL be rejected at config-validation time. *Derives from: REQ_F_ACC_009, REQ_S_KS_003, REQ_SDS_FLO_005.* *V: T*
- **REQ_SDD_ACC_007** — Operator-token verification SHALL extend `HmacOperatorTokenVerifier` to embed an `account_id` claim. The token payload SHALL be `<iso_timestamp>:<account_id>:<hex_signature>`; the verifier SHALL reject a token whose embedded `account_id` does not equal the targeted account, returning `Err("registry:token_invalid")` (REQ_SDD_PER_003 closed error set, no new category). Read endpoints (dashboard, household reports) SHALL accept a household-scoped token whose `account_id` slot is the literal sentinel `"household"`. *Derives from: REQ_F_ACC_010, REQ_S_KS_009, REQ_SDD_PER_005.* *V: T*
- **REQ_SDD_ACC_008** — `main.py` startup SHALL load `config/accounts.yaml` via `AccountsConfig.load_or_exit`; when the file is absent it SHALL synthesise a single `Account(id=AccountId("default"), …)` from the existing system / phases / risk configs and register it. The legacy CLI invocation SHALL produce bit-identical decisions to the pre-CR-006 entry point given the same inputs — verified by `TC_ACC_001`. *Derives from: REQ_F_ACC_003, REQ_NF_ACC_001, REQ_O_002.* *V: T, D*

#### CR-024 — Operator-token lifecycle — `REQ_SDD_TOK_001..005`

- **REQ_SDD_TOK_001** — Token format SHALL be the four-segment string `<iso_timestamp>:<account_id>:<jti>:<hex_signature>` where `jti = uuid4().hex` (32 lowercase hex chars). The HMAC SHALL be computed over `<iso_timestamp>:<account_id>:<jti>` so altering any of the three segments invalidates the signature. Tokens in the legacy three-segment shape `<iso_timestamp>:<account_id>:<hex_signature>` SHALL still verify (signature computed over the two-field form) so existing in-flight tokens survive the rollout; legacy tokens carry no `jti` and SHALL be unrevocable — the operator's lever is secret rotation per `REQ_SDD_TOK_003`. `issue(...)` SHALL ALWAYS generate the four-segment form. *Derives from: REQ_F_TOK_001, REQ_F_ACC_010, REQ_NF_LIF_002.* *V: T*
- **REQ_SDD_TOK_002** — `TokenRevocationList.is_revoked(account_id, jti) -> bool` SHALL be O(1) via a `dict[AccountId, set[str]]` cache populated at startup from `OperatorTokenRevocationRepository.list_all()` and re-loaded on every `revoke(...)` write so single-process deployments see immediate effect (REQ_NF_WEB_001 child-process isolation makes this the v1 contract; multi-process deployments are a follow-up CR). `verify(...)` SHALL check the revocation list BEFORE the TTL check; a revoked token SHALL surface as `Err("registry:token_revoked")` (NEW categorised code added to REQ_SDD_PER_003's closed set under the CR-024 cascade). Legacy `jti`-less tokens SHALL skip the revocation check (cannot be revoked; see `REQ_SDD_TOK_001`). *Derives from: REQ_F_TOK_002, REQ_NF_WEB_001.* *V: T*
- **REQ_SDD_TOK_003** — Multi-secret evaluation order — `verify(...)` SHALL first attempt signature verification against `secret`; on mismatch + when `previous_secret is not None` it SHALL attempt verification against `previous_secret`. `issue(...)` SHALL ALWAYS sign with `secret`. `rotate_secret(new_secret)` SHALL execute in this order: (1) validate `new_secret` is non-empty; (2) assign `self.previous_secret = self.secret`; (3) assign `self.secret = new_secret`. The method is NOT thread-safe at the language level; deployments needing concurrent rotation MUST serialise calls (single-writer expectation matches REQ_F_PER_003's persistence-layer convention). *Derives from: REQ_F_TOK_003, REQ_F_PER_003.* *V: T*
- **REQ_SDD_TOK_004** — `seconds_until_expiry(token) -> Option[int]` SHALL parse the token's `iso_timestamp`, compute `(issued_at + ttl) - now`, and return `Some(max(0, int(remaining.total_seconds())))` when the token's signature + jti revocation + format checks all pass; otherwise `Nothing()`. The dashboard SHALL render a warning banner when the value satisfies `0 < remaining < warn_below_seconds` (default `60`). The accessor SHALL NOT log a SECURITY entry — it's an idempotent read, not a verification event. *Derives from: REQ_F_TOK_004, REQ_NF_TOK_001.* *V: T*
- **REQ_SDD_TOK_005** — `trading-bot issue-token` SHALL be a `trading_system/cli.py` subcommand. Argument shape: `--account-id <id>` (required); `--ttl <seconds>` (default 86400); `--secret-env <var>` (default `TRADING_BOT_OPERATOR_SECRET`); `--previous-secret-env <var>` (optional). The subcommand SHALL read the secret from `os.environ[args.secret_env]`; absent env var SHALL exit 1 with a categorised stderr message. Raw secrets SHALL NEVER appear in argv (no `--secret <hex>` flag). On success the subcommand SHALL write the token to stdout (one line, no trailing whitespace) and emit a SECURITY structured-log entry under `category="security"` with `payload={"event": "issue_cli", "account_id": ..., "jti": ..., "ttl": ...}`. *Derives from: REQ_F_TOK_005, REQ_NF_TOK_001, REQ_O_004.* *V: T*

### 13.18 Remote notifications — `REQ_SDD_NOT` (CR-001)

Design-only. Code lands in Phase 6.

- **REQ_SDD_NOT_001** — Notification payloads SHALL be `@dataclass(frozen=True, slots=True)` instances of the closed union `{KillSwitchEvent, TradeApprovalRequest, ApprovalResponse, Summary, AnomalyAlert, Error}`. `NotificationChannel.deliver` SHALL accept `NotificationPayload` (the union type) and return `Result[None, str]` with categorised `Err` strings from `{notifications:timeout, notifications:approval_timeout:<id>, notifications:approval_denied:<id>, notifications:transport:<reason>, notifications:rate_limited, registry:token_invalid}`. *Derives from: REQ_F_NOT_001, REQ_F_NOT_005, REQ_SDS_NOT_001, REQ_SDD_ERR_002.* *V: T*
- **REQ_SDD_NOT_002** — `ApprovalGate.evaluate(proposal, *, account_id)` SHALL return `Ok(None)` immediately when `proposal.expected_loss <= approval_threshold` (gate skipped for low-stakes proposals). Otherwise it SHALL emit a `TradeApprovalRequest` via the fan-out and poll the response inbox until a verified `ApprovalResponse` arrives or `timeout_seconds` elapses. Polling SHALL use a short bounded sleep (≤ 500 ms) so timeout detection is responsive. *Derives from: REQ_F_NOT_004, REQ_SDS_NOT_002, REQ_C_BHV_004.* *V: T*
- **REQ_SDD_NOT_003** — `ApprovalGate._verify(response, req)` SHALL call `verifier.verify(token, account_id=req.account_id)` and reject mismatches with `Err("registry:token_invalid")` — the exact code already in REQ_SDD_PER_003's closed set; no new error category is introduced. A `False` `approved` flag SHALL surface as `Err("notifications:approval_denied:<request_id>")`. On `Ok` the gate SHALL write a row to `TradeApprovalAuditRepository` (CR-008 follow-up migration) carrying `(account_id, request_id, decided_at, approved, operator_id, promoter_token_hash)`; the raw operator token SHALL NEVER be persisted. *Derives from: REQ_F_NOT_005, REQ_SDS_NOT_003, REQ_SDD_PER_005, REQ_SDD_ACC_007.* *V: T*
- **REQ_SDD_NOT_004** — `NotificationFanOut.dispatch(payload)` SHALL spawn one task per channel — channels SHALL be sorted by `__class__.__name__` so test-mode observation is deterministic. Each task SHALL retry up to `max_attempts=3` with exponential backoff `base_delay × 2^attempt` (mirrors REQ_SDD_ERR_005). A task SHALL log a structured line keyed `(channel, payload_kind, attempt, error_category)` on every failed attempt; a channel SHALL NEVER block trading or another channel. *Derives from: REQ_F_NOT_008, REQ_SDS_NOT_004, REQ_SDD_ERR_005.* *V: T*
- **REQ_SDD_NOT_005** — `SummaryPublisher.render(schedule, *, now, account_id)` SHALL be a pure function over the read-only `(PortfolioReader, Analytics, RegistryReader)` triple. The returned `Summary` SHALL canonicalise nested data: `Decimal` values rendered with `str(d.normalize())`, mappings sorted by key, datetimes in ISO-8601 with UTC offset, sequences in their natural canonical order. Re-rendering the same `(now, portfolio_state, registry_state, account_id)` SHALL produce a byte-identical `Summary` after canonical serialisation (REQ_NF_NOT_002). *Derives from: REQ_F_NOT_006, REQ_NF_NOT_002.* *V: T*
- **REQ_SDD_NOT_006** — `AnomalyAlert` emitters SHALL live with the upstream subsystem they observe: `safety/state_manager.py` emits the `DEGRADED` entry alert (`code="ks:degraded_entry"`), `execution/` adapters emit broker-rejection-rate spikes (`code="broker:rejection_rate_spike"`), `strategy_lab/risk_guard.py` emits walk-forward collapses (`code="mto:walk_forward_collapse"`). Anomaly alerts SHALL NEVER trigger a KS transition — they are observability hooks, not safety triggers. *Derives from: REQ_F_NOT_007, REQ_S_KS_005, REQ_S_KS_008.* *V: T*
- **REQ_SDD_NOT_007** — `EmailNotificationChannel` and `SlackNotificationChannel` SHALL load credentials from environment variables only (`.env` discipline, never hardcoded). Channel constructors SHALL accept the variable *name* not the resolved value; on instantiation the channel SHALL read the variable lazily. `SlackNotificationChannel` takes ONE env-var name (the incoming-webhook URL); `EmailNotificationChannel` takes the SMTP password env-var name + the resolved host / port / from-addr / recipients. Log records SHALL NEVER include credential payloads — neither raw nor partial; the webhook URL is held by reference and is not substituted into log fields. The `LocalLogChannel` SHALL be the always-available conformance baseline and SHALL pass the Protocol regardless of network state. *Derives from: REQ_F_NOT_002, REQ_NF_NOT_003, REQ_SDS_INT_004.* *V: T, I*
- **REQ_SDD_NOT_008** — The new `config/notifications.yaml` schema (REQ_SDS_CFG_001 amended to nine YAMLs) SHALL be loaded at startup via `NotificationsConfig.load_or_exit`. Absent file SHALL synthesise a single-channel `LocalLogChannel` configuration so deployments without remote-notification credentials remain functional. The schema SHALL be loaded once and frozen (REQ_SDS_INT_004); runtime mutation is forbidden. *Derives from: REQ_F_NOT_002, REQ_SDS_CFG_001, REQ_SDS_INT_004.* *V: T*

### 13.19 Web interface — `REQ_SDD_WEB` (CR-004)

Design-only. Code lands in Phase 6.

- **REQ_SDD_WEB_001** — `webui/api.py` SHALL host the HTTP server using a stdlib backend (`wsgiref.simple_server` for dev / single-operator MVP; `http.server` for a thin worker). The trading process SHALL spawn the HTTP server in a child process or thread; an HTTP-side crash SHALL NOT propagate to the trade-execution path. A kill-the-webui regression test SHALL kill the HTTP child while the trading process runs and verify decisions continue. *Derives from: REQ_F_WEB_001, REQ_NF_WEB_001, REQ_SDS_WEB_001.* *V: T*
- **REQ_SDD_WEB_002** — `webui/auth.py.WebAuth` SHALL expose `require_account(request, account_id)` and `require_household(request)` middlewares. Tokens SHALL arrive in the `Authorization: Bearer <token>` header; the verifier SHALL be `HmacOperatorTokenVerifier` extended with CR-006's `account_id` claim (REQ_SDD_ACC_007). Token verification failures SHALL surface as `Err("registry:token_invalid")` — the existing closed-set error category, no new code. Read endpoints accept either `require_account(target_id)` OR `require_household` per route; the sole mutating endpoint `POST /registry/{strategy_id}/promote` SHALL require `require_account` with matching claim. *Derives from: REQ_F_WEB_005, REQ_SDS_WEB_002, REQ_SDD_ACC_007, REQ_SDD_PER_003.* *V: T*
- **REQ_SDD_WEB_003** — `POST /registry/{strategy_id}/promote` SHALL delegate to `RegistryRepository.request_promotion` without inlining the promotion semantics; the HTTP layer SHALL only translate JSON ⇄ Python and surface categorised `Err` strings as HTTP error responses (`401` for `registry:token_invalid`, `409` for `registry:already_validated` / `registry:not_found`, `500` for persistence-layer errors). On `Ok`, the route SHALL emit an `AnomalyAlert(code="webui:registry_promotion", severity="INFO", ...)` via `NotificationFanOut` so operators receive a remote notification (REQ_F_WEB_006). *Derives from: REQ_F_WEB_004, REQ_F_WEB_006, REQ_SDS_WEB_002, REQ_F_PER_006.* *V: T*
- **REQ_SDD_WEB_004** — `IdempotencyStore.lookup(account_id, key)` SHALL return `Ok(prior_response)` if a matching record exists within `ttl_seconds` (default 24 hours); the route SHALL short-circuit and return that response byte-identically without re-executing the mutation. `IdempotencyStore.record(account_id, key, response)` SHALL persist the response through `IdempotencyRepository` (CR-008 Phase-6 slot) so the cache survives a restart. The TTL SHALL be configurable in `config/webui.yaml`. *Derives from: REQ_F_WEB_008, REQ_SDS_WEB_004.* *V: T*
- **REQ_SDD_WEB_005** — Async backtest submission SHALL go through `JobQueue.submit(spec)` which: (a) creates an entry in `BacktestJobRepository` (CR-008 Phase-6 slot) keyed on a freshly-minted `JobId`, (b) sets status `queued`, (c) spawns the worker. The worker SHALL run the engine offline (no broker call, no live data) and SHALL archive the result through `BacktestResultRepository.archive` keyed on `(strategy_id, git_sha, config_hash, seed)`. `GET /backtests/{job_id}` SHALL serve status by reading the same repository; `GET /backtests/{job_id}/result` SHALL serve the archived `BacktestResult` after the status is `succeeded`. *Derives from: REQ_F_WEB_003, REQ_F_WEB_009, REQ_SDS_WEB_003, REQ_F_PER_007.* *V: T*
- **REQ_SDD_WEB_006** — Every `webui/routes/*.py` file SHALL satisfy an import-graph audit: AST walk SHALL find zero imports of `trading_system.execution`, `LocalBrokerAdapter`, or any module under `trading_system.execution.*`. The audit SHALL be a regression test (mirrors REQ_F_PER_010's persistence-layer audit). *Derives from: REQ_F_WEB_007, REQ_SDS_WEB_001.* *V: T, I*
- **REQ_SDD_WEB_007** — Every response dataclass under `webui/schemas.py` SHALL expose a `render_canonical()` helper producing sorted-key JSON with: (a) `Decimal` values via `str(d.normalize())`; (b) `datetime` values in ISO-8601 with UTC offset; (c) `None` omitted (not emitted as `null`) so unspecified fields don't break replay byte-equality. The HTTP envelope's `request_id` and `server_timestamp` fields SHALL be appended OUTSIDE the canonical body so they don't violate REQ_NF_WEB_002's byte-identical replay contract. *Derives from: REQ_NF_WEB_002, REQ_F_WEB_010.* *V: T*
- **REQ_SDD_WEB_008** — `config/webui.yaml` SHALL be the 10th YAML (REQ_SDS_CFG_001 amended). It SHALL carry `host`, `port`, `tls_cert_path`, `tls_key_path`, `operator_token_ttl_seconds`, `idempotency_ttl_seconds`, `job_queue_max`, `cors_origins` (default: empty — same-origin only). `WebUIConfig.load_or_exit` SHALL load it once and freeze (REQ_SDS_INT_004); runtime mutation forbidden. Absent file SHALL fail-fast at startup — there is no "default" web-UI deployment because operators MUST opt in (TLS cert paths are deployment-specific). *Derives from: REQ_F_WEB_001, REQ_SDS_CFG_001, REQ_SDS_INT_004.* *V: T*

### 13.20 Quant hypothesis layer — `REQ_SDD_QNT` (CR-002)

Design-only. Code lands in Phase 6.

- **REQ_SDD_QNT_001** — `Hypothesis` SHALL be a `@dataclass(frozen=True, slots=True)` whose `__post_init__` rejects empty `claim` / `falsification_criterion` / `metric` / `operator_rationale` strings and rejects a `DatasetWindow` whose `end <= start`. `HypothesisState` and `Direction` SHALL be `StrEnum` (REQ_SDD_TYP_003). The Phase-5 `Decimal` discipline (REQ_SDD_TYP_001) extends to the `confidence_band` tuple on `HypothesisResult`. *Derives from: REQ_F_QNT_001, REQ_SDD_DAT_001, REQ_SDD_TYP_003.* *V: T*
- **REQ_SDD_QNT_002** — `HypothesisValidator.validate(h)` SHALL invoke the five gates strictly in the documented order (structural → bounds → falsifiable → metric_alignment → dataset_sanity). The first failing gate SHALL `return Err("hypothesis:<gate>:<detail>")`; subsequent gates SHALL NOT execute. The validator SHALL be deterministic — identical `Hypothesis` content + identical bounds table SHALL produce identical outcomes (REQ_NF_QNT_002). The metric_alignment gate SHALL consult a `metric_vocabulary` frozen at startup; admitting a new metric requires a Phase-6 code change. *Derives from: REQ_F_QNT_004, REQ_SDS_QNT_002, REQ_NF_QNT_002.* *V: T*
- **REQ_SDD_QNT_003** — `HypothesisLibrary.store(h)` SHALL reject `h.state != PENDING` with `Err("hypothesis:bad_initial_state:<state>")` and reject duplicate ids with `Err("hypothesis:duplicate_id:<id>")`. `HypothesisLibrary.transition` SHALL reject any transition back to `PENDING` (no resurrection — `Err("hypothesis:bad_transition:cannot_revert_to_pending")`). Reads SHALL return rows in `created_at ASC` order for deterministic iteration; the underlying SQL `ORDER BY created_at ASC` SHALL be specified at the repository layer. *Derives from: REQ_F_QNT_002, REQ_SDS_QNT_003, REQ_NF_QNT_002.* *V: T*
- **REQ_SDD_QNT_004** — `HypothesisRunner.run(hypothesis, dataset, seed)` SHALL: (a) validate; (b) on `Err`, transition `REJECTED` and return `HypothesisResult(outcome=REJECTED, rejection_reason=...)`; (c) on `Ok`, run the backtester offline (REQ_NF_QNT_001 — never touches `BrokerAdapter` / `MarketDataProvider.live_*`); (d) evaluate with overfitting gates; (e) transition `VALIDATED` only if every overfitting gate passes; (f) emit a CR-001 `AnomalyAlert(code="mto:hypothesis_rejected", severity="INFO")` on rejection. Steps (a)-(f) SHALL be deterministic given the `(hypothesis, dataset, seed)` triple. *Derives from: REQ_F_QNT_004, REQ_F_QNT_006, REQ_SDS_QNT_002, REQ_NF_QNT_001, REQ_F_NOT_007.* *V: T*
- **REQ_SDD_QNT_005** — `overfitting.parameter_to_data_ratio(metrics)` SHALL return `Decimal('Infinity')` when `n_train_periods <= 0` to make the over-ratio gate trigger on degenerate inputs (rather than dividing by zero). `overfitting.adjusted_sharpe(metrics)` SHALL compute `sharpe / sqrt(1 + 0.5 × ratio)` using `Decimal.sqrt()`; the helper SHALL be pure (no globals, no I/O). `overfitting.information_coefficient(train, oos)` SHALL compute Pearson correlation across the metric vector; both arguments SHALL come from the same evaluator pass to ensure shape alignment. *Derives from: REQ_F_QNT_006, REQ_SDD_TYP_001.* *V: T*
- **REQ_SDD_QNT_006** — The optimizer's safe-self-improvement gate SHALL invoke `overfitting.overfitting_gate(metrics, ratio_max, ic_floor)` AFTER the existing `new_risk ≤ baseline_risk` and `new_return / new_risk > baseline` checks (REQ_F_MTO_006). Gate ordering: existing-MTO checks → ratio_max → ic_floor → adjusted_sharpe substituted into the score. The `REQ_F_MTO_003` weights (0.4 / 0.3 / 0.2 / 0.1) remain unchanged; only the Sharpe input feeding the 0.3 weight switches from raw to adjusted. *Derives from: REQ_F_QNT_006, REQ_SDS_QNT_004, REQ_F_MTO_003, REQ_F_MTO_006.* *V: T*
- **REQ_SDD_QNT_007** — `ImprovementReport` SHALL carry `hypothesis_ids: tuple[HypothesisId, ...]`. `RegistryRepository.request_promotion(strategy_id, ...)` (REQ_F_PER_006) SHALL reject promotions whose backing `ImprovementReport.hypothesis_ids` is empty with `Err("registry:no_hypothesis_link:<strategy_id>")` — a new entry in the closed Err set defined by REQ_SDD_PER_003, added under the `registry:` prefix to keep the existing structure. The traceability tool SHALL emit a `--check` warning for registry rows whose `hypothesis_ids` is empty. *Derives from: REQ_F_QNT_005, REQ_F_PER_006, REQ_SDD_PER_003.* *V: T*
- **REQ_SDD_QNT_008** — `config/quant.yaml` SHALL be the 11th YAML (REQ_SDS_CFG_001 amended). It SHALL carry `bounds_table` (mapping field name to `[low, high]` Decimal tuple), `parameter_to_data_max` (default `0.10`), `ic_floor` (default `0.30`), `metric_vocabulary` (frozenset of metric names — at minimum: `net_after_tax_return`, `sharpe`, `adjusted_sharpe`, `max_drawdown`, `stability`). `QuantConfig.load_or_exit` SHALL load it once and freeze (REQ_SDS_INT_004). Absent file SHALL synthesise the defaults so backtests / tests work without operator configuration. *Derives from: REQ_F_QNT_004, REQ_F_QNT_006, REQ_SDS_CFG_001, REQ_SDS_INT_004.* *V: T*

#### CR-027 — Operator hypothesis-filing webapp surface

- **REQ_SDD_QNT_009** — `GET /strategies/hypotheses` SHALL live at `trading_system/webapp/routers/views/hypotheses.py` and SHALL render `templates/hypotheses.html`. The template SHALL extend `base.html` and SHALL be split into three sections: a `<form method="post" hx-post="/api/hypotheses">` block with one `<input>` / `<select>` per `Hypothesis` field, a `<table class="pending-rejected">` showing PENDING/REJECTED hypotheses with the categorised Err per row, and a `<table class="validated">` showing VALIDATED hypotheses sorted by `created_at DESC`. The form SHALL submit via `hx-post` returning the server-rendered hypothesis row on success or a `<div class="form-error">` on Err — no JavaScript beyond HTMX (REQ_NF_WEB2_001). *Derives from: REQ_F_QNT_007, REQ_NF_WEB2_001, REQ_SDD_WEB2_001.* *V: T*
- **REQ_SDD_QNT_010** — `POST /api/hypotheses` SHALL live at `trading_system/webapp/routers/api/hypotheses.py`. The handler SHALL: (a) require `Depends(require_account_token(account_id))` — household-claim REJECTED with 403 + `registry:household_claim_rejected` (the same Err code the CR-019 step 2 routes return); (b) parse the JSON body into a Pydantic shape mirroring `Hypothesis` (no `id` / `state` / `created_at` — server-assigned); (c) construct a `Hypothesis` with `id=f"hyp-{utc-iso-of-now}"`, `state=PENDING`, `created_at=now()`; (d) call `app.state.hypothesis_validator.validate(h)`; (e) on Ok, persist via `app.state.hypothesis_repository.write_hypothesis(h)` + return `201` with canonical-JSON `{"id": h.id, "state": "PENDING", "validated": false}`; (f) on Err, return `400` with `{"error": <hypothesis:*>, "detail": <text>}`. The handler SHALL emit a `LogCategory.SECURITY` audit entry on success carrying `event="hypothesis_filed"` + `account_id` + `outcome` + `hypothesis_id` + `token_hash` (the standard CR-024 audit shape). *Derives from: REQ_F_QNT_008, REQ_F_TOK_001..005, REQ_F_ACC_010, REQ_NF_TOK_001, REQ_SDD_LIV_005.* *V: T*
- **REQ_SDD_QNT_011** — `GET /api/hypotheses` SHALL accept `?page=N&per_page=N` query params (`per_page` default 25, cap 100; `page` default 1, 1-indexed). The handler SHALL call `HypothesisRepository.list_by_account(account_id, limit=per_page, offset=(page-1)*per_page)` (a new repository method added under the same CR-002 SDD §13.20 contract). The response SHALL be canonical-JSON `{"page": <int>, "per_page": <int>, "total": <int>, "items": [<hypothesis-as-canonical-json>, ...]}`. Two responses against the same repository state SHALL be byte-identical (REQ_NF_WEB_002). *Derives from: REQ_F_QNT_009, REQ_NF_WEB_002, REQ_SDD_QNT_003.* *V: T*
- **REQ_SDD_QNT_012** — `GET /api/strategies/{strategy_id}/hypotheses` SHALL look up the strategy's `ImprovementReport` via `app.state.improvement_report_repository.latest_for(strategy_id)`; the response shape SHALL be `{"strategy_id": "...", "hypothesis_ids": [<id>, ...]}`. When no `ImprovementReport` exists (hand-curated strategy), `hypothesis_ids` SHALL be `[]` — `200 OK` is the correct response shape (the absence of lineage is itself observable signal). *Derives from: REQ_F_QNT_010, REQ_F_QNT_005, REQ_SDD_QNT_007.* *V: T*

### 13.21 Regime detection — `REQ_SDD_RGM` (CR-013)

- **REQ_SDD_RGM_001** — `regime/detector.py` SHALL expose a public module-level constant `RULE_ORDER: tuple[str, ...] = ("HIGH_VOL", "BEAR", "BULL", "SIDEWAYS")`. The detector SHALL evaluate gates in this order; the first matching rule SHALL determine the returned regime. Tests SHALL be able to assert on `RULE_ORDER` directly without instrumenting `evaluate()`. *Derives from: REQ_F_RGM_003.* *V: T*
- **REQ_SDD_RGM_002** — `RegimeDetector.evaluate(bars)` SHALL return `Err("regime:insufficient_bars:<n><limit>")` when `len(bars) < ma_long`. The default fall-through (MA crossover sign without matching the four primary rules) SHALL return `BULL` when `ma_short >= ma_long`, else `BEAR`. The function SHALL be deterministic — identical `(bars, config)` SHALL produce identical outputs (REQ_NF_RGM_001). *Derives from: REQ_F_RGM_001, REQ_F_RGM_002, REQ_NF_RGM_001, REQ_SDD_ERR_002.* *V: T*
- **REQ_SDD_RGM_003** — `TransitionTracker` SHALL be the single mutable element of `regime/`. Its cursor SHALL be `(_current, _candidate, _candidate_count)`. `observe(regime, at)` SHALL: (a) seed `_current` on the first observation and return `Nothing()`; (b) reset the candidate window when `regime == _current`; (c) increment `_candidate_count` when `regime == _candidate`; (d) emit `TransitionEvent` when `_candidate_count >= confirmation_periods` and advance `_current`. A regime that flips back before reaching the confirmation threshold SHALL NOT emit a transition. *Derives from: REQ_F_RGM_004, REQ_SDS_RGM_002.* *V: T*
- **REQ_SDD_RGM_004** — Every `TransitionEvent` SHALL be paired with a `safety.SafetyLayer.raise_trigger(KillSwitchTrigger(category=STRATEGY, code="regime_transition", severity="DEGRADE", ...))` call in the main loop. The trigger's `snapshot_id` SHALL be written through the existing `SnapshotSink` (CR-008's `KillSwitchSnapshotRepository` if `safety.snapshot_backend: persistence`; the legacy `FileSnapshotSink` if `filesystem`). The regime layer SHALL NEVER call `KillSwitch.set_state` directly — only the SafetyLayer can do so per REQ_S_KS_002. *Derives from: REQ_F_RGM_005, REQ_S_KS_002, REQ_S_KS_007, REQ_SDD_PER_007.* *V: T*
- **REQ_SDD_RGM_005** — `TransitionRepository` SHALL persist every emitted `TransitionEvent` through CR-008's connection. Schema is `transitions(account_id, at, from_regime, to_regime, confirmation_periods, snapshot_id, PRIMARY KEY (account_id, at))`. On startup, `TransitionTracker.from_persistence(repo, account_id)` SHALL seed `_current` from the most recent persisted row; the tracker then resumes evaluation from the next tick's bar history. The schema lands via migration `0002_regime.sql`. *Derives from: REQ_NF_RGM_001, REQ_F_PER_002, REQ_SDD_PER_008.* *V: T*

### 13.22 Fundamentals provider — `REQ_SDD_FND` (CR-014)

- **REQ_SDD_FND_001** — `CSVFundamentalsProvider.__post_init__` SHALL load the CSV via stdlib `csv.DictReader`, validate that every required header column (`instrument_id, yield_, payout_ratio, free_cash_flow_amount, free_cash_flow_currency, debt_equity, dividend_history_years, as_of_date`) is present, and raise a categorised exception (`_CsvLoadError("data:csv_schema:<missing_column>")`) on mismatch. Numeric columns SHALL be parsed via `Decimal(value.strip())`; parse failures SHALL surface as `data:csv_malformed:<instrument_id>:<column>`. The constructor SHALL never silently accept partial data — a single bad row aborts the load. *Derives from: REQ_F_FND_001, REQ_F_FND_002, REQ_F_FND_005, REQ_SDD_ERR_002.* *V: T*
- **REQ_SDD_FND_002** — `_as_of_date` SHALL be parsed via `datetime.date.fromisoformat`. Rows whose `(today - as_of_date).days > config.max_age_days` SHALL be rejected with `Err("data:stale:<instrument_id>:<as_of_date>")` — emitted as a `_CsvLoadError` aggregated into the loader's exception so the operator sees every stale row in one error, not a sequence of restart-fix cycles. `today` for the staleness check SHALL be the system clock at load time; tests inject a deterministic clock via the constructor's optional `today` parameter. *Derives from: REQ_F_FND_003.* *V: T*
- **REQ_SDD_FND_003** — `CompositeFundamentalsProvider` SHALL hold its delegates as a `tuple[MarketDataProvider, ...]` (immutable order). For every Protocol method, the composite SHALL iterate the delegates in order, return the first `Ok` immediately, and accumulate `Err` reasons; if every delegate fails, return the LAST `Err` (REQ_F_FND_004). An empty composite SHALL surface `Err("data:not_supported:composite_empty")` rather than panicking — operators occasionally build the composite from a config-loaded list that could legitimately be empty. *Derives from: REQ_F_FND_004, REQ_SDD_API_002, REQ_SDD_ERR_002.* *V: T*

### 13.23 Trade rationale audit trail — `REQ_SDD_RAT` (CR-015)

- **REQ_SDD_RAT_001** — `TradeRationale` SHALL be a `@dataclass(frozen=True, slots=True)` whose `__post_init__` rejects empty `trade_id` and `strategy_id` with `ValueError`. Other string fields (`signal_reason`, `tax_gate_decision`, `improvement_report_id`, `strategy_version`) SHALL be allowed-empty so strategies / persistence paths that haven't opted in still produce a valid row. The dataclass SHALL be hashable (frozen + immutable members) so `TradeRationale` instances can join sets / dict keys for audit-tooling needs. The `risk_approval` field's `Mapping` type SHALL accept any read-only mapping at construction; downstream code SHALL NOT mutate it. *Derives from: REQ_F_RAT_002, REQ_F_RAT_003, REQ_SDD_DAT_001.* *V: T*
- **REQ_SDD_RAT_002** — The risk engine's `risk_approval` mapping SHALL use a closed gate-name vocabulary: `{tax_gate, kill_switch, risk_per_trade, stop_loss, class_cap, correlation, regime, cross_account_concentration}`. Each value SHALL be a free-form string but SHALL conventionally follow the format `"<metric>=<value>; threshold=<value>; verdict=<pass|reject>"`. Adding a new gate name SHALL require an SDD amendment; the closed taxonomy lets audit consumers (dashboard, CR-004 web UI) rely on a stable column set. *Derives from: REQ_F_RAT_002, REQ_F_RSK_001, REQ_F_RSK_002, REQ_SDD_ALG_016.* *V: T*
- **REQ_SDD_RAT_003** — `BacktestResult.rationales` SHALL default to an empty tuple `()` so existing constructors continue to work without modification. When `rationales` is non-empty, `BacktestResult.__post_init__` SHALL enforce `len(rationales) == len(trades)` and raise `ValueError` on mismatch. `Analytics.rationale_for(result, trade_id) -> Option[TradeRationale]` SHALL iterate `result.rationales` in order; the lookup SHALL be linear (`O(n)`) — operator-tooling-grade performance is sufficient for v1, and the live-mode `TradeRationaleRepository` will index by `trade_id`. *Derives from: REQ_F_RAT_004, REQ_F_RAT_005.* *V: T*

### 13.24 Currency hedging — `REQ_SDD_FXH` (CR-011)

- **REQ_SDD_FXH_001** — `FXForward` SHALL be a `@dataclass(frozen=True, slots=True)` whose `__post_init__` enforces: `currency != base_currency` (a same-currency forward is non-sensical); `entry_fx_rate > 0`; when `state is CLOSED`, both `exit_fx_rate > 0` and `closed_at is not None` SHALL hold. `FXForwardState` SHALL be a `StrEnum` with values `{open, closed}` (REQ_SDD_TYP_003). `HedgeProposal` SHALL be frozen with `target_hedge_ratio` in `(0, 1]` and `exposure_amount.currency == base_currency`. *Derives from: REQ_F_FXH_005, REQ_SDD_DAT_001, REQ_SDD_TYP_003.* *V: T*
- **REQ_SDD_FXH_002** — `FXHedger.propose_hedges(exposures, *, household_equity, base_currency, now)` SHALL iterate `exposures.keys()` sorted by `Currency.value` (alphabetical) so the returned proposal tuple is deterministic across runs (REQ_NF_FXH_001). Currencies whose share is `<= threshold_pct` SHALL be skipped — the comparison SHALL be strict `>`. Currencies whose share is exactly equal to the threshold SHALL NOT produce a proposal (matches "above the threshold" wording in REQ_F_FXH_003). *Derives from: REQ_F_FXH_003, REQ_NF_FXH_001.* *V: T*
- **REQ_SDD_FXH_003** — `compute_fx_exposure` SHALL be a pure function with no hidden state. It SHALL aggregate exposure by currency across the positions input: `out[currency] += position.value_in_base / household_equity`. Zero-share currencies (after aggregation) SHALL be omitted from the result so consumers iterate over a tight non-empty mapping. The function SHALL NOT perform FX conversion — callers SHALL mark positions to base_currency *before* invocation; this keeps the function unit-testable without FX-rate plumbing. *Derives from: REQ_F_FXH_002.* *V: T*
- **REQ_SDD_FXH_004** — `FXHedgeLedger.open(proposal, *, entry_fx_rate, opened_at)` SHALL append a new `FXForward(state=OPEN, ...)` with a monotonically-incrementing id (`fwd-1`, `fwd-2`, ...). `FXHedgeLedger.close(forward_id, *, exit_fx_rate, closed_at)` SHALL replace the row in place (the ledger holds a mutable list of frozen rows; closing means swapping the matching row for a `state=CLOSED` copy). Closing an already-closed forward SHALL return `Err("fxh:already_closed:<id>")`; closing a non-existent id SHALL return `Err("fxh:not_found:<id>")`. The ledger SHALL be the single mutable element of the package. *Derives from: REQ_F_FXH_005, REQ_SDS_MOD_010.* *V: T*
- **REQ_SDD_FXH_005** — `mark(forward, current_fx_rate)` SHALL be a pure function returning `forward.notional × (current_fx_rate / forward.entry_fx_rate - 1)` as a `Money` in `forward.base_currency`. The formula SHALL be deterministic for identical inputs (REQ_NF_FXH_001). `realized_pnl_gross()` SHALL sum the mark of every `CLOSED` row using its `exit_fx_rate`. `realized_pnl_after_tax(*, tax_rate=0.30)` SHALL apply the tax only when `gross.amount > 0` — losses SHALL pass through pre-tax per REQ_F_FXH_006. *Derives from: REQ_F_FXH_005, REQ_F_FXH_006, REQ_NF_FXH_001.* *V: T*

### 13.25 Portfolio management — `REQ_SDD_PMG` (CR-005)

- **REQ_SDD_PMG_001** — `Rebalancer.propose(portfolio, *, phase_targets)` SHALL iterate `phase_targets.keys()` sorted by `AllocationBucket.value` (alphabetical) so the returned proposal tuple is deterministic across runs (REQ_NF_REP_001). A bucket whose `|drift|` is `<= drift_band` SHALL be skipped — the comparison is **non-strict** on the equal case (a bucket exactly at the band edge is treated as in-band, not over). `drift = current - target`; `direction = "decrease"` when drift positive, `"increase"` otherwise. The cadence stamped on each proposal SHALL come from the rebalancer's configured cadence (default `"monthly"`). *Derives from: REQ_F_PMG_002, REQ_F_PMG_006, REQ_NF_REP_001.* *V: T*
- **REQ_SDD_PMG_002** — `TaxHarvesterFacade.propose` SHALL silently drop suggestions whose `instrument_id` is not in `portfolio.held_instrument_ids()` — a stale-suggestion case the operator's audit log captures separately. Surviving suggestions SHALL produce SELL `TradeProposal` rows carrying the harvest's projected loss as `expected_loss` and the original entry timestamp as the basis reference. The facade SHALL NOT touch `tax/harvest.py` internals — it consumes the `HarvestSuggestion` shape as-is. *Derives from: REQ_F_PMG_004, REQ_F_TAX_006.* *V: T*
- **REQ_SDD_PMG_003** — `SectorRotatorFacade.propose` SHALL return `()` when `rotation_proposals` is empty so callers handle phase-1..4 deployments uniformly without a special-case check. For every sector whose `target_weight` differs from `portfolio.sector_weight(sector)`, the facade SHALL iterate the lookup's `instruments_in_sector(sector)` and emit one `TradeProposal` per instrument — Side.BUY when target > current, Side.SELL when target < current. The exact sizing math is the Phase-6 sizer's job; v1 emits proposals carrying the intent. *Derives from: REQ_F_PMG_003, REQ_F_SCT_007.* *V: T*
- **REQ_SDD_PMG_004** — `AttributionDecomposition.__post_init__` SHALL verify each scope sums to household NAV within `1e-9` (REQ_SDD_ALG_020 family). `by_strategy` keys SHALL be `StrategyId`; `by_class` keys SHALL be `InstrumentClass`; `by_sector` keys SHALL be sector strings with `"other"` for non-equity buckets; `by_region` keys SHALL be ISO country codes. A scope whose values don't sum to NAV SHALL raise `ValueError` so the dashboard never renders a stale / inconsistent attribution. *Derives from: REQ_F_PMG_005, REQ_SDD_ALG_020.* *V: T*

### 13.27 Hedge overlay manager — `REQ_SDD_HOV` (CR-012)

(REQ_SDD_HOV_001..004 are defined in §11.17 alongside the
pseudo-code; cross-referenced here for the §13 index.)

### 13.28 Report artifacts + operator CLI — `REQ_SDD_RPT` + `REQ_SDD_CLI` (CR-016)

(REQ_SDD_RPT_001..003 + REQ_SDD_CLI_001..002 are defined in §11.18
alongside the pseudo-code; cross-referenced here for the §13 index.)

- **REQ_SDD_RPT_004** — Equity-chart rendering SHALL go through
  Plotly + Kaleido (CR-020). `render_equity_html(curve)` SHALL
  return a self-contained interactive Plotly page built via
  `plotly.graph_objects.Figure.to_html(full_html=True,
  include_plotlyjs="inline")` — the Plotly JS bundle SHALL be
  inlined; the HTML SHALL NOT reference any CDN; the file
  SHALL open in any browser without network access (preserves
  REQ_SDS_FAS_003 + REQ_NF_WEB2_001 no-Node invariants).
  `render_equity_png(curve)` SHALL produce a deterministic
  1000 × 400 px @ 100 DPI PNG via `fig.to_image(format="png",
  width=1000, height=400, scale=1)` (Kaleido backend). A new
  `render_equity_comparison_html(curves)` helper SHALL overlay
  two equity curves on a single Plotly figure with the legend
  toggle; consumed by the CR-019 backtest "compare two runs"
  panel. `analytics/report.py`'s import set SHALL be
  `models / backtesting.result / analytics / notifications.canonical
  / result / plotly / kaleido / stdlib` (matplotlib removed).
  AST-audited via the same structural test that anchors
  `REQ_SDD_RPT_001..003`. *Derives from: REQ_F_RPT_001,
  REQ_NF_RPT_001, REQ_SDS_FAS_003.* *V: T, I*

### 13.26 Monte Carlo simulation — `REQ_SDD_MCS` (CR-007)

- **REQ_SDD_MCS_001** — `backtesting/monte_carlo/` SHALL import from `backtesting.engine`, `backtesting.result`, `regime`, `data`, and `result` only. It SHALL NOT import `risk`, `execution`, `safety`, `strategy_lab`, `portfolio_manager`, `accounts`, `notifications`, or `webui`. A structural AST audit at `tests/backtesting/monte_carlo/test_structural.py` SHALL fail if the import set grows. *Derives from: REQ_SDS_MCS_001, REQ_SDS_ARC_001.* *V: T, I*
- **REQ_SDD_MCS_002** — `MonteCarloRunner` SHALL compose the public `Backtest` surface via an injected `backtest_factory: Callable[[Strategy, tuple[Bar, ...]], Backtest]`. It SHALL NOT redeclare, fork, or subclass `backtesting.engine.Backtest`. A grep audit SHALL fail if any module under `backtesting/monte_carlo/` defines a class named `Backtest`, `EventClock`, `MarketReplay`, `InjectionScheduler`, `DividendSimulator`, or `KnockoutSimulator`. *Derives from: REQ_F_MCS_001, REQ_SDS_MCS_001.* *V: I, T*
- **REQ_SDD_MCS_003** — Per-path RNG seeding SHALL implement exactly: `seed_for_path(seed: RNGSeed, path_index: int) -> int = int.from_bytes(hashlib.sha256(int(seed).to_bytes(8, "big") + path_index.to_bytes(8, "big")).digest()[:8], "big")`. The runner SHALL pass the derived seed to every generator's `generate(historical_bars, *, seed=derived_seed, n_steps=...)` call. Generator implementations SHALL construct a path-local `random.Random(seed)` and read no other RNG source. A determinism test SHALL run the runner twice and assert the two `MonteCarloResult` rows are equal (`==` returns `True`). *Derives from: REQ_NF_MCS_001, REQ_SDS_MCS_002, REQ_NF_DET_001.* *V: T*
- **REQ_SDD_MCS_004** — `MonteCarloResult.__post_init__` SHALL panic with `RuntimeError("mc:percentile_invariant:<field>:<reason>")` when (a) the percentile mapping's key-set differs from `{Decimal("0.05"), Decimal("0.25"), Decimal("0.50"), Decimal("0.75"), Decimal("0.95")}`, or (b) the value sequence (read in quintile-key order) is not monotonically non-decreasing. The three percentile-mapping fields (`equity_percentiles`, `drawdown_percentiles`, `sharpe_percentiles`) SHALL each be validated independently — `drawdown` depths are stored as positive decimals so the monotonicity check is the same as the equity / Sharpe check. The structural test SHALL exercise every invariant-violation path. *Derives from: REQ_F_MCS_004, REQ_SDS_MCS_003.* *V: T*
- **REQ_SDD_MCS_005** — `MCConfig.__post_init__` SHALL enforce the closed validator set: `n_paths` in `[100, 100_000]` else `ValueError("mc:n_paths_out_of_bounds")`; `generator == "block_bootstrap"` requires `block_length is not None`; `generator == "gbm"` requires `gbm_params is not None`; `generator == "regime_stitched"` requires `regime_window is not None`. Mismatches SHALL panic with `ValueError("mc:config_mismatch:<field>")` where `<field>` names the missing or extraneous field. `GBMParams.__post_init__` SHALL require `sigma >= 0`. *Derives from: REQ_F_MCS_003, REQ_SDS_MCS_004.* *V: T*
- **REQ_SDD_MCS_006** — `MonteCarloResultRepository` (CR-008 slot — Phase-6 follow-up) SHALL key archives on `(strategy_sha, config_hash, seed, n_paths)`. The JSON mapper SHALL serialise percentile maps as `{"0.05": "<decimal-as-text>", ..., "0.95": "<decimal-as-text>"}` and `kill_switch_trip_rate` as `Decimal`-as-TEXT, preserving bit-identical equality on round-trip per REQ_NF_PER_001. `config_hash` SHALL be `sha256(canonical_json(MCConfig).encode("utf-8")).hexdigest()`, where the canonical JSON serialiser is the same one used for `BacktestResultRepository`'s replay tuple (REQ_F_PER_007 / REQ_NF_PER_001). *Derives from: REQ_F_MCS_006, REQ_F_PER_005, REQ_NF_PER_001.* *V: T*

### 13.29 FastAPI webapp + container — `REQ_SDD_FAS` (CR-017)

- **REQ_SDD_FAS_001** — `trading_system/webapp/` SHALL import only from `fastapi`, `uvicorn`, `pydantic`, `jinja2`, `sse-starlette`, `starlette`, `multipart`, the stdlib, plus the following project modules: `models`, `analytics`, `accounts`, `notifications.canonical`, `persistence.repositories.*`, `result`. It SHALL NOT import `execution.*`, `safety.*`, `risk.*`, `strategy_lab.*`, `data.*` (the FastAPI app reads exclusively through repositories — data adapters are constructed once in `main.run` and the runtime-only). A structural AST audit at `tests/webapp/test_structural.py` SHALL fail if the import set grows. *Derives from: REQ_SDS_FAS_001, REQ_NF_FAS_001, REQ_F_WEB_007.* *V: T, I*
- **REQ_SDD_FAS_002** — All Pydantic response models SHALL inherit `CanonicalModel` defined in `schemas.py`. Every model SHALL set `model_config = ConfigDict(json_encoders={Decimal: str, datetime: lambda v: v.isoformat()})`. Response serialisation SHALL be `response.model_dump_json(sort_keys=True).encode("utf-8")` — the route returns a `starlette.responses.Response(content=<bytes>, media_type="application/json")` rather than letting FastAPI auto-serialise so byte-identical replay (REQ_NF_FAS_001) holds. A serialisation determinism test SHALL build a sample response twice and assert byte-identical `.to_canonical_bytes()` output. *Derives from: REQ_NF_FAS_001, REQ_SDS_FAS_002, REQ_NF_WEB_002.* *V: T*
- **REQ_SDD_FAS_003** — The HTMX frontend SHALL ship `htmx.min.js` + `htmx-sse.min.js` bundled under `trading_system/webapp/static/` at pinned versions; the templates SHALL load them via `url_for("static", path=...)` so the path stays self-contained. Jinja2 templates SHALL use `extends "base.html"` for the navigation chrome; per-page content lives in `{% block content %}`. Every page's interactive endpoint pair SHALL be one HTMX `hx-get` / `hx-post` attribute matched to an `/api/...` JSON endpoint. The SSE live-state channel SHALL use `hx-ext="sse"` + `sse-connect="/events/live-state"`; events SHALL be canonical-JSON payloads matching the equivalent `/api/live-state` response. A structural test SHALL grep the repository for `node_modules`, `package.json`, `vite.config`, `webpack.config`, `tsconfig.json` and SHALL fail if any are present. *Derives from: REQ_F_FAS_002, REQ_F_FAS_003, REQ_SDS_FAS_003.* *V: T, I*
- **REQ_SDD_FAS_004** — Authentication SHALL be implemented as two FastAPI dependencies in `auth_deps.py`: `require_account_token(authorization: Header | None, cookie: Cookie | None) -> AccountId` (returns the verified account_id; raises `HTTPException(401)` on failure) + `require_household_token` (mirror with `HOUSEHOLD_CLAIM`). Cookie-session creation SHALL be a single `POST /api/session` endpoint that accepts an HMAC token in the body, verifies via `AccountScopedTokenVerifier`, and sets `Set-Cookie: trading-session=<jwt-like-cookie>; HttpOnly; Secure; SameSite=Strict; Max-Age=<config.session_ttl_seconds>`. The cookie payload SHALL be `account_id` + `expires_at` signed with `config.session_secret_key` via HMAC-SHA256 — same primitive as the existing operator-token surface; raw operator tokens SHALL NEVER be persisted server-side (REQ_F_PER_006 mirror). *Derives from: REQ_F_FAS_005, REQ_F_PER_006, REQ_F_NOT_005.* *V: T*
- **REQ_SDD_FAS_005** — `InProcessJobQueue` SHALL run jobs in a `concurrent.futures.ProcessPoolExecutor(max_workers=config.job_workers)` opened in `lifespan` and closed on shutdown. Job submission SHALL persist a job header via `BacktestResultRepository.queue_pending(job_spec)` BEFORE the executor accepts the future so a worker crash leaves a queued row the next startup can resume. `status()` SHALL read from the repository (no in-process cache that drifts after restart); `stream()` SHALL combine repository polling at 250ms intervals with an in-process `asyncio.Event` so newly-submitted jobs notify their watchers immediately. *Derives from: REQ_F_FAS_006, REQ_F_PER_007, REQ_NF_WEB_001.* *V: T*
- **REQ_SDD_FAS_006** — The OpenAPI schema SHALL include every endpoint's request + response Pydantic model. A schema-stability test SHALL load the live schema (`app.openapi()`) and compare against a checked-in `tests/webapp/openapi.expected.json` snapshot — any drift SHALL fail the test, forcing operators through a Test-Plan re-approval row per `REQ_NF_LIF_002`. The schema snapshot SHALL be regenerated only by an explicit `python tools/regenerate_openapi_snapshot.py` invocation. *Derives from: REQ_F_FAS_004, REQ_NF_LIF_002.* *V: T*
- **REQ_SDD_FAS_007** — The `Dockerfile` SHALL use the `ARG BASE_DIGEST` pattern + `FROM python:3.12-slim-bookworm@${BASE_DIGEST}` for both stages, ensuring the same digest pins both stages. The runtime stage SHALL `useradd --no-create-home --shell /usr/sbin/nologin --uid 10001 trading` and `USER trading` before any code execution; `EXPOSE 8000` + `HEALTHCHECK` on `/health` are mandatory. `pip install` at build time SHALL pass `--require-hashes` so a tampered `requirements.lock` fails the build. An `apt-get clean` + `rm -rf /var/lib/apt/lists/*` SHALL follow every `apt-get install` to keep the runtime layer slim. CI SHALL build the image on every push + assert the resulting digest equals the previous run's digest when neither Dockerfile / lockfile / source touched the image surface (REQ_NF_FAS_002). *Derives from: REQ_F_FAS_007, REQ_NF_FAS_002, REQ_SDS_FAS_004.* *V: T, A*

### 13.30 Operator-grade webapp + paper-trading runtime — `REQ_SDD_WEB2` (CR-019)

- **REQ_SDD_WEB2_001** — Every view route under `webapp/routers/views/` SHALL accept a `fragment: bool = False` query parameter; `fragment=True` returns the partial template without the surrounding chrome, `fragment=False` returns the full `base.html`-extended page. The dashboard's mode-switch + tab navigation SHALL use `hx-get` + `?fragment=1` for in-page swaps; every `<a href>` SHALL be a real navigation target so the dashboard works without HTMX (graceful degradation). *Derives from: REQ_F_WEB2_002, REQ_NF_WEB2_001.* *V: T*
- **REQ_SDD_WEB2_002** — The onboarding wizard SHALL be a 3-step linear flow with server-rendered state persisted in an `httponly` `wizard-state` cookie signed by the existing `AccountScopedTokenVerifier`. Cancel SHALL clear the cookie + redirect to `/`. The outermost wizard container SHALL carry `role="dialog"` + `aria-modal="true"` + a focus trap (see REQ_SDD_WEB2_007). *Derives from: REQ_F_WEB2_001, REQ_NF_WEB2_003.* *V: T*
- **REQ_SDD_WEB2_003** — The paper-trading runtime SHALL ship three top-level classes — `PaperTradingSession` (frozen dataclass with `account_id` / `universe` / `strategy_id` / `started_at` / `mode_tag="paper"`), `PaperTradingRuntime` (composes `LocalBrokerAdapter` + `YFinanceMarketDataProvider` + `Backtest` engine + CR-008 `PortfolioRepository`; `tick_once()` is the unit of work + `stop()` + `is_alive()`), `RuntimeRegistry` (keyed on `account_id`; `start` rejects duplicate live ticks via `paper:already_live:<id>` Err per REQ_F_PAP_005). *Derives from: REQ_F_PAP_001, REQ_F_PAP_003, REQ_F_PAP_005.* *V: T*
- **REQ_SDD_WEB2_004** — yfinance fetch failure (`data:upstream_blocked` / `network:timeout`) SHALL trigger the documented graceful-degradation path: read the most-recent bar from the CR-009 cache, set `degraded_since: datetime` on the runtime, emit `KillSwitchEvent(severity="DEGRADE")` through the safety state manager, render a banner on the dashboard. The runtime SHALL NOT silently halt. If the cache is empty (no historical fetch ever succeeded), `start()` SHALL return `Err("paper:no_cached_data")`. *Derives from: REQ_F_PAP_002, REQ_S_KS_005.* *V: T*
- **REQ_SDD_WEB2_005** — `RuntimeRegistry.resume_from_persistence()` SHALL be called from `default_app()`'s `lifespan` on every boot; it SHALL read every `account_id` matching the `paper-*` prefix from the CR-008 portfolio repository, sort by `started_at` descending, and resume only the most-recent session per account (preserves REQ_F_PAP_005's one-live-ticking-session-per-account discipline). *Derives from: REQ_F_PAP_003, REQ_F_PAP_005.* *V: T*
- **REQ_SDD_WEB2_006** — A test under `tests/webapp/test_accessibility.py` SHALL compute the WCAG 2.1 relative-luminance contrast ratio against every documented foreground/background pair in `static/app.css`. The list of audited pairs SHALL be a closed dict in the test file (`AUDITED_PAIRS`); adding a color combination to the design system without extending the audit dict SHALL trigger a separate "untested token" failure. Body text pairs SHALL clear 4.5:1; large + non-text + status-badge pairs SHALL clear 3:1. *Derives from: REQ_NF_WEB2_002.* *V: T*
- **REQ_SDD_WEB2_007** — Modal dialogs (onboarding wizard, recovery wizard, compare-runs overlay) SHALL implement focus trapping via a small inline JS helper (~30 LOC, no library). The helper SHALL: (a) tab forward at the last focusable element wraps to the first; (b) shift-tab at the first wraps to the last; (c) release focus to the trigger element when the modal is closed. Helper SHALL be mounted on `htmx:afterSwap` for every fragment whose root carries `role="dialog"`. *Derives from: REQ_NF_WEB2_003.* *V: T*
- **REQ_SDD_WEB2_008** — `static/app.css` SHALL declare a `@media (prefers-reduced-motion: reduce)` block reducing animations to 0.01ms + hiding polling spinners. The dashboard's `hx-trigger="every 2s"` polling SHALL be swapped for `hx-trigger="sse:live-state"` when the operator's preference signals reduced motion (read from the `Sec-CH-Prefers-Reduced-Motion` client hint at server-side render time; defaults to non-reduced-motion when absent). *Derives from: REQ_NF_WEB2_004.* *V: T*
- **REQ_SDD_WEB2_009** — Every status badge in the dashboard chrome SHALL carry an `aria-label` matching its semantic content, not its glyph (e.g., `<span class="badge status-kill" aria-label="Kill switch state: KILL">⛔</span>`). A test SHALL walk the rendered HTML for `class="badge"` and assert every match has a non-empty `aria-label`. *Derives from: REQ_NF_WEB2_005.* *V: T*
- **REQ_SDD_WEB2_010** — The webapp SHALL register an `InboxChannel` (satisfying the CR-001 `NotificationChannel` Protocol) on the application's `NotificationFanOut` at boot. The channel SHALL write to a `collections.deque(maxlen=100)` on `app.state.notification_inbox`. The notifications-panel route SHALL read the deque (no mutation). The buffer is NOT persisted across restarts (preserves REQ_NF_WEB2_001 no-new-schema constraint). *Derives from: REQ_F_WEB2_009, REQ_F_NOT_007.* *V: T*

### 13.31 Live-trading runtime — `REQ_SDD_LIV` (CR-019 step 2, broker-agnostic)

These rules constrain the `webapp/runtimes/live_trading.py` implementation slice + the persistence migration + the FastAPI surface. Every rule is broker-agnostic; the concrete adapter sits behind the existing `BrokerAdapter` Protocol.

- **REQ_SDD_LIV_001** — `LiveTradingRuntime` SHALL satisfy the same external contract as `PaperTradingRuntime` (REQ_SDD_WEB2_003): one `tick_once()` method returning `Result[Option[EquityPoint], str]`; one `stop()` method idempotent across multiple calls; `is_alive() -> bool` and `is_degraded() -> bool` accessors. The only differences vs the paper runtime SHALL be: (a) the wrapped broker is the operator-configured concrete adapter not `LocalBrokerAdapter`; (b) every order persists to `live_orders` BEFORE submit (REQ_F_LIV_007); (c) the runtime consults `SafetyLayer.must_halt(account_id)` BEFORE submitting (REQ_F_LIV_006). The Protocol surface is identical so dashboard panels swap runtimes without re-rendering. *Derives from: REQ_F_LIV_001, REQ_F_LIV_006, REQ_F_LIV_007, REQ_SDD_WEB2_003.* *V: T*
- **REQ_SDD_LIV_002** — `LiveTradingRuntime` SHALL NOT import any concrete broker class. The constructor accepts a `BrokerAdapter` Protocol instance — the live-runtime factory (`build_live_runtime`) is the only place that calls the broker factory, and even there the return type is the Protocol. Any subclass-aware branching (e.g., `isinstance(broker, XTBAdapter)`) SHALL fail design review. The structural audit at `tests/webapp/test_structural.py` SHALL extend to flag any concrete-adapter import inside `webapp/runtimes/live_trading.py`. *Derives from: REQ_F_LIV_001, REQ_F_BRK_003, REQ_SDS_INT_001.* *V: T, I*
- **REQ_SDD_LIV_003** — Order submission SHALL follow the strict ordering: (1) check `SafetyLayer.must_halt(account_id)` — abort with `Err("live:account_halted")` if True; (2) call `LiveOrderRepository.record_submit_intent(order, account_id, broker_selector, corr_id, status="pending")` — abort with `Err("live:persist_intent:<reason>")` if the repository errs; (3) call `broker.submit(order)`; (4a) on `Ok(broker_order_id)` call `record_submitted(order_id, broker_order_id)`; (4b) on `Err(reason)` call `record_rejected(order_id, reason)`. A crash between steps 2 and 4 leaves the row in `status="pending"` — the operator's reconciliation surface (`POST /api/accounts/{aid}/live-orders/reconcile`) is the recovery path. *Derives from: REQ_F_LIV_007, REQ_NF_LIV_001.* *V: T*
- **REQ_SDD_LIV_004** — `trading-bot live-preflight` SHALL run its six gates in the exact order documented in SDS §3.41 + SHALL short-circuit on the first failure. The output JSON artefact SHALL be written via the same canonical serialiser the persistence layer uses (`notifications.canonical.canonical_json_line`) so two preflight runs against the same broker state SHALL produce byte-identical JSON files (modulo `checked_at`). The dashboard's `live` chip status SHALL be a function of: (a) `var/live-preflight.json` exists AND `outcome == "ok"` AND `checked_at` is within the configured staleness window (default 30 s); (b) `config/system.yaml.broker.adapter != "local"`. If either fails, the chip SHALL render disabled with the documented per-failure tooltip. *Derives from: REQ_F_LIV_002, REQ_F_LIV_005, REQ_NF_LIV_001.* *V: T*
- **REQ_SDD_LIV_005** — The four FastAPI live-mode write routes (`enable` / `disable` / `emergency-stop` / `broker-reconnect`) SHALL be gated by the existing `require_account_token(account_id)` FastAPI dependency (REQ_F_TOK_001..005 / REQ_F_ACC_010). The `HOUSEHOLD_CLAIM` sentinel SHALL be REJECTED by all four routes — verified by a parameterised structural test against the four route paths. Every authorised action SHALL emit a `LogCategory.SECURITY` log entry via `structured_log(...)` carrying the documented payload shape; the entry SHALL NOT include the raw operator token (only `token_hash = sha256(token)` per REQ_SDD_PER_005). *Derives from: REQ_F_LIV_008, REQ_F_TOK_001..005, REQ_NF_TOK_001.* *V: T*
- **REQ_SDD_LIV_006** — `LiveOrderRepository` SHALL be a CR-008-shape repository (REQ_F_PER_002 / REQ_F_PER_003 / REQ_F_PER_009) — explicit transactions via `BEGIN IMMEDIATE`; categorised `Err` strings from the closed set `{persistence:integrity:live_orders:..., persistence:locked:live_orders:..., persistence:corrupt:live_orders:...}`. The pre-submit + post-submit transactions SHALL be DISTINCT (not the same transaction held across the broker call) so a long-running broker submit doesn't lock the writer. The schema migration `0008_live_orders.sql` SHALL be forward-only (no `*_down.sql`) per REQ_F_PER_004. *Derives from: REQ_F_LIV_007, REQ_F_PER_002, REQ_F_PER_003, REQ_F_PER_004, REQ_F_PER_009.* *V: T*
- **REQ_SDD_LIV_007** — The replay-determinism conformance test (`TC_LIV_REPLAY`) SHALL drive `LiveTradingRuntime` against a `_RecordingBrokerAdapter` mock that returns a pinned sequence of responses; two test runs against the same `(mock responses, market-data fixture, operator inputs, fixed clock)` SHALL produce byte-identical rows in the `live_orders` table (modulo the corr_id column, which the test assertion explicitly ignores). The test SHALL fail if any row except `corr_id` differs. *Derives from: REQ_NF_LIV_001.* *V: T*

### 13.32 Paper broker — `REQ_SDD_PAP` (CR-025)

- **REQ_SDD_PAP_001** — `PaperBrokerAdapter` SHALL be a `@dataclass(slots=True)` under `trading_system/execution/paper.py`. The constructor SHALL accept: `starting_cash: Money`, `market_data: MarketDataProvider` (REQ_F_DAT_001 Protocol surface), `fee_model: FeeModel` (existing CR-008 Protocol), `slippage_model: SlippageModel` (existing CR-008 Protocol), `seed: int = 0`. The adapter SHALL NOT carry any credential field — paper trading is in-process simulation against live prices; there is nothing to authenticate. *Derives from: REQ_F_PAP_011, REQ_F_BRK_001, REQ_SDD_LIV_002.* *V: T*
- **REQ_SDD_PAP_002** — `PaperBrokerAdapter.submit(order)` SHALL: (1) call `market_data.latest(order.instrument)` to fetch the last bar; (2) on `Ok(bar)` compute the fill price as `bar.close * (1 + slippage)` (BUY) or `bar.close * (1 - slippage)` (SELL); (3) apply the configured fee model; (4) update the in-process position + cash tracker; (5) return `Ok(OrderId(<paper-uuid>))` where the id is `f"paper-{uuid4().hex}"`. On `Err(reason)` from `market_data.latest`, the adapter SHALL surface `Err(f"broker:no_market_data:{order.instrument.id}")` — the standard `BrokerAdapter` Err category for the same condition (REQ_SDD_DAT_012 / REQ_F_BRK_001). *Derives from: REQ_F_PAP_011, REQ_F_PAP_012, REQ_F_BRK_001.* *V: T*
- **REQ_SDD_PAP_003** — `PaperBrokerAdapter.account_state()` SHALL return an `Account` row computed from the in-process tracker: `cash = starting_cash + realized_cash_delta`, `realized_pnl = sum(closed positions' P&L)`, `unrealized_pnl = sum(open positions × current_market_price)`, `equity = cash + unrealized_pnl + open positions' cost basis`. The current market prices SHALL come from `market_data.latest(instrument)` per open position. *Derives from: REQ_F_PAP_011, REQ_F_BRK_001.* *V: T*
- **REQ_SDD_PAP_004** — `config/system.yaml`'s `broker.adapter` validation SHALL accept the new `"paper"` value alongside `"local"`. The `DataProviderConfig` schema gains no new fields; the existing `MarketDataProvider` selection (REQ_F_DAT_001) drives which provider the paper broker reads through. A `broker.adapter: paper` deployment with `data.provider: mock` SHALL still work (the paper broker takes any MarketDataProvider) — the documented operator pairing is `broker.adapter: paper` + `data.provider: yfinance` for live yfinance-driven paper trading. *Derives from: REQ_F_PAP_013, REQ_F_BRK_004.* *V: T*
- **REQ_SDD_PAP_005** — The `trading-bot live-preflight` CLI's `broker_selector` gate SHALL accept `"paper"` as a passing selector (alongside any concrete live adapter selector). The `broker_authenticate` gate SHALL call `PaperBrokerAdapter.account_state()` and treat any non-Err response as Ok — the paper broker has no authentication step. The dashboard's `live` chip enablement rule from REQ_SDD_LIV_004 is unchanged: `broker.adapter != "local"` AND preflight ok AND within staleness window. `"paper"` satisfies the `!= "local"` predicate. *Derives from: REQ_F_PAP_014, REQ_F_LIV_002, REQ_F_LIV_005.* *V: T*

### 13.33 Multi-instrument paper-trading runtime — `REQ_SDD_PAP` (CR-026)

- **REQ_SDD_PAP_006** — `PaperTradingRuntime`'s constructor SHALL accept `universe_id: str` resolved through the existing `UniverseLoader.load(universe_id)` returning a `Universe(stocks=tuple[Stock, ...])`. For backwards-compat the constructor SHALL also accept `instrument: Stock | None = None`; when `instrument` is set + `universe_id` is unset, the runtime constructs a degenerate single-instrument universe so the legacy single-symbol call sites continue to work. The Universe instance SHALL be stored on the runtime as `self.universe` (frozen tuple, lex-sorted by symbol — mis-sorted input is normalised at construction). *Derives from: REQ_F_PAP_015, REQ_F_BCT_001.* *V: T*
- **REQ_SDD_PAP_007** — Per tick cycle the runtime SHALL construct `MarketState(universe=self.universe.stocks, as_of=tick.at, bars=poll_result, screener_ranking=ranking, regime=regime)` and pass it to `Strategy.evaluate(state)`. The strategy's `tuple[TradeProposal, ...]` may target ANY instrument in `self.universe.stocks`; the runtime SHALL fan out submission via the existing per-proposal `broker.submit(...)` path with no additional branching. The lex-sorted iteration order of `self.universe.stocks` SHALL drive the SubmitProposal call order so replay determinism (REQ_NF_DAT_001) holds across runs. *Derives from: REQ_F_PAP_015, REQ_F_BCT_001, REQ_SDS_INT_001.* *V: T*
- **REQ_SDD_PAP_008** — The `MultiInstrumentBarSource` at `trading_system/webapp/runtimes/yfinance_bar_source.py` SHALL expose `poll() -> Result[Mapping[InstrumentId, Bar], str]`. v1 implementation: iterate `self.universe.stocks` in lex-sorted order; for each, call the wrapped provider's `latest(instrument)`. Collect Ok results into a dict; on partial fan-out (1+ Err) the source returns `Ok({...})` with the successful subset (preserving CR-021 graceful-degrade semantics). Only when EVERY symbol fails SHALL the source return `Err("data:no_bars")`. The returned mapping SHALL iterate in lex-sorted symbol order — replay byte-equality (REQ_NF_DAT_001) extends to multi-instrument sessions. *Derives from: REQ_F_PAP_016, REQ_F_DAT_001, REQ_F_PAP_002.* *V: T*
- **REQ_SDD_PAP_009** — `PaperStateResponse` SHALL be extended with a `per_instrument: tuple[InstrumentRow, ...]` field. Each `InstrumentRow` (frozen dataclass) SHALL carry: `symbol: str`, `last_close: Decimal | None`, `day_change_pct: Decimal | None` (computed as `(latest_close - first_close_of_day) / first_close_of_day × 100`; `None` when day's open isn't available), `has_open_position: bool`, `sparkline: tuple[Decimal, ...]` (last ≤ 16 closes for the symbol, oldest-first). The tuple SHALL be sorted by `symbol` lex-order. The existing `latest_bar: Option[Bar]` field SHALL continue to carry the **pinned** instrument's latest bar (default pin = first symbol in lex order). The JSON serialiser SHALL preserve byte-determinism (REQ_NF_WEB_002 / REQ_NF_FAS_001) — `Decimal`-as-string + sorted keys. *Derives from: REQ_F_PAP_017, REQ_NF_WEB_002, REQ_NF_FAS_001.* *V: T*
- **REQ_SDD_PAP_010** — The dashboard template (`trading_system/webapp/templates/dashboard.html` or a per-instrument partial) SHALL render the `per_instrument` tuple as a tabular grid below the index chart: one `<tr>` per `InstrumentRow` with the four scalar fields visible + an inline `<svg>` sparkline for the close series. Each row SHALL carry an `hx-get="?fragment=1&pin=<symbol>"` click handler that updates the dashboard's pinned-instrument detail chart on click. The server-side render SHALL read the pinned symbol from a `?pin=<symbol>` query parameter (defaulting to the first symbol in `per_instrument` when absent or unknown) so the legacy v1 behaviour is the explicit default. *Derives from: REQ_F_PAP_018, REQ_F_WEB2_002, REQ_NF_WEB2_001.* *V: T*

### 13.34 Technical-indicator library — `REQ_SDD_IND` (CR-028)

- **REQ_SDD_IND_001** — `trading_system/quant/indicators/` SHALL be a standalone package (NOT under `strategy_lab/quant/`). The package's `__init__.py` SHALL re-export the five indicator functions `{sma, rsi, atr, obv, adx}` so callers can `from trading_system.quant.indicators import sma, rsi, ...`. Each function SHALL be a module-level `def` (NOT a method on a class) — indicators are stateless pure functions. The structural audit at `tests/webapp/test_structural.py` SHALL extend the allow-list so `webapp/runtimes/` imports of `trading_system.quant.indicators` pass; the existing `strategy_lab/` offline-only audit SHALL NOT extend to `quant/indicators/`. *Derives from: REQ_F_IND_001, REQ_NF_IND_001, REQ_NF_QNT_001.* *V: T*
- **REQ_SDD_IND_002** — Each indicator's return type SHALL be `tuple[Decimal | None, ...]` (or `tuple[Decimal, ...]` for `obv`). The output length SHALL equal the input length. SMA: indices `0..n-2` hold `None`; index `n-1` and onwards hold the sum-over-window divided by `n`. RSI / ATR / ADX: the Wilder warm-up consumes the first `n` observations — indices `0..n-1` hold `None`; from index `n` onwards the Wilder recurrence applies. OBV: index 0 starts at `Decimal(0)`; each subsequent index is `prev_obv + (volume if close > prev_close else -volume if close < prev_close else 0)`. All inputs + intermediate computations SHALL use `Decimal` arithmetic exclusively — `float` operands SHALL raise `TypeError` at the boundary. *Derives from: REQ_F_IND_002, REQ_F_IND_003, REQ_SDD_TYP_001.* *V: T*
- **REQ_SDD_IND_003** — Wilder smoothing SHALL be implemented as: (a) seed = simple average of the first `n` true-ranges (for ATR) / gains-and-losses (for RSI) / directional-movement values (for ADX); (b) the seed is emitted at index `n-1` for SMA-style indicators; the Wilder-smoothed indicators emit `None` at indices `0..n-1` because their downstream computation needs the seed to be computed from `n` ABSOLUTE values; (c) recurrence: `wilder(i) = ((n - 1) × wilder(i-1) + raw(i)) / n` evaluated with `Decimal` division (no float intermediate). RSI's `RS = avg_gain / avg_loss` SHALL surface `Decimal("Infinity")` when `avg_loss == 0` (the canonical RSI=100 case is then `100 - 100 / (1 + inf) == 100`). ATR's true-range is `max(high - low, |high - prev_close|, |low - prev_close|)`. ADX's `+DI / -DI` use absolute directional movements smoothed by the same Wilder recurrence; `DX = 100 × |+DI - -DI| / (+DI + -DI)`; ADX is the Wilder smooth of DX over `n` periods. *Derives from: REQ_F_IND_004.* *V: T*
- **REQ_SDD_IND_004** — `VolatilityIndexProvider` SHALL be defined at `trading_system/data/volatility_index.py` as a `@runtime_checkable` Protocol with a single `latest(symbol: str) -> Result[Bar, str]` method. `YFinanceVolatilityIndexProvider` SHALL be a `@dataclass(slots=True)` taking a wrapped `MarketDataProvider` slot + the configured symbol. `latest(symbol)` SHALL look up the instrument in a built-in symbol registry (`^VIX` → `InstrumentClass.INDEX`, EUR-equivalent `^VSTOXX`); unknown symbols SHALL return `Err("volatility_index:unknown_symbol:<symbol>")`. The bar lookup SHALL delegate to the wrapped provider's `latest(instrument)` — no separate cache layer, the CR-009 cache + CR-021 envelope-lookup already cover replay determinism. *Derives from: REQ_F_IND_005, REQ_F_DAT_001, REQ_NF_DAT_001.* *V: T*
- **REQ_SDD_IND_005** — Each indicator function's determinism SHALL be verified by the conformance test pattern: `assert sma(closes, 5) == sma(closes, 5)` — tuple equality across two independent invocations. The test SHALL additionally assert tuple equality across two `pytest` sub-processes (subprocess invocation with the same fixture input) to catch any accidental module-level state that would survive within a single process but not across processes. Indicators SHALL pass both assertions. *Derives from: REQ_F_IND_006, REQ_NF_DET_001.* *V: T*

### 13.35 Multi-instrument bar persistence — `REQ_SDD_PER` (CR-029)

- **REQ_SDD_PER_010** — `0009_instrument_bars.sql` SHALL apply cleanly via the bundled `MigrationRunner` (REQ_F_PER_004 forward-only); the table SHALL carry `(account_id, instrument_id, bar_at, open, high, low, close, volume)` with `(account_id, instrument_id, bar_at)` as the primary key. The migration SHALL register an `idx_instrument_bars_by_account_at` index over `(account_id, bar_at)` so the `bars_at` cross-symbol slice query stays O(log n) without scanning the full table. Re-running the migration SHALL be idempotent (the SHA-256 lock holds). *Derives from: REQ_F_PER_011, REQ_F_PER_004, REQ_SDD_PER_004.* *V: T*
- **REQ_SDD_PER_011** — `InstrumentBarRepository.append_bars(rows, *, account_id)` SHALL wrap the multi-row write in a single `BEGIN IMMEDIATE`/`COMMIT` transaction (REQ_F_PER_003) so a 40-symbol fan-out per tick is ONE COMMIT. A `sqlite3.IntegrityError` on duplicate PK SHALL be treated as **idempotent** — the new Decimal values are byte-equal to the existing row's (CR-021 cache produces identical bytes; REQ_F_PER_012); the row is left in place + the call returns `Ok(None)`. A non-duplicate `IntegrityError` SHALL surface as `Err("persistence:integrity:instrument_bars:<reason>")`; `OperationalError` as `Err("persistence:locked:instrument_bars:<reason>")`; generic `DatabaseError` as `Err("persistence:corrupt:instrument_bars:<reason>")` — the closed Err category set mirroring REQ_SDD_PER_003. *Derives from: REQ_F_PER_011, REQ_F_PER_012, REQ_F_PER_003, REQ_SDD_PER_003.* *V: T*
- **REQ_SDD_PER_012** — `PaperTradingRuntime._apply_bar` SHALL fan out to `app.state.instrument_bar_repo` BEFORE the strategy-evaluate step (so a strategy that consults the persisted bar series via a lookback query sees the just-polled row). The fan-out SHALL only happen when (a) the slot is wired AND (b) the runtime's bar source returned a `Mapping[InstrumentId, Bar]` (multi-symbol path). Single-instrument runtimes SHALL NOT call the repository. The repository write SHALL be wrapped in a Result-aware try block: an `Err` surfaces as the tick's `Err("paper:persist_bars:<reason>")` but SHALL NOT abort the tick — the rest of the engine (mark portfolio + strategy + risk + submit) runs to completion + the dashboard's "saving disabled" banner appears. *Derives from: REQ_F_PER_012, REQ_F_PAP_002, REQ_SDD_WEB2_004.* *V: T*
- **REQ_SDD_PER_013** — The `GET /api/accounts/{account_id}/bars` route SHALL: (a) require `Depends(require_account_token(account_id))` — household-claim REJECTED with `registry:household_claim_rejected`; (b) validate `?instrument=<id>&start=<iso>&end=<iso>` query params — missing param ⇒ 400 with `webapp:missing_query_param:<name>`; (c) parse `start`/`end` via `datetime.fromisoformat` — malformed ⇒ 400 with `webapp:bad_iso_datetime:<value>`; (d) call `repository.bars_for(account_id, instrument_id, start, end)`; (e) on Ok, return canonical-JSON `{"bars": [{"at", "open", "high", "low", "close", "volume"}, ...]}` with Decimal-as-string + sorted keys preserving REQ_NF_WEB_002 byte-determinism; (f) on Err, return 500 with the categorised reason. *Derives from: REQ_F_PER_013, REQ_NF_WEB_002, REQ_F_ACC_010, REQ_F_TOK_001.* *V: T*
- **REQ_SDD_PER_014** — Replay determinism conformance: a test SHALL drive `PaperTradingRuntime` twice against the same `(cached yfinance fixture, seed, operator inputs)` triple + dump the `instrument_bars` table rows ordered by `(account_id, instrument_id, bar_at)`. The two row lists SHALL be tuple-equal modulo nothing (the PK is fully determined by the inputs; the Decimal values are determined by the cached bar). REQ_NF_DAT_001 extends from "cache is byte-identical" to "persistence trail is byte-identical too". *Derives from: REQ_F_PER_014, REQ_NF_DAT_001, REQ_NF_PER_001.* *V: T*

### 13.36 SRD margin trading — `REQ_SDD_SRD` (CR-030)

- **REQ_SDD_SRD_001** — `data/universes/srd-eligible.yaml` SHALL be loaded once at process boot via the existing `UniverseLoader.load("srd-eligible")` (the YAML shape mirrors `cac40.yaml` so no loader changes are needed). The loaded `frozenset[InstrumentId]` SHALL be exposed as `trading_system.models.trading.SRD_ELIGIBLE_INSTRUMENT_IDS` for the Order constructor's membership check + the eligibility test in the dashboard. Adding a stock to the YAML + restarting picks it up; no hot-reload path. *Derives from: REQ_F_SRD_001, REQ_F_SRD_002.* *V: T*
- **REQ_SDD_SRD_002** — `OrderType` SHALL gain `SRD_LONG` / `SRD_SHORT` members in `trading_system/models/trading.py`. `Order.__post_init__` SHALL extend its validators: when `self.type in (OrderType.SRD_LONG, OrderType.SRD_SHORT)`, the validator SHALL assert `self.instrument.id in SRD_ELIGIBLE_INSTRUMENT_IDS` — failure raises `ValueError(f"Order.type {self.type} requires SRD-eligible instrument, got {self.instrument.id}")`. The validator SHALL run AFTER the existing quantity/price checks so an empty universe (test fixture without seed) still fails at the bound-check rather than the eligibility check. *Derives from: REQ_F_SRD_002, REQ_F_SRD_001.* *V: T*
- **REQ_SDD_SRD_003** — `SRDPosition` SHALL be a `@dataclass(frozen=True, slots=True)` at `trading_system/portfolio/srd_position.py` with the documented fields. `__post_init__` SHALL reject `quantity <= 0`, `entry_price <= 0`, `direction not in ("LONG", "SHORT")`, `carry_fee_rate_monthly < 0`. The `settlement_cycle` SHALL be computed by `last_business_day_of_month(entry_at)` — a stdlib-only helper (no pandas) that walks backward from the calendar end of `entry_at.month` past weekends. Operator-supplied holidays SHALL be honoured via the `SRDSettlementCalendar.holidays` set (loaded from `config/srd.yaml`). *Derives from: REQ_F_SRD_003, REQ_F_SRD_005.* *V: T*
- **REQ_SDD_SRD_004** — `Portfolio` SHALL gain `srd_positions: dict[InstrumentId, SRDPosition]` (mutable; updates happen through `apply_srd_open` / `apply_srd_close`). `apply_srd_open(order, trade)` SHALL construct a fresh `SRDPosition` + insert it under `trade.instrument.id`; the cash balance is UNCHANGED at open (deferred settlement). `apply_srd_close(position, fill_price, gross_pnl, crd_fee, net_pnl, tax)` SHALL pop the position from the map + debit/credit the cash balance by `net_pnl - tax`. `mark({iid: price})` SHALL update BOTH cash + SRD positions; the SRD unrealized-PnL SHALL surface through `equity_after_tax` so the dashboard's equity-curve series reflects mid-month SRD movements. *Derives from: REQ_F_SRD_003, REQ_F_SRD_006.* *V: T*
- **REQ_SDD_SRD_005** — `srd_coverage_gate(portfolio, proposal, market_prices) -> Result[None, str]` at `trading_system/risk/srd_gate.py` SHALL compute coverage as: `cash + sum(0.50 × pos.quantity × market_prices[pos.instrument.id] for pos in portfolio.positions.values())` (plus the bond term when the portfolio carries bonds; v1 ships the equity-only formula since the engine doesn't yet model bonds). SRD notional SHALL be computed as `sum(pos.quantity × market_prices[pos.instrument.id] for pos in portfolio.srd_positions.values()) + (proposal.quantity × market_prices[proposal.instrument.id] if proposal.type in (SRD_LONG, SRD_SHORT) else 0)`. The gate SHALL surface `Err("srd:insufficient_coverage:<ratio>")` when `coverage < 0.25 × notional`. A second predicate (`coverage < 0.30 × notional`) SHALL emit a `KillSwitchTrigger(STRATEGY, "srd_coverage_low", severity=DEGRADED)` through the existing `SafetyLayer.raise_trigger` Protocol — proposal is still accepted but the operator sees the warning. *Derives from: REQ_F_SRD_004, REQ_F_RSK_002.* *V: T*
- **REQ_SDD_SRD_006** — `SRDSettlementScheduler.tick(at)` SHALL return `Ok([])` when `at.date() not in self.calendar.settlement_days`. On a settlement day: (a) iterate `portfolio.srd_positions.values()` whose `settlement_cycle.date() == at.date()`; (b) for each, fetch the settlement-day close via `provider.bars(pos.instrument, D1, at, at)`; (c) compute `gross_pnl`, `crd_fee`, `net_pnl`, `tax` per the SDS §3.44 formula; (d) for `auto_rollover=True` positions, construct a fresh `SRDPosition(...)` with `entry_price=settlement_price`, `entry_at=at`, `settlement_cycle=last_business_day_of_month(at+1)` — the original closes + the rolled position opens atomically; (e) for `auto_rollover=False` positions, just close. Each settlement SHALL be appended to the returned list. The provider's `bars(...)` failure SHALL bubble as `Err("srd:settlement_price_unavailable:<instrument_id>")` and SHALL NOT partially settle (the entire tick rolls back). *Derives from: REQ_F_SRD_005, REQ_F_SRD_006, REQ_NF_SRD_001.* *V: T*
- **REQ_SDD_SRD_007** — CRD-fee computation: `crd_fee = pos.quantity × pos.entry_price × pos.carry_fee_rate_monthly`. The default `carry_fee_rate_monthly = Decimal("0.0025")` (0.25%/month) sits in `config/srd.yaml` under `crd_fee_rate_monthly`; brokers tune per their offering (Bourse Direct 0.43%, Saxo 0.50%). Rollover fee SHALL be a separate config field `crd_rollover_rate_monthly` (default 0.10%/month, lower than open-position carry) — it applies to rolled-forward positions on top of the regular CRD charged on the closing leg. Both fees SHALL be deductible from `gross_pnl` before tax: `net_pnl = gross_pnl - crd_fee - rollover_fee` (rollover_fee = 0 when the position is just closing). *Derives from: REQ_F_SRD_005, REQ_F_SRD_007.* *V: T*
- **REQ_SDD_SRD_008** — Tax engine integration: `Portfolio.apply_srd_close` SHALL emit a tax row tagged `source="srd_settlement"` (distinct from the standard `source="trade"`). The 30% PFU SHALL be applied to `net_pnl > 0` only (losses pass through gross, matching the existing CR-006 cash-equity treatment). The `TaxConfig.pfu_rate` field is shared (no SRD-specific rate). Reading the audit trail: `Portfolio.tax_audit_rows()` SHALL filter by `source` so operators can separate SRD vs cash-equity gains in the year-end summary. *Derives from: REQ_F_SRD_007, REQ_C_TAX_001, REQ_F_TAX_001.* *V: T*
- **REQ_SDD_SRD_009** — Phase-cap accounting: `RiskEngine.exposure_check(portfolio, proposal, phase)` SHALL sum `cash_position_notional + srd_position_notional + turbo_notional + structured_notional` against the per-phase ceiling (`REQ_F_CAP_011`). The SRD contribution SHALL be `sum(pos.quantity × current_price for pos in portfolio.srd_positions.values())` — full notional, NOT cash deployed (the leverage means a €100 SRD position represents ~€500 of equity exposure). The conservative v1 choice (REQ_F_SRD_008): SRD notional adds to `AllocationBucket.STOCK` rather than introducing a new bucket; this keeps the existing per-phase STOCK budget the single ceiling check. *Derives from: REQ_F_SRD_008, REQ_F_CAP_011, REQ_F_RSK_002.* *V: T*
- **REQ_SDD_SRD_010** — Replay determinism conformance: a test SHALL drive `SRDSettlementScheduler.tick(at)` twice against the same `(SRDSettlementCalendar, portfolio_with_seeded_positions, cached_market_prices, dividend_events)` quadruple. The two returned settlement lists SHALL be tuple-equal modulo nothing. The portfolio's `tax_audit_rows()` SHALL likewise be tuple-equal after both replays. Backtest-engine integration: `SRDSimulator` invoked twice on the same `(seed, fixture, calendar)` triple SHALL produce a `BacktestResult.srd_settlements` tuple that's tuple-equal across runs. *Derives from: REQ_NF_SRD_001, REQ_NF_DET_001.* *V: T*

### 13.37 Hard-floor MC gate per phase × regime — `REQ_SDD_MCS` (CR-031)

- **REQ_SDD_MCS_007** — `MCDrawdownFloor` SHALL be `@dataclass(frozen=True, slots=True)` at `trading_system/strategy_lab/mc_drawdown_floor.py`. Fields: `matrix: frozenset[tuple[Phase, MarketRegime, Decimal]]` (the per-(phase, regime) floor entries; frozenset so equality + hashing are deterministic), `default: Decimal` (fallback when a `(phase, regime)` tuple is missing from the matrix). `__post_init__` SHALL reject `default < 0` with `ValueError("mc_drawdown_floor:default_negative:<value>")`. Every matrix entry's `Decimal` value SHALL be `>= 0` else `ValueError("mc_drawdown_floor:matrix_negative:<phase>:<regime>:<value>")`. Class methods: `.fixed(value: Decimal) -> MCDrawdownFloor` (empty matrix; `default=value`); `.from_matrix(matrix: Mapping[tuple[Phase, MarketRegime], Decimal], *, default: Decimal) -> MCDrawdownFloor` (converts mapping to frozenset); `.from_yaml(path: Path | str) -> Result[MCDrawdownFloor, str]` (loader against `config/mc_drawdown_floor.yaml` — the 11th typed-config YAML; categorised `config:*` Errs on parse/schema/invariant failure; defaults when the file is absent). Lookup: `floor_for(phase: Phase, regime: MarketRegime) -> Decimal` SHALL iterate the matrix once, return the first matching entry's `Decimal`, otherwise return `self.default`. The method SHALL be pure modulo `self` per REQ_NF_MCS_002. *Derives from: REQ_F_MCS_007, REQ_SDS_INT_004.* *V: T*
- **REQ_SDD_MCS_008** — `LoopController` SHALL gain two new optional fields `phase: Phase | None = None`, `regime: MarketRegime | None = None`. The `mc_drawdown_floor` field SHALL be widened from `Decimal | None` to `Decimal | MCDrawdownFloor | None`. The cycle's MC-gate dispatch SHALL match on `isinstance(self.mc_drawdown_floor, MCDrawdownFloor)`: True ⇒ matrix path (calls `self.mc_drawdown_floor.floor_for(self.phase or Phase.ONE, self.regime or MarketRegime.SIDEWAYS)`); False ⇒ legacy path (compares `p5_drawdown > self.mc_drawdown_floor` directly when the field is a `Decimal`). The phase-default sentinel `Phase.ONE` + regime-default `MarketRegime.SIDEWAYS` SHALL apply when the operator wires a matrix but leaves the context fields unset — operators with no phase context get the most-permissive matrix entry. *Derives from: REQ_F_MCS_005, REQ_F_MCS_007.* *V: T*
- **REQ_SDD_MCS_009** — Every CR-031 MC-gate rejection SHALL emit a `LogCategory.IMPROVEMENT_REPORT` structured-log envelope via `structured_log(...)` with the documented payload shape: `{"strategy_id": str(c.id), "phase": str(phase), "regime": regime.value, "applied_floor": str(applied_floor), "p5_drawdown": str(p5_drawdown), "category": "mc:p5_drawdown_exceeds_phase_floor"}`. All `Decimal` values SHALL be passed through `str(...)` (canonical-decimal serialisation) so the bytes are stable across replays per REQ_NF_MCS_002. The rejection category string SHALL remain `"mc:p5_drawdown_exceeds_phase_floor"` (unchanged from the legacy CR-007 path) so existing downstream consumers (notification fan-out, `ImprovementReport.rationale`) keep their schema. The legacy single-`Decimal` floor path SHALL NOT emit this envelope — it preserves the pre-CR-031 telemetry surface (additive contract: matrix-path gains the structured-log envelope; legacy path is bit-stable). *Derives from: REQ_NF_MCS_002, REQ_NF_LOG_001, REQ_SDS_CRS_001.* *V: T*

### 13.38 Operator settings surface — `REQ_SDD_SET` (CR-032)

- **REQ_SDD_SET_001** — `trading_system/webapp/routers/views/settings.py` SHALL ship the operator-facing settings view at the `/operator/settings` prefix. Three concrete endpoints in v1: `GET /operator/settings` (landing page with left-nav sub-pages), `GET /operator/settings/notifications` (form pre-filled from `load_notifications_config(config_dir / 'notifications.yaml')`), six `POST /operator/settings/notifications/<section>` endpoints where `<section>` ∈ `{channels, retry, approval, slack, email, paths}` (per-section save handlers; HTMX `hx-post`). All endpoints SHALL be gated by the existing `require_account_token` FastAPI dependency; household-claim tokens SHALL be ACCEPTED (settings are household-scoped, NOT per-account — cross-references the CR-024 token model). The view-tier module SHALL NOT import `persistence.*` / `strategies.*` / `execution.*` per the existing CR-019 structural audit; it composes the loader + writer through `webapp.runtimes.*` adapters. *Derives from: REQ_F_SET_001, REQ_F_SET_002, REQ_F_TOK_002.* *V: T*

- **REQ_SDD_SET_002** — `trading_system/webapp/settings_writer.py` SHALL ship the atomic YAML writer with the public surface `write_notifications_yaml(config_dir: Path, cfg: NotificationsConfig) -> Result[None, str]`. The writer SHALL use `ruamel.yaml.YAML(typ='rt')` for round-trip-safe parsing — comments + key order in the operator-edited file SHALL be preserved across the read-modify-write cycle (per CR-032 open-question #2 resolution). The writer SHALL implement atomic file replacement: (1) serialise to `<config_dir>/.notifications.yaml.tmp.<pid>.<random>`; (2) `os.fsync(fd)`; (3) `os.rename(tmp, config_dir / 'notifications.yaml')`. POSIX `rename` is atomic; concurrent readers SHALL NEVER observe a partial write. Categorised Err set: `webapp:settings:io:<details>` (read / write / rename failure), `webapp:settings:invariant:<details>` (round-trip through `load_notifications_config` yields a non-Ok result — operator hand-edited the file to an unrecoverable state). The writer SHALL fail-safe: any tempfile remaining after a failed write SHALL be cleaned up in a `finally` block. *Derives from: REQ_F_SET_003, REQ_SDS_INT_004.* *V: T*

- **REQ_SDD_SET_003** — `app.state.reload_pending` SHALL be a frozen dataclass at `trading_system/webapp/settings_state.py` with three fields: `modified_at: datetime`, `sections_changed: tuple[str, ...]`, `env_vars_referenced: tuple[str, ...]`. The save handler SHALL replace `app.state.reload_pending` atomically on success — operators viewing the dashboard during a save SHALL see either the old banner or the new one, never a half-applied state. The banner template (rendered from `base.html`'s chrome) SHALL list every entry in `env_vars_referenced` as a checklist; the chrome SHALL look up each name via `os.environ.get(name)` server-side at render time to surface a "set" / "unset" indicator beside it. The reload-pending slot is in-process state and SHALL NOT be persisted across webapp restarts (per CR-032 open-question #4 resolution — restart IS the reload, so a surviving banner post-restart would lie). *Derives from: REQ_F_SET_004, REQ_NF_SET_001.* *V: T*

- **REQ_SDD_SET_004** — The user-menu dropdown SHALL ship in `templates/base.html`'s chrome with three entries: a Settings link to `/operator/settings`, a Logout entry rendered as a `<button>` with `aria-label="logout requires clearing the browser cookie for this site"` + matching tooltip (per CR-032 open-question #3 resolution — no-op + tooltip; a proper session-clear endpoint is a follow-up CR), and an About entry that opens a static info modal carrying the webapp version + build SHA from `TRADING_BOT_VERSION` env-var. The dropdown SHALL be keyboard-navigable per REQ_NF_WEB2_003: opening the menu places focus on the first item; Tab cycles forward, Shift+Tab cycles backward, Escape closes the menu + returns focus to the trigger button. The dropdown SHALL render via HTMX `hx-swap-oob` so the menu's open/closed state survives partial-page updates. *Derives from: REQ_F_SET_005, REQ_NF_WEB2_003.* *V: T*

---

## 14. Coverage

Verification: run `python tools/traceability-report.py --report` after
approval — `reached SDD: 100%` is required at this gate. Total tracked
items are the union of SRS, SDS, and SDD-defined requirements; no SRS or
SDS requirement remains at status SRS or SDS after this SDD is approved.
The [`Traceability`](Traceability) wiki page is the canonical
requirements-by-status view.

### 14.1 Cross-references picked up elsewhere in this SDD

The following requirements are addressed throughout sections §1–§13; this
table makes the mapping explicit so the traceability tool registers each
one as covered.

| REQ id | Where in this SDD |
|---|---|
| REQ_C_BHV_001 | §5.1 (CoreStrategy preference for stocks); §4.6 turbo gate |
| REQ_C_BHV_002 | §5.2 (CoreStrategy `rebalance_band` low-turnover heuristic) |
| REQ_C_BHV_003 | §4.1 (`trade_passes_gate`); §4.5 (pre-trade reject) |
| REQ_C_BHV_004 | §4.8 (KS prefers halt); §4.5 (post_trade trip semantics) |
| REQ_C_BHV_005 | §4.5 (per-trade band hard cap forbids "all-in"); §4.8 (no KS bypass path) |
| REQ_C_CLA_002 | §7.3 (Generator runs offline only); §11 (`main.py` does not import `strategy_lab/`) |
| REQ_F_BCT_003 | §6.3 (`SlippageModel`) |
| REQ_F_BCT_005 | §6.3 (`DividendSimulator`) |
| REQ_F_BRK_005 | §3.1 (only `BrokerAdapter` is referenced; concrete brokers isolated to `execution/`) |
| REQ_F_CAP_003 | §2.4 (`Phase` enum lists six values) |
| REQ_F_CAP_004 | §4.2 (constraint table + `phases.yaml` schema in §10) |
| REQ_F_CAP_013 | §4.2 (per-phase `risk_per_trade_band`) |
| REQ_F_CFL_003 | §4.3 (`total_capital()` consumed by phase engine and risk sizing) |
| REQ_F_CFL_004 | §6.1 (`InjectionScheduler` in `Backtest`); §4.3 (`observe`) |
| REQ_F_MIL_003 | §4.9 (`exposure_increase_pct` capped at 0.10–0.20) |
| REQ_F_MTO_002 | §7.1 (`LoopController.cycle` enumerates the eight steps) |
| REQ_F_PRT_003 | §8 (`exposure_pct` + class targets); §4.5 (pre-trade `class_cap_breach`) |
| REQ_F_RSK_002 | §4.5 (`class_cap_breach` against `pc.allocation_targets`) |
| REQ_F_RSK_005 | §4.8 (`evaluate_integrity` → trigger on risk failure) |
| REQ_F_SCR_002 | §4.4 (`ScoredStock` ranking with stability/yq/val components) |
| REQ_F_STP_004 | §4.7 (`admit` regime gate excludes BEAR / HIGH_VOL) |
| REQ_F_TAX_005 | §6.1 (`TaxApply` in `Backtest`); §4.1 (single tax engine) |
| REQ_O_002 | §11 (`main.py` end-to-end orchestration) |
| REQ_SDS_ARC_001 | §1.2 (layer notation); §2.0 module sections labelled with layer |
| REQ_SDS_ARC_004 | §6.1 (`Backtest.run` reuses live decision pipeline); §11 (single loop) |
| REQ_SDS_CFG_002 | §11 (`Config.load_or_exit`) |
| REQ_SDS_FLO_001 | §11 (gate order: tax → risk → safety) |
| REQ_SDS_FLO_004 | §7.3 (Generator offline); §11 (no `strategy_lab/` imports in main) |
| REQ_SDS_MOD_007 | §4.6 (`select` returns `None` below threshold) |
| REQ_S_KS_001 | §2.5 (`KillSwitchState` enum: ACTIVE/DEGRADED/KILL) |
| REQ_S_KS_002 | §4.8 (`StateManager` priority); §11 (every submit gated by `must_halt`) |
| REQ_S_KS_008 | §4.8 (DEGRADED behavior implied by `severity="DEGRADE"` in vol-cap trip) |
| REQ_S_KS_009 | §4.8 (`request_recovery` requires `OperatorToken` + conditions) |
| REQ_S_KS_012 | §4.8 (default action on ambiguous integrity = trigger, not proceed) |
| REQ_O_003 | §10 (config schemas drive starting capital, broker, phases) |
| REQ_SDS_ARC_002 | §4.1 / §4.2 / §4.4 / §4.5 / §4.6 / §4.7 (engines exposed as pure functions; I/O lives in §3 adapters) |
| REQ_SDS_CRS_004 | §4.1 (gate forbids marginal trades); §4.5 (band caps forbid all-in); §4.8 (no KS bypass possible by construction) |
| REQ_SDS_FLO_002 | §11 (`phase_eng.constraints_for(phase)` resolves once per tick and is passed to all consumers in the same scope) |
| REQ_SDS_FLO_003 | §6.1 (`Backtest` reuses `Strategy`, `RiskEngine`, `SafetyLayer`, `Portfolio` with mock adapters only) |
| REQ_SDS_FLO_005 | §4.8 (`Monitor.evaluate_*` feed `StateManager.transition`; recovery requires `OperatorToken`) |

---

## 15. Approval

This document is **APPROVED**. The Phase 3 → Phase 4 (Test Plan) gate is
open. Per REQ_NF_LIF_002, any change to a detailed-design decision after
this point restarts the lifecycle from this phase; new SDD-level
requirements are appended (never renumbered) and re-approved.

| Date       | Reviewer       | Revision (git SHA)         | Outcome  |
|------------|----------------|----------------------------|----------|
| 2026-04-29 | Laurent Fazio  | 9ee11d5 (main repo)        | Approved |
| 2026-04-30 | Laurent Fazio  | wiki against `72e38c0`     | Re-approved (XTB removed; `LocalBrokerAdapter` is the only concrete adapter shipped) |
| 2026-05-02 | Laurent Fazio  | wiki against `52dbdc8`     | Re-approved (`AllocationBucket` `StrEnum` added in §2.4 with 5 values; `PhaseConstraints.allocation_targets` retyped to `dict[AllocationBucket, Decimal]`; new `REQ_SDD_TYP_004` in §13.1 — resolves the SDS §4.2 5-bucket / SDD 4-bucket inconsistency surfaced by the Phase 5 step 5 implementation) |
| 2026-05-02 | Laurent Fazio  | wiki against `d724b2f`     | Re-approved (§4.4 screener pseudo-code rewritten to match the Phase 5 step 6 implementation: `de_max` -> `debt_equity_max`; `ScoreBreakdown` and `FilterRule` / `FILTER_RULES` introduced; concrete formulas pinned for `stability_score` / `yield_quality_score` / `valuation_score`; new `REQ_SDD_ALG_021` (filter rule order observable), `REQ_SDD_ALG_022` (`screen` drops Err silently; stable sort), `REQ_SDD_ALG_023` (clamped score-helper formulas using only fields present on `Fundamentals`), `REQ_SDD_DAT_009` (`ScoreBreakdown` / `ScoredStock` shape and range validation)) |
| 2026-05-08 | Laurent Fazio  | wiki against `dae4ba1`     | Re-approved (Phase 5 step 10: §6.3 `DividendSimulator` clarifies `Dividend.amount_gross` is **per-share** and is multiplied by `pos.quantity` before crediting (the prior pseudo-code passed it through as a total — implementation interprets per-share to match standard market-data feeds and let Dividend events be reused across position sizes); §8 `Portfolio.equity_after_tax` corrected: the prior formula `cash + marked + realized_after_tax + dividends_after_tax` double-counted realized gains because cash already includes gross sale proceeds — the canonical formula is `cash + marked - tax_owed_unpaid` where `tax_owed_unpaid = (realized_gross - realized_after_tax) + (dividends_gross - dividends_after_tax)`; `apply_dividend` credits gross to cash (matches how SELL credits gross). No new SDD-level REQ ids introduced.) |
| 2026-05-08 | Laurent Fazio  | wiki against `422ce10`     | Re-approved (CR-009 Phase 3: §3.5 added — `YFinanceMarketDataProvider` pseudo-code (provider, cache, mappers, symbols) implementing `MarketDataProvider` cache-first; `Bar.close` carries the unadjusted close, dividends are per-share with the simulator multiplying by holdings; constructor panics on `run_mode == "live"`; `fundamentals` returns `Err("data:not_supported:...")` per REQ_F_DAT_010. New design rules: `REQ_SDD_DAT_010` (CacheKey shape), `REQ_SDD_DAT_011` (Yahoo-suffix mapping coverage), `REQ_SDD_DAT_012` (closed error-category set with retry policy), `REQ_SDD_DAT_013` (`latest` is offline-only). SRS-level REQs covered: REQ_F_DAT_001..010, REQ_NF_DAT_001 + the four `REQ_SDS_DAT_*` design rules. SDD gate to Test Plan reopens for the data-layer cascade only.) |
| 2026-05-08 | Laurent Fazio  | wiki against `721c216`     | Re-approved (CR-010 Phase 3: §11.5 added — `wealth_ops/sector_rotator/` pseudo-code (taxonomy, regime_sector_bias, policy + HoldingState, RotationProposal, SectorRotator.evaluate). Pipeline: phase guard -> regime->bias lookup -> taxonomy validation -> whipsaw dampener -> rotation-cap check -> holding-period check -> emit RotationProposal with full provenance. New design rules in §13.15: `REQ_SDD_SCT_001` (regime weights sum to 1 ± 1e-9), `REQ_SDD_SCT_002` (`evaluate` short-circuits when phase < 5), `REQ_SDD_SCT_003` (unknown sector drops the rotation cycle), `REQ_SDD_SCT_004` (RotationProposal is frozen), `REQ_SDD_SCT_005` (HoldingState is the single mutable cursor; quarter rollover resets the rotation count), `REQ_SDD_SCT_006` (regime-episode interval semantics + dampener reset), `REQ_SDD_SCT_007` (any flagged exit below min_holding_days skips the cycle). SRS-level REQs covered: REQ_F_SCT_001..007, REQ_NF_SCT_001, REQ_SDS_SCT_001..003. SDD gate to Test Plan reopens for the sector-rotation cascade only.) |
| 2026-05-14 | Laurent Fazio  | wiki against `24b1907`     | Re-approved (CR-008 Phase 3: §11.6 added — `persistence/` pseudo-code: `Connection` wrapper (the only sqlite3 caller), `MigrationRunner` (idempotent + SHA-locked + --dry-run), `PortfolioRepository` (append_equity_point / equity_curve / upsert_position / positions per-method), `RegistryRepository` (token-authenticated request_promotion), `BacktestResultRepository` (archive / lookup keyed on sha+config+seed), `KillSwitchSnapshotRepository` (FileSnapshotSink drop-in), `mappers` (Decimal-as-TEXT, datetime-as-ISO-8601), and `0001_init.sql` with account_id columns on every table. New design rules in §13.16: `REQ_SDD_PER_001` (only Connection imports sqlite3 + PRAGMA order pinned), `REQ_SDD_PER_002` (BEGIN IMMEDIATE + COMMIT/ROLLBACK; single writer; reads on per-process connections), `REQ_SDD_PER_003` (pure mappers; Decimal(str()) on read; closed Err-category set), `REQ_SDD_PER_004` (MigrationRunner SHA-locks applied files), `REQ_SDD_PER_005` (request_promotion HMAC verifier + audit row with token-hash, never the token), `REQ_SDD_PER_006` (BacktestResultRepository.lookup round-trips bit-identically), `REQ_SDD_PER_007` (KillSwitchSnapshotRepository as default SnapshotSink behind a config toggle), `REQ_SDD_PER_008` (every table carries `account_id` with `DEFAULT 'default'` so CR-006 Phase-6 is code-only). SRS-level REQs covered: REQ_F_PER_001..010, REQ_NF_PER_001, REQ_SDS_PER_001..004. SDD gate to Test Plan reopens for the persistence cascade only. |
| 2026-05-15 | Laurent Fazio  | wiki against `65b87b0`     | Re-approved (CR-006 Phase 3 — design-only, code Phase 6: §11.7 added — `accounts/` pseudo-code: `Account` (frozen identity over broker / portfolio / capital_flow / phase_engine / tax_model / risk_overlay), `TaxModel` Protocol + `FranceCTOTaxModel` default (REQ_C_TAX_001 unchanged), `AccountRegistry.tick(now)` (deterministic lex-by-id fan-out + post-tick household refresh), `PortfolioGroup` (read-only household aggregator), `cross_account_risk.gate` (no-op when registry size == 1; rejects with categorised Err when projected household exposure exceeds cap), `HouseholdDrawdownTrigger` (DEGRADE @ 0.12 default; KILL @ min of active phase floors). New design rules in §13.17: `REQ_SDD_ACC_001` (Account is frozen; mutation stays on referenced cursors), `REQ_SDD_ACC_002` (post-tick household refresh; per-account reads see previous tick's snapshot), `REQ_SDD_ACC_003` (tax models pure; runtime swaps forbidden; France-CTO default 0.30), `REQ_SDD_ACC_004` (PortfolioGroup is read-only; FX missing surfaces categorised Err), `REQ_SDD_ACC_005` (cross-account gate after per-account risk; single-account no-op), `REQ_SDD_ACC_006` (household drawdown trigger thresholds), `REQ_SDD_ACC_007` (operator-token embeds account_id claim; household-scoped reads use "household" sentinel), `REQ_SDD_ACC_008` (single-account startup synthesises Account("default") for bit-identical legacy decisions). SRS-level REQs covered: REQ_F_ACC_001..010, REQ_NF_ACC_001, REQ_SDS_ACC_001..004. SDD gate to Test Plan reopens for the multi-account cascade only. |
| 2026-05-15 | Laurent Fazio  | wiki against `8738c04`     | Re-approved (CR-001 Phase 3 — design-only, code Phase 6: §11.8 added — `notifications/` pseudo-code: closed `NotificationPayload` union (`KillSwitchEvent` / `TradeApprovalRequest` / `ApprovalResponse` / `Summary` / `AnomalyAlert` / `Error`); `NotificationChannel` Protocol + narrowed `AlertChannel` sub-Protocol for the safety layer; `ApprovalGate.evaluate` (skip for low-stakes; emit + poll inbox; default-deny timeout); HMAC `_verify` with CR-006 account-id claim (reuses existing `registry:token_invalid`); `NotificationFanOut.dispatch` (parallel one-task-per-channel, sorted observation, exponential-backoff retry up to 3 mirroring REQ_SDD_ERR_005); `SummaryPublisher.render` (pure over read-only readers; canonical serialisation for byte-identical determinism); bundled `LocalLogChannel` / `EmailNotificationChannel` / `WhatsAppNotificationChannel` adapters; wiring with `safety/alert_system.py` preserves the KS-only legacy path; persistence joins via a Phase-6 `TradeApprovalAuditRepository` slot. New design rules in §13.18: `REQ_SDD_NOT_001` (frozen-dataclass payloads + closed `Err` set), `REQ_SDD_NOT_002` (gate skips low-stakes; bounded short-sleep polling), `REQ_SDD_NOT_003` (verify against `req.account_id`; rejects share existing categories), `REQ_SDD_NOT_004` (fan-out parallel + sorted + backoff + structured logs), `REQ_SDD_NOT_005` (canonical digest serialisation pins determinism), `REQ_SDD_NOT_006` (anomaly emitters live with their observed subsystem; never triggers KS), `REQ_SDD_NOT_007` (credentials via env-var names; no raw logging; LocalLog is the always-available baseline), `REQ_SDD_NOT_008` (config loaded once + frozen; absent file ⇒ single LocalLog default). SRS-level REQs covered: REQ_F_NOT_001..008, REQ_NF_NOT_001..003, REQ_SDS_NOT_001..004. SDD gate to Test Plan reopens for the notifications cascade only. |
| 2026-05-15 | Laurent Fazio  | wiki against `d944e73`     | Re-approved (CR-004 Phase 3 — design-only, code Phase 6: §11.9 added — `webui/` pseudo-code: `WebAuth` (HmacOperatorTokenVerifier wrapper with account-id claim parsing; `require_account` / `require_household` middlewares), canonical-JSON response dataclasses (`render_canonical()` produces byte-identical bodies after sort-keys + Decimal-string + UTC ISO normalisation), `routes/registry.post_promote` (delegates to RegistryRepository.request_promotion — no inlined semantics; emits AnomalyAlert on Ok), `JobQueue` (in-process v1; jobs persisted via CR-008 BacktestJobRepository slot; worker archives via BacktestResultRepository), `IdempotencyStore` (CR-008-backed; ttl 24h default). HTTP server is stdlib (wsgiref / http.server); spawned in a child process so HTTP crash doesn't propagate (REQ_NF_WEB_001 kill-the-webui regression test). Import-graph audit forbids reaching execution/ (mirrors REQ_F_PER_010). New design rules in §13.19: `REQ_SDD_WEB_001` (stdlib HTTP, child-process isolation), `REQ_SDD_WEB_002` (Bearer header + WebAuth + existing registry:token_invalid category), `REQ_SDD_WEB_003` (promote delegates; 401/409/500 HTTP mapping; AnomalyAlert on Ok), `REQ_SDD_WEB_004` (idempotency lookup short-circuits with byte-identical replay; persisted), `REQ_SDD_WEB_005` (JobQueue.submit + worker pattern; archive via BacktestResultRepository), `REQ_SDD_WEB_006` (import-graph audit for execution/), `REQ_SDD_WEB_007` (canonical JSON helpers; envelope outside the canonical body), `REQ_SDD_WEB_008` (config/webui.yaml — 10th YAML; absent file fails fast because TLS paths are deployment-specific). SRS-level REQs covered: REQ_F_WEB_001..010, REQ_NF_WEB_001..002, REQ_SDS_WEB_001..004. SDD gate to Test Plan reopens for the web-UI cascade only. |
| 2026-05-15 | Laurent Fazio  | wiki against `ae6dc93` | Re-approved (CR-005 Phase 3 — full Phase-5 cascade, algorithmic core: §11.15 added — `portfolio_manager/` pseudo-code: `RebalanceProposal` + `Cadence` Literal; `Rebalancer.propose` (alphabetical AllocationBucket.value sort for determinism; |drift| <= band is in-band → skip); `SectorRotatorFacade.propose` (no-op when empty; one TradeProposal per instrument in each rebalancing sector); `TaxHarvesterFacade.propose` (silently drops stale suggestions for non-held instruments); `attribution_decomposition` (AttributionDecomposition with by_strategy / by_sector / by_class / by_region; each scope sums to NAV ± 1e-9 — invariant enforced at construction). Read-only over Portfolio. Config: 15th YAML `config/portfolio_manager.yaml` (REQ_SDS_CFG_001 amended). Phase-6 wiring (strategies → portfolio_manager → risk in Backtest.assemble + main.py) is REQ_F_PMG_008's deferred work. New design rules in §13.25: `REQ_SDD_PMG_001` (Rebalancer determinism + non-strict band comparison + direction semantics), `REQ_SDD_PMG_002` (TaxHarvesterFacade stale-drop + SELL proposal shape — no touching tax/harvest internals), `REQ_SDD_PMG_003` (SectorRotatorFacade empty no-op + per-instrument proposal emission), `REQ_SDD_PMG_004` (AttributionDecomposition sum-to-NAV invariant + scope-key shapes). SRS-level REQs covered: REQ_F_PMG_001..008, REQ_SDS_PMG_001..002. SDD gate to Test Plan reopens for the portfolio-management cascade only. |
| 2026-05-15 | Laurent Fazio  | wiki against `1936020` | Re-approved (CR-011 Phase 3 — full Phase-5 cascade: §11.14 added — `wealth_ops/fx_hedger/` pseudo-code: `FXForward` frozen dataclass + `HedgeProposal` + `FXForwardState` StrEnum + `FXHedger.propose_hedges` (deterministic by sorted Currency.value; strict-above-threshold) + pure `compute_fx_exposure` (omits zero-share; caller marks to base) + `FXHedgeLedger` (single mutable element; append-only with open/close/mark; closing non-existent or already-closed id surfaces categorised Err) + `mark(forward, current_fx_rate)` pure formula + `realized_pnl_gross() / _after_tax()` accessors (REQ_F_FXH_006 — losses pass through pre-tax). v1 in-memory; CR-008's `FXHedgeLedgerRepository` slot for Phase-6 follow-up (`0005_fxh.sql` migration; row shape designed for 1:1 mapping). New design rules in §13.24: `REQ_SDD_FXH_001` (FXForward invariants — currency != base; entry_fx_rate > 0; CLOSED requires exit_fx_rate + closed_at), `REQ_SDD_FXH_002` (proposal ordering by Currency.value; strict > threshold), `REQ_SDD_FXH_003` (compute_fx_exposure pure; caller marks to base), `REQ_SDD_FXH_004` (open/close mutation cursor; monotonic ids; categorised Err on already-closed / not-found), `REQ_SDD_FXH_005` (mark formula deterministic; losses pass through pre-tax). SRS-level REQs covered: REQ_F_FXH_001..006, REQ_NF_FXH_001, REQ_SDS_FXH_001..002. SDD gate to Test Plan reopens for the FX-hedger cascade only. |
| 2026-05-15 | Laurent Fazio  | wiki against `2772a3b` | Re-approved (CR-015 Phase 3 — full Phase-5 cascade: §11.13 added — Trade Rationale Audit Trail pseudo-code: `TradeRationale` frozen dataclass with REQ_F_RAT_002 fields + non-empty trade_id/strategy_id invariants; `BacktestResult.rationales: tuple[TradeRationale, ...] = ()` (defaults to empty for backwards compat; when non-empty, `len(rationales) == len(trades)`); `Analytics.rationale_for(result, trade_id) -> Option[TradeRationale]` public read surface. Risk engine's `risk_approval` mapping uses the closed gate-name vocabulary `{tax_gate, kill_switch, risk_per_trade, stop_loss, class_cap, correlation, regime, cross_account_concentration}` with the conventional `<metric>=...; threshold=...; verdict=...` format. CR-008's `TradeRationaleRepository` slot is the Phase-6 live-mode store via `0003_rationale.sql`. New design rules in §13.23: `REQ_SDD_RAT_001` (frozen + hashable + Mapping `risk_approval`; non-empty trade_id/strategy_id), `REQ_SDD_RAT_002` (closed gate-name vocabulary; SDD amendment required to extend), `REQ_SDD_RAT_003` (BacktestResult default empty; length check when non-empty; O(n) analytics lookup is sufficient for v1). SRS-level REQs covered: REQ_F_RAT_001..005, REQ_SDS_RAT_001. SDD gate to Test Plan reopens for the rationale cascade only. |
| 2026-05-15 | Laurent Fazio  | wiki against `c13bfab` | Re-approved (CR-014 Phase 3 — full Phase-5 cascade: §11.12 added — `data/fundamentals/` pseudo-code: `FundamentalsConfig` (frozen, max_age_days >= 1 invariant; default 547 ≈ 18 months); `CSVFundamentalsProvider` (loads + validates + freezes snapshot at construction; `fundamentals()` only — `bars` / `latest` / `dividends` return `data:not_supported:csv_only` so mis-wired callers fail fast; `refresh()` is the only mutation hook); `CompositeFundamentalsProvider` (tries delegates in registration order; first Ok wins; if all fail, returns LAST Err so the operator sees the most-specific reason; empty composite ⇒ `data:not_supported:composite_empty`). CSV schema enforced at construction — stdlib `csv.DictReader` + header validation + `Decimal(value.strip())` for numerics + `date.fromisoformat` for as_of_date. Stale rows aggregated into one `_CsvLoadError`. Persistence joins via CR-008's `FundamentalsRepository` slot in a follow-up. New design rules in §13.22: `REQ_SDD_FND_001` (schema + Decimal boundary + abort on any bad row), `REQ_SDD_FND_002` (staleness check + aggregated error + injectable `today`), `REQ_SDD_FND_003` (composite ordering + first-Ok / last-Err + empty-composite Err category). SRS-level REQs covered: REQ_F_FND_001..005, REQ_NF_FND_001, REQ_SDS_FND_001. SDD gate to Test Plan reopens for the fundamentals cascade only. |
| 2026-05-15 | Laurent Fazio  | wiki against `752f691` [chronologically follows the CR-002 Phase 3 row below — committed after `8b78c4a` / `222c83c`]     | Re-approved (CR-013 Phase 3 — full Phase-5 cascade: §11.11 added — `regime/` pseudo-code: `RegimeConfig` (frozen, ma_short < ma_long invariant, vol percentile ordering invariant), `RegimeDetector.evaluate(bars)` (pure function over bars + config; public `RULE_ORDER` constant for tie-break observability; `Err("regime:insufficient_bars:...")` on degenerate input), `TransitionTracker` (single mutable cursor `(_current, _candidate, _candidate_count)`; seeds on first observation; resets on stable matches; advances `_current` only after `confirmation_periods` consecutive same-regime observations), `BarSource` Protocol + `SyntheticEUComposite` default (derives composite from screener output — no extra data dep). Wiring: main loop calls detector then tracker after market-data ingestion; `Some(event)` → `safety.SafetyLayer.raise_trigger` with `category=STRATEGY` / `severity="DEGRADE"` / `code="regime_transition"`; the trigger's snapshot_id flows through CR-008's KillSwitchSnapshotRepository (or legacy FileSnapshotSink behind the toggle). Persistence: `TransitionRepository` slot + migration `0002_regime.sql` (transitions table with account_id + at primary key). Restart rehydration: `TransitionTracker.from_persistence(repo)` seeds `_current` from the latest persisted transition. New design rules in §13.21: `REQ_SDD_RGM_001` (public RULE_ORDER constant), `REQ_SDD_RGM_002` (insufficient-bars Err + default fall-through + determinism), `REQ_SDD_RGM_003` (TransitionTracker state machine semantics), `REQ_SDD_RGM_004` (trigger goes through SafetyLayer.raise_trigger — never set_state directly per REQ_S_KS_002), `REQ_SDD_RGM_005` (TransitionRepository persistence schema + startup rehydration). SRS-level REQs covered: REQ_F_RGM_001..006, REQ_NF_RGM_001, REQ_SDS_RGM_001..002. SDD gate to Test Plan reopens for the regime cascade only. |
| 2026-05-15 | Laurent Fazio  | wiki against `222c83c`     | Re-approved (CR-002 Phase 3 — design-only, code Phase 6: §11.10 added — `strategy_lab/quant/` pseudo-code: `Hypothesis` frozen dataclass + `HypothesisState` StrEnum + `HypothesisResult`; `HypothesisValidator.validate(h)` with the five gates in strict order (structural → bounds → falsifiable → metric_alignment → dataset_sanity) and first-fail short-circuit; `HypothesisLibrary` over CR-008 HypothesisRepository (store rejects non-PENDING + duplicate ids; transition rejects revert-to-PENDING; reads sorted by created_at ASC); `HypothesisRunner.run` orchestrates validator → backtester → evaluator → state transition + CR-001 AnomalyAlert on rejection; `overfitting` pure functions (parameter_to_data_ratio with Decimal('Infinity') for degenerate inputs, adjusted_sharpe via Decimal.sqrt, Pearson IC across metric vector); `StrategyMetrics` extension (n_params, n_train_periods, information_coefficient); `ImprovementReport.hypothesis_ids` tuple. New design rules in §13.20: `REQ_SDD_QNT_001` (frozen dataclass + StrEnum + Decimal discipline), `REQ_SDD_QNT_002` (strict five-gate ordering + deterministic outcomes + frozen metric_vocabulary), `REQ_SDD_QNT_003` (library state machine constraints + deterministic SQL ordering), `REQ_SDD_QNT_004` (runner orchestration + offline-only + CR-001 alert wiring), `REQ_SDD_QNT_005` (overfitting helpers pure + Decimal('Infinity') degeneracy + Decimal.sqrt for adjusted Sharpe), `REQ_SDD_QNT_006` (optimizer gate ordering — existing MTO checks first, then quant gates, then adjusted Sharpe substituted into the score; REQ_F_MTO_003 weights unchanged), `REQ_SDD_QNT_007` (RegistryRepository.request_promotion rejects empty hypothesis_ids with new registry:no_hypothesis_link Err category; traceability --check warns on missing link), `REQ_SDD_QNT_008` (config/quant.yaml — 11th YAML; absent ⇒ defaults; metric_vocabulary minimum set). SRS-level REQs covered: REQ_F_QNT_001..006, REQ_NF_QNT_001..002, REQ_SDS_QNT_001..004. SDD gate to Test Plan reopens for the quant-hypothesis cascade only. |
| 2026-05-17 | Laurent Fazio  | wiki against `5015ef0`     | Re-approved (CR-016 Phase 3 — MVP Hardening: §11.18 added — `analytics/report.py` + `trading_system/cli.py` pseudo-code. `write_report` entry refuses to overwrite an existing populated directory (`webui:report_dir_exists:<path>` Err); writes the five-file artefact set (trades.csv + equity-curve.html + equity-curve.png + summary.json + manifest.json) under `var/reports/<utc-iso-timestamp>/`. `render_trades_csv` is pure with the documented 9-column header (`at, instrument_id, side, quantity, price, fees, gross_pnl, net_pnl, strategy_id`), `(at, instrument_id)`-sorted rows, ISO-8601 datetimes + Decimal-as-TEXT. `render_equity_png` uses matplotlib at fixed `figsize=(10, 4) dpi=100` for determinism; `render_equity_html` base64-embeds the PNG (no JS dependencies). `manifest.json` carries the closed 7-key shape (`config_hash` / `seed` / `start_at` / `end_at` / `data_provider` / `report_schema_version=\"1\"` / `png_sha256`) serialised via `notifications.canonical.canonical_json_line` for byte-identical replay. `cli.main(argv)` argparse dispatcher registers three subcommands (`backtest` / `record-data` / `validate-config`); each handler is `(Namespace) -> int` so tests drive without subprocess gymnastics; handlers SHALL NOT call `sys.exit` directly. New design rules in §13.28: `REQ_SDD_RPT_001` (overwrite protection + atomic `os.replace` pattern), `REQ_SDD_RPT_002` (CSV sort + header + Decimal-as-TEXT + empty-trades header-only), `REQ_SDD_RPT_003` (manifest 7-key shape + canonical-JSON serialiser), `REQ_SDD_CLI_001` (handler returns int, no sys.exit), `REQ_SDD_CLI_002` (`[project.scripts]` registration + AST audit forbidding execution/safety/risk/strategy_lab imports). SRS REQs covered: REQ_F_RPT_001..003, REQ_NF_RPT_001, REQ_O_004, REQ_SDS_RPT_001..002, REQ_SDS_CLI_001..002. SDD gate to Test Plan reopens for the MVP-Hardening cascade only. |
| 2026-05-17 | Laurent Fazio  | wiki against `9dbb1fe`     | Re-approved (CR-017 Phase 3 — FastAPI webapp + container: §11.19 added — `trading_system/webapp/` + `Dockerfile` + `compose.yaml` pseudo-code. FastAPI app factory `create_app(config) -> FastAPI` wires routers/static/templates/lifespan/auth dependencies; API routers under `routers/api/*` return `Response(content=model.to_canonical_bytes(), media_type="application/json")` so REQ_NF_FAS_001 byte-identical replay holds; HTMX view routers under `routers/views/*` return `HTMLResponse` from Jinja2 templates with `extends "base.html"` chrome + per-page `{% block content %}` + `hx-get/hx-post/hx-sse` interactivity; SSE `/events/live-state` via `sse-starlette` emits canonical-JSON events with monotonic `as_of` event ids for HTMX `hx-sse` resume-after-disconnect. `CanonicalModel` Pydantic v2 base configures `json_encoders={Decimal: str, datetime: lambda v: v.isoformat()}` + `to_canonical_bytes()` helper applying `model_dump_json(sort_keys=True)`. `InProcessJobQueue` runs jobs in a `ProcessPoolExecutor` opened in `lifespan` — child-process isolation preserves REQ_NF_WEB_001; jobs persist through `BacktestResultRepository.queue_pending` BEFORE the executor accepts the future so worker crash ⇒ resumable. Multi-stage `Dockerfile` on `python:3.12-slim-bookworm@${BASE_DIGEST}` with `ARG BASE_DIGEST` pinning both builder + runtime stages; builder produces wheels into `/wheels` with `--require-hashes` against `requirements.lock`; runtime stage `useradd --uid 10001 trading` + `USER trading` + `EXPOSE 8000` + `HEALTHCHECK` on `/health` + `ENTRYPOINT ["uvicorn"]`; `apt-get clean` + `rm -rf /var/lib/apt/lists/*` after every `apt-get install`. `compose.yaml` defines `webapp` service + `trading-data` named volume mounted at `/data` + `./config:/config:ro` bind. New design rules in §13.29: `REQ_SDD_FAS_001` (import-graph audit forbidding `execution/safety/risk/strategy_lab/data` imports), `REQ_SDD_FAS_002` (CanonicalModel + `model_dump_json(sort_keys=True)` byte-identical replay + serialisation determinism test), `REQ_SDD_FAS_003` (bundled `htmx.min.js` + `htmx-sse.min.js` under `static/`; structural test rejects `node_modules` / `package.json` / `vite.config` / `webpack.config` / `tsconfig.json`), `REQ_SDD_FAS_004` (auth dependencies — Bearer + HTTP-only Secure SameSite=Strict cookie session; HMAC-SHA256 cookie payload; raw operator tokens never persisted), `REQ_SDD_FAS_005` (InProcessJobQueue ProcessPoolExecutor + queue_pending before executor accepts), `REQ_SDD_FAS_006` (OpenAPI schema-stability test against checked-in snapshot; regen via explicit tool invocation), `REQ_SDD_FAS_007` (Dockerfile ARG BASE_DIGEST + non-root + HEALTHCHECK + pip `--require-hashes` + CI digest-stability assertion). SRS REQs covered: REQ_F_FAS_001..007, REQ_NF_FAS_001..002, REQ_SDS_FAS_001..004. SDD gate to Test Plan reopens for the FastAPI + container cascade only — all prior groups remain at their previously-approved revisions. |
| 2026-05-16 | Laurent Fazio  | wiki against `3e901db`     | Re-approved (CR-012 Phase 3 — design-only, code Phase 6: §11.17 added — `institutional/hedge_overlay/` pseudo-code: `OverlayPolicy` frozen dataclass with hard ≤ 10% `max_overlay_pct` ceiling (REQ_F_CAP_011) + bounded `target_beta` / `target_vol` / `beta_band` / `hedge_ratio` invariants; `OverlayPositionState` StrEnum (`OPEN | CLOSED`); `IndexFuturePosition` frozen row with OPEN-vs-CLOSED-field invariants + positive `entry_index_level`; `OverlayProposal` frozen row; pure `compute_portfolio_beta` with categorised `hov:insufficient_history:<observed>/<required>` / `hov:degenerate_benchmark` Errs; pure `HedgeOverlay.size` with **phase gate first** (sub-Phase-6 returns `Ok(())` before reading other inputs); `OverlayLedger` append-only with `open` / `close` / `mark` / `carry_cost` / `realized_pnl_gross` / `realized_pnl_after_tax`; deterministic mark formula `notional × (current/entry - 1)`; deterministic carry formula `notional × carry_pct × days/365`; tax accessors mirror CR-011's `_after_tax` (gain × 0.70; loss pass-through per REQ_C_TAX_001). New design rules in §13.27 (defined in §11.17): `REQ_SDD_HOV_001` (import-graph audit — no `risk` / `execution` / `safety` / `strategy_lab` / `accounts` / `notifications` / `webui` / `backtesting.monte_carlo`), `REQ_SDD_HOV_002` (phase gate first; property-test phases 1..5 always Ok(()); cap-clamp byte-exact example), `REQ_SDD_HOV_003` (`compute_portfolio_beta` purity + `window >= 2` invariant + replay determinism), `REQ_SDD_HOV_004` (mark + carry formulas Decimal-exact; `_after_tax` losses pass through). SRS-level REQs covered: REQ_F_HOV_001..005, REQ_NF_HOV_001, REQ_SDS_HOV_001..002. SDD gate to Test Plan reopens for the hedge-overlay cascade only. |
| 2026-05-16 | Laurent Fazio  | wiki against `958e63c`     | Re-approved (CR-007 Phase 3 — design-only, code Phase 6/7: §11.16 added — `backtesting/monte_carlo/` pseudo-code: `MCConfig` frozen dataclass with `RNGSeed` NewType + `n_paths ∈ [100, 100_000]` invariant + `mc:config_mismatch:<field>` generator/field cross-check + `GBMParams` (sigma >= 0); `MCGenerator` Protocol single-method surface (`generate(historical_bars, *, seed, n_steps) -> Result`); closed v1 generator set — `BlockBootstrapGenerator` (i.i.d. fixed-length-block resampling), `GBMGenerator` (closed-form one-step Normal transition), `RegimeStitchedGenerator` (per-regime sub-blocks using CR-013 detector labels); `MonteCarloRunner` (per-path seeding via `seed_for_path(seed, i) = sha256(seed||i)[:8]`; composes injected `backtest_factory`; never modifies engine.py); `MonteCarloResult` frozen with closed quintile keyset `{0.05, 0.25, 0.50, 0.75, 0.95}` + monotonicity invariant — `mc:percentile_invariant:<field>:<reason>` panic on violation; categorised `MonteCarloError` set. Meta-loop hook in `strategy_lab/loop_controller.py` rejects candidates whose 5th-percentile drawdown exceeds the phase-floor cap. CR-008 archive slot `MonteCarloResultRepository` keyed on `(strategy_sha, config_hash, seed, n_paths)`; `backtesting.mc_archive: memory | persistence` toggle. New design rules in §13.26: `REQ_SDD_MCS_001` (import-graph audit — no `risk` / `execution` / `safety` / `strategy_lab` / etc), `REQ_SDD_MCS_002` (no `engine.py` redeclaration; backtest_factory injection + grep audit), `REQ_SDD_MCS_003` (per-path seed formula `sha256(seed||index)[:8]`; per-path `random.Random` + no other RNG source; determinism test), `REQ_SDD_MCS_004` (`mc:percentile_invariant:<field>:<reason>` panic on key-set or monotonicity violation), `REQ_SDD_MCS_005` (`MCConfig.__post_init__` closed validator set + `mc:config_mismatch:<field>` Err categories), `REQ_SDD_MCS_006` (`MonteCarloResultRepository` archive key + canonical-JSON `config_hash` matching `BacktestResultRepository` pattern). SRS-level REQs covered: REQ_F_MCS_001..006, REQ_NF_MCS_001, REQ_SDS_MCS_001..004. SDD gate to Test Plan reopens for the Monte-Carlo cascade only. |
| 2026-05-18 | Laurent Fazio  | wiki against `32bf641`     | Re-approved (CR-018 Phase 3 — WhatsApp → Slack: §11.8 pseudo-code swap. `channels/whatsapp.py` block replaced with `channels/slack.py` — `SlackNotificationChannel(webhook_url_env)` constructor takes the env-var name for the Slack incoming-webhook URL (default `TRADING_BOT_SLACK_WEBHOOK_URL`); the URL is read lazily so it never appears in logs (REQ_NF_NOT_003 / REQ_SDD_NOT_007 invariants preserved). Per-payload Block Kit layouts will be locked in the implementation slice (CR-001 Phase B) — same determinism contract as the canonical-JSON body. REQ_SDD_NOT_007 text amendment: drops the WhatsApp-specific `phone_id` / `recipients` fields; Slack channel takes a single env-var name. REQ_SDD_NOT_001..006 + REQ_SDD_NOT_008 unchanged. SDD gate to Test Plan reopens for the CR-018 amendment only — all prior groups remain at their previously-approved revisions. |
| 2026-05-22 | Laurent Fazio  | wiki against the CR-019 SDS commit | Re-approved (CR-019 Phase 3 — operator-grade webapp + paper-trading runtime: §11.20 added with pseudo-code for the HTMX-fragment Protocol (REQ_SDD_WEB2_001 — every view route accepts `fragment: bool = False`), the onboarding wizard 3-step state machine with `wizard-state` signed cookie (REQ_SDD_WEB2_002), the `PaperTradingSession` + `PaperTradingRuntime` + `RuntimeRegistry` class layout composing `LocalBrokerAdapter` + `YFinanceMarketDataProvider` + `Backtest` engine + CR-008 `PortfolioRepository` (REQ_SDD_WEB2_003), the yfinance graceful-degradation path emitting `KillSwitchEvent(severity="DEGRADE")` + cached-only banner (REQ_SDD_WEB2_004), session resume on `default_app()` boot via `RuntimeRegistry.resume_from_persistence()` reading `paper-*`-prefixed account_ids (REQ_SDD_WEB2_005), the WCAG 2.1 contrast-ratio audit at `tests/webapp/test_accessibility.py` with closed `AUDITED_PAIRS` dict (REQ_SDD_WEB2_006), the 30-LOC inline JS focus-trap helper mounted on `htmx:afterSwap` for `role="dialog"` fragments (REQ_SDD_WEB2_007), the `prefers-reduced-motion` CSS block + `hx-trigger="sse:live-state"` swap from polling under the `Sec-CH-Prefers-Reduced-Motion` client hint (REQ_SDD_WEB2_008), the `aria-label`-on-every-badge audit (REQ_SDD_WEB2_009), and the `InboxChannel` ring-buffer at `app.state.notification_inbox: deque[maxlen=100]` populated through the CR-001 fanout side-channel (REQ_SDD_WEB2_010). New design rules in §13.30 — `REQ_SDD_WEB2_001..010` codify the discipline; every rule cites its SRS / SDS anchor. SRS REQs covered: REQ_F_WEB2_001..010, REQ_NF_WEB2_001..005, REQ_F_PAP_001..005, REQ_SDS_WEB2_001..004. SDD gate to Test Plan reopens for the CR-019 cascade only — all prior groups remain at their previously-approved revisions. |
| 2026-05-23 | Laurent Fazio  | wiki against the CR-021/CR-022 SDS commit | Re-approved (CR-021 + CR-022 Phase 3): §3.5 pseudo-code amended in-place. `YFinanceCache.get_bars` now documents the two-pass lookup (exact-key fast path; envelope-scan fallback parsing each filename via the `parse_filename_window` helper; widest envelope wins; corrupted files skipped). `YFinanceMarketDataProvider` documents the new `fetch_live_bars(...)` method — bypass-cache fetch consumed by the paper-trading bar source; falls back to the CR-021 envelope cache on network failure or `allow_network=False`. New design rules in §13.13: `REQ_SDD_DAT_014` (two-pass lookup semantics), `REQ_NF_DAT_004` (sliced read byte-equal to an exact-key recorder run), `REQ_SDD_DAT_015` (`fetch_live_bars` bypass + graceful-degradation contract). SRS REQs covered: REQ_F_DAT_005 (CR-021 amendment), REQ_F_PAP_010 (CR-022). SDD gate to Test Plan reopens for the CR-021/CR-022 cascade only — all prior groups remain at their previously-approved revisions. |
| 2026-05-22 | Laurent Fazio  | wiki against the CR-020 SDS commit | Re-approved (CR-020 amendment — matplotlib → Plotly + Kaleido): §11.18 pseudo-code amended in-place (the `render_equity_png` + `render_equity_html` helpers now route through `plotly.graph_objects.Figure.to_image(format="png", ...)` for the static PNG and `Figure.to_html(full_html=True, include_plotlyjs="inline")` for the interactive HTML — no CDN reference; the no-Node invariant preserved). New `render_equity_comparison_html(curves)` helper overlays two equity curves on a single Plotly figure with a legend toggle for the CR-019 backtest "compare two runs" panel. §13.28 gains a new design rule `REQ_SDD_RPT_004` codifying the Plotly + Kaleido pipeline: deterministic 1000 × 400 PNG dims, inlined Plotly JS in the HTML, and the swapped `analytics/report.py` import set (matplotlib → plotly + kaleido). The five-file bundle shape is unchanged. SDD gate to Test Plan reopens for the CR-020 amendment only — all prior groups remain at their previously-approved revisions. |
| 2026-05-26 | Laurent Fazio  | wiki against the CR-024 SDD commit | Re-approved (CR-024 Phase 3 — operator-token rotation + lifecycle). §13.17 Multi-account orchestration gains a new sub-section "CR-024 — Operator-token lifecycle" with five new SDD-level REQs: `REQ_SDD_TOK_001` (four-segment token format `<iso_timestamp>:<account_id>:<jti>:<hex_signature>` + legacy three-segment grandfathered); `REQ_SDD_TOK_002` (O(1) TokenRevocationList; revocation check BEFORE TTL check; new categorised `registry:token_revoked` error code); `REQ_SDD_TOK_003` (multi-secret evaluation order — try `secret` then `previous_secret`; `issue()` always signs with `secret`; `rotate_secret()` atomically flips the pair); `REQ_SDD_TOK_004` (`seconds_until_expiry` returns Option[int]; dashboard warns below configurable threshold; accessor SHALL NOT log a SECURITY entry); `REQ_SDD_TOK_005` (`trading-bot issue-token` CLI: env-var secret only — no `--secret` argv flag; emits SECURITY log on success). SRS REQs covered: REQ_F_TOK_001..005 + REQ_NF_TOK_001. SDS REQ covered: §3.23 amendment. No existing SDD-level REQ ids renumbered. SDD gate to Test Plan reopens for the CR-024 cascade only — all prior groups remain at their previously-approved revisions. |
| 2026-05-26 | Laurent Fazio  | wiki against the CR-019 step 2 SDS commit | Re-approved (CR-019 step 2 Phase 3 — broker-agnostic live-trading SDD). §13.31 added — Live-trading runtime with seven new SDD-level REQs: REQ_SDD_LIV_001 (LiveTradingRuntime satisfies same external contract as PaperTradingRuntime — `tick_once` / `stop` / `is_alive` / `is_degraded`; only differences are concrete adapter + pre-submit persistence + per-account KS consult); REQ_SDD_LIV_002 (no concrete-broker import — only the Protocol; structural audit extended); REQ_SDD_LIV_003 (strict submit ordering: KS check → record_submit_intent → broker.submit → record_submitted/record_rejected; crash between steps 2-4 leaves `status="pending"` for operator reconciliation); REQ_SDD_LIV_004 (`trading-bot live-preflight` six gates in order + JSON artefact via canonical serialiser for byte-identical replay; dashboard chip status function of preflight outcome + staleness + selector); REQ_SDD_LIV_005 (four FastAPI live-mode routes gated by require_account_token; household claim REJECTED on all four; every authorised action emits LogCategory.SECURITY with token_hash only); REQ_SDD_LIV_006 (LiveOrderRepository CR-008-shape with distinct pre-submit and post-submit transactions; closed Err category set; migration forward-only); REQ_SDD_LIV_007 (TC_LIV_REPLAY drives _RecordingBrokerAdapter mock with pinned response sequence; byte-identical rows modulo corr_id column). SRS REQs covered: REQ_F_LIV_001..008 + REQ_NF_LIV_001. SDS REQs covered: §3.40 + §3.41 + §3.42 + §3.22 amendment. No existing SDD-level REQ ids renumbered. SDD gate to Test Plan reopens for the CR-019 step 2 broker-agnostic cascade only — all prior groups remain at their previously-approved revisions. |
| 2026-05-30 | Laurent Fazio  | wiki against the CR-025 SDS commit | Re-approved (CR-025 Phase 3 — paper trading as a PaperBrokerAdapter SDD). §13.32 added with five new SDD-level REQs: REQ_SDD_PAP_001 (PaperBrokerAdapter dataclass shape; no credential field); REQ_SDD_PAP_002 (submit() reads `market_data.latest(order.instrument)`, computes fill price with the configured slippage + fee models, returns `Ok(OrderId(paper-<uuid>))` or categorised `broker:no_market_data` Err); REQ_SDD_PAP_003 (account_state() computed from in-process tracker + current `market_data.latest` reads for unrealized); REQ_SDD_PAP_004 (`config/system.yaml.broker.adapter: paper` validation; documented pairing with `data.provider: yfinance`); REQ_SDD_PAP_005 (preflight broker_selector + broker_authenticate gates accept `"paper"`; dashboard `live` chip enablement rule unchanged — `"paper"` satisfies the `!= "local"` predicate). SRS REQs covered: REQ_F_PAP_011..014. SDS REQs covered: §3.4 amendment. No existing SDD-level REQ ids renumbered. SDD gate to Test Plan reopens for the CR-025 cascade only — all prior groups remain at their previously-approved revisions. |
| 2026-05-30 | Laurent Fazio  | wiki against the CR-026 SDS commit | Re-approved (CR-026 Phase 3 — multi-instrument paper-trading runtime SDD). §13.33 added with five new SDD-level REQs: REQ_SDD_PAP_006 (PaperTradingRuntime constructor accepts `universe_id: str` resolved through UniverseLoader; legacy `instrument` parameter retained for backwards-compat — constructs a degenerate single-instrument universe; universe stored as frozen lex-sorted tuple); REQ_SDD_PAP_007 (per tick, runtime constructs `MarketState(universe=self.universe.stocks, …)`; strategy's TradeProposal tuple may target ANY instrument; per-proposal broker.submit fan-out in lex-sorted order for replay determinism); REQ_SDD_PAP_008 (MultiInstrumentBarSource.poll() iterates lex-sorted universe; partial fan-out returns Ok(subset) — `Err("data:no_bars")` only when EVERY symbol fails; returned mapping iterates in lex-sorted symbol order); REQ_SDD_PAP_009 (PaperStateResponse gains `per_instrument: tuple[InstrumentRow, …]` — symbol/last_close/day_change_pct/has_open_position/sparkline; sorted by symbol lex-order; latest_bar carries the pinned instrument's bar; canonical JSON byte-determinism preserved); REQ_SDD_PAP_010 (dashboard renders per_instrument as a tabular grid below the index chart; each row has hx-get="?fragment=1&pin=<symbol>" click handler; server reads `?pin=<symbol>` defaulting to first symbol in lex order). SRS REQs covered: REQ_F_PAP_015..018. SDS REQs covered: §3.39 + §3.39c amendments. No existing SDD-level REQ ids renumbered. SDD gate to Test Plan reopens for the CR-026 cascade only — all prior groups remain at their previously-approved revisions. |
| 2026-05-30 | Laurent Fazio  | wiki against the CR-027 SDS commit | Re-approved (CR-027 Phase 3 — operator hypothesis-filing webapp surface SDD). §13.20 Quant hypothesis layer gains a new "CR-027 — Operator hypothesis-filing webapp surface" sub-section with four new SDD-level REQs: REQ_SDD_QNT_009 (`GET /strategies/hypotheses` view + `templates/hypotheses.html` with three sections — form / PENDING-REJECTED table / VALIDATED table; HTMX-only form submit; no JavaScript beyond HTMX); REQ_SDD_QNT_010 (`POST /api/hypotheses` — operator-token-gated, household-claim REJECTED with `registry:household_claim_rejected`; server-assigned id `hyp-<utc-iso>` + state=PENDING + created_at; 5-gate Validator inline; 201 with canonical-JSON on Ok, 400 with categorised `hypothesis:*` Err on rejection; LogCategory.SECURITY audit on success per CR-024 shape); REQ_SDD_QNT_011 (`GET /api/hypotheses` — paginated per-account; per_page default 25 cap 100; canonical-JSON byte-determinism preserved); REQ_SDD_QNT_012 (`GET /api/strategies/{strategy_id}/hypotheses` — returns ImprovementReport.hypothesis_ids; empty tuple for hand-curated strategies is the documented "no lineage" signal). SRS REQs covered: REQ_F_QNT_007..010. SDS REQs covered: §3.26 amendment. No existing SDD-level REQ ids renumbered. SDD gate to Test Plan reopens for the CR-027 cascade only — all prior groups remain at their previously-approved revisions. |
| 2026-05-30 | Laurent Fazio  | wiki against the CR-028 SDS commit | Re-approved (CR-028 Phase 3 — technical-indicator library SDD). §13.34 added with five new SDD-level REQs: REQ_SDD_IND_001 (`trading_system/quant/indicators/` standalone package; module-level `def` functions {sma, rsi, atr, obv, adx}; structural audit allow-lists imports from any layer); REQ_SDD_IND_002 (`tuple[Decimal | None, ...]` return type with output length equal to input length; SMA `None` at indices 0..n-2; RSI/ATR/ADX `None` at 0..n-1 after Wilder warm-up consumes n observations; OBV cumulative from index 0; float operands raise TypeError at the boundary); REQ_SDD_IND_003 (Wilder smoothing recurrence: seed = simple average of first n; subsequent `((n-1) × prev + current) / n` Decimal division; RSI handles `avg_loss == 0` with `Decimal("Infinity")` ⇒ RSI=100; ATR's true-range max formula; ADX's +DI/-DI/DX computation pipeline); REQ_SDD_IND_004 (`VolatilityIndexProvider` @runtime_checkable Protocol at `data/volatility_index.py`; YFinanceVolatilityIndexProvider @dataclass(slots=True) with built-in `^VIX`/`^VSTOXX` symbol registry; unknown symbol Errs with `volatility_index:unknown_symbol:<symbol>`); REQ_SDD_IND_005 (determinism conformance: tuple-equality across two same-process invocations AND across two pytest subprocess invocations to catch hidden module-level state). SRS REQs covered: REQ_F_IND_001..006 + REQ_NF_IND_001. SDS REQs covered: §3.43 amendment. No existing SDD-level REQ ids renumbered. SDD gate to Test Plan reopens for the CR-028 cascade only — all prior groups remain at their previously-approved revisions. |
| 2026-05-30 | Laurent Fazio  | wiki against the CR-029 SDS commit | Re-approved (CR-029 Phase 3 — multi-instrument bar persistence SDD). §13.35 added with five new SDD-level REQs: REQ_SDD_PER_010 (0009_instrument_bars.sql migration audit — `(account_id, instrument_id, bar_at)` PK + `idx_instrument_bars_by_account_at` for the cross-symbol slice query; idempotent re-run via SHA-256 lock); REQ_SDD_PER_011 (`append_bars` wraps fan-out in single BEGIN IMMEDIATE/COMMIT transaction so 40-symbol writes are ONE COMMIT; duplicate-PK IntegrityError treated as idempotent because CR-021 cache produces byte-equal Decimals; closed Err category set `persistence:{integrity,locked,corrupt}:instrument_bars:*`); REQ_SDD_PER_012 (PaperTradingRuntime._apply_bar fan-out BEFORE the strategy-evaluate step; only when (a) repo slot is wired AND (b) bar source returned a Mapping[InstrumentId, Bar]; repo Err surfaces as paper:persist_bars but DOES NOT abort the tick — dashboard "saving disabled" banner appears); REQ_SDD_PER_013 (GET /api/accounts/{aid}/bars route — household-claim REJECTED; ?instrument=&start=&end= validation with categorised 400 Errs; canonical-JSON `{"bars": [...]}` byte-deterministic); REQ_SDD_PER_014 (replay determinism conformance — two runs against the same cached fixture produce tuple-equal sorted row lists; extends REQ_NF_DAT_001 from "cache is byte-identical" to "persistence trail is byte-identical too"). SRS REQs covered: REQ_F_PER_011..014. SDS REQs covered: §3.22 + §3.22b amendments. No existing SDD-level REQ ids renumbered. SDD gate to Test Plan reopens for the CR-029 cascade only — all prior groups remain at their previously-approved revisions. |
| 2026-05-30 | Laurent Fazio  | wiki against the CR-023 SDS commit | Re-approved (CR-023 Phase 3 — overlap-tolerant cache fallback SDD). §13.13 adds REQ_SDD_DAT_016: `YFinanceCache.get_bars_overlap(key)` third-pass lookup — scans the symbol/timeframe directory for any cached file whose stored window INTERSECTS the requested `[start, end]` (not strictly envelopes); returns bars sliced to `max(file_start, key.start) <= bar.at <= min(file_end, key.end)`; widest-intersection wins, lex filename order breaks ties. Helper is fallback-only — `fetch_live_bars`'s network-failure path invokes it so paper-trading sessions surface the cached prefix when `file_end < now()` instead of treating partial coverage as a miss. Backtest replays unchanged — `Backtest.run()` keeps using the strict-envelope `bars()` path so REQ_NF_DAT_001 byte-equality holds. SRS REQs covered: REQ_F_PAP_002 amendment. SDS REQs covered: §3.3 yfinance description amendment. No existing SDD-level REQ ids renumbered. SDD gate to Test Plan reopens for the CR-023 cascade only — all prior groups remain at their previously-approved revisions. |
| 2026-05-31 | Laurent Fazio  | wiki against the CR-030 SDS commit | Re-approved (CR-030 Phase 3 — SRD margin trading SDD). §13.36 added with 10 new SDD-level REQs: REQ_SDD_SRD_001 (srd-eligible.yaml loaded once at boot + exposed as SRD_ELIGIBLE_INSTRUMENT_IDS frozenset); REQ_SDD_SRD_002 (OrderType.SRD_LONG/SRD_SHORT variants + Order.__post_init__ membership check after quantity/price validators); REQ_SDD_SRD_003 (SRDPosition frozen dataclass with __post_init__ invariants + last_business_day_of_month settlement_cycle helper honouring SRDSettlementCalendar.holidays); REQ_SDD_SRD_004 (Portfolio.srd_positions + apply_srd_open/close + mark covers both maps + equity_after_tax surfaces SRD unrealized PnL); REQ_SDD_SRD_005 (srd_coverage_gate computes equity-50% formula + Err threshold at 25% + DEGRADED warning at 30%); REQ_SDD_SRD_006 (SRDSettlementScheduler.tick(at) algorithm with atomic rollover + Err("srd:settlement_price_unavailable") on provider failure); REQ_SDD_SRD_007 (CRD-fee formula + rollover fee per config; both deductible from gross before tax); REQ_SDD_SRD_008 (tax engine integration via source="srd_settlement" row tag); REQ_SDD_SRD_009 (phase-cap accounting sums full SRD notional under AllocationBucket.STOCK — conservative v1 choice per REQ_F_SRD_008); REQ_SDD_SRD_010 (replay-determinism conformance — paired-tick + paired-BacktestResult both tuple-equal). SRS REQs covered: REQ_F_SRD_001..008, REQ_NF_SRD_001. SDS REQs covered: §3.44 + §3.45 + §3.4 amendment + §3.5 amendment. No existing SDD-level REQ ids renumbered. SDD gate to Test Plan reopens for the CR-030 cascade only — all prior groups remain at their previously-approved revisions. |
| 2026-05-31 | Laurent Fazio  | wiki against the CR-031 SDS commit | Re-approved (CR-031 Phase 3 — hard-floor MC gate per phase × regime SDD). §13.37 added with three new SDD-level REQs: REQ_SDD_MCS_007 (`MCDrawdownFloor` `@dataclass(frozen=True, slots=True)` at `trading_system/strategy_lab/mc_drawdown_floor.py`; `matrix: frozenset[tuple[Phase, MarketRegime, Decimal]]` + `default: Decimal`; constructors `.fixed(value)`, `.from_matrix(matrix, *, default)`, `.from_yaml(path)`; `floor_for(phase, regime)` pure-modulo-self; `__post_init__` rejects negative defaults and negative matrix entries); REQ_SDD_MCS_008 (`LoopController` gains `phase: Phase | None` + `regime: MarketRegime | None` optional fields; `mc_drawdown_floor` widened to `Decimal | MCDrawdownFloor | None`; isinstance dispatch routes matrix vs legacy path; default-context sentinels Phase 1 + SIDEWAYS when matrix is wired but context unset); REQ_SDD_MCS_009 (every matrix-path rejection emits `LogCategory.IMPROVEMENT_REPORT` structured-log envelope with `{strategy_id, phase, regime, applied_floor, p5_drawdown, category}` payload — all Decimals via `str(...)` for canonical-decimal stability per REQ_NF_MCS_002; rejection category string remains `"mc:p5_drawdown_exceeds_phase_floor"` to preserve downstream consumer schema; legacy single-`Decimal` path skips the envelope for additive contract). SRS REQs covered: REQ_F_MCS_005 amendment + REQ_F_MCS_007 + REQ_NF_MCS_002. SDS REQs covered: §3.32 amendment + new §3.32b. No existing SDD-level REQ ids renumbered. SDD gate to Test Plan reopens for the CR-031 cascade only — all prior groups remain at their previously-approved revisions. |
| 2026-06-01 | Laurent Fazio  | wiki against the CR-032 SDS commit | Re-approved (CR-032 Phase 3 — operator settings surface SDD). §13.38 added with four new SDD-level REQs: REQ_SDD_SET_001 (view module at `webapp/routers/views/settings.py` carrying `GET /operator/settings` landing + `GET /operator/settings/notifications` form-render + six `POST /operator/settings/notifications/<section>` per-section save handlers; all gated by `require_account_token`; household-claim ACCEPTED because settings are household-scoped; view-tier import discipline preserves the CR-019 structural audit); REQ_SDD_SET_002 (atomic writer at `webapp/settings_writer.py` with `write_notifications_yaml(config_dir, cfg) -> Result[None, str]` using `ruamel.yaml.YAML(typ='rt')` for comment-preserving round-trip + write-tempfile-fsync-rename atomicity + categorised `webapp:settings:{io,invariant}:<details>` Err set + tempfile cleanup in `finally`); REQ_SDD_SET_003 (`app.state.reload_pending` frozen dataclass at `webapp/settings_state.py` carrying `modified_at` + `sections_changed: tuple[str, ...]` + `env_vars_referenced: tuple[str, ...]`; save handler replaces atomically; banner template lists each referenced env-var with a server-rendered `os.environ.get(name)` set/unset indicator; in-memory only — restart IS the reload); REQ_SDD_SET_004 (user-menu dropdown in `base.html` chrome carries Settings + Logout + About entries; Logout is no-op `<button>` + tooltip "logout requires clearing the browser cookie for this site"; About opens static modal with `TRADING_BOT_VERSION`; keyboard-navigable per REQ_NF_WEB2_003 — Tab/Shift+Tab/Escape focus trap; HTMX `hx-swap-oob` so menu state survives partial-page updates). SRS REQs covered: REQ_F_SET_001..005, REQ_NF_SET_001. SDS REQs covered: §3.46. No existing SDD-level REQ ids renumbered. SDD gate to Test Plan reopens for the CR-032 cascade only — all prior groups remain at their previously-approved revisions. |
