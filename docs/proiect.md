# Project Description

## Title

**Edge-Based Intelligent Surveillance and Threat Detection System Using Raspberry Pi**

This project proposes a video-surveillance prototype that processes camera frames locally on a Raspberry Pi 5 and sends only selected event data to the cloud. It will measure object-detection quality, event-rule performance, notification delay, and device resource use. In this project, a “threat” means an observable, configured event; it does not mean a prediction about a person's intent.

## Context and problem

Conventional cameras continuously record video, while manual review is slow. Sending an entire video stream to the cloud can consume bandwidth and expose more footage than necessary. The project asks whether a modest, low-cost edge device can filter a camera stream locally, report a small set of concrete situations promptly, and preserve a limited event history for review.

The intended users are owners or operators of a small space, such as a laboratory, who need alerts for one monitored area. A PIR sensor starts an analysis session after motion is detected. An object detector labels selected video frames. Configurable rules combine object class, position, movement, and time to identify events such as entry into a restricted zone or presence outside an allowed schedule.


## Measurable objectives and deliverables

The values below are initial acceptance targets, not achieved results. They may be adjusted with the supervisor after pilot measurements.

| Objective | Initial criterion | Evidence |
|---|---|---|
| Edge object detection | mAP@0.5 of at least 0.70 for selected classes on a held-out local test set | Annotated frames, model configuration, and a report with precision, recall, and mAP |
| Rule-based event classification | Macro-F1 of at least 0.85 and no more than 0.2 false alarms per hour across at least 60 positive and negative sequences | Confusion matrix, ground-truth labels, and event log |
| On-device performance | At least 10 processed frames per second on average and p95 inference latency no more than 200 ms per frame at the declared configuration | Repeated Raspberry Pi measurements with model, resolution, and temperature recorded |
| Alerting and synchronization | p95 no more than 5 seconds from event confirmation to notification appearance on the test network; at least 98% of 100 test events delivered to the cloud | Edge, cloud, and client timestamps plus retry logs |
| Sustained operation | Four hours without an unplanned stop; resident memory growth below 10% after stabilization | CPU/RAM, temperature, storage, and uptime logs |

## Solution and architecture

    PIR sensor -> Raspberry Pi GPIO and event manager -> local capture session
    Camera Module 3 -> short rolling video buffer -> selected frames -> compact YOLO detector
    AI HAT+ / Hailo NPU -> optional accelerated inference
    detections -> object tracker -> zone, duration, direction, and schedule rules
    confirmed event -> local SQLite queue -> LED/buzzer and cloud synchronization
    cloud -> Firebase Authentication, Firestore, Storage, and Cloud Messaging
    event records and snapshots -> responsive web dashboard/PWA -> phone or browser
    local camera buffer -> authenticated live preview on the local network

### Data flow

1. The PIR sensor signals a GPIO pin and starts an analysis session. A short rolling buffer can preserve configurable seconds from before and after the trigger.
2. The local capture service receives frames from the camera, selects frames for inference, and resizes them to the model's input dimensions.
3. The object detector runs on the Hailo NPU when the selected model has been converted to a supported format. The Raspberry Pi CPU handles capture, pre/post-processing, tracking, and rules. CPU-only inference will be retained as a baseline.
4. A tracker associates detections between frames. The rule engine checks a configured polygon, direction, time spent in the zone, and schedule. A matched rule creates an event record.
5. The event, timestamp, and snapshot are saved locally. The LED or buzzer may indicate a local alarm. A persistent queue retains unsynchronized items during network outages.
6. When connectivity returns, the edge service sends event metadata and the snapshot over HTTPS to Firestore and Cloud Storage. Firebase Cloud Messaging delivers notifications to the client. Video clips are not uploaded by default.
7. The responsive dashboard/PWA shows event history, statistics, snapshots, and device status. Live preview is available on the local network. Remote live video is a separate extension because it requires additional streaming and authentication work.

An event record may contain a random event ID, date/time, event type, temporary tracker ID, zone, detector scores, snapshot URI, synchronization state, and human-review status. It will not store a person's name or identity.

## Hardware, software

### Hardware

