# 美股

提醒

下單前必須先[登入](../../login/)及啟用[憑證](../../prepare/terms/)，並使用 1.8.0 以上版本。目前只能下美股，港股、日股等其他市場不可下單。

### 下單

下單時必須提供商品資訊 `contract` 及下單資訊 `order`。美股商品要帶 `region="US"`。

```
api.place_order(contract, order, timeout=30000, cb=None) -> Trade

```

```
Parameters:
    contract: 商品檔(由api.contracts.get取得)
    order: 委託單
    timeout: 逾時毫秒
    cb: 選填，callback 函式

```

```
shioaji order place --region US --code AAPL --action Buy --price 180.25 --quantity 10 --tif day

```

| 參數 | 預設 | 說明 | | --- | --- | --- | | `--region` | TW | 填 `US` 才是美股，會使用國際帳戶 | | `--code` | 必填 | 美股代碼，例如 AAPL | | `--action` | 必填 | Buy 或 Sell | | `--price` | 0 | 委託價，最多 4 位小數；市價單可為 0 | | `--quantity` | 必填 | 股數（整數股） | | `--price-type` | lmt | lmt 或 mkt | | `--tif` | rod | 美股用 day、opg、atc（rod 會當成 day 送出） | | `--aon` | false | 全部成交否則不成交（All or None） | | `--account` | 無 | `BROKER_ID-ACCOUNT_ID`，美股時視為國際帳戶 | | `--no-wait` | false | 下單後不等委託回報 |

`POST /api/v1/order/place_order`

```
{
  "contract": { "security_type": "STK", "region": "US", "exchange": "NASDAQ", "code": "AAPL" },
  "stock_order": {
    "action": "Buy",
    "price": 180.25,
    "quantity": 10,
    "price_type": "LMT",
    "time_in_force": "DAY",
    "all_or_none": false,
    "currency": "USD",
    "account": { "account_type": "H", "broker_id": "9A95", "account_id": "1234567" }
  }
}

```

帳戶請帶 `"account_type": "H"`，因為國際帳戶可能和證券帳戶的帳號相同。美股回傳的價格與數量都是字串（例如 `"180.25"`、`"0.5"`），請用 decimal 解析，不要用 float。

#### StockOrder 美股欄位

```
action (Action): 買賣別 {Buy, Sell}
price (Decimal / str / int / float): 委託價，限價單須大於 0，最多 4 位小數；市價單可為 0
quantity (int / str / Decimal): 股數，必須是整數股且至少 1，不接受 float
price_type (StockPriceType): 價格類別 {LMT: 限價, MKT: 市價}
time_in_force (str): 委託條件 {DAY: 當日有效, OPG: 開盤, ATC: 收盤}，ROD 會當成 DAY
all_or_none (bool): 全部成交否則不成交，預設 False
currency (str): 交割幣別 {USD, TWD}，省略時照帳戶設定
account (Account): 國際帳戶（IntlAccount），省略時用第一個國際帳戶

```

台股才有的欄位在美股下單時的限制：

| 欄位 | 美股規則 | | --- | --- | | `order_lot` | 只能是 `Common`（預設），美股數量一律是股數 | | `order_cond` | 只能是 `Cash`（預設），美股只有現股 | | `daytrade_short` | 不支援，請保持 `False` | | `custom_field` | 不支援，不能設定 |

收盤單

收盤單用 `time_in_force="ATC"`：`MKT` + `ATC` 是收盤市價單，`LMT` + `ATC` 是收盤限價單。沒有 MOC／LOC 這種價格類別。`OPG`、`ATC`、`MKT` 有交易所時段限制，時段外送出會被退單。`IOC`、`FOK` 美股後台不接受，會回 `UNSUPPORTED_ORDER_COMBINATION`。

#### 範例：下單

```
from decimal import Decimal
import shioaji as sj

contract = api.contracts.get("AAPL", region="US")
intl = next(a for a in api.list_accounts() if a.account_type == sj.AccountType.Intl)

order = sj.StockOrder(
    action="Buy",
    price=Decimal("180.25"),
    quantity=10,
    price_type="LMT",
    time_in_force="DAY",
    account=intl,
)
trade = api.place_order(contract, order)
trade

```

```
shioaji order place --region US --code AAPL --action Buy --price 180.25 --quantity 10 --tif day

```

