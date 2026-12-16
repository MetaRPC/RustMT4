# On Symbol Tick (RECOMMENDED)

> Live server-push ticks for one or more symbols — the real-time price feed.

**Check the first MT4 quote.** Match the exact broker symbol, including any suffix. For a bid of 1.08420, an ask of 1.08432 and a point size of 0.00001, the spread is 12 points. Convert both prices to integer points before subtracting (`108432 - 108420`).

The [offline Rust example](https://github.com/MetaRPC/MetaRPC/blob/1ef1c6dbab8c80caa2a58cc87d8b22f184f969ae/quote-check/quote.rs) uses a clock at 10,000 ms. A quote stamped 9,800 ms is 200 ms old. Change the timestamp to 7,999 ms to see `stale`. The two-second cutoff is just for this exercise. Compare timestamps on the same clock and in the same units.

[Watch the MT4 WebSocket walkthrough](https://mrpc.pro/tutorials/console/mt4-websocket?lang=en&utm_source=github&utm_medium=referral&utm_campaign=sdk_quote_stream&utm_content=rustmt4_en) to compare the subscription, incoming quotes and cleanup in the console. Use the SDK calls below in your application.

<details>
<summary>MT4 WebSocket walkthrough in 15 more languages</summary>
<p><a lang="es" hreflang="es" dir="ltr" href="https://mrpc.pro/tutorials/console/mt4-websocket?lang=es&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=rustmt4_es">Español</a> · <a lang="pt" hreflang="pt" dir="ltr" href="https://mrpc.pro/tutorials/console/mt4-websocket?lang=pt&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=rustmt4_pt">Português</a> · <a lang="fr" hreflang="fr" dir="ltr" href="https://mrpc.pro/tutorials/console/mt4-websocket?lang=fr&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=rustmt4_fr">Français</a> · <a lang="ru" hreflang="ru" dir="ltr" href="https://mrpc.pro/tutorials/console/mt4-websocket?lang=ru&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=rustmt4_ru">Русский</a> · <a lang="zh" hreflang="zh" dir="ltr" href="https://mrpc.pro/tutorials/console/mt4-websocket?lang=zh&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=rustmt4_zh">中文</a> · <a lang="ja" hreflang="ja" dir="ltr" href="https://mrpc.pro/tutorials/console/mt4-websocket?lang=ja&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=rustmt4_ja">日本語</a> · <a lang="ko" hreflang="ko" dir="ltr" href="https://mrpc.pro/tutorials/console/mt4-websocket?lang=ko&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=rustmt4_ko">한국어</a> · <a lang="vi" hreflang="vi" dir="ltr" href="https://mrpc.pro/tutorials/console/mt4-websocket?lang=vi&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=rustmt4_vi">Tiếng Việt</a> · <a lang="id" hreflang="id" dir="ltr" href="https://mrpc.pro/tutorials/console/mt4-websocket?lang=id&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=rustmt4_id">Bahasa Indonesia</a> · <a lang="th" hreflang="th" dir="ltr" href="https://mrpc.pro/tutorials/console/mt4-websocket?lang=th&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=rustmt4_th">ไทย</a> · <a lang="tr" hreflang="tr" dir="ltr" href="https://mrpc.pro/tutorials/console/mt4-websocket?lang=tr&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=rustmt4_tr">Türkçe</a> · <a lang="ar" hreflang="ar" dir="rtl" href="https://mrpc.pro/tutorials/console/mt4-websocket?lang=ar&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=rustmt4_ar">العربية</a> · <a lang="hi" hreflang="hi" dir="ltr" href="https://mrpc.pro/tutorials/console/mt4-websocket?lang=hi&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=rustmt4_hi">हिन्दी</a> · <a lang="bn" hreflang="bn" dir="ltr" href="https://mrpc.pro/tutorials/console/mt4-websocket?lang=bn&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=rustmt4_bn">বাংলা</a> · <a lang="ur" hreflang="ur" dir="rtl" href="https://mrpc.pro/tutorials/console/mt4-websocket?lang=ur&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=rustmt4_ur">اردو</a></p>
</details>

**API Information:**

* **Low-level API:** `MT4Account::on_symbol_tick(request)` ([`src/mt4/account.rs`](https://github.com/MetaRPC/RustMT4/blob/main/src/mt4/account.rs))
* **gRPC service:** `mt4_term_api.SubscriptionService`
* **RPC:** `OnSymbolTick(OnSymbolTickRequest) -> stream OnSymbolTickReply`
* **Returns:** `tonic::Streaming<OnSymbolTickReply>`

## 💬 Just the essentials

* **What it is.** A server stream that pushes a frame on every tick of the subscribed symbols.
* **Why you need it.** Live prices without polling `quote` — lower latency, less load.
* **When to use.** Dashboards, trailing logic, anything price-reactive. Drop the stream to unsubscribe.

---

## Method Signature

```rust
pub async fn on_symbol_tick(&self, request: pb::OnSymbolTickRequest) -> Result<Streaming<pb::OnSymbolTickReply>, MT4Error>
```

**Request / Reply:**

```protobuf
message OnSymbolTickRequest { repeated string symbol_names = 1; }
message OnSymbolTickReply { oneof response { OnSymbolTickData data = 1; Error error = 2; } }
message OnSymbolTickData {
  OnSymbolMqlTickInfo symbol_tick = 1;
  string terminal_instance_guid_id = 2;
}
```

## ⬇️ Input — `OnSymbolTickRequest`

| Field | Rust type | Description |
|-------|-----------|-------------|
| `symbol_names` | `Vec<String>` | Symbols to stream; each must be in Market Watch |

## ⬆️ Frame — `OnSymbolTickData` → `symbol_tick: OnSymbolMqlTickInfo`

| Field | Rust type | Description |
|-------|-----------|-------------|
| `symbol` | `String` | Symbol this tick is for |
| `bid` / `ask` | `f64` | Current bid / ask |
| `last` | `f64` | Last deal price (where provided) |
| `volume` | `u64` | Volume for the last price |
| `time` / `time_utc` | `Option<Timestamp>` | Tick time (server / UTC) |
| `time_msc` / `time_msc_utc` | `i64` | Tick time in milliseconds (server / UTC) |

> `OnSymbolTickData` also carries `terminal_instance_guid_id` — the terminal that emitted the tick.

---

## 🧩 Notes & Tips

* **Reading frames:** loop on `stream.message().await`, match the `oneof`.
* **Unsubscribe** = drop the `Streaming` value.
* **`MT4Sugar::subscribe_quotes`** wraps this into an `mpsc::Receiver<Quote>` of friendly values.
* **Multiple symbols, one stream** — subscribe once with the whole list.

---

## 🔗 Usage Examples

### 1) Print ticks

```rust
use metarpc_mt4::mt4_term_api as pb;

let mut s = account.on_symbol_tick(pb::OnSymbolTickRequest {
    symbol_names: vec!["EURUSD".into(), "GBPUSD".into()],
}).await?;

while let Ok(Some(reply)) = s.message().await {
    if let Some(pb::on_symbol_tick_reply::Response::Data(d)) = reply.response {
        if let Some(t) = d.symbol_tick {
            println!("{:<8} {} / {}", t.symbol, t.bid, t.ask);
        }
    }
}
```

### 2) Stop after N ticks

```rust
use metarpc_mt4::mt4_term_api as pb;

let mut s = account.on_symbol_tick(pb::OnSymbolTickRequest { symbol_names: vec!["EURUSD".into()] }).await?;
let mut n = 0;
while let Ok(Some(reply)) = s.message().await {
    if let Some(pb::on_symbol_tick_reply::Response::Data(_)) = reply.response {
        n += 1;
        if n >= 10 { break; }   // drop(s) on scope exit = unsubscribe
    }
}
```

---

## ⚠️ Pitfalls

* **Select first.** A symbol not in Market Watch produces no ticks — `symbol_select` / `ensure_symbol`.
* **Handle the `Error` arm** — the server can push an error frame.
* **Quiet markets.** No ticks ≠ broken stream; it's just no price change.

---

## 📚 See also

* [quote](../3.%20Symbols_Quotes/quote.md) · [on_trade](on_trade.md) · [on_opened_orders_profit](on_opened_orders_profit.md)
* **Back to:** [Streaming Methods — Overview](Streaming_Methods.Overview.md) · [MT4Account — Master Overview](../MT4Account.Master.Overview.md)
