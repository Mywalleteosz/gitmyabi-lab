# gitmyabi-lab

Hardhat 3 lab for Solidity contracts and generated `viem` clients.

## Contracts

| Contract | Description |
| --- | --- |
| `Counter` | Counter with `inc` / `incBy` and an `Increment` event |
| `SimpleStorage` | Stores and returns a single `uint256` |
| `OwnerVault` | Owner-only vault for ETH, ERC-20, ERC-721 and ERC-1155 assets |

> These contracts are for learning and experiments. They have not been audited.

## Stack

Solidity 0.8.38, Hardhat 3, TypeScript, viem, `node:test`, Hardhat Ignition, GitMyABI.

## Getting started

```shell
npm install
npm test
```

The `@gitmyabi` scope is installed from `https://npm.gitmyabi.com/` (see `.npmrc`).

## Tests

- `test/Counter.ts`: events and state
- `test/SimpleStorage.ts`: read and write
- `test/GitMyABI.ts`: calls a contract through the generated client

`OwnerVault` has no tests yet.

## Deployment

```shell
npx hardhat ignition deploy ignition/modules/Counter.ts
npx hardhat ignition deploy --network sepolia ignition/modules/Counter.ts
```

Sepolia needs the `SEPOLIA_RPC_URL` and `SEPOLIA_PRIVATE_KEY` configuration variables
(`npx hardhat keystore set <NAME>`).

Before deploying `OwnerVault`, replace the `OWNER` address in
`ignition/modules/OwnerVault.ts` with your own.
