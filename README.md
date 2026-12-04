# RTR-2 — composition is not compression

**Status:** `AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED`

Sealed evidence bundle: `rtr2-distillation-2026-12-04`.

- OMEGA seal: **OMEGA-000001957** (ALLOWED)
- Merkle root: `None`

## Verify

```bash
cd bundle
python3 -I verify_rtr2_offline.py .
```

The verifier imports no CAIN code. A seal certifies re-verification at sealing time; it is not an
external review. See `bundle/LIMITATIONS.md` and `bundle/MANIFEST.json`.
