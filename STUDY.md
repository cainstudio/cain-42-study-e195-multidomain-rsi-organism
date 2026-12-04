# e195-multidomain-rsi-organism-2026-11-24

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** One sealed study from the E/KSR line. The claim, controls and limits are in the bundle; this repository gives it a single auditable URL.

| | |
|---|---|
| OMEGA seal | OMEGA-000000145 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-24T17:28:18Z |
| Merkle root | `8ea480c4b133914241c376014f76244244b6c4d00aab13015e668b11f14eb332` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **MULTIDOMAIN_RSI_NOT_FULLY_SUPPORTED** |
| Files | 12 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e195-multidomain-rsi-organism-2026-11-24/`.

## Contents

- `E195_FINAL_REPORT.md`
- `E195_NEGATIVE_RESULTS.md`
- `E195_PREREGISTRATION.json`
- `E195_PREREGISTRATION_FREEZE.json`
- `E195_RESULTS.json`
- `E195_SALTS_REVEALED.json`
- `E195_TAMPER_RESULTS.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PUBLICATION.json`
- `SIGNATURE.json`
- `verify_e195_offline.py`
