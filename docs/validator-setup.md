# FaturChain Validator Setup

## 1. Overview

FaturChain is a planned EVM-compatible blockchain network using QBFT consensus.

- Network name: FaturChain
- Chain ID: 7777
- Consensus: QBFT
- Target block period: 2 seconds
- Planned validators: 4

## 2. Validator Requirements

Each validator must have:

- A dedicated node environment.
- A unique validator account.
- Secure private-key storage.
- Stable network connectivity.
- Sufficient CPU, memory, and storage.
- Monitoring and backup procedures.

## 3. Key Security

- Never publish validator private keys.
- Never commit keystore files or passwords.
- Do not share recovery phrases.
- Store backups securely offline.
- Use separate accounts for testing and production.

## 4. Network Initialization

The network must first generate a genesis file containing the approved validator addresses.

The current QBFT configuration is an initial configuration draft. It must be validated using Hyperledger Besu before any network launch.

## 5. Testing

Before production:

1. Generate validator keys in a secure environment.
2. Generate and inspect the genesis file.
3. Start the validator nodes.
4. Verify block production and consensus.
5. Test node failure and recovery.
6. Review network security.

## 6. Production Status

FaturChain is currently under development.

This document does not indicate that a public network or operational validator service is running.
