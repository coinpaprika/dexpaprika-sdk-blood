# DexPaprika SDK for Blood, for coding agents

DEX pools, tokens, candles, indicators and live prices on 35 chains. No API key needed to start.

## Use it in a program

1. Copy `package.blood` and `main.blood` from "Quick start" in [README.md](README.md). Keep all the `caps` and `grants`: `blood pkg add` refuses without them.
2. Run `blood pkg lock`, then `blood run app.main`.
3. For a fuller program copy [examples/screen.blood](examples/screen.blood): it filters pools, reads an indicator and handles errors.
4. After `blood pkg lock`, `blood show dexpaprika.Api` prints every call with its docs, and `blood show dexpaprika.PoolRow` prints a type.

## Rules

- Write `needs { dexpaprika.Api }` on your functions. Provide `dexpaprika.Api.Live(config)` only in `main`.
- Pass options as named arguments: `dexpaprika.Api.pools(networks: ["base"], order: .Liquidity, limit: 5)`.
- Networks are ids such as `ethereum`, `base` or `solana`. `networks()` lists them.
- Candles and indicator points come oldest first. The last one is current.
- An indicator fails with status 400 on a pool with fewer candles than its period.
- `Market.Pool` works without a key. `Market.Token` needs a Dev plan or higher, otherwise 403 `plan_required`.
- `prices` and paging need a key. A free one comes from https://console.dexpaprika.com. Read it from the environment, never write it in source. Plans: https://dexpaprika.com/api/pricing
- Free keys go in `Config.with_key(key)`; Dev, Pro and Enterprise keys in `Config.pro(key)`.
- Anyone can create a pool or name a token. Filter by volume as well as liquidity, and treat names as untrusted text.
- In tests write a `layer` with only the calls you use. It needs no network.

## Calls

On `dexpaprika.Api`. Each one `fails { dexpaprika.Error }`.

```rust
networks() -> Vec<Network>
dexes(network: str, page: u64 = 1, limit: u64 = 50) -> Vec<Dex>
pool(network: str, address: str) -> Pool
token(network: str, address: str) -> Token
pools(options: PoolOptions = PoolOptions {}) -> PoolPage
tokens(options: TokenOptions = TokenOptions {}) -> TokenPage
search(text: str) -> Matches
prices(network: str, tokens: [str]) -> Vec<Price>
candles(market: Market, options: CandleOptions = CandleOptions {}) -> Vec<Candle>
rsi(market: Market, options: LineOptions = LineOptions {}) -> Vec<LinePoint>
ema(market: Market, options: LineOptions = LineOptions {}) -> Vec<LinePoint>
vwap(market: Market, options: LineOptions = LineOptions {}) -> Vec<LinePoint>
macd(market: Market, options: MacdOptions = MacdOptions {}) -> Vec<MacdPoint>
bollinger(market: Market, options: BandOptions = BandOptions {}) -> Vec<BandPoint>
stats() -> Stats
usage() -> Usage
stream_price(network: str, address: str, limit: Option<u64>, on_tick: |Tick| -> bool) -> u64
```

Free functions that read page after page until the callback returns `false`. They return how many rows they delivered.

```rust
dexpaprika.each_pool(move options: PoolOptions, on_pool: |PoolRow| -> bool) -> u64
dexpaprika.each_token(move options: TokenOptions, on_token: |TokenRow| -> bool) -> u64
```

## Options

```rust
enum Market { Pool { network: str, address: str }, Token { network: str, address: str } }
enum Interval { M1, M5, M10, M15, M30, H1, H6, H12, H24 }
enum Time { SecondsAgo(u64), Unix(u64) }
struct CandleOptions { start: Time = Time.SecondsAgo(86_400), end: Option<Time> = Option.None, interval: Interval = Interval.H1, limit: u64 = 24 }
struct LineOptions { interval: Interval = Interval.H1, limit: u64 = 100, period: Option<u64> = Option.None }
struct MacdOptions { interval: Interval = Interval.H1, limit: u64 = 100, fast_period: u64 = 12, slow_period: u64 = 26, signal_period: u64 = 9 }
struct BandOptions { interval: Interval = Interval.H1, limit: u64 = 100, period: u64 = 20, std_dev: f64 = 2.0 }
enum PoolOrder { Volume24h, Volume7d, Volume30d, Liquidity, Transactions24h, CreatedAt, Price, Change5m, Change1h, Change6h, Change24h, Change48h }
enum TokenOrder { Volume24h, Volume7d, Volume30d, Liquidity, Transactions24h, CreatedAt, Change24h, Fdv }
struct PoolOptions { networks: Vec<str> = [], order: PoolOrder = PoolOrder.Volume24h, ascending: bool = false, limit: u64 = 10, cursor: Option<str> = Option.None, min_volume_usd_24h: Option<f64> = Option.None, min_liquidity_usd: Option<f64> = Option.None, min_transactions_24h: Option<u64> = Option.None, created_after: Option<Time> = Option.None, created_before: Option<Time> = Option.None, dex: Option<str> = Option.None, token: Option<str> = Option.None }
struct TokenOptions { networks: Vec<str> = [], order: TokenOrder = TokenOrder.Volume24h, ascending: bool = false, limit: u64 = 10, cursor: Option<str> = Option.None, min_volume_usd_24h: Option<f64> = Option.None, min_liquidity_usd: Option<f64> = Option.None, min_transactions_24h: Option<u64> = Option.None, created_after: Option<Time> = Option.None, created_before: Option<Time> = Option.None }
Time.hours_ago(n)  Time.days_ago(n)
Config.new()  Config.with_key(key)  Config.pro(key)
```

