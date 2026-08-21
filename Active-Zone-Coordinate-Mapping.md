# Active Zone Coordinate Mapping

---

## 1. Concept and Motivation

In a real-time vision-based pointing system, mapping the entire camera frame directly to the display dimensions presents two operational challenges:
1. **Operator Physical Fatigue**: Users must physically move their hand across the entire field of view of the camera to reach display edges.
2. **Boundary Occlusion & Tracking Loss**: Hand tracking accuracy degrades significantly near the optical frame perimeter.

The **Active Interaction Zone** architecture solves these issues by establishing a normalized, centralized interaction bounding box inside the video frame. Moving the hand within this inner region maps linearly to the full physical screen resolution.

---

## 2. Spatial Geometry and Boundary Specification

The optical frame is defined by dimensions $(W_c, H_c)$. Normalized margin ratios $\beta_x, \beta_y \in [0.0, 0.5)$ define the inner active zone boundaries:

```
+-------------------------------------------------------------------+  (0, 0)
| Optical Camera Frame (W_c x H_c)                                  |
|                                                                   |
|         (zone_x1, zone_y1)                                        |
|              +-------------------------------------+              |
|              |                                     |              |
|              |      Active Interaction Zone        |              |
|              |      (Maps to Full Screen)          |              |
|              |                                     |              |
|              +-------------------------------------+              |
|                                        (zone_x2, zone_y2)         |
|                                                                   |
+-------------------------------------------------------------------+  (W_c, H_c)
```

### Boundary Formulations:
$$\text{zone}_{x1} = W_c \cdot \beta_x$$
$$\text{zone}_{x2} = W_c \cdot (1.0 - \beta_x)$$
$$\text{zone}_{y1} = H_c \cdot \beta_y$$
$$\text{zone}_{y2} = H_c \cdot (1.0 - \beta_y)$$

*(Default configuration: $\beta_x = 0.20$, $\beta_y = 0.20$, yielding a 60% central active area).*

---

## 3. Mathematical Mapping Formulation

Let $(x_c, y_c)$ denote the instantaneous pixel coordinates of the pointer landmark (Index Fingertip, Landmark 8) in the optical frame.

### 3.1 Linear Interpolation
The screen coordinates $(x_s, y_s)$ on a display with dimensions $(W_s, H_s)$ are computed via piecewise linear interpolation:

$$x_s = \frac{x_c - \text{zone}_{x1}}{\text{zone}_{x2} - \text{zone}_{x1}} \cdot W_s$$
$$y_s = \frac{y_c - \text{zone}_{y1}}{\text{zone}_{y2} - \text{zone}_{y1}} \cdot H_s$$

### 3.2 Clamping & Boundary Protection
To prevent coordinates from exceeding physical screen boundaries when the hand leaves the active interaction zone, values are constrained:

$$\hat{x}_s = \min\left(\max(x_s, 0), W_s - 1\right)$$
$$\hat{y}_s = \min\left(\max(y_s, 0), H_s - 1\right)$$

---

## 4. Implementation Details

The transformation is executed inside `map_to_screen_coordinates()` within `hand_gesture_control.py`:

```python
def map_to_screen_coordinates(
    self, x: float, y: float, frame_width: int, frame_height: int
) -> Tuple[float, float]:
    """Maps interaction zone coordinates to display resolution boundaries."""
    zone_x1 = frame_width * self.config.zone_margin_x
    zone_x2 = frame_width * (1.0 - self.config.zone_margin_x)
    zone_y1 = frame_height * self.config.zone_margin_y
    zone_y2 = frame_height * (1.0 - self.config.zone_margin_y)

    screen_x = np.interp(x, [zone_x1, zone_x2], [0, self.screen_width])
    screen_y = np.interp(y, [zone_y1, zone_y2], [0, self.screen_height])

    clamped_x = float(np.clip(screen_x, 0, self.screen_width - 1))
    clamped_y = float(np.clip(screen_y, 0, self.screen_height - 1))
    return clamped_x, clamped_y
```

---

## 5. Horizontal Mirroring Pipeline

Webcam video streams are inherently mirrored from the user's perspective. To ensure intuitive natural hand-eye alignment (moving physical hand to the right translates cursor to the right):
1. The captured OpenCV frame is horizontally inverted prior to landmark processing:
   $$\text{Frame}_{\text{input}} = \text{cv2.flip}(\text{Frame}_{\text{raw}}, 1)$$
2. All landmark coordinates and visual feedback overlays are computed downstream from this flipped reference frame.
