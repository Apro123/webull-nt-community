# webull-nt-community

> [!IMPORTANT]
> This is an independent community project. It is not affiliated with, endorsed by, or supported
> by Nautech Systems Pty Ltd or the official NautilusTrader project, and it is not an official
> Webull product. Webull and NautilusTrader are trademarks of their respective owners.

A public fork of [nautilus_trader](https://github.com/nautechsystems/nautilus_trader) (based on
upstream release `2.0.0rc10` / Rust crates `0.69.0`) that adds a **Webull market data adapter**.
This fork's package version is `2.0.0rc10+w.0.1` (`w` = Webull, `0.1` = fork revision on that
upstream RC). Everything else is unmodified upstream code. For the engine itself - architecture,
installation, tutorials, security policy - read the
[official repository](https://github.com/nautechsystems/nautilus_trader) and the
[documentation](https://nautilustrader.io/docs/); they are not duplicated here.

## Webull status

Feature universe: [Market Data API](https://developer.webull.com/apis/docs/market-data-api/overview),
[Trade API](https://developer.webull.com/apis/docs/trade-api/overview). Scope so far is **US
stocks/ETFs**, plus US futures historical bars and a Rust instrument provider for stocks
and crypto.

### Done

| Area                                  | Notes                                                                                                                                         |
| :------------------------------------ | :-------------------------------------------------------------------------------------------------------------------------------------------- |
| Signed REST client                    | HMAC-SHA1 per the Webull spec; app key/secret, optional 2FA access token; 60 req/min self-throttle, retry with backoff honoring `Retry-After` |
| Snapshot quotes (`get_snapshot`)      | Real-time stock/ETF quotes as `QuoteTick` objects                                                                                             |
| Trade ticks (`get_ticks`)             | Recent trades as `TradeTick` objects, count-limited                                                                                           |
| Historical bars (`get_history_bars`)  | `M1`-`M240`, `D`, `W`, `M`; backwards paging with dedupe; `PRE,RTH,ATH` session filter; US futures categories use the futures bars path       |
| Live data client (`WebullDataClient`) | Polling `DataClient` for quotes/trades/bars, registered through `WebullDataClientFactory` and `WebullDataClientConfig`                        |
| Python bindings                       | `WebullHistoricalClient`, `WebullDataClientConfig`, `WebullDataClientFactory`, `Timespan`                                                     |
| Instrument provider                   | Rust `WebullInstrumentProvider` loads stock and crypto instruments over REST; not registered on the live client or exposed to Python          |
| Backtest example                      | [`examples/backtest/equity_ema_cross_aapl_webull.py`](examples/backtest/equity_ema_cross_aapl_webull.py)                                      |
| Catalog bulk download                 | [`scripts/webull_bulk_download.py`](scripts/webull_bulk_download.py), incremental gap fill into a Parquet catalog                             |
| Tests                                 | Rust unit + mock-server integration tests; Python unit tests; live sandbox smoke tests (skipped without credentials)                          |
| Documentation                         | [Adapter guide](docs/integrations/webull.md), [data guide](docs/integrations/webull_data.md)                                                  |

### Needs to be done

| Area                                            | Status      | Notes                                                                |
| :---------------------------------------------- | :---------- | :------------------------------------------------------------------- |
| Market data streaming (MQTT/WebSocket)          | Not started | Real-time push instead of REST polling                               |
| Options, crypto, event contracts                | Not started | Categories beyond stocks/ETFs and futures historical bars            |
| Order book depth (L2, overnight depth)          | Not started | Requires the venue's TotalView entitlements                          |
| Instrument provider on the live client          | Not started | Rust loader exists; live subscriptions still need instruments cached |
| Trade API (orders, positions, balances, events) | Not started | Out of scope for this fork's current phase                           |

## Getting started

Build the fork from source the same way as upstream (see the upstream
[developer guide](https://nautilustrader.io/docs/latest/developer_guide/installation)), then
provide credentials through the environment only - never commit them; a git-ignored `.env` file
is a convenient place to keep them:

```bash
export WEBULL_API_KEY=...
export WEBULL_API_SECRET=...
export WEBULL_ACCESS_TOKEN=...   # only if the account has 2FA enforced
python examples/backtest/equity_ema_cross_aapl_webull.py
```

Sandbox (test-environment) smoke tests:

```bash
WEBULL_API_KEY=... WEBULL_API_SECRET=... \
uv run --project python pytest python/tests/integration/adapters/webull -v
```

## Cleaning Rust build caches

Building and testing this workspace can leave tens of gigabytes under `target/`,
mostly Rust incremental compilation caches (`target/*/incremental`, especially
the custom `nextest` profile). Those caches are safe to delete; compiled deps are
kept, so the next build is cheaper than a full `cargo clean`.

```bash
bash scripts/clean-rust-incremental.bash          # dry-run: list sizes only
bash scripts/clean-rust-incremental.bash --apply  # delete incremental/ dirs
```

For a full wipe of `target/` (and other build dirs), use `make clean-builds`.

## Versioning and releases

Fork versions use a PEP 440 local identifier on top of the upstream Python RC they track:

`{upstream_python_version}+w.{fork_revision}` - for example `2.0.0rc10+w.0.1`.

Rust workspace crates stay aligned with upstream (`0.69.0` for this release). GitHub Releases for this fork ship **Python wheels + sdist** plus upstream-style sidecars
(`.sha256`, `.sigstore`, `.intoto.jsonl`, `SHA256SUMS`, `dist-manifest.json`) via the
`fork-release` workflow (tag push or manual dispatch). Published wheels cover Linux x86_64
and Windows x86_64 (CPython 3.13 and 3.14). macOS and Linux aarch64 are omitted because
free-tier runners are reclaimed during release-mode linking; partial sets still publish if
a runner fails. Rust crates stay on the upstream `0.69.0` line and are
**not** republished to crates.io from this fork (so there is no `crates-manifest.json`).
Upstream CI that publishes to PyPI, crates.io, Docker Hub, or `nautilus_docs` is disabled here.

Upstream-only / heavy workflows disabled in the repo Actions settings (leave them disabled
after syncing from upstream unless you intentionally configure Nautech secrets and runners):
`build`, `build-docs`, `cli-binaries`, `codeql-analysis`, `docker`, `nightly-merge`,
`nightly-tests`, `openssf-scorecard`, `performance`, `recover-release`, `security-audit`,
`test`. The only enabled release builder is `fork-release`.

For the engine's own versioning policy and branch model, see the
[upstream README](https://github.com/nautechsystems/nautilus_trader/blob/master/README.md#versioning-and-releases).

## License

LGPL-3.0-only, as upstream; see [LICENSE](LICENSE). The Webull adapter code in this fork is
distributed under the same license.
