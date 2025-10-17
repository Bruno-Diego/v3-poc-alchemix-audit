# Tests — Transmuter Reentrancy PoC

This README explains how to run the Foundry tests for TransmuterReentrancyExploitTest.t.sol (PoC + sanity tests).

## Prerequisites
- Foundry (forge, cast, anvil) installed and on PATH
- Clone the Alchemix v3-poc official repository
```
git clone https://github.com/alchemix-finance/v3-poc.git
```
- Copy the file TransmuterReentrancyExploitTest.t.sol (or the test code inside it)  and paste on src/test/

## Common commands

Run only the Reentrancy test contract:
```bash
forge test --match-contract ReentrancyExploitTest
```

Run a single test in that contract:
```bash
forge test --match-contract ReentrancyExploitTest --match-test testCreateRedemptionReentrancy -vvvv
```
