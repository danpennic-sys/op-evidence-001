**OP-EVIDENCE-001**

**Rev 0.2: Framework-Neutral Evidence Contract**

*DRAFT PROPOSAL --- Not technical authority or repository proof*

*Section 6 rewritten with proposed JCS rules and integrity fixes*

0\. Document Control

-   ID: OP-EVIDENCE-001

-   Revision: 0.2

-   Status: Draft proposal

-   Change log: Rev 0.2 --- Section 6 rewritten (JCS proposed rules + circular-integrity, hash-vs-signature, linkage, and failure-state fixes). Remaining defects from review noted as open.

*Statement: This is a working draft. It is not technical authority, not repository proof, and does not freeze any implementation. JCS rules in Section 6 are proposed pending approval.*

1--5. Purpose, Definitions, Architecture, Record Structure, Provenance

Carried forward from Rev 0.1 with the following notes from review:

-   R-4.1.3 timestamp: clarify as admission time (UTC, RFC 3339) for replay determinism; collection time remains optional provenance. (Open item)

-   R-4.1.5: revised in Section 6 to require a hash (not signature) computed over the record excluding the integrity field.

-   Framework metadata remains external only (R-4.2.1 / R-4.3.3).

6\. Integrity (Rev 0.2 --- Proposed JCS Rules)

*Proposed choice pending approval. Structured records use JSON Canonicalization Scheme (JCS, RFC 8785) + SHA-256. Opaque artifacts retain raw-bytes hashing.*

6.1 Canonical Serialization (JCS)

1.  R-6.1.1 Structured records MUST be serialized with JCS (RFC 8785) to produce a deterministic UTF-8 byte sequence.

2.  R-6.1.2 All strings MUST be in Unicode Normalization Form C (NFC). Admission MUST reject non-NFC input.

3.  R-6.1.3 Duplicate object keys MUST be rejected at admission. Parsers that silently keep the last key are non-conformant.

4.  R-6.1.4 Floating-point numbers are forbidden in records. Integers MUST be within the range ±(2^53 − 1). Larger or precise values MUST be carried as strings.

5.  R-6.1.5 Field names MUST be restricted to printable ASCII to avoid UTF-16 code-unit sort differences outside the BMP.

6.  R-6.1.6 Timestamps MUST be RFC 3339 UTC strings (e.g., 2026-12-06T22:44:00Z).

7.  R-6.1.7 Binary fields MUST be base64url-encoded strings (no padding).

8.  R-6.1.8 Two conforming implementations MUST produce identical JCS byte sequences for the same logical record (excluding the integrity field).

6.2 Hash and Integrity Value

9.  R-6.2.1 A Record MUST contain a cryptographic hash of its canonical form. For Rev 0.2 the algorithm is SHA-256; the algorithm identifier MUST be stored in the record.

10. R-6.2.2 The hash MUST be computed over the JCS serialization of the record with the integrity field excluded (to avoid circularity).

11. R-6.2.3 Domain separation: the hashed preimage MUST be prefixed with a record-type and schema-version identifier (e.g., "OP-EVIDENCE-RECORD-v1\\n" + JCS bytes) so that a hash from one record type cannot be replayed as another.

12. R-6.2.4 The system MUST reject a record whose recomputed hash does not match the stored integrity value.

13. R-6.2.5 Opaque artifacts continue to use raw-bytes hashing (as in QuantumGuard CONTRACT-v1) and are referenced from the record by digest only.

6.3 Linkage and Tamper Detection

14. R-6.3.1 When records form a chain or ledger, each record (except the genesis record) MUST include the hash of the previous record's canonical form.

15. R-6.3.2 Any modification to a prior record MUST be detectable by recomputing the chain of integrity values.

16. R-6.3.3 Detection of a broken integrity link MUST result in a well-defined failure state (Rejected or a new Corrupt/Invalid state --- see open items).

*Acceptance: Cross-implementation JCS golden vectors; circular-hash exclusion tests; domain-separation prefix tests; chain verification tests; deliberate mutation and rejection tests. Constraints enforced at CAG admission so replay never encounters a non-canonical record.*

6.4 Future Profile

CBOR deterministic encoding (RFC 8949 §4.2) is reserved as a future profile and is not part of Rev 0.2.

7--13. Remaining Sections and Open Items

Carried forward from Rev 0.1. The following review defects remain open and are not resolved in this revision:

-   Retention vs full history (R-9.2.2 vs R-9.2.3) --- checkpoint form undefined.

-   Withdrawn and Superseded states (R-8.1.1) lack transition rules; withdrawal semantics still open (OD-13.3).

-   Failure state for broken integrity not yet named in Section 8.

-   Mapping of example fields (canon, schema, type, prev, note) to required fields still to be shown in Appendix B.

-   OD-13.2 updated: JCS + SHA-256 is now the proposed (not settled) choice.

*End of Draft 0.2 --- Section 6 rewritten with proposed JCS rules and the four highest-priority integrity fixes. Remaining review items left open for the next pass.*
