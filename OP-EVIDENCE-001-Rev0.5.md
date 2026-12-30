# OP-EVIDENCE-001 Rev 0.5 — Framework-Neutral Evidence Contract

**Status: APPROVED Rev 0.5. Whole-document approval by Daniel, 2026-12-22.**
Consolidated 2026-12-22 at Daniel's direction ("Rev 0.5") from Rev 0.3
(source docx SHA-256 `b5a46acb…2d453`), the Rev 0.4 sections supplement
(2026-12-21), D-3 field names (fixed 2026-12-21), and decisions D-1
through D-9 as recorded in §13. This text replaces the layered drafts
as the single checkable document; earlier revisions remain in history.

Approval scopes, exact:
- Vectors r0.2 approved 2026-12-21, that file only
  (`cag-jcs-sha256-r0.2.vectors.json`, SHA-256
  `251b4dc3a7e498967dfaf9616d59e63e433ad8dc017b585087762079b31fce61`).
  Its internal status line predates D-4–D-9 approval and is stale;
  the file is not edited, so its hash stands.
- D-3 field names fixed in draft 2026-12-21 (names selected by Lux,
  approved as part of whole-document approval 2026-12-22).
- D-4, D-5, D-7, D-8, D-9 approved 2026-12-21. D-6 adopted by
  Daniel's merges 2026-12-22 (evidence-core `0355142`,
  op-evidence-001 `5529137`).
- D-1, D-2 founder selections 2026-12-06, approved as part of
  whole-document approval 2026-12-22. Rev 0.5 format requirements
  R-5.1.5, R-7.1.6, R-9.2.6 approved as part of the whole
  2026-12-22. Approval of this text is not implementation
  conformance: register NV items remain not yet verified.
- Nothing here is technical authority, repository proof, or a
  conformance claim. PASS means consistency under the stated rules,
  not identity, truth, approval, enforceability, or trusted time.

## 0. Document Control
ID: OP-EVIDENCE-001. Revision: 0.5 (consolidation; supersedes the
layered Rev 0.2 / Rev 0.3 / Rev 0.4-supplement stack as reading text).
Approval authority: Daniel. Change log: Rev 0.1 outline; Rev 0.2 §6
JCS rules; Rev 0.3 standalone, D-1/D-2 decided, Appendix B; Rev 0.4
supplement wrote §5, §7, §8.2.6–9, §9.2.4–5, §10–§12, Appendix C;
Rev 0.5 consolidates all sections into one text, D-3 names inline,
single numbering (Rev 0.3 numbering retained throughout: R-6.2.5 is
hash recomputation, R-6.2.6 is opaque-artifact reference; R-6.1.9
restored), stale status lines corrected, Appendix A register updated
with §12 evidence pointers, minimal record formats approved as part of the whole for
ratification, checkpoint, and provenance keys.

## 1. Purpose and Scope
Minimum rules any evidence system must satisfy to be framework-neutral,
so Evidence Core, EDE, CAG, OP-LEDGER, and future consumers share a
record and replay model without framework-specific core assumptions.
In scope: record structure, admission, storage/event store, ledger,
replay. Out of scope: CMMI-specific ingestion (frozen), Knowledge
Library, CheckpointSink, QuantumGuard (CONTRACT-v1 unchanged).

## 2. Definitions and Normative Language
Evidence: a claim supported by artifacts that can be admitted, stored,
replayed. Claim: assertion about an artifact, event, or state.
Artifact: raw or derived object evidenced. Event: immutable fact in
the event store. Record: structured representation conforming to this
contract. Authority: party permitted to submit, assert, or ratify.
Replay: deterministic reconstruction from ordered event history.
Ledger record: record in an ordered, linked OP-LEDGER chain.
MUST/MUST NOT absolute; SHOULD deviations need documented
justification; MAY optional.

## 3. Architecture Reference
CAG Admission → E-2 Event Store → OP-LEDGER → Replay. This contract
constrains only the shape and guarantees of records crossing those
boundaries; stage responsibilities belong to consuming systems.

