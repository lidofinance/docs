# Reward distribution bot

## Introduction

Permissionless reward distribution bot for Lido staking modules. Operates with smart contract based on the [Node Operator Registry](/contracts/node-operators-registry/) smart contract. 
After the [Accounting Oracle](/guides/oracle-spec/accounting-oracle/) completes the third phase, anyone can initiate reward distribution to allocate rewards among Node Operators in the Staking Module, unless the oracle sends the next frame report.

## Requirements

### Hardware

- 1-core CPU
- 2GB RAM

### Nodes

- Execution Node (can be an RPC)

## How to use

The daemon checks the staking modules provided in environment every `BLOCKS_BETWEEN_EXECUTION` blocks (default `1`, so on every new block). If a module has a non-distributed rewards, the bot pulls the trigger and distributes rewards between Node Operators inside this module.

Basically bot is watching [RewardDistributionState](/contracts/node-operators-registry/#getrewarddistributionstate) of module. 
If module has `ReadyForDistribution` state, bot triggers [distributeReward](/contracts/node-operators-registry/#distributereward) method to distribute rewards.

### Envs

Required variables are:
- WEB3_RPC_ENDPOINTS - list of EL rpc endpoints separated by `,`. All except the first rpc will serve as fallback options.
- NODE_OPERATOR_REGISTRY_ADDRESSES - List of staking modules that can accept rewards distribution. All addresses could be found [here](/deployed-contracts/).
- STETH_ADDRESS - stETH token address. It could be found [here](/deployed-contracts/).
- WALLET_PRIVATE_KEY - Wallet private key that will send such transactions. Do not provide to run bot in DRY mode (do not send transaction).

`WEB3_RPC_ENDPOINTS` and `WALLET_PRIVATE_KEY` can be read from files: set `WEB3_RPC_ENDPOINTS_FILE` or `WALLET_PRIVATE_KEY_FILE` to the path of a file with the value. The file takes priority over the variable. The bot reads the files once at startup, so restart it after you change a file. An empty key file also runs the bot in DRY mode, even if `WALLET_PRIVATE_KEY` is set.

Optional variables can be found [here](https://github.com/lidofinance/nor-reward-distribution-bot?tab=readme-ov-file#optional).

## Running

### Source Code

1. Clone repository and install requirements:

```bash
git clone git@github.com:lidofinance/nor-reward-distribution-bot.git
cd nor-reward-distribution-bot
```

2. Install requirements
```bash
poetry install
```

3. Run distributor bot
```bash
poetry run python src/main.py
```

### Docker

Docker image could be found [here](/guides/tooling/#reward-distribution-bot).

The image has no shell. Pass the variables with `docker run -e`. For `WALLET_PRIVATE_KEY` and `WEB3_RPC_ENDPOINTS`, prefer read-only mounted files with the `*_FILE` variables, because `docker inspect` shows the values passed with `-e`. The image runs as user `65532`, and this user must be able to read the files. The image has a built-in Docker health check.

## Monitoring

Prometheus metrics will be available on endpoint `http://localhost:${PROMETHEUS_PORT}/metrics` (default port `9000`).

Health check endpoint: `http://localhost:${HEALTHCHECK_SERVER_PORT}/healthcheck` (default port `9010`). It returns `200` while the main loop of the bot runs and `503` if the loop has not started a new iteration for 10 minutes. It does not show whether the iterations succeed: errors are in the logs and in the metrics.

Both servers listen on all network interfaces and have no authentication. Keep these ports inside your private network and do not open them to the internet.

Alerts [source code](https://github.com/lidofinance/nor-reward-distribution-bot/blob/main/alerts/alerts.yml) for AlertManager.
