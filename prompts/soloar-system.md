Build an interactive 3D solar system visualization using Three.js and vanilla JavaScript in a single HTML file.

Requirements:
- All 8 planets with accurate relative sizes and orbital distances (use logarithmic scale for visibility)
- The Sun at the center with a glowing effect (emissive material + point light)
- Planets orbit the Sun at different speeds (Mercury fastest, Neptune slowest)
- Each planet should have:
  - Accurate colors/textures (use procedural or solid colors, no external images)
  - Axial tilt and rotation (planets physically tilted on their axes)
  - Saturn with rings
  - Earth with a moon orbiting it
- Asteroid belt between Mars and Jupiter (particle system)
- Interactive controls:
  - OrbitControls for camera (zoom, pan, rotate)
  - Click on a planet to show an info card (name, diameter, distance from sun, orbital period, mass, axial tilt, orbital velocity, orbit position, fun fact)
  - Time speed slider (0.1x to 10x) to speed up/slow down orbits
  - Pause/Play button
  - Planet labels with toggle on/off option
  - Planet selector dropdown to focus camera on a planet
- Starfield background (particle system)
- Smooth animations at 60fps
- Simulation time display (elapsed days and years)
- Beautiful UI overlay with:
  - Title "Solar System Explorer"
  - Current simulation speed display
  - Real-time orbit progress tracking
  - Educational data for each planet
- Dark theme, modern aesthetic with subtle glow effects
- Responsive design

Make it visually stunning and educational.

Educational Features:
- Real-time orbital position tracking (percentage of orbit completed)
- Orbital velocity calculations using Kepler's laws
- Accurate mass, diameter, and distance data
- Axial tilt information for each planet
- Simulation time counter showing days and years elapsed
