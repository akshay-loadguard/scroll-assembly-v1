# Assembly V1.2 — Scroll-Driven 3D Viewer

Single-file interactive product explainer. A GLTF model loads, merges into 5 material groups at runtime, then a GSAP ScrollTrigger timeline drives the camera and mesh positions as the user scrolls.

## Files

| File | Size | Purpose |
|------|------|---------|
| `assembly-scroll.html` | 26 KB | Everything: renderer, scroll logic, UI |
| `Assembly_V1.2.gltf` | 8.5 MB | Scene graph + material definitions |
| `Assembly_V1.2.bin` | 5.1 MB | Raw geometry buffers |

> **Asset size warning:** The GLTF has 16,023 meshes / 32,047 nodes (CAD export). See [Reducing Asset Size](#reducing-asset-size).

## Dependencies (CDN, no install)

- **Three.js r0.168** — WebGL renderer + GLTFLoader + BufferGeometryUtils
- **GSAP 3.12.5** + ScrollTrigger — scroll-linked animation timeline

## How It Works

### Boot sequence
1. `WebGLRenderer` initialises on a fixed `75vw` canvas (right side)
2. `GLTFLoader` downloads the model; progress shown in loader overlay
3. 32k nodes are sorted into 5 named buckets by `node.name` prefix:
   - `Top Enclosure` → `top` (silver lid)
   - `Base Plate` → `base` (underside)
   - `Metal Flange` → `flange` (panel-mount bracket)
   - `Battery Pack` → `battery`
   - `Board~*` → `pcb` (everything else)
4. Each bucket is merged into **one `THREE.Mesh`** via `mergeGeometries` — reducing draw calls from 16k → 5
5. Original GLTF scene is discarded; only the 5 merged meshes remain

### Scroll timeline (7 phases, `600vh` scroll driver)

| Progress | Phase | What happens |
|----------|-------|--------------|
| 0–20% | Explode | Top/base split vertically, flange/battery slide out, spotlight fades in |
| 20–38% | PCB hero | Camera rushes in tight (26% of fit radius) on the bare board |
| 38–62% | Reassemble | Parts snap back, camera zooms out to full product view |
| 62–77% | Door mount | Camera orbits 180° to rear; thin door panel slides into U-clamp |
| 77–93% | QR scan | QR code fades in; green scan line sweeps top→bottom |
| 93–100% | Hold | Camera holds on QR |

Camera uses spherical coordinates (`camRadius`, `camPhi`, `camTheta`) tweened by GSAP into a `lookAt` in the render loop.

### Left panel slides

Five `.slide` divs (`#s0`–`#s4`) in `#text-col` (fixed `25vw`). The `show(i)` function toggles the `on` class based on scroll progress thresholds.

## Editing Content

### Change slide text
Edit the `.slide` divs in the HTML body — each has a `.kicker`, `.headline`, and `.body` paragraph.

### Swap the 3D model
1. Replace `Assembly_V1.2.gltf` + `Assembly_V1.2.bin` with your files
2. Update the `COMPONENT_PREFIXES` array (line ~220) to match your node names:
   ```js
   const COMPONENT_PREFIXES = ['Your Part A', 'Your Part B', ...];
   ```
3. Update the bucket sort conditions (~line 254) to match your prefixes
4. Adjust `eUp`, `eDown`, `eOut` distances in `setup()` if parts need different explosion offsets

### Adjust scroll speed / easing
`scrub: 1.8` on the `ScrollTrigger` controls lag. `600vh` on `#driver` sets total scroll distance.

## Reducing Asset Size

The model is 13.5 MB uncompressed. Best option:

```bash
npm install -g gltfpack
gltfpack -i Assembly_V1.2.gltf -o Assembly_V1.2.glb -cc
```

Then update the loader path in HTML and add `MeshoptDecoder`:
```js
import { MeshoptDecoder } from 'three/addons/libs/meshopt_decoder.module.js';
loader.setMeshoptDecoder(MeshoptDecoder);
loader.load('./Assembly_V1.2.glb', ...);
```

Expected result: ~1–2 MB (85–90% reduction). No quality loss for a viewer.

## Running Locally

```bash
# Any static server works — file:// won't load the GLTF due to CORS
npx serve .
python -m http.server 8080
```

## Agent Context (for AI tools)

- All logic is in one `<script type="module">` block starting at line 100
- `S` object (line 174) holds all GSAP-tweened state; render loop reads it every frame
- `MESH` object holds the 5 merged meshes after load
- `setup()` (line 369) runs once after merge, builds the GSAP timeline and ScrollTrigger
- `loop()` (line 547) is the render loop — applies `S` values to mesh positions and camera
- No build step, no bundler, no framework
