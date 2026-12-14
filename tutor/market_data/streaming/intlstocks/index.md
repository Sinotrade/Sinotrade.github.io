US Securities works the same way as for Taiwan stocks. It is only delivered during trading hours. Subscribe a [contract](../../../contract/) to start receiving real-time market data. Market data is available from verson `1.8.0`.

Subscribe

```
>> api.subscribe?

Signature:
    api.subscribe(
        contract: shioaji.Contract,
        quote_type: shioaji.QuoteType = <QuoteType.Tick: 'tick'>,
    )

```

Quote Parameters:

```
contract:     US contract to subscribe (from api.contracts.get(code, region="US"))
quote_type:   quote type {'tick', 'tick_full', 'bid_ask'}

```

Subscribe

```
$ shioaji data stream --help

Stream real-time market data (SSE, Ctrl+C to stop)

Usage: shioaji data stream [OPTIONS] --code <CODE>

Options:
      --code <CODE>                   Security code (e.g. 2330, TXFR1)
      --quote-type <QUOTE_TYPE>       Quote type: tick, bid_ask, quote [default: tick]
      --security-type <SECURITY_TYPE> Security type: STK, FUT, OPT, IND [default: STK]
      --intraday-odd                  Include intraday odd lot trades

```

Quote Parameters:

```
--code:          Security code to subscribe (e.g. 2330, TXFR1)
--quote-type:    Subscription type {tick, bid_ask, quote}, default tick
--security-type: Security type {STK, FUT, OPT, IND}, default STK
--intraday-odd:  Intraday odd lot (flag, enable when present)

```

Subscribe

```
POST /api/v1/stream/subscribe
Content-Type: application/json

{
  "security_type": "STK",
  "exchange":      <Exchange>,
  "code":          <string>,
  "quote_type":    <QuoteType>
}

```

Quote Parameters:

```
security_type: security type {STK}
exchange:      exchange {NASDAQ, NYSE, BATS, TXSE}; must match the contract's exchange (the region is derived from the exchange)
code:          security code (e.g. AAPL)
quote_type:    quote type {Tick, TickFull, BidAsk}

```

Notes

- All time fields are **UTC**. Convert to `America/New_York` yourself if you need US Eastern time.
- US quotes are forwarded exactly as the data source sends them.
- `shioaji data stream` accepts `--quote-type tick_full`, but it has no `--region` option to select a US contract. Use Python or HTTP to subscribe to US quotes.

## Tick

US trades come in two quote types. Both return the `UsTick` type with the same fields; they differ in which trades are pushed:

| Quote type | What is pushed | | --- | --- | | `Tick` (default) | Trimmed trades: regular-session trades that update the last price (`updates_last=True`), plus pre-market, after-hours and overnight round-lot trades (`updates_last=False`) | | `TickFull` | Every trade: also includes odd-lot, special-condition and volume-only trades |

- Although `Tick` does not send odd lots, cumulative fields such as `total_volume` and `total_amount` are still complete (odd lots included).
- **Subscribe to only one of them per symbol.** If you subscribe to both, overlapping trades arrive twice; the SDK does not de-duplicate.
- Because `Tick` skips odd lots and other trades, `serial_num` has gaps: only check that it increases, and do not use it to detect missed messages. `TickFull` and `BidAsk` share one sequence, which is contiguous only when both are subscribed.

### Tick

In

```
contract = api.contracts.get("AAPL", region="US")
api.subscribe(
    contract,
    quote_type=sj.QuoteType.Tick,
)

# Unsubscribe
# api.unsubscribe(
#     contract,
#     quote_type=sj.QuoteType.Tick,
# )

```

Out

```
UsTick(
    code='AAPL', 
    exchange=<Exchange.NASDAQ: 'NASDAQ'>, 
    datetime='2026-12-10T08:27:08.117100Z', 
    price=347.8, 
    volume=100, 
    close=352.27, 
    odd_lot=False, 
    updates_last=False, 
    trade_cond=20, 
    session=<UsTradingSession.Overnight: 'Overnight'>, 
    ext_close=347.8
    )

```

