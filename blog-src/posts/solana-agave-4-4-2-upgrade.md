---
title: 'Solana Agave 4.4.2: Anza Urges Validators to Upgrade Now'
seo_title: 'Solana Agave 4.4.2 Upgrade Notice'
slug: solana-agave-4-4-2-upgrade
date: '2026-11-29'
excerpt: Anza urged Solana validators to upgrade to Agave 4.4.2 immediately on November 28, 2026. What is known, what is not, which clients are affected, and what users should do.
cover: /blog/img/solana-agave-4-4-2-upgrade-cover.webp
cover_alt: A glossy 3D green coin with an upgrade arrow glyph floating over a soft gradient beside the headline Solana Agave 4.4.2.
tags:
- News
---

On November 28, 2026, Anza told Solana mainnet operators to install Agave v4.4.2 immediately, for both staked and unstaked nodes. Jito-Solana and Harmonic released matching builds. The technical reason has not been published, and reports say calling it an exploit response would be premature. The network kept running normally. Wallet holders and token creators do not need to do anything.

:::note Key facts
- **Notice:** Anza, **November 28, 2026** (posted at 23:31 UTC on Nov 27). Upgrade "immediately", no fixed deadline (NewsBTC).
- **Version:** Agave **v4.4.2**; Jito-Solana **4.4.2-jito**; Harmonic build released.
- **Firedancer:** latest **26.11.1**; not reported as affected.
- **Network:** 655 active validators, 5 delinquent, ~423.44M SOL staked at the time of the report.
:::

## What do we know?

- Anza, which maintains the Agave client, issued the notice to mainnet operators.
- It applies to **staked and unstaked** nodes running the affected software.
- v4.4.2 is listed as a stable release recommended for general use.
- Developers said the network was operating normally, with no outage reported.

## What do we not know?

- The **technical issue** behind the release.
- **How many validators** have upgraded so far.

NewsBTC found no verified adoption data and said describing it as an attack response would be premature.

![What is known about Agave 4.4.2: urgent notice, all node types, stable release, no outage; unknown: cause and adoption.](/blog/img/solana-agave-4-4-2-upgrade-1.webp "Known and unknown.")

## How does this fit recent Solana releases?

| Date | Release | Note |
|---|---|---|
| Oct 21 | Alpenglow | New consensus live |
| Nov 6 | Agave 4.4.1 / Firedancer 26.10.6 | Required before epoch 1079 |
| Nov 28 | Agave 4.4.2 | Urgent, immediate |
| Dec (expected) | Agave 4.5 | 96 accounts per transaction |

See [upcoming Solana upgrades](/blog/upcoming-solana-upgrades/) and [Solana Alpenglow explained](/blog/solana-alpenglow-explained/).

![Solana Agave 4.4.2 in 20 seconds: an urgent upgrade notice, compatible builds, normal network operation and no action for users.](/blog/img/solana-agave-4-4-2-upgrade-demo.mp4)

## What should users and token creators do?

Nothing. The notice targets node operators. Your SOL, SPL tokens and mint addresses are unaffected. Practical tips for upgrade days:

- **RPC lag:** some providers may lag for a few hours. Retry failed transactions. See [why Solana transactions fail](/blog/solana-transaction-failed/).
- **Ignore DMs** asking you to "upgrade your wallet" or "migrate tokens".
- **Delay a planned launch** by a few hours if your RPC shows errors.

## Why do urgent client releases happen?

Validator clients are large software projects. Teams sometimes ship fast fixes for bugs, performance problems or security issues, and publish details later once most operators have upgraded. A second independent client, Firedancer, reduces the chance that one bug stops the whole network. See [Firedancer explained](/blog/firedancer-explained/).

![Upgrade-day tips for token creators: no action needed, retry on RPC lag, ignore migration DMs, delay launches if errors appear.](/blog/img/solana-agave-4-4-2-upgrade-2.webp "Operators act, users wait.")

## How do validators upgrade?

Operators download the new release, test it on a non-voting node or testnet if time allows, then restart their validator with the new binary. Large operators often upgrade in stages across machines to avoid downtime. Because Agave 4.4.2 was marked urgent, Anza asked operators not to wait for the usual staged rollout. Validators that delay risk falling behind if the release changes behavior that the rest of the network adopts.

For RPC providers and apps that run their own nodes, the same advice applies: upgrade promptly, watch logs after the restart, and confirm the node is in sync before routing user traffic back to it.

Anza usually publishes a short explanation once a fix has spread across most of the network. When it does, check whether any follow-up action is needed for programs or apps. Until then, the safest assumption for users is the one Anza and the network data point to: keep using Solana as normal, and treat any message asking you to act on your wallet or tokens as a scam.

## What are the risks?

- **Unknown cause** until Anza publishes details.
- **Slow adoption** could leave some nodes on older versions.
- **Phishing** using the upgrade news.

You can lose money in crypto. This is not financial advice.

## FAQ

### What is Agave 4.4.2?

A Solana validator client release from Anza that operators were urged to install immediately on November 28, 2026.

### Do I need to do anything with my wallet?

No. The notice is for validator and RPC node operators only.

### Was Solana hacked?

No exploit was reported. The technical reason has not been published yet.

## Sources

- [NewsBTC: Solana developers issue urgent upgrade notice](https://www.newsbtc.com/altcoin-news/solana-news-urgent-validator-upgrade)
- [Solana: Network upgrades](https://solana.com/upgrades)
- [crypto.news: Agave 4.4.1 deadline](https://crypto.news/what-happens-to-solana-validators-that-miss-the-agave-4-4-1-upgrade/)

Create a Solana token with the [DegenKit token generator](/launch/).
