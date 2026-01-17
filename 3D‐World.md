# 3D World

The 3D experience represents the developer journey as an interactive world.

## Responsibilities
- Render Earth model
- Handle camera movement
- Manage animations
- React to user input (click / pointer)

## Implementation
- Built using React Three Fiber
- GLTF models exported from Blender
- GSAP used for camera and object animation

## Camera
- Initial position: `[0, 0, 100]`
- Field of view: `70`
- Cinematic easing (`power3.inOut`)

## Lighting
- Directional light for form
- Physically correct lighting enabled
- ACES Filmic tone mapping for realistic colors
