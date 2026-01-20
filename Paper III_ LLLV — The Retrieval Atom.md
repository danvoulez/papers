# Paper III: LLLV — The Retrieval Atom

## 1.0 Abstract

**LLLV** defines the verifiable **retrieval substrate** of the LogLine stack. Each item of recall—document, chunk, or embedding—is encoded as a **Signed Fact**: a canonical JSON✯Atomic envelope with **content addressing (BLAKE3)** and **Ed25519 signature** over the canonical bytes, establishing identity, provenance, and policy at ingestion. The search operates over portable **Index Packs** (HNSW) whose parameters, postings, and statistics are also signed and content-addressed. Results return with a **Top-K Evidence Chain** (IDs, distances, and proofs) and an optional **Temporal Narrative**: a compact history of how evidence evolved within time windows. LLLV exposes an **Intent Endpoint** (`lllv.ingest|query|verify|narrative`) that composes with TDLN policies, settles receipts in UBL, and routes via SIRP—thereby establishing verifiable contracts for retrieval operations.

---

## 2.0 The Problem: Unprovable Memory

Modern retrieval pipelines are **non-deterministic and unauditable**: embeddings vary by toolchain/precision; indices change without lineage; and "why these results?" becomes a narrative, not a cryptographic proof. In agent economies, this gap is significant: when *execution precedes registration*, memory can be rewritten—or fabricated—after the fact. LLLV closes this **Intention Gap** for *recall* by enforcing **record-before-use**: ingestion canonicalizes and signs; the query produces evidence and receipts; verification re-executes the chain locally. *Recall* becomes a first-class primitive with proof.

---

## 3.0 Specification: The **Vector Capsule**

The atomic unit of LLLV is the **Vector Capsule**: a signed, content-addressable envelope that binds *who/what/when* to the vector bytes and associated policy. It mirrors the "capsule idiom" of the series, enabling **zero-trust transport** and offline verification.

### 3.1 Wire Format (overview)

**Header (fixed):**
`MAGIC u16 | VER u8 | FLAGS u8 (Encrypted, Receipt-Req) | TS u64 | CID [32]=blake3(payload) | DIM u16 | LEN u32 | SIG [64]=Ed25519(header‖payload)`

**Payload (binary):**
`CipherEnvelope{nonce, aad, ciphertext}` with **AAD = vector_id ‖ CID**; embeddings are **quantized** (e.g., Q8/Q4 fixed-point) for efficiency, keeping the canonical manifest clean.

**Manifest (JSON✯Atomic, canonical):**
`vector_id, source_uri, mime, content_hash, dim, quant, encoder{name,ver}, policy_ref, ts_ingest`

**Invariants:**

1. **Same Semantics ⇒ Same Bytes ⇒ Same Hash** (canonicalize before signing).
2. **Signature covers header+payload**; replay limited by TS/policy.
3. **Content addressing** binds the exact bytes served/retrieved.
4. **Evidence Chain** is generated for every Top-K.

#### Figure 1 — Vector Capsule (schematic)

```
+---------------------+  Signed Header (Ed25519 over header‖payload)
| MAGIC | VER | FLAGS |
| TS (u64)            |
| CID [32] (BLAKE3)   |--> content address of payload
| DIM (u16) | LEN     |
| SIG [64]            |
+---------------------+
| CipherEnvelope      |  nonce | AAD=(vector_id‖CID) | ciphertext(quantized vectors)
+---------------------+
| Manifest (JSON✯Atomic, canonicalized & signed)
|   vector_id, source_uri, content_hash, dim, quant, encoder, policy_ref, ts_ingest
+--------------------------------------------------------------------------+
```

### 3.2 Security & Policy Invariants

* **Canonical First**: canonicalization → BLAKE3 → Ed25519 (DV25-Seal).
* **Policy Before Use**: every `lllv.*` compiles through **TDLN**; each call produces a LogLine with `if_*`.
* **Transport Without Trust**: capsules routable in **SIRP** (DID-anchored) with **receipts**.
* **Ledger as Truth**: queries/ingests generate **receipts** settled in **UBL**.

---

## 4.0 The **Index Pack** — A Portable, Verifiable ANN Artifact

**Definition.** The *Index Pack* is a portable artifact (`.lllv.idx`) containing: (i) ANN parameters (HNSW), (ii) quantized vectors and *postings*, (iii) canonical *doc-table*, (iv) *summary stats*, and (v) a signed and content-addressed **Manifest** JSON✯Atomic.

