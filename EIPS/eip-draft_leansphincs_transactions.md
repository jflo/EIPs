---
eip: TBD
title: leanSPHINCS Transactions
description: A blob-capable EIP-4844 transaction whose sender signs with the leanSPHINCS hash-based signature
author: Justin Florentine (@jflo)
discussions-to: TBD
status: Draft
type: Standards Track
category: Core
created: 2026-12-03
requires: 1559, 2718, 2930, 4844, 7594
---

## Abstract

This EIP adds an [EIP-2718](./eip-2718.md) transaction type that is an [EIP-4844](./eip-4844.md) blob transaction signed with leanSPHINCS instead of secp256k1 ECDSA. Unlike an EIP-4844 transaction, it may carry no blobs, and a transaction without blobs may create a contract. It therefore also serves every use of an [EIP-1559](./eip-1559.md) transaction. leanSPHINCS is a stateless hash-based signature built only on Keccak-256. The transaction carries the sender's 32-byte public key and a 7,740-byte signature in place of `signature_y_parity`, `signature_r` and `signature_s`. The sender's address is the hash of the public key.

## Motivation

Every Ethereum account is protected by the secp256k1 discrete-log problem, which a large quantum computer solves. An account that has sent a transaction exposes its public key on chain. A break of the discrete-log problem therefore exposes the funds of every such account.

Proposals that address this, such as [EIP-8141](./eip-8141.md), [EIP-8197](./eip-8197.md) and [EIP-8202](./eip-8202.md), add general frameworks: new envelopes, several schemes, or account abstraction. They are the right long-term direction, but they take time to specify, implement and test.

This EIP is the smallest change that lets a user hold funds behind a signature that doesn't depend on elliptic curves:

- One fixed scheme, with no scheme identifier, negotiation or agility.
- The fields of the EIP-4844 transaction, so clients reuse its decoding, fee, blob and validation logic, and rollups can post blobs from accounts that don't depend on elliptic curves.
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

leanSPHINCS is SLH-DSA (FIPS 205) on Keccak-256, with WOTS+C as its one-time signature and a hypertree whose layers have different heights. This EIP uses the instance defined in `formal/Statement/LeanSphincs.lean` of the leanEthereum leanVM repository, at commit `1fa345a96d388d247e2ca0f110479b9ac328b4bc`:

| Parameter | Value |
|---|---|
| Hash | `Trunc_16(Keccak-256(PK.seed ‖ ADRS ‖ M))`, with `ADRS` the 32-byte FIPS 205 address |
| Digest size `n` | 16 bytes |
| FORS | `k = 24` trees of height `a = 10` |
| Hypertree | `d = 3` layers of heights 8, 8 and 10 from the bottom, so `h = 26` |
| WOTS+C | `v = 64` chains of 4 positions, digit sum `T = 128`, a 32-bit counter |
| Signature limit | 1,182,000,000 signatures per key, a little over 2^30 |
| Secret key | `SK.seed`, 32 bytes |
| Public key | `PK.seed` (16 bytes) `‖` `PK.root` (16 bytes) |
| Message | 32 bytes |
| Signature | 7,740 bytes |
| Verification | 515 Keccak-f[1600] permutations |

The construction:

- **Keys.** `PK.seed = Trunc_16(Keccak-256("leanSPHINCS" ‖ SK.seed ‖ 0))` and `SK.prf = Keccak-256("leanSPHINCS" ‖ SK.seed ‖ 1)`. `PK.root` is the root of the top tree.
- **Randomizer.** `R = PRF_msg(SK.prf, PK.seed, M')`, where `M' = 0x00 ‖ 11 ‖ "leanSPHINCS" ‖ M` is pure SLH-DSA's framing of the message `M`. Signing is deterministic.
- **Digest.** `H_msg(R, PK.seed, PK.root, M)` is two hash calls on `R ‖ PK.seed ‖ PK.root ‖ M` and a big-endian counter. As in FIPS 205 Algorithm 19, its first 34 bytes give one leaf in each of the 24 FORS trees and an index `idx < 2^26`.
- **FORS.** The FORS public key is the hash of the 24 tree roots. The bottom one-time key signs it.
- **Hypertree.** `idx` selects one one-time key on each layer. Each layer's key signs the root of the tree below it, and the top tree's root is `PK.root`.
- **WOTS+C.** The signer picks the least counter `c < 2^32` whose encoding hash, at address type 7, is a codeword with digit sum `T`.