## 4. Record Structure
### 4.1 Required fields (D-3 names normative)
| Field | Req | Rule |
|---|---|---|
| `id` | R-4.1.1 | Unique in ledger/event-store scope, stable across serialization. Format not fixed. |
| `schema` | R-4.1.2 | Exact structure version, e.g. `op-evidence.record.1`. |
| `admitted_at` | R-4.1.3 | Admission time, UTC RFC 3339 `Z` (R-6.1.6). Collection time is provenance, never a substitute. |
| `payload` / `payload_ref` | R-4.1.4 | Exactly one present. `payload` inline JSON; `payload_ref` = `sha-256:<64 lowercase hex>` over raw bytes (R-6.2.6). Both or neither: rejection. |
| `hash` | R-4.1.5 | Integrity digest per §6.2; only field removed before hashing. |
| `type` | R-4.1.6 | Record type, covered by hash; prefix does not vary by type (D-1). |
| `canon` | R-6.2.1 | Suite name, value `jcs-sha256-r0.1`; remains in hashed content. |

- R-4.1.1 A Record MUST contain a unique identifier stable across
  systems and serialization (`id`).
- R-4.1.2 A Record MUST contain a schema version identifying the
  exact structure used to interpret it (`schema`).
- R-4.1.3 A Record MUST contain admission time in UTC RFC 3339
  (`admitted_at`); collection time MUST NOT replace it.
- R-4.1.4 A Record MUST contain exactly one of `payload` or
  `payload_ref` holding/referencing the evidenced content.
- R-4.1.5 A Record MUST contain `hash` computed per §6.2.
- R-4.1.6 A Record MUST contain `type`, covered by the hash.

### 4.2 Optional fields
- R-4.2.1 A Record MAY contain `metadata` (framework-specific,
  including all framework mapping); it MUST NOT alter required-field
  interpretation or confer authority (R-7.1.5).
- R-4.2.2 A Record MAY contain `label`, a human-readable label.
  `note` is not a core field; it appears only in the Appendix B.2
  canonicalization sample.
- R-4.2.3 A Ledger record MUST contain `prev` per R-6.3.1. A record
  outside a ledger MUST omit `prev`. (D-3 rule; resolves Rev 0.2
  wording.)

Naming rules: lowercase ASCII snake_case exactly as spelled; no
aliases; case variants are unknown fields. Unknown top-level fields
MUST be rejected at admission; extension goes inside `metadata` only.

### 4.3 Identifiers and versioning
- R-4.3.1 Identifiers MUST be unique within ledger/event-store scope.
- R-4.3.2 Schema changes MUST be additive or carry a migration event.
- R-4.3.3 Framework mapping MUST be `metadata` only, never core fields.

## 5. Provenance
- R-5.1.1 Every record MUST carry provenance answering, from record
  and history alone: who submitted it, when collected (if different
  from `admitted_at`), and what it references. Provenance lives in
  `metadata` unless a core field is later justified.
- R-5.1.2 Collection time MUST NOT replace `admitted_at` (R-4.1.3).
- R-5.1.3 Opaque artifacts MUST be referenced by `payload_ref`
  (R-6.2.6). Bytes that cannot be produced: INDETERMINATE, never PASS.
- R-5.1.4 Provenance assertions are claims inside the hash, not proof
  of identity, truth, or time.
- R-5.1.5 **(Proposed, Rev 0.5)** Required provenance keys in
  `metadata`: `submitted_by` (string), `collected_at` (RFC 3339 UTC
  `Z`, required when collection differs from admission),
  `references` (array of record ids / `sha-256:` refs, may be empty).
  Missing `submitted_by` at admission: rejection naming R-5.1.5.

## 6. Integrity (JCS + SHA-256, D-8 decided)
Structured records: JCS (RFC 8785) + SHA-256. Opaque artifacts:
raw-bytes hashing. CBOR deterministic encoding (RFC 8949 §4.2)
reserved as future profile, not part of this revision.
### 6.1 Canonical serialization
- R-6.1.1 JCS MUST produce deterministic UTF-8 bytes.
- R-6.1.2 Strings MUST be NFC; admission MUST reject non-NFC.
- R-6.1.3 Duplicate object keys MUST be rejected at admission.
- R-6.1.4 Number tokens MUST be plain integer literals: no fraction,
  exponent, or negative zero, even if integral after parsing.
  Integers within ±(2^53−1); larger/precise values as strings.
