---
title: 'ERC-20 vs SPL Token: Ethereum and Solana Tokens Compared'
seo_title: 'ERC-20 vs SPL Token: Key Differences'
slug: erc20-vs-spl-token
date: '2026-11-29'
excerpt: ERC-20 vs SPL token compared. Contracts vs shared program, decimals, authorities, approvals, fees and wallets, and which one fits your launch.
cover: /blog/img/erc20-vs-spl-token-cover.webp
cover_alt: A glossy 3D violet coin with a versus glyph floating over a soft gradient beside the headline ERC-20 vs SPL token.
tags:
- Explainer
---

ERC-20 and SPL are the token standards of Ethereum-style chains and Solana. The biggest difference is structure: every ERC-20 token is its own smart contract, while all SPL tokens share Solana's Token Program and differ only by their accounts. That changes how trust is checked: on EVM you read the contract code, on Solana you check the mint and freeze authorities. Both can be created in one transaction.

:::note Key facts
- **ERC-20:** one contract per token. Used on Ethereum, Base, Robinhood Chain, Elysium; BEP-20 on BNB Chain.
- **SPL:** one shared Token Program, a **mint account** per token, a **token account** per holder.
- **Decimals:** ERC-20 usually **18**, SPL usually **6 or 9**.
- **DegenKit:** EVM tokens fixed supply, no mint function. Solana tokens mint and freeze revoked, metadata locked.
:::

## How do they compare side by side?

| | ERC-20 | SPL |
|---|---|---|
| Structure | Own contract | Shared Token Program |
| Identity | Contract address | Mint address |
| Holder balances | Inside the contract | Separate token accounts |
| Typical decimals | 18 | 6 or 9 |
| Extra powers | Any code in the contract | Mint and freeze authority |
| Trust check | Verified code, owner | Authorities revoked |
| Gas | Chain's coin (ETH, BNB) | SOL |
| Spending by apps | Approvals | Signed per transaction |

![ERC-20 vs SPL structure: one contract per ERC-20 token versus one shared program with accounts for SPL tokens.](/blog/img/erc20-vs-spl-token-1.webp "Contracts vs accounts.")

## How do you check if each kind is safe?

**ERC-20:**
- Is the source code verified on the explorer?
- Is there a mint, blacklist or pause function?
- Is ownership renounced, or explained?

**SPL:**
- Is mint authority revoked?
- Is freeze authority revoked?
- Is metadata locked?

See [how to spot a honeypot token](/blog/how-to-spot-a-honeypot-token/) and [how the DegenKit scanner scores tokens](/blog/how-degenkit-scanner-scores-tokens/).

![ERC-20 vs SPL in 20 seconds: contract vs program, 18 vs 6 decimals, approvals vs authorities, and one-transaction creation.](/blog/img/erc20-vs-spl-token-demo.mp4)

## How do fees and holders differ?

- **ERC-20:** each transfer costs gas in the chain's coin. Ethereum mainnet is the most expensive; Base and BNB Chain are usually cheaper.
- **SPL:** each new holder needs a token account with a small rent deposit, refundable when closed. A rent cut is under way. See [the Solana rent cut](/blog/solana-rent-cut-simd-0437/).

## How do approvals and signing differ?

ERC-20 apps ask for an **approval** first, which can stay active. On Solana, each transaction is signed as a whole, so there are no standing token approvals in the same way. See [ERC-20 token approvals explained](/blog/erc20-token-approvals-explained/).

## Which one should you launch?

| If you want | Choose |
|---|---|
| Solana's meme and trading crowd | SPL on Solana |
| Ethereum's DeFi and liquidity | ERC-20 on Ethereum |
| Low-cost EVM with Coinbase users | ERC-20 on Base |
| PancakeSwap and BNB holders | BEP-20 on BNB Chain |
| Stock-token and Robinhood users | ERC-20 on Robinhood Chain |

See [which blockchain to launch a token on](/blog/which-blockchain-to-launch-token/), [what is an SPL token](/blog/what-is-an-spl-token/) and [what is an ERC-20 token](/blog/what-is-an-erc20-token/).

![Which token standard to launch: SPL for Solana traders, ERC-20 for Ethereum, Base or Robinhood Chain, BEP-20 for BNB holders.](/blog/img/erc20-vs-spl-token-2.webp "Pick where your buyers are.")

## How do decimals and supply compare in practice?

An ERC-20 token with 18 decimals and a supply of 1 billion stores 1 billion followed by 18 zeros inside the contract. An SPL token with 6 decimals and the same supply stores 1 billion followed by 6 zeros in its mint account. Wallets hide this and show 1,000,000,000 either way. The practical difference is the smallest unit you can send: 0.000000000000000001 for 18 decimals, 0.000001 for 6. For most tokens either is more than enough. What matters more is that supply is fixed: on EVM, no mint function; on Solana, mint authority revoked.

## What are the risks?

- **Different checks.** A clean ERC-20 and a clean SPL token look different. Learn both.
- **Bridged copies.** The same name can exist on both chains with different addresses.
- **Wrong-network sends** cannot always be recovered.

You can lose money in crypto. This is not financial advice.

## FAQ

### What is the main difference between ERC-20 and SPL?

ERC-20 tokens are separate contracts. SPL tokens share Solana's Token Program and are defined by accounts.

### Which is cheaper to create?

It depends on the chain and gas at the time. DegenKit's Solana creator is 0.28 SOL; EVM fees are shown before you sign.

### Can the same token exist as ERC-20 and SPL?

Only as separate tokens, for example through a bridge. They have different addresses.

## Sources

- [Ethereum.org: ERC-20](https://ethereum.org/en/developers/docs/standards/tokens/erc-20/)
- [Solana docs: Tokens on Solana](https://solana.com/docs/tokens)
- [DegenKit docs: Supported networks](https://degenkit.app/docs/networks/)

Create either kind with the [DegenKit token generator](/launch/).
