# CopperMoon DEX Aggregator

**CopperMoon** is a non-custodial, multi-chain decentralized exchange (DEX) aggregator and Solana rent-reclaim utility supporting **Solana** and **21+ EVM networks**.

- **Live Platform:** [https://coppermoon.site](https://coppermoon.site)
- **Official X (Twitter):** [@COPPER_CTO](https://x.com/COPPER_CTO)
- **Official Telegram:** [t.me/copper_info](https://t.me/copper_info)
- **Contact:** business@coppermoon.site

---

## Core Architecture & Security

1. **100% Non-Custodial Execution:**
   - CopperMoon never requests private keys, seed phrases, or custody of user assets.
   - All transactions are constructed client-side and signed directly inside the user's connected wallet (`Phantom`, `Solflare`, `Backpack`, `Trust Wallet`, `MetaMask`, `OKX`, `Bitget`, `Coinbase Wallet`).

2. **Verified Aggregator Routing:**
   - **Solana Network:** Routes swaps directly through official **Jupiter V1 API** and **Raydium** liquidity pools using standard unsigned transactions (`provider.signAndSendTransaction`) compatible with Blowfish Lighthouse guard instructions.
   - **EVM Networks (21+ Chains):** Routes swaps across Ethereum, BNB Chain, Polygon, Arbitrum, Base, Optimism, and Avalanche via official **KyberSwap Aggregator API** with transparent on-chain fee routing (`0.20%`).

3. **Solana SPL Rent Reclaim (`Claim SOL`):**
   - Scans connected Solana wallets for zero-balance SPL token accounts and constructs standard `CloseAccount` instructions so users can safely reclaim locked SOL rent deposits.

---

## Supported Networks
- **Layer-1:** Solana, Ethereum, BNB Smart Chain, Avalanche, Fantom, Cronos, Ronin
- **Layer-2:** Base, Arbitrum One, Optimism, Polygon, Linea, zkSync Era, Scroll, Blast, Mantle

## Legal & Disclaimers
- [Terms of Use](https://coppermoon.site/terms)
- [Privacy Policy](https://coppermoon.site/privacy)
- [About CopperMoon](https://coppermoon.site/about)
