# 🚀 Crypto Liquidity Marketplace With ICO

> A Full Stack Decentralized Finance (DeFi) Liquidity Marketplace built using **Next.js**, **Hardhat**, **Solidity**, **Uniswap V3**, **Ethers.js**, and **OpenZeppelin**.

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Solidity](https://img.shields.io/badge/Solidity-0.8.x-black)
![NextJS](https://img.shields.io/badge/Next.js-React-black)
![Hardhat](https://img.shields.io/badge/Hardhat-Ethereum-yellow)
![Uniswap](https://img.shields.io/badge/Uniswap-V3-pink)
![DeFi](https://img.shields.io/badge/DeFi-Liquidity-success)

---

# 📚 Table of Contents

- Overview
- Features
- Architecture
- Tech Stack
- Project Structure
- Smart Contracts
- Frontend
- Backend
- Installation
- Environment Variables
- Running the Project
- Compile Smart Contracts
- Deploy Contracts
- Run Local Blockchain
- Testing
- Build Production
- Deployment
- API Overview
- ICO Workflow
- Liquidity Workflow
- Uniswap Integration
- Tokenomics
- Security
- Screenshots
- Roadmap
- Future Improvements
- Contributing
- License
- Author

---

# 🌍 Overview

Crypto Liquidity Marketplace is a complete decentralized finance application that enables anyone to:

- Launch ERC20 Tokens
- Sell Tokens through ICO
- Create Liquidity Pools
- Add Liquidity
- Remove Liquidity
- Swap Tokens
- Discover Existing Pools
- View Pool Information
- Manage Token Balances
- Stake Liquidity
- Earn Rewards
- Connect Wallet
- Interact with Uniswap V3

The application is completely decentralized and runs on Ethereum-compatible blockchains.

---

# ✨ Features

## ICO Module

- ERC20 Token Sale
- Public ICO
- Private ICO
- Buy Tokens
- Claim Tokens
- ICO Dashboard
- Soft Cap
- Hard Cap
- Sale Progress
- Whitelist Support
- Token Vesting
- Investor Dashboard

---

## Liquidity Marketplace

- Create Liquidity Pool
- Add Liquidity
- Remove Liquidity
- View Liquidity
- Pool Finder
- Pool Analytics
- Liquidity History
- LP Token Generation

---

## Swap Module

- Token Swap
- Price Impact
- Slippage Control
- Route Calculation
- Multi-hop Swap
- Token Approval

---

## Wallet Integration

- MetaMask
- WalletConnect
- Coinbase Wallet
- Trust Wallet

---

## Dashboard

- Total Liquidity
- TVL
- User Assets
- Token Portfolio
- Transaction History
- Pool Statistics
- ICO Statistics

---

## Admin Panel

- Launch ICO
- Pause ICO
- Resume ICO
- Withdraw Funds
- Update Price
- Emergency Withdraw
- Manage Pools

---

# 🏗 System Architecture

```
                    +--------------------+
                    |    Next.js UI      |
                    +---------+----------+
                              |
                              |
                    Ethers.js / Wagmi
                              |
          ---------------------------------------
          |                 |                  |
          |                 |                  |
    ICO Contract     ERC20 Contract     Factory Contract
          |                 |                  |
          ---------------------------------------
                          |
                    Uniswap V3 Router
                          |
                  Liquidity Pools
                          |
                     Ethereum Network
```

---

# 🛠 Tech Stack

## Frontend

- Next.js
- React
- TypeScript
- Tailwind CSS
- Ethers.js
- Wagmi
- RainbowKit

---

## Backend

- Node.js
- Hardhat
- Solidity

---

## Blockchain

- Ethereum
- Polygon
- Arbitrum
- Optimism
- Base
- Binance Smart Chain

---

## Smart Contract Libraries

- OpenZeppelin
- Uniswap V3
- Chainlink

---

# 📂 Project Structure

```
Crypto-Liquidity-Marketplace-With-ICO/

│
├── contracts/
│   ├── ICO.sol
│   ├── ERC20Token.sol
│   ├── LiquidityFactory.sol
│   ├── LiquidityManager.sol
│   ├── PoolFinder.sol
│   └── libraries/
│
├── scripts/
│   ├── deploy.js
│   ├── verify.js
│   └── seed.js
│
├── test/
│
├── frontend/
│   ├── app/
│   ├── components/
│   ├── pages/
│   ├── hooks/
│   ├── services/
│   ├── context/
│   ├── utils/
│   └── styles/
│
├── public/
│
├── artifacts/
│
├── cache/
│
├── ignition/
│
├── hardhat.config.js
│
├── package.json
│
├── next.config.js
│
└── README.md
```

---

# 📜 Smart Contracts

## ERC20 Token

- Mint
- Burn
- Transfer
- Approve
- Allowance
- Ownership

---

## ICO Contract

- Start Sale
- Stop Sale
- Buy Tokens
- Claim Tokens
- Withdraw ETH
- Refund Investors

---

## Liquidity Factory

Responsible for

- Creating Pools
- Tracking Pools
- Returning Pool Addresses

---

## Liquidity Manager

Handles

- Add Liquidity
- Remove Liquidity
- Collect Fees

---

## Pool Finder

Returns

- Pool Address
- Liquidity
- Token0
- Token1
- Fee Tier

---

# 💻 Frontend Features

- Responsive Design
- Dark Mode
- Wallet Connection
- Token Dashboard
- Charts
- Animations
- Notifications
- Toast Messages

---

# ⚙ Installation

## Clone Repository

```bash
git clone https://github.com/Ashfaque965/Crypto-Liquidity-Marketplace-With-ICO.git
```

```
cd Crypto-Liquidity-Marketplace-With-ICO
```

---

## Install Dependencies

```
npm install
```

---

# 🖥 Requirements

## VS Code

https://code.visualstudio.com/download

---

## Node.js

Version

```
18.12.1
```

---

## npm

```
8.19.2
```

---

# 🔐 Environment Variables

Create

```
.env.local
```

```
NEXT_PUBLIC_RPC_URL=

NEXT_PUBLIC_CHAIN_ID=

NEXT_PUBLIC_FACTORY=

NEXT_PUBLIC_ROUTER=

PRIVATE_KEY=

ETHERSCAN_API_KEY=

ALCHEMY_API_KEY=

INFURA_API_KEY=
```

---

# ▶ Run Local Blockchain

```
npx hardhat node
```

---

# 🔨 Compile Contracts

```
npx hardhat compile
```

---

# 🚀 Deploy Contracts

```
npx hardhat run scripts/deploy.js --network localhost
```

---

# 🧪 Run Tests

```
npx hardhat test
```

---

# 🌐 Start Frontend

```
npm run dev
```

Visit

```
http://localhost:3000
```

---

# 📦 Build Production

```
npm run build
```

```
npm start
```

---

# 🔄 ICO Workflow

```
Create Token
        ↓
Deploy ICO
        ↓
Set Price
        ↓
Start ICO
        ↓
Investors Buy Token
        ↓
ICO Ends
        ↓
Claim Tokens
```

---

# 💧 Liquidity Workflow

```
Select Token A

↓

Select Token B

↓

Approve Tokens

↓

Create Pool

↓

Deposit Liquidity

↓

Receive LP Tokens
```

---

# 🔄 Swap Workflow

```
Select Input Token

↓

Select Output Token

↓

Approve

↓

Swap

↓

Receive Tokens
```

---

# 💰 Tokenomics

Example

```
Total Supply

1,000,000 Tokens

Public Sale

40%

Liquidity

25%

Team

15%

Treasury

10%

Marketing

5%

Airdrop

5%
```

---

# 🔒 Security Features

- ReentrancyGuard
- Ownable
- Pausable
- SafeERC20
- Access Control
- Input Validation
- Overflow Protection
- Emergency Withdrawal

---

# 📊 Supported Networks

- Ethereum
- Sepolia
- Polygon
- Mumbai
- BNB Chain
- Arbitrum
- Base
- Optimism

---

# 🛣 Roadmap

## Phase 1

- ERC20
- ICO
- Wallet

---

## Phase 2

- Liquidity Marketplace
- Swap
- Analytics

---

## Phase 3

- Yield Farming
- Governance
- DAO
- NFT Integration

---

## Phase 4

- Cross Chain
- Layer 2
- AI Analytics
- Mobile App

---

# 🤝 Contributing

1. Fork Repository

2. Create Branch

```
git checkout -b feature-name
```

3. Commit

```
git commit -m "Added Feature"
```

4. Push

```
git push origin feature-name
```

5. Open Pull Request

---

# 📜 License

MIT License

---

# 👨‍💻 Author

**Ashfaque Ahmed**

GitHub

https://github.com/Ashfaque965

---

# ⭐ Support

If you like this project, don't forget to

⭐ Star the repository

🍴 Fork the project

🛠 Contribute

📢 Share with others

---

# ❤️ Built With

- Solidity
- Hardhat
- Next.js
- React
- TypeScript
- Uniswap V3
- OpenZeppelin
- Ethers.js
- Wagmi
- RainbowKit
- Tailwind CSS

---

## Happy Building 🚀
