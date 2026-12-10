---
title: 'Bitcoin Post-Quantum Plan: Developers, Consortium, Timeline'
seo_title: 'Bitcoin Post-Quantum Plan Explained'
slug: bitcoin-post-quantum-plan
date: '2026-12-10'
excerpt: Bitcoin's post-quantum plan after the December 2026 scare. Draft proposals by January 2027, a funding consortium, exposed coins and what holders can do now.
cover: /blog/img/bitcoin-post-quantum-plan-cover.webp
cover_alt: A glossy 3D orange coin with a lock glyph floating over a soft gradient beside the headline Bitcoin post-quantum plan.
tags:
- News
- Security
---

Bitcoin's post-quantum plan has two parts. Nine well-known developers pledged on December 3, 2026 to draft proposals for post-quantum signatures by the end of January 2027. A consortium including BlackRock, Coinbase, Fidelity and Strategy pledged to help fund, review and test them. Nothing changes for holders yet, and any change still needs the usual Bitcoin consensus.

:::note Key facts
- **Developers:** **nine**, including Pieter Wuille, Matt Corallo and Antoine Poinsot, signing as individuals (Decrypt).
- **Deadline:** draft proposals by **end of January 2027**: a signature scheme, Script integration and at least one new output type.
- **Consortium:** Anchorage, ARK, BlackRock, Block, Blockstream, Coinbase, Fidelity Digital Assets, Galaxy, Strategy.
- **Exposed coins:** just under **7 million BTC**, about a third of supply, have visible public keys (Galaxy Research via Decrypt).
:::

## What did the developers commit to?

In a joint statement dated December 3, the developers said making post-quantum signatures available in Bitcoin is their top priority. They plan drafts covering:

- **A post-quantum signature scheme** for Bitcoin.
- **Integration into Bitcoin Script**, so new outputs can use it.
- **At least one new output type** that wallets could adopt.

They said they knew of no concrete attacks, but that "the time to act is now".

![Bitcoin post-quantum plan: nine developers, draft proposals by end of January 2027, signature scheme, Script integration and a new output type.](/blog/img/bitcoin-post-quantum-plan-1.webp "Drafts by January.")

## What does the consortium do?

The Bitcoin Security Consortium members pledged to help fund, review and test the developers' work, while respecting Bitcoin's open development process. They also pledged to prepare their own systems and work with vendors so changes can roll out fast if they reach consensus. BlackRock, Coinbase and Strategy had earlier committed $15 million to quantum-proofing work. Strategy told Mizuho a broader migration would take until at least mid-2027 (CoinMarketCap).

## Which bitcoin is exposed?

A future quantum computer would need a public key to attack. Most modern addresses hide the key behind a hash until the coins are spent. Coins are exposed when:

- **Old address types** show the key directly, such as early pay-to-public-key outputs.
- **Addresses are reused**, so the key was revealed by an earlier spend.

Galaxy Research counted just under 7 million BTC with exposed keys, down 3.7% in a week as holders moved coins. Binance alone moved about 340,000 BTC to fresh SegWit addresses. See [the Satoshi-era bitcoin that moved](/blog/satoshi-era-bitcoin-moves/).

![Bitcoin post-quantum plan in 20 seconds: the threat, the developers' pledge, the consortium and what holders can do.](/blog/img/bitcoin-post-quantum-plan-demo.mp4)

## What happens next?

| When | Step |
|---|---|
| Dec 3, 2026 | Developer statement |
| Dec 7, 2026 | Consortium backing reported |
| End of Jan 2027 | Draft proposals due |
| 2027 | Review, testing, wallet support |
| After consensus | Activation and migration |

Bitcoin upgrades usually take years. A faster path is possible only with wide agreement.

![Bitcoin post-quantum timeline: statement in December 2026, drafts by January 2027, review and wallet support in 2027, then activation.](/blog/img/bitcoin-post-quantum-plan-2.webp "Consensus sets the pace.")

## Why is it harder for Bitcoin than other chains?

Bitcoin changes slowly on purpose. Upgrades need wide agreement between developers, miners, node operators, exchanges and users, and there is no foundation that can schedule a hard fork. That conservatism protects the network, but it means a migration could take longer than on Ethereum or Solana. A second hard question is what to do with coins that never move, including early coins whose owners may have lost their keys. Developers have not proposed a rule for those yet. See [the post-quantum race](/blog/post-quantum-race-bitcoin-ethereum-solana/).

## What can holders do now?

- **Do not reuse addresses** for savings.
- **Keep coins in modern address types** from a reputable wallet.
- **Wait for official wallet updates** before moving to any "quantum-safe" address.
- **Ignore anyone** offering to migrate your coins for you. See [protect your crypto in a crash](/blog/protect-your-crypto-in-a-crash/).

## What are the risks?

- **Timeline risk.** Drafts are not code, and code is not consensus.
- **Bigger transactions.** Post-quantum signatures are larger, which can raise fees.
- **Phishing** using quantum news.

You can lose money in crypto. This is not financial advice.

## FAQ

### Is bitcoin quantum-safe today?

Not fully. Its signatures could be broken by a large future quantum computer, which does not exist yet.

### When will bitcoin get post-quantum signatures?

Drafts are due by end of January 2027. Activation needs consensus and could take longer.

### Should I move my bitcoin?

Only reused or very old addresses carry extra exposure. Follow your wallet's official guidance.

## Sources

- [Decrypt: BlackRock, Coinbase and Galaxy back bitcoin quantum defense plan](https://decrypt.co/384739/blackrock-coinbase-galaxy-bitcoin-quantum-defense-plan)
- [Decrypt: Binance moves $15 billion in bitcoin](https://decrypt.co/384764/binance-moves-15-billion-bitcoin-wallets-ai-quantum-security-fears)
- [CoinMarketCap: Crypto news today, December 9, 2026](https://coinmarketcap.com/academy/article/crypto-news-today-dec-9-2026)
- [Glassnode: Measuring bitcoin's quantum-exposed supply](https://insights.glassnode.com/measuring-bitcoins-quantum-exposed-supply/)

Create a token with the [DegenKit token generator](/launch/).
