# FaturChain Testing Plan

## 1. Objective

Verify that FaturChain components work correctly before any production deployment.

## 2. Genesis Configuration Tests

- Validate JSON syntax.
- Verify chain ID is 7777.
- Verify QBFT consensus parameters.
- Verify validator addresses.
- Verify genesis configuration consistency.

## 3. Validator Tests

- Start all configured validator nodes.
- Verify peer connectivity.
- Confirm block production.
- Test validator restart.
- Test validator disconnection and recovery.

## 4. Transaction Tests

- Send test transactions.
- Verify transaction receipts.
- Verify account balances.
- Check gas fee calculations.
- Test invalid transactions.

## 5. Smart Contract Tests

- Test FTR total supply.
- Test token transfers.
- Test access control.
- Test unauthorized minting attempts.
- Test contract deployment and interaction.

## 6. Security Tests

- Check private key handling.
- Review RPC access restrictions.
- Test node permissions.
- Scan smart contracts for vulnerabilities.
- Perform independent security reviews.

## 7. Acceptance Criteria

The network must not be considered production-ready until:

- All required validators operate correctly.
- QBFT consensus is stable.
- Transactions are confirmed correctly.
- Smart contracts pass their tests.
- Security issues are addressed.
- Recovery procedures are verified.

## 8. Current Status

These are planned tests. They have not yet been executed.

FaturChain remains under development and is not a production network.
