# SafeDrive — Real-Time Driver Drowsiness Detection

SafeDrive is a driver-monitoring application developed as a full-stack project. The intended system combines camera-frame processing, a MobileNetV2-based classifier, a Flask REST API, and a Next.js interface with audio alerts for sustained drowsiness predictions.

## Intended system components

- **Computer vision:** MobileNetV2-based classification of drowsy and non-drowsy eye states.
- **Frontend:** Next.js, React, and TypeScript interface for camera preview and detection controls.
- **Backend:** Flask REST API for image-frame inference.
- **Alerting:** consecutive-frame checks and audio alerts to reduce reactions to isolated predictions.

## Technology

Next.js · React · TypeScript · Flask · Python · TensorFlow / Keras · MobileNetV2

## Repository status

This GitHub repository currently contains the project overview only. The application source code, Flask backend, trained model files, and a runnable hosted demo are **not present in this repository yet**.

The project description and reported test-set results in the resume should be backed by the actual implementation and evaluation artefacts before this repository is shared as a code/demo link.

## Repository

[Browse the SafeDrive project repository](https://github.com/adharika4/safedrive-app)

---

*This README documents the project; it is not a runnable demo.*
