# Interactive Solar System

An interactive WebGL solar system visualization built with Three.js. The scene combines animated planetary motion, procedural GLSL textures, a split-screen rendering setup, and real-time controls for exploring the simulation.

This project was developed for a Computer Graphics course during my BSc in Computer Engineering.

## Features

- Animated planets, moons, and orbital motion.
- Procedural GLSL textures for celestial bodies.
- Perspective and top-down views rendered side by side.
- Render-to-texture composition with an adjustable circular or rectangular mask.
- Real-time controls for animation speed, zoom, orbital shape, and mask position.
- Three.js loaded from a CDN; no build step or local dependency installation is required.

## Run Locally

Open `index.html` in a modern browser with internet access. The project loads Three.js from jsDelivr.

For a local web server, run from the repository root:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000`.

## Controls

Use the control panel to adjust the global animation speed, zoom level, orbital morphing, and the size, shape, and position of the top-view mask.

## Technologies

- JavaScript
- Three.js
- WebGL
- GLSL shaders