**Security/Policy Model.** The Pack is **content-addressed** and the Manifest is signed (Ed25519), following the cycle **Canonicalization → Hash (BLAKE3) → Signature (DV25)**. The ANN index becomes a **verifiable atom**: transportable via SIRP, with **receipts** and settlement in UBL.

### 4.1 Binary Layout (overview)

```
PACK HEADER: MAGIC|VER|FLAGS|TS|PACK_CID|MANIFEST_SIG
TOC: n_blocks | [BlockDesc { kind, off, len }]

BLOCKS:
  HNSW_PARAMS     (M, efConstruction, efSearch, space)
  VECTOR_STORAGE  (quantized bytes, fixed-point)
  POSTINGS        (ids, neighbor lists, levels)
  DOC_TABLE       (canonical JSON✯Atomic rows)
  STATS           (centroids, norms, histograms)
  MERKLE_INDEX    (roots + per-block trees)
  MANIFEST        (JSON✯Atomic canonicalized & signed)
```

**Merkleization.** Each block is hashed; a **Merkle root** covers the set, enabling **partial verification** (subtree inclusion) when checking Top-K without reprocessing the entire pack.

### 4.2 Pack Manifest (JSON✯Atomic, minimal viable)

```json
{
  "type": "LLLV_INDEX_PACK", "ver": 1,
  "created_ts": "2026-01-08T00:00:00Z",
  "encoder": {"name": "glassbox-encoder", "ver": "1.0"},
  "ann": {"algo": "hnsw", "space": "cosine", "M": 32, "ef_construction": 200, "ef_search": 64},
  "dim": 1536, "quant": "q8", "vector_count": 1048576,
  "blocks": [{"kind":"HNSW_PARAMS","cid":"blake3:..."}, {"kind":"VECTOR_STORAGE","cid":"blake3:..."}],
  "root": "blake3:...", "policy_ref": "tdln://policy/lllv.pack@v1",
  "provenance": {"built_by":"lllv index-build","host":"lab512","ts":1736294400}
}
```

**Invariants:** Canonical and signed Manifest; its CID referenced in the Pack header. Anti-malleability, unique addressing, and bit-for-bit reproducibility.

### 4.3 Top-K Proofs (Evidence Chain)

The response includes: **(a)** Top-K (IDs, distances), **(b)** *proof material* (Merkle subtrees/block CIDs), and **(c)** an **Evidence Chain** in JSON✯Atomic—verified locally, without trusting the server.

```json
{
  "type":"LLLV_TOPK_EVIDENCE_V1",
  "query_cid":"blake3:...",
  "index_pack_cid":"blake3:...",
  "results":[
    {"id":"doc:123","dist":0.1831,"proof":{"block":"POSTINGS","merkle_path":["..."]}},
    {"id":"doc:818","dist":0.1879,"proof":{"block":"POSTINGS","merkle_path":["..."]}}
  ],
  "stats":{"ef_search":64,"visited":812},
  "sig":"ed25519:..."
}
```

### 4.4 Build / Append / Compact

* **Build**: `index-build` produces the Pack and a **receipt** (LogLine).
* **Append**: new vectors → *delta-pack*; *compactor* merges and updates `root`.
* **Compact**: reorders blocks, preserving historical CIDs as *historical packs*.

### 4.5 Verification Procedure (client-side)

1. Verify the Manifest **signature** and **CID** (BLAKE3).
2. Recompute the **Merkle root** of referenced blocks.
3. Validate each result's `merkle_path`.
4. Validate the **Evidence Chain** (signed JSON✯Atomic).

---

## 5.0 The **Temporal Narrative** — Time as Evidence

**Motivation.** Retrievals typically ignore **temporality**; agent economies require it. LogLine already enforces **record-before-execute**. LLLV applies the same principle to **recall**: each relevant mutation becomes a **Signed Fact**, enabling explanation of *why* something was retrieved at **that** time—not only *what*.

### 5.1 Data Model (append-only)

Events per `vector_id`/`source_uri`:
`INITIAL` • `MINOR_EDIT` • `MAJOR_EDIT` • `RETIRED`
Each event is a signed JSON✯Atomic, chained by `prev_cid → new_cid` and optional *diff-hash*.