**Tick**

In

```
# Subscribe
curl -X POST http://localhost:8080/api/v1/stream/subscribe \
  -H 'Content-Type: application/json' \
  -d '{
    "security_type": "STK",
    "exchange": "NASDAQ",
    "code": "NVDA",
    "quote_type": "Tick"
  }'

# Open SSE to receive ticks (Ctrl+C to stop)
curl -N http://localhost:8080/api/v1/stream/data/tick_stk_us

# Unsubscribe
# curl -X POST http://localhost:8080/api/v1/stream/unsubscribe \
#   -H 'Content-Type: application/json' \
#   -d '{
#     "security_type": "STK",
#     "exchange": "NASDAQ",
#     "code": "NVDA",
#     "quote_type": "Tick"
#   }'

```

Out

```
event:tick_stk_us
data:{
  "exchange": "NASDAQ",
  "code": "NVDA",
  "datetime": 1796891802907590,
  "exchange_datetime": 1796891802907000,
  "price": "132.75",
  "volume": 100,
  "close": "132.82",
  "open": null,
  "high": null,
  "low": null,
  "avg_price": "132.611291196",
  "amount": "13275",
  "total_amount": "549462179",
  "total_volume": 6011281,
  "tick_type": 0,
  "chg_type": 0,
  "price_chg": "0",
  "pct_chg": "0",
  "bid_side_total_vol": 0,
  "ask_side_total_vol": 0,
  "bid_side_total_cnt": 0,
  "ask_side_total_cnt": 0,
  "odd_lot": false,
  "updates_last": false,
  "trade_cond": 20,
  "ext_trade_cond": 2000,
  "session": "Overnight",
  "market_phase": 2,
  "tradable_status": 1,
  "ext_close": "132.75",
  "ext_high": "135.26",
  "ext_low": "130.8773",
  "serial_num": 158559
}

```

### TickFull

In

```
contract = api.contracts.get("TSLA", region="US")
api.subscribe(
    contract,
    quote_type=sj.QuoteType.TickFull,
)

# Unsubscribe
# api.unsubscribe(
#     contract,
#     quote_type=sj.QuoteType.TickFull,
# )

```

Out

```
UsTick(
    code='TSLA', 
    exchange=<Exchange.NASDAQ: 'NASDAQ'>, 
    datetime='2026-12-10T08:22:10.465530Z', 
    price=351.3026, 
    volume=1, 
    close=349.02, 
    odd_lot=True, 
    updates_last=False, 
    trade_cond=27, 
    session=<UsTradingSession.Overnight: 'Overnight'>, 
    ext_close=351.1462
    )

```

Show all fields

