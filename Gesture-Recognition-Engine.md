# Gesture Recognition Engine

---

## 1. Landmark Keypoint Mapping

The tracking engine uses MediaPipe's 21-point 3D hand landmark model:

```
 Landmark ID Index:
   0: Wrist
   1: Thumb CMC       5: Index MCP      9: Middle MCP    13: Ring MCP     17: Pinky MCP
   2: Thumb MCP       6: Index PIP     10: Middle PIP    14: Ring PIP     18: Pinky PIP
   3: Thumb IP        7: Index DIP     11: Middle DIP    15: Ring DIP     19: Pinky DIP
   4: Thumb Tip       8: Index Tip     12: Middle Tip    16: Ring Tip     20: Pinky Tip
```

---

## 2. Finger Extension Heuristic

Finger extension status is determined by evaluating the vertical relationship between the fingertip and its corresponding proximal interphalangeal (PIP) joint in image space:

$$\text{IsExtended}(\text{finger}) = y_{\text{tip}} < y_{\text{pip}}$$

*(Note: In image coordinates, the origin $(0,0)$ resides at the top-left corner, meaning a smaller $y$ coordinate represents a higher physical vertical position).*

Evaluated fingers include:
- **Index**: Landmark 8 (Tip) vs Landmark 6 (PIP)
- **Middle**: Landmark 12 (Tip) vs Landmark 10 (PIP)
- **Ring**: Landmark 16 (Tip) vs Landmark 14 (PIP)
- **Pinky**: Landmark 20 (Tip) vs Landmark 18 (PIP)

---

## 3. Pose Classification Logic

Classification proceeds through deterministic conditional gates:

1. **Closed Fist (`FIST`)**:
   $$\sum \text{IsExtended}(\text{all fingers}) = 0$$
2. **Pinch (`PINCH`)**:
   $$R_{\text{pinch}} < \text{Threshold}_{\text{release}} \quad \text{AND} \quad \text{IsExtended}(\text{index}) \quad \text{AND} \quad \neg \text{IsExtended}(\text{middle})$$
3. **Point (`POINT`)**:
   $$\text{IsExtended}(\text{index}) \quad \text{AND} \quad \neg \text{IsExtended}(\text{middle}) \quad \text{AND} \quad \neg \text{IsExtended}(\text{ring}) \quad \text{AND} \quad \neg \text{IsExtended}(\text{pinky})$$
4. **Open Hand (`OPEN`)**:
   Default fallback for all remaining multi-finger poses.
