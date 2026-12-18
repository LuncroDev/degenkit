---
title: 'Glamsterdam Hoodi Test Set for December 15: What Was Decided'
seo_title: 'Glamsterdam Hoodi Test: December 15'
slug: glamsterdam-hoodi-december-15
date: '2026-11-29'
excerpt: Ethereum set the Glamsterdam Hoodi testnet upgrade for December 15, 2026 and kept the current gas specs. What was decided, fix deadlines and the mainnet window.
cover: /blog/img/glamsterdam-hoodi-december-15-cover.webp
cover_alt: A glossy 3D indigo coin with a diamond glyph floating over a soft gradient beside the headline Glamsterdam Hoodi December 15.
tags:
- News
---

Ethereum's core developers set Glamsterdam's final public test on the Hoodi testnet for December 15, 2026, at about 19:12 UTC. On the November 26 consensus call, execution teams reached "rough consensus to keep the current specification", including EIP-8037's higher gas charge for creating contracts. Mainnet is not expected before mid-January 2027, most likely late January or early February.

:::note Key facts
- **Hoodi:** **December 15, 2026**, epoch **143,616**, about **19:12 UTC** (Coinpaprika).
- **Decision (Nov 26, ACDC #192):** keep the current spec, including **EIP-8037**.
- **Contract creation:** storage charge **183,600** gas, up from 32,000, plus a per-byte code charge.
- **Fix deadlines:** most serious **Dec 15**, the rest by **Jan 10, 2027**.
:::

## What was decided on November 26?

At the 192nd All Core Developers Consensus call, execution-layer teams agreed to keep Glamsterdam's current specification rather than revise it. That chooses the faster path described earlier in November. See [Ethereum Glamsterdam upgrade](/blog/ethereum-glamsterdam-upgrade/).

| Scenario discussed earlier | Outcome |
|---|---|
| Keep current specs | Chosen |
| Decide changes in January | Not chosen |
| Adopt revised specs (April–May) | Not chosen |

![The November 26 Glamsterdam decision: keep the current spec, Hoodi on December 15, mainnet in early 2027.](/blog/img/glamsterdam-hoodi-december-15-1.webp "The faster path was chosen.")

## What is the timeline now?

| Date | Event |
|---|---|
| Oct 26, 2026 | Original Hoodi date, postponed |
| Nov 26, 2026 | Consensus to keep current spec |
| Dec 15, 2026 | Hoodi upgrade; most serious app fixes due |
| Jan 10, 2027 | Remaining app fixes due |
| Mid-Jan to early Feb 2027 | Expected mainnet window |

No mainnet date has been set yet. The window above is the expected one and depends on Hoodi running without faults.

![Glamsterdam Hoodi in 20 seconds: the November 26 decision, December 15 testnet date, fix deadlines and the mainnet window.](/blog/img/glamsterdam-hoodi-december-15-demo.mp4)

## Which apps are affected?

Developers identified about 200 trouble spots. Of those, 24 contracts need upgrading or migration. Up to 15,000 of about 90 million contracts are affected in some way, and most can keep running with small adjustments, per Coinpaprika's summary.

## What does it mean for token creators?

- **Deploying an ERC-20 on Ethereum mainnet** will cost more gas after Glamsterdam, because contract creation's storage charge rises to 183,600 gas. Final cost depends on the gas price.
- **Existing tokens keep working.** Nothing is migrated.
- **Layer 2s** such as Base set their own schedules. See [Base Denim upgrade](/blog/base-denim-upgrade/).

Check the [ETH gas calculator](/tools/eth-gas-calculator/) before deploying. See [Ethereum gas fees explained](/blog/ethereum-gas-fees-explained/).

![What Glamsterdam means for token creators: higher contract-creation gas on mainnet, existing tokens unchanged, L2s separate.](/blog/img/glamsterdam-hoodi-december-15-2.webp "Existing tokens keep working.")

## What else came up on the call?

Ethlabs researcher Caspar Schwarz-Schilling urged developers to prioritize post-quantum cryptography over FOCIL, aiming for quantum resistance by 2027. That bears on the next fork, Hegota. See [Solana quantum security roadmap](/blog/solana-quantum-security-roadmap/) for how Solana approaches the same problem.

## What is Hoodi and why does it matter?

Hoodi is one of Ethereum's public test networks. Client teams use it as the last full rehearsal before a fork reaches mainnet: validators upgrade their software, the fork activates at a set epoch, and teams watch for bugs, missed blocks or broken apps. Glamsterdam already ran on the Sepolia testnet on October 6. Hoodi was cancelled once, on October 26, when audits found contracts that the new gas prices could break. A clean Hoodi run on December 15 is the main condition for setting a mainnet date. If problems appear, the mainnet window moves later.

For holders and token creators, the practical takeaway is simple: nothing changes on December 15 for mainnet tokens. Hoodi is a test network. The date that matters for gas costs is the mainnet fork, expected in late January or early February 2027, after which deploying new contracts on Ethereum mainnet will cost more gas than today.

## What are the risks?

- **Hoodi faults** would push mainnet later.
- **Apps that miss the fix deadlines** could break after mainnet.
- **Scam "upgrade" messages.** Holders need no action.

You can lose money in crypto. This is not financial advice.

## FAQ

### When is the Glamsterdam Hoodi upgrade?

December 15, 2026, at epoch 143,616, about 19:12 UTC.

### When will Glamsterdam reach Ethereum mainnet?

Not before mid-January 2027, most likely late January or early February, if Hoodi goes well.

### Did Ethereum change the gas specs?

No. Developers kept the current specification, including EIP-8037.

## Sources

- [Coinpaprika: Ethereum clears contested Glamsterdam upgrade](https://coinpaprika.com/news/ethereum-clears-contested-glamsterdam-upgrade)
- [Ethereum pm: ACDC #192, Nov 26, 2026](https://github.com/ethereum/pm/issues/2305)
- [KuCoin: Glamsterdam to activate on Hoodi on Dec 15](https://www.kucoin.com/news/flash/glamsterdam-upgrade-to-activate-on-hoodi-testnet-on-december-15-2026)

Create an ERC-20 token with the [DegenKit token generator](/launch/).
