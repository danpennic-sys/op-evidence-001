# OP-EVIDENCE-001 Rev 0.4 — Missing Sections, Fixed in Draft
Date: 2026-12-21. Direction: Daniel: "Fix."
Status: **DRAFT supplement to Rev 0.3** (`b5a46acb…d453`). Writes the
sections Rev 0.3 left unwritten (§5, §7, §10, §11, §12, Appendix C) and
folds in D-3 field names, approved vectors r0.2, and approved D-4/D-5/
D-7/D-8/D-9. D-6 remains parked. Document approval as a whole is still
Daniel's separate step. Nothing pushed or frozen.

## 5. Provenance
- R-5.1.1 Every record MUST carry provenance sufficient to answer, from
  the record and its history alone: who submitted it, when it was
  collected (if different from `admitted_at`), and what it references.
  Provenance lives in `metadata` unless a core field is later justified.
- R-5.1.2 Collection time MUST NOT replace `admitted_at` (R-4.1.3).
- R-5.1.3 A record referencing an opaque artifact MUST reference it by
  `payload_ref` = `sha-256:<hex>` over raw bytes (R-6.2.6). A reference
  whose bytes cannot be produced is INDETERMINATE, never PASS.
- R-5.1.4 Provenance assertions are claims inside the hash, not proof of
  identity, truth, or time. PASS means consistency under the stated
  rules, nothing more.

## 7. Authority and Admission (D-7 decided)
- R-7.1.1 Admission is mechanical. The gate (CAG) MUST check form,
  field names (D-3), canonicalization and number/field rules (§6.1),
  hash recomputation (R-6.2.5), and chain linkage (§6.3). Admission
  MUST NOT be presented as endorsement, approval, or truth.
- R-7.1.2 Any submitter MAY submit. Rejection MUST be recorded as an
  event with the failing rule named; rejected material is preserved,
  never silently dropped.
- R-7.1.3 Ratification is human. Only a person MAY record the
  ratified/revoked equivalent states. An AI system MAY examine,
  recompute, and recommend; it MUST NOT ratify alone.
- R-7.1.4 The ratifier MUST NOT be the submitter of the record being
  ratified. Nobody grades their own work.
- R-7.1.5 Authority assertions in `metadata` do not confer authority;
  ratification is itself an appended record referencing the original.

## 8.2 Transitions (D-4, D-9 decided — completing Rev 0.3 §8)
- R-8.2.6 Withdrawn is terminal. Withdrawal is an appended withdrawal
  record referencing the original; the original is never deleted.
- R-8.2.7 Superseded is terminal and requires a successor record naming
  the predecessor it replaces. At most one live successor per record.
- R-8.2.8 Corrupt outranks Withdrawn/Superseded in replay reporting.
- R-8.2.9 Records after a broken link keep their derived state with an
  unverified-history flag until a re-anchor record references the last
  verified hash and the break. Admission after a known break requires
  that re-anchor reference. No silent healing, no retroactive clean.

## 9.2 Retention (D-5 decided — resolving R-9.2.2 vs R-9.2.3)
- R-9.2.4 Full history wins: admitted records MUST NOT be discarded.
  R-9.2.2's discard permission is withdrawn in this revision.
- R-9.2.5 A checkpoint is an additive record carrying the chain-head
  hash and a derived-state hash. A checkpoint never licenses deletion.

## 10. Replay
- R-10.1.1 Replay MUST be deterministic: same event history, same
  derived states, on any conforming implementation.
- R-10.1.2 Replay MUST recompute every hash and link; a stored status
  field, if present, MUST be ignored (R-8.2.2).
- R-10.1.3 Replay MUST report every Corrupt record and every
  unverified-history flag (R-8.2.5, R-8.2.9), and MUST name the first
  break position.
- R-10.1.4 Divergence between two replays of the same history is a
  FAIL of at least one implementation, reported with the first
  differing record — never averaged, never voted away.

## 11. Acceptance Criteria
Each requirement is verified by exactly one named method: inspection,
test, or independent review. The register in the bounded-draft packet
(43 Rev 0.3 requirements) extends to the R-5/R-7/R-8.2.6–9/R-9.2.4–5/
R-10 requirements above, all **not yet verified** except: Appendix B.2
hash arithmetic (recomputed) and vectors r0.2 (17/17, approved).
Acceptance of this document requires Daniel's approval; acceptance of
an implementation requires the §12 evidence.

## 12. Conformance
A conforming implementation MUST produce, as checkable evidence:
1. Vectors r0.2 result, all 17, run against the approved file
   (SHA-256 `251b4dc3…ce61`), not a copy edited to pass.
2. Replay equivalence on a history containing Admitted, Rejected,
   Withdrawn, Superseded, and Corrupt records, plus a post-break
   segment with unverified flags and a re-anchor.
3. Rejection evidence: each §6.1/D-3 rejection rule demonstrated with a
   failing input, preserved as a rejection event.
4. A limits statement in its own words: what PASS does not prove.
Conformance is claimed per revision and per vector-file hash. No
implementation is conformant by assertion, download count, or document
claim. Canonical repository (D-6) remains parked; conformance evidence
may be produced in any repository and judged on the evidence.

## Appendix C. Glossary
- **Admission** — mechanical acceptance into the event store. Not
  endorsement. **Ratification** — human decision recorded as its own
  record. **Corrupt** — terminal derived state after an integrity
  break. **Re-anchor** — record referencing last verified hash + break,
  clearing the unverified-history flag forward, never backward.
  **Checkpoint** — additive snapshot record; never deletion.
  **PASS** — consistency under the stated rules; not identity, truth,
  approval, enforceability, or trusted time.
