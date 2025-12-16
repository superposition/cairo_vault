# Cairo Vault Contract

A simple vault smart contract in Cairo for Starknet.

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

## Deployment Flow

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant Scarb as Scarb CLI
    participant Starkli as Starkli CLI
    participant SN as Starknet

    Dev->>Scarb: scarb build
    Scarb-->>Dev: contract_class.json

    Dev->>Starkli: starkli declare
    Starkli->>SN: Upload contract class
    SN-->>Starkli: Class Hash
    Starkli-->>Dev: Class Hash

    Dev->>Starkli: starkli deploy <class_hash> <owner>
    Starkli->>SN: Deploy instance
    SN-->>Starkli: Contract Address
    Starkli-->>Dev: Contract Address

    Dev->>Starkli: starkli invoke deposit
    Starkli->>SN: Execute transaction
    SN-->>Dev: Transaction confirmed
```

## Features

- **Deposit**: Users can deposit funds into the vault
- **Withdraw**: Users can withdraw their funds
- **Balance tracking**: Per-user balance tracking
- **Events**: Emits Deposit and Withdrawal events

## Prerequisites

Install Scarb (Cairo's package manager):
```bash
curl --proto '=https' --tlsv1.2 -sSf https://docs.swmansion.com/scarb/install.sh | sh
```

Install starkli (for deployment):
```bash
curl https://get.starkli.sh | sh
starkliup
```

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

## Deployment Steps

### 1. Set up a Starknet account

First, create a wallet account if you don't have one:

```bash
# Create account
starkli account oz init my_account.json

# Deploy account (needs funds - use faucet for testnet)
starkli account deploy my_account.json
```

### 2. Get testnet ETH

For Sepolia testnet, use the faucet:
- https://starknet-faucet.vercel.app/

### 3. Declare the contract

Declare uploads the contract class to Starknet:

```bash
starkli declare target/dev/hello_world_Vault.contract_class.json \
  --account my_account.json \
  --rpc https://starknet-sepolia.public.blastapi.io
```

This returns a **class hash**.

### 4. Deploy the contract

Deploy creates an instance of the contract:

```bash
starkli deploy <CLASS_HASH> <OWNER_ADDRESS> \
  --account my_account.json \
  --rpc https://starknet-sepolia.public.blastapi.io
```

Replace:
- `<CLASS_HASH>` with the hash from step 3
- `<OWNER_ADDRESS>` with the owner's address (usually your account address)

### 5. Interact with the contract

```bash
# Deposit 100 units
starkli invoke <CONTRACT_ADDRESS> deposit u256:100 \
  --account my_account.json \
  --rpc https://starknet-sepolia.public.blastapi.io

# Check balance
starkli call <CONTRACT_ADDRESS> get_balance <YOUR_ADDRESS> \
  --rpc https://starknet-sepolia.public.blastapi.io

# Withdraw 50 units
starkli invoke <CONTRACT_ADDRESS> withdraw u256:50 \
  --account my_account.json \
  --rpc https://starknet-sepolia.public.blastapi.io
```

## Networks

| Network | RPC URL |
|---------|---------|
| Sepolia Testnet | https://starknet-sepolia.public.blastapi.io |
| Mainnet | https://starknet-mainnet.public.blastapi.io |

## Resources

- [The Cairo Book](https://book.cairo-lang.org/)
- [Starknet Documentation](https://docs.starknet.io/)
- [Starknet Foundry](https://foundry-rs.github.io/starknet-foundry/)
- [Starkli Documentation](https://book.starkli.rs/)
