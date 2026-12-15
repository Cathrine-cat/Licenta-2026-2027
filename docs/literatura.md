# Literature Review

## Comparative synthesis

| Article, title, year, DOI | Method / technology | Metrics / results | Limitation / relevance |
|---|---|---|---|
| Sabri & Li (2021), “Low-cost intelligent surveillance system based on fast CNN,” [DOI 10.7717/peerj-cs.402](https://doi.org/10.7717/peerj-cs.402) | Saliency + Faster R-CNN/MobileNet; Pi 3; HC-SR04 | 99.1% accuracy at 0.71 s for 1 person; 91% at 1.98 s for 9 persons | Scenario-specific accuracy; Low-cost system |
| Girirajan et al. (2026), “AI-Based Smart Surveillance System Using Raspberry Pi and Embedded Vision,” [DOI 10.1109/ICASS69550.2026.11547718](https://doi.org/10.1109/ICASS69550.2026.11547718) | Adaptive YOLOv5/CNN; Pi, camera, PIR/ultrasonic, local alarms | 96.8% accuracy | ... |
| Nguyen et al. (2021), “YOLO Based Real-Time Human Detection for Smart Video Surveillance at the Edge,” [DOI 10.1109/ICCE48956.2021.9352144](https://doi.org/10.1109/ICCE48956.2021.9352144) | YOLOv2 + residual blocks/MSPP/NNPACK; Pi 3B | ~2 FPS; 95.05% INRIA and 96.81% Penn-Fudan accuracy; COCO AP 61.18%; FNR 13.5%, FPR 2.3% | Human-only and low frame rate; useful edge speed/quality baseline |
| Sabri et al. (2018), “Design and Implementation of an Embedded Smart Intruder Surveillance System,” [DOI 10.1051/matecconf/201815006019](https://doi.org/10.1051/matecconf/201815006019) | Raspberry Pi, PIR/camera, Wi-Fi, alert circuit, remote image access | Recognition reported up to 95% at 1 m and down to 40% at 6 m; alerts 86–97%; <1 s response | Small, lighting/distance-dependent test; relevant sensing/alert architecture, not modern object detection |
| Anand & Kumawat (2021), “Object detection and position tracking in real time using Raspberry Pi,” [DOI 10.1016/j.matpr.2021.06.437](https://doi.org/10.1016/j.matpr.2021.06.437) | OpenCV contours, shape features, centroid displacement; Pi camera | Position sampled every 5 s; tested against 14 cm and 19 cm reference lengths | Simple controlled shape measurement, not semantic surveillance or behaviour classification |
| Redmon et al. (2016), “You Only Look Once: Unified, Real-Time Object Detection,” [DOI 10.1109/CVPR.2016.91](https://doi.org/10.1109/CVPR.2016.91) | Single-stage YOLO detector; PASCAL VOC | VOC 2007 mAP 63.4% at 45 FPS; Fast YOLO 52.7% at 155 FPS | GPU benchmark, not Pi; establishes the detection speed–accuracy trade-off |
| Bewley et al. (2016), “Simple Online and Realtime Tracking,” [DOI 10.1109/ICIP.2016.7533003](https://doi.org/10.1109/ICIP.2016.7533003) | SORT: Kalman filter + Hungarian assignment with IoU matching; MOT15 | MOTA 33.4%, MOTP 72.1%; tracker component 260 Hz | Depends on detector quality and can lose IDs under occlusion; supports temporary track IDs |
| Sultani et al. (2018), “Real-World Anomaly Detection in Surveillance Videos,” [DOI 10.1109/CVPR.2018.00678](https://doi.org/10.1109/CVPR.2018.00678) | Weakly supervised multiple-instance learning; UCF-Crime | ROC-AUC 75.41%; reported false-alarm rate 1.9% | Clip labels do not localize events precisely; helps distinguish anomaly recognition from explicit zone rules |
| Barthélemy et al. (2019), “Edge-Computing Video Analytics for Real-Time Traffic Monitoring in a Smart City,” [DOI 10.3390/s19092048](https://doi.org/10.3390/s19092048) | YOLOv3 + SORT on Jetson TX2; sends aggregate metadata | 19.57 FPS; mean count accuracy 69%; median relative error 33% | Traffic/counting task and crowded-scene errors; relevant edge-to-dashboard/privacy pattern |
| Watanabe et al. (2023), “Software Aging in a Real-Time Object Detection System on an Edge Server,” [DOI 10.1145/3555776.3577717](https://doi.org/10.1145/3555776.3577717) | YOLOv5 on Pi 4 4GB; long-run resource study | Monitoring stopped after mean 24.11/44.56/115.36 h at 160/320/640 px | Storage exhaustion/resource aging; supports bounded logs and sustained-operation tests |
| Pereira & Chaari (2025), “A Look into the Performance of the Raspberry Pi AI HAT+ for Computer Vision Applications,” [DOI 10.1109/ICCSP64183.2025.11089235](https://doi.org/10.1109/ICCSP64183.2025.11089235) | YOLOv8 on Pi 5 CPU vs AI HAT+ Hailo-8 | >80% improvement in inference-related measures; ~2 W lower power; lower CPU use | Model/configuration-specific; directly motivates the proposed CPU/HAT comparison |

## Reading notes

### 1. Sabri and Li (2021) — low-cost intelligent surveillance

**Reference:** Z. S. Sabri and Z. Li, “Low-cost intelligent surveillance system based on fast CNN,” *PeerJ Computer Science*, 7:e402, 2021. [DOI](https://doi.org/10.7717/peerj-cs.402)

The paper addresses missed events and slow manual review. Its Python system uses an HC-SR04 sensor to trigger a camera, saliency processing to focus on relevant image regions, and Faster R-CNN with MobileNet features and transfer learning. It was tested on a Raspberry Pi 3 and Intel NUC; training data included 3,450 human images and 10,014 weapon images. On Pi, authors report 99.1% human-recognition accuracy in 0.71 s for one person and 91% in 1.98 s for nine. Results vary substantially by scene; the paper does not report standard precision, recall, F1, IoU, or mAP.

### 2. Girirajan et al. (2026) — Raspberry Pi smart surveillance

**Reference:** B. Girirajan, S. Prabu et al., “AI-Based Smart Surveillance System Using Raspberry Pi and Embedded Vision,” *2026 International Conference on Intelligent Computing and Automation for Sustainable Solutions*, 2026. [DOI](https://doi.org/10.1109/ICASS69550.2026.11547718)

The IEEE abstract describes adaptive YOLOv5/CNN thresholds and multi-scale prediction, using camera, PIR and ultrasonic sensors, local buzzer/LED/LCD alerts, and the DCSASS dataset. It reports 96.8% detection accuracy and “low latency,”...

### 3. Nguyen et al. (2021) — YOLO human detection at the edge

**Reference:** H. H. Nguyen, T. N. Ta, N. C. Nguyen, V. T. Bui, H. M. Pham, and D. M. Nguyen, “YOLO Based Real-Time Human Detection for Smart Video Surveillance at the Edge,” *2020 IEEE Eighth International Conference on Communications and Electronics*, 2021, pp. 439–444. [DOI](https://doi.org/10.1109/ICCE48956.2021.9352144)

The authors modify YOLOv2 with residual blocks and multiple spatial-pyramid-pooling blocks, then use NNPACK to accelerate CPU inference. On Raspberry Pi 3B, the detector runs at about 2 FPS. Reported human accuracy is 95.05% on INRIA and 96.81% on Penn-Fudan; COCO human AP is 61.18%. One comparison reports 13.5% false negatives and 2.3% false positives. It detects people only, so it does not evaluate tracking, event rules, or cloud notification.

### 4. Sabri et al. (2018) — embedded smart intruder surveillance

**Reference:** N. Sabri, M. S. Salim, S. Fouad, S. Alwee Aljunid, F. T. Al-Dhief, and C. B. M. Rashidi, “Design and Implementation of an Embedded Smart Intruder Surveillance System,” *MATEC Web of Conferences*, 150, 06019, 2018. [DOI](https://doi.org/10.1051/matecconf/201815006019)

This low-cost Raspberry Pi surveillance system combines camera capture, PIR sensing, wireless communication, an alarm circuit, and remote image access. The paper describes image/face recognition rather than a modern multi-class detector. Recognition was tested on 30 images and warning behaviour on 100; results depend strongly on distance and lighting. The body reports 95% recognition at 1 m, falling to 40% at 6 m, while its abstract also summarizes 95% and 83% within its stated operating range. The limited sample and differing figures make the result unsuitable as a general accuracy claim.

### 5. Anand and Kumawat (2021) — object detection and position tracking

**Reference:** G. Anand and A. K. Kumawat, “Object detection and position tracking in real time using Raspberry Pi,” *Materials Today: Proceedings*, 47(11), 3221–3226, 2021. [DOI](https://doi.org/10.1016/j.matpr.2021.06.437)

The system uses an OpenCV contour/shape method and a Raspberry Pi camera. It estimates object displacement from centroid coordinates sampled every five seconds, with controlled tests using 14 cm and 19 cm reference lines. The accessible publisher record does not provide a standard detection score such as precision, recall, F1, or mAP, nor a detailed displacement-error distribution. It is relevant to simple position tracking but does not recognize semantic object classes or surveillance events.

### 6. Redmon et al. (2016) — YOLO object detection

**Reference:** J. Redmon, S. Divvala, R. Girshick, and A. Farhadi, “You Only Look Once: Unified, Real-Time Object Detection,” *CVPR*, 2016, pp. 779–788. [DOI](https://doi.org/10.1109/CVPR.2016.91)

YOLO frames detection as one neural network predicting boxes and class probabilities from the full image in one pass. On PASCAL VOC 2007, the paper reports 63.4% mAP at 45 FPS for the base model and 52.7% mAP at 155 FPS for Fast YOLO. These results establish a useful speed/accuracy comparison, but use GPU hardware and do not demonstrate Raspberry Pi performance. The paper also notes localization errors relative to slower detectors.

### 7. Bewley et al. (2016) — SORT multi-object tracking

**Reference:** A. Bewley, Z. Ge, L. Ott, F. Ramos, and B. Upcroft, “Simple Online and Realtime Tracking,” *ICIP*, 2016, pp. 3464–3468. [DOI](https://doi.org/10.1109/ICIP.2016.7533003)

SORT associates detections between frames using a Kalman filter, IoU-based costs, and the Hungarian algorithm. On MOTChallenge 2015, the paper reports 33.4% MOTA and 72.1% MOTP; the tracker component updates at 260 Hz on an Intel i7, not on a Raspberry Pi. Replacing the detector improved MOTA by up to 18.9 percentage points in the reported comparison. SORT is lightweight, but detector errors and occlusion can cause identity switches.

### 8. Sultani et al. (2018) — surveillance anomaly detection

**Reference:** W. Sultani, C. Chen, and M. Shah, “Real-World Anomaly Detection in Surveillance Videos,” *CVPR*, 2018, pp. 6479–6488. [DOI](https://doi.org/10.1109/CVPR.2018.00678)

This work uses multiple-instance learning to learn anomaly scores from UCF-Crime clips labelled at video level rather than frame by frame. The dataset contains 1,900 clips, about 128 hours, and 13 event types. The paper reports 75.41% ROC-AUC and a 1.9% false-alarm rate. Weak clip labels make precise event localization difficult, and a learned anomaly score is not equivalent to a validated rule such as a person entering a configured zone.

### 9. Barthélemy et al. (2019) — edge video analytics

**Reference:** J. Barthélemy, N. Verstaevel, H. Forehead, and P. Perez, “Edge-Computing Video Analytics for Real-Time Traffic Monitoring in a Smart City,” *Sensors*, 19(9), 2048, 2019. [DOI](https://doi.org/10.3390/s19092048)

YOLOv3 detection and SORT tracking run on a Jetson TX2, while only aggregate metadata are sent to the dashboard. On Oxford Town Centre footage, the reported system reaches 19.57 FPS, mean count accuracy of 69%, and 33% median relative error. The paper demonstrates a privacy-conscious edge-to-dashboard design, but crowded scenes and occlusions reduce counting quality. Its count accuracy is not the same metric as object-detection mAP.

### 10. Watanabe et al. (2023) — long-run reliability on Raspberry Pi

**Reference:** K. Watanabe, F. Machida, E. Andrade, R. Pietrantuono, and D. Cotroneo, “Software Aging in a Real-Time Object Detection System on an Edge Server,” *Proceedings of the ACM Symposium on Applied Computing*, 2023, pp. 671–678. [DOI](https://doi.org/10.1145/3555776.3577717)

The study runs YOLOv5 on a Raspberry Pi 4 with 4 GB using RTSP video and image inputs of 160, 320, and 640 pixels. It observes memory/resource aging and storage exhaustion: the monitoring process stopped after mean durations of 24.11, 44.56, and 115.36 hours for the tested settings. The result motivates storage caps, log rotation, and sustained testing; it does not compare detection accuracy.

### 11. Pereira and Chaari (2025) — Raspberry Pi AI HAT+

**Reference:** G. P. Pereira and M. Z. Chaari, “A Look into the Performance of the Raspberry Pi AI HAT+ for Computer Vision Applications,” *11th International Conference on Communication and Signal Processing*, 2025, pp. 1620–1625. [DOI](https://doi.org/10.1109/ICCSP64183.2025.11089235)

The authors compare YOLOv8 on Raspberry Pi 5 CPU and AI HAT+ Hailo-8 while measuring inference, power, temperature, memory, and CPU utilization. They report gains above 80% in inference-related measures, about 2 W lower power, and reduced CPU utilization. The results are model/configuration-specific and do not validate event rules or alerts, but directly support the planned CPU-only versus accelerator experiment.

## Existing work and research gap

### What existing systems establish

Research on intelligent surveillance has established practical approaches for triggering capture, detecting objects on embedded devices, tracking objects across frames, recognizing anomalous activity, and sending compact results from edge devices to dashboards. Studies using Raspberry Pi and other edge hardware show that useful vision processing can run close to the camera, while YOLO and SORT provide widely used foundations for detection and tracking. Long-run reliability and accelerator studies also show that system performance depends on sustained resource use and hardware configuration, not detection speed alone.

### Gap addressed by this project

An opportunity remains to bring these capabilities together and evaluate them as one edge-to-cloud surveillance workflow on Raspberry Pi 5. This project will deliver a working system that connects PIR-triggered video capture, on-device detection and tracking, configurable zone events, local alerts, cloud event storage, and a responsive monitoring interface. Its contribution will be an integrated implementation and a repeatable evaluation that links vision quality to real system behaviour: precision, recall, F1 and mAP for annotated detections; event confusion matrix and false alarms per hour; and FPS, p50/p95 latency, power, temperature, memory use, and cloud-delivery rate. This provides a concrete basis for assessing the trade-offs between detection quality, response time, resource use, and reliable event reporting at the edge.
