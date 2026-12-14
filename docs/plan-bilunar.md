# Biweekly Work Plan

| Interval | Objective | Tasks | Evidence/deliverable | Status |
|---|---|---|---|:---:|
| 01 / W1–W2 | Topic and architecture | Define the MVP; specify edge-cloud data flow; list components and risks | [Project description](proiect.md), architecture diagram | F |
| 02 / W3–W4 | Literature review, papers 1–5 | Search in English; prepare notes on review and foundational methods | [Literature review](literatura.md), notes 1–5 | F |
| 03 / W5–W6 | Literature review, papers 6–11 | Follow citations; prepare notes on VAD, tracking, and edge deployment | [Literature review](literatura.md), notes 6–11 | F |
| 04 / W7–W8 | Synthesis and positioning | Compare metrics and limitations; define contribution and design decisions | [Comparison and positioning](literatura.md) | F |
| 05 / W9–W10 | Detailed design | Confirm bill of materials; draw GPIO circuit; define event schema and cloud permissions | Updated diagram, final BOM, and JSON/Firestore schema | N |
| 06 / W11–W12 | Prototype and environment setup | Install OS, camera, cooling, and HAT; confirm supported versions | Setup log, test capture, installed versions | N |
| 07 / W13–W14 | Core implementation | Picamera2 capture, PIR trigger, rolling buffer, and local logging | Working commit and controlled test clip | N |
| 08 / W15–W16 | Detection integration | Select/convert model; run CPU and Hailo on sample frames | Model configuration, FPS/latency log, and pilot mAP | N |
| 09 / W17–W18 | Event rules | Temporary tracker; polygon zone, duration, schedule, and PIR debounce | Local-sequence tests and pilot confusion matrix | N |
| 10 / W19–W20 | Finalize test plan | Prepare annotated set and scenarios; calibrate metrics | Updated [evaluation plan](evaluare.md), versioned annotations | N |
| 11 / W21–W22 | Preliminary testing | Measure precision, false alarms, latency, energy, and temperature | Raw CSV/JSON and first plots | N |
| 12 / W23–W24 | Optimization | Reduce load; tune resolution, frame rate, and storage; check licences | Before/after comparison and reproducible configuration | N |
| 13 / W25–W26 | Comparative experiments | Test CPU/Hailo and PIR-only/full pipeline under equivalent conditions | Comparison tables and logs for all runs | N |
| 14 / W27–W28 | Results analysis | Calculate final metrics; analyze errors and limits; verify offline sync | Analysis notebook/script and results section | N |
| 15 / W29–W30 | Writing and figures | Write contribution, architecture, and experiments; prepare figures | Draft, diagrams, and cleaned references | N |
| 16 / W31–W32 | Validation, review, and handover | Supervisor review; fix documented issues; archive reproducible version | Final release/commit, setup guide, and submitted documentation | N |

## Before each meeting

- Update status and evidence for the current interval.
- Prepare one to three questions or technical blockers.
- Record supervisor decisions and turn them into tasks for the next two weeks.

N = not started; L = in progress; F = finished. Add exact dates, meeting feedback, and plan changes as work proceeds.