The signature is, in order:

1. `R`, 16 bytes.
2. For each of the 24 FORS trees: the selected leaf's secret and its 10-node authentication path, 4,224 bytes in total.
3. For each hypertree layer, bottom first: the 4-byte counter, the 64 chain values and the layer's authentication path. The layers take 1,156, 1,156 and 1,188 bytes.

`leanSPHINCS.verify(public_key, message, signature)` returns true if the signature is valid. Every 32-byte string is a well-formed public key.

### Transaction

The [EIP-2718](./eip-2718.md) `TransactionType` is `LEANSPHINCS_TX_TYPE`, and the `TransactionPayload` is `rlp([chain_id, nonce, max_priority_fee_per_gas, max_fee_per_gas, gas_limit, to, value, data, access_list, max_fee_per_blob_gas, blob_versioned_hashes, public_key, signature])`.

The first eleven fields, and their encoding and meaning, are those of [EIP-4844](./eip-4844.md), except for `to`. `to` may be `nil`, encoded as an empty byte string as in EIP-1559, only if `blob_versioned_hashes` is empty. A transaction with a `nil` `to` is a contract creation, under every rule that applies to a contract-creating EIP-1559 transaction.

`public_key` is the sender's leanSPHINCS public key. `signature` is a leanSPHINCS signature by that key over `keccak256(LEANSPHINCS_TX_TYPE || rlp([chain_id, nonce, max_priority_fee_per_gas, max_fee_per_gas, gas_limit, to, value, data, access_list, max_fee_per_blob_gas, blob_versioned_hashes]))`.

The sender is `keccak256(LEANSPHINCS_SCHEME || public_key)[12:]`.

The [EIP-2718](./eip-2718.md) `ReceiptPayload` is `rlp([status, cumulative_transaction_gas_used, logs_bloom, logs])`.

### Blob transaction rules

Every rule that EIP-4844, and any later EIP, applies to transactions of type `BLOB_TX_TYPE` also applies to this type, with two exceptions: `blob_versioned_hashes` may be empty, and `to` may then be `nil`. This covers the blob gas price and limits, the versioned hash format, block validity and the `BLOBHASH` opcode.

A transaction with no blobs uses no blob gas, but `max_fee_per_blob_gas` is still checked against the blob base fee.

### Network form

On the network, the transaction takes the [EIP-7594](./eip-7594.md) form `rlp([tx_payload_body, wrapper_version, blobs, commitments, cell_proofs])` with `LEANSPHINCS_TX_TYPE` in place of `BLOB_TX_TYPE`. Nodes validate and relay it as they do a type `0x03` transaction. A transaction with no blobs has empty `blobs`, `commitments` and `cell_proofs`.

### Validity

The transaction is invalid if `public_key` is not exactly `LEANSPHINCS_PUBLIC_KEY_SIZE` bytes, `signature` is not exactly `LEANSPHINCS_SIGNATURE_SIZE` bytes, or the signature doesn't verify. Every other rule is that of an EIP-4844 transaction, except for the two exceptions above.

### Gas

The intrinsic gas is that of an EIP-1559 transaction with the same `to`, `data` and `access_list`, plus `LEANSPHINCS_VERIFY_GAS`. For a contract creation, this includes the creation and initcode costs. `public_key || signature` counts as calldata in every calldata pricing rule in force. Blob gas is charged as for an EIP-4844 transaction.

## Rationale

