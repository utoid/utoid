# UTOID FAQ

## General

### 1) What is UTOID?
UTOID is an identity-first system that combines an anonymous transport network
(IPv7), a settlement chain (utocoin), and a wallet layer. It enables
private routing, low-latency off-chain payments, and on-chain finality when
needed.

### 2) What is the difference between UTOID and A7?
UTOID is the canonical identifier format across the system. A7 is the same
format used specifically as the IPv7 network address.

### 3) Is UTOID a blockchain or a network?
It is both. utocoin is the settlement chain, while IPv7 is the transport layer
that routes traffic and supports anonymous connectivity.

### 4) What is the current network status?
UTOID currently operates as a testnet. The focus is on protocol validation,
reliability, and developer integration.

## Wallet and payments

### 5) What does a wallet do?
A wallet manages keys and identities, tracks stakes and cheques, and helps
users sign and verify Promises. It can also synchronize payment records
across devices.

### 6) Do I need to run a full node?
No. A wallet that supports simplified payment verification (SPV) can check
whether a transaction is included in a block without running a full node.

### 7) What are stake, cheque, and promise?
- **Stake**: on-chain collateral locked for a defined period.
- **Cheque**: on-chain UTXO used as a spendable payment unit.
- **Promise**: a signed off-chain commitment that references stake and cheque
  proofs.

### 8) How do off-chain payments remain safe?
A Promise is backed by on-chain collateral. If the payer signs Promises for
two different recipients using the same payment identifier, the recipient whose
Promise names the stake can present both claims and authorize the collateral
burn. The node verifies the evidence in the spending transaction and its
witness. Wallets use the UIP-3 templates on networks that enforce UIP-2.

### 9) Are off-chain payments instant?
Off-chain updates are designed to be low latency. Finality remains available on
chain when settlement is required.

### 10) What happens if a counterparty goes offline?
A payee who already has a fully signed settlement transaction can broadcast
it while the payer is offline. Under UIP-3, the cheque spend requires
transaction signatures from both parties.

## IPv7 network

### 11) How does IPv7 provide anonymity?
IPv7 uses neighbor-limited visibility and multi-hop routing. Each hop only sees
adjacent peers, and payloads are encrypted end to end.

### 12) How are routing fees handled?
Relays can quote prices per hop. When payments are enabled, a wallet can
track routing costs and settle them in utocoin.

### 13) Can IPv7 be used without payments?
Yes. IPv7 can be used purely as a transport layer. The payment layer is
optional depending on the application.

### 14) What are the IPv7 roles?
- **Peer**: participates in routing and forwarding.
- **Relay**: provides paid forwarding capacity.
- **Server**: hosts application endpoints on the network.

## Mining and economics

### 15) What proof-of-work algorithm is used?
utocoin uses RandomX proof-of-work.

### 16) What is the block time?
The target block time is 1 minute.

### 17) How does the halving schedule work?
The initial block reward is 50 coin. The reward halves every 2,100,000 blocks
(approximately 4 years) for three halvings. After the third halving, block
rewards remain constant.

### 18) What is the genesis allocation?
The entire reserve of 26,280,000 coins is dedicated to ecosystem project
grants. The first 75% unlocks at block height 525,600 in 215 independently
spendable outputs. The remaining 25% unlocks at height 1,051,200 in one
output requiring three of four signatures. The UTOID Foundation must pay
out the full reserve as grants before block height 6,300,000, when the
block subsidy halves for the last time.

Grants fund the next stage of projects that have demonstrated results.
The Foundation requires no rights in return. By year-end, it must publish
next year’s grant themes, amounts by theme, and evaluation criteria.
It reviews proposals publicly and publishes each recipient, rationale,
amount, and on-chain payment reference. The Foundation must disclose all
addresses it controls. Neither it nor those addresses may receive grants.

At their public presentations, teams must commit to reporting their use
of funds and project progress, specifying what they will publish, when,
and where. Recipients must report publicly as promised and show how they
met those commitments if they apply again.

See [Genesis Reserve and Ecosystem Grants](WHITE_PAPER.md#genesis-reserve-and-ecosystem-grants).

## Governance and roadmap

### 19) Is UTOID fully decentralized?
UTOID is designed for open participation and community-driven evolution while
allowing pragmatic coordination where needed for performance and safety.

### 20) Will protocols evolve over time?
Yes. Protocol changes are expected to follow transparent review and versioned
releases. Details are documented alongside the corresponding implementations.

## Developer integration

### 21) Where should I start if I want to integrate?
Start with [How UTOID Works](HOW_IT_WORKS.md) and the IPv7 overview. For
payments, consult the API or SDK documentation for the wallet you choose.

### 22) What APIs are available?
Available interfaces vary by wallet. Wallets can offer authenticated HTTP
or IPv7 APIs for payments, cheques, stakes, synchronization, and status
queries. Some also provide SDKs with typed clients for common workflows.

### 23) Does UTOID support Web2 integration?
Yes. Existing services can use a wallet’s API or SDK to add UTOID features
incrementally without rewriting their entire stack.

## Documentation

### 24) Where can I find the main docs?
- How UTOID works: https://github.com/utoid/utoid/blob/main/HOW_IT_WORKS.md
- White paper: https://github.com/utoid/utoid/blob/main/WHITE_PAPER.md
- [Wallet payment templates (UIP-3)](https://github.com/utoid/uips/blob/main/uip-0003.md)
- IPv7 overview: https://github.com/utoid/ipv7/blob/main/docs/OVERVIEW.md

### 25) How can I contribute?
See CONTRIBUTING.md in this repository for the process and expectations.
