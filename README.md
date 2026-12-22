# XENOFLOW 0.5.2

Version 0.4 builds on the 0.3.1 particle lifecycle source.

## Changes
- Reworked Nodes into individually selectable node objects with per-node force mode, strength, influence radius, visible size, color, opacity, visibility, influence-radius display, border color and border thickness.
- Node placement is controlled through Controls → Single tap action → create node. The separate Add Node button is removed.
- Existing nodes can be dragged directly on the artwork with an enlarged hit target.
- Added a Trails tab for persistence/fade and opacity controls plus clear-trails action. The current renderer still uses one shared GPU trail buffer; independent per-particle-group trail buffers are not yet implemented.
- Added a draggable top grip to the settings panel. Dragging changes panel height and simulation viewport in real time; settings content scrolls internally.
- Preserves particle independent lifecycles/fading and the background studio from the preceding source line.

## Build
Use the root `codemagic.yaml` configuration and Android Gradle project. Codemagic will build `assembleDebug` on Linux with Java 17 and publish the APK under build artifacts.

## Validation
JavaScript syntax and archive integrity checked. Device rendering, touch behavior and performance require testing on the target Android device.