### EIP-4844's fields

The EIP-4844 transaction has the fields of the [EIP-1559](./eip-1559.md) transaction, plus blobs. Building on it gives leanSPHINCS accounts both ordinary transactions and blobs, with one new type. Rollup batchers are long-lived, high-value keys, and blobs are what they post, so they are among the accounts that most need a signature that doesn't depend on elliptic curves. Keeping EIP-4844's fields means the only new code is the signature check and the sender derivation. It also keeps secp256k1 out of the transaction entirely: there are no authorizations to sign.

### An empty blob list

EIP-4844 requires at least one blob. Under that rule, a leanSPHINCS account couldn't send a plain transfer or call. Allowing an empty list lets this type serve ordinary calls and transfers. Every other blob rule stays as it is.

### Contract creation only without blobs

EIP-4844 requires a non-nil `to`, so a blob transaction can't create a contract. Keeping that rule would leave a leanSPHINCS account only factory contracts for deployment. A constructor called through a factory sees the factory as `msg.sender`, which breaks the common pattern of making the deployer the owner.

This EIP allows a `nil` `to` only when the transaction carries no blobs. A transaction without blobs then behaves exactly as an EIP-1559 transaction does, contract creation included. A transaction with blobs behaves exactly as an EIP-4844 transaction does. No transaction both creates a contract and carries blobs, a combination that no existing transaction type defines.

### One network form

A transaction of this type always uses the EIP-7594 wrapper, even when it carries no blobs. Nodes then handle every transaction of this type the same way. A transaction is already over 7 kB because of its signature, so relaying it the way blob transactions are relayed is reasonable.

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

Software that recognizes blob transactions by type `0x03`, such as blob transaction pools, blob fee accounting and beacon-node blob sidecar handling, needs to recognize this type too.

A leanSPHINCS account has no secp256k1 key. It can't sign messages checked with `ecrecover`, such as [ERC-2612](./eip-2612.md) permits or [EIP-712](./eip-712.md) orders.

## Test Cases

TBD. Test vectors will be generated from the leanSPHINCS known-answer fixtures at the pinned commit.

## Security Considerations

### Signature security

leanSPHINCS is strongly unforgeable (SUF-CMA) in the random-permutation model for Keccak-f[1600]. Consider an adversary that makes at most `q` permutation calls and at most 1,182,000,000 signing requests. It forges with probability at most `(q + 2^19) · 2^-127`. This bound is the end statement `Sphincs.LeanSphincsStronglyUnforgeable` of the pinned Lean file, and it is machine-checked in Lean 4.

The scheme needs no elliptic-curve or lattice assumption. Because the signature is strongly unforgeable, a third party can't produce a second valid signature, and so can't change the transaction hash. Signing is deterministic, so an honest signer produces one signature per payload.

### Signature limit

The bound covers at most 1,182,000,000 signatures per key. Nothing enforces that limit, and a key used past it is not covered. A transaction's nonce doesn't bound it, because a signer can sign many transactions with the same nonce, and the same key may sign other messages. Wallets must count signatures and move to a new key before the limit.

### Parameter set

This EIP pins the instance at leanVM commit `1fa345a96d388d247e2ca0f110479b9ac328b4bc`. Upstream says the parameter set may still change. Moving to a later instance changes the pinned commit, and possibly `LEANSPHINCS_SIGNATURE_SIZE`, `LEANSPHINCS_VERIFY_GAS` and the test vectors.

### Denial of service

A node verifies the signature before it accepts or relays the transaction. The verification takes 515 Keccak permutations, which is comparable to the cost of ECDSA recovery. The larger transaction size uses the existing transaction-pool and gossip size limits.

### Address collisions

Addresses stay 160 bits, so the generic address-collision cost is unchanged: about 2^80 classically, and less with quantum collision search. This EIP doesn't make that worse or better.

## Copyright

Copyright and related rights waived via [CC0](../LICENSE.md).
