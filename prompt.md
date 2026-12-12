# Snow Globe Village — Prompt Specification

Create a **single-file HTML5 + WebGL 2 experience** (`snowglobe-village.html`) rendering a 3D interactive halftone snow globe of a lit Christmas village inside a minimalist white gallery frame.

## 1. Visual & Rendering Pipeline
- **Grid & Canvas**: `264 × 129` projection grid (`1232 × 1032` logical aspect) rendered at `1.5×` (`1848 × 1548`) in WebGL 2 (`preserveDrawingBuffer: true`).
- **Halftone + Dual Bloom**: Depth-tested 3D point cloud shaded with edge-aware brightness, converted into per-cell analytic circular/elliptical halftone dots (`FS_DOTS`), then composited over `#05070f` with tight (`0.65`) and wide (`0.45`) Gaussian bloom passes plus CRT scanlines.
- **Glass Dome**: Analytic ray-sphere intersection featuring iridescent rim shading, Fresnel tint, a reflected 4-pane window highlight, and progressive sweep reveal.

## 2. 3D Village & Choreography
Reveal elements sequentially from `t = 0.05s` to `6.5s`:
- **Base & Ground**: Lathe-turned wooden pedestal with gold trim and `32` chased studs, sculpted snow floor, and a specular frozen pond.
- **Village**: Four angled cottages (including a church tower with spire & star), glowing flickered windows, eave fairy lights, icicles, and rising chimney smoke.
- **Centerpiece & Props**: Tall central fir with spiral lights, gold tinsel, baubles, and star topper; surrounding pines, street lamps, snowman, `5` wrapped gifts, curved fence, Santa, and an ice skater circling the pond.
- **Snow & Backdrop**: `900` physics-simulated snowflakes inside the dome (swirling on shake, settling on snow), plus outside wind-reactive snow, aurora band, stars, bokeh lights, and star flares.
- **Typography**: Glowing typewriter `* M E R R Y   C H R I S T M A S *` bottom banner (`t = 6.5s`) and crisp post-bloom `@anuragdotdev` signature.

## 3. Audio, UI & Interactions
- **Gallery UI**: `#ffffff` mat, top-left wordmark (`Snow Globe Village · @anuragdotdev`), rounded framed canvas with a `2px` auto-shake progress bar (`17s` cycle), and a floating dark frosted pill toolbar (`ui-idle` auto-hide after `2.5s`).
- **Controls**: **Shake** (click globe / `Space`), **Pause** (`P`), **Sound** (`M` — procedural Web Audio `"Silent Night"` music box + shake chimes), **Save PNG** (`S`), **Copy PNG** (`C`), **Hide UI** (`H`), and smooth pointer-driven 3D camera tilt.
