# Tandem — demo video script (as recorded)

**Length:** 2:56 · **Platform:** Web (Chrome) · **Footage:** real, recorded on 29 Nov 2026 on the author's laptop (Intel i5-1334U, Iris Xe, 16 GB, Chrome 158, Gemini Nano in a dedicated Chrome profile) against the live site https://tandem-hybrid.web.app · **Captions:** English subtitle file uploaded to YouTube · **Data:** synthetic only

Waiting time for the on-device model is sped up in the edit and every sped-up segment carries an on-screen speed label. Nothing is simulated.

| Time | On screen | Voiceover |
|---|---|---|
| 0:00 | Landing page hero → **Open Tandem Studio** → Overview (94% held-out result) | Every hybrid AI app hardcodes a guess: short prompts on-device, long ones to the cloud. Nobody measures it. Tandem does. |
| 0:10 | **Probe**: Quick · 12 tasks, both lanes stream | Tandem Studio races the same tasks on Gemini Nano, running locally in Chrome, and on Gemini in the cloud — both through Firebase AI Logic, with App Check guarding every cloud call. Deterministic validators score each answer. |
| 0:29 | Network taken offline mid-run; status shows **offline**; the on-device lane keeps streaming (2×) | The cloud finished all twelve in under a second each. Now I take the laptop offline. Nano keeps writing — the work never leaves this machine. |
| 0:40 | Run completes (14.6×): local 11 of 12, cloud 12 of 12, quality retained 99% | Result: Nano passes eleven of twelve, at ninety-nine percent of cloud quality. But its first token takes two seconds, not six hundred milliseconds. |
| 0:51 | **Frontier** → Reference run → evidence drawer for Classify S (100% vs 100%, p95 10.3 s > 8 s) | So the real question is where. The Frontier plots 192 calibration runs from this laptop. Open any point: Classify-short matches the cloud at a hundred percent — but its p95 is ten point three seconds, over the eight-second budget, so it stays cloud. The thresholds were fixed before any data. |
| 1:11 | **Policy** certificate: 8 s budget → 0 local-first; 30 s budget → 21 of 24; **Use on this device** | Tandem compiles that evidence into a routing policy, issued as a certificate. For interactive work on this laptop, nothing goes local. Give background work thirty seconds, and twenty-one of twenty-four cells run on-device. One click applies it; Deploy ships it to every user through Remote Config. |
| 1:31 | **Notes** → Design review notes → Summarise → ON-DEVICE stamp, evidence line, 0 bytes left | Tandem Notes runs on that policy. Summarise is routed on-device: Gemini Nano writes it, the margin quotes the evidence behind the decision, and the receipt says zero bytes left this laptop. |
| 1:50 | Invoice note: identifiers found on-device → Translate to Hindi | This invoice is different. Tandem Guard finds an account number, a UPI ID, a name and a phone number — on-device. I ask for Hindi. |
| 2:01 | Held on device → consent dialog with the exact redacted payload → **Send redacted** → CLOUD · REDACTED, values restored locally | Nano can't finish Hindi in time, so the note is held. Nothing is sent. Tandem asks for consent and shows exactly what would leave: placeholders, not identifiers. I approve. The cloud translates, and the real numbers are restored only on my device. |
| 2:23 | **Receipts** → Verify chain → Tamper test (chain broken at the edited receipt) | Every decision gets a receipt — route, reason, bytes that left — chained with SHA-256. Verify it. Alter one record, and the chain breaks. |
| 2:33 | **Guard Lab** scoreboard (263 cases, 2 missed) → **Atlas** (live Firestore counts) | We attack our own redactor: two hundred sixty-three disguised identifiers; two still leak, and we show them. The Hybrid Atlas is an anonymous, opt-in Firestore map of which devices can really run local AI. |
| 2:46 | Overview (94%) → end card with URL and repository | On ninety-three unseen tasks, Gemini Nano passed ninety-four percent on a laptop GPU. Quality isn't the problem. Speed decides the rest. Tandem: measure, don't guess. |

Every number on screen comes from the live app or from `eval/results/`.