```json
{
  "type":"LLLV_NARRATIVE_V1",
  "vector_id":"vec:9f3...","source_uri":"s3://bucket/docA",
  "delta":"MAJOR_EDIT","prev_cid":"blake3:old...","new_cid":"blake3:new...",
  "author_did":"did:logline:agent:alice","policy_ref":"tdln://policy/lllv.narrative@v1",
  "ts":"2026-01-08T12:34:56Z","sig":"ed25519:..."
}
```

### 5.2 Half-Life Weighting

[
w(t)=e^{-\frac{t_{\text{now}}-t_i}{\tau}},\quad \text{score}=\text{sim}(q,d)\cdot w(t)\cdot \Pi(\text{policy})
]
`τ` per *workflow* (news vs. manuals). `Π(policy)` applies deterministic boosts/penalties (TDLN).

### 5.3 Evidence Chain with Time

Top-K includes **Temporal Evidence**: windows (7d/30d/∞), `best_state`, and a sequence of deltas relevant to the *rationale*.

```json
{
  "type":"LLLV_TEMPORAL_EVIDENCE_V1",
  "window":"30d",
  "best_state":{"cid":"blake3:new...","ts":"2026-01-08T12:34:56Z"},
  "deltas":[
    {"delta":"INITIAL","cid":"blake3:..."},
    {"delta":"MINOR_EDIT","cid":"blake3:..."},
    {"delta":"MAJOR_EDIT","cid":"blake3:new..."}
  ],
  "weights":{"tau":"7d","w_best":0.91}
}
```

### 5.4 Transport & Settlement

Narratives and *Top-K Evidence* travel as **Capsules** in **SIRP** (with **cryptographic receipts** per hop). Merkle *batches* settle in **UBL** as micro-transactions—providing an **economically auditable** narrative end-to-end.

### 5.5 Operations

* **Ingest Hooks:** `lllv.ingest` emits `INITIAL`; edits trigger `MINOR/MAJOR_EDIT` according to TDLN policy.
* **Retire:** `RETIRED` preserves proof and precedent.
* **Export:** NDJSON append-only, *roll-ups* per window.
* **Explain:** each response includes *why* + *when* in the Evidence Chain.

### 5.6 System Invariants

1. **Record-Before-Use**: nothing affects the score without a prior signed fact.
2. **Same Semantics ⇒ Same Bytes ⇒ Same Hash**: canonical states/deltas, stable hashes.
3. **Zero-Trust Transport**: SIRP delivers with receipts.
4. **Economic Memory**: UBL settles receipts in an ordered ledger.

---

## 6.0 API — Intent Endpoint (TDLN-first, Proof-Carrying)

**Canonical intents:**

* `lllv.ingest` — canonicalizes → BLAKE3 → signs → persists (**ghost** if denied).
* `lllv.query` — ANN against Index Packs; returns **Top-K Evidence** + proofs.
* `lllv.verify` — validates capsules/packs: canonicalization, CIDs, Ed25519, Merkle.
* `lllv.narrative` — returns **Temporal Narrative** (deltas + half-life) as **Signed Facts**.

**Policy gating.** Every call compiles through **TDLN** (deterministic DSL, fail-closed, AST with `source_hash`).
**Transport.** INTENT in **SIRP Capsule**, with **receipts** per hop; settlement in **UBL**.

### 6.1 `lllv.ingest` — Create a Vector Capsule

**Request (canonical payload):**

```json
{
  "intent":"lllv.ingest",
  "this":{
    "vector_id":"vec:9f3...","source_uri":"s3://bucket/docA","mime":"text/plain",
    "dim":1536,"quant":"q8","encoder":{"name":"glassbox-encoder","ver":"1.0"},
    "policy_ref":"tdln://policy/lllv.ingest@v1",
    "bytes":"base64:...","aad_bind":"vector_id|cid"
  }
}
```

**Response (Receipt + Capsule pointer):**

```json
{
  "type":"LLLV_INGEST_RECEIPT_V1",
  "capsule_cid":"blake3:...","manifest_sig":"ed25519:...",
  "logline":{"did":"lllv.ingest","status":"COMMITTED","if_ok":"append_vector","if_not":"rollback_and_alert"}
}
```

### 6.2 `lllv.query` — Top-K with Evidence

**Request:**

```json
{"intent":"lllv.query","this":{"index_pack_cid":"blake3:...","query":{"text":"deterministic proof of retrieval"},"topk":10,"ef_search":64,"temporal":{"window":"30d","tau":"7d"}}}
```

