# Late Prover Bot

## Introduction

Late Prover Bot monitors the beacon chain for validator exit requests that have passed their required deadline. When a validator fails to exit on time, the bot generates a cryptographic Merkle proof of the delay and submits it to the `ValidatorExitDelayVerifier` smart contract, enabling penalty enforcement on the responsible node operator.

## Requirements

### Hardware

- 1-core CPU
- 8GB RAM

### Software

- Node.js 20 or later and Yarn 1, to run from the source code

### Nodes

- Ethereum EL RPC service
- Ethereum CL API service (Beacon Node)

## How to use

The bot runs as a daemon, continuously processing finalized beacon chain roots. For each root, it discovers `ValidatorsExitBusOracle` events in the corresponding EL block range, groups validators by their exit deadline slot, and generates proofs for any that have exceeded their deadline. Proofs are submitted in batches via `verifyValidatorExitDelay()` (or `verifyHistoricalValidatorExitDelay()` for older roots).

### Envs

Required variables are (mainnet):

| Variable | Default | Description |
|---|---|---|
| `CHAIN_ID` | - | Ethereum chain ID. `1` for mainnet, `560048` for Hoodi |
| `EL_RPC_URLS` | - | Comma-separated list of EL RPC endpoints. When an endpoint fails, the bot uses the next one |
| `CL_API_URLS` | - | Comma-separated list of CL Beacon API endpoints. When an endpoint fails, the bot uses the next one |
| `LIDO_LOCATOR_ADDRESS` | - | Lido Locator contract address. Addresses for each network can be found [here](/deployed-contracts/) |
| `TX_SIGNER_PRIVATE_KEY` | - | Private key used to sign and submit transactions: 64 hex characters, with or without `0x`. Not required when `DRY_RUN=true`, but a key that is set is checked in this mode too |
| `DRY_RUN` | `false` | If `true`, proofs are generated but transactions are not sent |

`TX_SIGNER_PRIVATE_KEY`, `EL_RPC_URLS` and `CL_API_URLS` can be read from files: set `<NAME>_FILE` (for example `TX_SIGNER_PRIVATE_KEY_FILE`) to the path of a file with the value. The file takes priority over the variable. The bot reads the files once at startup, so restart it after you change a file. An empty file means no value, even when the variable itself is also set: without a key the bot starts only with `DRY_RUN=true`, and without endpoints it does not start.

Optional variables can be found [here](https://github.com/lidofinance/late-prover-bot#readme).

## Running

### Source Code

1. Clone repository and install requirements:
    ```bash
    git clone git@github.com:lidofinance/late-prover-bot.git
    cd late-prover-bot
    ```
2. Install dependencies:
    ```bash
    yarn install
    yarn run typechain
    yarn build
    ```
3. Create the config file and fill in the variables. With `DRY_RUN=true`, remove the `TX_SIGNER_PRIVATE_KEY` line or leave it empty, because a key that is set must be valid:
    ```bash
    cp .env.example .env
    ```
4. Run the bot:
    ```bash
    yarn run start:prod
    ```

### Docker

Docker image can be found [here](/guides/tooling/#late-prover-bot).

The image has no shell. Pass the variables with `docker run -e`. For `TX_SIGNER_PRIVATE_KEY`, `EL_RPC_URLS` and `CL_API_URLS`, prefer read-only mounted files with the `*_FILE` variables, because `docker inspect` shows the values passed with `-e`. The image runs as user `1000:1000`, and this user must be able to read the files. The image has a built-in Docker health check.

## Monitoring

Prometheus metrics and health check are available on the same port (default `8080`):
- `http://localhost:${HTTP_PORT}/metrics`
- `http://localhost:${HTTP_PORT}/health`

The health check returns `200` while the HTTP server answers and the heap is below its limit. It does not show whether the bot processes the beacon chain roots: errors are in the logs and in the metrics.

The server listens on all network interfaces and has no authentication. Keep this port inside your private network and do not open it to the internet.
