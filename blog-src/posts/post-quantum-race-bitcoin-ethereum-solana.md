---
title: 'Post-Quantum Race: Bitcoin vs Ethereum vs Solana Timelines'
seo_title: 'Post-Quantum Race: Bitcoin, Ethereum, Solana'
slug: post-quantum-race-bitcoin-ethereum-solana
date: '2026-12-10'
excerpt: The post-quantum race after December 2026. Bitcoin drafts by January, Ethereum's Q1 2027 target, Solana's March 2027 deadline, and what each plan covers.
cover: /blog/img/post-quantum-race-bitcoin-ethereum-solana-cover.webp
cover_alt: A glossy 3D teal coin with a versus glyph floating over a soft gradient beside the headline Post-quantum race.
tags:
- News
- Security
- Solana
---

After the December 2026 cryptography warnings, the three biggest chains set post-quantum dates. Bitcoin developers plan draft proposals by end of January 2027. Ethereum targets Q1 2027 for protection on its execution layer. Solana aims to secure user assets by end of March 2027 and its full cryptography by end of 2027. All three say no attack is known today.

:::note Key facts
- **Bitcoin:** drafts by **end of January 2027**; activation needs consensus (Decrypt).
- **Ethereum:** **Hegotá** upgrade targeted for **Q1 2027** on the execution layer; "war mode" declared December 8 (Blockchain.News).
- **Solana:** user assets by **end of March 2027**, network cryptography by **end of 2027** (The Block).
- **Industry:** Tempo's Post-Quantum Readiness Group launched December 8 with Coinbase, Stripe, Uniswap and others.
:::

## How do the three plans compare?

| | Bitcoin | Ethereum | Solana |
|---|---|---|---|
| Current signatures | ECDSA / Schnorr | ECDSA, BLS (validators) | Ed25519 |
| First target | Drafts, Jan 2027 | Hegotá, Q1 2027 | User assets, Mar 2027 |
| Full target | After consensus | Consensus layer date not set | End of 2027 |
| Users can act now | Avoid address reuse | "Bunker mode" in wallets | Winternitz vaults |
| Upgrade pace | Slow, by design | Planned hard forks | About monthly releases |

![Post-quantum race: Bitcoin drafts by January 2027, Ethereum Hegotá in Q1 2027, Solana user assets by March 2027 and full cryptography by end of 2027.](/blog/img/post-quantum-race-bitcoin-ethereum-solana-1.webp "Three chains, three clocks.")

## What is Ethereum doing?

The Ethereum Foundation said on December 8 it is in "war mode" on post-quantum and AI security. Its plan, per Blockchain.News:

- **Hegotá** mainnet upgrade targeted for **Q1 2027** for execution-layer protection.
- **Parameter freeze** for the hash-based leanSPHINCS and leanXMSS schemes, so wallets can start adding support.
- **Post-quantum smart accounts** through ERC-4337.
- **pq-devnet-1** testing hash-based XMSS signatures for validators instead of BLS.

## What is Solana doing?

The Solana Foundation set two deadlines on December 3: secure user assets by end of March 2027 and upgrade the network's cryptography by end of 2027. Anza CEO Brennan Watt said on December 8 the team could "smash" those dates, since post-quantum signatures have been tested on a cluster since October. Solana also proposes recovery keys across different signature schemes. Solana picked Falcon earlier in 2026. See [Solana's quantum security roadmap](/blog/solana-quantum-security-roadmap/).

![Post-quantum race in 20 seconds: Bitcoin, Ethereum and Solana deadlines side by side.](/blog/img/post-quantum-race-bitcoin-ethereum-solana-demo.mp4)

## What is Bitcoin doing?

Nine developers pledged drafts for a post-quantum signature scheme, Script integration and a new output type by end of January 2027. A consortium including BlackRock, Coinbase and Fidelity will help fund and test them. Bitcoin has no foundation that can schedule upgrades, so its timeline depends on consensus. See [Bitcoin's post-quantum plan](/blog/bitcoin-post-quantum-plan/).

## Why does upgrade speed matter?

A chain that ships upgrades often can move faster when a threat appears. Solana releases new versions about monthly and recently moved to Alpenglow consensus. Ethereum schedules named hard forks. Bitcoin changes rarely. Faster is not automatically safer: rushed cryptography changes can carry bugs, so testing time matters too.

![Upgrade speed and safety: Solana ships monthly, Ethereum uses scheduled forks, Bitcoin moves slowly; testing protects all three.](/blog/img/post-quantum-race-bitcoin-ethereum-solana-2.webp "Fast and tested.")

## What does it mean for tokens on these chains?

Tokens live in accounts that use the chain's signatures, so a chain's migration covers its tokens too. On Solana, a mint address has no private key to steal, but the wallets holding mint and update authority do. Revoking authorities you no longer need reduces how many keys matter. See [revoke mint authority on Solana](/blog/revoke-mint-authority-solana/).

## What are the risks?

- **Deadlines can slip.** All three are targets, not guarantees of delivery.
- **Wallet support lags** protocol changes.
- **Scams** offering fake migrations.

You can lose money in crypto. This is not financial advice.

## FAQ

### Which blockchain is most quantum-ready?

Each has a different plan. Solana and Ethereum have dated targets in 2027; Bitcoin has draft proposals due in January 2027.

### Do my tokens need to move?

Not yet. Wallets will announce migrations when they are ready.

### What is Hegotá?

Ethereum's planned upgrade, targeted for Q1 2027, meant to add post-quantum protection on the execution layer.

## Sources

- [Blockchain.News: Ethereum Foundation declares war mode](https://blockchain.news/news/ethereum-pqai-security-war-mode)
- [The Block: Solana on track to smash post-quantum deadlines](https://www.theblock.co/news/ecosystems/2026-12-08-solana-track-smash-post-quantum-security-deadlines-anza-ceo-says-451564)
- [Decrypt: Bitcoin quantum defense plan](https://decrypt.co/384739/blackrock-coinbase-galaxy-bitcoin-quantum-defense-plan)
- [The Block: Tempo launches post-quantum group](https://theblock.co/news/business/2026-12-08-tempo-post-quantum-group-451229)

Create a token on Solana, Ethereum or Base with the [DegenKit token generator](/launch/).
