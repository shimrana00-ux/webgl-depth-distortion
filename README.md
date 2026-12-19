# WebGL Depth Distortion Engine

A fragment shader that bends a procedural scene around your pointer like a lens with actual depth to it. The closer a pixel sits to the lens centre, the harder it gets pushed, and the color channels split apart at the edges the way a cheap camera lens fringes.

Four scenes to distort — a neon grid, rings, a checker tunnel, and waves — plus sliders for strength, lens size, color split, and speed. Hold the pointer down to deepen the effect, flip Invert lens to pull instead of push, and Save PNG grabs a still of whatever is on screen.

Raw WebGL in one `index.html`. No libraries, no build step.

Built by Shimran Alam.

Play: https://shimrana00-ux.github.io/webgl-depth-distortion/

![WebGL Depth Distortion Engine demo](demo.svg)
