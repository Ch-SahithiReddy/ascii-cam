# Phantom Cam — Real-Time Browser ASCII Studio

> **Try It Live:** [phantom-cam.netlify.app](https://phantom-cam.netlify.app/)

*Public showcase — source code is kept private.*

**Phantom Cam** transforms a live 720p webcam feed into high-DPI ASCII typography directly inside the browser at up to **60 FPS**—with zero backend servers, zero external ML dependencies, and complete privacy (every video frame stays locally on your device).

---

## How the Real-Time Engine Works

```mermaid
flowchart LR
    A["WebRTC Webcam\n(720p getUserMedia)"] --> B["Offscreen Canvas\nPixel Sampling"]
    B --> C["Luminance, Contrast &\nAuto-Exposure Calibration"]
    C --> D["Background Cutoff\nKeying"]
    D --> E["Glyph Density Mapping\n(4 Character Sets)"]
    E --> F["High-DPI Display Canvas\n(Up to 60 FPS + PNG Export)"]
```

- **Dual-Canvas Rendering Loop:** Captures live `getUserMedia` frames onto an offscreen canvas (`willReadFrequently: true`), samples cell-averaged pixel luminance, and renders crisp glyphs onto a `devicePixelRatio`-scaled HTML5 display canvas inside a `requestAnimationFrame` loop.
- **Luminance Quantization & Auto-Exposure:** Dynamically adjusts contrast, brightness, and frame-averaged auto-exposure before mapping each cell's intensity onto ordered character-density ramps across four typography modes (*Fine Detail* 70-character ramp, *Minimal*, *Unicode Blocks*, and *Katakana*).
- **Real-Time Background Cutoff:** Applies adjustable luminance thresholding to cleanly key out dark or bright backgrounds on the fly without requiring heavy segmentation models.

---

## Interactive Studio Controls
- **Color Palettes:** Lavender, Rose Gold, Ice Blue, Matcha, Editorial, and Full RGB color-mapped mode.
- **Typography & Grid:** Adjustable pixel resolution (`4px`–`18px`), contrast, brightness, and background cutoff sliders with live FPS telemetry.
- **Camera Utilities:** Auto-exposure toggle, backlit invert, mirror video, front/rear camera flip, fullscreen view, and one-click PNG snapshot export.

## Technologies
`JavaScript` · `HTML5 Canvas` · `CSS3` · `WebRTC (getUserMedia)` · `Netlify`

## License
All rights reserved. See [`LICENSE`](./LICENSE).
