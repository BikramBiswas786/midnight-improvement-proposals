---
MIP: unnumbered
Title: Post-quantum Hybrid Token Standard
Authors:
  - Bikram Biswas (BikramBiswas786)
Status: Draft
Category: Standards
Created: 2026-12-01
Requires: none
Replaces: none
MPS: none
License: Apache-2.0
---

<!--
 This file is part of midnight-improvement-proposals.
 Copyright (C) 2026 Midnight Foundation
 SPDX-License-Identifier: Apache-2.0
 Licensed under the Apache License, Version 2.0 (the "License");
 You may not use this file except in compliance with the License.
 You may obtain a copy of the License at

     http://www.apache.org/licenses/LICENSE-2.0

 Unless required by applicable law or agreed to in writing, software
 distributed under the License is distributed on an "AS IS" BASIS,
 WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 See the License for the specific language governing permissions and
 limitations under the License.
-->

## Abstract

The Post-quantum Hybrid Token Standard is a contract-profile fungible token. A treasury desk spends only when `threshold` distinct officers each produce both an ML-DSA-65 signature and an Ed25519 signature over the same intent. A bearer who holds a balance spends with one such hybrid key. A draw spends an allowance and the spender's nonce.

The balance rule is an AND. A balance moves only when both algorithms accept the same bytes. A classical signature alone is refused. An ML-DSA-65 signature alone is refused. The reason is `hybrid_signature`. The balance does not change.

Compact 0.36.1 on ledger 9 can verify Ed25519. Its standard library exports `ed25519Verify`, `secp256k1EcdsaVerify`, `secp256r1EcdsaVerify`, and `jubjubSchnorrVerify`. It does not export an ML-DSA-65 verifier. A one-shot Preview contract has checked one Ed25519 signature over a registry binding and stored a 32-byte commitment of an ML-DSA-65 public key. That proof does not check the ML-DSA-65 signature. This draft does not pretend that it does. The missing circuit is specified below so it can be added without changing the token rule.

This is not the token registry. It does not define a registry schema and it does not ask to merge the open registry proposal. It does not specify the unshielded or shielded UTxO profiles. It is not mainnet. It moves no tNIGHT.

## Motivation

Wallets and businesses need a token rule they can implement before the registry schema is settled. A classical signature alone is not a post-quantum spend rule. An ML-DSA-65 signature alone is not enough while Ed25519 remains the algorithm a Preview proof can check. Requiring both on the same bytes means a break of only one algorithm does not move a balance.

A word phrase of 12 or more words is not an owner and not an asset id. The Midnight account that submits a transaction stays classical. That account is not the token holder.

## Specification

### Versioning

The standard id is `qvitrn-token-1`, version `1`. The public name of this document is Post-quantum Hybrid Token Standard. A behavior change requires a new version. Superseding it requires another MIP.

### Identity

| Field | Rule |
|---|---|
| `name` | 1 to 32 visible ASCII characters, matching `/^[\x20-\x7e]{1,32}$/`, equal to its own trim |
| `ticker` | 1 to 12 characters, matching `/^[A-Z][A-Z0-9]{0,11}$/` |
| `decimals` | integer from 0 to 18 |

These are the same identity fields the registry discussion is about. This draft does not say where they are stored, and it does not set a logo. A logo is empty and is not part of the circuit binding.

### Who may spend

- Desk id is `qvitrn:desk:` plus the lowercase hex SHA-256 of the canonical encoding of `{standard, threshold, officers}`, with officer key ids sorted.
- Key id is `qvitrn:key:` plus the lowercase hex SHA-256 of the ML-DSA-65 public key.
- The treasury spends only when at least `threshold` distinct officers authorize the same intent. One officer cannot move the treasury when `threshold` is 2.
- A bearer spends with that one hybrid key.
- `draw` is signed by `spender_key_id`, who must not be `from`. The nonce is the spender's. The amount cannot exceed the allowance or the balance.

Intents are `issue`, `transfer`, `approve`, `draw`, and `burn`. The intent binds `standard`, `version`, `chain_id`, `contract`, `asset_id`, `nonce`, `created_at`, `expires_at`, `previous_state_hash`, and the amount. An expired intent, a bad nonce, a bad state hash, or an amount below 1 is rejected. The state does not change.

### Hybrid signature

The message is the ASCII domain `QVITRN-TOKEN-1` followed by a NUL byte, then the UTF-8 canonical JSON of the intent. Canonical JSON sorts object keys, uses no extra whitespace, and allows only safe integers.

Both signatures are over that message:

| Algorithm | Public key | Signature | Notes |
|---|---|---|---|
| ML-DSA-65 | 1952 bytes | 3309 bytes | context string `qvitrn-token-1` |
| Ed25519 | 32 bytes | 64 bytes | same message bytes |

Verification accepts the intent only when both checks succeed. A missing signature, a wrong length, a zeroed signature of the correct length, or a one-bit change in either signature rejects the intent. The reason is `hybrid_signature`. The balance does not change.

### Circuit the ledger still needs

The Post-quantum Hybrid Token Standard needs this Compact circuit, with the same lengths as FIPS 204 ML-DSA-65:

```
circuit mlDsa65Verify<N>(
  message: Bytes<N>,
  signature: Bytes<3309>,
  publicKey: Bytes<1952>
): Boolean;
```

The context string is `qvitrn-token-1`. The circuit returns true only when the signature verifies under ML-DSA-65. A zeroed signature and a one-bit change must return false. A witness that returns true is not this circuit. Compact 0.36.1 does not provide it, so no Preview proof can run it yet.

Until that circuit exists, applications still enforce the AND themselves. A user auditor verifies ML-DSA-65 and Ed25519 with its own code. It does not trust the library's flag.

### What a Preview proof checks today

The deployed profile is one circuit, `register`.

- It refuses a second call (`already registered`).
- It checks one Ed25519 signature over the registry binding.
- It stores `nameCommit`, `tickerCommit`, `decimalsPad`, `pqCommit`, and `binding`, each 32 bytes, and sets `checked`.
- `pqCommit` is the SHA-256 of a real ML-DSA-65 public key (1952 bytes). The circuit does not verify an ML-DSA-65 signature.

`persistentHash` is not SHA-256. The binding in the indexed state is the ledger hash, not a SHA-256 of the name.

### Preview evidence

Network: Midnight Preview. Not mainnet. No tNIGHT was moved.

| Fact | Value |
|---|---|
| Contract | `5340d6a25e57f4fc8ef2aed88d0e051f562cb80447d5e0df9eb13492b2e5f790` |
| Deploy transaction | `cb47aba2cb25b2648dadf4640ba021fcbe22739502b22882e02df36602f5683a` (block 353968) |
| Register transaction | `36ec4e1d83cdaa1ca73ea9a72adf89156124c829700e1d77397f6c10bb19b49e` (block 354018) |
| Binding | `4b4ebca828ce6ee47d440680c71f82c28f7df6892c2f19f840e41a458ec86ee7` |
| Indexed `checked` | true |
| Name, ticker, decimals | `Q-VITRN Credit`, `QVCREDIT`, 6 |
| `nameCommit` | `1c327ea445c2a01bc166eee1b3897114737d0ca6c9fef8d5f2bead0cac0eca4c` |
| `tickerCommit` | `0f143cbde27ab1f5148a39e6708018f4825189b8688d72d9900ee0badb194d01` |
| `decimalsPad` | `0100000000000000000000000000000000000000000000000000000000000006` |
| `pqCommit` | `8c3a80af6856cb232d5386c4f57812e285a51afd5900a113628bd577aacc47f5` |

The indexer at `https://indexer.preview.midnight.network/api/v4/graphql` returns that contract state. The state hex contains the binding and `pqCommit`. The recorded actions include `ContractDeploy` and `ContractCall`.

A second `register` of the same valid arguments against that indexed state fails locally with `already registered`. That second call was not submitted.

An earlier contract, `d7a49c40bbece5c0d9dbd9b973edc708d657d3ae5f3e8f2405e54f551edb89a5`, has no once-check. It is not this profile. The phrase contract `671410eb82d1d8b5207972c0f8831dda380be6b61bb287d56ff93bd040d07006` is unrelated.

Compiler for the one-shot contract: Compact 0.36.1, language 0.28.0, proof server 9.0.2. The Ed25519 proof was produced on that proof server.

A separate user, not the library, recomputed the ML-DSA-65 public key, signed a probe, and verified it. The flipped probe did not verify. SHA-256 of that public key is the `pqCommit` above, and the indexer state contains it. That shows the committed key is a live ML-DSA-65 key. It does not show that the Preview proof checked a signature.

### Conformance

An implementation passes only if all of the following hold.