By default only a summary is shown. To get the full payload, refer to the [Callback (Python only)](#callback-python-only) section below and define your own callback.

**TickFull**

In

```
# Subscribe
curl -X POST http://localhost:8080/api/v1/stream/subscribe \
  -H 'Content-Type: application/json' \
  -d '{
    "security_type": "STK",
    "exchange": "NASDAQ",
    "code": "TSLA",
    "quote_type": "TickFull"
  }'

# Open SSE to receive ticks (Ctrl+C to stop)
curl -N http://localhost:8080/api/v1/stream/data/tick_stk_us

# Unsubscribe
# curl -X POST http://localhost:8080/api/v1/stream/unsubscribe \
#   -H 'Content-Type: application/json' \
#   -d '{
#     "security_type": "STK",
#     "exchange": "NASDAQ",
#     "code": "TSLA",
#     "quote_type": "TickFull"
#   }'

```

Out

```
event:tick_stk_us
data:{
  "code": "TSLA",
  "exchange": "NASDAQ",
  "datetime": 1796890930465530,
  "price": "351.3026",
  "volume": 1,
  "close": "349.02",
  "odd_lot": true,
  "updates_last": false,
  "trade_cond": 27,
  "session": "Overnight",
  "ext_close": "351.1462",
  ...
}

```

### Attributes (shared by Tick and TickFull)

`Tick` and `TickFull` both return `UsTick` with exactly the same fields.

- Open/high/low/close and the change fields (`price_chg`, `pct_chg`) are regular-session values; the change is measured against the previous trading day's official close.
- Pre-market, after-hours and overnight trades have `updates_last=False` and do not update `close`, `high` or `low`. Use `session` to tell sessions apart, and `ext_close`, `ext_high`, `ext_low` for extended-hours prices.
- So during the overnight session the new trade date's regular session has not opened yet: `open`, `high` and `low` are `None`, and `price_chg` / `pct_chg` are `0`.

UsTick

```
code (str)                               Security code
exchange (Exchange)                      Exchange
datetime (datetime)                      Time the data source sent the message (UTC)
exchange_datetime (datetime)             Exchange trade time (UTC)
datetime_us (timestamp)                  Time the data source sent the message
exchange_datetime_us (timestamp)         Exchange trade time
price (Decimal)                          Price of this trade
volume (int)                             Volume of this trade (shares)
close (Decimal)                          Latest regular-session trade price (updated only when updates_last=True)
open (Decimal)                           Regular-session open
high (Decimal)                           Regular-session high
low (Decimal)                            Regular-session low
avg_price (Decimal)                      Average price
amount (Decimal)                         Amount of this trade (USD)
total_amount (Decimal)                   Total traded amount (USD)
total_volume (int)                       Total volume (shares, odd lots included)
tick_type (int)                          Tick type {1: buy (outer), 2: sell (inner), 0: undetermined}
chg_type (int)                           Change type
price_chg (Decimal)                      Price change (vs previous trading day's close)
pct_chg (Decimal)                        Percentage change (%)
bid_side_total_vol (int)                 Total buy-side volume (shares, counts updates_last trades only)
ask_side_total_vol (int)                 Total sell-side volume (shares, counts updates_last trades only)
bid_side_total_cnt (int)                 Buy-side trade count
ask_side_total_cnt (int)                 Sell-side trade count
odd_lot (bool)                           Odd-lot trade (never updates the last price)
updates_last (bool)                      Whether this trade updates the last price and high/low
trade_cond (int)                         Trade condition code (raw value)
ext_trade_cond (int)                     Extended trade condition code (raw value)
session (UsTradingSession)               Session {PreMarket, Regular, AfterHours, Overnight, Unknown}
market_phase (int)                       Market phase (raw value)
tradable_status (int)                    Tradable status {1: normal, 2: halted, 3: suspended, 0: not received yet}
ext_close (Decimal)                      Pre-market / after-hours / overnight last price (None during regular session)
ext_high (Decimal)                       Pre-market / after-hours / overnight high (None during regular session)
ext_low (Decimal)                        Pre-market / after-hours / overnight low (None during regular session)
serial_num (int)                         Sequence number (shared with BidAsk, resets daily; has gaps on Tick)

```

## BidAsk

US BidAsk provides only the **best bid and ask** (one level, as lists of length 1).

In

```
contract = api.contracts.get("AAPL", region="US")
api.subscribe(
    contract,
    quote_type=sj.QuoteType.BidAsk,
)

# Unsubscribe
# api.unsubscribe(
#     contract,
#     quote_type=sj.QuoteType.BidAsk,
# )

```

Out

```
UsBidAsk(code='AAPL', exchange=<Exchange.NASDAQ: 'NASDAQ'>, datetime='2026-12-07T15:02:31.503377Z', bid_price=[352.39], bid_volume=[200], ask_price=[352.41], ask_volume=[100], session=<UsTradingSession.Regular: 'Regular'>, tradable_status=1, quote_cond=0)

```

Show all fields

By default only a summary is shown. To get the full payload, refer to the [Callback (Python only)](#callback-python-only) section below and define your own callback.

In

```
# Subscribe
curl -X POST http://localhost:8080/api/v1/stream/subscribe \
  -H 'Content-Type: application/json' \
  -d '{
    "security_type": "STK",
    "exchange": "NASDAQ",
    "code": "AAPL",
    "quote_type": "BidAsk"
  }'

# Open SSE to receive bid/ask (Ctrl+C to stop)
curl -N http://localhost:8080/api/v1/stream/data/bidask_stk_us

# Unsubscribe
# curl -X POST http://localhost:8080/api/v1/stream/unsubscribe \
#   -H 'Content-Type: application/json' \
#   -d '{
#     "security_type": "STK",
#     "exchange": "NASDAQ",
#     "code": "AAPL",
#     "quote_type": "BidAsk"
#   }'

```

Out

```
event:bidask_stk_us
data:{
  "code": "AAPL",
  "exchange": "NASDAQ",
  "datetime": 1796655751503377,
  "exchange_datetime": 1796655751501862,
  "bid_price": ["352.39"],
  "bid_volume": [200],
  "ask_price": ["352.41"],
  "ask_volume": [100],
  "session": "Regular",
  "tradable_status": 1,
  "quote_cond": 0,
  ...
}

```

### Attributes

```
- An empty side is shown with price `0`.
- A crossed or locked `quote_cond` is a real market state, not a data error. It is `0` before any value is received, and keeps the most recent value afterwards.

```

UsBidAsk

```
code (str)                               Security code
exchange (Exchange)                      Exchange
datetime (datetime)                      Time the data source sent the message (UTC)
exchange_datetime (datetime)             Exchange quote time (UTC)
datetime_us (timestamp)                  Time the data source sent the message
exchange_datetime_us (timestamp)         Exchange quote time
bid_price (list[Decimal])                Best bid price
bid_volume (list[int])                   Best bid size (shares)
ask_price (list[Decimal])                Best ask price
ask_volume (list[int])                   Best ask size (shares)
session (UsTradingSession)               Session
market_phase (int)                       Market phase (raw value)
tradable_status (int)                    Tradable status {1: normal, 2: halted, 3: suspended, 0: not received yet}
quote_cond (int)                         Quote condition {0: normal, 43: crossed (bid above ask), 54: locked (bid equals ask)}
serial_num (int)                         Sequence number (shared with Tick, resets daily)

```

## Trading Halts

US stocks can be halted intraday because of LULD volatility pauses, news, regulatory action or market-wide circuit breakers. Halt events are **not** included in Tick / BidAsk; subscribe to the US halt feed separately (a single subscription covers symbol-level and market-wide events for all US stocks).

In

```
# Subscribe to halt events
api.subscribe_halt_stk_us()

# Check whether a symbol can trade (True only if the market, exchange and symbol are all not halted)
contract = api.contracts.get("AAPL", region="US")
api.us_tradable(contract)

# Currently halted entries (market-wide, then exchanges, then symbols)
api.us_halts()

# Unsubscribe (also clears the local halt records)
# api.unsubscribe_halt_stk_us()

```

Out

```
UsHalt(scope=<UsHaltScope.Symbol: 'Symbol'>, exchange='NYSE', code='XYZ', datetime='2026-12-07T16:41:05.120334Z', tradable_status=3, halt_reason=43, instr_status=27, market_phase=4, session=<UsTradingSession.Regular: 'Regular'>, seq=1024, is_halted=True)

```

In

```
# Subscribe to halt events (no body)
curl -X POST http://localhost:8080/api/v1/stream/subscribe/halt_stk_us

# Open SSE to receive halt events (Ctrl+C to stop)
curl -N http://localhost:8080/api/v1/stream/data/halt_stk_us

# Check whether a symbol can trade
curl "http://localhost:8080/api/v1/stream/us_tradable?exchange=NASDAQ&code=AAPL"

# Currently halted entries
curl http://localhost:8080/api/v1/stream/us_halts

# Unsubscribe
# curl -X POST http://localhost:8080/api/v1/stream/unsubscribe/halt_stk_us

```

Out

```
# us_tradable
{"exchange": "NASDAQ", "code": "AAPL", "tradable": true, "subscribed": true, "last_seq": 1024}

# us_halts
{"subscribed": true, "last_seq": 1024, "gaps": 0, "ignored": 0, "halts": [...]}

```

Note

- The SDK only knows halt events received **after subscribing**; it cannot look up halts that started before you subscribed. Right after connecting, "no halt seen" does not guarantee the symbol can trade.
- Before any event arrives, `us_tradable` always returns `True`. When HTTP returns `subscribed: false`, `tradable` is meaningless; subscribe first.

### Attributes

UsHalt

```
scope (UsHaltScope)                      Scope {Symbol: single symbol, Market: market-wide, Exchange: exchange (reserved; currently sent per symbol)}
exchange (str)                           Exchange (may be empty for market-wide events)
code (str)                               Security code (only for symbol events)
datetime (datetime)                      Data time (UTC)
exchange_datetime (datetime)             Exchange time (UTC)
tradable_status (int)                    Tradable status {1: normal, 2: halted, 3: suspended (incl. LULD pauses), 0: not received yet}
halt_reason (int)                        Halt / resume reason {0: none, 4: news pending, 5: news released, 43: LULD pause, 47/48/49: market-wide circuit breaker level 1/2/3, 19–24: resumptions}
instr_status (int)                       Instrument status {20: market-wide paused, 21: quotes resumed, 24: trading resumed, 27: halted, 0: none}
market_phase (int)                       Market phase {1: closed, 2: pre-market, 4: regular, 10: after-hours, 0: unknown}
session (UsTradingSession)               Session
seq (int)                                Halt event sequence number
is_halted (bool)                         Whether halted (tradable_status is 2/3 or instr_status is 20/27)

```

## Time and Trade Conditions

US quotes are forwarded exactly as the data source sends them. The SDK only renames fields and converts types (`Decimal`, `datetime`, `session`); it does not compute latency or decide whether data is stale. `odd_lot`, `updates_last` and `session` are also set by the data source based on the trade conditions.

**Time fields**

- `exchange_datetime`: the exchange's trade / quote time.
- `datetime`: the time the data source sent this message.
- Both are raw values. To spot older quotes (for example, a resend by the data source), compare `exchange_datetime` with `datetime` or your local clock yourself; trade condition codes do not mark resends.
- Illiquid stocks or pre-market / after-hours sessions may go several minutes between trades; that does not mean the data is delayed.

**Trade condition codes (`UsTick.trade_cond`)**

To tell whether a trade updates the last price, check `updates_last`; look at `trade_cond` only when you need finer classification. Common values:

| Value | Meaning | Updates last price | | --- | --- | --- | | `0` | Regular trade | Yes | | `6` | Intermarket Sweep (ISO) | Yes | | `12` | Late-reported trade (Sold Last) | Yes before 16:01:30 US Eastern, no afterwards | | `9`, `27`, `28` | Odd lot (`odd_lot=True`) | No | | `20`, `21` | Pre-market / after-hours trade | No; updates `ext_close`, `ext_high`, `ext_low` instead | | Others | Special-condition or undefined codes; still delivered as usual | Per `updates_last` |

- Official open and close prices (codes `13`, `17`, `57`) only update state and are not sent as Ticks.
- `ext_trade_cond` is an integer made of four trade-condition levels, two digits each. From high to low they are settlement type, trade-through exemption reason, session / sequence, and exchange detail; each level uses the same codes as `trade_cond`, and is `0` when absent. For example, `2027` means an odd-lot trade in pre-market / after-hours.

## Callback (Python only)

By default, real-time market data is shown with `print`, displaying only a summary. You can define your own callback to get the full payload. Avoid doing heavy computation inside the callback.

- `Tick` and `TickFull` share `on_tick_stk_us_v1`.

### Tick

decorator style

```
from shioaji import UsTick

@api.on_tick_stk_us_v1()
def us_tick_callback(tick: UsTick):
    print(f"code={tick.code}")
    print(f"exchange={tick.exchange}")
    print(f"datetime={tick.datetime}")
    print(f"exchange_datetime={tick.exchange_datetime}")
    print(f"price={tick.price}")
    print(f"volume={tick.volume}")
    print(f"close={tick.close}")
    print(f"open={tick.open}")
    print(f"high={tick.high}")
    print(f"low={tick.low}")
    print(f"total_volume={tick.total_volume}")
    print(f"total_amount={tick.total_amount}")
    print(f"price_chg={tick.price_chg}")
    print(f"pct_chg={tick.pct_chg}")
    print(f"odd_lot={tick.odd_lot}")
    print(f"updates_last={tick.updates_last}")
    print(f"session={tick.session}")
    print(f"ext_close={tick.ext_close}")
    print(f"trade_cond={tick.trade_cond}")
    print(f"serial_num={tick.serial_num}")

contract = api.contracts.get("AAPL", region="US")
api.subscribe(
    contract,
    quote_type=sj.QuoteType.Tick,
)

```

traditional style

```
from shioaji import UsTick

def us_tick_callback(tick: UsTick):
    print(tick)

api.set_on_tick_stk_us_v1_callback(us_tick_callback)

contract = api.contracts.get("AAPL", region="US")
api.subscribe(
    contract,
    quote_type=sj.QuoteType.Tick,
)

```

### BidAsk

decorator style

```
from shioaji import UsBidAsk

@api.on_bidask_stk_us_v1()
def us_bidask_callback(bidask: UsBidAsk):
    print(f"code={bidask.code}")
    print(f"exchange={bidask.exchange}")
    print(f"datetime={bidask.datetime}")
    print(f"bid_price={bidask.bid_price}")
    print(f"bid_volume={bidask.bid_volume}")
    print(f"ask_price={bidask.ask_price}")
    print(f"ask_volume={bidask.ask_volume}")
    print(f"session={bidask.session}")
    print(f"quote_cond={bidask.quote_cond}")

contract = api.contracts.get("AAPL", region="US")
api.subscribe(
    contract,
    quote_type=sj.QuoteType.BidAsk,
)

```

traditional style

```
from shioaji import UsBidAsk

def us_bidask_callback(bidask: UsBidAsk):
    print(bidask)

api.set_on_bidask_stk_us_v1_callback(us_bidask_callback)

contract = api.contracts.get("AAPL", region="US")
api.subscribe(
    contract,
    quote_type=sj.QuoteType.BidAsk,
)

```

### Halt

decorator style

```
from shioaji import UsHalt

@api.on_halt_stk_us_v1()
def us_halt_callback(halt: UsHalt):
    print(f"scope={halt.scope}")
    print(f"exchange={halt.exchange}")
    print(f"code={halt.code}")
    print(f"is_halted={halt.is_halted}")
    print(f"halt_reason={halt.halt_reason}")

api.subscribe_halt_stk_us()

```

traditional style

```
from shioaji import UsHalt

def us_halt_callback(halt: UsHalt):
    print(halt)

api.set_on_halt_stk_us_v1_callback(us_halt_callback)
api.subscribe_halt_stk_us()

```

Clear callbacks

Use `api.clear_on_tick_stk_us_v1_callback()`, `api.clear_on_bidask_stk_us_v1_callback()` and `api.clear_on_halt_stk_us_v1_callback()` to clear callbacks you have set.
