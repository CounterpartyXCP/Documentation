# Test Counterparty Server on Regtest Network

## Docker Compose (Quickest)

From a clone of `counterparty-core`:

```bash
docker compose --profile regtest up -d
```

This starts Bitcoin Core regtest RPC on `http://localhost:18443` and Counterparty Core API v2 on `http://localhost:24000/v2/` (v1 on `:24100`, health on `:24002`).

## Local Python Regtest Harness

### Prerequisites

You need the following installed and available in `$PATH`:

* Bitcoin Core
* Counterparty Core

Follow the instructions in [Manual Installation](https://docs.counterparty.io/docs/advanced/manual-installation/) to install them.

### Method 1: `regtestnode.py`

```bash
python3 counterparty-core/counterpartycore/test/integrations/regtest/regtestnode.py
```

This script:

* Starts Bitcoin Core in regtest mode
* Generates funded regtest addresses
* Starts `counterparty-server`
* Burns BTC to obtain XCP

Once running, verify with:

```bash
curl http://localhost:24000/v2/
bitcoin-cli -regtest -rpcuser=rpc -rpcpassword=rpc -getinfo
```

### Method 2: Scenario Fixture Server

```bash
pytest counterparty-core/counterpartycore/test/integrations/regtest/scenarios_test.py
```

## Interact with the Regtest Node

Use `curl`, `bitcoin-cli`, the Rust `xcp` CLI (`xcp --regtest --api-url http://localhost:24000`), or `counterparty-core/tools/xcpcli.py`:

```bash
python3 counterparty-core/tools/xcpcli.py -h
python3 counterparty-core/tools/xcpcli.py get_asset_balances --asset XCP
python3 counterparty-core/tools/xcpcli.py send_send -h
```
