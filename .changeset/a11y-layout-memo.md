---
"multi-layer-radial-chart-native": minor
---

- When `onSegmentPress` is set, the `<Svg>` is no longer a single accessible image, so screen readers reach each ring and its press action. Without it the chart is still one labelled image.
- With `allowOverflow`, the ring's `accessibilityValue.max` grows with the value, so `now` never exceeds `max`.
- An auto-sized chart (no `size`) renders a square placeholder until its first layout instead of drawing at the minimum size and jumping.
- `RadialRing` is memoized and receives stable press handlers.
