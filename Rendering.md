# Rendering Decisions

## Transparent Canvas
The WebGL canvas is rendered with alpha transparency so that HTML/CSS backgrounds remain visible.

```js
gl.setClearColor(0x000000, 0)
