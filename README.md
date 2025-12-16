# Cairo Vault Contract

A simple vault smart contract in Cairo for Starknet.

## Deployed Contract (Sepolia Testnet)

| Item | Value |
|------|-------|
| **Contract Address** | `0x0464d90d604bdfc57e6ae0c5a38cc53026f81880b38f93eed879654be2bbad67` |
| **Class Hash** | `0x000b22dabd10e1e5918e99d1dc8ec415c25f8372dd55adb255a1a4657f174a1c` |
| **Owner** | `0x05a3423e0ceefc653548d838ce4e3f0b07315ae756eba3175d0769e6588bd581` |
| **Explorer** | [View on Starkscan](https://sepolia.starkscan.co/contract/0x0464d90d604bdfc57e6ae0c5a38cc53026f81880b38f93eed879654be2bbad67) |

## Architecture

```mermaid
graph TB
    subgraph Users
        U1[User 1]
        U2[User 2]
        U3[User N]
    end

    subgraph Vault Contract
        D[deposit]
        W[withdraw]
        GB[get_balance]
        GT[get_total_deposits]

        subgraph Storage
            B[balances<br/>Map&lt;Address, u256&gt;]
            T[total_deposits<br/>u256]
            O[owner<br/>Address]
        end
    end

    subgraph Events
        DE[Deposit Event]
        WE[Withdrawal Event]
    end

    U1 & U2 & U3 --> D
    U1 & U2 & U3 --> W
    U1 & U2 & U3 --> GB

    D --> B
    D --> T
    D --> DE

    W --> B
    W --> T
    W --> WE

    GB --> B
    GT --> T
```

## Features

- **Deposit**: Users can deposit funds into the vault
- **Withdraw**: Users can withdraw their funds
- **Balance tracking**: Per-user balance tracking
- **Events**: Emits Deposit and Withdrawal events

## Prerequisites

### Install Scarb (Cairo's package manager)
```bash
curl --proto '=https' --tlsv1.2 -sSf https://docs.swmansion.com/scarb/install.sh | sh
```

### Install Starknet Foundry (sncast)
```bash
curl -L https://raw.githubusercontent.com/foundry-rs/starknet-foundry/master/scripts/install.sh | sh
snfoundryup
```

### Install starkli (optional, for account management)
```bash
curl https://get.starkli.sh | sh
starkliup
```

> **Note:** As of Starknet v0.14.1, the network uses Blake hash for CASM class hashes. Use `sncast` (Starknet Foundry) for declaring contracts as it supports the new hash algorithm.

## Project Structure

```
cairo_hello_world/
├── Scarb.toml
└── src/
    ├── lib.cairo
    └── vault.cairo
```

## Build

```bash
scarb build
```

The compiled contract will be in `target/dev/`.

## Contract Interface

```cairo
trait IVault {
    fn deposit(amount: u256);
    fn withdraw(amount: u256);
    fn get_balance(account: ContractAddress) -> u256;
    fn get_total_deposits() -> u256;
    fn get_owner() -> ContractAddress;
}
```

## Deployment Guide

### 1. Build the contract

```bash
scarb build
```

### 2. Create and fund an account

Using sncast:
```bash
# Create account
sncast account create --name myaccount --type oz --network sepolia

# Fund the account address shown with STRK from a faucet:
# - https://starknet-faucet.vercel.app/
# - https://blastapi.io/faucets/starknet-sepolia-eth

# Deploy account (after funding)
sncast account deploy --name myaccount --network sepolia
```

### 3. Declare the contract

```bash
sncast --account myaccount declare --contract-name Vault --network sepolia
```

This returns a **class hash**.

### 4. Deploy the contract

```bash
sncast --account myaccount deploy \
  --class-hash <CLASS_HASH> \
  --arguments '<OWNER_ADDRESS>' \
  --network sepolia
```

Replace:
- `<CLASS_HASH>` with the hash from step 3
- `<OWNER_ADDRESS>` with the owner's address (usually your account address)

### 5. Interact with the contract

```bash
# Deposit 100 units
sncast --account myaccount invoke \
  --contract-address <CONTRACT_ADDRESS> \
  --function deposit \
  --arguments '100, 0' \
  --network sepolia

# Check balance
sncast call \
  --contract-address <CONTRACT_ADDRESS> \
  --function get_balance \
  --arguments '<YOUR_ADDRESS>' \
  --network sepolia

# Withdraw 50 units
sncast --account myaccount invoke \
  --contract-address <CONTRACT_ADDRESS> \
  --function withdraw \
  --arguments '50, 0' \
  --network sepolia
```

## Full Deployment Commands Reference

Below are the exact commands used to deploy this contract:

```bash
# 1. Build the contract with CASM generation
scarb build

# 2. Install Starknet Foundry
curl -L https://raw.githubusercontent.com/foundry-rs/starknet-foundry/master/scripts/install.sh | sh
snfoundryup

# 3. Create a new account
sncast account create --name deployer2 --type oz --network sepolia

# 4. Fund the account (use faucet or transfer STRK)
# Example transfer using starkli:
starkli invoke 0x04718f5a0fc34cc1af16a1cdee98ffb20c31f5cd61d6ab07201858f4287c938d \
  transfer <NEW_ACCOUNT_ADDRESS> u256:100000000000000000000 \
  --private-key <PRIVATE_KEY> \
  --account <EXISTING_ACCOUNT_FILE> \
  --rpc https://starknet-sepolia.g.alchemy.com/starknet/version/rpc/v0_8/demo

# 5. Deploy the account
sncast account deploy --name deployer2 --network sepolia

# 6. Declare the contract
sncast --account deployer2 declare --contract-name Vault --network sepolia

# 7. Deploy the contract instance
sncast --account deployer2 deploy \
  --class-hash 0xb22dabd10e1e5918e99d1dc8ec415c25f8372dd55adb255a1a4657f174a1c \
  --arguments '0x05a3423e0ceefc653548d838ce4e3f0b07315ae756eba3175d0769e6588bd581' \
  --network sepolia
```

## Networks & RPC Endpoints

| Network | RPC URL | Spec Version |
|---------|---------|--------------|
| Sepolia Testnet | `https://starknet-sepolia.g.alchemy.com/starknet/version/rpc/v0_10/demo` | v0.10.0 |
| Sepolia Testnet | `https://starknet-sepolia.g.alchemy.com/starknet/version/rpc/v0_8/demo` | v0.8.1 |

> **Note:** BlastAPI endpoints are no longer available. Use Alchemy or other providers.

## Troubleshooting

### "Mismatch compiled class hash" error
This occurs when using `starkli` to declare contracts on Starknet v0.14.1+. The network now uses Blake hash instead of Poseidon for CASM class hashes. Use `sncast` from Starknet Foundry instead.

### Private key "representative out of range" error
Starknet field elements must be less than the prime (~2^251). If your private key is a full 256-bit number, generate a smaller one:
```python
import secrets
key = secrets.randbits(250)
print(f'0x{key:064x}')
```

### RPC version mismatch
- `starkli 0.4.2` requires RPC v0.8.1
- `sncast 0.54.0` requires RPC v0.10.0

Use the appropriate RPC endpoint for your tool.

## Resources

- [The Cairo Book](https://book.cairo-lang.org/)
- [Starknet Documentation](https://docs.starknet.io/)
- [Starknet Foundry](https://foundry-rs.github.io/starknet-foundry/)
- [Starkli Documentation](https://book.starkli.rs/)
- [Starkscan Explorer](https://sepolia.starkscan.co/)
