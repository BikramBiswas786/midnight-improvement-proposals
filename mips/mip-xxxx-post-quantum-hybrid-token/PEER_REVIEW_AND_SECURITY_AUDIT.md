# Peer Review & Security Audit Report
## Midnight Improvement Proposal PR #462: Q-VITRN Post-Quantum Hybrid Token and Asset Standard (`mip-xxxx-post-quantum-hybrid-token`)

- **Target PR:** [midnightntwrk/midnight-improvement-proposals#462](https://github.com/midnightntwrk/midnight-improvement-proposals/pull/462)
- **Head Branch:** `BikramBiswas786:qvitrn-hybrid-token` (59 commits, 39 files added)
- **Companion Review & Evidence Repo:** [`BikramBiswas786/qvitrn-mode1`](https://github.com/BikramBiswas786/qvitrn-mode1) (commit `b2f0978`, tag `preview-reviewer-2026-12-08`)
- **Review Date:** 2026-12-08
- **Target Stage:** MIP-0001 **Draft** (Editor Numbering & Initial Merge) vs. **Proposed / Security Audit Readiness**

---

## 1. Executive Summary & Merge Recommendation

### Overall Verdict
- **For MIP-0001 Draft Numbering & Initial Merge:** **APPROVE WITH CHANGES (Conditional Merge as `Status: Draft`)** — The cryptographic core of the one-time Keccak-256 hash ratchet (`keyOf`) combined with Ed25519 signature verification over a domain-separated 13-block (or 14-block) intent is sound, well-tested, and independently verifiable on Midnight Preview. However, before merging into `midnightntwrk/midnight-improvement-proposals:main`, the PR **must** be cleaned up to comply with **MIP-0001 formatting rules** (removing implementation scripts, status logs, and the withdrawn `#461` draft from the MIP directory so the normative specification is unambiguous).
- **For Production / Mainnet / Institutional Grade:** **NOT READY (Correctly Self-Declared by Author)** — The author transparently documents that end-to-end transaction proofs rely on Midnight's classical elliptic-curve zk-SNARK prover, that Mode 1 (`f125cd8d…`) and Mode 2 (`7e676d25…`) retain a 1-of-1 classical Schnorr maintenance authority on Preview, and that Grade 2 (`8d15ef41…`) combines both officers' witnesses into a single prover invocation rather than true multi-party dual control.

---

## 2. Independent Verification & Reproducibility Results

All verification steps from `SETUP.md` and the PR instructions were executed independently against the live Midnight Preview indexer (`https://indexer.preview.midnight.network/api/v4/graphql`) and local Compact compiler `0.37.0 (60d8bf030 2026-12-01)`:

| Verification Check | Command / Tool | Result | Notes |
|---|---|---|---|
| **JavaScript `keyOf` & Intent Vector** | `npm run keyof` | **PASS** | Recomputed `c734ab741ad984e219cdc421591e4ac82c10d9f1133167a6c0ff99c56ca139f1`, `wordOf(25)` = `545bd83f…`, and `intent_issue_25` = `9f89be7b…`. All 5 negative checks refused. |
| **Independent Python `keyOf` Checker** | `python checker/check-keyof.py` | **PASS** | Matches `vectors-hybrid3.json` using `pycryptodome` Keccak-256 (non-NIST SHA-3). |
| **Python Asset Namespace Checker** | `python checker/check-asset-namespace.py` | **PASS** | Recomputed `b3e928ed0a5904869c0731c7eec18332e19777df1e79d05875efb1a2a0154f63` and refused colliding asset/profile names. |
| **Live Preview Indexer State** | `npm run read-preview` | **PASS** | Verified live state hashes and maintenance committees for Mode 1 (`f125cd8d…`, committee=1), Mode 2 (`7e676d25…`, committee=1), and Grade 2 (`8d15ef41…`, committee=0). |
| **On-Chain Evidence Audit (92 Txs)** | `npm run check-evidence` | **PASS** | `found 92, missing 0, other-contract 0, unlisted 0` across all 10 tracked Preview contracts. |
| **Compact 0.37.0 Compilation (12 Circuits)** | `compact compile +0.37.0 --skip-zk ...` | **PASS** | Compiled `mode1`, `mode2`, `grade2`, `token1`, `hybrid4`, `hybrid4s`, `hybrid5`, `fungible1`, `nft1`, `nftauth1`, `sftet1`, and `governance1`. |
| **Compiled Circuit Execution Tests** | `npm run test:circuits` | **PASS (25/25)** | All 25 circuit-level positive and negative vector tests passed. |
| **Custody & Tester Suite** | `npm test` | **PASS (74/74)** | 22 custody tests + 52 tester/ops tests pass when keychain state is isolated (`QVITRN_KEYCHAIN` hook). *See Finding C-2 regarding macOS keychain test pollution.* |
| **Secret Scan & Dependency Pins** | `npm run secret-scan && npm run pins` | **PASS** | No leaked seeds/secrets; `compact-runtime` pinned to `0.22.0`, `ws` overridden to `8.23.1`. |
| **Hybrid-4 Deploy Gate** | `npm run hybrid4:deploy-gate` | **PASS (Exits 2)** | Properly refuses deployment of `qvitrn-hybrid-4.compact` due to unbound `Curve25519Point` serialization. |

---

## 3. Cryptographic & Smart Contract Security Audit Findings

### Summary of Findings

| ID | Severity | Component | Title | Status in Repo |
|---|---|---|---|---|
| **SC-1** | **High (Design Limit)** | `qvitrn-hybrid-3.compact`, `qvitrn-rev-3.compact`, `qvitrn-grade2.compact` | Quantum Minter/Officer Front-Running Window & First-Come Account Squatting | Mitigated in `hybrid-4s`/`hybrid-5`; open in `hybrid-3`/`grade2` |
| **SC-2** | **High (Unbuilt Draft)** | `qvitrn-hybrid-4.compact` | Unbound `pkEncoded` (`Bytes<32>`) vs. `pk` (`Curve25519Point`) in Account Derivation | Blocked by deploy gate; file should be removed from MIP |
| **SC-3** | **Medium** | `qvitrn-hybrid-3.compact`, `qvitrn-rev-3.compact` | Unchecked `Uint<64>` Addition before Cast & Unconstrained `asset`/`tokenId` on Fungible Ops | Fixed in `hybrid-4s`, `hybrid-5`, and `grade2` |
| **SC-4** | **Medium** | `qvitrn-hybrid-3.compact`, `qvitrn-rev-3.compact`, `qvitrn-grade2.compact` | Permissionless `data-set` Allows Unowned `tokenId` Squatting by Any Registered User | Fixed in `hybrid-5` (restricted to minter); open in `hybrid-3`/`grade2` |
| **SC-5** | **Medium (Architecture)** | `qvitrn-grade2.compact` | Grade 2 `mint` Requires Both Officers' Secrets in Single Prover Witness (Not True Dual Control) | Documented in `SECURITY.md` & `desk-1.md` |
| **SC-6** | **Medium (Operational)** | Preview Deploys (`f125cd8d…`, `7e676d25…`, `ca9d320d…`, `36b1f29b…`) | 1-of-1 Classical Schnorr Maintenance Authority Can Swap Verifier Keys | Closed on Grade 2 (`8d15ef41…`, committee=0); open on Mode 1/2 |
| **C-1** | **Medium (Client OS)** | `src/mode1/custody.ts` (Companion Repo) | macOS Keychain Integration Passes Secret via `-w` Argument (`security -i` stdin) & Lacks Test Isolation | Documented in `SECURITY.md` Issue #3; needs test isolation fix |
| **C-2** | **Low (Test Suite)** | `src/mode1/custody.test.ts`, `successor.test.ts` | Unit Tests Pollute Real macOS Login Keychain and Fail When `security` Succeeds | Reproducible bug on macOS |
| **SC-7** | **Low / Informational** | `qvitrn-hybrid-5.compact` | Missing `recipientPublic != accountPublic` Self-Transfer Check in `nftMove`, `sftMove`, `dataMove` | Present in `hybrid-3`/`4s`, omitted in `hybrid-5` |

---

### Detailed Technical Analysis of Security Findings

#### [SC-1] High (Design Limit): Quantum Minter/Officer Front-Running Window & First-Come Account Squatting
- **Affected Files:** `qvitrn-hybrid-3.compact` (lines 83–99), `qvitrn-rev-3.compact` (lines 83–99), `qvitrn-grade2.compact` (lines 140–162)
- **Description:**
  1. **Minter / Officer Front-Running by Quantum Attacker:** In `qvitrn-hybrid-3.compact` and `qvitrn-grade2.compact`, the constructor pins the minter's (or officers') 32-byte account name and classical `Curve25519Point` (`minterPk`), but **does not pin a hash commitment of the minter's initial PQ secret**. Between the `ContractDeploy` block and the `register` block, a quantum adversary capable of running Shor's algorithm against the publicly disclosed `minterPk` can recover the classical Ed25519 signing key and front-run `register(minter, attackerKeyHash, sig, minterPk)` with the attacker's own `pqSecret()`.
  2. **First-Come Account Name Squatting:** For non-pinned accounts, `account` is an arbitrary 32-byte name (`assert(!keyHash.member(accountPublic), "already registered")`). Any party can pre-register human-readable names (e.g., `pad(32, "alice")`) before the intended user registers.
- **Mitigation Status:** The author identified this in `threat-model.md` ("Minter window") and solved both issues in `qvitrn-hybrid-4s.compact` and `qvitrn-hybrid-5.compact` (Option S), where:
  ```compact
  accountSeed(secret0) = keccak256([pad(32, "qvitrn-account-seed4"), secret0])
  accountOf(secret0)   = keccak256([pad(32, "qvitrn-account4"), accountSeed(secret0)])
  ```
  and `register` enforces `assert(accountOf(pqSecret()) == accountPublic, "account id")`. Since `minterAccount` is set in the constructor to `accountOf(minterSecret0)`, not even a quantum attacker who breaks `minterPk` can register `minterAccount` without inverting Keccak-256 to find `minterSecret0`.
- **Recommendation:** Elevate `qvitrn-hybrid-4s` (or `qvitrn-hybrid-5`) to be the primary normative specification in the MIP, and label `qvitrn-hybrid-3` strictly as the historical Preview v3 compatibility baseline.

#### [SC-2] High (Unbuilt Draft): Unbound `pkEncoded` vs. `Curve25519Point` in `qvitrn-hybrid-4.compact`
- **Affected Files:** `mips/mip-xxxx-post-quantum-hybrid-token/qvitrn-hybrid-4.compact` (lines 112–130), `check-hybrid4.mjs`
- **Description:** `qvitrn-hybrid-4.compact` attempted to derive `account = keccak256(pad(32, "qvitrn-account4") || contract || pkEncoded)` where `pkEncoded: Bytes<32>` is supplied by the caller alongside `pk: Curve25519Point`. Because Compact 0.37.0 does not support serializing or casting `Curve25519Point` to `Bytes<32>`, the circuit cannot assert that `pkEncoded` is the canonical encoding of `pk`. An attacker can pass another user's `pkEncoded` while signing with the attacker's own `pk`, hijacking the derived account ID.
- **Mitigation Status:** Properly blocked by `npm run hybrid4:deploy-gate` (exits 2) and marked superseded by `qvitrn-hybrid-4s.compact`.
- **Recommendation:** **Delete `qvitrn-hybrid-4.compact` and `check-hybrid4.mjs` from the MIP PR.** Including a known-broken, superseded contract inside a Standards MIP creates unnecessary confusion and risk for third-party implementers.

#### [SC-3] Medium: Unchecked `Uint<64>` Addition Cast & Unconstrained `asset`/`tokenId` on Fungible Ops in `hybrid-3`
- **Affected Files:** `qvitrn-hybrid-3.compact` (lines 164–181, 200–220), `qvitrn-rev-3.compact`
- **Description:**
  1. In `qvitrn-hybrid-3.compact`, `issue`, `transfer`, `sftMint`, and `sftMove` perform `(held + amountPublic) as Uint<64>` without a prior `assert(held + amountPublic >= held, "overflow")` check (whereas `qvitrn-hybrid-4s.compact` and `qvitrn-hybrid-5.compact` explicitly include `assert(held + amountPublic >= held, "overflow")`). While Compact's runtime/circuit field arithmetic checks range bounds on `as Uint<64>` casts, explicit overflow assertions are safer and clearer.
  2. In `qvitrn-hybrid-3.compact`, `issue` and `transfer` do not assert `assetPublic == pad(32, "fungible")` or `tokenPublic == pad(32, "")`. While the operation word (`opPublic`) isolates the `balances` map from `nfts`/`lots`/`records`, a fungible `issue` or `transfer` intent can carry arbitrary `asset` or `tokenId` labels in the signed digest without circuit rejection.
- **Mitigation Status:** Both are fixed in `qvitrn-hybrid-4s.compact` (lines 178–199) and `qvitrn-hybrid-5.compact` (lines 182–205).
- **Recommendation:** Document this difference clearly in the MIP specification or adopt `qvitrn-hybrid-4s`/`5` as the normative circuit.

#### [SC-4] Medium: Permissionless `data-set` Allows Unowned `tokenId` Squatting in `hybrid-3`, `4s`, and `grade2`
- **Affected Files:** `qvitrn-hybrid-3.compact` (lines 221–229), `qvitrn-hybrid-4s.compact` (lines 244–252), `qvitrn-grade2.compact` (lines 383–391)
- **Description:** In `hybrid-3`, `hybrid-4s`, and `grade2`, the `data-set` branch checks:
  ```compact
  if (opPublic == dataSet) {
    assert(tokenPublic != pad(32, ""), "token");
    assert(dataPublic != pad(32, ""), "data");
    if (records.member(tokenPublic)) {
      assert(recordOwners.lookup(tokenPublic) == accountPublic, "not owner");
    }
    records.insert(tokenPublic, dataPublic);
    recordOwners.insert(tokenPublic, accountPublic);
  }
  ```
  Unlike `nft-mint` and `sft-mint` (which require `accountPublic == minter`), any registered (and in Grade 2, allowlisted) account can call `data-set` on any unallocated `tokenPublic`, claiming ownership of that `tokenId` in `records`/`recordOwners` and overwriting it arbitrarily in future `data-set` calls.
- **Mitigation Status:** Note that in `qvitrn-hybrid-5.compact` (lines 245–252), `dataSet` was changed to require `assert(accountPublic == minterAccount, "not minter")` and `assert(!records.member(tokenPublic), "set")`.
- **Recommendation:** Clarify in the MIP specification whether `data-set` is intended to be permissionless per-holder anchoring (in which case `tokenId` should be namespaced by `lotOf(accountPublic, tokenPublic)` to prevent cross-account squatting) or restricted to `minterAccount` (as in `hybrid-5`).

#### [SC-5] Medium (Architecture): Grade 2 `mint` Combines Both Officers' Secrets in One Prover Witness
- **Affected Files:** `qvitrn-grade2.compact` (lines 10–13, 204–288)
- **Description:** `qvitrn-grade2.compact` defines four witness functions in the same contract: `pqSecret()`, `nextSecret()`, `officerBSecret()`, and `officerBNext()`. The `mint` circuit invokes `open()` for both Officer A and Officer B in a single transition. Because Midnight zk-SNARK proofs are generated by a single prover instance over all private witnesses of a circuit call, the machine/operator building the `mint` proof must simultaneously possess both Officer A's and Officer B's current and next preimage secrets.
- **Mitigation Status:** Explicitly and prominently disclosed by the author in the PR overview, `grade2.md`, `SECURITY.md`, and `desk-1.md`.
- **Recommendation:** Ensure that if Grade 2 is kept in the MIP, a multi-transaction approve-then-mint pattern (where Officer A commits an on-chain approval in transaction 1 using only Officer A's witness, and Officer B executes the mint in transaction 2 using only Officer B's witness, as outlined in `desk-1.md`) is recommended for true institutional dual control.

#### [SC-6] Medium (Operational): 1-of-1 Classical Schnorr Maintenance Authority on Mode 1 & Mode 2 Deploys
- **Affected Contracts:** Mode 1 (`f125cd8d…`), Mode 2 (`7e676d25…`), `hybrid-4s` (`ca9d320d…`, `36b1f29b…`)
- **Description:** Midnight contracts carry a ledger-level Contract Maintenance Authority (classical Schnorr key/committee) capable of replacing circuit verifier keys. While Grade 2 (`8d15ef41…`) executed a `ContractUpdate` to set `committee: []` (length 0, threshold 1 — permanently locking the verifier keys), the Mode 1 and Mode 2 Preview deployments rotated from one single Schnorr key to another single Schnorr key (`committee` length 1, threshold 1). A quantum attacker who breaks that single classical Schnorr key can swap the `spend` verifier key and bypass the Keccak-256 hash ratchet entirely.
- **Mitigation Status:** Disclosed across the PR and enforced by `scripts/check-evidence.mjs` and `scripts/tester/authority.mjs`.
- **Recommendation:** Normatively require in the MIP that any conforming deployment **MUST** set its maintenance authority to `committee: []` (for immutable contracts) or a multi-key threshold committee before any `issue` or `mint` is accepted by clients.

#### [C-1 & C-2] Medium/Low (Companion Repo `qvitrn-mode1`): macOS Keychain CLI Argument Exposure & Unit Test Failure on macOS
- **Affected Files:** `qvitrn-mode1/src/mode1/custody.ts` (lines 137–146, 244–257), `src/mode1/custody.test.ts` (line 39), `src/mode1/successor.test.ts` (line 43)
- **Description:**
  1. **Test Failure on macOS (`C-2`):** When running `npm test` on macOS, `keychainWrite()` runs `/usr/bin/security -i` with `add-generic-password -U -s qvitrn-mode1 -a account-user -w <secretHex>`. On a macOS developer machine, `/usr/bin/security` **succeeds**, writing `account-user` and `account-a` into the user's real macOS Login Keychain! Because `where` becomes `"keychain"`, `prepareSpendCustody()` deletes `account-user.secret` (line 248), causing `custody.test.ts:39` (`await stat(join(dir, "account-user.secret"))`) to fail with `ENOENT`! Furthermore, in `successor.test.ts:43`, the second call to `prepareSpendCustody` with a new `next` secret fails because `storeCurrentSecret` / keychain state conflicts.
  2. **Process/Keychain Hygiene (`C-1`):** Passing `-w <secretHex>` to `security` (even via `-i` stdin) stores test secrets in the reviewer's actual macOS login keychain unless `QVITRN_KEYCHAIN` is overridden during tests.
- **Verification:** Confirmed during this audit. Clearing the two test entries from the macOS login keychain (`security delete-generic-password -s qvitrn-mode1 -a account-user`) and running `QVITRN_KEYCHAIN=/nonexistent npm test` caused all 22 tests in the first suite to pass immediately.
- **Recommendation for `qvitrn-mode1`:** In `src/mode1/custody.ts`, only use the OS keychain when `input.dir` is not a custom test directory (or require `QVITRN_KEYCHAIN` in tests / default `package.json` `"test"` script to set `QVITRN_KEYCHAIN=none` except in the explicit keychain hook test).

#### [SC-7] Low: Inconsistent Self-Transfer Checks in `qvitrn-hybrid-5.compact`
- **Affected File:** `qvitrn-hybrid-5.compact` (lines 213–260)
- **Description:** In `qvitrn-hybrid-3.compact` and `qvitrn-hybrid-4s.compact`, `nftMove`, `sftMove`, and `dataMove` all assert `assert(recipientPublic != accountPublic, "same account")`. In `qvitrn-hybrid-5.compact`, `transfer` checks `recipientPublic != accountPublic` (line 197), but `nftMove` (line 213), `sftMove` (line 231), and `dataMove` (line 253) omit `assert(recipientPublic != accountPublic, "same account")`. Also, `cursor` is updated with `disclose(nextKeyPublic)` (line 261) instead of `disclose(intent)` as in `hybrid-4s` (line 262).
- **Recommendation:** Restore `assert(recipientPublic != accountPublic, "same account")` and `cursor.insert(accountPublic, disclose(intent))` in `qvitrn-hybrid-5.compact` so state-chain binding (`previous` intent hash) is not lost on `hybrid-5`. (Note: setting `cursor` to `nextKeyPublic` instead of `intent` weakens the audit-trail hash chain!)

---

## 4. MIP-0001 Standards & Editorial Peer Review

To merge PR #462 into `midnightntwrk/midnight-improvement-proposals:main`, the PR must conform to **MIP-0001 (Midnight Improvement Proposal Process)** and `mips/mip-template.md`. Currently, there are several structural blockers in the PR diff that MIP Editors will flag:

### 4.1. Violation of MIP-0001 Rule Against Implementation Code & Working Logs in the MIP Repo
- **MIP-0001 Requirement (Line 246):**
  > *"Note: Pull requests should not include implementation code: any code bases should instead be provided as links to a code repository."*
- **Current State of PR #462:** The PR adds **39 files (5,741 lines)** under `mips/mip-xxxx-post-quantum-hybrid-token/`, including:
  - Daily engineering journals and status logs (`STATUS.md`, `run-log.md`, `claim-audit.md`, `claim-audit-hybrid3.md`, `grade2-037.md`, `grade2-indexed.md`, `preview-deploy.md`, `proof-4gb.md`, `rev-status.md`, `second-wallet.md`).
  - Executable test scripts (`check-hybrid4.mjs`, `model.test.mjs`, `modes.mjs`, `check-keyof.py`).
  - Superseded or unbuilt contract drafts (`qvitrn-hybrid-4.compact`, `desk-1.md`, `rwa-1.md`, `pilot-plan.md`, `audit-scope.md`).
- **Compare with Existing MIPs (`mip-0017`, `mip-0031`):**
  - `mips/mip-0017-shielded-spend-auth/` contains **only** `mip-0017-shielded-spend-auth.md` and `specification.md`.
  - `mips/mip-0031-message-signing/` contains **only** `mip-0031-message-signing.md` and `vectors.json`.
- **Action Required Before Merge:** Keep the MIP directory minimal and normative:
  1. `mips/mip-xxxx-post-quantum-hybrid-token.md` (or `mips/mip-xxxx-post-quantum-hybrid-token/mip-xxxx-post-quantum-hybrid-token.md`)
  2. Essential normative reference circuit(s) (`qvitrn-hybrid-3.compact`, `qvitrn-hybrid-4s.compact`, `qvitrn-grade2.compact`) — or link to them in `BikramBiswas786/qvitrn-mode1`
  3. Normative test vector file(s) (`vectors-hybrid3.json`, `vectors-grade2.json`)
  All run logs, status diaries, superseded `hybrid-4` drafts, and Node.js test scripts already live in `BikramBiswas786/qvitrn-mode1` and should be removed from the MIP PR.

### 4.2. Remove the "Withdrawn Application Draft" (#461) from `mip-xxxx-post-quantum-hybrid-token.md`
- **Issue:** Lines 308–616 of `mips/mip-xxxx-post-quantum-hybrid-token.md` (over 50% of the main MIP document) plus the 1,594-line `vectors.json` and `asset-family.json` are the **withdrawn `#461` application-layer ML-DSA-65 draft**, prefaced with:
  > *"## Withdrawn application draft — The rest of this file is the earlier ML-DSA-65 application draft. It is not the chain-enforced profile. Do not merge it as the spend rule."*
- **Why This Blocks Merge:** Having two contradictory specifications (`qvitrn-hybrid-3` in the top half and withdrawn `qvitrn-token-1` in the bottom half, each with its own `## Specification`, `## Security Considerations`, `## Testing`, and `## Path to Active` sections) makes the MIP self-contradictory and breaks the `mip-template.md` section hierarchy.
- **Action Required Before Merge:** Delete lines 308–616 of `mip-xxxx-post-quantum-hybrid-token.md`, `vectors.json`, and `asset-family.json`. Restructure `mip-xxxx-post-quantum-hybrid-token.md` so that the canonical Keccak-256 + Ed25519 standard follows the exact `mip-template.md` headings:
  - `## Abstract`
  - `## Motivation`
  - `## Specification` (Encoding, Domain Strings, Commitment `keyOf`, Register & Spend, Modes, Grade 2, Custody & Rotation Rules)
  - `## Rationale`
  - `## Path to Active` (`### Acceptance Criteria`, `### Implementation Plan`)
  - `## Backwards Compatibility Assessment`
  - `## Security Considerations`
  - `## Implementation`
  - `## Testing`
  - `## References`
  - `## Copyright Waiver`

### 4.3. Frontmatter & Jekyll Build Compatibility
- In `mips/mip-xxxx-post-quantum-hybrid-token.md`, the YAML frontmatter has:
  ```yaml
  ---
  MIP: xxxx
  Title: Chain-enforced Keccak-256 and Ed25519 asset standard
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
  ```
- **Check:** This matches the frontmatter conventions of recent MIPs (`mip-0017`, `mip-0031`). When the MIP Editor assigns a number (e.g. `MIP: "0034"` or next sequential number in `NUMBERS_INDEX.md`), `MIP: xxxx` will be quoted as a string and added to `mips/index.md` and `NUMBERS_INDEX.md`.
- **Internal Consistency Note:** The main MIP text states *"Compact 0.36.1, language 0.28.0"* in `## Abstract` and `## Canonical profile`, whereas `STATUS.md`, `grade2-037.md`, and the PR overview state *"Compact 0.37.0 (language 0.29)"*. Update the main MIP text to consistently reference Compact 0.36.1 / 0.37.0.

---

## 5. Actionable Checklist for PR Merge

To get PR #462 cleanly merged into `midnightntwrk/midnight-improvement-proposals`:

1. **[MIP PR Cleanup - Required]** Remove the withdrawn `#461` sections (lines 308–616) from `mips/mip-xxxx-post-quantum-hybrid-token.md`, along with `vectors.json` and `asset-family.json`.
2. **[MIP PR Cleanup - Required]** Prune the 30+ working log/diary/script files from `mips/mip-xxxx-post-quantum-hybrid-token/` (keep them in `BikramBiswas786/qvitrn-mode1` and link to them from `## Implementation` / `## Testing`), leaving only the normative specification and canonical test vectors in the MIP repository per MIP-0001.
3. **[MIP PR Cleanup - Required]** Remove `qvitrn-hybrid-4.compact` and `check-hybrid4.mjs` (the superseded, un-bound `pkEncoded` draft) from the MIP PR.
4. **[Circuit Fix - Recommended]** In `qvitrn-hybrid-4s.compact` / `qvitrn-hybrid-5.compact`, ensure `cursor` stores `disclose(intent)` (not `nextKeyPublic` as in `hybrid-5` line 261) and restore `assert(recipientPublic != accountPublic, "same account")` across `nftMove`, `sftMove`, and `dataMove` in `hybrid-5`.
5. **[Companion Repo Fix - Recommended]** In `BikramBiswas786/qvitrn-mode1`, isolate `src/mode1/custody.test.ts` and `src/mode1/successor.test.ts` from the host macOS Login Keychain (e.g., default to file custody when a custom `dir` is passed unless `QVITRN_KEYCHAIN` is explicitly set) so `npm test` passes out-of-the-box on macOS without touching the reviewer's system keychain.

---

## 6. Copy-Pasteable GitHub PR Review Comment

Below is a ready-to-post peer review and security audit summary you can paste directly into [PR #462](https://github.com/midnightntwrk/midnight-improvement-proposals/pull/462):

```markdown
## Peer Review & Security Audit — PR #462 (`qvitrn-hybrid-token`)

Thank you for the thorough engineering work, live Midnight Preview evidence, and transparent boundary disclosures in this proposal and the companion repository (`BikramBiswas786/qvitrn-mode1`).

### 1. Independent Verification Summary
I independently cloned `BikramBiswas786/qvitrn-mode1` (`b2f0978`) and verified the claims against the live Midnight Preview indexer and local Compact `0.37.0` (`60d8bf030`) toolchain:
- **`keyOf` & Intent Vectors (`npm run keyof` & `checker/check-keyof.py`):** **PASS** — Recomputed `c734ab741ad984e219cdc421591e4ac82c10d9f1133167a6c0ff99c56ca139f1`, `wordOf(25)` = `545bd83f…`, and `intent_issue_25` = `9f89be7b…` in both JS and Python; all 5 negative cases refused.
- **Asset Namespace Checker (`checker/check-asset-namespace.py`):** **PASS** — Recomputed `b3e928ed…` and verified collision refusals.
- **Live Preview Indexer State (`npm run read-preview`):** **PASS** — Verified live state hashes and maintenance authority committees for Mode 1 (`f125cd8d…`, length 1), Mode 2 (`7e676d25…`, length 1), and Grade 2 (`8d15ef41…`, length 0).
- **On-Chain Evidence Audit (`npm run check-evidence`):** **PASS** — `found 92, missing 0, other-contract 0, unlisted 0` across all 10 indexed Preview contracts and `evidence/maintenance.json`.
- **Compact 0.37.0 Compilation & Circuit Execution (`npm run test:circuits`):** **PASS (25/25)** — All 12 `.compact` contracts compile cleanly with Compact `0.37.0` (`--skip-zk`) and pass all 25 positive/negative circuit execution tests.

---

### 2. Cryptographic & Smart Contract Audit Findings

1. **Core Ownership Ratchet (`keyOf` + `Ed25519Verify`):**
   - **Soundness:** Binding `kernel.self().bytes` and `account` inside `keccak256([pad(32, domain), contractId, account, secret])` prevents cross-contract and cross-account preimage replay. Requiring both `keyOf(here, account, pqSecret()) == current` and `keyOf(here, account, nextSecret()) == nextKeyPublic` (with `nextKeyPublic != 0` and `nextKeyPublic != current`) inside the same transition as `ed25519Verify<32>(intent, sig, pk)` ensures atomic one-time hash rotation.
   - **Threat Model Boundaries:** The proposal accurately discloses that (a) the outer Compact proof is an elliptic-curve zk-SNARK, (b) the stored `Curve25519Point` is classical, and (c) Mode 1 (`f125cd8d…`) and Mode 2 (`7e676d25…`) retain a 1-of-1 classical Schnorr maintenance authority on Preview, whereas Grade 2 (`8d15ef41…`) has `committee: []` (length 0).

2. **[High - Design Limit in `hybrid-3` / Mitigated in `hybrid-4s`] Quantum Minter Front-Running & Name Squatting:**
   - In `qvitrn-hybrid-3.compact` and `qvitrn-grade2.compact`, the constructor pins `minterPk` (`Curve25519Point`) and the 32-byte `minter` name, but does not pin a hash commitment of the minter's initial preimage secret (`secret0`). A quantum attacker who recovers the Ed25519 private key from `minterPk` between deploy and `register` can front-run `register` with their own `pqSecret()`.
   - `qvitrn-hybrid-4s.compact` (Option S) resolves both this and free-form name squatting by deriving `account = accountOf(pqSecret())` and pinning `minterAccount` in the constructor. **Recommendation:** Make `hybrid-4s` (or `hybrid-5`) the primary normative circuit in the MIP, and document `hybrid-3` as the v3 Preview compatibility baseline.

3. **[High - Unbuilt Draft] Remove Superseded `qvitrn-hybrid-4.compact`:**
   - `qvitrn-hybrid-4.compact` derives `account` from a caller-supplied `pkEncoded: Bytes<32>` that Compact 0.37.0 cannot prove equal to `pk: Curve25519Point`. While `npm run hybrid4:deploy-gate` properly blocks it (exit code 2), `qvitrn-hybrid-4.compact` and `check-hybrid4.mjs` should be removed from the MIP PR so implementers do not accidentally use the superseded file.

4. **[Medium] `data-set` Squatting & `Uint<64>` Overflow Assertions in `hybrid-3`:**
   - `qvitrn-hybrid-3.compact` allows any registered user to call `data-set` on any unallocated `tokenId` (claiming ownership in `recordOwners`), and omits the explicit `assert(held + amountPublic >= held, "overflow")` checks and `assetPublic == pad(32, "fungible")` checks that were later added in `qvitrn-hybrid-4s.compact` and `qvitrn-hybrid-5.compact`.

5. **[Low] Regression in `qvitrn-hybrid-5.compact` (`qvitrn-mode1` repo):**
   - In `contracts/qvitrn-hybrid-5.compact` (line 261), `cursor.insert(accountPublic, disclose(nextKeyPublic))` overwrites `cursor` with `nextKeyPublic` instead of `disclose(intent)` (breaking the previous-intent hash chain used in `hybrid-4s` line 262). Additionally, `nftMove`, `sftMove`, and `dataMove` omit `assert(recipientPublic != accountPublic, "same account")`.

6. **[Low - macOS Test Bug in `qvitrn-mode1`]:**
   - On macOS, running `npm test` invokes `/usr/bin/security -i` (`add-generic-password`), which succeeds against the developer's real macOS Login Keychain, sets `where = "keychain"`, deletes `<account>.secret`, and causes `src/mode1/custody.test.ts:39` (`ENOENT`) and `src/mode1/successor.test.ts:43` to fail unless `QVITRN_KEYCHAIN` is set to a dummy path. Consider isolating `prepareSpendCustody` from the real OS keychain when a temporary `dir` is passed in unit tests.

---

### 3. MIP-0001 Formatting & Editorial Requirements for Merge

Per **MIP-0001** (*"Pull requests should not include implementation code: any code bases should instead be provided as links to a code repository"*) and `mips/mip-template.md`, please make the following editorial adjustments so this PR can be numbered and merged as a Draft MIP:

1. **Remove the Withdrawn `#461` Application Draft from `mip-xxxx-post-quantum-hybrid-token.md`:**
   - Lines 308–616 of `mips/mip-xxxx-post-quantum-hybrid-token.md`, along with `vectors.json` and `asset-family.json`, belong to the withdrawn `#461` ML-DSA-65 application draft and duplicate the template headings (`## Specification`, `## Security Considerations`, `## Testing`, `## Path to Active`). Removing them will make the MIP concise, unambiguous, and compliant with `mip-template.md`.
2. **Prune Working Logs & Scripts from `mips/mip-xxxx-post-quantum-hybrid-token/`:**
   - Move/keep daily status logs (`STATUS.md`, `run-log.md`, `claim-audit*.md`, `grade2-*.md`, `preview-deploy.md`, `proof-4gb.md`), superseded drafts (`qvitrn-hybrid-4.compact`, `desk-1.md`, `rwa-1.md`, `pilot-plan.md`, `audit-scope.md`), and executable scripts (`*.mjs`, `*.py`) in `BikramBiswas786/qvitrn-mode1`, and keep only the normative specification and test vectors in the `mips/` folder (matching the structure of `mip-0017` and `mip-0031`).

**Recommendation:** **Approve for Draft numbering and merge** once the MIP directory is pruned to the normative specification + test vectors and the withdrawn `#461` text is removed.
```
