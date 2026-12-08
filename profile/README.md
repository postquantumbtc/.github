# Qbitcoin

Bitcoin uses ECDSA and Schnorr signatures to authorize payments. Both rely on the secp256k1 elliptic curve. A sufficiently powerful quantum computer could recover a private key from an exposed public key and use it to forge signatures. [Bitcoin Optech on quantum resistance](https://bitcoinops.org/en/topics/quantum-resistance/)

We forked Bitcoin Core to build Qbitcoin, an independent blockchain with post-quantum transaction signatures. To spend QBIT, a wallet must sign with ML-DSA-87, as defined in NIST FIPS 204. [Qbitcoin spending rules](https://github.com/postquantumbtc/qbitcoin#spending-rules) · [NIST FIPS 204](https://csrc.nist.gov/pubs/fips/204/final)

Anyone can mine QBIT or run a full node. Mainnet and Aden use **Deterministic Matrix Multiplication** for proof of work starting at block 1. Full nodes recompute the winning matrix product on a CPU and check its score against the difficulty target. [Network rules](https://github.com/postquantumbtc/qbitcoin/blob/main/doc/qbitcoin-networks.md) · [Proof of Neural Work specification](https://github.com/postquantumbtc/qbitcoin/blob/main/doc/ponw.md)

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

## Donate

| Network | Donation address |
| --- | --- |
| Bitcoin (BTC) | `bc1qhwtt256845kcdxeh3hqvulmaergh98wj9qnqpj` |
| Ethereum (ETH) | `0x81f3b26ae18E9a90332B888C04dE93dBFd55b373` |
| TRON (TRX) | `TRUjKpNMrx94vKP4rR39QrdxZrPT5dMPo3` |
