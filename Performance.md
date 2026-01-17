# Performance Strategy

Performance is treated as a first-class feature.

## Key Strategies
- Conditional rendering (2D vs 3D)
- Capped device pixel ratio (DPR ≤ 2)
- Limited draw calls
- Minimal lights
- No unnecessary post-processing

## What is intentionally avoided
- Excessive shaders
- Heavy SSAO / DOF
- 8K textures
- Real-time shadows on low-end devices

## Goal
Maintain smooth interaction across a wide range of devices.
