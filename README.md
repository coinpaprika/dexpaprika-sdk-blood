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

A function says it needs `dexpaprika.Api`. You choose the key and the transport once, in `main`:

```blood
namespace app

fn price(network: str, address: str) -> Option<f64> needs { dexpaprika.Api } fails { dexpaprika.Error } {
    let token = dexpaprika.Api.token(network, address)?
    let .Some(summary) = token.summary else { return .None }
    summary.price_usd
}

pub fn main() -> u8 fails { std.sys.IoError } {
    provide { tls.awslc.Sys, tls.awslc.Live, http.Client.Host, dexpaprika.Api.Live(dexpaprika.Config.new()) } {
        let weth = "0xc02aaa39b223fe8d0a0e5c4f27ead9083c756cc2"
        let usd = price("ethereum", weth) catch { e => { std.sys.Stdio.eprintln("$e"); return 1 } }
        std.sys.Stdio.write_out("WETH: $$${usd ?? 0.0}\n")?
        0
    }
}
```

`blood run app.main` prints a line like `WETH: $1634.8978165616634`.

## What it covers

| Operation | Returns |
| --- | --- |
| `networks()`, `dexes(network)`, `stats()` | What DexPaprika indexes |
| `pools(options)`, `tokens(options)` | Pools and tokens by volume, liquidity, age or price change |
| `pool(network, address)`, `token(network, address)` | One pool or token in full |
| `prices(network, tokens)` | Prices of several tokens at once (needs a key) |
| `candles(market)` | OHLCV candles of a pool or a token |
| `rsi`, `ema`, `vwap`, `macd`, `bollinger` | Indicators of a pool or a token |
| `search(text)` | Tokens, pools and DEXes by name, symbol or address |
| `stream_price(...)` | Live price of one token |
| `usage()` | Plan and remaining quota |

Candles and indicators of a token need a Dev plan or higher; those of a pool don't. Pool transactions, and the transaction, reserve and candle streams, aren't wrapped yet. The [API docs](https://docs.dexpaprika.com) describe them.

## Options

Options are named fields with defaults, and choices are enums, so a wrong interval doesn't compile:

```blood
let page = dexpaprika.Api.pools(
    networks: ["base"],
    order: .CreatedAt,
    min_liquidity_usd: .Some(100_000.0),
)?
let candles = dexpaprika.Api.candles(.Pool { network: "base", address: page.results[0].id.clone() }, interval: .M15, limit: 96)?
```

`each_pool` and `each_token` read page after page. Return `false` to stop:

```blood
let options = dexpaprika.PoolOptions { networks: ["base"], limit: 100 }
let count = dexpaprika.each_pool(move options) { pool =>
    std.sys.Stdio.eprintln(pool.id)
    true
}?
```

Paging needs an API key, and your plan sets how many pages you can read.

## Live prices

```blood
let sol = "So11111111111111111111111111111111111111112"
let updates = dexpaprika.Api.stream_price("solana", sol, .Some(10)) { tick =>
    std.sys.Stdio.eprintln("${tick.timestamp}  $$${tick.price}")
    true // return false to stop early
}?
```

Without a key you can stream a set of preview tokens, SOL among them. A free key opens the rest. The stream doesn't reconnect by itself. When the call returns, call it again.

## API keys

- `Config.new()`: no key
- `Config.with_key(key)`: a free key from [console.dexpaprika.com](https://console.dexpaprika.com), which raises the limits
- `Config.pro(key)`: a Dev, Pro or Enterprise key. These plans have their own hosts, and `Config.pro` uses them.

Plans and current limits are on the [pricing page](https://dexpaprika.com/api/pricing).

## Errors and retries

Every call fails with one type, `dexpaprika.Error`. Print it with `"$e"`, ask `e.status()` or `e.is_retryable()`, or match on it:

- `Api { refusal }`: the API answered with an error. `refusal` holds `status`, `code` (such as `not_found` or `plan_required`), `message`, and when they apply `param`, `required_tier` and `retry_after`.
- `BadInput { value }`: the network or address was empty, `.` or `..`, so nothing was sent.
- `Http { err }`: no usable answer, because of DNS, TLS, a timeout or a body that didn't decode.
- `NotProvided { operation }`: a test layer left this operation out.

This package doesn't retry by itself. Blood's `http` has a layer for that, which also respects `Retry-After`. Put it before `Api.Live`:

```blood
provide {
    tls.awslc.Sys,
    tls.awslc.Live,
    http.Client.Host,
    http.Client.Retry(http.RetryConfig.backoff(attempts: 4)),
    dexpaprika.Api.Live(dexpaprika.Config.new()),
} {
    run()
}
```

## Testing your code

Write a layer with only the operations your code uses. No network and no JSON:

```blood
layer Fixed: dexpaprika.Api {
    fn stats() -> dexpaprika.Stats fails { dexpaprika.Error } {
        dexpaprika.Stats { chains: 35, factories: 1, pools: 2, tokens: 3 }
    }
}

test "reads the chain count" {
    provide { Fixed } {
        assert dexpaprika.Api.stats()?.chains == 35
    }
}
```

## Security

- TLS certificates are checked, and plain `http://` is refused, by Blood's `http.Client.Host`. It follows no redirects, so your key goes only to the host you set.
- The key is a `std.Redacted` value. Error text never contains it, and control characters are stripped from it.
- Token names and symbols are written by whoever deployed the token. Escape them before you put them in HTML, a terminal or a prompt.

Report a vulnerability as described in [SECURITY.md](SECURITY.md).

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
