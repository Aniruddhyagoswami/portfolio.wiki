# Architecture Overview

The portfolio follows a **dual-experience architecture**:

- **3D Experience** for desktop-class devices
- **2D Experience** for mobile or low-performance devices

This approach prioritizes:
- Accessibility
- Performance
- Visual impact without excluding users

## High-Level Flow

User opens site  
↓  
Device capability check  
↓  
Render 3D world OR fallback to 2D UI  

## Key Technologies
- React 19 + Vite
- Three.js + React Three Fiber
- GSAP for cinematic animation
- Tailwind CSS for layout
- Zustand for global state
