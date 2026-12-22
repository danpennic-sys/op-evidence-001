# D-6 Canonical Repo Split — proposed, pending Daniel adoption
Daniel directed "Clean up D6" 2026-12-22. This document records the
cleanup split; final adoption is Daniel's merge word on these PRs.

- **Spec + vectors canonical home: `op-evidence-001`** (this repo)
  - OP-EVIDENCE-001 Rev 0.2 draft (existing), Rev 0.4 sections supplement
    (2026-12-21, draft), vectors `cag-jcs-sha256-r0.2.vectors.json`
    SHA-256 `251b4dc3a7e498967dfaf9616d59e63e433ad8dc017b585087762079b31fce61`
  - Approval scope exactly: vectors r0.2 approved file-only 2026-12-21;
    D-3 field names fixed; D-4/D-5/D-7/D-8/D-9 approved; whole-document
    approval is separate and NOT claimed here.
- **Implementation: `evidence-core`** main `4851f86` (§12 evidence +
  red-team patch merged; 48 tests). Conformance pointer:
  `CONFORMANCE-12.md` in evidence-core. Go twin: operator-pages
  `tools/d3jcs/` at `46a14c2` (R-6.1.8 cross-implementation, 17/17).
- **Consumer: evidence-delta-engine** (delta computation, not admission;
  complete source not on GitHub as last checked — judge only from
  complete source).
- `stripe-service` in evidence-core is a consumer service, excluded
  from the Cargo workspace (code retained, not deleted).

No conformance claim beyond labeled §12 evidence. PASS = consistency
under embedded key, not identity/truth/time.
