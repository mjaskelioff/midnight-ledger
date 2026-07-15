# Design: Aggregation-based batch proving in the ledger

**Status:** Proposal / design only — no ledger code changed by this document.
**Scope:** How to fold the per-action zero-knowledge proofs in a transaction into a *single* succinct proof, using the IVC aggregator in `midnight-aggregation` (`multi_circuit_aggregator`), and what that requires across `transient-crypto`, `zkir`, `zswap`, `ledger`, and the circuits.
**Audience:** ledger + zk engineering.

---

## 1. Goal and non-goals

**Goal.** Replace the *K* independent proofs a standard transaction carries today (one per Zswap input/output/transient half, one per Dust spend, one per contract call) with one aggregated proof whose **size and verification cost are constant in _K_**. This is the "Option (A)" objective as it applies on-chain, delivered via the aggregation machinery already present in `midnight-zk` rather than by rewriting the PLONK prover.

**What this delivers.**

- **Transaction size:** from `K × ~4832 B` (`INPUT_PROOF_SIZE = OUTPUT_PROOF_SIZE = 4832`, `zswap/src/structure.rs`) down to one IVC proof (constant size) plus the per-claim data the verifier already reconstructs.
- **Verification:** one `verify_aggregation` decider check instead of the current per-pipeline `batch_verify` over `K` evidence tuples.

**Explicit non-goals / honest trade-offs.**

- **This does not reduce total prover CPU.** Aggregation is *additional* work: every inner proof is still produced, and then each is verified in-circuit and folded by the IVC prover. Net proving cost goes *up*, not down. If prover CPU is the target, aggregation is the wrong lever — that needs the multi-instance `create_proof` rewrite in `midnight-proofs` (out of scope here).
- Proving latency increases per transaction (recursive folding is sequential over steps).
- This is a **consensus-critical transaction-format change** and must ship behind a hard-fork/version gate.

---

## 2. Current state (baseline)

Proving (build side): `Offer::prove` (`zswap/src/prove.rs`) fans out with `join_all` over `inputs`/`outputs`/`transient`, each calling `ProvingProvider::prove` → `LocalProvingProvider::prove` (`zkir/src/lib.rs`) → `zkir_v3::Zkir::prove` → `midnight_zk_stdlib::prove`. Each action yields its own `transient_crypto::proofs::Proof(Vec<u8>)`.

Verification (node side): `Transaction::well_formed` (`ledger/src/verify.rs`) runs the deferred pipeline — `collect_proof_evidence` walks every contract call, Dust spend and Zswap offer producing `ProofEvidence`, then a single `P::batch_proof_verify` runs `VerifierKey::batch_verify(&PARAMS_VERIFIER, …)` (`transient-crypto/src/proofs.rs`). Zswap evidence is emitted as `ContractProofEvidence::V2` (legacy pipeline, `transient_crypto_old`); Dust and V3 contracts as `V3`. `VERIFIER_MAX_DEGREE = 14`.

The aggregator (target dependency): `midnight-aggregation::multi_circuit_aggregator` exposes `ProofAggregation::setup(aggregator_srs, aggregator_k, InnerCircuitsContext)` → `(Aggregator, Verifier)`; `AggregationWitness::new::<R>(vk, instance, inner_proof)`; `Aggregator::aggregate` / `aggregate_all` / `aggregate_same_circuit` (folds inner proofs into one IVC proof); `Verifier::verify_aggregation(&instance, &proof)`; `instance.state().claims()` returns the aggregated `(vk, statement)` claims. Inner circuits must (a) use the `ZkStdLibArch` fixed at setup, (b) be padded to a shared `k`, and (c) expose **exactly one** public input (`AggregableRelation`).

---

## 3. The three prerequisites (the real work)

### P1 — Dependency and version alignment

`midnight-aggregation` is **not** in the ledger dependency graph. The ledger pins published `midnight-proofs ^0.8.1`, `midnight-circuits ^7.2.2`, `midnight-zk-stdlib ^2.3.3`; the local `midnight-zk` working copy is `midnight-proofs 0.8.0`, `midnight-circuits 7.0.0`, `zk_stdlib 2.2.0`, `aggregation 0.1.2`. These are not the same versions.

