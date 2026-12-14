美國證券即時行情訂閱方式與台股相同，利用訂閱[商品檔](../../../contract/)的方式即可開始接收即時行情。美股即時行情自版本 `1.8.0` 起提供。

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
contract:     要訂閱的美股商品檔（由 api.contracts.get(code, region="US") 取得）
quote_type:   訂閱類型 {'tick', 'tick_full', 'bid_ask'}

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
--code:          要訂閱的商品代碼（例如 2330、TXFR1）
--quote-type:    訂閱類型 {tick, bid_ask, quote}，預設 tick
--security-type: 商品類型 {STK, FUT, OPT, IND}，預設 STK
--intraday-odd:  盤中零股（flag，加上即啟用）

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
security_type: 商品類型 {STK}
exchange:      交易所 {NASDAQ, NYSE, BATS, TXSE}，需與商品檔的交易所一致（市場別由交易所自動判定）
code:          商品代碼（例如 AAPL）
quote_type:    訂閱類型 {Tick, TickFull, BidAsk}

```

注意事項

- 時間欄位皆為 **UTC**，如需美東時間請自行轉換為 `America/New_York`。
- 美股行情照資料源原樣轉送。
- `shioaji data stream` 的 `--quote-type` 雖可帶 `tick_full`，但沒有 `--region` 參數可指定美股商品，建議使用 Python 或 HTTP 訂閱美股行情。

## Tick

美股成交有兩種訂閱類型，兩者資料型別都是 `UsTick`、欄位相同，差別在推送的成交範圍：

| 訂閱類型 | 推送內容 | | --- | --- | | `Tick`（預設） | 盤前、盤後、夜盤的整股成交（`updates_last=False`）及正規盤會更新最新價的成交（`updates_last=True`） | | `TickFull` | 含零股、特殊條件與單純更新量的成交 |

- `Tick` 雖然不送零股，但 `total_volume`、`total_amount` 等累計欄位仍是完整的（已包含零股）。
- **同一檔請擇一訂閱**。兩者都訂閱時，重疊的成交會收到兩次，SDK 不會去除重複。
- `Tick` 不送零股等成交，`serial_num` 會跳號，只能確認遞增，請勿用來偵測漏收。`TickFull` 與 `BidAsk` 共用同一組流水號，兩者都訂閱時合起來才會連號。

### Tick

In

```
contract = api.contracts.get("AAPL", region="US")
api.subscribe(
    contract,
    quote_type=sj.QuoteType.Tick,
)

# 取消訂閱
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
# 訂閱
curl -X POST http://localhost:8080/api/v1/stream/subscribe \
  -H 'Content-Type: application/json' \
  -d '{
    "security_type": "STK",
    "exchange": "NASDAQ",
    "code": "NVDA",
    "quote_type": "Tick"
  }'

# 開 SSE 收 tick（Ctrl+C 結束）
curl -N http://localhost:8080/api/v1/stream/data/tick_stk_us

# 取消訂閱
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

# 取消訂閱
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

顯示完整欄位

