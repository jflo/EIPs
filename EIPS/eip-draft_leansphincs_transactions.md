---
eip: TBD
title: leanSPHINCS Transactions
description: An EIP-1559 transaction whose sender signs with the leanSPHINCS hash-based signature
author: Justin Florentine (@jflo)
discussions-to: TBD
status: Draft
type: Standards Track
category: Core
created: 2026-12-03
requires: 1559, 2718, 2930
---

## Abstract

This EIP adds an [EIP-2718](./eip-2718.md) transaction type that is an [EIP-1559](./eip-1559.md) transaction signed with leanSPHINCS instead of secp256k1 ECDSA. leanSPHINCS is a stateless hash-based signature built only on Keccak-256. The transaction carries the sender's 32-byte public key and a 7,740-byte signature in place of `signature_y_parity`, `signature_r` and `signature_s`. The sender's address is the hash of the public key.

## Motivation

Every Ethereum account is protected by the secp256k1 discrete-log problem, which a large quantum computer solves. An account that has sent a transaction exposes its public key on chain. A break of the discrete-log problem therefore exposes the funds of every such account.

Proposals that address this, such as [EIP-8141](./eip-8141.md), [EIP-8197](./eip-8197.md) and [EIP-8202](./eip-8202.md), add general frameworks: new envelopes, several schemes, or account abstraction. They are the right long-term direction, but they take time to specify, implement and test.

This EIP is the smallest change that lets a user hold funds behind a signature that doesn't depend on elliptic curves:

- One fixed scheme, with no scheme identifier, negotiation or agility.
- The fields of the EIP-1559 transaction, so clients reuse its decoding, fee and validation logic.
- No new state, precompile or opcode.

## Specification

### Constants

| Name | Value |
|---|---|
| `LEANSPHINCS_TX_TYPE` | `0x08` |
| `LEANSPHINCS_SCHEME` | `0x10` |
| `LEANSPHINCS_PUBLIC_KEY_SIZE` | `32` |
| `LEANSPHINCS_SIGNATURE_SIZE` | `7740` |
| `LEANSPHINCS_VERIFY_GAS` | `15000` |

`LEANSPHINCS_SCHEME` is the identifier [EIP-8288](./eip-8288.md) uses for the same scheme.

### Signature scheme

leanSPHINCS is the stateless hash-based signature specified by the leanEthereum project. It follows the layout of FIPS 205 (SLH-DSA), with these parameters:

| Parameter | Value |
|---|---|
| Hash | Keccak-256, truncated to `n = 16` bytes |
| Few-time layer | FORS, 24 trees of height 10 |
| One-time layer | WOTS+C, `w = 2`, 64 chains, digit sum 128 |
| Hypertree | 3 layers of heights 8, 8 and 10 |
| Lifetime | at most 2^30 signatures per key |
| Public key | `PK.seed` (16 bytes) `||` `PK.root` (16 bytes) |
| Message | 32 bytes |
| Signature | 7,740 bytes |
| Verification | 515 Keccak-f[1600] permutations |

`leanSPHINCS.verify(public_key, message, signature)` returns true if the signature is valid. Every 32-byte string is a well-formed public key.

### Transaction

The [EIP-2718](./eip-2718.md) `TransactionType` is `LEANSPHINCS_TX_TYPE`, and the `TransactionPayload` is `rlp([chain_id, nonce, max_priority_fee_per_gas, max_fee_per_gas, gas_limit, destination, amount, data, access_list, public_key, signature])`.

The first nine fields, and their encoding and meaning, are those of [EIP-1559](./eip-1559.md), including the empty `destination` of a contract creation.

`public_key` is the sender's leanSPHINCS public key. `signature` is a leanSPHINCS signature by that key over `keccak256(LEANSPHINCS_TX_TYPE || rlp([chain_id, nonce, max_priority_fee_per_gas, max_fee_per_gas, gas_limit, destination, amount, data, access_list]))`.

The sender is `keccak256(LEANSPHINCS_SCHEME || public_key)[12:]`.

The [EIP-2718](./eip-2718.md) `ReceiptPayload` is `rlp([status, cumulative_transaction_gas_used, logs_bloom, logs])`.

### Validity

