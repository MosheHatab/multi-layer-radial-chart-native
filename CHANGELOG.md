# multi-layer-radial-chart-native

## 1.1.0

### Minor Changes

- 3f5a009: - When `onSegmentPress` is set, the `<Svg>` is no longer a single accessible image, so screen readers reach each ring and its press action. Without it the chart is still one labelled image.
  - With `allowOverflow`, the ring's `accessibilityValue.max` grows with the value, so `now` never exceeds `max`.
  - An auto-sized chart (no `size`) renders a square placeholder until its first layout instead of drawing at the minimum size and jumping.
  - `RadialRing` is memoized and receives stable press handlers.

## 1.0.1

### Patch Changes

- 6227d1b: minor fixes & readme updates

## 1.0.0

### Major Changes

- First stable release.

  ### Added

  - Multi-layer radial (activity-ring) chart rendered with `react-native-svg`.
  - Animated value transitions via `requestAnimationFrame` (honors OS Reduce Motion).
  - Responsive sizing via `View` `onLayout`, or a fixed `size`.
  - Per-ring gradients, overflow laps, threshold markers, and `pattern: "dashed"`.
  - Gauge / semicircle layouts via `maxSweepDegrees`.
  - Interactivity via `onSegmentPress`; center content via `children`.
  - `percentDecimals` for configurable legend percentage precision.
  - `useCountUp` and headless `useRadialChart` hooks.
  - Framework-agnostic `multi-layer-radial-chart-native/core` entry (no React/RN).

  ### Notes

  - Public API is stable under semver.
  - Sibling of [`multi-layer-radial-chart`](https://www.npmjs.com/package/multi-layer-radial-chart); same core engine, adapted for React Native.