預設不會展示所有欄位，僅顯示摘要。如需取得完整內容，請參考下方 [Callback](#callback-%E5%83%85-python) 章節自訂 callback 函式。

**TickFull**

In

```
# 訂閱
curl -X POST http://localhost:8080/api/v1/stream/subscribe \
  -H 'Content-Type: application/json' \
  -d '{
    "security_type": "STK",
    "exchange": "NASDAQ",
    "code": "TSLA",
    "quote_type": "TickFull"
  }'

# 開 SSE 收 tick（Ctrl+C 結束）
curl -N http://localhost:8080/api/v1/stream/data/tick_stk_us

# 取消訂閱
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

### Tick／TickFull 共用屬性

`Tick` 與 `TickFull` 回傳的都是 `UsTick`，欄位完全相同。

- 開高低收、漲跌（`price_chg`、`pct_chg`）都是正規盤的值，漲跌以前一交易日官方收盤價為基準。
- 盤前、盤後、夜盤的成交 `updates_last=False`，不會更新 `close`、`high`、`low`；請以 `session` 區分盤別，並使用 `ext_close`、`ext_high`、`ext_low` 取得延長時段的價格。
- 因此夜盤時段新交易日的正規盤尚未開盤，`open`、`high`、`low` 為 `None`，`price_chg`、`pct_chg` 為 `0`。

UsTick

```
code (str)                               商品代碼
exchange (Exchange)                      交易所
datetime (datetime)                      資料源送出時間（UTC）
exchange_datetime (datetime)             交易所成交時間（UTC）
datetime_us (timestamp)                  資料源送出時間
exchange_datetime_us (timestamp)         交易所成交時間
price (Decimal)                          本筆成交價
volume (int)                             本筆成交量（股）
close (Decimal)                          正規盤最新成交價（僅 updates_last=True 時更新）
open (Decimal)                           正規盤開盤價
high (Decimal)                           正規盤最高價
low (Decimal)                            正規盤最低價
avg_price (Decimal)                      均價
amount (Decimal)                         本筆成交額 (USD)
total_amount (Decimal)                   總成交額 (USD)
total_volume (int)                       總成交量（股，含零股）
tick_type (int)                          內外盤別{1: 外盤, 2: 內盤, 0: 無法判定}
chg_type (int)                           漲跌註記
price_chg (Decimal)                      漲跌（相對前一交易日收盤）
pct_chg (Decimal)                        漲跌幅 (%)
bid_side_total_vol (int)                 買盤成交總量（股，僅累計 updates_last 成交）
ask_side_total_vol (int)                 賣盤成交總量（股，僅累計 updates_last 成交）
bid_side_total_cnt (int)                 買盤成交筆數
ask_side_total_cnt (int)                 賣盤成交筆數
odd_lot (bool)                           零股成交（不會更新最新價）
updates_last (bool)                      本筆是否更新最新價與高低價
trade_cond (int)                         成交條件碼（原始值）
ext_trade_cond (int)                     延伸成交條件碼（原始值）
session (UsTradingSession)               盤別 {PreMarket: 盤前, Regular: 正規盤, AfterHours: 盤後, Overnight: 夜盤, Unknown: 未知}
market_phase (int)                       市場階段（原始值）
tradable_status (int)                    交易狀態 {1: 正常, 2: 暫停, 3: 停止, 0: 尚未收到}
ext_close (Decimal)                      盤前／盤後／夜盤最新成交價（正規盤為 None）
ext_high (Decimal)                       盤前／盤後／夜盤最高價（正規盤為 None）
ext_low (Decimal)                        盤前／盤後／夜盤最低價（正規盤為 None）
serial_num (int)                         流水號（與 BidAsk 共用，每日歸零；Tick 會跳號）

```

## BidAsk

美股 BidAsk 僅提供**最佳一檔**買賣價量（以長度為 1 的 list 呈現）。

In

```
contract = api.contracts.get("AAPL", region="US")
api.subscribe(
    contract,
    quote_type=sj.QuoteType.BidAsk,
)

# 取消訂閱
# api.unsubscribe(
#     contract,
#     quote_type=sj.QuoteType.BidAsk,
# )

```

Out

```
UsBidAsk(code='AAPL', exchange=<Exchange.NASDAQ: 'NASDAQ'>, datetime='2026-12-07T15:02:31.503377Z', bid_price=[352.39], bid_volume=[200], ask_price=[352.41], ask_volume=[100], session=<UsTradingSession.Regular: 'Regular'>, tradable_status=1, quote_cond=0)

```

顯示完整欄位

預設不會展示所有欄位，僅顯示摘要。如需取得完整內容，請參考下方 [Callback](#callback-%E5%83%85-python) 章節自訂 callback 函式。

In

```
# 訂閱
curl -X POST http://localhost:8080/api/v1/stream/subscribe \
  -H 'Content-Type: application/json' \
  -d '{
    "security_type": "STK",
    "exchange": "NASDAQ",
    "code": "AAPL",
    "quote_type": "BidAsk"
  }'