| Component | Purpose 
|---|---|
| Raspberry Pi 5, 4 GB | Local processing, network connection, and GPIO 
| Raspberry Pi Camera Module 3, standard lens | Video capture; 12 MP sensor and autofocus 
| Raspberry Pi AI HAT+, Hailo-8L, 13 TOPS | Optional neural-network acceleration 
| PIR sensor, LEDs, resistors, buzzer, mounting parts | Motion trigger and local indication
| Suitable USB-C power supply, active cooling, case, microSD card, and cables (including the Pi 5 camera cable) | Stable power and sustained operation 

### Software, platforms, and licences

| Component | Use 
|---|---|
| Raspberry Pi OS 64-bit | Debian-based operating system 
| Python 3, Picamera2/libcamera, gpiozero, OpenCV | Capture, GPIO, image processing, and edge API
| HailoRT, Hailo Model Zoo, and Hailo compiler | Runtime and model conversion for Hailo-8L 
| Compact YOLO model, such as a nano variant | Detect people and selected classes, 
| FastAPI and SQLite | Edge service, local event store, and retry queue
| React and TypeScript with Firebase SDK | Responsive web dashboard/PWA
| Firebase Authentication, Firestore, Cloud Storage, Hosting, and FCM | Authentication, event data, snapshots, dashboard hosting, and notifications 


## Feasibility, scope, and technical risks

### Included in the prototype

- One fixed camera, one Raspberry Pi, and one monitored zone.
- PIR-triggered capture with a rolling buffer and inference on selected frames.
- Detection of classes supported by the selected model; rules for zone entry and, if measurements allow, time, direction, and schedule.
- Local and cloud event records with metadata and snapshots; local alarms and notifications to the dashboard/PWA.
- Live preview on the local network and event statistics.
- CPU-only versus accelerated inference evaluation using defined metrics.

### Outside the initial scope

- Biometric identification, emotion recognition, or tracking a person across cameras.
- General classification of “suspicious behaviour” or prediction of intent or crime.
- Reliable weapon/dangerous-item detection without a dedicated model and dataset.
- Multiple cameras, certified outdoor installation, guaranteed 24/7 service, or continuous cloud video archiving.
- Native iOS/Android applications; a responsive PWA is the mobile interface for the prototype

| Technical risk | Effect | Mitigation |
|---|---|---|
| The model is unsupported by Hailo or loses accuracy after quantization | CPU-only fallback or performance below target | Start with a model from the Hailo Model Zoo; verify detection before conversion; compare mAP before and after conversion |
| Test scenes differ from training data, poor lighting, or occlusion | Missed detections or false alarms | Use a fixed camera and simple zone; test day/night separately; calibrate thresholds on local clips |
| PIR triggers repeatedly or misses movement | Excessive capture or missed events | Add debounce and re-arm intervals, define fallback state, and measure PIR trigger quality separately |
| RAM, temperature, or storage degrades during long runs | Lower frame rate or service failure | Use active cooling, cap buffers and storage, rotate logs, add a watchdog, and run a sustained test |
| Network or cloud is unavailable | Events do not immediately reach the user | Persist a local queue, retry with backoff, and display synchronization state |
| Unauthorized dashboard or snapshot access | Exposure of video-derived data | Require authentication, restrict Firebase permissions, use HTTPS, set retention limits, and avoid continuous video upload |
| Incorrect GPIO or power wiring | Instability or hardware damage | Check module voltage requirements, use resistors/drivers |

## Proposed contribution

The contribution is not a new object detector. It is a reproducible integration and evaluation of a compact surveillance pipeline on Raspberry Pi 5 with an AI HAT+, PIR-triggered capture, explainable zone rules, selective storage, and notification. A CPU-only/Hailo comparison will quantify the trade-offs among precision, latency, frame rate, energy, temperature, and sustained operation on the chosen hardware.

## Technical references

- [Raspberry Pi 5 specifications](https://www.raspberrypi.com/products/raspberry-pi-5/)
- [Raspberry Pi AI HAT+ performance and integration](https://www.raspberrypi.com/documentation/accessories/ai-hat-plus.html)
- [Raspberry Pi Camera Module 3](https://www.raspberrypi.com/products/camera-module-3/)
- [Firebase pricing](https://firebase.google.com/pricing)
- [Ultralytics AGPL-3.0 licence](https://github.com/ultralytics/ultralytics/blob/main/LICENSE)
