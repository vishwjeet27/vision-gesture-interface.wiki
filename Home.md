# Project Documentation Portal

Welcome to the **Hand Gesture Virtual Controller** engineering wiki. This repository contains detailed architectural specifications, mathematical formulations, configuration protocols, and troubleshooting workflows for the real-time computer vision-based human-computer interface (HCI).

---

## Documentation Index

### 1. System Overview and Architecture
- [System Architecture](System-Architecture.md): Architectural pipeline, component responsibilities, and system sequence flow.
- [Gesture Recognition Engine](Gesture-Recognition-Engine.md): MediaPipe hand landmark taxonomy, geometric heuristics, and state transitions.

### 2. Signal Processing and Mathematics
- [Signal Processing and Filtering](Signal-Processing-and-Filtering.md): Mathematical formulations for scale-invariant distance metrics, Exponential Moving Average (EMA) smoothing, and temporal majority-voting debounce filters.
- [Active Zone Coordinate Mapping](Active-Zone-Coordinate-Mapping.md): Coordinate transformation algorithms from optical camera space to operating system display resolution.

### 3. Engineering Operations and Reference
- [Configuration and Tuning Guide](Configuration-and-Tuning-Guide.md): Detailed reference of hyperparameters, sensitivity calibration, and operational adjustments.
- [Troubleshooting and FAQ](Troubleshooting-and-FAQ.md): Diagnostic workflows for video capture devices, tracking latencies, and operating system fail-safe exceptions.

---

## Technical Stack Summary

- **Primary Language**: Python 3.8+
- **Computer Vision Framework**: MediaPipe Hands (v0.10.21), OpenCV (cv2)
- **Input Synthesis & OS Automation**: PyAutoGUI
- **Numerical Computations**: NumPy
- **Architecture**: Modular Object-Oriented Design with Strongly-Typed Configurations