# 開 SSE 收 bidask（Ctrl+C 結束）
curl -N http://localhost:8080/api/v1/stream/data/bidask_stk_us

# 取消訂閱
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

### 屬性

```
- 無掛單時價格以 `0` 表示。
- `quote_cond` 為交叉或鎖定是市場的真實狀態，並非資料錯誤。尚未收到時為 `0`，之後沿用最近一次的值。

```

UsBidAsk

```
code (str)                               商品代碼
exchange (Exchange)                      交易所
datetime (datetime)                      資料源送出時間（UTC）
exchange_datetime (datetime)             交易所報價時間（UTC）
datetime_us (timestamp)                  資料源送出時間
exchange_datetime_us (timestamp)         交易所報價時間
bid_price (list[Decimal])                最佳委買價
bid_volume (list[int])                   最佳委買量（股）
ask_price (list[Decimal])                最佳委賣價
ask_volume (list[int])                   最佳委賣量（股）
session (UsTradingSession)               盤別
market_phase (int)                       市場階段（原始值）
tradable_status (int)                    交易狀態 {1: 正常, 2: 暫停, 3: 停止, 0: 尚未收到}
quote_cond (int)                         報價狀態 {0: 正常, 43: 交叉（買價高於賣價）, 54: 鎖定（買價等於賣價）}
serial_num (int)                         流水號（與 Tick 共用，每日歸零）

```

## 交易暫停（Halt）

美股盤中可能因 LULD 波動暫停、新聞、監管或全市場熔斷而暫停交易。暫停事件**不在** Tick／BidAsk 內，需另外訂閱美股暫停事件（單一訂閱即涵蓋所有美股的個股與全市場事件）。

In

```
# 訂閱暫停事件
api.subscribe_halt_stk_us()

# 查詢某檔是否可交易（全市場、交易所、個股皆未暫停才為 True）
contract = api.contracts.get("AAPL", region="US")
api.us_tradable(contract)

# 目前暫停中的項目（依序為全市場、交易所、個股）
api.us_halts()

# 取消訂閱（同時清除本地暫停紀錄）
# api.unsubscribe_halt_stk_us()

```

Out

```
UsHalt(scope=<UsHaltScope.Symbol: 'Symbol'>, exchange='NYSE', code='XYZ', datetime='2026-12-07T16:41:05.120334Z', tradable_status=3, halt_reason=43, instr_status=27, market_phase=4, session=<UsTradingSession.Regular: 'Regular'>, seq=1024, is_halted=True)

```

In

```
# 訂閱暫停事件（不需 body）
curl -X POST http://localhost:8080/api/v1/stream/subscribe/halt_stk_us

# 開 SSE 收暫停事件（Ctrl+C 結束）
curl -N http://localhost:8080/api/v1/stream/data/halt_stk_us

# 查詢某檔是否可交易
curl "http://localhost:8080/api/v1/stream/us_tradable?exchange=NASDAQ&code=AAPL"

# 目前暫停中的項目
curl http://localhost:8080/api/v1/stream/us_halts

# 取消訂閱
# curl -X POST http://localhost:8080/api/v1/stream/unsubscribe/halt_stk_us

```

Out

```
# us_tradable
{"exchange": "NASDAQ", "code": "AAPL", "tradable": true, "subscribed": true, "last_seq": 1024}

# us_halts
{"subscribed": true, "last_seq": 1024, "gaps": 0, "ignored": 0, "halts": [...]}

```

注意

- SDK 只知道**訂閱之後**收到的暫停事件，無法查詢訂閱前就已開始的暫停。剛連線時「沒看到暫停」不代表一定可以交易。
- 尚未收到任何事件前，`us_tradable` 一律回傳 `True`；HTTP 回傳 `subscribed: false` 時，`tradable` 沒有參考意義，請先訂閱。

### 屬性

UsHalt

