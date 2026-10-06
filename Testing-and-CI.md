# Testing and CI

## The one command
```bash
python -m pytest -q
```
Mock rail only. No credentials. The only network use is a loopback HTTP server on `127.0.0.1`.

**Result at `d7d27d6`** (2026-10-06, America/Edmonton, Python 3.13.5, pytest 9.1.1): **166 passed in 6.77 s**. `python demo.py`: exit 0.

## Tests per file (collected)
| File | Tests | Covers |
|---|---|---|
| `test_authority_layer.py` | 28 | Four clauses, amount boundaries, e-stop races (P1-1) |
| `test_delegation.py` | 22 | Carves, roll-up, cascade, lineage gate |
| `test_tighten.py` | 19 | Tighten-only rules, cascade, `/tighten` route |
| `test_approval.py` | 17 | Pending, approve, deny, expire, single-use, re-check |
| `test_permit.py` | 13 | Grant, clauses, e-stop |
| `test_settlement.py` | 13 | Verifier, predicates, voids |
| `test_sandbox_client.py` | 12 | Merchant/amount binding, approval polling, `ORDER_ALREADY_AUTHORIZED` recovery (HTTP stubbed) |
| `test_server.py` | 11 | HTTP verbs on an ephemeral port |
| `test_agent.py` | 10 | Agent tools and ACTION parsing |
| `test_flow.py` | 8 | Pipeline, e-stop |
| `test_reconcile.py` | 6 | UNKNOWN convergence |
| `test_sla_escrow.py` | 5 | SLA scenario |
| `test_demo_paths.py` | 2 | `demo.py` and `trace.py` exit clean |
| **Total** | **166** | |

## Known flake
`test_trace_exits_clean` runs `trace.py`, which binds fixed port **8741**. If something else holds 8741 (for example a leftover `server.py --sandbox`), the test can fail or run against the wrong server. The 2026-10-05 launch hit this: 165 passed, 1 failed.

## CI
`.github/workflows/ci.yml` (`ci`). It runs on push and PR to `main`: Ubuntu, Python **3.12**, `pip install pytest`, then `python -m pytest -q`, then `python demo.py`. CodeQL also runs (default setup).

| Commit | `ci` result | When (America/Edmonton) |
|---|---|---|
| `d7d27d6` | success | 2026-10-05 10:33 PM |
| `4f49c85` | success | 2026-10-05 10:21 PM |
| `ea2dcd3` | failure: job **cancelled with 0 steps** (not a test failure) | 2026-10-05 2:30 PM |

## Conventions (`.cursor/rules/testing.mdc`)
- New behaviour ships with a regression test named for the failure it prevents.
- Assert money in integer cents, and assert the receipt exists, not just the return value.
- Mock PayPal at the `settlement/` boundary. The live rail is covered by `scripts/sandbox_smoke.py` and the runbook, never by pytest.
- The minimum supported Python version is Unknown. The checklist says 3.10+, but only 3.12 (CI) and 3.13 (here) were observed.
