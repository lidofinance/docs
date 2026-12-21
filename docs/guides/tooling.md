# Off-chain Components Overview

Overview of core infrastructure components used in the Lido protocol.

## Oracle

Oracle daemon for Lido decentralized staking service.

- **Version**: 8.3.0
- **Docker image**: sha256:6ccbbc5b815108fd7ddb9075845aace873744f216133768518a5446c83b30f0f, [lidofinance/oracle@sha256-6ccbbc5b815108fd7ddb9075845aace873744f216133768518a5446c83b30f0f](https://hub.docker.com/layers/lidofinance/oracle/8.3.0/images/sha256-6ccbbc5b815108fd7ddb9075845aace873744f216133768518a5446c83b30f0f)
- **Commit hash**: [lidofinance/lido-oracle@7d772da](https://github.com/lidofinance/lido-oracle/commit/7d772da0c5a05c284490a5e0962ae40b38d768ed)
- **Last update date**: 18 November, 2026
- [**Repository**](https://github.com/lidofinance/lido-oracle/tree/8.3.0)
- [**Documentation**](/guides/oracle-operator-manual)
- [**Audit Report for v8.0.1 (Composable Security)**](https://github.com/lidofinance/audits/blob/main/Composable%20Security%20Lido%20Oracle%20V8%20Audit%20Report.pdf)
- [**Audit Report for v8.0.2 (Composable Security)**](https://github.com/lidofinance/audits/blob/main/Composable%20Security%20Lido%20Oracle%20V8_0_2%20Security%20Consultation%20Report.pdf)
- [**Audit Report for v8.0.3 (Composable Security)**](https://github.com/lidofinance/audits/blob/main/Composable%20Security%20Lido%20Oracle%20V8_0_3%20Security%20Consultation%20Report.pdf)
- [**Audit Report for v8.0.5 (Composable Security)**](https://github.com/lidofinance/audits/blob/main/Composable%20Security%20Lido%20Oracle%20V8_0_5%20Security%20Consultation%20Report.pdf)
- [**Audit Report for v8.0.5 (MixBytes)**](https://github.com/lidofinance/audits/blob/main/MixBytes%20Lido%20Oracle%20v8.0.5%20Security%20Audit%20Report%2007-2026.pdf)
- [**Audit Report for v8.0.6 (MixBytes)**](https://github.com/lidofinance/audits/blob/main/MixBytes%20Lido%20Oracle%20v8.0.6%20Security%20Audit%20Report%2008-2026.pdf)
- [**Audit Report for v8.1 (Composable Security)**](https://github.com/lidofinance/audits/blob/main/Composable%20Security%20Lido%20Oracle%20V8_1%20Audit%20Report.pdf)
- [**Audit Report for v8.2.0 (MixBytes)**](https://github.com/lidofinance/audits/blob/main/MixBytes%20Lido%20Oracle%20v8.2.0%20Diff%20Security%20Audit%20Report%2010-2026.pdf)
- [**Audit Report for v8.3.0 (Composable Security)**](https://github.com/lidofinance/audits/blob/main/Composable%20Security%20Lido%20Oracle%20V8_3_0%20Security%20Consultation%20Report.pdf)

## Validator Ejector

Daemon service which loads LidoOracle events for validator exits and sends out exit messages when necessary.

- **Version**: 2.2.1
- **Docker image**: sha256:f75ddc40df52999d018722d80d679b0880bf9b690b8b820b5a1e9c82699fc417, [lidofinance/validator-ejector@sha256-f75ddc40df52999d018722d80d679b0880bf9b690b8b820b5a1e9c82699fc417](https://hub.docker.com/layers/lidofinance/validator-ejector/2.2.1/images/sha256-f75ddc40df52999d018722d80d679b0880bf9b690b8b820b5a1e9c82699fc417)
- **Commit hash**: [lidofinance/validator-ejector@dd9e0fc](https://github.com/lidofinance/validator-ejector/commit/dd9e0fc4a4592f514a0b7e9bfe0786e02fd03c48)
- **Last update date**: 15 September, 2026
- [**Repository**](https://github.com/lidofinance/validator-ejector/tree/2.2.1)
- [**Documentation**](/guides/validator-ejector-guide)

## Council daemon

The Lido Council Daemon monitors deposit contract keys.

- **Version**: 4.1.2
- **Docker image**: sha256:4c204661e0c930be50a0d42155342c2988f1b024d1d8896250197c4256347aa7, [lidofinance/lido-council-daemon@sha256-4c204661e0c930be50a0d42155342c2988f1b024d1d8896250197c4256347aa7](https://hub.docker.com/layers/lidofinance/lido-council-daemon/4.1.2/images/sha256-4c204661e0c930be50a0d42155342c2988f1b024d1d8896250197c4256347aa7)
- **Commit hash**: [lidofinance/lido-council-daemon@d3bc5e8](https://github.com/lidofinance/lido-council-daemon/commit/d3bc5e8fe968293530f3ec976c30230d98f671de)
- **Last update date**: 7 September, 2026
- [**Repository**](https://github.com/lidofinance/lido-council-daemon/tree/4.1.2)
- [**Documentation**](/guides/deposit-security-manual)

## Depositor Bot

Bot that submits deposit transactions to the Lido protocol once the Deposit Security Committee quorum is reached.

- **Version**: 5.7.0
- **Docker image**: sha256:5289b2a070190adcdf70d7cc54885235faaa8ac015c4e57977ebfc4160ee59ae, [lidofinance/depositor-bot@sha256-5289b2a070190adcdf70d7cc54885235faaa8ac015c4e57977ebfc4160ee59ae](https://hub.docker.com/layers/lidofinance/depositor-bot/5.7.0/images/sha256-5289b2a070190adcdf70d7cc54885235faaa8ac015c4e57977ebfc4160ee59ae)
- **Commit hash**: [lidofinance/depositor-bot@b5ea173](https://github.com/lidofinance/depositor-bot/commit/b5ea173eb86c27bf164c5f6ca8bc862be869736e)
- **Last update date**: 8 September, 2026
- [**Repository**](https://github.com/lidofinance/depositor-bot/tree/5.7.0)
- [**Documentation**](/guides/depositor-bot)

## Reward Distribution Bot

Bot that distributes node-operator rewards in the Curated and Simple DVT staking modules.

- **Version**: 1.3.0
- **Docker image**: sha256:5cee9cd16677f6db491d95550db46c38c47c0437a9ea400ecfb47fdd09c5030c, [lidofinance/nor-reward-distribution-bot@sha256-5cee9cd16677f6db491d95550db46c38c47c0437a9ea400ecfb47fdd09c5030c](https://hub.docker.com/layers/lidofinance/nor-reward-distribution-bot/1.3.0/images/sha256-5cee9cd16677f6db491d95550db46c38c47c0437a9ea400ecfb47fdd09c5030c)
- **Commit hash**: [lidofinance/nor-reward-distribution-bot@5030933](https://github.com/lidofinance/nor-reward-distribution-bot/commit/50309334c83d6f6a855ab26d67e3942c8fadf5c0)
- **Last update date**: 23 November, 2026
- [**Repository**](https://github.com/lidofinance/nor-reward-distribution-bot/tree/1.3.0)
- [**Documentation**](/guides/reward-distributor-bot)

## Keys API

Lido keys HTTP API.

- **Version**: 6.0.2
- **Docker image**: sha256:8d6c833a6534354d9571f737a9ddc57ea888aa2aad1e3bb1a4039d706d7066f2, [lidofinance/lido-keys-api@sha256-8d6c833a6534354d9571f737a9ddc57ea888aa2aad1e3bb1a4039d706d7066f2](https://hub.docker.com/layers/lidofinance/lido-keys-api/6.0.2/images/sha256-8d6c833a6534354d9571f737a9ddc57ea888aa2aad1e3bb1a4039d706d7066f2)
- **Commit hash**: [lidofinance/lido-keys-api@b467ad5](https://github.com/lidofinance/lido-keys-api/commit/b467ad520fc32ed5fe8e2c94a21ae9262cd98070)
- **Last update date**: 10 December, 2026
- [**Repository**](https://github.com/lidofinance/lido-keys-api/tree/6.0.2)
- [**Documentation**](/guides/kapi-guide)

## Validator Exit Bot

Bot that automates triggering exits for Lido validators that have missed their exit deadline using [EIP-7002](https://eips.ethereum.org/EIPS/eip-7002) triggerable exits.

- **Version**: 1.2.0
- **Docker image**: sha256:c9236d5f6f2ff6a0bbc6721ffeb9f6c14c02fb20b4199c85c8700ad8d21831a0, [lidofinance/validator-exit-bot@sha256-c9236d5f6f2ff6a0bbc6721ffeb9f6c14c02fb20b4199c85c8700ad8d21831a0](https://hub.docker.com/layers/lidofinance/validator-exit-bot/1.2.0/images/sha256-c9236d5f6f2ff6a0bbc6721ffeb9f6c14c02fb20b4199c85c8700ad8d21831a0)
- **Commit hash**: [lidofinance/validator-exit-bot@8e96ac0](https://github.com/lidofinance/validator-exit-bot/commit/8e96ac003eac422bc30f2d11ecbcffd1a5f31a3f)
- **Last update date**: 27 November, 2026
- [**Repository**](https://github.com/lidofinance/validator-exit-bot/tree/1.2.0)
- [**Documentation**](/guides/validator-exit-bot)

## Late Prover Bot

Bot that monitors the beacon chain for validators that missed their exit deadline and submits Merkle proofs of the delay to the `ValidatorExitDelayVerifier` contract.

- **Version**: 1.1.1
- **Docker image**: sha256:e314db4fc3d5e48127454b58900a837515626f9ec9352036cb954de2c7a646f4, [lidofinance/late-prover-bot@sha256-e314db4fc3d5e48127454b58900a837515626f9ec9352036cb954de2c7a646f4](https://hub.docker.com/layers/lidofinance/late-prover-bot/1.1.1/images/sha256-e314db4fc3d5e48127454b58900a837515626f9ec9352036cb954de2c7a646f4)
- **Commit hash**: [lidofinance/late-prover-bot@cb3269a](https://github.com/lidofinance/late-prover-bot/commit/cb3269ab5022e9ec9f720a5d04e0d788d3c1ecef)
- **Last update date**: 18 December, 2026
- [**Repository**](https://github.com/lidofinance/late-prover-bot/tree/1.1.1)
- [**Documentation**](/guides/late-prover-bot)
