---
title: Basic Usage
---

## Configuration

Manual configuration is not necessary for most use cases, but example configuration files may be found in the `docker/` directory.

All configuration options can be set via:
1. Command-line arguments (e.g., `--electrs-url=...`)
2. Configuration file (e.g., `electrs-url=...` in `server.conf`)

By default, the **configuration files** are named `server.conf` and `client.conf` and are located in the following directories:

* Linux: `~/.config/counterparty/`
* Windows: `%APPDATA%\Counterparty\`

Client and server log files are named `counterparty.client.[signet.|testnet4.|testnet.]log` and `counterparty.server.[signet.|testnet4.|testnet.]log` and are located in the following directories:

* Linux: `~/.cache/counterparty/log/`
* Windows: `%APPDATA%\Local\Counterparty\counterparty\Logs`

Counterparty API activity is logged to `server.[signet.|testnet4.|testnet.]api.log` and `client.[signet.|testnet4.|testnet.]api.log`.

Counterparty database files are by default named `counterparty.[signet.|testnet4.|testnet.]db` and are located in the following directories:

* Linux: `~/.local/share/counterparty`
* Windows: `%APPDATA%\Roaming\Counterparty\counterparty`

All configurable parameters in the configuration file can also be passed as arguments to the `counterparty-server` command. Use `counterparty-server --help` to see the list of these options.

## Counterparty CLI

The Rust `xcp` (`counterparty-client`) CLI lives in [`counterparty-core/counterparty-client`](https://github.com/CounterpartyXCP/counterparty-core/tree/master/counterparty-client) and provides an encrypted local wallet plus full v2 API access:

```bash
git clone https://github.com/CounterpartyXCP/counterparty-core.git
cd counterparty-core/counterparty-client
cargo install --path .
xcp --version
```

By default `xcp` connects to `https://api.counterparty.io:4000` (pass `--signet`, `--testnet4`, `--regtest`, or `--api-url` to target another node).

## Quickly Catch Up with the Network

`counterparty-server` connects directly to `bitcoind` (with `txindex=1` and ZMQ enabled) — `addrindexrs` is no longer required. Once `bitcoind` is synced, running `counterparty-server start` parses Counterparty history from scratch unless you bootstrap.

To speed up initial sync, use `--catch-up=bootstrap` (or run `counterparty-server bootstrap`) to download a signed snapshot from `https://bootstrap.counterparty.io` verified against the release SHA-256 digests in `counterparty-core`:

```bash
counterparty-server start --catch-up=bootstrap
```

Or separately before starting:

```bash
counterparty-server bootstrap
```

## Start the Server

Once the Counterparty server has caught up with the network, start it with:

```bash
counterparty-server start
```

Note: During database initialization, `counterparty-server` performs a database integrity check. Depending on your configuration, this operation may take more or less time. You can disable this check with the `--skip-db-check` flag.

Important: By default, `counterparty-server` uses cookie authentication to connect to Bitcoin Core. If the directory containing the Bitcoin Core data (`datadir` in the Bitcoin Core configuration file) is different from `~/.bitcoin/`, you must specify the path to the cookie with the `--backend-cookie-file` flag:


```bash
counterparty-server start --backend-cookie-file /data/.cookie
```

For Electrs configuration (used for composing transactions for addresses not in your Bitcoin Core wallet), see [Electrs Configuration](/docs/advanced/manual-installation#electrs-configuration).
