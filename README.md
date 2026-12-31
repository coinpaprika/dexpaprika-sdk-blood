![DexPaprika Blood SDK](assets/banner.png)

[![CI](https://github.com/coinpaprika/dexpaprika-sdk-blood/actions/workflows/ci.yml/badge.svg)](https://github.com/coinpaprika/dexpaprika-sdk-blood/actions/workflows/ci.yml) [![Release](https://img.shields.io/github/v/tag/coinpaprika/dexpaprika-sdk-blood?label=release&color=00c45a)](https://github.com/coinpaprika/dexpaprika-sdk-blood/releases) [![Blood 0.0.28](https://img.shields.io/badge/Blood-0.0.28-b3122b)](https://blood-lang.org) [![MIT](https://img.shields.io/badge/license-MIT-555)](LICENSE)

# DexPaprika SDK for Blood

DEX pools, tokens, prices, candles, indicators and live prices across 35 blockchains, for programs written in [Blood](https://blood-lang.org). You can start without an API key.

![Terminal: a Blood program lists busy pools on Base with their RSI, another is compiled and prints the live SOL price](assets/demo.gif)

**Using a coding agent?** Paste this:

```text
Use the DexPaprika SDK for Blood: https://github.com/coinpaprika/dexpaprika-sdk-blood
Read its AGENTS.md first.
```

> [!WARNING]
> Blood is early pre-alpha and changes between releases, so this package does too. It is tested with Blood 0.0.28 on macOS (Apple silicon) and Linux. Pin a tag, and don't use it in production yet.

## Quick start

**1.** Put this in `package.blood` and run `blood pkg lock`:

```rust
Package {
    name: "app"
    entry: "app.main"
    deps: [
        Dep {
            name: "dexpaprika"
            source: .Git {
                url: "https://github.com/coinpaprika/dexpaprika-sdk-blood.git"
                tag: "v0.1.1"
            }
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

The capabilities are the ones Blood's own `http` package asks for. This package opens no sockets and reads no files: it calls the `http.Client` you provide.

**2.** Put this in `main.blood` and run `blood run app.main`:

```rust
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

It prints a line like `WETH: $1634.8978165616634`. A function says it needs `dexpaprika.Api`, and `main` decides once which key and transport it gets.

## What it covers

| Call | What you get |
| --- | --- |
| `pools(...)`, `tokens(...)` | Pools and tokens by volume, liquidity, age or price change, with filters |
| `pool(network, address)`, `token(network, address)` | One pool or token in full |
| `candles(market)` | OHLCV candles of a pool or a token |
| `rsi`, `ema`, `vwap`, `macd`, `bollinger` | Indicators of a pool or a token |
| `stream_price(...)` | Live price of one token |
| `prices(network, tokens)` | Prices of several tokens at once. Needs a key, a free one is enough |
| `search(text)` | Tokens, pools and DEXes by name, symbol or address |
| `networks()`, `dexes(network)`, `stats()` | What DexPaprika indexes |
| `usage()` | Your plan and remaining quota |

Candles and indicators of a token need a Dev plan or higher; those of a pool don't. Pool transactions and the other streams aren't wrapped yet, see the [API docs](https://docs.dexpaprika.com).

## Find pools, then look closer

Options are named and have defaults. Choices are enums, so a wrong interval doesn't compile.

```rust
let page = dexpaprika.Api.pools(
    networks: ["base"],
    order: .Volume24h,
    min_volume_usd_24h: .Some(1_000_000.0),
    min_liquidity_usd: .Some(1_000_000.0),
    limit: 5,
)?
let market = dexpaprika.Market.Pool { network: "base", address: page.results[0].id.clone() }
let rsi = dexpaprika.Api.rsi(market, interval: .H1, period: .Some(14))?
let candles = dexpaprika.Api.candles(market, interval: .M15, limit: 96)?
```

Points and candles come oldest first. A pool too young for the period you ask for fails with status 400. [`examples/screen.blood`](examples/screen.blood) is the full program from the recording, with that case handled.

Anyone can create a pool on a DEX, so filter by volume as well as liquidity.

<details>
<summary><b>Read more than one page</b></summary>

`each_pool` and `each_token` read page after page. Return `false` to stop:

```rust
let options = dexpaprika.PoolOptions { networks: ["base"], limit: 100 }
let count = dexpaprika.each_pool(move options) { pool =>
    std.sys.Stdio.eprintln(pool.id)
    true
}?
```

Paging needs an API key, and your plan sets how many pages you can read.

</details>

## Live prices

```rust
let sol = "So11111111111111111111111111111111111111112"
let updates = dexpaprika.Api.stream_price("solana", sol, .Some(10)) { tick =>
    std.sys.Stdio.eprintln("${tick.timestamp}  $$${tick.price}")
    true // return false to stop early
}?
```

Without a key you can stream a set of preview tokens, SOL among them. A free key opens the rest. The stream doesn't reconnect by itself. When the call returns, call it again.

## API keys

| Config | For |
| --- | --- |
| `Config.new()` | No key |
| `Config.with_key(key)` | A free key from [console.dexpaprika.com](https://console.dexpaprika.com), which raises the limits |
| `Config.pro(key)` | A Dev, Pro or Enterprise key. It also switches to the hosts of these plans |

Current limits are on the [pricing page](https://dexpaprika.com/api/pricing).

## Errors and retries

Every call fails with `dexpaprika.Error`. Print it with `"$e"`, ask `e.status()` or `e.is_retryable()`, or match on it:

| Error | When |
| --- | --- |
| `Api { refusal }` | The API said no. `refusal` has `status`, `code`, `message` and, when they apply, `param`, `required_tier`, `retry_after` |
| `BadInput { value }` | The network or address was empty, `.` or `..`. Nothing was sent |
| `Http { err }` | DNS, TLS, a timeout, or a body that didn't decode |
| `NotProvided { operation }` | A test layer left this call out |

<details>
<summary><b>Retry automatically</b></summary>

Blood's `http` has a layer for that, which also respects `Retry-After`. Put it before `Api.Live`:

```rust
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

</details>

## Test your code offline

Write a layer with only the calls your code uses, and only the fields it reads. No network, no JSON:

```rust
layer Fixed: dexpaprika.Api {
    fn pools(options: dexpaprika.PoolOptions) -> dexpaprika.PoolPage fails { dexpaprika.Error } {
        let pool = dexpaprika.PoolRow { id: "0xpool", chain: "base", dex_id: "uniswap_v3", volume_usd_24h: .Some(5.0) }
        dexpaprika.PoolPage { results: [pool] }
    }
}

test "finds the busiest pool" {
    provide { Fixed } {
        assert dexpaprika.Api.pools(networks: ["base"])?.results[0].id == "0xpool"
    }
}
```

## Run the examples

```bash
git clone https://github.com/coinpaprika/dexpaprika-sdk-blood && cd dexpaprika-sdk-blood
blood run examples.screen.main -- base  # busy pools and their RSI
blood run examples.pools.main -- base   # busiest pools
blood run examples.price.main           # live SOL price
blood run examples.check.main           # every endpoint once
```

## Security

- TLS certificates are checked, and plain `http://` is refused, by Blood's `http.Client.Host`. It follows no redirects, so your key goes only to the host you set.
- The key is a `std.Redacted` value. Error text never contains it, and control characters are stripped from it.
- Token names and symbols are written by whoever deployed the token. Escape them before you put them in HTML, a terminal or a prompt.

Report a vulnerability as described in [SECURITY.md](SECURITY.md).

## Links

- API docs: https://docs.dexpaprika.com
- Free API key: https://console.dexpaprika.com
- Plans and limits: https://dexpaprika.com/api/pricing
- Other SDKs: [TypeScript](https://github.com/coinpaprika/dexpaprika-sdk-ts), [Go](https://github.com/coinpaprika/dexpaprika-sdk-go), [Python](https://github.com/coinpaprika/dexpaprika-sdk-python), [PHP](https://github.com/coinpaprika/dexpaprika-sdk-php)
- MCP server for AI assistants: [dexpaprika-mcp](https://github.com/coinpaprika/dexpaprika-mcp)

Found a bug, or a new Blood release broke the build? Open an issue.

## License

MIT
