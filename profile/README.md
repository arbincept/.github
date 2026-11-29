<div align="center">

![Arbitrage Inception — On-chain tools. Built in the open. By Luca Celebrano / @Lukecele.](./assets/banner.svg)

# Arbitrage Inception

**Open-source tools for swaps, on-chain data & DeFi research.**

Founded and built by **[Luca Celebrano · @Lukecele](https://github.com/Lukecele)** — the organization's sole member and maintainer.

**[Follow Lukecele](https://github.com/Lukecele)** &nbsp; · &nbsp; **[Explore the flagship](https://github.com/arbincept/Arb-Inc-All-in-Dex)** &nbsp; · &nbsp; **[Try the app](https://arbitrage-inc.exchange)**

[Projects](#find-your-starting-point) · [Meet the builder](#meet-the-builder) · [Contributions](#contributing-beyond-this-organization) · [Get involved](#help-shape-the-next-build)

</div>

---

## Find your starting point

Explore working interfaces, read the source, or build on the parts you need. The projects below cover **BNB Smart Chain**, **EVM networks**, and **Solana** integrations.

### [Arb-Inc All-in-Dex](https://github.com/arbincept/Arb-Inc-All-in-Dex)

**Start here for the main application.** A DEX aggregator with cross-chain bridging and limit orders. Explore wallet-based swap routing through KyberSwap and bridging through Mayan Finance in a mobile-ready interface.

`Next.js` `TypeScript` `EVM / Solana`

[Open app](https://arbitrage-inc.exchange) · [Source & ⭐ star](https://github.com/arbincept/Arb-Inc-All-in-Dex) · [DefiLlama metrics](https://defillama.com/protocol/arbitrage-inc)

### [Inception Flap Scanner](https://github.com/arbincept/inception-flap-scanner)

**Explore token launches on BNB Chain.** Follow bonding curves, holder concentration, and automated contract screening in a live dashboard.

`React` `Node.js` `Docker`

[Open scanner](https://inception-flap-scanner.onrender.com) · [Source & ⭐ star](https://github.com/arbincept/inception-flap-scanner)

### [BSC Arbitrage Scanner](https://github.com/arbincept/bsc-arbitrage-scanner)

**Study how trading costs affect a route.** A read-only Python scanner that models gas, slippage, and token taxes before reporting theoretical opportunities. No wallet or private key required.

`Python` `KyberSwap` `GoPlus`

[Source, setup & ⭐ star](https://github.com/arbincept/bsc-arbitrage-scanner)

### [Arbitrage Inc Earn](https://github.com/arbincept/arbitrage-inc-earn)

**Explore lending and liquid staking interfaces.** A BNB Chain vault explorer connecting Venus, Lista DAO, Stader, and pSTAKE, with token routing through KyberSwap.

`Next.js` `viem` `wagmi`

[Open app](https://arbitrage-inc-earn.vercel.app) · [Source & ⭐ star](https://github.com/arbincept/arbitrage-inc-earn)

### [RWA Stock Arbitrage Suite](https://github.com/arbincept/rwa-stock-arbitrage)

**Research tokenized stock pricing.** Explore market-hours price divergence and spreads between tokenized equity wrappers on BNB Chain. Includes an experimental stdio adapter; the MCP initialization handshake is not yet implemented, and full client compatibility remains unverified.

`React` `TypeScript` `MCP`

[Open dashboard](https://rwa-stock-arbitrage.vercel.app) · [Source & ⭐ star](https://github.com/arbincept/rwa-stock-arbitrage)

### [Telegram Buy & Sell Tracker](https://github.com/arbincept/Telegram-bsc-buy-sell-bot)

**Monitor on-chain DEX swaps and liquidity.** Real-time liquidity pool monitoring and automated Telegram alert bot with a responsive React control dashboard.

`TypeScript` `React` `Telegram API` `BSC`

[Telegram bot](https://t.me/ArbincMoon_bot) · [Source & ⭐ star](https://github.com/arbincept/Telegram-bsc-buy-sell-bot)

### [Meme Intelligence On-Chain](https://github.com/arbincept/meme-intelligence-onchain)

**Quantitative tokenomics and DEX liquidity research.** An experimental research baseline for Solana DEX liquidity modeling, holder distribution heuristics, Python backtesting, and real-time risk scoring.

`Python` `Solana DEX` `Tokenomics` `Quantitative Modeling`

[Source, backtesting & ⭐ star](https://github.com/arbincept/meme-intelligence-onchain)

## Meet the builder

**[Luca Celebrano (@Lukecele)](https://github.com/Lukecele)** is a Web3 & DeFi protocol developer (active in DeFi since 2021; shipping open-source code on GitHub in 2026), independent computational researcher, and MD candidate based in Naples, Italy.

Arbitrage Inception is his independent open-source organization. His work connects bioinformatics, clinical technology, and developer tools — with more experiments on his personal GitHub:

| Project | What you can explore |
| :--- | :--- |
| **[MedTerminal Cardio-Toracico](https://github.com/Lukecele/cardio-thoracic-medterminal)** | Multimodal medical workstation with 3D WebGL anatomy (Three.js), ECG telemetry, and auscultation sound libraries. |
| **[ARBVPN](https://github.com/Lukecele/ARBVPN)** | A React Native WireGuard client for Android; bring your own server and keys. |
| **[Virtue](https://github.com/Lukecele/virtue)** | A rule-based conversational NLP engine and calculation framework in React 19. |
| **[Vegeta & Motivational PWAs](https://github.com/Lukecele/vegeta-site)** | Progressive Web Applications with interactive Web Audio synthesis and responsive layouts. |

**[Follow Lukecele for future builds](https://github.com/Lukecele)** · [Browse his repositories](https://github.com/Lukecele?tab=repositories)

## Contributing beyond this organization

Luca also contributes upstream. Selected **merged pull requests authored by @Lukecele**:

- **nf-core/modules** — GATK4 PostprocessGermlineCNVCalls output extension fix ([#13080](https://github.com/nf-core/modules/pull/13080)) and ABRA2 BAI snapshot fix ([#13039](https://github.com/nf-core/modules/pull/13039)).
- **Angular** — DevTools signal watch controls gated on host support: [#70986](https://github.com/angular/angular/pull/70986).
- **viem** — Plasma token addresses and Kortana chain support: [#5108](https://github.com/wevm/viem/pull/5108), [#5136](https://github.com/wevm/viem/pull/5136).
- **DefiLlama** (15 merged PRs across 4 core repos) — Magpie/Fly on-chain Swap volume, UniV2 voter gauge fee fix, Raydium AMM unpriced TVL, DOLA FiRM unreleased stablecoin supply, Morpho V1/V2 curators, Arbitrage Inc fee/volume/RevShare adapters & Chainlist RPC guards: [#11406](https://github.com/DefiLlama/dimension-adapters/pull/11406), [#11400](https://github.com/DefiLlama/dimension-adapters/pull/11400), [yield-server#3276](https://github.com/DefiLlama/yield-server/pull/3276), [peggedassets-server#1034](https://github.com/DefiLlama/peggedassets-server/pull/1034), [#11038](https://github.com/DefiLlama/dimension-adapters/pull/11038), [#10834](https://github.com/DefiLlama/dimension-adapters/pull/10834), [#10332](https://github.com/DefiLlama/dimension-adapters/pull/10332), [#10305](https://github.com/DefiLlama/dimension-adapters/pull/10305), [#9838](https://github.com/DefiLlama/dimension-adapters/pull/9838), [#9453](https://github.com/DefiLlama/dimension-adapters/pull/9453), [#6279](https://github.com/DefiLlama/dimension-adapters/pull/6279), [#6275](https://github.com/DefiLlama/dimension-adapters/pull/6275), [chainlist#3375](https://github.com/DefiLlama/chainlist/pull/3375), [chainlist#3182](https://github.com/DefiLlama/chainlist/pull/3182), [chainlist#3159](https://github.com/DefiLlama/chainlist/pull/3159).
- **Ethereum Lists** — Sonic RPC endpoint additions: [#8730](https://github.com/ethereum-lists/chains/pull/8730).

**Discoverability:** All-in-Dex and Inception Flap Scanner are included in Awesome-Web3 through merged submissions [#796](https://github.com/ahmet/awesome-web3/pull/796) and [#795](https://github.com/ahmet/awesome-web3/pull/795).

## Help shape the next build

If something here is useful to you:

- **Follow [@Lukecele](https://github.com/Lukecele)** to stay connected with the builder across projects.
- **Star the repository you find useful** to bookmark it and show which tools you value.
- **Share what you built**, report a reproducible issue, or contribute an improvement. Start with the project's README and the [contribution guide](https://github.com/arbincept/.github/blob/main/CONTRIBUTING.md).
- **Support ongoing work** through [GitHub Sponsors](https://github.com/sponsors/Lukecele).

For collaboration: **[luca.celebrano1@gmail.com](mailto:luca.celebrano1@gmail.com)** · **[LinkedIn](https://www.linkedin.com/in/luca-celebrano/)** · **[Telegram (@lukeceleb)](https://t.me/lukeceleb)** · **Discord: `@albus2143`** · [Telegram community](https://t.me/ArbitrageInception) · [Updates on X](https://x.com/Arbitrageincept)

---

<sub>Each project has its own license, setup requirements, and deployment notes. Automated screening and research outputs are informational; check each repository for limitations and security details. Report vulnerabilities through the <a href="https://github.com/arbincept/.github/blob/main/SECURITY.md">security policy</a>.</sub>