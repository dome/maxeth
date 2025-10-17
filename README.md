# MaxETH — Layer 1 Blockchain with Ethereum-like Infrastructure

## Project Overview

MaxETH is a Layer 1 blockchain built to provide infrastructure similar to Ethereum. It is fully compatible with the Ethereum Virtual Machine (EVM), enabling developers to deploy DApps and smart contracts on MaxETH without changing code originally written for Ethereum.

## Key Highlights

- **EVM Compatibility**: Supports existing Ethereum smart contracts and DApps.
- **Hybrid Consensus**: Starts with Proof-of-Work (PoW) and hardforks to Proof-of-Stake (PoS).
- **Economic Model**: Clear and sustainable tokenomics design.
- **Developer Friendly**: Works seamlessly with the Ethereum tooling ecosystem.

## Technical Architecture

### Consensus Mechanism

MaxETH uses a two-phase consensus approach:

1. **Phase 1: Proof-of-Work (PoW)**
   - Duration: first 12 months
   - Algorithm: Ethash (same as Ethereum pre-Merge)
   - Block time: ~13 seconds
   - Difficulty adjustment: every ~13,000 blocks

2. **Phase 2: Proof-of-Stake (PoS)**
   - Transition via a planned hardfork after 1 year
   - Targets Casper FFG and sharding-based scalability
   - Reduces energy consumption by ~99%
   - Increases throughput and TPS

### Tokenomics

- **Token Name**: MaxETH
- **Total Supply (PoW phase)**: ~3,000,000 MaxETH expected
- **Block Reward**: 2 MaxETH per block (matching Ethereum’s classic reward)
- **Halving**: No halving; chain transitions to PoS after year one
- **Staking Rewards (PoS phase)**: Target ~3–5% annually

### Technical Specifications

- **Block Size**: 30 MB
- **Gas Limit**: 15,000,000
- **Virtual Machine**: Ethereum Virtual Machine (EVM)
- **Languages**: Solidity, Vyper, Yul
- **Hashing Algorithm**: Keccak-256

### Testing with Ethereum Clients (Geth and Erigon)

We validated MaxETH using two Ethereum clients — `geth` and `erigon` — to confirm protocol compatibility and block/header processing during the PoW phase.

- Geth: PoW sealing continuously mined new blocks and extended the canonical chain.
- Erigon: Processed headers/blocks and updated state consistently.

Screenshots from the tests:

![Geth — Sealing Blocks](./geth.png)

![Erigon — Processing Headers](./erigon.png)

## Roadmap

### Phase 1: PoW Launch (0–1 year)
- [x] Build core protocol
- [x] Configure PoW genesis network
- [ ] Grow community and miner support
- [ ] Develop explorer and wallet

### Phase 2: PoS Transition (Year 2)
- [ ] Implement PoS protocol
- [ ] Launch PoS testnet
- [ ] Perform full-system security audit
- [ ] Plan and execute hardfork to PoS

### Phase 3: Ecosystem Expansion (Year 3+)
- [ ] Introduce Layer 2 solutions
- [ ] Establish developer grant program
- [ ] Expand ecosystem partnerships
- [ ] Scale out sharding

## Using MaxETH

### For Developers

Developers can leverage familiar Ethereum tools:
- Foundry for development, testing, and deployment
- MetaMask and WalletConnect for wallets
- Ethers.js or Web3.js for connectivity

### For Users

- Transfer MaxETH similarly to ETH
- Use DApps deployed on MaxETH
- Participate in staking in the PoS phase

### For Miners (PoW Phase)

- Use GPU mining rigs similar to Ethereum
- Compatible with common miners like PhoenixMiner and lolMiner
- Point pool configuration to the MaxETH network

## Comparison with Ethereum

| Feature | Ethereum | MaxETH |
|---------|----------|--------|
| Consensus | PoS | PoW → PoS |
| Block Time | ~12 sec | ~13 sec |
| Initial Supply | ~72M ETH | 0 MaxETH |
| First Year Supply | ~4.2M ETH | ~3M MaxETH |
| EVM Compatibility | Native | Full |
| Smart Contract | Solidity, Vyper | Solidity, Vyper |

## FAQ

**Why start with PoW and then move to PoS?**
Starting with PoW supports fair early distribution and allows broad participation from the community, then transitions to an energy-efficient and scalable PoS.

**How will the hardfork to PoS be executed?**
We will plan the hardfork carefully, launch a dedicated PoS testnet, and provide sufficient lead time for developers to adapt.

**Can Ethereum DApps run on MaxETH?**
Yes. MaxETH is fully EVM-compatible, so most Ethereum DApps can be deployed without code changes.

## Team & Community

- **Core Team**: Experienced blockchain engineers
- **Advisors**: Experts in blockchain and cryptocurrency
- **Community**: Discord, Telegram, Twitter

## More Information

- **Website**: [maxeth.io](https://maxeth.io)
- **Documentation**: [docs.maxeth.io](https://docs.maxeth.io)
- **GitHub**: [github.com/maxeth](https://github.com/maxeth)
- **Explorer**: [explorer.maxeth.io](https://explorer.maxeth.io)

## License

MaxETH is released under the [MIT License](LICENSE).

---

*This document is v1.0 and may be updated as the project evolves.*