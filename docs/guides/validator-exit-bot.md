# Validator Exit Bot

## Introduction

Validator Exit Bot automates triggering exits for Lido validators that have missed their exit deadline. The bot monitors the [ValidatorExitBusOracle](/guides/oracle-spec/validator-exit-bus) for exit requests, checks the current status of each validator on the beacon chain, and uses [EIP-7002](https://eips.ethereum.org/EIPS/eip-7002) triggerable exits to force the exit of any validator that has not exited on time. Exit trigger fees are paid from the bot's account and refunded by the withdrawal vault.

## Requirements

### Hardware

- 1-core CPU
- 1GB RAM

### Nodes

- Ethereum EL RPC service
- Ethereum CL API service (Beacon Node)

## How to use

On startup the bot fetches historical `ExitDataProcessing` events from the `ValidatorExitBusOracle` for the configured lookback period. It then runs in a continuous loop: for each validator in its state, the bot checks whether the validator has already exited on the CL, and if not, whether it has missed its exit deadline. Validators past their deadline are included in a batched `trigger_exits` transaction. The bot's address is set as the refund recipient to recover the per-validator withdrawal request fee.

### Envs

Required variables are (mainnet):

| Variable | Default | Description |
|---|---|---|
| `WEB3_RPC_ENDPOINTS` | - | Comma-separated list of EL RPC endpoints |
| `CONSENSUS_CLIENT_URL` | - | Comma-separated list of CL Beacon API endpoints. Each request tries them in order and uses the next one when an endpoint does not answer |
| `WALLET_PRIVATE_KEY` | - | Private key used to send transactions. Omit to run in dry mode (no transactions sent) |
| `LIDO_LOCATOR` | `0xC1d0b3DE6792Bf6b4b37EccdcC24e45978Cfd2Eb` | Lido Locator address for Ethereum mainnet. Addresses for other supported networks can be found [here](/deployed-contracts/) |
| `DRY_RUN` | `false` | If `true`, transactions are built but not submitted |

`WEB3_RPC_ENDPOINTS`, `CONSENSUS_CLIENT_URL` and `WALLET_PRIVATE_KEY` can be read from files: set `<NAME>_FILE` (for example `WALLET_PRIVATE_KEY_FILE`) to the path of a file with the value. The file takes priority over the variable. The bot reads the files once at startup, so restart it after you change a file. An empty key file runs the bot in dry mode, even if `WALLET_PRIVATE_KEY` is set.

Optional variables can be found [here](https://github.com/lidofinance/validator-exit-bot#readme).

## Running

### Source Code

1. Clone repository and install requirements:
    ```bash
    git clone git@github.com:lidofinance/validator-exit-bot.git
    cd validator-exit-bot
    ```
2. Install requirements:
    ```bash
    poetry install
    ```
3. Run validator exit bot:
    ```bash
    poetry run python -m src.main
    ```

### Docker

Docker image can be found [here](/guides/tooling/#validator-exit-bot).

The image has no shell. Pass the variables with `docker run -e`. For `WALLET_PRIVATE_KEY`, `WEB3_RPC_ENDPOINTS` and `CONSENSUS_CLIENT_URL`, prefer read-only mounted files with the `*_FILE` variables, because `docker inspect` shows the values passed with `-e`. The image runs as user `33:33`, and this user must be able to read the files. The image has a built-in Docker health check.

## Monitoring

Prometheus metrics will be available on endpoint `http://localhost:${PROMETHEUS_PORT}/metrics` (default port `9000`).

Health check endpoint: `http://localhost:${SERVER_PORT}/health` (default port `9010`). It returns `200` while the main loop of the bot runs and `503` if the loop has not started a new cycle for twice `SLEEP_INTERVAL_SECONDS`, so a cycle that takes longer than `SLEEP_INTERVAL_SECONDS` can also give `503`. It does not show whether the cycles succeed: errors are in the logs and in the metrics.

Both servers listen on all network interfaces and have no authentication. Keep these ports inside your private network and do not open them to the internet.
