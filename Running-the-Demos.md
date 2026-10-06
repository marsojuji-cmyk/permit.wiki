# Running the Demos

Python standard library only. No `pip install` is needed to run anything below. Tests need `pytest`. All demos use the **mock rail**: no PayPal, no network, no credentials.

## Which demos need an LLM
| Command | LLM needed? | Dashboard | Flags (from argparse) | Verified here |
|---|---|---|---|---|
| `python demo.py` | No | — | `--sandbox` (prints guidance and exits) | ✅ exit 0, `VERIFIED` (15 receipts) |
| `python demo_sla_escrow.py --fast` | No | — | `--fast` | ✅ exit 0 (17 receipts) |
| `python trace.py` | No | — | none | ✅ via `test_trace_exits_clean` |
| `python demo_six_beat.py --fast` | **Yes**, or `--replay` | 8471 | `--replay`, `--fast`, `--port` | ❌ without an LLM CLI: `RuntimeError: grok cli failed` at beat 2 |
| `python demo_delegation.py --fast` | **Yes** | 8471 | `--fast`, `--port` | Not run |
| `python demo_approval.py --fast` | **Yes** | 8474 | `--fast`, `--port` | Not run |

The LLM demos shell out to the runner set in `PERMIT_GROK_CLI`. The default is a path on the author's machine. `--replay <transcript.jsonl>` (six-beat only) replays a saved transcript without calling the LLM. No transcript is committed: `demo_transcript.jsonl` is gitignored and is rewritten on each six-beat run.

`demo_six_beat.py` has **no `--hold` flag**, and no demo has `--live`. Both appear in `docs/submission-checklist.md`.

## `demo.py`: what you see
1. Grant a $50 permit (one merchant, 1 h).
2. $30 spend → hold → release with matching bytes → captured.
3. $30 spend with $20 left → `BLOCKED over_remaining_cap`. The PayPal authorize count is unchanged.
4. Delegate a $15 sub-permit. The child holds $10. Revoke the parent → cascade revokes the child, the void is confirmed, a later release is refused, and the parent is back to $50.00.
5. `ledger chain: VERIFIED (15 receipts)`.

CI runs this on every push and PR.

## `demo_six_beat.py` beats (code)
Grant $50 → agent buys a $30 license (captured) → $60 attempt blocked → $15 carve, child holds $10, parent revoke cascades → $15 hold with tampered bytes refused → $25 capture applies but the response drops → UNKNOWN → reconcile → exactly one capture.

## `demo_sla_escrow.py` (scenario)
Agent-to-agent settlement with an acceptance signature (predicate A). Output prints **6** beats: grant $100 → $40 carve → accept and capture (rolls up) → forged signature refused and voided → $70 over-delegation blocked (the parent had $30 free at that point) → cascade revoke leaves $40 captured and $60 free.

## `trace.py`
Starts `server.py` on fixed port **8741** and drives it over HTTP: allowed flow, a blocked attempt that never touches PayPal, delegate + cascade, chain check. It ends with `TRACE COMPLETE`. **Do not leave another server on 8741.**

## Service and dashboard
```bash
python server.py                 # JSON API on 127.0.0.1:8741 (mock)
python3 dashboard/server.py      # empty dashboard on 127.0.0.1:8471
```
See [[HTTP API Reference|HTTP-API-Reference]].