Work:
- Publish (or path/git-pin) a `midnight-aggregation` that carries `aggregate_same_circuit`, built against the same `midnight-proofs`/`midnight-circuits`/`midnight-zk-stdlib` versions the ledger uses. This almost certainly means cutting aligned releases of all four crates, or adding a coordinated `[patch.crates-io]` block in the ledger `Cargo.toml` (which currently patches only `midnight-base-crypto` and `midnight-serialize`) pointing every `midnight-*` crate at one consistent `midnight-zk` revision.
- Add `midnight-aggregation` as a dependency of `transient-crypto` (where the aggregated-proof type and verify path will live).
- Confirm feature parity: `truncated-challenges`, and whichever of `committed-instances` / `single-h-commitment` the production stack uses, must match between ledger circuits and the aggregator's `InnerCircuitsContext`.

Risk: this is a build-system and release-coordination change spanning two repos. It is the gating item; nothing below compiles until it lands.

### P2 — Single-public-input adaptation (the crux)

`AggregableRelation::format_statement` requires **exactly one** public input, but the ledger circuits expose many: `INPUT_PIS = 68`, `OUTPUT_PIS = 77`, `AUTHORIZED_CLAIM_PIS = 13` (`zswap/src/structure.rs`); Dust and contract circuits similarly. Two ways to reconcile:

**Option P2a — hash public inputs to one field element in-circuit (per circuit).**
Modify each aggregatable circuit so its single exposed PI is `H(pi_0, …, pi_{n-1})` (Poseidon), mirroring the `AggregatableShaPreimageCircuit` example. The node-side verifier reconstructs the original public inputs exactly as today (the op-program replay in `zswap/src/verify.rs`, the Merkle/nullifier/value-commitment fields, etc.), hashes them with the same Poseidon parameters, and uses that digest as the claim statement.
- Consequences: circuits are authored in Compact and compiled to ZKIR, so this is a **Compact source change + recompile + new proving/verifier keys** (`zswap/static/*.{prover,verifier,bzkir}`, `ledger/static/dust/*`). New keys are a breaking, on-chain-visible change.
- Pro: keeps the aggregator unchanged; smallest change to the aggregation crate.

**Option P2b — extend the aggregator to accept multi-PI inner relations.**
Relax `AggregableRelation`/`Claim`/`TypedStatement` and the in-circuit `prepare` call (`aggregation/src/multi_circuit_aggregator/circuit.rs`, which currently passes `&[&[statement]]` with a single element) to carry a `Vec<F>` statement, hashing to the chain digest off- and in-circuit over the whole vector.
- Pro: no ledger-circuit changes, no new keys; works with existing 68/77/13-PI circuits.
- Con: an upstream change to `midnight-aggregation` (and its IVC transition circuit), which must be reviewed for soundness; larger inner-statement hashing in-circuit.

Recommendation: **P2b**, because P2a forces new on-chain keys for every Zswap/Dust circuit and a second breaking migration. P2b localizes the change to the (reviewable) aggregation crate. Decide before implementation — this is the single biggest fork in the design.

### P3 — IR/`Relation` bridge

`aggregate_same_circuit::<R>` is generic over `R: AggregableRelation`, but ledger circuits are `Zkir`/IR artifacts, not `Relation` impls. The aggregator only needs, per inner proof: the `MidnightVK`, the statement (field elements), and the proof bytes — it does **not** re-synthesize the inner circuit. So the bridge is thin:
- Provide the inner `MidnightVK` for each circuit. The ledger already loads verifier keys (`VerifierKey`, `transient-crypto/src/proofs.rs`; `force_init` yields the `MidnightVK`). Expose that `MidnightVK` to the aggregation call.
- Provide the statement as `Vec<F>` (P2b) or its Poseidon digest (P2a), reconstructed exactly as `*_collect_proof_evidence` already does.
- Use `AggregationWitness::new` with a lightweight `Relation` marker per circuit family (spend/output/sign/dust/contract) whose only job is to satisfy the type parameter and report `used_chips()`/arch. These markers do not need a working `circuit()` (it is never synthesized during aggregation) — mirroring the existing `DummyRelation` pattern in `transient-crypto/src/proofs.rs`.

