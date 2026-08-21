# Troubleshooting and Frequently Asked Questions (FAQ)

---

## 1. Frequently Encountered Issues

### Issue 1: Camera Device Initialization Failure
- **Error Log**: `Failed to acquire video capture device on index 0.`
- **Remediation**:
  1. Verify physical webcam connectivity.
  2. Ensure no competing background software (e.g., Zoom, Teams, Skype) is locking the capture device.
  3. Modify `camera_index` in `ControllerConfig` from `0` to `1` or `2` if multiple video devices are connected.

### Issue 2: PyAutoGUI Fail-Safe Trigger (`pyautogui.FailSafeException`)
- **Root Cause**: The mouse cursor was moved directly into one of the four physical corners of the screen (top-left, top-right, bottom-left, bottom-right).
- **Remediation**:
  1. Keep hand movements bounded within the central interaction zone.
  2. Fail-safe is an intentional protection mechanism to allow emergency operator override.

### Issue 3: Persistent Modifier Key Hold (Stuck Alt Key)
- **Root Cause**: Unhandled application crash while task switcher was engaged.
- **Remediation**:
  1. Press the physical `Alt` key once on your keyboard to clear the operating system modifier flag.
  2. The updated codebase encapsulates lifecycle management in `finally` blocks to prevent this under normal termination paths.

### Issue 4: Low Frame Rate / High Inference Latency
- **Remediation**:
  1. Set `model_complexity = 0` (default) for lightweight inference.
  2. Lower capture resolution to `640x480`.
  3. Ensure GPU hardware acceleration is available for underlying OpenCV builds where applicable.

---

## 2. Frequently Asked Questions

**Q: Can this system track multiple hands simultaneously?**
A: `ControllerConfig.max_num_hands` is set to `1` by default to prevent control contention. Multi-hand interaction requires dedicated arbitration logic.

**Q: Does this work on multi-monitor configurations?**
A: PyAutoGUI defaults to the primary monitor resolution. For multi-monitor spanning, customize `pyautogui.size()` coordinates in `map_to_screen_coordinates()`.
