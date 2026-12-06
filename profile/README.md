# Qbitcoin

Bitcoin uses ECDSA and Schnorr signatures to authorize payments. Both rely on the secp256k1 elliptic curve. A sufficiently powerful quantum computer could recover a private key from an exposed public key and use it to forge signatures. [Bitcoin Optech on quantum resistance](https://bitcoinops.org/en/topics/quantum-resistance/)

We forked Bitcoin Core to build Qbitcoin, an independent blockchain with post-quantum transaction signatures. To spend QBIT, a wallet must sign with ML-DSA-87, as defined in NIST FIPS 204. [Qbitcoin spending rules](https://github.com/postquantumbtc/qbitcoin#spending-rules) · [NIST FIPS 204](https://csrc.nist.gov/pubs/fips/204/final)

Anyone can run a full node to verify the chain. To produce a block, an authorized miner must complete SHA-256d proof of work and sign the block. [Network rules](https://github.com/postquantumbtc/qbitcoin/blob/main/doc/qbitcoin-networks.md)

Mainnet is the live QBIT network. Aden is the public testnet for trying a node, a wallet, or an integration. [Project website](https://postquantumbtc.org/) · [Mainnet explorer](https://explorer.postquantumbtc.org/) · [Aden explorer](https://explorer.postquantumbtc.org/aden/)

## Projects

| Repository | What you can do |
| --- | --- |
| [Qbitcoin Core](https://github.com/postquantumbtc/qbitcoin) | Run a full node, verify blocks and transactions, and manage a command-line wallet. [Download Core](https://github.com/postquantumbtc/qbitcoin/releases/latest) |
| [QBIT Explorer](https://github.com/postquantumbtc/explorer) | Search indexed blocks, transactions, and addresses, or query the same data through the read-only JSON API. [API reference](https://explorer.postquantumbtc.org/api) |
| [QBIT Wallet](https://github.com/postquantumbtc/wallet) | Generate a receiving address in your browser and check its balance on Mainnet or Aden. [Open the wallet](https://wallet.postquantumbtc.org/) |
| [QBIT Web](https://github.com/postquantumbtc/web) | Run the project website and the WebSocket bridge that connects peers to Qbitcoin nodes. |
| [QBIT Swap](https://github.com/postquantumbtc/swap) | Explore how the service quotes and settles swaps between QBIT and other supported assets. |

If you're building a wallet, the integration guide walks through deriving an address from a public key, checking it against test vectors, and sending a test payment on Aden. [Wallet integration guide](https://github.com/postquantumbtc/qbitcoin/blob/main/doc/qbitcoin-integration.md)
