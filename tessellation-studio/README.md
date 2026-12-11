# Tessellation studio

A generative art toy that runs in the browser. It has three modes:

- **3D terrain**: an animated field of spiky low-poly peaks. Sliders set mesh density, peak height, speed, noise zoom, peak sharpness, camera distance and tilt. It has 7 colour themes, wireframe and solid switches, and the terrain rises under the mouse.
- **2D aesthetics**: animated wallpaper themes (Vaporwave, Lo-fi night, Sakura, Low-poly, Ink waves, Memphis). You can add a caption, film grain, a vignette and scanlines.
- **Anime characters**: original 3D chibi characters to pick from and customise: hair, eyes, mouth, outfit, colours, accessories, poses and backdrop.

Every mode saves a PNG (1×, 2×, 4×, or phone 9:16 in 2D mode).

**Live:** https://tomabytecode.github.io/tessellation-studio/

Keys: `H` hides the control panel, and `1` `2` `3` switch modes. Settings are remembered in the browser.

It is one HTML file that loads [three.js r128](https://threejs.org/) from cdnjs. The 3D modes need an internet connection; the 2D themes work offline.
