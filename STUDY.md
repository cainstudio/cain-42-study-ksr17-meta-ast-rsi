# ksr17-meta-ast-rsi-2026-12-02

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** One sealed study from the E/KSR line. The claim, controls and limits are in the bundle; this repository gives it a single auditable URL.

| | |
|---|---|
| OMEGA seal | OMEGA-000001627 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-12-02T04:04:30Z |
| Merkle root | `45a2521d7a4e6b5dead1805ecf14fc71b07f85047ea836b9d34e9b94b01758b3` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **PARTIAL** |
| Files | 23 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/ksr17-meta-ast-rsi-2026-12-02/`.

## Contents

- `CAIN42_BOUNDED_RSI_PREPRINT.md`
- `CAIN42_BOUNDED_RSI_PREPRINT.tex`
- `KSR17_ADVERSARIAL_REPORT.json`
- `KSR17_COST_LEDGER.json`
- `KSR17_EXTERNAL_REPRODUCTION_PACKAGE/ATTESTATION_TEMPLATE.json`
- `KSR17_EXTERNAL_REPRODUCTION_PACKAGE/EXPECTED.json`
- `KSR17_EXTERNAL_REPRODUCTION_PACKAGE/README.md`
- `KSR17_EXTERNAL_REPRODUCTION_PACKAGE/verify_reproduce_ksr17.py`
- `KSR17_FAILURE_REGISTER.json`
- `KSR17_FORMAL_CERT_RESULTS.json`
- `KSR17_FREEZE.json`
- `KSR17_HYPOTHESIS_REGISTER.json`
- `KSR17_META_AST_RESULTS.json`
- `KSR17_PREREGISTRATION.json`
- `KSR17_REPORT.json`
- `KSR17_REPORT.md`
- `KSR17_REPO_ALGO_RESULTS.json`
- `KSR17_TAMPER_REPORT.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PUBKEY.hex`
- `SIGNATURE.json`
- `verify_ksr17_offline.py`