```
curl -X POST http://localhost:8080/api/v1/order/place_order \
  -H "Content-Type: application/json" \
  -d '{"contract":{"security_type":"STK","region":"US","exchange":"NASDAQ","code":"AAPL"},
       "stock_order":{"action":"Buy","price":"180.25","quantity":10,"price_type":"LMT",
       "time_in_force":"DAY","account":{"account_type":"H","broker_id":"9A95","account_id":"1234567"}}}'

```

下單後回傳的 `Trade` 狀態可能是 `PendingSubmit`（傳送中），這是中間狀態。最終結果請以委託回報（callback 或 SSE）為準；沒有回報或需要對帳時，用 `api.update_status(intl)` 查詢。

美股 `Trade` 另外帶有這些資料：

| 欄位 | 說明 | | --- | --- | | `trade.order.all_or_none` | 是否為全部成交否則不成交 | | `trade.order.currency` | 交割幣別 USD／TWD，不明時為 None | | `trade.order.region` | `US` | | `trade.order.session` | 交易時段：`Regular`、`PreMarket`、`AfterHours` | | `trade.order.trade_date` | 這筆委託所屬的美股交易日（YYYYMMDD） | | `trade.status.avg_price` | 成交均價 | | `trade.status.status_code`、`trade.status.msg` | 最新委託回報的代碼與訊息，`"00"` 為成功；失敗時請把 `msg` 告訴使用者 |

美股的價格與數量都是 `Decimal`，成交可能有零股小數（例如 0.5 股）。

#### 委託單狀態

- `PendingSubmit`：傳送中
- `PreSubmitted`：預約單（非美股交易時段送出）
- `Submitted`：傳送成功
- `Failed`：失敗
- `Cancelled`：已刪除
- `Filled`：完全成交
- `PartFilled`：部分成交

### 改單

美股**只能減量，不能改價**。要改價請先刪單再重新下單。

```
api.update_order(trade, qty=None, timeout=30000, cb=None) -> Trade

```

```
Parameters:
    trade (Trade): 要改的委託
    qty (int): 要減少的股數，必須是 1 到剩餘股數之間的整數

```

`POST /api/v1/order/update_qty`

```
{ "trade_id": "abc123", "quantity": 4 }

```

`trade_id` 是 `Trade.order.id`。美股呼叫 `/order/update_price` 會回 400。

注意

- 用 `update_order(trade, price=...)` 改價會報錯「美股不支援改價，請刪單後重新下單」。
- 已失敗、已刪除、全部成交或剩餘 0 股的委託不能改單，SDK 會在送出前報錯。快取狀態可能過期時，先呼叫 `api.update_status(intl)`。

#### 範例：改量（減量）

```
api.update_order(trade, qty=4)   # 減少 4 股

```

```
curl -X POST http://localhost:8080/api/v1/order/update_qty \
  -H "Content-Type: application/json" \
  -d '{"trade_id": "abc123", "quantity": 4}'

```

### 刪單

刪單會刪掉全部剩餘股數。

```
api.cancel_order(trade, timeout=30000, cb=None) -> Trade

```

`POST /api/v1/order/cancel_order`

```
{ "trade_id": "abc123" }

```

注意

- **下單後不要馬上刪單**：券商還沒接受委託前送出的刪單會被拒絕（-2054），SDK 不會自動重試。請等收到委託成功回報（狀態離開 `PendingSubmit`）再刪。
- 已失敗、已刪除、全部成交的委託不能刪單，SDK 會在送出前報錯，請不要在迴圈裡重送。

#### 範例：刪單

```
api.cancel_order(trade)

```

```
curl -X POST http://localhost:8080/api/v1/order/cancel_order \
  -H "Content-Type: application/json" \
  -d '{"trade_id": "abc123"}'

```

### 成交

美股的委託與成交回報走同一個 order callback（或 HTTP 的 order event SSE），分成兩種：

| 回報類型 | 說明 | | --- | --- | | `OrderState.IntlOrder` | 委託、減量、刪單、退單；`operation.op_code` 為 `"00"` 表示成功 | | `OrderState.IntlDeal` | 每一筆成交；`price`、`quantity` 為 `Decimal`，可能有零股小數 |

