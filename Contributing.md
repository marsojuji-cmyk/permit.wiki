# Contributing

## Setup
```bash
git clone https://github.com/marsojuji-cmyk/permit && cd permit
python -m pip install pytest      # tests only; runtime is stdlib
python -m pytest -q               # must stay green (mock rail)
python demo.py                    # must exit 0 with VERIFIED
```

## Doctrine (`.cursor/rules/permit-doctrine.mdc`)
1. Fail closed. On a timeout, an unknown state or a mismatch, no money moves.
2. Amounts are positive integer cents at the authority boundary. No floats.
3. Capture is single-flight and idempotent (`{permit_id}:{auth_id}:capture`).
4. Expiry is checked at check time **and** at release time.
5. Revocation cascades. Completed captures are not voidable.
6. Every attempt is receipted.
7. No success claim without a receipt (a test name, receipt or ledger entry).
8. Delegation never increases total spending power.
9. Approval thresholds are tighten-only.
10. Approval completion re-runs the full check.

Do not change the four clauses unless that is the point of the change. `settlement/verifier.py` stays the only capture caller, and `permit/permit.py` stays free of PayPal imports.

## Pull requests
- Target `main` (protected). CI must pass.
- Ship each behaviour change with a regression test named for the failure it prevents.
- Assert receipts, not just return values.
- Never add credentials, `.env.sandbox`, or live-rail calls to tests.

## Security
Use GitHub **private vulnerability reporting** (Security tab). There is no bug bounty. See `SECURITY.md`.

## License
MIT.
