---
title: 'Crypto Token Logo Requirements: Sizes, Formats and Where They Go'
seo_title: 'Crypto Token Logo Requirements and Sizes'
slug: crypto-token-logo-requirements
date: '2026-11-29'
excerpt: Crypto token logo requirements for Solana and EVM chains. Etherscan's 256x256 PNG rule, how Solana wallets read logos from metadata, and a checklist before you launch.
cover: /blog/img/crypto-token-logo-requirements-cover.webp
cover_alt: A glossy 3D pink coin with an image glyph floating over a soft gradient beside the headline Token logo requirements.
tags:
- Guide
---

A crypto token logo should be a square image, at least 256x256 pixels, in PNG with a simple, readable mark that works at small sizes. On Solana, the logo is linked from the token's metadata at creation, so wallets like Phantom show it automatically. On Ethereum-style chains, explorers like Etherscan need a separate request with a 256x256 PNG. Get it right before launch, because locked metadata cannot change.

:::note Key facts
- **Etherscan:** logo must be **PNG at 256x256**. Requests need a verified contract and an official email domain, and are free (Etherscan).
- **Solana:** logo URL stored in **token metadata**. DegenKit locks metadata at creation.
- **Some apps** use curated lists. Magic Eden's app reads images from Jupiter's community list.
- **Shape:** square source, centered mark, works as a small circle.
:::

## What size and format should a token logo be?

| Use | Recommended |
|---|---|
| Source file | Square, 1024x1024 or larger |
| Upload for Solana metadata | Square PNG or WebP, 512x512 works well |
| Etherscan / BscScan / BaseScan | PNG, 256x256 (Etherscan's rule) |
| Background | Solid or transparent, no thin borders |

Wallets usually crop logos into circles. Keep the main shape inside the middle 80%.

![Token logo sizes: a square source at 1024 px, 512 px for Solana metadata, 256x256 PNG for Etherscan, centered for circle crops.](/blog/img/crypto-token-logo-requirements-1.webp "Square in, circle out.")

## How do Solana wallets get your logo?

Your token's metadata account stores a URI that points to a JSON file, which contains the image link. Phantom, Solflare and explorers read it from there. When you create a token on DegenKit, you upload the logo in the form, and it is linked in the same transaction. Because DegenKit locks metadata, the logo is permanent. See [Solana token metadata explained](/blog/solana-token-metadata-explained/).

Some apps use their own lists. Magic Eden's help center says its app takes token images from Jupiter's community list, which has entry criteria. See [Jupiter token verification](/blog/jupiter-token-verification/).

![Token logo requirements in 20 seconds: a square source, metadata on Solana, a 256x256 PNG for Etherscan, and a final circle-crop check.](/blog/img/crypto-token-logo-requirements-demo.mp4)

## How do EVM explorers get your logo?

On Etherscan, BscScan and BaseScan, the logo is not in the token contract. You submit it through the explorer's token update form. Etherscan's guidelines:

- **Verify ownership** of the contract address and **publish source code**.
- **Logo:** PNG, 256x256.
- **Website** must work and describe the project. **Email** must use the project's domain.
- **Free.** Etherscan says it never asks for payment.
- **Review** takes about 3 to 5 working days.

See [add a token logo on Etherscan](/blog/add-token-logo-etherscan/).

## What makes a good token logo?

- **One clear shape** that reads at 32 pixels.
- **Two or three colors,** high contrast.
- **No small text.** The ticker is shown next to the logo anyway.
- **Original art.** Explorers reject logos that copy other brands or impersonate projects.

See the [meme coin generator guide](/blog/meme-coin-generator/) for matching a name and image.

## What should you check before launch?

1. View the logo as a 32-pixel circle on dark and light backgrounds.
2. Export a 1024 source, a 512 upload and a 256 PNG.
3. Check the file is public, not behind a login.
4. Confirm the name and symbol spelling. They lock with the logo on Solana.

![Token logo launch checklist: test at 32 px, export three sizes, keep the file public, check spelling.](/blog/img/crypto-token-logo-requirements-2.webp "Check it small before it is permanent.")

## Which file format is best?

PNG is the safest choice for explorers and most wallets, because Etherscan asks for it and it supports transparency. WebP gives smaller files with the same quality and works well for Solana metadata hosted on the web. Avoid JPG for logos with sharp edges or transparency, and avoid animated files, which many wallets show as a still frame or not at all. Keep the source as a vector or a large PNG so you can export new sizes later without blurring.

## What are the risks?

- **Locked metadata** means a bad logo stays.
- **Copyright problems** can get a token page flagged or delisted.
- **Paid "logo update" offers** are scams. Explorer updates are free.

You can lose money in crypto. This is not financial advice.

## FAQ

### What size should my token logo be?

Start from a square 1024 source. Use 256x256 PNG for Etherscan-style explorers.

### Why is my Solana token logo not showing?

The metadata link may be broken or slow, or the app uses its own list. See [token not showing in Phantom](/blog/token-not-showing-in-phantom/).

### Can I change my token logo later?

Not on DegenKit Solana tokens, because metadata is locked. EVM explorer logos can be updated by request.

## Sources

- [Etherscan: Token info submission guidelines](https://info.etherscan.com/token-update-guide)
- [Magic Eden Help: Changing SPL token images](https://help.magiceden.io/en/articles/9593038-changing-spl-token-images-in-magic-eden-app)
- [DegenKit docs: Token Creator](https://degenkit.app/docs/token-creator/)

Upload your logo and launch on the [DegenKit token generator](/launch/).
