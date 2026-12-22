# OP-EVIDENCE-001

**Rev 0.5 (APPROVED 2026-12-22): Framework-Neutral Evidence Contract**

> **APPROVED** by Daniel 2026-12-22, whole document including D-1/D-2
> and R-5.1.5/R-7.1.6/R-9.2.6. Text approval is not implementation
> conformance; register NV items remain not yet verified.

Framework-neutral rules for evidence records, admission, integrity,
ledger linkage, and replay. Shared surface for Evidence Core, EDE,
CAG, OP-LEDGER, and future consumers. Canonical spec + vectors home
(D-6 adopted 2026-12-22); implementation in evidence-core.

## Status
- **Revision:** 0.5 approved (consolidated single text)
- **Canonical serialization (D-8 decided):** JCS (RFC 8785) + SHA-256
- **Vectors:** r0.2 approved file-only 2026-12-21, SHA-256
  `251b4dc3a7e498967dfaf9616d59e63e433ad8dc017b585087762079b31fce61`
- **Not frozen.** Does not supersede QuantumGuard CONTRACT-v1.

## Contents
- [`OP-EVIDENCE-001-Rev0.5.md`](OP-EVIDENCE-001-Rev0.5.md) — approved consolidated text, all sections, Appendix A register
- [`cag-jcs-sha256-r0.2.vectors.json`](cag-jcs-sha256-r0.2.vectors.json) — approved golden vectors (17)
- Earlier revisions/supplement retained in history

## Key rules
- JCS serialization; SHA-256 over prefix ‖ JCS excluding only `hash`;
  `canon` stays in hashed content.
- NFC strings, no duplicate keys, plain integers within ±(2⁵³−1),
  printable ASCII field names, RFC 3339 UTC `Z`, base64url no padding,
  I-JSON rejection.
- D-3 field names normative; unknown top-level fields rejected.
- `prev` ledger-only, genesis exactly 64 zeros.
- Opaque artifacts raw-bytes hashed, referenced `sha-256:<hex>`.
- Status derived by replay; Corrupt terminal; post-break unverified
  until re-anchor; full history retained.

## Related
- [evidence-core](https://github.com/danpennic-sys/evidence-core) — implementation, §12 evidence
- [quantumguard](https://github.com/danpennic-sys/quantumguard) — frozen Ed25519 verifier (CONTRACT-v1)

---
Operator Pages LLC · Danny@operatorpages.com

