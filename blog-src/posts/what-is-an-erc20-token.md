---
title: 'What Is an ERC-20 Token? The Ethereum Standard Explained'
seo_title: 'What Is an ERC-20 Token? Explained Simply'
slug: what-is-an-erc20-token
date: '2026-11-29'
excerpt: What is an ERC-20 token? The Ethereum token standard explained, its six functions, decimals, approvals, which chains use it, and how to create one without code.
cover: /blog/img/what-is-an-erc20-token-cover.webp
cover_alt: A glossy 3D indigo coin with a code glyph floating over a soft gradient beside the headline What is an ERC-20 token.
tags:
- Explainer
---

An ERC-20 token is a token built on Ethereum, or another EVM chain, that follows the ERC-20 standard. Each token is its own smart contract with the same six core functions, so every wallet, DEX and explorer can handle it. Stablecoins like USDC on Ethereum, governance tokens and most EVM meme coins are ERC-20 tokens. Base, Robinhood Chain and Elysium use it too, and BNB Chain's BEP-20 matches it.

:::note Key facts
- **Standard:** EIP-20, proposed in **2015** by Fabian Vogelsteller and Vitalik Buterin (Ethereum.org).
- **Six functions:** totalSupply, balanceOf, transfer, transferFrom, approve, allowance.
- **Decimals:** **18** is the common default.
- **Chains:** Ethereum, Base, Robinhood Chain, Elysium, and BNB Chain as BEP-20.
:::

## What does the ERC-20 standard define?

| Function | What it does |
|---|---|
| totalSupply | Total number of tokens |
| balanceOf | Balance of an address |
| transfer | Send tokens from your address |
| approve | Let another address spend your tokens |
| allowance | How much an address may still spend |
| transferFrom | Spend tokens on someone's behalf, within the allowance |

Plus two events, `Transfer` and `Approval`, which explorers use to show activity.

![The six ERC-20 functions: totalSupply, balanceOf, transfer, approve, allowance and transferFrom.](/blog/img/what-is-an-erc20-token-1.webp "Six functions every wallet understands.")

## Why do approvals matter?

When you swap on a DEX, you first **approve** the DEX contract to spend your tokens. Unlimited approvals can be drained if a contract is compromised. Review and revoke old approvals with the [token approval checker](/tools/token-approval-checker/). See [ERC-20 token approvals explained](/blog/erc20-token-approvals-explained/).

![What is an ERC-20 token in 20 seconds: a contract with six functions, 18 decimals and approvals that DEXs use.](/blog/img/what-is-an-erc20-token-demo.mp4)

## What are decimals in ERC-20?

Contracts store whole numbers. With 18 decimals, 1 token is stored as 1 followed by 18 zeros. Wallets divide by 10^18 to display it. 18 is the norm because it matches ETH. See [choosing decimals, name and symbol](/blog/choosing-decimals-name-and-symbol/).

## What can be hidden inside an ERC-20 contract?

The standard only sets the minimum. A contract can add more, including:

- **Mint functions** that create new supply.
- **Blacklists** that stop certain addresses from selling.
- **Taxes** on buys and sells.
- **Owner switches** that pause trading.

That is why buyers check verified source code and owner status. See [how to spot a honeypot token](/blog/how-to-spot-a-honeypot-token/). DegenKit's EVM tokens have a fixed supply and no mint function.

## Which chains use ERC-20?

Every EVM chain uses the same contract format: Ethereum, Base, Robinhood Chain, Elysium, Arbitrum and more. BNB Chain calls it BEP-20. Gas is paid in each chain's own coin. See [ERC-20 vs BEP-20](/blog/erc20-vs-bep20/) and [ERC-20 vs SPL token](/blog/erc20-vs-spl-token/).

## How do you create an ERC-20 token?

1. Open the [DegenKit launcher](/launch/) and choose an EVM chain.
2. Enter name, symbol and supply.
3. Check the fee and gas, then sign.
4. Add the token to your wallet and open a pool. See [add liquidity on Uniswap](/blog/add-liquidity-uniswap-erc20/).

See [create an ERC-20 token on Ethereum](/blog/create-erc20-token-on-ethereum/) and the [ERC-20 token generator guide](/blog/erc20-token-generator/).

![How to create an ERC-20 token: pick an EVM chain, enter details, sign once, then add liquidity.](/blog/img/what-is-an-erc20-token-2.webp "Same standard, your chain.")

## How do you add an ERC-20 token to your wallet?

Wallets do not show every token automatically. In MetaMask, choose import token, paste the contract address, and the wallet fills in the symbol and decimals from the contract. Check that the symbol matches what you expect. On Base, BNB Chain and other EVM chains, switch the wallet to the right network first, because the same address on a different chain may hold nothing. See [add a token to MetaMask](/blog/add-token-to-metamask/).

## What are the risks?

- **Unlimited approvals** to unknown contracts.
- **Hidden powers** in unverified contracts.
- **Wrong-network sends** between EVM chains.

You can lose money in crypto. This is not financial advice.

## FAQ

### What is an ERC-20 token?

A token contract on Ethereum or another EVM chain that follows the ERC-20 standard's six functions.

### Is ETH an ERC-20 token?

No. ETH is Ethereum's native coin. Wrapped ETH (WETH) is an ERC-20 token.

### How many decimals should an ERC-20 token have?

18 is the common default and what DegenKit uses.

## Sources

- [Ethereum.org: ERC-20 token standard](https://ethereum.org/en/developers/docs/standards/tokens/erc-20/)
- [EIP-20: Token Standard](https://eips.ethereum.org/EIPS/eip-20)
- [DegenKit docs: EVM Token Creator](https://degenkit.app/docs/evm-token-creator/)

Create an ERC-20 token on the [DegenKit token generator](/launch/).
