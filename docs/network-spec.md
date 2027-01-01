FaturChain Network Specification

1. Project Identity

- Network name: FaturChain
- Native coin: FaturCoin
- Symbol: FTR
- Planned chain ID: 7777
- Virtual machine: Ethereum Virtual Machine (EVM)
- Planned consensus: QBFT

2. Network Status

Development stage. The public blockchain network has not been launched.

3. Consensus Design

FaturChain plans to use QBFT consensus with multiple independent validators.

Validator addresses must be generated from actual validator nodes before finalizing the genesis configuration.

No private keys or validator secrets may be stored in this repository.

4. Planned Network Components

- Genesis configuration
- Validator nodes
- JSON-RPC endpoint
- Peer-to-peer networking
- Block explorer
- Wallet compatibility
- Monitoring and backup systems

5. Security Requirements

- Protect validator private keys.
- Use independent validator operators.
- Test consensus and network recovery.
- Review smart contracts before deployment.
- Never accept real payments before the network and transaction system are independently verified.

6. Launch Requirements

The network must pass validator, transaction, RPC, security, and recovery testing before public testnet launch.

7. Important Notice

Chain ID 7777 is a planned identifier. FaturChain is not currently an operational public blockchain. No live FTR trading or payment service is available.
