# Foundry Upgradeable Contracts

A demonstration of upgradeable smart contracts using the UUPS (Universal Upgradeable Proxy Standard) pattern with OpenZeppelin's upgradeable contracts.

## Overview

This project showcases how to implement, deploy, and upgrade smart contracts while preserving state and contract addresses. The implementation uses:

- **UUPS Proxy Pattern** for upgradeable functionality
- **OpenZeppelin Upgradeable Contracts** for security and standards
- **Foundry** for development, testing, and deployment

## Project Structure

```
src/
├── BoxV1.sol          # Initial contract implementation
└── BoxV2.sol          # Upgraded contract with additional functionality

script/
├── DeployBox.s.sol    # Deploy initial proxy and implementation
└── UpgradeBox.s.sol   # Upgrade proxy to new implementation

test/
└── DeployAndUpgradeTest.t.sol  # Tests for deployment and upgrade process
```

## Contracts

### BoxV1

- Basic storage contract with `getNumber()` and `version()` functions
- Inherits from `Initializable`, `UUPSUpgradeable`, and `OwnableUpgradeable`
- Only owner can authorize upgrades

### BoxV2

- Enhanced version with `setNumber()` functionality
- Maintains same storage layout for upgrade compatibility
- Returns version 2 to demonstrate successful upgrade

## Key Features

- **State Preservation**: Contract state is maintained across upgrades
- **Access Control**: Only contract owner can perform upgrades
- **Automated Testing**: Comprehensive tests for deployment and upgrade flows
- **DevOps Integration**: Uses `foundry-devops` for deployment management

## Usage

### Build

```bash
forge build
```

### Test

```bash
forge test
```

### Deploy

```bash
forge script script/DeployBox.s.sol --rpc-url <RPC_URL> --private-key <PRIVATE_KEY> --broadcast
```

### Upgrade

```bash
forge script script/UpgradeBox.s.sol --rpc-url <RPC_URL> --private-key <PRIVATE_KEY> --broadcast
```

## Dependencies

- [OpenZeppelin Contracts Upgradeable](https://github.com/OpenZeppelin/openzeppelin-contracts-upgradeable)
- [Foundry DevOps](https://github.com/chainaccelorg/foundry-devops)
- [Forge Standard Library](https://github.com/foundry-rs/forge-std)

## Learning Source

This project was developed as part of the **Cyfrin Updraft** Advanced Foundry course, demonstrating practical implementation of upgradeable smart contracts.

## Important Notes

- Always test upgrades thoroughly on testnets before mainnet deployment
- Ensure storage layout compatibility when creating new contract versions
- Keep private keys secure and never commit them to version control
