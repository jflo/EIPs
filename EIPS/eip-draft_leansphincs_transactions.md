---
eip: TBD
title: leanSPHINCS Transactions
description: An EIP-7702-shaped transaction type whose sender signs with the leanSPHINCS hash-based signature
author: Justin Florentine (@jflo)
discussions-to: TBD
status: Draft
type: Standards Track
category: Core
created: 2026-12-03
requires: 1559, 2718, 2930, 3607, 7623, 7702
---

## Abstract

This EIP adds an [EIP-2718](./eip-2718.md) transaction type that has the same fields as the [EIP-7702](./eip-7702.md) set-code transaction, except that the sender signs with leanSPHINCS instead of secp256k1 ECDSA. leanSPHINCS is a stateless hash-based signature built only on Keccak-256. The transaction carries the sender's 32-byte public key and a 7,740-byte signature in place of `signature_y_parity`, `signature_r` and `signature_s`. The sender's address is the hash of the public key.

## Motivation

Every Ethereum account is protected by the secp256k1 discrete-log problem, which a large quantum computer solves. An account that has sent a transaction exposes its public key on chain. A break of the discrete-log problem therefore exposes the funds of every such account.

Proposals that address this, such as [EIP-8141](./eip-8141.md), [EIP-8197](./eip-8197.md) and [EIP-8202](./eip-8202.md), add general frameworks: new envelopes, several schemes, or account abstraction. They are the right long-term direction, but they take time to specify, implement and test.

This EIP is the smallest change that lets a user hold funds behind a signature that doesn't depend on elliptic curves:

- One fixed scheme, with no scheme identifier, negotiation or agility.
- The field layout of the newest transaction type, so clients reuse its decoding, fee and validation logic.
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

### Transaction payload

The transaction is `LEANSPHINCS_TX_TYPE || rlp(payload)`, where `payload` is:

```
[chain_id, nonce, max_priority_fee_per_gas, max_fee_per_gas, gas_limit,
 destination, value, data, access_list, authorization_list,
 public_key, signature]
```

The first ten fields, and their encoding and meaning, are those of [EIP-7702](./eip-7702.md). The last two replace `signature_y_parity, signature_r, signature_s`:

- `public_key`: the sender's leanSPHINCS public key, exactly `LEANSPHINCS_PUBLIC_KEY_SIZE` bytes.
- `signature`: exactly `LEANSPHINCS_SIGNATURE_SIZE` bytes.

### Signing hash

```
signing_hash = keccak256(LEANSPHINCS_TX_TYPE || rlp([
    chain_id, nonce, max_priority_fee_per_gas, max_fee_per_gas, gas_limit,
    destination, value, data, access_list, authorization_list]))
```

### Sender

```
sender = keccak256(LEANSPHINCS_SCHEME || public_key)[12:]
```

### Validity

A transaction is invalid if any of these hold:

1. `len(public_key) != LEANSPHINCS_PUBLIC_KEY_SIZE` or `len(signature) != LEANSPHINCS_SIGNATURE_SIZE`.
2. `leanSPHINCS.verify(public_key, signing_hash, signature)` is false.
3. Any rule of [EIP-7702](./eip-7702.md) for set-code transactions applies, with one exception: `authorization_list` may be empty.

The sender's nonce, balance and code are checked as for any transaction, including [EIP-3607](./eip-3607.md) as amended by EIP-7702. Each authorization in `authorization_list` is processed exactly as in EIP-7702, and keeps its secp256k1 signature.

### Gas

The intrinsic gas is the EIP-7702 intrinsic gas plus `LEANSPHINCS_VERIFY_GAS`.

`public_key || signature` counts as calldata in every calldata pricing rule in force, including [EIP-2028](./eip-2028.md) and the [EIP-7623](./eip-7623.md) floor.

### Receipt

The receipt is `rlp([status, cumulative_transaction_gas_used, logs_bloom, logs])`, as for EIP-7702.

## Rationale

### The newest type's layout

