# ToonBid

A decentralized auction platform for original cartoon-character NFTs, built for the Blockchain & Decentralized Applications course at PSUT.

**Team:** Bahauldeen Qabani, Yara Al-Mhameed

- **Live website:** https://toonbid-psut.netlify.app/
- **Network:** Ethereum Sepolia testnet (chain ID 11155111)

## Deployed contracts (verified on Etherscan)

| Contract | Standard | Address |
|---|---|---|
| ToonToken | ERC-20 | [0xbE9C3A68997E8253558E88E94b072B231EF8DCEA](https://sepolia.etherscan.io/address/0xbE9C3A68997E8253558E88E94b072B231EF8DCEA#code) |
| ToonCharacters | ERC-721 + ERC-2981 | [0x2215238e94fD8EDBf48C7F0A05EA472cD9e16f08](https://sepolia.etherscan.io/address/0x2215238e94fD8EDBf48C7F0A05EA472cD9e16f08#code) |
| ToonAuctionHouse | Auctions | [0x000BCf05F9404B2e8e33E1a494CD6229a1F381dd](https://sepolia.etherscan.io/address/0x000BCf05F9404B2e8e33E1a494CD6229a1F381dd#code) |

Each link opens the contract's Contract tab, which shows "Contract Source Code Verified (Exact Match)". The same links are in `Contract verification links.txt`.

## What's in this repository

| Path | Contents |
|---|---|
| `Smart contracts/` | Hardhat project: Solidity contracts (`contracts/`), 42 tests (`test/`), Ignition deployment module and Sepolia deployment record (`ignition/`), config, gas report |
| `Front end/` | React + Vite + ethers.js website source |
| `ToonBid_IEEE_Paper.pdf` | Research paper (IEEE format, 6 pages) |
| `ToonBid_IEEE_Paper_edited.docx` | Paper source (Word) |
| `ToonBid_Presentation_detailed.pptx` | Presentation slides |
| `ToonBid_Video.mp4` | Technical defense video (18:55) |
| `Contract verification links.txt` | Etherscan verification links |

## Requirements

- [Node.js](https://nodejs.org/) 22 or newer (includes npm)
- [MetaMask](https://metamask.io/) browser extension, set to the Sepolia test network, to use the website

## Run the smart-contract tests

```bash
cd "Smart contracts"
npm install
npx hardhat test
```

Expected result: **42 passing**. The tests run on a local Hardhat chain, so no wallet or test ETH is needed.

## Run the website locally

```bash
cd "Front end"
npm install
npm run dev
```

Then open the address Vite prints (usually http://localhost:5173). The site connects to the contracts already deployed on Sepolia, so no deployment is needed. You can also use the live site instead.

## Demonstrate the project

1. Install MetaMask and switch it to the **Sepolia** network.
2. Get some free Sepolia test ETH from a Sepolia faucet (for gas fees).
3. Open the website and click **Connect wallet**.
4. Go to **My Toons** and click **Claim 1,000 TOON** to get bidding tokens from the faucet.
5. Open **Auctions**, choose a live auction and place a bid. MetaMask asks you to approve TOON first, then to confirm the bid.
6. After an auction ends, anyone can click **Settle auction**. Outbid bidders, the seller and the artist collect their TOON from **My Toons → Withdraw**.

Creating auctions requires owning a character NFT. All 12 characters were minted to the deployer account.

## Deploying again (optional)

The contracts are already deployed. To deploy a fresh copy, store your own Sepolia RPC URL, deployer private key and Etherscan API key in the Hardhat encrypted keystore (never in a file), then run:

```bash
cd "Smart contracts"
npx hardhat keystore set SEPOLIA_RPC_URL
npx hardhat keystore set SEPOLIA_PRIVATE_KEY
npx hardhat keystore set ETHERSCAN_API_KEY
npx hardhat ignition deploy ignition/modules/ToonBid.ts --network sepolia --verify
```

No private keys or API keys are included in this repository.

