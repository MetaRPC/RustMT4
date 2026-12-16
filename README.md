# RustMT4 SDK

> Asynchronous, memory-safe Rust SDK for MetaTrader 4 algorithmic trading automation.

[![Docs](https://img.shields.io/badge/docs-RustMT4-blue.svg)](https://metarpc.github.io/RustMT4/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

📄 **Full Documentation**: [https://metarpc.github.io/RustMT4/](https://metarpc.github.io/RustMT4/)

**Connect to MT4.** [Find the Rust MT4 install command and docs](https://mrpc.pro/sdks/rust?lang=en&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=rustmt4_en&platform=mt4#mt4). [Preview the Rust REST request in LiveCodes](https://livecodes.io/?mode=result&config=https://raw.githubusercontent.com/MetaRPC/MetaRPC/0243b5b48ba2d9336d17efe451fc492f5b6d1d2a/request-lab/livecodes.json&htmlAttrs=data-lab%3D%22mt4--rust%22) without a key. To check a [connected MT4 demo terminal](https://mrpc.pro/tutorials/console/mt4-workflow?lang=en&utm_source=github&utm_medium=referral&utm_campaign=mt4_first_read&utm_content=rustmt4_en), run the copied example privately. Keep keys out of the browser editor. [Compare broker server latency](https://mrpc.pro/broker-ping?lang=en&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=rustmt4_en) from Germany and Singapore.

[Check five sample quotes in Rust](https://godbolt.org/clientstate/eyJzZXNzaW9ucyI6W3siaWQiOjEsImxhbmd1YWdlIjoicnVzdCIsInNvdXJjZSI6Ii8vIE1ldGFSUEMgfCBTeW50aGV0aWMgcXVvdGVzIGluIGludGVnZXIgcG9pbnRzLCB0aW1lcyBpbiBtcy4gTm8gYWNjb3VudCBuZWVkZWQuXG5mbiBjaGVjayhiaWQ6IGkzMiwgYXNrOiBpMzIsIGFnZV9tczogaTY0KSAtPiBTdHJpbmcge1xuICAgIGlmIGFnZV9tcyA8IDAgeyByZXR1cm4gXCJmdXR1cmVcIi5pbnRvKCk7IH1cbiAgICBpZiBhZ2VfbXMgPiAyMDAwIHsgcmV0dXJuIFwic3RhbGVcIi5pbnRvKCk7IH1cbiAgICBpZiBhc2sgPCBiaWQgeyByZXR1cm4gXCJjcm9zc2VkXCIuaW50bygpOyB9XG4gICAgZm9ybWF0IShcInNwcmVhZD17fVwiLCBhc2sgLSBiaWQpXG59XG5cbmZuIG1haW4oKSB7XG4gICAgZm9yIChiaWQsIGFzaywgdGltZSkgaW4gW1xuICAgICAgICAoMTA4NDIwLDEwODQzMiw5ODAwKSwgKDEwODQyMCwxMDg0MzIsNzk5OSksXG4gICAgICAgICgxMDg0MzIsMTA4NDIwLDk5MDApLCAoMTA4NDIwLDEwODQzMiwxMDAwMSksXG4gICAgICAgICgxMDg0MjAsMTA4NDIwLDgwMDApLFxuICAgIF0ge1xuICAgICAgICBwcmludGxuIShcInt9XCIsIGNoZWNrKGJpZCwgYXNrLCAxMDAwMCAtIHRpbWUpKTtcbiAgICB9XG59XG4iLCJleGVjdXRvcnMiOlt7ImNvbXBpbGVyIjp7ImlkIjoicjE4NTAiLCJsaWJzIjpbXSwib3B0aW9ucyI6IiJ9LCJzdGRpbiI6IiIsImFyZ3VtZW50cyI6IiJ9XX1dfQ==) in Compiler Explorer. Try changing the age of an MT4 quote. Use synthetic data only. [Local code and 16 language guides](https://github.com/MetaRPC/MetaRPC/tree/main/quote-check).

<details>
<summary>MT4 SDK setup in 16 languages</summary>

[English](https://mrpc.pro/sdks/rust?lang=en&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=rustmt4_en&platform=mt4#mt4) · [Русский](https://mrpc.pro/sdks/rust?lang=ru&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=rustmt4_ru&platform=mt4#mt4) · [中文](https://mrpc.pro/sdks/rust?lang=zh&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=rustmt4_zh&platform=mt4#mt4) · [日本語](https://mrpc.pro/sdks/rust?lang=ja&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=rustmt4_ja&platform=mt4#mt4) · [한국어](https://mrpc.pro/sdks/rust?lang=ko&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=rustmt4_ko&platform=mt4#mt4) · [Español](https://mrpc.pro/sdks/rust?lang=es&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=rustmt4_es&platform=mt4#mt4) · [हिन्दी](https://mrpc.pro/sdks/rust?lang=hi&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=rustmt4_hi&platform=mt4#mt4) · [Français](https://mrpc.pro/sdks/rust?lang=fr&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=rustmt4_fr&platform=mt4#mt4) · [العربية](https://mrpc.pro/sdks/rust?lang=ar&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=rustmt4_ar&platform=mt4#mt4) · [Português](https://mrpc.pro/sdks/rust?lang=pt&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=rustmt4_pt&platform=mt4#mt4) · [ไทย](https://mrpc.pro/sdks/rust?lang=th&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=rustmt4_th&platform=mt4#mt4) · [বাংলা](https://mrpc.pro/sdks/rust?lang=bn&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=rustmt4_bn&platform=mt4#mt4) · [اردو](https://mrpc.pro/sdks/rust?lang=ur&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=rustmt4_ur&platform=mt4#mt4) · [Tiếng Việt](https://mrpc.pro/sdks/rust?lang=vi&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=rustmt4_vi&platform=mt4#mt4) · [Türkçe](https://mrpc.pro/sdks/rust?lang=tr&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=rustmt4_tr&platform=mt4#mt4) · [Bahasa Indonesia](https://mrpc.pro/sdks/rust?lang=id&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=rustmt4_id&platform=mt4#mt4)

</details>

---

## 📦 Installation

The crate is **not** published on crates.io. Clone the repository and add it as a git or path
dependency:

```bash
git clone https://github.com/MetaRPC/RustMT4.git
```

```toml
[dependencies]
metarpc-mt4 = { git = "https://github.com/MetaRPC/RustMT4" }   # or: path = "../RustMT4"
tokio = { version = "1", features = ["full"] }
```

The client talks gRPC over TLS (tonic 0.12 / prost 0.13, generated code vendored in `package/`), so
no `protoc` is needed at build time.

---

## 🏃 How to Run Examples

Clone the repository and run the quickstart example out-of-the-box:

```bash
git clone https://github.com/MetaRPC/RustMT4.git
cd RustMT4

# arguments: <login> <password> <server name> [api_key]
cargo run --example quickstart -- 1234567 password FreshForex-Demo your_api_key_here

# or via the environment (MRPC_API_KEY, MT4_LOGIN, MT4_PASSWORD, MT4_SERVER, MT4_HOST, MT4_PORT):
export MRPC_API_KEY="your_api_key_here"        # Windows PowerShell: $env:MRPC_API_KEY="your_api_key_here"
cargo run --example quickstart
```

Minimal usage (three-layer client — `MT4Sugar` is the shortest path):

```rust
use metarpc_mt4::{MT4Account, MT4Service, MT4Sugar};
use metarpc_mt4::mt4_term_api as pb;

// host + port; MRPC_API_KEY is read from the environment.
// A stable id reuses the same terminal across runs.
let sugar = MT4Sugar::new(MT4Service::new(
        MT4Account::new("mt4.mrpc.pro", 443)
            .with_id(MT4Account::stable_terminal_id("my-strategy-1")),
    ))
    .set_defaults(1, 20, "my-strategy-1");          // magic, slippage (points), comment

sugar.connect_by_server_name(login, &password, "FreshForex-Demo", Some("my-strategy-1"), 120).await?;

let acc = sugar.get_account_info().await?;          // acc.balance, acc.currency, acc.trade_mode.is_demo()
let q   = sugar.last_quote("EURUSD").await?;         // q.bid / q.ask
let bars = sugar.bars("EURUSD", pb::EnumQuoteHistoryTimeframe::QhPeriodM1 as i32, 50).await?;

let res = sugar.buy_market("EURUSD", 0.01, None, None).await?;
sugar.modify_sl_tp_by_pips(res.ticket, Some(20.0), Some(40.0)).await?;   // 20-pip SL, 40-pip TP
sugar.close(res.ticket, None).await?;
```

Layers: **MT4Account** (raw gRPC) → **MT4Service** (friendly args) → **MT4Sugar** (one-liners). Drop down a level any time with `sugar.service()` / `service.account()`.

---

## 🔑 API Key & Authentication

Connecting to MetaRPC production endpoints (`mt4.mrpc.pro:443`) requires an API key:

1. **Sign Up**: Create an account for free at [https://mrpc.pro/signup](https://mrpc.pro/signup?lang=en&utm_source=github&utm_medium=referral&utm_campaign=sdk_readme_signup&utm_content=rustmt4_en).
2. **Generate API Key**: In your MetaRPC Portal dashboard at [https://mrpc.pro/my](https://mrpc.pro/my), go to **API Keys** to generate and copy your personal API token.
3. **Configure Connection**: Pass your API key / token along with the server address (`mt4.mrpc.pro:443`) in your connection settings.

---

## 🆔 Automatic Account ID & Authentication

MetaRPC endpoints route calls using a terminal session identifier (`id`):
- When connecting via `Connect` / `ConnectEx`, the server automatically generates and returns a session GUID (`terminalInstanceGuid`).
- The SDK automatically captures this session ID and attaches both the `id` and `APIKey` headers on all subsequent calls (`AccountSummary`, `OrderSend`, streaming, etc.) — no manual `GetId` or `curl` calls required.
- Provide your API key via the `MRPC_API_KEY` environment variable (or `api_key` in `settings.json`); the SDK sends it on every call.

## 🌐 Production Endpoints

| Environment | Host | Port | Protocol |
| :--- | :--- | :--- | :--- |
| **Production** | `mt4.mrpc.pro` | `443` | TLS / gRPC |
| **Staging** | `mt4-stg.mrpc.pro` | `443` | TLS / gRPC |
| **Direct API UI (Swagger)** | `https://mt4.mrpc.pro/apiui` | `443` | HTTPS |

The examples read the gateway from `host` / `port` in `examples/0_common/settings.json`
(or the `MT4_HOST` / `MT4_PORT` env vars); it defaults to `mt4.mrpc.pro:443`. Point it at
`mt4-stg.mrpc.pro` to use a staging API key.
| **Portal Dashboard** | `https://mrpc.pro/my` | `443` | HTTPS |
| **Registration / API Key** | `https://mrpc.pro/signup` | `443` | HTTPS |

---

## 📄 Documentation & Guides

Explore comprehensive documentation at [https://metarpc.github.io/RustMT4/](https://metarpc.github.io/RustMT4/):
- 🚀 **Quick Start & First Project**
- 🔑 **Authentication & API Keys**
- 📡 **Live Market Data & gRPC Streaming**
- 💼 **Account Management & Order Execution**
- 📊 **Return Codes & Error Handling Reference**