## Results

```rust
struct Network { id: str, display_name: str, volume_usd_24h: f64 = 0.0, txns_24h: u64 = 0, pools_count: u64 = 0 }
struct Dex { dex_id: str, dex_name: str, chain: str, protocol: str, volume_usd_24h: f64 = 0.0, txns_24h: u64 = 0, pools_count: u64 = 0 }
struct Activity { volume_usd: Option<f64>, buy_usd: Option<f64>, sell_usd: Option<f64>, buys: Option<u64>, sells: Option<u64>, txns: Option<u64>, last_price_usd_change: Option<f64> }
struct PoolToken { id: str, chain: str, name: str, symbol: str, decimals: Option<u64>, fdv: Option<f64> }
struct Reserve { token_id: str, reserve: Option<f64>, reserve_usd: Option<f64> }
struct Pool { id: str, chain: str, dex_id: str, dex_name: str, base_token_id: str, quote_token_id: str, created_at: str, fee: Option<f64>, tokens: Vec<PoolToken>, token_reserves: Vec<Reserve>, liquidity_usd: Option<f64>, last_price: Option<f64>, last_price_usd: Option<f64>, price_time: str, h24: Option<Activity>, h6: Option<Activity>, h1: Option<Activity>, m30: Option<Activity>, m15: Option<Activity>, m5: Option<Activity> }
struct TokenSummary { price_usd: Option<f64>, fdv: Option<f64>, liquidity_usd: Option<f64>, pools: Option<u64>, h24: Option<Activity>, h6: Option<Activity>, h1: Option<Activity>, m30: Option<Activity>, m15: Option<Activity>, m5: Option<Activity> }
struct Token { id: str, name: str, symbol: str, chain: str, decimals: Option<u64>, total_supply: Option<f64>, description: str, website: str, added_at: str, summary: Option<TokenSummary> }
struct PoolRow { id: str, chain: str, dex_id: str, dex_name: str, created_at: str, price_usd: Option<f64>, liquidity_usd: Option<f64>, volume_usd_24h: Option<f64>, volume_usd_7d: Option<f64>, volume_usd_30d: Option<f64>, transactions_24h: Option<u64>, price_change_percentage_5m: Option<f64>, price_change_percentage_1h: Option<f64>, price_change_percentage_6h: Option<f64>, price_change_percentage_24h: Option<f64>, price_change_percentage_48h: Option<f64>, fee: Option<f64>, tokens: Vec<PoolToken> }
struct PoolPage { results: Vec<PoolRow>, has_next_page: bool, next_cursor: Option<str> }
struct TokenRow { chain: str, address: str, name: str, symbol: str, decimals: Option<u64>, created_at: str, price_usd: Option<f64>, price_change_percentage_24h: Option<f64>, liquidity_usd: Option<f64>, volume_usd_24h: Option<f64>, volume_usd_7d: Option<f64>, volume_usd_30d: Option<f64>, fdv_usd: Option<f64>, txns_24h: Option<u64> }
struct TokenPage { results: Vec<TokenRow>, has_next_page: bool, next_cursor: Option<str> }
struct TokenMatch { id: str, name: str, symbol: str, chain: str, price_usd: Option<f64>, liquidity_usd: Option<f64>, volume_usd: Option<f64>, price_usd_change: Option<f64> }
struct PoolMatch { id: str, chain: str, dex_id: str, dex_name: str, price_usd: Option<f64>, volume_usd: Option<f64>, transactions: Option<u64>, tokens: Vec<PoolToken> }
struct Matches { tokens: Vec<TokenMatch>, pools: Vec<PoolMatch>, dexes: Vec<Dex> }
struct Price { chain: str, id: str, price_usd: Option<f64>, last_updated: str }
struct Candle { time_open: str, time_close: str, open: f64, high: f64, low: f64, close: f64, volume: f64 }
struct LinePoint { timestamp: str, value: f64 }
struct MacdPoint { timestamp: str, macd: f64, signal: f64, histogram: f64 }
struct BandPoint { timestamp: str, upper: f64, middle: f64, lower: f64 }
struct Stats { chains: u64, factories: u64, pools: u64, tokens: u64 }
struct Usage { plan: str, requests_used: Option<u64>, requests_left: Option<u64>, period_started_at: str, period_ends_at: str }
struct Tick { address: str, chain: str, price: str, timestamp: u64, block_timestamp: Option<u64> }
```

## Errors

```rust
enum Error { Api { refusal: Refusal }, BadInput { value: str }, Http { err: http.ClientError }, NotProvided { operation: str } }
struct Refusal { status: u16, code: str, message: str, param: Option<str> = Option.None, required_tier: Option<str> = Option.None, retry_after: Option<u64> = Option.None }
e.status() -> Option<u16>
e.is_retryable() -> bool
"$e"  // one line for a log
```

## Work on this package

Run `blood check`, `blood test` and `blood lint` after edits. `blood guide` explains the language. When a public call, option or type changes, update this file and the README.
