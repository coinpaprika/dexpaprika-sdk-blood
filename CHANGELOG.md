# Changelog

## 0.1.1

- Pool and token search results carry names and symbols. Before, a pool's tokens and every token row had an address only.
- Optional fields of the result types default to `Option.None`, so a test row needs only the fields it uses.
- New example: `examples/screen.blood`, busy pools and their RSI.
- `AGENTS.md` lists every call, option and type for coding agents.

## 0.1.0

First release, for Blood 0.0.28.

- `dexpaprika.Api`, a service with one operation per endpoint: networks, DEXes, pools, tokens, prices, candles, RSI, EMA, VWAP, MACD, Bollinger Bands, search, stats and usage.
- `stream_price`: live price of one token.
- `each_pool` and `each_token` read search results page after page.
- Test layers need only the operations your code uses.