---

## 4. Target design

### 4.1 New proof type

Add to `transient-crypto/src/proofs.rs`:

```rust
/// A single proof aggregating all ZK proofs in a transaction (or block).
pub struct AggregatedProof {
    /// The IVC aggregation proof bytes.
    proof: Vec<u8>,
    /// Per-claim data needed to re-derive the verifier instance:
    /// the inner verifying-key identity and the (reconstructed) statement.
    /// Statements are NOT stored redundantly if they can be recomputed
    /// from transaction data — see §4.3.
    claims: Vec<AggregatedClaim>,
}
```

`AggregatedProof` implements the same `Serializable`/`Storable`/`Tagged` machinery as `Proof`, with a new tag (e.g. `proof-aggregated[v1]`). The existing `Proof` type and pipeline remain for the migration window (§6).

### 4.2 Aggregation entry point (build side)

A new function in `transient-crypto` (or a thin `ledger`-level wrapper) that takes the already-produced inner proofs of a transaction plus their `MidnightVK`s and statements, sets up the `Aggregator` once (from a cached aggregator SRS at `IVC_K`), and folds them via `aggregate_all` / `aggregate_same_circuit`. It returns `(AggregatedProof, IvcInstance)`; the instance's `claims()` back the `AggregatedProof.claims`.

Placement: this runs after the existing `Offer::prove` / Dust / contract proving completes, at the transaction assembly layer (`ledger/src/prove.rs`). The per-action `Proof`s become inner proofs consumed by the aggregator and are not themselves serialized into the final transaction.

### 4.3 Verification entry point (node side)

Replace, behind the format gate, the `P::batch_proof_verify` step in `Transaction::well_formed` with:

1. Reconstruct each claim's statement exactly as `collect_proof_evidence` does today (op-program replay for Zswap, the Dust/contract public-input construction). No new reconstruction logic — reuse the existing evidence builders.
2. Build the `IvcInstance` from `(vk, statement)` claims and call `Verifier::verify_aggregation(&instance, &aggregated_proof.proof)`.
3. Enforce the trust check the aggregator explicitly defers to the verifier (see `multi_circuit_aggregator/mod.rs` docs): every claim's `vk` must belong to a **known, trusted circuit** (the built-in Zswap/Dust keys, or a registered contract `vk`) with the expected architecture. Without this, a valid IVC proof says nothing about *which* circuit was proven.

The `Verifier` is deterministic from setup; nodes construct it once at startup from the aggregator SRS + `InnerCircuitsContext` and cache it (analogous to `PARAMS_VERIFIER`).

### 4.4 Parameters

The aggregator needs its own SRS at `IVC_K` (the example uses `IVC_K = 19`, Midnight SRS), distinct from the inner-proof SRS (`PARAMS_VERIFIER`, `bls_midnight_2p14`). Ship/download the IVC verifier parameters and embed or cache them the way `PARAMS_VERIFIER` is embedded today. The IVC constraint-system degree comes from `IvcCircuit::<ProofAggregation>::cs_degree()`.

---

## 5. Component-by-component change list

| Area | File(s) | Change |
|---|---|---|
| Deps | root `Cargo.toml`, `transient-crypto/Cargo.toml` | Add `midnight-aggregation`; align/patch `midnight-*` versions (P1). |
| Aggregator | `midnight-zk` `aggregation/…` | P2b: multi-PI `AggregableRelation`/`Claim`/`prepare`; expose the ledger-facing entry points. |
| Proof type | `transient-crypto/src/proofs.rs` | `AggregatedProof` + `AggregatedClaim`, serialization, tag; circuit `Relation` markers (à la `DummyRelation`); aggregator SRS/verifier params + cached `Verifier`. |
| Zswap | `zswap/src/{prove,verify,structure}.rs` | Emit inner proofs for aggregation; keep the existing statement reconstruction (`collect_proof_evidence`) as the claim-statement source. |
| Dust | `ledger/src/dust.rs` | Same: inner proof + statement per `DustActions.spends`. |
| Contracts | `ledger/src/{construct,verify,structure}.rs` | Same for contract-call proofs; resolve/trust their `vk`s. |
| Ledger flow | `ledger/src/prove.rs`, `ledger/src/verify.rs` | Aggregate after proving; swap `batch_proof_verify` → `verify_aggregation` + trust check behind the format gate. |
| Tx format | `ledger/src/structure.rs` | `Transaction`/`StandardTransaction` carries one `AggregatedProof` instead of per-action `Proof`s; new tags; `ProofKind` associated types. |
| Cost model | `ledger/src/structure.rs` (cost model), `generate-cost-model` | Re-cost verification (one decider check) and size (constant proof). |
| Consensus | hard-fork version | New transaction version; dual-accept window. |

