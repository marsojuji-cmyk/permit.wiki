# Permit wiki

**Payment authority for AI agents.** An agent never holds raw account access. It spends against a **permit**: an amount cap, a merchant allowlist, an expiry, and a revocation flag. Every decision, allowed or blocked, gets a hash-chained receipt.

- Repo: [marsojuji-cmyk/permit](https://github.com/marsojuji-cmyk/permit) (public, MIT)
- Built for the [PayPal AI Hackathon](https://paypalaihackathon.devpost.com/). Deadline: **Nov 12, 2026, 12:00 pm Pacific**
- Owner: Marcus Richards

> **Last verified:** commit `d7d27d6` · 2026-10-06 (America/Edmonton) · `python -m pytest -q` → **166 passed** (mock rail) · `python demo.py` → exit 0, ledger chain `VERIFIED` (15 receipts)

## Start here
| If you want to… | Read |
|---|---|
| Understand the idea | [Overview and Problem](Overview-and-Problem) |
| See the exact authority rule | [The Four-Clause Gate](The-Four-Clause-Gate) |
| Follow money from attempt to capture | [Spend Pipeline](Spend-Pipeline) |
| Run something in 10 seconds | [Running the Demos](Running-the-Demos) |
| Call the service | [HTTP API Reference](HTTP-API-Reference) |
| Know what is proven and how | [Evidence Map](Evidence-Map) |
| Know what it does *not* do | [Production Boundaries](Production-Boundaries) |

## Status at a glance
| Area | State at `d7d27d6` |
|---|---|
| Test suite (mock rail) | 166 passed locally; CI `ci` run on this commit: success |
| Credential-free demo | `demo.py` and `demo_sla_escrow.py` run offline with no LLM |
| LLM-driven demos | `demo_six_beat.py`, `demo_delegation.py`, `demo_approval.py` need an LLM runner CLI (`PERMIT_GROK_CLI`); `demo_six_beat.py` can replay a saved transcript instead |
| PayPal sandbox | One recorded launch run (2026-10-05) in `runs/`. See [Evidence Map](Evidence-Map) |
| Hackathon package | Demo video and Devpost text not submitted. See [Hackathon Submission Status](Hackathon-Submission-Status) |
