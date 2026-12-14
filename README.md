# Edge-Based Intelligent Surveillance and Threat Detection System Using Raspberry Pi

This bachelor project explores a small, edge-based video-surveillance prototype. A Raspberry Pi 5 processes camera frames locally, detects selected objects, applies explicit zone rules, and synchronizes event records and snapshots with a cloud service.

The system reports observable events, such as a person entering a configured restricted zone. It does not identify a person, infer intent, or establish that a real-world threat has occurred.

## Documentation

- [Project description, objectives, and architecture](docs/proiect.md)
- [Literature review: 11 papers, reading notes, and project positioning](docs/literatura.md)
- [Evaluation metrics and protocol](docs/evaluare.md)
- [Biweekly work plan](docs/plan-bilunar.md)

## Architecture at a glance

PIR motion sensor and Camera Module 3 trigger and supply video to the Raspberry Pi 5. A compact object detector runs locally, optionally using the Raspberry Pi AI HAT+. A tracker and configurable zone rules create events. The Pi stores events locally, signals alarms with an LED and/or buzzer, and synchronizes selected metadata and snapshots to Firebase. A responsive web application/PWA presents the event history and statistics.

## Project status

The repository currently contains planning and research documentation. Hardware integration and software implementation have not yet been completed. Setup and run instructions will be added with the working prototype.

## Author and supervisor

- Author: Cristina-Nicole CONȚIU
- Supervisor: Conf. Dr. Eng. Răzvan BOGDAN
