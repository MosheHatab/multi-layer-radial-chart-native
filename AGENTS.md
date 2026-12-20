# AGENTS.md — Agent Guide

React Native port of `multi-layer-radial-chart`: concentric "activity ring" progress chart drawn with `react-native-svg`.

## Architecture

```
src/core/        → pure geometry, layout, scale, constants (no React, no RN)
src/hooks/       → useAnimatedValue, useCountUp, useElementSize, useReducedMotion, useRadialChart
src/components/  → RadialChart (container), RadialRing (memoized ring), RadialChartLabels (legend)
src/utils/       → validation, color, math helpers
src/index.ts     → public barrel; src/core.ts → React-free subpath export
example/         → Expo/RN example app (own package.json)
tests/           → Vitest unit tests
```

## Rules

- Geometry and math live in `src/core` and stay framework-free.
- No magic numbers in logic: add named constants to `src/core/constants.ts`.
- No `any`. Keep the public API in `src/types.ts` documented with JSDoc.
- Keep behavior in step with the web package (`../multi-layer-radial-chart`) unless the platform differs.
- Accessibility: each ring is a `progressbar`; when rings are pressable, the Svg must not be one
  accessible image (it would hide the rings from VoiceOver/TalkBack).
- Pass stable callbacks to `RadialRing` (it is memoized).
- Every user-facing change needs a changeset: `npm run changeset`.

## Commands

- `npm run lint` / `npm run typecheck` / `npm test` / `npm run build` (bob) / `npm run check:package`
- Release: `npm run version` then `npm run release` (CI `release.yml` does this on main).

## Do Not

- Add runtime dependencies (peer deps only: react, react-native, react-native-svg).
- Commit `lib/` build output.
