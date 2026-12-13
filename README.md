# ChainVault: Blockchain Wallet # Blockchain Wallet & Transactions (Java) Transactions (Java)

A blockchain built from scratch in Java with wallets, digitally signed transactions and double-spend protection.

## Business problem
Moving value between people usually depends on a trusted middleman (a bank or payment processor), which adds fees, delays and a single point of failure. Blockchains replace that trust with cryptography, but only if every transaction is verifiable and can't be spent twice.

## The problem
Implement the core of a cryptocurrency ledger:
- wallets that can send and receive value,
- transactions that only the rightful owner can authorize,
- verification that rejects tampered or double-spent transactions,
- an append-only chain of blocks that can't be changed without detection.

## The solution
- **Wallets** (`Wallet.java`) generate public and private key pairs.
- **Transactions** (`Transactions.java`) use a UTXO model: inputs reference earlier unspent outputs, and each transaction gets a unique hash ID.
- **Digital signatures:** each transaction is signed with the sender's private key and checked with their public key.
- **Verification:** inputs must be unspent and must cover the outputs, which prevents double spending.
- **Blocks** (`Block.java`) chain by hash with proof-of-work mining, so any change to history breaks the chain. `StringUtil.java` holds the hashing and signing helpers.

Based on the "Creating Your First Blockchain with Java" tutorial series by Programmer's Blockchain.

## Impact
- Shows how value can move securely without a central authority.
- The same building blocks (signatures, UTXO checks, hash-linked blocks) underpin real cryptocurrencies and audit-trail systems in supply chain and finance.

## Tech stack
Java, Java security (ECDSA, SHA-256), Bouncy Castle, GSON

## How to run
Open the project in IntelliJ IDEA (the `.iml` file is included), add the [Bouncy Castle](https://www.bouncycastle.org/) and [GSON](https://github.com/google/gson) jars as libraries, and run `src/Main.java`.