- R-6.1.5 Field names MUST be printable ASCII.
- R-6.1.6 Timestamps MUST be RFC 3339 UTC with trailing `Z`.
- R-6.1.7 Binary fields MUST be base64url without padding.
- R-6.1.8 Two conforming implementations MUST produce identical JCS
  bytes for the same logical record, `hash` excluded.
- R-6.1.9 Admission MUST reject I-JSON (RFC 7493) violations,
  including lone surrogates.
### 6.2 Hash and integrity value
- R-6.2.1 A Record MUST carry `canon` and `hash`.
- R-6.2.2 Hashed content MUST be JCS of the record with only `hash`
  removed; `canon` remains, so changing suite changes digest.
- R-6.2.3 Preimage MUST be the fixed 22-byte prefix concatenated
  with JCS bytes. Prefix: ASCII `OP-EVIDENCE-RECORD-v1` followed by
  one line-feed byte (0x0A) — a literal LF, never the two characters
  backslash-n. Hex: `4f502d45564944454e43452d5245434f52442d76310a`.
- R-6.2.4 Digest MUST be lowercase hex, no prefix, 64 chars (SHA-256).
- R-6.2.5 Admission MUST recompute the hash and reject mismatch.
- R-6.2.6 Opaque artifacts MUST be hashed over raw bytes, referenced
  as `sha-256:` + lowercase hex digest.
### 6.3 Linkage and tamper detection
- R-6.3.1 Every Ledger record MUST include `prev`; genesis `prev` is
  exactly 64 zero characters. No other genesis form (e.g. the literal
  `GENESIS`) is admitted; mapping happens only at system boundaries.
- R-6.3.2 Every other Ledger record's `prev` MUST equal the verified
  `hash` of the immediately preceding record in admission order.
- R-6.3.3 Broken link at admission: rejection recorded as event.
  Break found later: derived Corrupt state (§8).
- R-6.3.4 Modification of a prior record MUST be detectable by
  recomputing the chain.

## 7. Authority and Admission (D-7 decided)
- R-7.1.1 Admission is mechanical: form, D-3 field names, §6.1 rules,
  hash recomputation (R-6.2.5), chain linkage (§6.3). Admission MUST
  NOT be presented as endorsement, approval, or truth.
- R-7.1.2 Any submitter MAY submit. Rejection MUST be recorded as an
  event naming the failing rule; rejected material is preserved.
- R-7.1.3 Ratification is human. Only a person MAY record ratified/
  revoked equivalent states. AI MAY examine and recommend; MUST NOT
  ratify alone.
- R-7.1.4 Ratifier MUST NOT be the submitter. Nobody grades their
  own work.
- R-7.1.5 `metadata` authority assertions confer nothing;
  ratification is an appended record referencing the original.
- R-7.1.6 **(Proposed, Rev 0.5)** Ratification record format:
  `type` = `op-evidence.ratification.1`, `payload` =
  `{target_id, target_hash, decision: "ratified"|"revoked",
  ratifier, rationale}`. Replay MUST ignore a ratification whose
  `ratifier` equals the target's `submitted_by` (R-7.1.4) and flag it.

## 8. Status Model
Status is derived by replay, never a mutable field.
### 8.1 Defined states
- R-8.1.1 States: Pending, Admitted, Rejected, Superseded,
  Withdrawn, Corrupt.
- R-8.1.2 Additional states MAY be derived views over event history.
### 8.2 Transitions (D-2, D-4, D-9 decided)
- R-8.2.1 Transitions only by appending new events, documented.
- R-8.2.2 Status MUST be computed by replay; stored status ignored.
- R-8.2.3 Integrity/authority-violating transition: Rejected event.
  Post-admission integrity break: Corrupt (R-6.3.3).
