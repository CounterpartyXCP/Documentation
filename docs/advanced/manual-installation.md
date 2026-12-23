---
title: Manual Installation
---

Counterparty Core can be installed on most platforms, and manual installation is tested on Ubuntu 22.04 / 24.04 and macOS.

Dependencies:

- Bitcoin Core
- Python >= 3.10 (in a virtual environment)
- Rust and Maturin
- C/C++ toolchain & Clang (`build-essential`, `clang`, `libclang-dev` on Ubuntu; Xcode Command Line Tools on macOS) for building `counterparty-rs` (RocksDB)

## Install dependencies

### Install Bitcoin Core

Download the latest [Bitcoin Core](https://github.com/bitcoin/bitcoin/releases) and create
a `bitcoin.conf` file (by default located in `~/.bitcoin/`) with the following options:

```
server=1
addresstype=legacy
txindex=1
rpcworkqueue=100
[main]
zmqpubrawtx=tcp://0.0.0.0:9332
zmqpubhashtx=tcp://0.0.0.0:9332
zmqpubsequence=tcp://0.0.0.0:9332
zmqpubrawblock=tcp://0.0.0.0:9333
[test]
zmqpubrawtx=tcp://0.0.0.0:19332
zmqpubhashtx=tcp://0.0.0.0:19332
zmqpubsequence=tcp://0.0.0.0:19332
zmqpubrawblock=tcp://0.0.0.0:19333
[signet]
zmqpubrawtx=tcp://0.0.0.0:39332
zmqpubhashtx=tcp://0.0.0.0:39332
zmqpubsequence=tcp://0.0.0.0:39332
zmqpubrawblock=tcp://0.0.0.0:39333
[testnet4]
zmqpubrawtx=tcp://0.0.0.0:49332
zmqpubhashtx=tcp://0.0.0.0:49332
zmqpubsequence=tcp://0.0.0.0:49332
zmqpubrawblock=tcp://0.0.0.0:49333
[regtest]
zmqpubrawtx=tcp://0.0.0.0:29332
zmqpubhashtx=tcp://0.0.0.0:29332
zmqpubsequence=tcp://0.0.0.0:29332
zmqpubrawblock=tcp://0.0.0.0:29333
```

Adding the following lines, and opening up port `8333` to incoming traffic, may improve your sync speed:

```
listen=1
dbcache=4000
```

### Install Rust

The recommended way to install Rust is to use `rustup`:

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source "$HOME/.cargo/env"
```

See https://www.rust-lang.org/tools/install for more information.


### Install Python >= 3.10, build tools, and Maturin

On Ubuntu 22.04 / 24.04 and similar:

```bash
sudo apt update
sudo apt install -y build-essential clang libclang-dev pkg-config libssl-dev libffi-dev python3 python3-dev python3-pip python3-venv git curl
mkdir -p ~/.venvs
python3 -m venv ~/.venvs/counterparty-core
source ~/.venvs/counterparty-core/bin/activate
python -m pip install --upgrade pip maturin
```

On macOS:

```bash
xcode-select --install
brew install python
mkdir -p ~/.venvs
python3 -m venv ~/.venvs/counterparty-core
source ~/.venvs/counterparty-core/bin/activate
python -m pip install --upgrade pip maturin
```

See https://brew.sh/ to install Homebrew.

## Install Counterparty Core

Download the latest version of `counterparty-core`:

```bash
git clone https://github.com/CounterpartyXCP/counterparty-core.git
```

With the virtual environment activated, install the `counterparty-rs` library:

```bash
cd counterparty-core/counterparty-rs
python -m pip install .
```

Install the `counterparty-core` library:

```bash
cd ../counterparty-core
python -m pip install .
```

Keep the virtual environment activated when running `counterparty-server`:

```bash
source ~/.venvs/counterparty-core/bin/activate
```

If you install outside a virtual environment, you may need to add `~/.local/bin` to your `$PATH` so that `counterparty-server` is accessible:

```bash
export PATH="$PATH:$HOME/.local/bin"
```
Look at the `counterparty-core` installation logs to find out the path of the binaries on your system.

*Note for macOS users*

Use this command if you get an error while installing one of the packages:

```bash
CFLAGS="-I/opt/homebrew/include -L/opt/homebrew/lib"
```

## Upgrade Counterparty Core

To update, simply follow the same procedure as for installation.

### Notes

#### Update from 10.0.0 to 10.1.0 or from 10.1.0 to 10.1.1

given the change of names of certain packages you must start by uninstalling the previous version:

```
pip uninstall counterparty-lib counterparty-cli counterparty-core
```


## Electrs Configuration

### What is Electrs?

Electrs (Electrum Server in Rust) provides an API for querying Bitcoin UTXO data. Counterparty uses this to compose transactions for addresses that are **not** in your Bitcoin Core wallet.

When you create a transaction using the Counterparty API, the server needs to know which UTXOs are available to spend. If the source address is in your Bitcoin Core wallet, this information is readily available. However, if the address is not in your wallet (common when using external wallets or hardware wallets), Counterparty queries an Electrs-compatible API to fetch the UTXO data.

### Default Public APIs

By default, Counterparty connects to public APIs based on your network. On mainnet, multiple backends are configured for automatic failover:

| Network | Default Electrs URLs |
|---------|----------------------|
| Mainnet | `https://blockstream.info/api`, `https://mempool.space/api` |
| Testnet3 | `https://blockstream.info/testnet/api` |
| Testnet4 | `https://mempool.space/testnet4/api` |
| Signet | `https://mempool.space/signet/api` |

These defaults work out of the box with no configuration required, but are **not recommended for production**. A warning will be printed on startup if default URLs are in use. For production deployments, run your own Electrs instance (see below).

### Custom and Failover APIs

You can use any Electrs-compatible API by setting the `--electrs-url` flag. Specify the flag multiple times to configure failover -- if the first backend fails, the next will be tried automatically:

```bash
# Use a single custom backend
counterparty-server start --electrs-url=https://api.counterparty.io:3000

# Use multiple backends with failover
counterparty-server start \
  --electrs-url=http://localhost:3000 \
  --electrs-url=https://mempool.space/api
```

### Multiple Electrs Backends with Automatic Failover

Since v11.1.0, `--electrs-url` can be specified multiple times. Counterparty queries the URLs in the order given and automatically fails over to the next one on connection, timeout, or HTTP errors:

```bash
counterparty-server start \
  --electrs-url=http://localhost:3000 \
  --electrs-url=https://blockstream.info/api \
  --electrs-url=https://mempool.space/api
```

Or in your `server.conf` configuration file:

```
electrs-url=http://localhost:3000
electrs-url=https://blockstream.info/api
electrs-url=https://mempool.space/api
```

Specifying any `--electrs-url` overrides the default list entirely; if you want to keep the public defaults as fallbacks, list them explicitly as shown above.

### Running Your Own Electrs Instance

For production or high-volume use cases, you may want to run your own Electrs instance. Benefits include:

- **Reliability**: No dependency on external services
- **Performance**: Lower latency for high-frequency operations
- **No rate limits**: Public APIs may throttle heavy usage

#### Installation

```bash
git clone https://github.com/mempool/electrs
cd electrs
cargo install --path=.
```

#### Running Electrs

Start `electrs` with:

```bash
electrs
```

When working with a remote full node or low-memory system, you can tell `electrs` to use JSON-RPC to communicate with `bitcoind`:

```bash
electrs --jsonrpc-import
```

You can also limit the resources available for `electrs`:

```bash
ulimit -n 8192
```

Use `electrs -h` for more options.

#### Connecting Counterparty to Your Local Electrs

```bash
counterparty-server start --electrs-url=http://localhost:3000
```

You can also set this in your `server.conf` configuration file:

```
electrs-url=http://localhost:3000
```
