# Tandem Status

**Updated:** Sun 29 Nov 2026 IST · **Submit target:** Mon 30 Nov 12:00 IST · **Freeze:** Sun 29 Nov 18:00 IST

## Done (on `main`)
- **Gate A passed**: Firebase AI Logic `ONLY_ON_DEVICE` → `inferenceSource: on_device`, online and offline (`eval/results/gate-a-2026-11-26.json`).
- **Engine**: `@tandem/policy` (13 tests, 100% lines), `@tandem/bench` (192 tasks, 10 validators, runner), `@tandem/ai` (explicit InferenceMode, streaming, SDK servedBy), `@tandem/router` (fallback vs escalation, Guard, consent, budgets, SHA-256 receipts, leak test).
- **Guard**: real SHA-256 ledger, wire-level egress capture, Guard Lab 263 cases: 108 → 2 misses.
- **Studio** (9 screens) and **Notes** UI on the lab-notebook design system; command palette, 3-way theme, live Guard scanner; PWA shell; validated palette.
- **Firebase**: App Check, anonymous Auth, Firestore metadata rules + emulator tests (`@firebase/rules-unit-testing` 6.0.0), Remote Config params with real-time listener, hosting site `tandem-hybrid` with CSP.
- **Measurement complete**: calibration (192 runs) + held-out (93 runs) + policy validation committed under `eval/results/` with machine label. README results block regenerated from raw files.
- **Gallery**: Field Instrument redesign (28 Nov): 9 screenshots at 1500x1000 + thumbnail + `certificate-of-calibration.pdf` in `docs/gallery/`, including `09-probe-mid-run.jpg` (real Nano + cloud run, 29 Nov). Remote Config swap shot not captured.
- **Live end-to-end (29 Nov)**: on tandem-hybrid.web.app, Quick probe passed 12/12 on-device (Gemini Nano, first token 1.56 s) and 12/12 cloud (first token 659 ms), App Check via reCAPTCHA Enterprise (Fraud Defense).
- Notes: delete note.
- Docs: README, JUDGE_MAP, DEVPOST, DEMO_SCRIPT, DESIGN, POLICY_RULE, SUBMIT_CHECKLIST.

## In progress
- Nothing blocking submit — all automatable steps done.

## Blocked on owner
1. Video recording, YouTube upload, Devpost form.
2. Optional: pagefile on D: did not attach at boot (Windows fell back to a temp pagefile on C:). Nano runs if only the Nano Chrome (`D:\tools\Chrome-Tandem-Nano.cmd`, profile `D:\chrome-tandem-profile`) is open. A fixed-size D: pagefile (admin) removes the limit.

## Risks
- Laptop memory: Nano (4 GB) + Chrome + builds exceed commit memory; work is sequenced to avoid it.
- Free-tier cloud quota: probe caps cloud calls (Remote Config `probe_max_cloud_calls`).