- R-8.2.4 Corrupt is terminal; never returns to Admitted; recovery by
  appended record referencing it (R-9.1.2), never by editing.
- R-8.2.5 Replay MUST report every Corrupt record and mark state
  derived through a break unverified.
- R-8.2.6 Withdrawn terminal; appended withdrawal record referencing
  original; original never deleted.
- R-8.2.7 Superseded terminal; successor names predecessor; at most
  one live successor per record.
- R-8.2.8 Corrupt outranks Withdrawn/Superseded in replay reporting.
- R-8.2.9 Post-break records keep derived state with unverified-
  history flag until a re-anchor record references last verified
  hash and the break. Admission after a known break requires that
  reference. No silent healing, no retroactive clean.

## 9. Append-Only History
### 9.1 Immutability
- R-9.1.1 Admitted canonical content MUST NOT be modified in place.
- R-9.1.2 Correction/amendment/withdrawal MUST be a new record
  referencing the original.
### 9.2 Ordering and retention (D-5 decided)
- R-9.2.1 Total admission order, stable across restarts.
- R-9.2.2 (Withdrawn permission) Retention discard permission from
  Rev 0.3 is withdrawn by R-9.2.4; retained here for traceability.
- R-9.2.3 Full history of any record MUST be reportable on request.
- R-9.2.4 Full history wins: admitted records MUST NOT be discarded.
- R-9.2.5 Checkpoint is additive, carrying chain-head and
  derived-state hashes; never licenses deletion.
- R-9.2.6 **(Proposed, Rev 0.5)** Checkpoint record format:
  `type` = `op-evidence.checkpoint.1`, `payload` =
  `{chain_head_hash, derived_state_hash, record_count}` where
  `derived_state_hash` is SHA-256 over JCS of the sorted
  `[id, state]` pairs at checkpoint time.

## 10. Replay
- R-10.1.1 Deterministic: same history, same derived states, any
  conforming implementation.
- R-10.1.2 Replay MUST recompute hashes/links; stored status ignored.
- R-10.1.3 Replay MUST report Corrupt records, unverified flags, and
  first break position.
- R-10.1.4 Replay divergence is FAIL of at least one implementation,
  reported with first differing record; never averaged or voted away.

## 11. Acceptance Criteria
Each requirement verified by exactly one named method: inspection,
test, or independent review. Appendix A is the register. Acceptance
of this document requires Daniel's approval; acceptance of an
implementation requires §12 evidence.

## 12. Conformance
A conforming implementation MUST produce checkable evidence:
1. Vectors r0.2, all 17, against the approved file hash above.
2. Replay equivalence: Admitted, Rejected, Withdrawn, Superseded,
   Corrupt, post-break unverified segment, re-anchor.
3. Rejection evidence per §6.1/D-3 rule, preserved as events.
4. Limits statement: what PASS does not prove.
Conformance is per revision and per vector-file hash; never by
assertion, downloads, or document claim. Canonical homes (D-6
adopted): spec + vectors in `op-evidence-001`, implementation in
`evidence-core`, EDE as consumer.

## 13. Decisions
| ID | Decision | State |
|---|---|---|
| D-1 | Constant prefix R-6.2.3, type/schema hashed | Founder selection 2026-12-06, approved in whole 2026-12-22 |
| D-2 | Corrupt separate, terminal | Founder selection 2026-12-06, approved in whole 2026-12-22 |
| D-3 | Field names §4 | Fixed in draft 2026-12-21 |
| D-4 | Withdrawn/Superseded terminal, appended | Approved 2026-12-21 |
| D-5 | Full history wins, additive checkpoints | Approved 2026-12-21 |
| D-6 | Spec+vectors op-evidence-001; implementation evidence-core; EDE consumer | Adopted by merges 2026-12-22 |
| D-7 | Mechanical admission, human ratification, ratifier ≠ submitter | Approved 2026-12-21 |
| D-8 | JCS + SHA-256 settled; CBOR reserved | Approved 2026-12-21 |
| D-9 | Post-break unverified flag, re-anchor | Approved 2026-12-21 |

