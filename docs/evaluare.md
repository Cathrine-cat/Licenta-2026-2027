# Evaluation Plan

This plan defines what will be measured to demonstrate how the prototype runs on Raspberry Pi 5 and where it has limitations. Targets are initial criteria, not completed results; they will be confirmed or adjusted later on.

## Objectives, metrics, and initial criteria

| Dimension | Metric and unit | Initial criterion | Data and method |
|---|---|---|---|
| Object detection | Precision, recall, F1, and mAP@0.5 | mAP@0.5 ≥ 0.70 for selected classes | At least 300 annotated frames, split by video into a held-out test set; compare predicted boxes with ground truth at IoU 0.5 |
| Event classification | Precision, recall, macro-F1, and false alarms/hour | Macro-F1 ≥ 0.85 and ≤ 0.2 false alarms/hour | At least 60 labelled positive/negative sequences with timestamps; run the same rules on each sequence |
| Edge performance | Effective FPS, p50/p95 inference latency, CPU, RAM, temperature | Average ≥ 10 FPS and p95 latency ≤ 200 ms/frame | Same clips, resolution, and thresholds; three 10-minute runs for CPU-only and AI HAT+ |
| Energy | Average power in W and energy per frame/event in J | Report comparison; initial target of at least 10% lower energy per event on Hailo with no more than a 5 percentage-point mAP decrease | Measure at the Pi input using a USB-C power meter or smart plug; record instrument accuracy and test conditions |
| Alerting and cloud | p50/p95 edge-to-cloud/phone latency and successful-upload rate | p95 ≤ 5 s after event confirmation and ≥ 98% success in 100 events on stable Wi-Fi | Synchronize clocks; record timestamps at edge, Firestore, and client; count retries |
| Continuity | Uptime, RAM growth %, storage used, queued events | Four hours without a stop; stabilized RAM growth <10%; no loss after reconnect | Continuous run with one-minute logs; controlled network interruption and post-reconnect verification |
| PIR and actuators | Correct trigger rate and response time in ms | ≥ 95% correct triggers in agreed test scenarios; local buzzer/LED <1 s after rule confirmation | Run motion/no-motion sequences at fixed distance and angles; time and count triggers manually |

## Datasets and annotation

1. **Object detection:** Record short clips in the planned test space, at the intended camera angle and distance. Extract at least 300 frames containing people, vehicles, and animal classes supported by the model. Annotate bounding boxes manually. Keep frames from one source clip in a single split to avoid near-duplicate leakage between threshold tuning and testing.
2. **Events:** Create at least 60 controlled local sequences covering entry/exit, movement outside the zone, duration below/above the threshold, and negative cases. A human annotator records the sequence label and event start/end time. Use only safe, consented scenarios.
3. **Public benchmarks:** COCO can support initial checks for common detector classes. UCSD, Avenue, ShanghaiTech, and UCF-Crime should only be reported if a separate anomaly-detection experiment is implemented and the protocol and licence of each dataset are followed. Published scores are not results of this prototype.

## Baselines and comparison conditions

- **CPU-only versus AI HAT+:** use the same frames, resolution, thresholds, and rules. Record the weight version, model format, and any quantization; check mAP before and after conversion.
- **PIR-only versus full pipeline:** use PIR-only as a baseline for trigger counts and evaluate the full pipeline against the final event labels. This shows whether video analysis reduces false alarms compared with motion sensing alone.
- Repeat each performance run three times after warm-up. Record ambient temperature, case/cooling, power source and stability, resolution, frame rate, and network conditions.
- Test cloud synchronization in a stable Wi-Fi session and during a network interruption. Locally queued events should synchronize once after reconnection.

## Metric definitions

- Precision = TP / (TP + FP); recall = TP / (TP + FN); F1 = 2 × precision × recall / (precision + recall).
- **Macro-F1** is the mean F1 over event classes, so rare classes are not hidden by the majority class.
- **False alarms/hour** = reported positive events without a real event / hours of negative test video.
- **End-to-end latency** = notification-display timestamp minus rule-confirmation timestamp. Report p50 and p95, not only the mean.
- **FPS** = fully processed frames / measured duration. Report model inference separately from the complete pipeline.
- **Energy/event** = joules used during the measured interval / confirmed events. For wall-plug measurements, state that the value includes the whole board and connected accessories.

## Collection and reporting

Every run will have an ID and preserve the application commit, OS/dependency versions, model weights and licence, camera settings, annotation file, raw CSV/JSON measurements, and test conditions. Graphs will show distributions and variation across runs. Negative results will be reported alongside results that meet targets.

The final report will include the event confusion matrix, detection precision/recall/mAP, p50/p95 latency, FPS, CPU/RAM/temperature, W and J/event, cloud delivery success, dataset limitations, and CPU-only/Hailo comparison. The system will not be described as predicting intent or confirming a real threat.
