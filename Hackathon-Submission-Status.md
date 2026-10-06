# Hackathon Submission Status

Source: `docs/submission-checklist.md` at `d7d27d6`, cross-checked against code. **Deadline: Nov 12, 2026, 12:00 pm Pacific.**

Required arc for every artifact: **the problem → the gate → the live proof → what's next.**

| Deliverable | Checklist status | Cross-check at `d7d27d6` |
|---|---|---|
| Functional demo | "Ready", via `python3 demo_six_beat.py --hold` | ⚠️ `--hold` is not a flag (argparse error). `demo_six_beat.py` needs an LLM runner (`PERMIT_GROK_CLI`) or a replay transcript. `python3 demo.py` is the credential- and LLM-free path that works today |
| Demo video (< 3 min) | **Not submitted** | No video URL in the repo. The storyboard is in the checklist. It must say the camera run is the mock rail |
| Text description | **Not submitted** | Paste from the README (which has stale lines, see [Evidence Map](Evidence-Map)) |
| Public code repository | "Publishing is not done here. This checkout's git remote: none" | Stale: the repo is public at `marsojuji-cmyk/permit` |
| PayPal developer platform (sandbox) | "Partial. The six beats have not been run as one sandbox session" | A sandbox launch run is recorded (2026-10-05) with 8 operator beats. Whether it satisfies "one session" for judging: Unknown |
| AI in the product | Met | The agent spends only through `agent/tools.py` → pipeline |
| Working prototype a judge can run | "Met on the mock rail" | True for `demo.py`; see the caveat above for six-beat |
| Documentation | "Partial. Threat model and lifecycle docs still to write" | Still absent: `docs/` has only `sandbox-runbook.md`, `scenarios.md`, `submission-checklist.md` |
| English | Met | — |
| New during Oct 1–Nov 12 | Met | First commit `16281a3` on 2026-10-02 |

## Remaining (from README + checklist)
- Record the video (README target: Nov 8).
- Devpost package (README target: Nov 10).
- Threat model and lifecycle docs.
- Fix the demo command the checklist tells judges to run.
