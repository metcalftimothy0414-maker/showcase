# Showcase Index

Four self-contained demos, each a single `index.html` with no build step — open any of them directly in a browser (`file://` works, no server required).

## Design system

All four share `_shared/tokens.css`, extended (not forked) from the only genuinely deliberate design system found across the whole project audit — the "night chart" palette and primitive components (`Ring`, `MeterRow`, `Tag`, `Panel`, `SectionTitle`) defined in the Hampton Roads Neighborhood Dashboard single-file artifact. See the comment header in `tokens.css` for exactly what was extended and why (a spacing scale and semantic tone mapping, mainly — the source's own values were ad hoc pixel numbers scattered through inline styles). No Tailwind, no component kit, no hardcoded hex values outside this token file.

## Demos

| Demo | Proves | Aesthetic position |
|---|---|---|
| [Neural Network Visualizer](neural-net-visualizer/) | Hand-rolled forward/backprop, no ML library | Cyan/coral signal on navy — the network diagram *is* the data |
| [Signal Detection Visualizer](signal-processing-visualizer/) | Hand-rolled radix-2 FFT, live Pd/Pfa Monte Carlo | Instrument-panel restraint — amber threshold line as the one warm accent |
| [Probability Calibration Explorer](calibration-explorer/) | Brier score decomposition computed two ways, cross-checked live | Diagonal-as-truth — everything reads relative to the calibration line |
| [Date Range Picker](date-range-picker/) | A "simple" component that isn't — full keyboard grid navigation from scratch | Quiet, dense, no chrome beyond what a date needs |

## QA

All four were tested in a real headless Chromium session (gstack's `browse`), not just read over: page load with zero console errors, control interactions (buttons, sliders, keyboard), and a 375px viewport pass. Two real bugs were caught and fixed this way before calling it done — not found by inspection:

- **Signal Detection Visualizer**: the default threshold slider range didn't overlap with the FFT magnitude scale the app actually produces, so detections never fired at the default settings. Rescaled the slider range and default so the demo shows a live detection out of the box.
- **Date Range Picker**: two real bugs. (1) The popover's contents were reachable by keyboard/screen readers even while visually closed (only `opacity`/`pointer-events` were toggled, not removed from the accessibility tree) — fixed with the `inert` attribute. (2) Hovering a day rebuilt the entire calendar DOM on every `mouseenter` for the range-preview highlight, which could tear a button out from under an in-progress click — fixed by repainting existing button classes in place instead of rebuilding the grid. Also fixed: the mobile popover was centering itself relative to the trigger button's own (narrow) width instead of the viewport, clipping it off-screen at 375px.

## Running locally

```
open showcase/neural-net-visualizer/index.html
open showcase/signal-processing-visualizer/index.html
open showcase/calibration-explorer/index.html
open showcase/date-range-picker/index.html
```
