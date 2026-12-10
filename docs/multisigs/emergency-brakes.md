# Emergency Brakes

## 1.1 CircuitBreaker Committee

**Address:** [`0x8772E3a2D86B9347A2688f9bc1808A6d8917760C`](https://app.safe.global/settings/setup?safe=eth:0x8772E3a2D86B9347A2688f9bc1808A6d8917760C)

**Purpose of the multisig:** The CircuitBreaker Committee is a pauser registered on the [CircuitBreaker](/contracts/circuit-breaker), authorized to pause designated core protocol contracts for a bounded duration in an emergency, without waiting for a DAO vote. The pause right is single-use per contract: after a successful pause the committee is unregistered from that contract and must be re-assigned by a DAO vote. The committee must periodically send a heartbeat to remain authorized. The full list of contracts it can pause is provided under [CircuitBreaker covered pausables](/deployed-contracts/#circuit-breaker).

**Related committee and signer rotations:** The [Dual Governance Reseal Committee](/multisigs/committees#2153-dual-governance-reseal-committee-ethereum) is intended to share the CircuitBreaker Committee's signer set, while maintaining a separate quorum and responsibilities, as outlined in [LIP-28](https://github.com/lidofinance/lido-improvement-proposals/blob/develop/LIPS/lip-28.md#organisational-structure-and-committees). Any signer additions, removals, or replacements should be coordinated and mirrored across both multisigs.

**Quorum:** 3/6

**Forum topics:**\
[CircuitBreaker: Programmable Panic Layer](https://research.lido.fi/t/circuitbreaker-programmable-panic-layer/11400)\
[Lido V2 GateSeal Committee](https://research.lido.fi/t/lido-v2-gateseal-committee/4561)

**Snapshots:**\
[Voting for approval of new withdrawals mechanism and new modular architecture for Node Operators set](https://snapshot.org/#/lido-snapshot.eth/proposal/0x629b547c688dea536a4a5c5b42274894ac068df0b0278d173b4d7a68c8c4281d)\
[Voting for renewal GateSeal for the Withdrawal Queue and Validator Exit Bus Oracle](https://snapshot.org/#/lido-snapshot.eth/proposal/0xa8ae592b09200c70629f3c5f4363d06dae9d8afb00c8910272319fc7fdb4e10a)\
[Extend On-Chain Voting Duration + GateSeal renewal and duration extension](https://snapshot.box/#/s:lido-snapshot.eth/proposal/0xa58da73cc4257837ae981d8ad861252f4cbbda7a173a577702f8f93561f57825)\
[CircuitBreaker: Programmable Panic Layer](https://snapshot.box/#/s:lido-snapshot.eth/proposal/0x46d8df504c019be2be84a38c8705cd8bdbe4f5f4d2b141d4e8bd3e69af9ef5f3)

**Aragon:**\
[Vote #156](https://dao.lido.fi/vote/156)\
[Vote #174](https://dao.lido.fi/vote/174)\
[Vote #202](https://dao.lido.fi/vote/202)

**Contracts and Roles:**

###### CircuitBreaker [`0x6019CB557978296BA3C08a7B73225C0975DFB2F7`](https://etherscan.io/address/0x6019CB557978296BA3C08a7B73225C0975DFB2F7)
* Pauser for [Withdrawal Queue ERC721](https://etherscan.io/address/0x889edC2eDab5f40e902b864aD4d7AdE8E412F9B1), [Validators Exit Bus Oracle](https://etherscan.io/address/0x0De4Ea0184c2ad0BacA7183356Aea5B8d5Bf5c6e), [Triggerable Withdrawals Gateway](https://etherscan.io/address/0xDC00116a0D3E064427dA2600449cfD2566B3037B), [Vault Hub](https://etherscan.io/address/0x1d201BE093d847f6446530Efb0E8Fb426d176709), and [Predeposit Guarantee](https://etherscan.io/address/0xF4bF42c6D6A0E38825785048124DBAD6c9eaaac3)

**List of signers:**

| Name | Address | Verification | Public verification |
| --- | --- | --- | --- |
| ajbeal | 0x5a409567bCa7459b3aC7e6E5a3F1a3C278071b71 | Sig Hash: 0x848f5174e88b653e9353f5a46c8dec871b2395a06be8b0b29c221c1ab4f43a8b5fc913c091d0389382879c49ff96750a86efd5806f7223797c31ca01868ec23c01 | https://x.com/ajbeal/status/1655876306771365888?s=20 |
| eboadom | 0xA39a62304d8d43B35114ad7bd1258B0E50e139b3 | https://etherscan.io/verifySig/17877 | https://x.com/eboadom/status/1656002911854292993 |
| Gusakov_dv | 0xC80C089d5151A7456aaeb116174CB5A8EcC94fF9 | Sig Hash: 0xe506dd1c3f15147af98ab343e20e3065e4db91cecb54953bdc8db1d52edc92a717415c5f05a5922c5efc38da8b50d22e4df036405cf6e2f5b9c33f4525416a1e1b | https://x.com/d_gusakov/status/2051579088884613258 |
| thedzhon  | 0x59f8d74fe49d5ebeac069e3baf07eb4b614bd5a7 | https://etherscan.io/verifySig/40382 | https://x.com/e330acid/status/1778451429172080726 |
| George | 0x912e21CdA3D7012146da4Df33309d860a9eb0bEb | https://etherscan.io/verifySig/17866 | https://x.com/george_avs/status/1655919930749976578 |
| drdr_zz | 0x2FDE5A00c293102Bb4d0C95744f8fA956f418ac3 | https://etherscan.io/verifySig/341448 | https://x.com/drdr_zz/status/2118692958052474891 |

## 1.2 Emergency Brakes: Ethereum

**Address:** [`0x73b047fe6337183A454c5217241D780a932777bD`](https://app.safe.global/settings/setup?safe=eth:0x73b047fe6337183A454c5217241D780a932777bD)

**Purpose of the multisig:** The multisig is used to disable deposits & withdrawals for wstETH bridging to other chains (Arbitrum, Optimism, Base, Binance Smart Chain) in case of an emergency on Ethereum mainnet or the counterpart chain, and can pause Easy Track pipeline.

**Quorum:** 3/5

**Forum topics:**\
[Emergency Brakes MS for Easy Tracks](https://research.lido.fi/t/lip-3-easy-track-release/1406)\
[Emergency Brakes MS for L2 (Upgrade)](https://research.lido.fi/t/emergency-brakes-multi-sig-upgrade/2608)

**Snapshots:**\
[Release Easy Track](https://snapshot.org/#/lido-snapshot.eth/proposal/0x6f3b01ce0573545987665eaafe9b3410402d7d0be03ad7bf8ccc926307ae578b)\
[Emergency Brakes multisig upgrade](https://snapshot.org/#/lido-snapshot.eth/proposal/0x2b368b535b2024394daff218d222e260dbc4543b6d4e49aa4700cc0a9233e86a)

**Contracts and Roles**:

###### Easy Track [`0xF0211b7660680B49De1A7E9f25C65660F0a13Fea`](https://etherscan.io/address/0xF0211b7660680B49De1A7E9f25C65660F0a13Fea)
* PAUSE_ROLE

###### Arbitrum L1 ERC20 Token Gateway [`0x0F25c1DC2a9922304f2eac71DCa9B07E310e8E5a`](https://etherscan.io/address/0x0F25c1DC2a9922304f2eac71DCa9B07E310e8E5a)
* WITHDRAWALS_DISABLER_ROLE
* DEPOSITS_DISABLER_ROLE

###### Optimism L1 ERC20 Token Bridge [`0x76943C0D61395d8F2edF9060e1533529cAe05dE6`](https://etherscan.io/address/0x76943C0D61395d8F2edF9060e1533529cAe05dE6)

* WITHDRAWALS_DISABLER_ROLE
* DEPOSITS_DISABLER_ROLE

###### Base L1 ERC20 Token Bridge [`0x9de443AdC5A411E83F1878Ef24C3F52C61571e72`](https://etherscan.io/address/0x9de443AdC5A411E83F1878Ef24C3F52C61571e72)

* WITHDRAWALS_DISABLER_ROLE
* DEPOSITS_DISABLER_ROLE

###### BSC L1 Token Bridge:
###### NTTManager [`0xb948a93827d68a82F6513Ad178964Da487fe2BD9`](https://etherscan.io/address/0xb948a93827d68a82F6513Ad178964Da487fe2BD9)
* pause capability
###### Wormhole Transceiver [`0xA1ACC1e6edaB281Febd91E3515093F1DE81F25c0`](https://etherscan.io/address/0xA1ACC1e6edaB281Febd91E3515093F1DE81F25c0)
* pause capability
###### Axelar Transceiver [`0x723AEAD29acee7E9281C32D11eA4ed0070c41B13`](https://etherscan.io/address/0x723AEAD29acee7E9281C32D11eA4ed0070c41B13)
* pause capability

**List of signers:**

| Name | Address | Verification | Public verification |
| --- | --- | --- | --- |
| [psirex](https://research.lido.fi/u/psirex) | 0xeF83852FaBd22bda23857abF171e05Bae9463F95 | https://etherscan.io/verifySig/340865 | https://research.lido.fi/t/emergency-brakes-signer-rotation/5286/8 |
| [TheDZhon](https://research.lido.fi/u/thedzhon/) | 0x59f8d74fe49d5ebeac069e3baf07eb4b614bd5a7 | https://etherscan.io/verifySig/23795 | https://research.lido.fi/t/emergency-brakes-signer-rotation/5286/2 |
| [dgusakov](https://research.lido.fi/u/dgusakov) | 0x989514afbf073ab4759e920729d93d1e4306d923 | https://etherscan.io/verifySig/340808 | https://x.com/d_gusakov/status/2116110433065349160 |
| [tamtamchik](https://research.lido.fi/u/tamtamchik) | 0xcfc7834eb929e7E621F0Ba71d421A27Eddf6DDA1 | https://etherscan.io/verifySig/341038 | https://x.com/tamtamchik/status/2117179498231975954 |
| [folkyatina](https://research.lido.fi/u/folkyatina) | 0xCFfE0F3B089e46D8212408Ba061c425776E64322| - | https://x.com/folkyatina/status/1550112058003169284?s=20&t=9RHqr47D6r_5Vin6SrU5Qw |

## 1.3 Emergency Brakes: Optimism

**Address:** oeth:[`0x4Cf8fE0A4c2539F7EFDD2047d8A5D46F14613088`](https://app.safe.global/settings/setup?safe=oeth:0x4Cf8fE0A4c2539F7EFDD2047d8A5D46F14613088)

**Purpose of the multisig:** The multisig is used to disable deposits or withdrawals or both deposits and withdrawals for wstETH token bridge on Optimism side in case of emergency.

**Quorum:** 3/5

**Forum topics:**\
[Emergency Brakes MS for L2 (Upgrade)](https://research.lido.fi/t/emergency-brakes-multi-sig-upgrade/2608)\
[First launches of Lido on L2](https://research.lido.fi/t/lido-on-l2-first-launches/2786)

**Snapshot:**\
[Emergency Brakes multi-sig upgrade](https://snapshot.org/#/lido-snapshot.eth/proposal/0x2b368b535b2024394daff218d222e260dbc4543b6d4e49aa4700cc0a9233e86a)

**Contracts and Roles:**

###### L2 ERC20 Token Bridge oeth:[`0x8E01013243a96601a86eb3153F0d9Fa4fbFb6957`](https://optimistic.etherscan.io/address/0x8E01013243a96601a86eb3153F0d9Fa4fbFb6957)

* WITHDRAWALS_DISABLE_ROLE
* DEPOSITS_DISABLER_ROLE

**List of signers:**

| Name | Address | Verification | Public verification |
| --- | --- | --- | --- |
| [psirex](https://research.lido.fi/u/psirex) | 0xeF83852FaBd22bda23857abF171e05Bae9463F95 | https://etherscan.io/verifySig/340865 | https://research.lido.fi/t/emergency-brakes-signer-rotation/5286/8 |
| [TheDZhon](https://research.lido.fi/u/thedzhon/) | 0x59f8d74fe49d5ebeac069e3baf07eb4b614bd5a7 | https://etherscan.io/verifySig/23795 | https://research.lido.fi/t/emergency-brakes-signer-rotation/5286/2 |
| [dgusakov](https://research.lido.fi/u/dgusakov) | 0x989514afbf073ab4759e920729d93d1e4306d923 | https://etherscan.io/verifySig/340808 | https://x.com/d_gusakov/status/2116110433065349160 |
| [tamtamchik](https://research.lido.fi/u/tamtamchik) | 0xcfc7834eb929e7E621F0Ba71d421A27Eddf6DDA1 | https://etherscan.io/verifySig/341038 | https://x.com/tamtamchik/status/2117179498231975954 |
| [folkyatina](https://research.lido.fi/u/folkyatina) | 0xCFfE0F3B089e46D8212408Ba061c425776E64322| - | https://x.com/folkyatina/status/1550112058003169284?s=20&t=9RHqr47D6r_5Vin6SrU5Qw |

## 1.4 Emergency Brakes: Arbitrum

**Address:** arb1: [`0xfDCf209A213a0b3C403d543F87E74FCbcA11de34`](https://app.safe.global/settings/setup?safe=arb1:0xfDCf209A213a0b3C403d543F87E74FCbcA11de34)

**Purpose of the multisig:** The multisig is used to disable deposits or withdrawals or both deposits and withdrawals for wstETH token bridge on Arbitrum side in case of an emergency.

**Quorum:** 3/5

**Forum topic:** [First launches of Lido on L2](https://research.lido.fi/t/lido-on-l2-first-launches/2786)

**Snapshot:** [Emergency Brakes multisig upgrade](https://snapshot.org/#/lido-snapshot.eth/proposal/0x2b368b535b2024394daff218d222e260dbc4543b6d4e49aa4700cc0a9233e86a)

**Contracts and Roles:**

###### L2 ERC20 Token Gateway arb1: [`0x07D4692291B9E30E326fd31706f686f83f331B82`](https://arbiscan.io/address/0x07D4692291B9E30E326fd31706f686f83f331B82)

* WITHDRAWALS_DISABLE_ROLE
* DEPOSITS_DISABLER_ROLE

**List of signers:**

| Name | Address | Verification | Public verification |
| --- | --- | --- | --- |
| [psirex](https://research.lido.fi/u/psirex) | 0xeF83852FaBd22bda23857abF171e05Bae9463F95 | https://etherscan.io/verifySig/340865 | https://research.lido.fi/t/emergency-brakes-signer-rotation/5286/8 |
| [TheDZhon](https://research.lido.fi/u/thedzhon/) | 0x59f8d74fe49d5ebeac069e3baf07eb4b614bd5a7 | https://etherscan.io/verifySig/23795 | https://research.lido.fi/t/emergency-brakes-signer-rotation/5286/2 |
| [dgusakov](https://research.lido.fi/u/dgusakov) | 0x989514afbf073ab4759e920729d93d1e4306d923 | https://etherscan.io/verifySig/340808 | https://x.com/d_gusakov/status/2116110433065349160 |
| [tamtamchik](https://research.lido.fi/u/tamtamchik) | 0xcfc7834eb929e7E621F0Ba71d421A27Eddf6DDA1 | https://etherscan.io/verifySig/341038 | https://x.com/tamtamchik/status/2117179498231975954 |
| [folkyatina](https://research.lido.fi/u/folkyatina) | 0xCFfE0F3B089e46D8212408Ba061c425776E64322| - | https://x.com/folkyatina/status/1550112058003169284?s=20&t=9RHqr47D6r_5Vin6SrU5Qw |

## 1.5 Emergency Brakes: Base

**Address:** base: [`0x0F9A0e7071B7B21bc7a8514DA2cd251bc1FF0725`](https://app.safe.global/settings/setup?safe=base:0x0F9A0e7071B7B21bc7a8514DA2cd251bc1FF0725)

**Purpose of the multisig:** The multisig is used to disable deposits or withdrawals or both deposits and withdrawals for wstETH token bridge on Base side in case of emergency.

**Quorum:** 3/5

**Forum topic:** [wstETH Deployment to Base and Ownership Acceptance by Lido DAO](https://research.lido.fi/t/wsteth-deployment-to-base-and-ownership-acceptance-by-lido-dao/5668)

**Snapshot:** [wstETH Deployment to Base and Ownership Acceptance by Lido DAO](https://snapshot.org/#/lido-snapshot.eth/proposal/0x8b35f64fffe67f67d4aeb2de2f3351404c54cd75a08277c035fa77065b6792f4)

**Contracts and Roles:**

###### L2ERC20TokenBridge: base:[`0xac9D11cD4D7eF6e54F14643a393F68Ca014287AB`](https://basescan.org/address/0xac9D11cD4D7eF6e54F14643a393F68Ca014287AB)

* WITHDRAWALS_DISABLE_ROLE
* DEPOSITS_DISABLER_ROLE

**List of signers:**

| Name | Address | Verification | Public verification |
| --- | --- | --- | --- |
| [psirex](https://research.lido.fi/u/psirex) | 0xeF83852FaBd22bda23857abF171e05Bae9463F95 | https://etherscan.io/verifySig/340865 | https://research.lido.fi/t/emergency-brakes-signer-rotation/5286/8 |
| [TheDZhon](https://research.lido.fi/u/thedzhon/) | 0x59f8d74fe49d5ebeac069e3baf07eb4b614bd5a7 | https://etherscan.io/verifySig/23795 | https://research.lido.fi/t/emergency-brakes-signer-rotation/5286/2 |
| [dgusakov](https://research.lido.fi/u/dgusakov) | 0x989514afbf073ab4759e920729d93d1e4306d923 | https://etherscan.io/verifySig/340808 | https://x.com/d_gusakov/status/2116110433065349160 |
| [tamtamchik](https://research.lido.fi/u/tamtamchik) | 0xcfc7834eb929e7E621F0Ba71d421A27Eddf6DDA1 | https://etherscan.io/verifySig/341038 | https://x.com/tamtamchik/status/2117179498231975954 |
| [folkyatina](https://research.lido.fi/u/folkyatina) | 0xCFfE0F3B089e46D8212408Ba061c425776E64322| - | https://x.com/folkyatina/status/1550112058003169284?s=20&t=9RHqr47D6r_5Vin6SrU5Qw |

## 1.6 Emergency Brakes: Binance Smart Chain (BSC)

**Address:** BSC: [`0xC2b778fCc3FF311Cf1abBF4E53880277bfD14C8f`](https://app.safe.global/settings/setup?safe=bnb:0xC2b778fCc3FF311Cf1abBF4E53880277bfD14C8f)

**Purpose of the multisig:** The multisig is used to pause deposits and withdrawals for wstETH token bridge on BSC side in case of emergency.

**Quorum:** 3/5

**Forum topic:** [Wormhole x Axelar | Lido Bridge: Implementation for wstETH on Binance Smart Chain](https://research.lido.fi/t/wormhole-x-axelar-lido-bridge-implementation-for-wsteth-on-bnb-chain/6012)

**Snapshot:** [Should the Lido DAO recognize the wstETH Bridge Endpoints on Binance Smart Chain as canonical?](https://snapshot.org/#/lido-snapshot.eth/proposal/0xcc52cdc83273b42a056cfc632889355595821a2cc9a59ba8adff66b30e9718f9)

**Contracts and Roles:**

###### NTTManager: BSC:[`0x6981F5621691CBfE3DdD524dE71076b79F0A0278`](https://bscscan.com/address/0x6981F5621691CBfE3DdD524dE71076b79F0A0278)
* pause capability

###### Wormhole Transceiver: BSC:[`0xbe3F7e06872E0dF6CD7FF35B7aa4Bb1446DC9986`](https://bscscan.com/address/0xbe3F7e06872E0dF6CD7FF35B7aa4Bb1446DC9986)
* pause capability

###### Axelar Transceiver: BSC:[`0x723AEAD29acee7E9281C32D11eA4ed0070c41B13`](https://bscscan.com/address/0x723AEAD29acee7E9281C32D11eA4ed0070c41B13)
* pause capability

**List of signers:**

| Name | Address | Verification | Public verification |
| --- | --- | --- | --- |
| [psirex](https://research.lido.fi/u/psirex) | 0xeF83852FaBd22bda23857abF171e05Bae9463F95 | https://etherscan.io/verifySig/340865 | https://research.lido.fi/t/emergency-brakes-signer-rotation/5286/8 |
| [TheDZhon](https://research.lido.fi/u/thedzhon/) | 0x59f8d74fe49d5ebeac069e3baf07eb4b614bd5a7 | https://etherscan.io/verifySig/23795 | https://research.lido.fi/t/emergency-brakes-signer-rotation/5286/2 |
| [dgusakov](https://research.lido.fi/u/dgusakov) | 0x989514afbf073ab4759e920729d93d1e4306d923 | https://etherscan.io/verifySig/340808 | https://x.com/d_gusakov/status/2116110433065349160 |
| [tamtamchik](https://research.lido.fi/u/tamtamchik) | 0xcfc7834eb929e7E621F0Ba71d421A27Eddf6DDA1 | https://etherscan.io/verifySig/341038 | https://x.com/tamtamchik/status/2117179498231975954 |
| [folkyatina](https://research.lido.fi/u/folkyatina) | 0xCFfE0F3B089e46D8212408Ba061c425776E64322| - | https://x.com/folkyatina/status/1550112058003169284?s=20&t=9RHqr47D6r_5Vin6SrU5Qw |

## 1.7 Emergency Brakes: Unichain

**Address:** Unichain: [`0xac8bc65814Dd0501674f6940aff1a4Ea78Fc20eF`](https://app.safe.global/settings/setup?safe=unichain:0xac8bc65814Dd0501674f6940aff1a4Ea78Fc20eF)

**Purpose of the multisig:** The multisig can disable bridge deposits and withdrawals for stETH and wstETH and pause token rate updates on Unichain in an emergency.

**Quorum:** 3/5

**Contracts and Roles:**

###### L2ERC20ExtendedTokensBridge: Unichain:[`0x1A513e9B6434a12C7bB5B9AF3B21963308DEE372`](https://uniscan.xyz/address/0x1A513e9B6434a12C7bB5B9AF3B21963308DEE372)

* WITHDRAWALS_DISABLER_ROLE
* DEPOSITS_DISABLER_ROLE

###### TokenRateOracle: Unichain:[`0xD835fAC9080396CCE95bDf9EcC7cc27Bab12c9f8`](https://uniscan.xyz/address/0xD835fAC9080396CCE95bDf9EcC7cc27Bab12c9f8)

* RATE_UPDATE_DISABLER_ROLE

**List of signers:**

| Name | Address | Verification | Public verification |
| --- | --- | --- | --- |
| [psirex](https://research.lido.fi/u/psirex) | 0xeF83852FaBd22bda23857abF171e05Bae9463F95 | https://etherscan.io/verifySig/340865 | https://research.lido.fi/t/emergency-brakes-signer-rotation/5286/8 |
| [TheDZhon](https://research.lido.fi/u/thedzhon/) | 0x59f8d74fe49d5ebeac069e3baf07eb4b614bd5a7 | https://etherscan.io/verifySig/23795 | https://research.lido.fi/t/emergency-brakes-signer-rotation/5286/2 |
| [dgusakov](https://research.lido.fi/u/dgusakov) | 0x989514afbf073ab4759e920729d93d1e4306d923 | https://etherscan.io/verifySig/340808 | https://x.com/d_gusakov/status/2116110433065349160 |
| [tamtamchik](https://research.lido.fi/u/tamtamchik) | 0xcfc7834eb929e7E621F0Ba71d421A27Eddf6DDA1 | https://etherscan.io/verifySig/341038 | https://x.com/tamtamchik/status/2117179498231975954 |
| [folkyatina](https://research.lido.fi/u/folkyatina) | 0xCFfE0F3B089e46D8212408Ba061c425776E64322 | - | https://x.com/folkyatina/status/1550112058003169284?s=20&t=9RHqr47D6r_5Vin6SrU5Qw |

## Legacy emergency brakes

### Ethereum legacy bridge roles

###### Mantle L1 ERC20 TokenBridge [`0x2D001d79E5aF5F65a939781FE228B267a8Ed468B`](https://etherscan.io/address/0x2D001d79E5aF5F65a939781FE228B267a8Ed468B)

* WITHDRAWALS_DISABLER_ROLE
* DEPOSITS_DISABLER_ROLE

###### ZKSync L1 ERC20 TokenBridge [`0x41527B2d03844dB6b0945f25702cB958b6d55989`](https://etherscan.io/address/0x41527B2d03844dB6b0945f25702cB958b6d55989)

* WITHDRAWALS_DISABLER_ROLE
* DEPOSITS_DISABLER_ROLE

###### Scroll L1 ERC20 TokenBridge [`0x6625c6332c9f91f2d27c304e729b86db87a3f504`](https://etherscan.io/address/0x6625c6332c9f91f2d27c304e729b86db87a3f504)

* WITHDRAWALS_DISABLER_ROLE
* DEPOSITS_DISABLER_ROLE

###### Mode L1 ERC20 Token Bridge [`0xD0DeA0a3bd8E4D55170943129c025d3fe0493F2A`](https://etherscan.io/address/0xD0DeA0a3bd8E4D55170943129c025d3fe0493F2A)

* WITHDRAWALS_DISABLER_ROLE
* DEPOSITS_DISABLER_ROLE

###### Zircuit Token Bridge: [`0x912C7271a6A3622dfb8B218eb46a6122aB046C79`](https://etherscan.io/address/0x912C7271a6A3622dfb8B218eb46a6122aB046C79)

* WITHDRAWALS_DISABLER_ROLE
* DEPOSITS_DISABLER_ROLE

###### Soneium L1 Lido Tokens Bridge [`0x2F543A7C9cc80Cc2427c892B96263098d23ee55a`](https://etherscan.io/address/0x2F543A7C9cc80Cc2427c892B96263098d23ee55a)

* WITHDRAWALS_DISABLER_ROLE
* DEPOSITS_DISABLER_ROLE

###### Lisk L1 ERC20 Token Bridge [`0x9348AF23B01F2B517AFE8f29B3183d2Bb7d69Fcf`](https://etherscan.io/address/0x9348AF23B01F2B517AFE8f29B3183d2Bb7d69Fcf)

* WITHDRAWALS_DISABLER_ROLE
* DEPOSITS_DISABLER_ROLE

###### Swellchain L1 ERC20 Token Bridge [`0xecf3376512EDAcA4FBB63d2c67d12a0397d24121`](https://etherscan.io/address/0xecf3376512EDAcA4FBB63d2c67d12a0397d24121)

* WITHDRAWALS_DISABLER_ROLE
* DEPOSITS_DISABLER_ROLE

### Emergency Brakes: Mantle

**Address:** mantle: [`0xa8579D42E34398267dE16e6eeeCdb7ED0EFF953C`](https://multisig.mantle.xyz/home?safe=mantle:0xa8579D42E34398267dE16e6eeeCdb7ED0EFF953C)

**Purpose of the multisig:** The multisig is used to disable deposits or withdrawals or both deposits and withdrawals for wstETH token bridge on Mantle side in case of emergency.

**Quorum:** 3/5

**Forum topic:** [wstETH Deployment on Mantle](https://research.lido.fi/t/wsteth-deployment-on-mantle/5991)

**Snapshot:** [wstETH Deployment on Mantle](https://snapshot.org/#/lido-snapshot.eth/proposal/0x349fa7409a99683405e71ddebaf5068f3dee7d4e6c9e4375198c4dc10c899bb9)

**Contracts and Roles:**

###### L2ERC20TokenBridge: mantle:[`0x9c46560D6209743968cC24150893631A39AfDe4d`](https://explorer.mantle.xyz/address/0x9c46560D6209743968cC24150893631A39AfDe4d)
* WITHDRAWALS_DISABLER_ROLE
* DEPOSITS_DISABLER_ROLE

**List of signers:**

| Name | Address | Verification | Public verification |
| --- | --- | --- | --- |
| [psirex](https://research.lido.fi/u/psirex) | 0x2a61d3ba5030Ef471C74f612962c7367ECa3a62d | - | https://research.lido.fi/t/emergency-brakes-multi-sig-upgrade/2608 |
| [TheDZhon](https://research.lido.fi/u/thedzhon/) | 0x59f8d74fe49d5ebeac069e3baf07eb4b614bd5a7 | https://etherscan.io/verifySig/23795 | https://research.lido.fi/t/emergency-brakes-signer-rotation/5286/2 |
| [kadmil](https://research.lido.fi/u/kadmil) | 0x6f5c9B92DC47C89155930E708fBc305b55A5519A | - | https://research.lido.fi/t/emergency-brakes-multi-sig-upgrade/2608 |
| [ujenjt](https://research.lido.fi/u/ujenjt) | 0xdd19274b614b5ecAcf493Bc43C380ef6B8dfB56c | - | https://research.lido.fi/t/emergency-brakes-multi-sig-upgrade/2608 |
| [folkyatina](https://research.lido.fi/u/folkyatina) | 0xCFfE0F3B089e46D8212408Ba061c425776E64322| - | https://x.com/folkyatina/status/1550112058003169284?s=20&t=9RHqr47D6r_5Vin6SrU5Qw |

### Emergency Brakes: ZKSync

**Address:** zksync: [`0x0D7F0A811978B3B62CbfF4EF6149B5909EAcfE94`](https://app.safe.global/settings/setup?safe=zksync:0x0D7F0A811978B3B62CbfF4EF6149B5909EAcfE94)

**Purpose of the multisig:** The multisig is used to disable deposits or withdrawals or both deposits and withdrawals for wstETH token bridge on zkSync side in case of emergency.

**Quorum:** 3/5

**Forum topic:** [wstETH Deployment on zkSync](https://research.lido.fi/t/wsteth-deployment-on-zksync/5701)

**Snapshot:** [wstETH Deployment on zkSync](https://snapshot.org/#/lido-snapshot.eth/proposal/0xd6c4a71c36bef27c4b5997223bd8612fe19177b46b238e78802a4a27fd5cdc9e)

**Contracts and Roles:**

###### L2ERC20TokenBridge: zksync:[`0xE1D6A50E7101c8f8db77352897Ee3f1AC53f782B`](https://explorer.zksync.io/address/0xE1D6A50E7101c8f8db77352897Ee3f1AC53f782B)

* WITHDRAWALS_DISABLER_ROLE
* DEPOSITS_DISABLER_ROLE

**List of signers:**

| Name | Address | Verification | Public verification |
| --- | --- | --- | --- |
| [psirex](https://research.lido.fi/u/psirex) | 0x2a61d3ba5030Ef471C74f612962c7367ECa3a62d | - | https://research.lido.fi/t/emergency-brakes-multi-sig-upgrade/2608 |
| [TheDZhon](https://research.lido.fi/u/thedzhon/) | 0x59f8d74fe49d5ebeac069e3baf07eb4b614bd5a7 | https://etherscan.io/verifySig/23795 | https://research.lido.fi/t/emergency-brakes-signer-rotation/5286/2 |
| [kadmil](https://research.lido.fi/u/kadmil) | 0x6f5c9B92DC47C89155930E708fBc305b55A5519A | - | https://research.lido.fi/t/emergency-brakes-multi-sig-upgrade/2608 |
| [ujenjt](https://research.lido.fi/u/ujenjt) | 0xdd19274b614b5ecAcf493Bc43C380ef6B8dfB56c | - | https://research.lido.fi/t/emergency-brakes-multi-sig-upgrade/2608 |
| [folkyatina](https://research.lido.fi/u/folkyatina) | 0xCFfE0F3B089e46D8212408Ba061c425776E64322| - | https://x.com/folkyatina/status/1550112058003169284?s=20&t=9RHqr47D6r_5Vin6SrU5Qw |

### Emergency Brakes: Scroll

**Address:** Scroll: [`0xF580753E334687C0d6b88EF563a258f048384Ee6`](https://app.safe.global/settings/setup?safe=scr:0xF580753E334687C0d6b88EF563a258f048384Ee6)

**Purpose of the multisig:** The multisig is used to disable deposits and/or withdrawals for wstETH token bridge on Scroll side in case of an emergency.

**Quorum:** 3/5

**Forum topic:** [wstETH Deployment on Scroll](https://research.lido.fi/t/wsteth-deployment-on-scroll/6603)

**Snapshot:** [Should the Lido DAO recognize the wstETH Bridge Endpoints on Scroll as canonical?](https://snapshot.org/#/lido-snapshot.eth/proposal/0xcdb7d84ea80d914a4abffd689ecf9bdc4bb05d47f1fdbdda8793d555381a0493)

**Contracts and Roles:**

###### L2 Lido Gateway: Scroll:[`0x8aE8f22226B9d789A36AC81474e633f8bE2856c9`](https://scrollscan.com/address/0x8aE8f22226B9d789A36AC81474e633f8bE2856c9)

* WITHDRAWALS_DISABLER_ROLE
* DEPOSITS_DISABLER_ROLE

**List of signers:**

| Name | Address | Verification | Public verification |
| --- | --- | --- | --- |
| [psirex](https://research.lido.fi/u/psirex) | 0x2a61d3ba5030Ef471C74f612962c7367ECa3a62d | - | https://research.lido.fi/t/emergency-brakes-multi-sig-upgrade/2608 |
| [TheDZhon](https://research.lido.fi/u/thedzhon/) | 0x59f8d74fe49d5ebeac069e3baf07eb4b614bd5a7 | https://etherscan.io/verifySig/23795 | https://research.lido.fi/t/emergency-brakes-signer-rotation/5286/2 |
| [kadmil](https://research.lido.fi/u/kadmil) | 0x6f5c9B92DC47C89155930E708fBc305b55A5519A | - | https://research.lido.fi/t/emergency-brakes-multi-sig-upgrade/2608 |
| [ujenjt](https://research.lido.fi/u/ujenjt) | 0xdd19274b614b5ecAcf493Bc43C380ef6B8dfB56c | - | https://research.lido.fi/t/emergency-brakes-multi-sig-upgrade/2608 |
| [folkyatina](https://research.lido.fi/u/folkyatina) | 0xCFfE0F3B089e46D8212408Ba061c425776E64322| - | https://x.com/folkyatina/status/1550112058003169284?s=20&t=9RHqr47D6r_5Vin6SrU5Qw |

### Emergency Brakes: Mode

**Address:** Mode: [`0x244912352A639001ceCFa208cDaa7CB474c9eadE`](https://safe.optimism.io/home?safe=mode:0x244912352A639001ceCFa208cDaa7CB474c9eadE)

**Purpose of the multisig:** The multisig is used to disable deposits or withdrawals or both deposits and withdrawals for wstETH token bridge on Mode side in case of emergency.

**Quorum:** 3/5

**Forum topic:** [wstETH Deployment on Mode](https://research.lido.fi/t/wsteth-deployment-on-mode/7365)

**Snapshot:** [Should the Lido DAO recognize the wstETH Bridge Endpoints on Mode as canonical?](https://snapshot.org/#/lido-snapshot.eth/proposal/0x6bc51c2b07a9345a03a0bc0acb72ccc9f63879c981f3a6954164d110c5d330b2)

**Contracts and Roles:**

###### L2ERC20TokenBridge: Mode:[`0xb8161F28a5a38cE58f155D9A96bDAc0104985FAc`](https://explorer.mode.network/address/0xb8161F28a5a38cE58f155D9A96bDAc0104985FAc)

* WITHDRAWALS_DISABLER_ROLE
* DEPOSITS_DISABLER_ROLE

**List of signers:**

| Name | Address | Verification | Public verification |
| --- | --- | --- | --- |
| [psirex](https://research.lido.fi/u/psirex) | 0x2a61d3ba5030Ef471C74f612962c7367ECa3a62d | - | https://research.lido.fi/t/emergency-brakes-multi-sig-upgrade/2608 |
| [TheDZhon](https://research.lido.fi/u/thedzhon/) | 0x59f8d74fe49d5ebeac069e3baf07eb4b614bd5a7 | https://etherscan.io/verifySig/23795 | https://research.lido.fi/t/emergency-brakes-signer-rotation/5286/2 |
| [kadmil](https://research.lido.fi/u/kadmil) | 0x6f5c9B92DC47C89155930E708fBc305b55A5519A | - | https://research.lido.fi/t/emergency-brakes-multi-sig-upgrade/2608 |
| [ujenjt](https://research.lido.fi/u/ujenjt) | 0xdd19274b614b5ecAcf493Bc43C380ef6B8dfB56c | - | https://research.lido.fi/t/emergency-brakes-multi-sig-upgrade/2608 |
| [folkyatina](https://research.lido.fi/u/folkyatina) | 0xCFfE0F3B089e46D8212408Ba061c425776E64322| - | https://x.com/folkyatina/status/1550112058003169284?s=20&t=9RHqr47D6r_5Vin6SrU5Qw |

### Emergency Brakes: Zircuit

**Address:** Zircuit: [`0x9Bff79BF7226cB5C16d0Cca9c1dc60450feE560d`](https://safe.zircuit.com/settings/setup?safe=zircuit-mainnet:0x9Bff79BF7226cB5C16d0Cca9c1dc60450feE560d)

**Purpose of the multisig:** The multisig is used to disable deposits or withdrawals or both deposits and withdrawals for wstETH token bridge on Zircuit side in case of emergency.

**Quorum:** 3/5

**Forum topic:** [wstETH Deployment on Zircuit](https://research.lido.fi/t/wsteth-deployment-to-zircuit-and-ownership-acceptance-by-lido-dao/8602)

**Snapshot:** [Should the Lido DAO recognize the wstETH bridge endpoints on Zircuit as canonical?](https://snapshot.org/#/lido-snapshot.eth/proposal/0xac55c2cd8610c3b72cb769cec6b97891b5880f2f1f458eda2eb17218332cef6f)

**Contracts and Roles:**

###### L2ERC20TokenBridge: Zircuit:[`0xF4DC271cA48446a5d2b97Ff41D39918DF8A4Eb0e`](https://explorer.zircuit.com/address/0xF4DC271cA48446a5d2b97Ff41D39918DF8A4Eb0e)
* WITHDRAWALS_DISABLER_ROLE
* DEPOSITS_DISABLER_ROLE

**List of signers:**

| Name | Address | Verification | Public verification |
| --- | --- | --- | --- |
| [psirex](https://research.lido.fi/u/psirex) | 0x2a61d3ba5030Ef471C74f612962c7367ECa3a62d | - | https://research.lido.fi/t/emergency-brakes-multi-sig-upgrade/2608 |
| [TheDZhon](https://research.lido.fi/u/thedzhon/) | 0x59f8d74fe49d5ebeac069e3baf07eb4b614bd5a7 | https://etherscan.io/verifySig/23795 | https://research.lido.fi/t/emergency-brakes-signer-rotation/5286/2 |
| [kadmil](https://research.lido.fi/u/kadmil) | 0x6f5c9B92DC47C89155930E708fBc305b55A5519A | - | https://research.lido.fi/t/emergency-brakes-multi-sig-upgrade/2608 |
| [ujenjt](https://research.lido.fi/u/ujenjt) | 0xdd19274b614b5ecAcf493Bc43C380ef6B8dfB56c | - | https://research.lido.fi/t/emergency-brakes-multi-sig-upgrade/2608 |
| [folkyatina](https://research.lido.fi/u/folkyatina) | 0xCFfE0F3B089e46D8212408Ba061c425776E64322| - | https://x.com/folkyatina/status/1550112058003169284?s=20&t=9RHqr47D6r_5Vin6SrU5Qw |

### Emergency Brakes: Soneium

**Address:** Soneium: [`0x993F92e031B86b229D639463325f9d6a51609b43`](https://app.safe.protofire.io/settings/setup?safe=soneium:0x993F92e031B86b229D639463325f9d6a51609b43)

**Purpose of the multisig:** The multisig is used to disable deposits or withdrawals or both deposits and withdrawals for stETH and wstETH token bridge and disable token rate updates on Soneium side in case of an emergency.

**Quorum:** 3/5

**Forum topics:**\
[stETH/wstETH deployment on Soneium](https://research.lido.fi/t/steth-wsteth-deployment-on-soneium/9389)\
[NEC-2: Recognition of stETH and wstETH Bridge Endpoints on Soneium as Canonical](https://research.lido.fi/t/nec-2-recognition-of-steth-and-wsteth-bridge-endpoints-on-soneium-as-canonical/9427)

**Contracts and Roles:**

###### L2ERC20ExtendedTokensBridge: Soneium:[`0xb4a0Cc7bE277DC9F9CBB6fbE8574B6f5221018D8`](https://soneium.blockscout.com/address/0xb4a0Cc7bE277DC9F9CBB6fbE8574B6f5221018D8)

* WITHDRAWALS_DISABLER_ROLE
* DEPOSITS_DISABLER_ROLE

###### TokenRateOracle: Soneium:[`0xDff6f372e8c16b2b9e95c55bDfe74C0bA3F90265`](https://soneium.blockscout.com/address/0xDff6f372e8c16b2b9e95c55bDfe74C0bA3F90265)

* RATE_UPDATE_DISABLER_ROLE

**List of signers:**

| Name | Address | Verification | Public verification |
| --- | --- | --- | --- |
| [psirex](https://research.lido.fi/u/psirex) | 0x2a61d3ba5030Ef471C74f612962c7367ECa3a62d | - | https://research.lido.fi/t/emergency-brakes-multi-sig-upgrade/2608 |
| [TheDZhon](https://research.lido.fi/u/thedzhon/) | 0x59f8d74fe49d5ebeac069e3baf07eb4b614bd5a7 | https://etherscan.io/verifySig/23795 | https://research.lido.fi/t/emergency-brakes-signer-rotation/5286/2 |
| [kadmil](https://research.lido.fi/u/kadmil) | 0x6f5c9B92DC47C89155930E708fBc305b55A5519A | - | https://research.lido.fi/t/emergency-brakes-multi-sig-upgrade/2608 |
| [ujenjt](https://research.lido.fi/u/ujenjt) | 0xdd19274b614b5ecAcf493Bc43C380ef6B8dfB56c | - | https://research.lido.fi/t/emergency-brakes-multi-sig-upgrade/2608 |
| [folkyatina](https://research.lido.fi/u/folkyatina) | 0xCFfE0F3B089e46D8212408Ba061c425776E64322 | - | https://x.com/folkyatina/status/1550112058003169284?s=20&t=9RHqr47D6r_5Vin6SrU5Qw |

### Emergency Brakes: Lisk

**Address:** Lisk: [`0x1356C0b19c2531bBf0Dd23E585b7C7f7096EeC39`](https://app.safe.protofire.io/settings/setup?safe=lisk:0x1356C0b19c2531bBf0Dd23E585b7C7f7096EeC39)

**Purpose of the multisig:** The multisig is used to disable deposits or withdrawals or both deposits and withdrawals for wstETH token bridge on Lisk side in case of an emergency.

**Quorum:** 3/5

**Forum topics:**\
[Temperature Check | wstETH Deployment to Lisk and Ownership Acceptance by Lido NEC](https://research.lido.fi/t/temperature-check-wsteth-deployment-to-lisk-and-ownership-acceptance-by-lido-nec/6669)\
[NEC-4: Recognition of wstETH Bridge Endpoints on Lisk as Canonical](https://research.lido.fi/t/nec-4-recognition-of-wsteth-bridge-endpoints-on-lisk-as-canonical/9637)

**Contracts and Roles:**

###### L2ERC20TokenBridge: Lisk:[`0xca498Ee83eD3546321d4DC25e2789B0624F15f68`](https://blockscout.lisk.com/address/0xca498Ee83eD3546321d4DC25e2789B0624F15f68)

* WITHDRAWALS_DISABLER_ROLE
* DEPOSITS_DISABLER_ROLE

**List of signers:**

| Name | Address | Verification | Public verification |
| --- | --- | --- | --- |
| [psirex](https://research.lido.fi/u/psirex) | 0x2a61d3ba5030Ef471C74f612962c7367ECa3a62d | - | https://research.lido.fi/t/emergency-brakes-multi-sig-upgrade/2608 |
| [TheDZhon](https://research.lido.fi/u/thedzhon/) | 0x59f8d74fe49d5ebeac069e3baf07eb4b614bd5a7 | https://etherscan.io/verifySig/23795 | https://research.lido.fi/t/emergency-brakes-signer-rotation/5286/2 |
| [kadmil](https://research.lido.fi/u/kadmil) | 0x6f5c9B92DC47C89155930E708fBc305b55A5519A | - | https://research.lido.fi/t/emergency-brakes-multi-sig-upgrade/2608 |
| [ujenjt](https://research.lido.fi/u/ujenjt) | 0xdd19274b614b5ecAcf493Bc43C380ef6B8dfB56c | - | https://research.lido.fi/t/emergency-brakes-multi-sig-upgrade/2608 |
| [folkyatina](https://research.lido.fi/u/folkyatina) | 0xCFfE0F3B089e46D8212408Ba061c425776E64322 | - | https://x.com/folkyatina/status/1550112058003169284?s=20&t=9RHqr47D6r_5Vin6SrU5Qw |

### Emergency Brakes: Swellchain

**Address:** Swellchain: `0xC2b778fCc3FF311Cf1abBF4E53880277bfD14C8f`

**Purpose of the multisig:** The multisig is used to disable deposits or withdrawals or both deposits and withdrawals for wstETH token bridge on Swellchain side in case of an emergency.

**Quorum:** 3/5

**Forum topics:**\
[wstETH deployment on Swellchain](https://research.lido.fi/t/wsteth-deployment-on-swellchain/9524)\
[NEC-5: Recognition of wstETH Bridge Endpoints on Swellchain as Canonical](https://research.lido.fi/t/nec-5-recognition-of-wsteth-bridge-endpoints-on-swellchain-as-canonical/10026)

**Contracts and Roles:**

###### L2ERC20TokenBridge: Swellchain: `0x8311496799B8C2C7f13bC32c123ac4Eea068e6F0`

* WITHDRAWALS_DISABLER_ROLE
* DEPOSITS_DISABLER_ROLE

**List of signers:**

| Name | Address | Verification | Public verification |
| --- | --- | --- | --- |
| [psirex](https://research.lido.fi/u/psirex) | 0x2a61d3ba5030Ef471C74f612962c7367ECa3a62d | - | https://research.lido.fi/t/emergency-brakes-multi-sig-upgrade/2608 |
| [TheDZhon](https://research.lido.fi/u/thedzhon/) | 0x59f8d74fe49d5ebeac069e3baf07eb4b614bd5a7 | https://etherscan.io/verifySig/23795 | https://research.lido.fi/t/emergency-brakes-signer-rotation/5286/2 |
| [kadmil](https://research.lido.fi/u/kadmil) | 0x6f5c9B92DC47C89155930E708fBc305b55A5519A | - | https://research.lido.fi/t/emergency-brakes-multi-sig-upgrade/2608 |
| [ujenjt](https://research.lido.fi/u/ujenjt) | 0xdd19274b614b5ecAcf493Bc43C380ef6B8dfB56c | - | https://research.lido.fi/t/emergency-brakes-multi-sig-upgrade/2608 |
| [folkyatina](https://research.lido.fi/u/folkyatina) | 0xCFfE0F3B089e46D8212408Ba061c425776E64322 | - | https://x.com/folkyatina/status/1550112058003169284?s=20&t=9RHqr47D6r_5Vin6SrU5Qw |

