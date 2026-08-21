# Signal Processing and Filtering

---

## 1. Scale-Invariant Normalization

Physical distances between hand keypoints in video frames vary proportionally with distance from the camera. To prevent distance-dependent threshold degradation, the engine computes a scale factor $S$ derived from the anatomical invariant distance between the Wrist (Landmark 0) and Middle MCP (Landmark 9):

$$S = \max\left( \sqrt{(x_9 - x_0)^2 + (y_9 - y_0)^2}, 1.0 \right)$$

All proximity-based gestures (such as pinch interactions) are computed as ratios against $S$:

$$R_{\text{pinch}} = \frac{\sqrt{(x_8 - x_4)^2 + (y_8 - y_4)^2}}{S}$$

---

## 2. Temporal Majority-Voting Debounce Filter

Raw per-frame classifications can experience transient fluctuations due to motion blur or rapid hand rotation. To eliminate phantom clicks and premature state termination, classifications enter a sliding circular FIFO buffer of size $N = 7$.

### Algorithm:
1. Push current frame classification $G_t$ into deque buffer of capacity $N$.
2. Compute frequency distribution:
   $$\text{Freq}(g) = \sum_{i=1}^{N} \mathbb{I}(g_i == g)$$
3. Determine mode:
   $$G_{\text{mode}} = \arg\max_{g} \text{Freq}(g)$$
4. State Update:
   $$G_{\text{confirmed}} = \begin{cases} G_{\text{mode}} & \text{if } \text{Freq}(G_{\text{mode}}) \ge K \\ G_{\text{confirmed}} & \text{otherwise} \end{cases}$$

*(Default configuration: $N = 7$, $K = 4$).*

---

## 3. Exponential Moving Average (EMA) Motion Smoothing

To suppress tremor and sensor quantization noise while maintaining interactive responsiveness, cursor target coordinates $(x_t, y_t)$ are filtered using an Exponential Moving Average:

$$\hat{x}_t = \hat{x}_{t-1} + \alpha \cdot (x_t - \hat{x}_{t-1})$$
$$\hat{y}_t = \hat{y}_{t-1} + \alpha \cdot (y_t - \hat{y}_{t-1})$$

Where $\alpha \in (0, 1]$ represents the smoothing coefficient:
- Lower $\alpha$ (e.g., $0.20$): Increased smoothing, higher apparent inertia/latency.
- Higher $\alpha$ (e.g., $0.70$): Maximum responsiveness, greater sensitivity to raw tremor.
- Recommended baseline: $\alpha = 0.45$.
