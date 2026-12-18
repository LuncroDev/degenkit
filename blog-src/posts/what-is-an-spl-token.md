---
title: 'What Is an SPL Token? Solana Tokens Explained Simply'
slug: what-is-an-spl-token
date: '2026-11-29'
excerpt: What is an SPL token? Solana's token standard explained, with mint accounts, token accounts, decimals, authorities and metadata, and how to create one yourself.
cover: /blog/img/what-is-an-spl-token-cover.webp
cover_alt: A glossy 3D green coin with a layers glyph floating over a soft gradient beside the headline What is an SPL token.
tags:
- Explainer
---

An SPL token is a token on Solana, created by Solana's Token Program. Every SPL token has one mint account that defines it (supply, decimals and authorities) and separate token accounts that hold each wallet's balance. USDC on Solana, meme coins and most Solana project tokens are SPL tokens. Gas for every transfer is paid in SOL, and you can create one in a single transaction.

:::note Key facts
- **SPL** stands for Solana Program Library. Tokens are run by the **Token Program** or the newer **Token-2022** program.
- **Mint account:** one per token. Holds supply, decimals, mint and freeze authority.
- **Token accounts:** one per wallet per token, each holding a small refundable rent deposit.
- **DegenKit default:** 1 billion supply, **6 decimals**, mint and freeze revoked, metadata locked, **0.28 SOL**.
:::

## How is an SPL token built?

Unlike Ethereum, where each token is its own contract, all SPL tokens share one program. What makes your token unique is its accounts:

| Account | What it holds |
|---|---|
| Mint account | Supply, decimals, mint authority, freeze authority |
| Token account | One wallet's balance of one token |
| Associated token account | The default token account for a wallet |
| Metadata account | Name, symbol and logo link |

The mint address is the token's identity. Names can be copied. Addresses cannot.

![How an SPL token is built: one shared Token Program, one mint account per token, a token account per holder, plus metadata.](/blog/img/what-is-an-spl-token-1.webp "One program, many accounts.")

## What are mint and freeze authority?

- **Mint authority** can create more tokens. If it is still active, supply is not truly fixed.
- **Freeze authority** can freeze any holder's token account, stopping them from selling.

Buyers and scanners check both. Revoking them is the clearest trust signal. See [mint authority vs freeze authority](/blog/mint-authority-vs-freeze-authority/) and [revoke mint authority on Solana](/blog/revoke-mint-authority-solana/).

![What is an SPL token in 20 seconds: a mint account, token accounts per wallet, authorities revoked and metadata locked.](/blog/img/what-is-an-spl-token-demo.mp4)

## What are decimals?

Decimals set how finely a token can be split. With 6 decimals, the smallest unit is 0.000001. Most Solana tokens use 6 or 9. DegenKit defaults to 6, the same as USDC on Solana. Decimals are fixed at creation. See [choosing decimals, name and symbol](/blog/choosing-decimals-name-and-symbol/).

## Where do the name and logo come from?

From the **metadata account**, which stores the name, symbol and a link to a JSON file with the image. Wallets like Phantom read it to show your logo. If metadata stays editable, the owner can change the name and logo later. DegenKit locks it at creation. See [Solana token metadata explained](/blog/solana-token-metadata-explained/).

## What is the difference between Token and Token-2022?

Token-2022 is a newer version of the Token Program with extensions, such as transfer fees. Classic SPL tokens use the original program, which has the widest support across wallets and DEXs. See [Solana Token-2022 transfer fee](/blog/solana-token-2022-transfer-fee/).

## How do you create an SPL token?

1. Open the [DegenKit launcher](/launch/) and pick **Solana**.
2. Enter name, symbol, supply and upload a square logo.
3. Sign one transaction. Mint and freeze authority are revoked and metadata is locked in the same transaction.
4. Add liquidity on Raydium or Meteora. See [add liquidity to a Solana token](/blog/add-liquidity-solana-token/).

See [how to create a Solana token for free](/blog/create-solana-token-free/) for cost details.

![How to create an SPL token: pick Solana, enter details and logo, sign once, then add liquidity.](/blog/img/what-is-an-spl-token-2.webp "One transaction to a clean token.")

## How do you check an SPL token before buying?

Paste the mint address into an explorer such as Solscan or a token scanner. Check that mint and freeze authority show as revoked, that metadata is locked, and how supply is spread across holders. Then look at the pool: is liquidity locked or burned? These checks take a minute and catch most common traps. See [how the DegenKit scanner scores tokens](/blog/how-degenkit-scanner-scores-tokens/).

## What are the risks?

- **Active authorities** on other people's tokens can mint or freeze.
- **Copycat tokens** reuse famous names. Always check the mint address.
- **Rent deposits** are small but needed for every new holder account.

You can lose money in crypto. This is not financial advice.

## FAQ

### What does SPL stand for?

Solana Program Library, the set of programs that includes Solana's Token Program.

### Is an SPL token the same as an ERC-20 token?

They do the same job on different chains. SPL tokens share one program; ERC-20 tokens are each a separate contract.

### Do I need SOL to send SPL tokens?

Yes. Every Solana transaction pays its fee in SOL.

## Sources

- [Solana docs: Tokens on Solana](https://solana.com/docs/tokens)
- [Solana docs: Accounts](https://solana.com/docs/core/accounts)
- [DegenKit docs: Token Creator](https://degenkit.app/docs/token-creator/)

Create an SPL token with the [DegenKit token generator](/launch/).