```
from shioaji import OrderState

def order_cb(stat, msg):
    if stat == OrderState.IntlOrder:
        op = msg["operation"]
        if op["op_code"] != "00":
            print("美股委託失敗：", op["op_msg"])
        else:
            print("美股委託", op["op_type"], msg["order"]["id"], msg["status"]["order_quantity"])
    elif stat == OrderState.IntlDeal:
        print("美股成交", msg["code"], msg["price"], msg["quantity"], msg["exchange_seq"])

api.set_order_callback(order_cb)

```

沒收到回報、斷線重連或需要對帳時，查詢國際帳戶：

```
api.update_status(intl)     # 一定要帶國際帳戶，不帶會查預設證券帳戶
api.list_trades()           # 台股與美股委託會一起列出

```

`POST /api/v1/order/trades`

```
{ "account_type": "H" }

```

對帳時的成交明細

用 `update_status(intl)` 補查時，可能只回一筆**累計成交**（seq 為 `"1"`，含均價與總成交量），不會逐筆補回漏掉的成交回報。`deal_quantity`、`avg_price` 與狀態會是正確的。

### 預約單與換日

- 非美股交易時段送出的委託是**預約單**，開盤前狀態會是 `PreSubmitted` 或 `PendingSubmit`。
- `trade.order.trade_date` 是這筆委託所屬的美股交易日，請用這個欄位判斷，不要用台北時間推算。
- SDK 本地委託快取每天**台北時間 06:00** 換日（美股也一樣）。換日後 `list_trades()` 不會再列出換日前的委託，要用 `api.update_status(intl)` 重新載入。06:00 前下的預約單即使從本地快取消失，在券商端仍是有效委託，重下之前請先確認，避免重複下單。

### 常見錯誤

以下錯誤會在送出前由 SDK 檢查，Python 丟出 `sj.ShioajiValueError`，HTTP 回 400：

| 原因 | 錯誤訊息 | | --- | --- | | 非整數股 | `US order quantity 0.5 is not a whole number of shares; fractional share orders are not supported` | | 數量小於 1 | `US order quantity is a whole number of shares and must be at least 1` | | 限價單價格 ≤ 0 | `US LMT order price must be greater than 0` | | 超過 4 位小數 | `US order price allows at most 4 decimal places` | | 用證券帳戶下美股 | `US contracts need an IntlAccount, got account type S` | | 用國際帳戶下台股 | `IntlAccounts only trade US contracts` | | `order_lot` 不是 Common | `order_lot Odd is not supported for US orders: ...` | | `order_cond` 不是 Cash | `order_cond MarginTrading is not supported for US orders: ...` | | 設了 `daytrade_short` | `daytrade_short is not supported for US orders: leave it False (the default)` | | 設了 `custom_field` | `custom_field is not supported for US orders` | | 交割幣別錯誤 | `US order currency must be USD or TWD, got HKD` | | 下港股 | `HK orders are not supported yet; only TW and US contracts can be ordered` |

後台拒絕的組合（例如 `IOC`、`FOK`）會回 `UNSUPPORTED_ORDER_COMBINATION`。SDK 不會自動重試，請依錯誤訊息修正委託，不要原樣重送。

### 範例

#### 買賣別

```
order = sj.StockOrder(
    action="Buy",
    price=Decimal("180.25"),
    quantity=10,
    price_type="LMT",
    time_in_force="DAY",
    account=intl,
)

```

```
order = sj.StockOrder(
    action="Sell",
    price=Decimal("185"),
    quantity=10,
    price_type="LMT",
    time_in_force="DAY",
    account=intl,
)

```

#### DAY + LMT（當日有效限價單）

```
order = sj.StockOrder(
    action="Buy",
    price=Decimal("180.25"),
    quantity=10,
    price_type="LMT",
    time_in_force="DAY",
    account=intl,
)

```

#### ATC + MKT（收盤市價單）

```
order = sj.StockOrder(
    action="Sell",
    price=0,
    quantity=10,
    price_type="MKT",
    time_in_force="ATC",
    account=intl,
)

```

#### OPG + LMT（開盤限價單）

```
order = sj.StockOrder(
    action="Buy",
    price=Decimal("178"),
    quantity=10,
    price_type="LMT",
    time_in_force="OPG",
    account=intl,
)

```

#### 指定交割幣別（台幣交割）

```
order = sj.StockOrder(
    action="Buy",
    price=Decimal("180.25"),
    quantity=10,
    price_type="LMT",
    time_in_force="DAY",
    currency="TWD",
    account=intl,
)

```
