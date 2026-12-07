# OP-EVIDENCE-001

**Rev 0.2: Framework-Neutral Evidence Contract**

> **DRAFT PROPOSAL** — Not technical authority or repository proof.

Framework-neutral rules for evidence records, admission, integrity, ledger linkage, and replay. Shared surface for Evidence Core, EDE, CAG, OP-LEDGER, and future consumers.

## Status

- **Revision:** 0.2
- **Status:** Draft proposal
- **Canonical serialization (proposed):** JCS (RFC 8785) + SHA-256
- **Not frozen.** Does not supersede QuantumGuard CONTRACT-v1.

## Contents

- [`OP-EVIDENCE-001-Rev0.2.md`](OP-EVIDENCE-001-Rev0.2.md) — full draft (Section 6 rewritten with proposed JCS rules and integrity fixes)
- Gap analysis and earlier revisions available on request

## Key proposed rules (Section 6)

- Structured records serialized with JCS; hashed with SHA-256 of the canonical form **excluding** the integrity field.
- NFC strings, no duplicate keys, integers only within ±(2³⁵−1), ASCII field names, RFC 3339 UTC timestamps, base64url binary.
- Domain-separation prefix on the hashed preimage.
- Previous-record hash is **MUST** for ledger chains.
- Opaque artifacts keep raw-bytes hashing and are referenced by digest.

## Open items remaining

- Timestamp clarification (admission vs collection)
- Named failure state for broken integrity
- Retention / checkpoint semantics
- Transition rules for Withdrawn / Superseded
- Appendix B example records

## Related

- [evidence-core](https://github.com/danpennic-sys/evidence-core) — implementation-side crate
- [quantumguard](https://github.com/danpennic-sys/quantumguard) — frozen Ed25519 verifier (CONTRACT-v1)

---

Operator Pages LLC · Danny@operatorpages.com
