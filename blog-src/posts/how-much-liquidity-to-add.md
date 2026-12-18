---
title: 'How Much Liquidity to Add for a New Token: Worked Examples'
seo_title: 'How Much Liquidity to Add for a New Token'
slug: how-much-liquidity-to-add
date: '2026-11-29'
excerpt: How much liquidity to add for a new token, with worked examples. How pool depth sets price impact, what a 1 SOL buy does to a 10 vs 50 SOL pool, and how to plan.
cover: /blog/img/how-much-liquidity-to-add-cover.webp
cover_alt: A glossy 3D teal coin with a droplet glyph floating over a soft gradient beside the headline How much liquidity to add.
tags:
- Guide
- Tools
---

There is no fixed amount of liquidity to add, but pool depth decides how much each trade moves the price. In a constant-product pool, a 1 SOL buy moves the price about 21% when the pool holds 10 SOL, and about 4% at 50 SOL. Pick a depth that keeps typical buys to a few percent of impact, and lock or burn the LP.

:::note Key facts
- **Formula:** constant-product pools keep **x × y = k**. Price impact grows as trade size approaches pool size.
- **1 SOL buy, 10 SOL pool:** price rises about **21%**. **50 SOL pool:** about **4%**.
- **Starting price** = quote amount ÷ tokens added.
- **Free tool:** the [liquidity calculator](/tools/liquidity-calculator/).
:::

## How does liquidity set price impact?

A constant-product pool holds two reserves, such as SOL and your token, and keeps their product constant. When someone adds SOL, the pool gives out tokens until the product matches again. For a buy of size *b* into a pool with *Q* of the quote coin, the new price is (Q + b)² ÷ Q² of the old one.

| Pool depth (SOL side) | Price after a 1 SOL buy |
|---|---|
| 5 SOL | +44% |
| 10 SOL | +21% |
| 25 SOL | +8.2% |
| 50 SOL | +4.0% |
| 100 SOL | +2.0% |

Calculated from the formula, before swap fees. Concentrated pools behave differently. See [Raydium CPMM vs CLMM](/blog/raydium-cpmm-vs-clmm/).

![Price after a 1 SOL buy at different pool depths: 44% at 5 SOL, 21% at 10, 8% at 25, 4% at 50, 2% at 100.](/blog/img/how-much-liquidity-to-add-1.webp "Deeper pools, calmer prices.")

## How do you set the starting price?

Starting price = quote coin added ÷ tokens added. Adding 20 SOL and 200 million tokens gives 0.0000001 SOL per token. Multiply by total supply for the starting market cap. If you add 20% of a 1 billion supply, the market cap at launch is 5 times the SOL in the pool, here 100 SOL. See [market cap vs FDV explained](/blog/market-cap-vs-fdv-explained/).

![How much liquidity to add in 20 seconds: pool depth, a 1 SOL test buy, the price move, and a lock.](/blog/img/how-much-liquidity-to-add-demo.mp4)

## How much should you add?

Ask three questions:

1. **What is a typical buy?** If most buys are 0.5 to 1 SOL, a 10 SOL pool will swing hard.
2. **What can you afford to lose?** Liquidity can be drained by sellers.
3. **What share of supply goes in?** Meme coins often put most of the supply in the pool. See [tokenomics and supply allocation](/blog/token-supply-and-allocation/).

Use the [liquidity calculator](/tools/liquidity-calculator/) to try different amounts before you commit.

## Should you use SOL or USDC?

SOL pairs are the most common on Solana. USDC pairs give a stable dollar price. See [SOL or USDC liquidity pair](/blog/sol-or-usdc-liquidity-pair/). On EVM chains, the usual pair is ETH or BNB, or WETH on Base. See [add liquidity on Uniswap](/blog/add-liquidity-uniswap-erc20/) and [add liquidity on PancakeSwap](/blog/add-liquidity-pancakeswap/).

## What should you do after adding liquidity?

- **Lock or burn the LP tokens,** so buyers know you cannot pull the pool. See [lock liquidity on Solana](/blog/lock-liquidity-on-solana-burn-and-earn/).
- **Test with a small buy** and check price impact.
- **Publish** the pool address and lock proof.

![After adding liquidity: lock or burn LP, test a small buy, publish pool and lock proof.](/blog/img/how-much-liquidity-to-add-2.webp "Add, lock, prove.")

## How do swap fees and bots change the math?

Pools also charge a swap fee, often 0.25% to 1%, which adds to the cost of each trade on top of price impact. Bots watch new pools and buy in the first seconds, which pushes the early price up before regular buyers arrive. A deeper pool makes each bot buy move the price less. Opening the pool at a time you announce, and not before, also helps real buyers compete. See [Solana bundlers explained](/blog/solana-bundler-explained/).

## What are the risks?

- **Thin pools** invite bots that move price on every trade.
- **Impermanent loss** for the liquidity provider when price moves.
- **Pulled liquidity** by others destroys trust. Locking protects your buyers.

You can lose money in crypto. This is not financial advice.

## FAQ

### What is the minimum liquidity for a new token?

There is no rule. Smaller pools mean bigger price swings per trade.

### How is the starting price set?

By the ratio of the quote coin to tokens you add to the pool.

### Should I lock liquidity?

Locking or burning LP tokens is the clearest signal that you cannot remove the pool.

## Sources

- [Uniswap docs: How Uniswap works](https://docs.uniswap.org/contracts/v2/concepts/protocol-overview/how-uniswap-works)
- [Raydium docs](https://docs.raydium.io/)
- [DegenKit tools: Liquidity calculator](https://degenkit.app/tools/liquidity-calculator/)

Create your token, then plan the pool with the [DegenKit token generator](/launch/).
