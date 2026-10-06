# Evidence Map

What backs each claim, and which rail it ran on. File links are pinned to commit `d7d27d6`.

| Evidence | Kind | Path | What it shows | Caveats |
|---|---|---|---|---|
| Test suite | **Mock rail** | [tests/](https://github.com/marsojuji-cmyk/permit/tree/d7d27d6a3068c233f099355a932a22581bd180a3/tests) | 166 tests: gate, pipeline, delegation, tighten, approvals, reconcile, HTTP, sandbox client (stubbed HTTP) | Never touches PayPal. Re-run for this wiki: 166 passed |
| CI | **Mock rail** | [.github/workflows/ci.yml](https://github.com/marsojuji-cmyk/permit/blob/d7d27d6a3068c233f099355a932a22581bd180a3/.github/workflows/ci.yml) | Runs pytest + `demo.py` on every push/PR to `main` | Python 3.12 only |
| `demo.py` | **Mock rail** | [demo.py](https://github.com/marsojuji-cmyk/permit/blob/d7d27d6a3068c233f099355a932a22581bd180a3/demo.py) | Allow, block, delegate + cascade, chain VERIFIED | Deterministic. Re-run for this wiki: exit 0 |
| `demo_six_beat.py` | **Mock rail** + LLM | [demo_six_beat.py](https://github.com/marsojuji-cmyk/permit/blob/d7d27d6a3068c233f099355a932a22581bd180a3/demo_six_beat.py) | The six beats incl. UNKNOWN → reconcile | Needs an LLM runner or a replay transcript (none committed) |
| `demo_sla_escrow.py` | **Mock rail** | [demo_sla_escrow.py](https://github.com/marsojuji-cmyk/permit/blob/d7d27d6a3068c233f099355a932a22581bd180a3/demo_sla_escrow.py) | Acceptance-signature settlement through a carve | Re-run for this wiki: exit 0 |
| `trace.py` | **Mock rail**, over HTTP | [trace.py](https://github.com/marsojuji-cmyk/permit/blob/d7d27d6a3068c233f099355a932a22581bd180a3/trace.py) | Same gate through `server.py`; an assertion spy proves blocked spends never call authorize | Fixed port 8741 |
| Sandbox launch summary | **Sandbox** (recorded run) | [runs/launch-2026-10-05-summary.md](https://github.com/marsojuji-cmyk/permit/blob/d7d27d6a3068c233f099355a932a22581bd180a3/runs/launch-2026-10-05-summary.md) | 2026-10-05 live run: grant, real 0 CAD capture (COMPLETED), 0 blocked before PayPal, tampered evidence refused, e-stop, UNKNOWN → reconcile → VOIDED. P0 `ORDER_ALREADY_AUTHORIZED` fix | Narrative written by the operator. Contains sandbox account identifiers |
| Sandbox launch ledger | **Sandbox** (export) | [runs/launch-2026-10-05-ledger.json](https://github.com/marsojuji-cmyk/permit/blob/d7d27d6a3068c233f099355a932a22581bd180a3/runs/launch-2026-10-05-ledger.json) | 34 receipts; recorded `chain.ok: true` | Hashes are truncated to 12 chars, so the chain cannot be re-verified from this file. Seq 2–7 are `trace.py` receipts that leaked in through the port collision |
| Sandbox runbook | **Procedure** + **API observations** | [docs/sandbox-runbook.md](https://github.com/marsojuji-cmyk/permit/blob/d7d27d6a3068c233f099355a932a22581bd180a3/docs/sandbox-runbook.md) | Scripted integrated run; Oct 2 spike facts (payee `merchant_id` on orders, approval-page stall) | The Oct 2 spike scripts were removed from the tree |
| Sandbox client tests | **Mock** (stubbed HTTP) | [tests/test_sandbox_client.py](https://github.com/marsojuji-cmyk/permit/blob/d7d27d6a3068c233f099355a932a22581bd180a3/tests/test_sandbox_client.py) | Binding, approval polling, `ORDER_ALREADY_AUTHORIZED` recovery | Pins behaviour, not live PayPal |
| Smoke script | **Sandbox** (procedure) | [scripts/sandbox_smoke.py](https://github.com/marsojuji-cmyk/permit/blob/d7d27d6a3068c233f099355a932a22581bd180a3/scripts/sandbox_smoke.py) | One-command rail check, void-only | No recorded output in the repo |
| CLIMB score | **Self-assessment** | [CLIMB-SCORE.md](https://github.com/marsojuji-cmyk/permit/blob/d7d27d6a3068c233f099355a932a22581bd180a3/CLIMB-SCORE.md) | 85/100, self-scored | Cites a commit not found in the repo. See below |

## How the sandbox run lines up with the runbook
The launch ran the runbook's checks but in a different order and numbering (8 operator beats). Its ledger has an `E-STOP` receipt but no `REVOKED_CASCADE`, so no subtree cascade appears in the sandbox record. The cascade is proven on the **mock** rail only.

## Known stale statements
- README "Which evidence is which" says the integrated sandbox run is "not a recorded artifact yet". `runs/launch-2026-10-05-*` now exists.
- `settlement/paypal_client.py` docstring says "the recorded video uses sandbox mode". The submission checklist says the recording is the mock rail.
- `CLIMB-SCORE.md` says it was scored at `1704a2c`. That object does not exist in the repo (HEAD is `d7d27d6`).