---

## 6. Rollout / migration

1. Land P1 (deps/versions) and P2 (aggregator multi-PI) first; they are independent of the ledger format.
2. Introduce `AggregatedProof` and the verify path **additively**, gated by a new transaction-format version. Nodes accept both legacy per-action proofs and aggregated proofs during the window.
3. Flip provers to emit aggregated proofs after node adoption crosses threshold.
4. Retire legacy per-action acceptance at a later hard fork.

Because Zswap currently runs on the legacy V2 pipeline (`transient_crypto_old`) while Dust/contracts run V3, decide whether aggregation spans both (the aggregator verifies inner proofs against their `vk`; mixed pipelines are fine as long as both inner-proof formats are `prepare`-able by the aggregator's `plonk::prepare`). Simplest first cut: aggregate only V3 proofs, leave V2 (Zswap) on the existing `batch_verify` until Zswap migrates to V3.

---

## 7. Trade-offs and open questions

- **Proving cost goes up.** Confirm the recursion overhead per inner proof against the size/verify savings; decide the minimum `K` at which aggregation is worthwhile (small-`K` transactions may be *larger* once the constant IVC proof is included).
- **Per-transaction vs per-block aggregation.** Per-tx gives smaller transactions and simple mempool semantics. Per-block gives maximal amortization but complicates propagation and requires the block producer to aggregate. Recommend per-transaction first.
- **Shared `k` / arch across inner circuits.** `InnerCircuitsContext` fixes one `k` and one `ZkStdLibArch`. Zswap spend/output/sign and Dust spend must share these (pad to a common `k`, union the arch). Verify this is feasible for the production circuits, or extend the verifier gadget for dynamic domains (noted as possible in the aggregator docs).
- **P2a vs P2b** (single-PI). Blocking decision; P2b recommended.
- **Trusted-vk set management.** Where the canonical list of accepted inner `vk`s lives and how contract `vk`s are admitted.

---

## 8. Test plan

- Aggregator unit round-trip (already demonstrated by `aggregation/examples/single_circuit_option_a.rs`): K same-circuit proofs → one proof → `verify_aggregation` passes; tampered statement/vk fails.
- Multi-PI (P2b) equivalence: statement digest computed off-circuit matches in-circuit for the 68/77/13-PI cases.
- Ledger integration: a `StandardTransaction` with multiple Zswap inputs/outputs (+ Dust spends) produces one `AggregatedProof`; `Transaction::well_formed` accepts it and rejects (a) a wrong claim vk, (b) a mismatched statement, (c) a proof from a non-trusted circuit.
- Size/latency benchmarks vs the current per-action path across representative `K`.
- Serialization round-trip and cross-version acceptance during the migration window.

---

## 9. Effort and sequencing

Rough order and independence:

1. **P1 dependency/version alignment** — build/release coordination across `midnight-zk` and the ledger. Gating.
2. **P2b multi-PI aggregator** — contained change in `midnight-aggregation`, needs cryptographer review.
3. **`transient-crypto` `AggregatedProof` + verify wrapper + params** — depends on 1, 2.
4. **Ledger flow + format + cost model + consensus gate** — the bulk of ledger work; depends on 3.
5. **Migration + benchmarks + retire legacy** — after adoption.

The cryptography is largely reused and reviewed; the cost is integration, the single-PI decision (P2), and a consensus-critical format migration.
