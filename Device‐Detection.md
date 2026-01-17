# Device Capability Detection

The app decides whether to run 3D using runtime capability checks.

## Signals Used
- WebGL availability
- GPU renderer (software vs hardware)
- Device memory
- CPU core count

## Why not screen size?
Screen size alone is unreliable.
Many mobile devices outperform older desktops.

## User Override
Users can manually switch between 2D and 3D when available.