```
scope (UsHaltScope)                      範圍 {Symbol: 個股, Market: 全市場, Exchange: 交易所（保留，目前以逐檔送出）}
exchange (str)                           交易所（全市場事件可能為空）
code (str)                               商品代碼（僅個股事件有值）
datetime (datetime)                      資料時間（UTC）
exchange_datetime (datetime)             交易所時間（UTC）
tradable_status (int)                    交易狀態 {1: 正常, 2: 暫停, 3: 停止（含 LULD 波動暫停）, 0: 尚未收到}
halt_reason (int)                        暫停／恢復原因 {0: 無, 4: 新聞待公布, 5: 新聞已公布, 43: LULD 暫停, 47/48/49: 全市場熔斷第 1/2/3 級, 19–24: 恢復}
instr_status (int)                       商品狀態 {20: 全市場暫停, 21: 恢復報價, 24: 恢復交易, 27: 暫停交易, 0: 無}
market_phase (int)                       市場階段 {1: 收盤, 2: 盤前, 4: 正規盤, 10: 盤後, 0: 未知}
session (UsTradingSession)               盤別
seq (int)                                暫停事件流水號
is_halted (bool)                         是否暫停中（tradable_status 為 2/3 或 instr_status 為 20/27）

```

## 時間與成交條件

美股行情照資料源原樣轉送，SDK 只做欄位改名與型別轉換（`Decimal`、`datetime`、`session`），不另外計算延遲或判斷是否過時。`odd_lot`、`updates_last`、`session` 也是資料源依成交條件判斷後送出的。

**時間欄位**

- `exchange_datetime`：交易所的成交／報價時間。
- `datetime`：資料源送出這筆訊息的時間。
- 兩者都是原始值。若要辨識較舊的報價（例如資料源重送），請自行比較 `exchange_datetime` 與 `datetime` 或本機時間；成交條件碼不會標示重送。
- 冷門股或盤前盤後可能幾分鐘才成交一筆，這不代表資料延遲。

**成交條件碼（`UsTick.trade_cond`）**

判斷一筆成交會不會更新最新價，請看 `updates_last`；需要更細的分類時才查 `trade_cond`。常見值如下：

| 值 | 意義 | 更新最新價 | | --- | --- | --- | | `0` | 一般成交 | 是 | | `6` | Intermarket Sweep（ISO） | 是 | | `12` | 晚報成交（Sold Last） | 美東 16:01:30 前是，之後否 | | `9`、`27`、`28` | 零股（`odd_lot=True`） | 否 | | `20`、`21` | 盤前盤後成交 | 否，改更新 `ext_close`、`ext_high`、`ext_low` | | 其他 | 特殊條件或未定義代碼，仍會照常送出 | 依 `updates_last` |

- 官方開盤價、收盤價（代碼 `13`、`17`、`57`）只更新狀態，不會送出 Tick。
- `ext_trade_cond` 是四層成交條件組成的整數，每層兩位數，由高到低依序是結算類型、穿價豁免原因、盤別／順序、交易所細節，各層代碼與 `trade_cond` 相同；沒有時為 `0`。例如 `2027` 表示盤前盤後的零股成交。

## Callback（僅 Python）

預設狀況下我們將即時行情使用 `print` 的方式呈現，僅顯示部分摘要欄位。可根據個人需求修改 callback 函式以取得完整欄位內容。請避免在函式內進行運算。

- `Tick` 與 `TickFull` 共用 `on_tick_stk_us_v1`。

### Tick

decorator 方式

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

傳統方式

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

decorator 方式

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

傳統方式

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

decorator 方式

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

傳統方式

```
from shioaji import UsHalt

def us_halt_callback(halt: UsHalt):
    print(halt)

api.set_on_halt_stk_us_v1_callback(us_halt_callback)
api.subscribe_halt_stk_us()

```

清除 callback

可使用 `api.clear_on_tick_stk_us_v1_callback()`、`api.clear_on_bidask_stk_us_v1_callback()`、`api.clear_on_halt_stk_us_v1_callback()` 清除已設定的 callback。