The transaction is invalid if `public_key` is not exactly `LEANSPHINCS_PUBLIC_KEY_SIZE` bytes, `signature` is not exactly `LEANSPHINCS_SIGNATURE_SIZE` bytes, or the signature doesn't verify. Every other rule is that of an EIP-1559 transaction.

### Gas

The intrinsic gas is that of an EIP-1559 transaction with the same fields, plus `LEANSPHINCS_VERIFY_GAS`. `public_key || signature` counts as calldata in every calldata pricing rule in force.

## Rationale

### EIP-1559's fields

The EIP-1559 transaction is the most widely implemented typed transaction. Keeping its fields means the only new code is the signature check and the sender derivation. It also keeps secp256k1 out of the transaction entirely: there are no authorizations to sign.

### A public key field

A hash-based signature doesn't allow public-key recovery the way ECDSA does, so the transaction carries the public key. It is 32 bytes, about 0.4% of the signature.

### Address derivation

An address is a 160-bit hash of the public key, prefixed with `LEANSPHINCS_SCHEME`. No secp256k1 key is known for such an address, so a discrete-log break gives no access to it. Anyone attacking the address directly needs a Keccak-256 preimage. The prefix separates these addresses from ECDSA addresses, which hash a 64-byte key with no prefix. It also matches the scheme identifier in EIP-8288, so the same key could later sign aggregated transactions.

### Gas

Verification costs 515 Keccak permutations. `LEANSPHINCS_VERIFY_GAS` prices each one at about 30 gas, the base cost of the `KECCAK256` opcode. This constant needs benchmarks across clients before the EIP leaves Draft.

The signature is far larger than an ECDSA signature, and it costs the network what calldata costs: bandwidth and history. It is therefore priced as calldata. Under the calldata floor of [EIP-7623](./eip-7623.md), a plain transfer of this type costs about 332,000 gas, against 21,000 for an ECDSA transfer. That price is the cost of a standalone hash-based signature. Aggregation, as in EIP-8288, is the way to bring it down, and is out of scope here.

### No scheme agility

A scheme identifier and a variable-length signature would make this EIP a smaller copy of EIP-8197 or EIP-8202. A single fixed scheme keeps every size and cost a constant. A later scheme gets a new type, or moves to one of those frameworks.

## Backwards Compatibility

This EIP adds a transaction type and changes no existing one.

Software that assumes every sender can be recovered from an ECDSA signature, or that reads `v`, `r`, `s` or `yParity`, needs to handle the new type. JSON-RPC methods return `publicKey` and `signature` in place of those fields.

A leanSPHINCS account has no secp256k1 key. It can't sign messages checked with `ecrecover`, such as [EIP-2612](./eip-2612.md) permits or [EIP-712](./eip-712.md) orders.

## Test Cases

TBD. Test vectors will be generated from the leanSPHINCS known-answer fixtures, once the parameter set is final.

## Security Considerations

### Signature security

leanSPHINCS targets strong unforgeability (SUF-CMA) at NIST category 1, based only on the security of Keccak-256. It needs no elliptic-curve or lattice assumption. Because the signature is strongly unforgeable, a third party can't produce a second valid signature, and so can't change the transaction hash. The signer can produce several valid signatures for the same payload, as with ECDSA.

### Lifetime

A key signs at most 2^30 messages before security degrades. A transaction's nonce doesn't bound this, because a signer can sign many transactions with the same nonce, and the same key may sign other messages. Wallets must count signatures and move to a new key before the limit.

### Parameter set

The upstream implementation states that its parameter set is not final. This EIP must pin an exact parameter set and reference implementation before it leaves Draft. Any change to the parameters changes `LEANSPHINCS_SIGNATURE_SIZE`, `LEANSPHINCS_VERIFY_GAS` and the test vectors.

### Denial of service

A node verifies the signature before it accepts or relays the transaction. The verification takes 515 Keccak permutations, which is comparable to the cost of ECDSA recovery. The larger transaction size uses the existing transaction-pool and gossip size limits.

### Address collisions

Addresses stay 160 bits, so the generic address-collision cost is unchanged: about 2^80 classically, and less with quantum collision search. This EIP doesn't make that worse or better.

## Copyright

Copyright and related rights waived via [CC0](../LICENSE.md).
