# Tests — Transmuter Reentrancy PoC

This README explains how to run the Foundry tests for TransmuterReentrancyExploitTest.t.sol (PoC + sanity tests).

## Prerequisites
- Foundry (forge, cast, anvil) installed and on PATH
- Clone the repository
```
git clone https://github.com/alchemix-finance/v3-poc.git
```
- (Optional) Copy the file TransmuterReentrancyExploitTest.t.sol and paste on src/test/

## Common commands

Run the full test suite (local, no fork):
```bash
forge test -vvvv
```

Run only the Reentrancy test contract:
```bash
forge test --match-contract ReentrancyExploitTest -vvvv
```

Run a single test in that contract:
```bash
forge test --match-contract ReentrancyExploitTest --match-test testCreateRedemptionReentrancy -vvvv
```
