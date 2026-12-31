# DexPaprika SDK for Blood

DEX pools, tokens, prices, candles and live price streams across 35 blockchains, for programs written in [Blood](https://blood-lang.org). You can start without an API key.

> Blood is early pre-alpha and changes between releases, so this package does too. It is built and tested with Blood 0.0.28, on macOS (Apple silicon) and Linux. Pin a tag, and don't put it in production yet.

## Install

Blood packages come straight from Git tags. Add this to `package.blood`, then run `blood pkg lock`:

```blood
Package {
    name: "app"
    entry: "app.main"
    deps: [
        Dep {
            name: "dexpaprika"
            source: .Git { url: "https://github.com/coinpaprika/dexpaprika-sdk-blood.git", tag: "v0.1.0" }
            caps: [.Clock, .Fs, .Net, .Process, .Random, .Scheduler]
        }
        Dep { name: "http", source: .Blood, caps: [.Clock, .Fs, .Net, .Process, .Random, .Scheduler] }
        Dep { name: "tls.awslc", source: .Blood, allow_ffi: true, caps: [.Fs, .Random] }
    ]
    grants: [
        Grant { via: ["http", "schedule"], source: .Blood, caps: [.Clock] }
        Grant { via: ["http", "tls"], source: .Blood, caps: [.Fs] }
        Grant { via: ["http", "tls.io"], source: .Blood, caps: [.Fs, .Net] }
    ]
}
```

The capabilities are the ones Blood's own `http` package asks for. This package opens no sockets and reads no files by itself: it only calls the `http.Client` you provide.

## Quick start

`main.blood`:

```blood
namespace app

pub fn main() -> u8 {
    provide { tls.awslc.Sys, tls.awslc.Live, http.Client.Host } {
        let dp = dexpaprika.Client.new()
        let weth = "0xc02aaa39b223fe8d0a0e5c4f27ead9083c756cc2"
        let token = dp.token("ethereum", weth) catch { e => { std.sys.Stdio.eprintln("$e"); return 1 } }
        if token.summary is .Some(s) && s.price_usd is .Some(price) {
            std.sys.Stdio.eprintln("${token.symbol}: $$$price")
        }
        0
    }
}
```

`blood run app.main` prints a line like `WETH: $1634.8978165616634`.

## Live prices

```blood
let sol = "So11111111111111111111111111111111111111112"
let updates = dp.stream_price("solana", sol, .Some(10)) { tick =>
    std.sys.Stdio.eprintln("${tick.timestamp}  $$${tick.price}")
    true // return false to stop early
}?
```

Without a key you can stream a set of preview tokens, SOL among them. A free key opens the rest. The stream doesn't reconnect by itself. When the call returns, call it again.

## What it covers

| Call | Returns |
| --- | --- |
| `networks()`, `dexes(network)`, `stats()` | What DexPaprika indexes |
| `pools(search)`, `pools_on(network, search)` | Pools by volume, liquidity, age or price change |
| `tokens(search)`, `tokens_on(network, search)` | Tokens by the same filters |
| `pool(network, address)`, `token(network, address)` | One pool or token in full |
| `prices(network, tokens)` | Prices of several tokens at once (needs a key) |
| `pool_candles(...)`, `token_candles(...)` | OHLCV candles (token candles need a Dev plan or higher) |
| `pool_indicator(...)`, `token_indicator(...)` | RSI, EMA, MACD, Bollinger Bands, VWAP (for a token, Dev or higher) |
| `search(text)` | Tokens, pools and DEXes by name, symbol or address |
| `stream_price(...)` | Live price of one token |
| `usage()` | Plan and remaining quota |

Pool transactions, and the transaction, reserve and candle streams, aren't wrapped yet. The [API docs](https://docs.dexpaprika.com) describe them.

Filters are plain fields, and you set the ones you need:

```blood
let page = dp.pools_on("base", dexpaprika.Search {
    limit: .Some(10),
    liquidity_usd_min: .Some(100_000.0),
    order_by: "created_at",
})?
```

To read the next page, send the same search with `cursor` set to `page.next_cursor`.

## API keys

```blood
let dp = dexpaprika.Client.with_key(key) // free key
let dp = dexpaprika.Client.pro(key)      // Dev, Pro and Enterprise keys
```

A free key from [console.dexpaprika.com](https://console.dexpaprika.com) raises the limits. Dev, Pro and Enterprise keys have their own hosts, and `Client.pro` uses them. Plans and current limits are on the [pricing page](https://dexpaprika.com/api/pricing). `Client` can't be printed, which keeps the key out of your logs.

## Errors

Every call fails with one type, `dexpaprika.Error`:

- `Api { status, code, message, required_tier }`: the API answered with an error. `code` is machine-readable, such as `not_found`, `invalid_param` or `plan_required`.
- `BadInput { value }`: the network or address was empty, `.` or `..`, so nothing was sent.
- `Http { err }`: no usable answer, because of DNS, TLS, a timeout or a body that didn't decode.

Print it with `"$e"`, or match on it:

```blood
let pool = dp.pool("base", address) catch {
    e => { if e.status() is .Some(404) { return }; fail e }
}
```

## Security

- TLS certificates are checked, and plain `http://` is refused, by Blood's `http.Client.Host`. It follows no redirects, so your key goes only to the host you set.
- Error text never contains your key, and control characters are stripped from it.
- Token names and symbols are written by whoever deployed the token. Escape them before you put them in HTML, a terminal or a prompt.

Report a vulnerability as described in [SECURITY.md](SECURITY.md).

## Testing your code

Calls need only the `http.Client` service, so your tests can swap the network for Blood's stub:

```blood
test "reads the chain count" {
    provide { http.Client.Stub(.empty()) } {
        http.ClientStubCtrl.on_get("/stats", 200, r#"{"chains":35,"factories":1,"pools":2,"tokens":3}"#)
        assert dexpaprika.Client.new().stats()?.chains == 35
    }
}
```

## Examples

```bash
git clone https://github.com/coinpaprika/dexpaprika-sdk-blood && cd dexpaprika-sdk-blood
blood run examples.pools.main -- base   # busiest pools on a network
blood run examples.price.main           # live SOL price
blood run examples.check.main           # every endpoint once
```

## Links

- API docs: https://docs.dexpaprika.com
- Free API key: https://console.dexpaprika.com
- Plans and limits: https://dexpaprika.com/api/pricing
- Other SDKs: [TypeScript](https://github.com/coinpaprika/dexpaprika-sdk-ts), [Go](https://github.com/coinpaprika/dexpaprika-sdk-go), [Python](https://github.com/coinpaprika/dexpaprika-sdk-python), [PHP](https://github.com/coinpaprika/dexpaprika-sdk-php)
- MCP server for AI assistants: [dexpaprika-mcp](https://github.com/coinpaprika/dexpaprika-mcp)

Found a bug, or a new Blood release broke the build? Open an issue.

## License

MIT
