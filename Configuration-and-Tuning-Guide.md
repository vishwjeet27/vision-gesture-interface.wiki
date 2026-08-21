# Configuration and Tuning Guide

---

## 1. Configuration Reference

All operational hyperparameters are defined in `ControllerConfig` within `hand_gesture_control.py`:

```python
@dataclass(frozen=True)
class ControllerConfig:
    camera_index: int = 0
    frame_width: int = 640
    frame_height: int = 480
    target_fps: int = 30
    max_num_hands: int = 1
    model_complexity: int = 0
    min_detection_confidence: float = 0.70
    min_tracking_confidence: float = 0.70
    zone_margin_x: float = 0.20
    zone_margin_y: float = 0.20
    cursor_smoothing_alpha: float = 0.45
    pinch_trigger_ratio: float = 0.35
    pinch_release_ratio: float = 0.55
    click_cooldown_seconds: float = 0.40
    fist_cycle_distance_px: float = 55.0
    fist_cycle_cooldown_seconds: float = 0.25
    palm_smoothing_alpha: float = 0.50
    gesture_history_len: int = 7
    gesture_min_agreement: int = 4
```

---

## 2. Tuning Scenarios and Recommendations

### Scenario A: High Jitter or Tremor
- **Symptom**: Cursor shakes when trying to point steadily.
- **Adjustment**:
  - Decrease `cursor_smoothing_alpha` from `0.45` to `0.25` - `0.35`.
  - Ensure stable lighting on the hand to prevent landmark fluctuation.

### Scenario B: Accidental Click Triggers
- **Symptom**: System registers clicks during normal cursor movement.
- **Adjustment**:
  - Decrease `pinch_trigger_ratio` from `0.35` to `0.28` - `0.30`.
  - Increase `click_cooldown_seconds` from `0.40` to `0.50`.

### Scenario C: High Arm Fatigue (Limited Reach)
- **Symptom**: User must move arm too far to reach display corners.
- **Adjustment**:
  - Increase `zone_margin_x` and `zone_margin_y` from `0.20` to `0.28` - `0.32`.
  - This compresses the active tracking zone, increasing cursor speed relative to hand movement.

### Scenario D: Window Switcher Cycling Too Rapidly
- **Symptom**: Application switcher skips through multiple windows on small movements.
- **Adjustment**:
  - Increase `fist_cycle_distance_px` from `55.0` to `75.0`.
  - Increase `fist_cycle_cooldown_seconds` from `0.25` to `0.35`.
