# System Architecture

---

## 1. Architectural Overview

The **Hand Gesture Virtual Controller** operates on a synchronous frame-processing pipeline that transforms optical sensor frames into filtered OS-level synthetic user input events.

```
+--------------------------+
|  Video Capture Stream    |  (OpenCV DirectShow Backend)
+--------------------------+
             |
             v
+--------------------------+
| Landmark Detection Model |  (MediaPipe ML Pipeline - 21 Keypoints)
+--------------------------+
             |
             v
+--------------------------+
| Heuristic Pose Analyzer  |  (HandPoseClassifier - Scale Normalization)
+--------------------------+
             |
             v
+--------------------------+
| Temporal Debounce Filter |  (GestureDebounceFilter - Majority Voting)
+--------------------------+
             |
             v
+--------------------------+
| OS Input Dispatcher      |  (PyAutoGUI - EMA Smoothing, Mouse & Keyboard)
+--------------------------+
             |
             v
+--------------------------+
| Telemetry & HUD Renderer |  (OpenCV Head-Up Display Overlay)
+--------------------------+
```

---

## 2. Component Taxonomy

### 2.1 `ControllerConfig`
An immutable configuration data container (`@dataclass(frozen=True)`) encapsulating:
- Hardware capture dimensions and target frame rates.
- Detection and tracking confidence thresholds.
- Coordinate transformation margins.
- Signal smoothing coefficients and cooldown intervals.

### 2.2 `GestureDebounceFilter`
A rolling temporal majority-voting buffer designed to prevent gesture flickering caused by motion blur, optical occlusion, or transient tracking loss.

### 2.3 `HandPoseClassifier`
A stateless mathematical utility class performing:
- Pixel conversion of normalized MediaPipe landmark coordinates.
- Euclidean distance calculation.
- Scale-invariant reference distance extraction.
- Geometric finger extension evaluation.
- Instantaneous pose classification.

### 2.4 `GestureController`
The central runtime engine managing:
- Hardware initialization and teardown via OpenCV.
- Coordinate interpolation and clamping.
- OS automation execution via PyAutoGUI.
- Diagnostic visual overlay rendering.

---

## 3. Finite State Machine (FSM)

The system transitions across five operational states based on the confirmed output of the debounce filter:

| State | Entry Condition | Continuous Action | Exit Trigger |
| :--- | :--- | :--- | :--- |
| **`NONE`** | No hand detected in frame | Clears active states and releases modifiers | Hand detected |
| **`OPEN`** | 2 or more fingers extended | Idle state; releases active Alt modifier | Transition to Point, Pinch, or Fist |
| **`POINT`** | Only index finger extended | Smooth cursor motion mapped to index tip | Gesture change or tracking loss |
| **`PINCH`** | Index tip and thumb tip within trigger ratio | Emits primary click event with cooldown | Finger separation past release ratio |
| **`FIST`** | Zero extended fingers | Activates `Alt+Tab` and cycles windows on L/R displacement | Hand opening or gesture change |