1. An `issue` of amount 1 authorized by both signatures is accepted and the supply becomes 1.
2. The same intent with a valid ML-DSA-65 signature and a 64-byte zero Ed25519 signature is rejected with `hybrid_signature`. Supply stays 0.
3. The same intent with a valid Ed25519 signature and a 3309-byte zero ML-DSA-65 signature is rejected with `hybrid_signature`. Supply stays 0.
4. Flipping one bit of either otherwise valid signature is the same rejection.
5. With `threshold` 2, one officer cannot issue, even when that officer's ML-DSA-65 signature and Ed25519 signature both verify.
6. A bearer transfer signed with only one algorithm does not change either balance.

A bank, a supplier, and an external auditor ran this rule. The auditor checked every ML-DSA-65 signature and every Ed25519 signature itself. Nine checks, five refusals. One officer with both valid signatures did not issue. Two officers issued 1000000. The supplier received 40000. ML-DSA-65 alone left that balance unchanged. Ed25519 alone left it unchanged. The supplier spent 15000 only when both signatures verified. A one-bit change in either signature was refused. The auditor's replay matched.

## Rationale

AND is the hybrid. OR would accept a signature from whichever algorithm an attacker can forge. Checking only Ed25519 would ignore the post-quantum key. Checking only ML-DSA-65 would claim a verifier Compact does not have.

The registry is a later requirement. Token standards should be defined before the registry schema is frozen. This draft is the contract profile only. [PR 104](https://github.com/midnightntwrk/midnight-improvement-proposals/pull/104) remains the registry tracker. [MIP-0004](https://github.com/midnightntwrk/midnight-improvement-proposals/blob/main/mips/mip-0004-fungible-token-standard-with-utxo.md) and the native shielded and unshielded profiles are different standards. [MIP-0018](https://github.com/midnightntwrk/midnight-improvement-proposals/blob/main/mips/mip-0018-on-chain-token-metadata.md) covers on-chain metadata events and is not changed here.

## Path to Active

Active requires a Preview circuit that calls a real `mlDsa65Verify` and rejects a flipped ML-DSA-65 signature, plus a second implementation of the six conformance rules. This draft is not ready to be numbered. Editors should not assign a number until the author asks.

### Acceptance Criteria

- The six conformance rules fail closed in a second implementation.
- The Preview contract above still shows `checked` and the published binding.
- A later Preview proof rejects a bad ML-DSA-65 signature inside the circuit, not only in an application.
- PR 104 is not merged as a side effect of this draft.

### Implementation Plan

Applications enforce the hybrid check now. The ledger piece still to build is `mlDsa65Verify` as specified above. The deployed Preview circuit is evidence of the Ed25519 register and of the ML-DSA-65 public-key commitment. It is not an ML-DSA-65 signature check.

## Backwards Compatibility Assessment

No hard fork. Existing contracts are untouched. The one-shot Preview contract cannot be registered again. Nodes do not gain a new primitive until Compact ships `mlDsa65Verify`.

## Security Considerations

The on-chain register is only as strong as Ed25519. An application that skips the hybrid check can move a balance with no ML-DSA-65 signature, because the ledger does not enforce that rule yet. The conformance gate exists so that skip is detectable. Do not treat `pqCommit` as a proof that an ML-DSA-65 signature was checked.

ML-DSA-65 here is the NIST parameter set. It is not a claim of RFC 10024. The chain account remains classical.

## Implementation

No Midnight node change is proposed in this draft. The missing piece is the Compact circuit `mlDsa65Verify`. Shipping a witness that returns true would not implement it.

## Testing

Re-run the six conformance rules. Query the indexer for the contract above and require the state hex to contain the binding, the `pqCommit`, and a `ContractCall`. Confirm a second register against the indexed state fails with `already registered` without submitting it. Confirm a flipped ML-DSA-65 probe does not verify under the committed public key.

## References

- NIST FIPS 204, Module-Lattice-Based Digital Signature Standard (ML-DSA)
- RFC 8032, Edwards-Curve Digital Signature Algorithm (EdDSA)
- Preview indexer: `https://indexer.preview.midnight.network/api/v4/graphql`
- Compact toolchain 0.36.1 release notes, language 0.28.0, ledger 9
- Registry proposal, unnumbered: https://github.com/midnightntwrk/midnight-improvement-proposals/pull/104

## Acknowledgements

The priority of defining unshielded, shielded UTxO, and contract-based token standards before the registry schema is the reason this draft is limited to the contract profile.

## Copyright Waiver

All contributions submitted in this draft are licensed under the Apache License, Version 2.0.
Submission agrees to the Midnight Foundation Contributor License Agreement, including assignment of copyright in these contributions to the Foundation.
The agreement is the Foundation's current CLA. This repository has no separate CLA file; the license of the contribution is Apache-2.0, as in `LICENSE`.
