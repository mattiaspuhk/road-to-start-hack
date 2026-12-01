# EdgeAngels

A hackathon prototype of an angel investing platform for European startups. You can browse startups, look at a sample portfolio and see how shareholder voting could work. You can also register a startup on Ethereum's Sepolia testnet.

This is a demo, not a real investment service. The sample companies, portfolio and votes use mock data. The interface's claims about regulation and audits are placeholder copy too.

## What's on-chain

[`StartupRegistry.sol`](contracts/StartupRegistry.sol) stores each startup's name, founder address, creation time and hash, plus its cap table. The app uses ethers and MetaMask to register startups and read their records.

`setCapTable` doesn't check who is calling it, so anyone can overwrite a startup's cap table. It would need access control before any real use.

## Stack

- Next.js, React, TypeScript and Tailwind CSS
- Solidity, Hardhat and ethers
- Clerk for authentication
- Recharts for charts

## Run it locally

You need [pnpm](https://pnpm.io) and a Clerk app. To use the on-chain features, you also need MetaMask and a copy of the contract deployed to Sepolia.

Run `pnpm install`, then create `.env.local`:

| Variable | Used for |
|---|---|
| `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` | Clerk |
| `NEXT_PUBLIC_CONTRACT_ADDRESS` | Your deployed `StartupRegistry` contract |
| `NEXT_PUBLIC_CHAIN_ID` | Optional, defaults to Sepolia (`11155111`) |

```bash
pnpm dev
```

The contract's deploy script is [`scripts/deploy.js`](scripts/deploy.js), and the network settings are in [`hardhat.config.js`](hardhat.config.js).
