# e420x-cross-mission-memory-2026-11-27

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** Cross-mission reuse with an earned-attestation firewall: a signed claim is not an attestation.

| | |
|---|---|
| OMEGA seal | OMEGA-000000576 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-27T15:02:59Z |
| Merkle root | `da1bd8741fa1e132fbf3af25f7c1b76a24fa1b2a890210417b60933d9cb0155c` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **CROSS_MISSION_ATTESTATION_FIREWALL_SUPPORTED** |
| Files | 20 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e420x-cross-mission-memory-2026-11-27/`.

## Contents

- `E420X_ACCEPTANCE_REGISTRY.json`
- `E420X_DEVIATIONS.json`
- `E420X_EXTERNAL_REVIEW_STATUS.json`
- `E420X_FINAL_REPORT.md`
- `E420X_LIMITATIONS.md`
- `E420X_MANIFEST.json`
- `E420X_NEXT_PLAN.md`
- `E420X_OMEGA_SEAL.json`
- `E420X_PREREGISTRATION.json`
- `E420X_PREREGISTRATION_FREEZE.json`
- `E420X_PUBKEY.pem`
- `E420X_PUBLIC_SUMMARY.md`
- `E420X_RUN_REPORT.json`
- `E420X_SIGNED_BODY.json`
- `E420X_TAMPER_RESULTS.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PUBLICATION.json`
- `SALTS.json`
- `verify_e420x_offline.py`