**Response:** *(Top-K + Merkle proofs + signed Evidence, with temporal block)*

### 6.3 `lllv.verify` — Local, Zero-Trust Verification

**Request:**

```json
{"intent":"lllv.verify","this":{"capsule_cid":"blake3:...","index_pack_cid":"blake3:...","evidence":{"...":"..."}}}
```

**Response:**

```json
{"ok":true,"checks":["manifest_sig","cid","merkle_paths","hnsw_params","evidence_sig"]}
```

### 6.4 `lllv.narrative` — Time as Evidence

**Request:**

```json
{"intent":"lllv.narrative","this":{"vector_id":"vec:9f3...","window":"∞"}}
```

**Response:** *(Signed Facts with deltas + weights)*

### 6.5 Receipts

**Network Receipt** (per hop, SIRP) and **Ledger Receipt** (UBL) with Merkle *batches* for micro-settlement.

### 6.6 LogLine Record (action envelope)

Each `lllv.*` emits a LogLine with action atom fields (verb, typed payload, `when`, `if_*`, `status`), including **GHOST** when denied.

### 6.7 Security & Invariants

Canonical-First • Policy-Before-Use • Zero-Trust Transport • Economic Memory.

---

## 7.0 Performance & Bench — Proving the Retrieval Atom

**Goal.** Demonstrate that LLLV delivers **provable retrieval** with database-class latencies.

### 7.1 Metrics

Ingest p95 • Pack Build • Query p50/p95 • Verify p95 • Recall@K/MRR • Footprint.

### 7.2 Scenarios

**S-100K / S-1M** (dim=1536, q8, M=32, efC=200, efS=64) • **Temporal 30d/∞** (τ=7d) • **Zero-trust verify**.

### 7.3 Methodology

Reproducible fixtures; **PoD** via NDJSON with receipts for `ingest|build|query`; Manifest/Merkle/Evidence verifiers; SIRP→UBL settlement.

### 7.4 Tables (with targets)

**Table A — Latencies (ms)**

```
Scenario    Ingest p95   Pack Build          Query p50   Query p95   Verify p95
S-100K      2.1          60,000              3.5         11.8        4.0
S-1M        2.3          600,000             8.2         22.6        6.8
```

**Table B — Quality & Footprint**

```
Scenario    Recall@10    MRR@10    Bytes/vec(q8)    Pack Size       Pack:Raw
S-100K      0.79         0.61      1,536            220 MB          0.35×
S-1M        0.76         0.58      1,536            2.2  GB         0.38×
```

(*Baseline LAB 512; see operational notes.*)

### 7.5 Measurement Invariants

Canonical-First • Policy-Before-Use • Zero-Trust Transport.

---

## 8.0 Implementation Notes — Wire, Crypto, Temporal

### 8.1 Canonicalization & Seal (DV25)

Three-phase pipeline: **Canonicalization C(A) → BLAKE3 (CID) → Ed25519 (DV25-Seal)**.
"No Floats" in the manifest; deterministic numbers (q8) for reproducibility.

### 8.2 Vector Capsule (normative)

Signed header; encrypted payload with **AAD = vector_id‖CID**; canonical manifest; invariants (bytes==hash, replay-bounded, content-addressed, Evidence in every Top-K).

### 8.3 Index Pack

Minimal blocks; signed Manifest + Merkle root; **partial verification**.

### 8.4 Temporal Narrative

Events `INITIAL/MINOR_EDIT/MAJOR_EDIT/RETIRED`; half-life τ per workflow; TDLN boosts/penalties.

### 8.5 Policy & Compilation (TDLN)

Deterministic, Turing-incomplete, fail-closed; AST with `source_hash`; **record-before-use** with LogLines (includes **GHOST**).

### 8.6 Transport & Economics (SIRP → UBL)

SIRP Capsules + **receipts**; Merkle batches settle in **UBL** (ordered ledger, database-class).

### 8.7 Hardening & Operations

Fail-closed; **Ghost Records** as forensic defense; portable/verifiable/versioned artifacts.

---

## Proof-of-Done (Paper III)

1. Publish **fixtures** + **NDJSON** with receipts for `ingest|build|query`, CIDs/signatures, and Evidence.
2. Provide **Index Packs** and **verifier** CLI (Manifest, Merkle, Evidence).
3. Export batched **SIRP Receipts** + **UBL TX** for settlement.

---