## Appendix A. Requirement Register
65 requirements (43 Rev 0.3 + 19 Rev 0.4 + 3 Rev 0.5, all approved as text 2026-12-22; NV = not yet verified).
Evidence pointers are checkable locations, not conformance claims.
NV = not yet verified.
| IDs | Count | Status / evidence |
|---|---:|---|
| R-4.1.1–4.1.6, R-4.2.1–4.2.3, R-4.3.1–4.3.3 | 12 | Partial: D-3 admission enforced in evidence-core `0355142` (48 tests, Daniel-verified fresh clone at `4851f86`); schema-migration/id-format NV |
| R-5.1.1–5.1.4 | 4 | NV (rules only) |
| R-5.1.5 | 1 | Proposed Rev 0.5, NV |
| R-6.1.1–6.1.9 | 9 | Evidenced: vectors r0.2 17/17 both implementations — evidence-core `0355142`, Go twin operator-pages `46a14c2` (R-6.1.8 cross-implementation on approved vectors) |
| R-6.2.1–6.2.6 | 6 | Evidenced: B.2 arithmetic recomputed 2026-12-21; hash/recompute tests in 48-test suite |
| R-6.3.1–6.3.4 | 4 | Evidenced: chain/genesis/break tests in 48-test suite |
| R-7.1.1–7.1.2 | 2 | Partial: mechanical admission + rejection events evidenced; authority presentation NV |
| R-7.1.3–7.1.5 | 3 | NV (no ratification implementation) |
| R-7.1.6 | 1 | Proposed Rev 0.5, NV |
| R-8.1.1–8.1.2, R-8.2.1–8.2.9 | 11 | Evidenced: replay equivalence all six states, post-break/re-anchor, red-team regressions in 48-test suite |
| R-9.1.1–9.1.2, R-9.2.1–9.2.5 | 7 | Partial: append-only/replay evidenced; retention/checkpoint operation NV |
| R-9.2.6 | 1 | Proposed Rev 0.5, NV |
| R-10.1.1–10.1.4 | 4 | Evidenced: deterministic replay, stored-status ignored, divergence reporting in suite; cross-implementation replay NV |
| **Total** | **65** | §12 items 1–4 evidenced for evidence-core at labeled scope; ratification, retention operation, provenance completeness, payload_ref byte production NV |

## Appendix B. Examples and Vectors (not normative except B.3 file)
B.1 Sample field mapping: `canon`→R-6.2.1, `schema`→R-4.1.2,
`type`→R-4.1.6, `prev`→R-6.3.1, `note`→sample only, not core.
The B.2 sample lacks `id`/`admitted_at`/`payload`/`hash` and does
not satisfy §4.1; canonicalization example only, admission-reject.
B.2 Genesis vector: JCS (157 bytes)
`{"canon":"jcs-sha256-r0.1","note":"genesis","prev":"0000000000000000000000000000000000000000000000000000000000000000","schema":"demo.1","type":"demo.record"}`
SHA-256(prefix ‖ JCS) =
`fdc7fe45bc93e416f55d9042c79e591313ef5b29f78895079dff2b27cb9f7acc`
(recomputed 2026-12-21; no-prefix and literal-backslash-n controls differ).
B.3 Golden vectors: `cag-jcs-sha256-r0.2.vectors.json`, 17 vectors,
SHA-256 `251b4dc3…fce61`, approved file-only 2026-12-21.
B.4 Worked minimal record (D-3): hashed JCS 236 bytes, digest
`e09fddcb070287ec6fd765aed388d7de0be05455c2468ca22d3e2ca50e1a28ab`.

## Appendix C. Glossary
Admission: mechanical acceptance, not endorsement. Ratification:
human decision as its own record. Corrupt: terminal derived state
after integrity break. Re-anchor: record referencing last verified
hash + break, clearing unverified flag forward only. Checkpoint:
additive snapshot, never deletion. PASS: consistency under stated
rules; not identity, truth, approval, enforceability, trusted time.

End of Rev 0.5. APPROVED by Daniel 2026-12-22 (text approval; NV items remain not yet verified).