Copying the EIP-7702 layout lets clients reuse its decoder, fee handling and authorization processing, and change only the signature fields. EIP-7702 requires at least one authorization, which would force every transaction of this type to carry a secp256k1 signature. This EIP drops that requirement and keeps every other EIP-7702 rule, including the non-nil `destination`. A leanSPHINCS account deploys contracts through a factory.

### A public key field

A hash-based signature doesn't allow public-key recovery the way ECDSA does, so the transaction carries the public key. It is 32 bytes, about 0.4% of the signature.

### Address derivation

An address is a 160-bit hash of the public key, prefixed with `LEANSPHINCS_SCHEME`. No secp256k1 key is known for such an address, so a discrete-log break gives no access to it. Anyone attacking the address directly needs a Keccak-256 preimage. The prefix separates these addresses from ECDSA addresses, which hash a 64-byte key with no prefix. It also matches the scheme identifier in EIP-8288, so the same key could later sign aggregated transactions.

### Gas

Verification costs 515 Keccak permutations. `LEANSPHINCS_VERIFY_GAS` prices each one at about 30 gas, the base cost of the `KECCAK256` opcode. This constant needs benchmarks across clients before the EIP leaves Draft.

The signature is far larger than an ECDSA signature, and it costs the network what calldata costs: bandwidth and history. It is therefore priced as calldata. Under EIP-7623, a plain transfer of this type costs about 332,000 gas, against 21,000 for an ECDSA transfer. That price is the cost of a standalone hash-based signature. Aggregation, as in EIP-8288, is the way to bring it down, and is out of scope here.

### No scheme agility

A scheme identifier and a variable-length signature would make this EIP a smaller copy of EIP-8197 or EIP-8202. A single fixed scheme keeps every size and cost a constant. A later scheme gets a new type, or moves to one of those frameworks.

## Backwards Compatibility

This EIP adds a transaction type and changes no existing one.

Software that assumes every sender can be recovered from an ECDSA signature, or that reads `v`, `r`, `s` or `yParity`, needs to handle the new type. JSON-RPC methods return `publicKey` and `signature` in place of those fields.

A leanSPHINCS account has no secp256k1 key. It can't sign ECDSA messages checked with `ecrecover`, such as [EIP-2612](./eip-2612.md) permits or [EIP-712](./eip-712.md) orders, and it can't be the authority of an EIP-7702 authorization.

## Test Cases

TBD. Test vectors will be generated from the leanSPHINCS known-answer fixtures, once the parameter set is final.

## Security Considerations

### Signature security

leanSPHINCS targets strong unforgeability (SUF-CMA) at NIST category 1, based only on the security of Keccak-256. It needs no elliptic-curve or lattice assumption. Because the signature is strongly unforgeable, a third party can't produce a second valid signature, and so can't change the transaction hash. The signer can produce several valid signatures for the same payload, as with ECDSA.

### Lifetime

A key signs at most 2^30 messages before security degrades. A transaction's nonce doesn't bound this, because a signer can sign many transactions with the same nonce, and the same key may sign other messages. Wallets must count signatures and move to a new key before the limit.

### Parameter set

The upstream implementation states that its parameter set is not final. This EIP must pin an exact parameter set and reference implementation before it leaves Draft. Any change to the parameters changes `LEANSPHINCS_SIGNATURE_SIZE`, `LEANSPHINCS_VERIFY_GAS` and the test vectors.

### Authorizations

`authorization_list` entries keep their secp256k1 signatures. This EIP protects the sender's own account, but not the authorities it delegates for.

### Denial of service

A node verifies the signature before it accepts or relays the transaction. The verification takes 515 Keccak permutations, which is comparable to the cost of ECDSA recovery. The larger transaction size uses the existing transaction-pool and gossip size limits.

### Address collisions

Addresses stay 160 bits, so the generic address-collision cost is unchanged: about 2^80 classically, and less with quantum collision search. This EIP doesn't make that worse or better.

## Copyright

Copyright and related rights waived via [CC0](../LICENSE.md).
