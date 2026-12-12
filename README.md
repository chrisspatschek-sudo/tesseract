# Tesseract

A generator for compact, crystalline 3D forms built from procedural extrusions. Every form is raymarched through signed distance fields and rendered progressively with physically based materials: matte and lacquered metals, copper or gold accents, wear, fractures and a little rust. Forms can be exported as images or as 3D meshes for printing, CAD and 3D tools.

Everything runs in one HTML file in the browser. There is no build step and no server.

![A Tesseract form, seed 7777](docs/screenshot.png)

**[Open Tesseract](https://chrisspatschek-sudo.github.io/tesseract/)**

## Features

- **Procedural forms:** each seed produces a different arrangement of blocks, framed plates, stepped extrusions, rings and shards. Kaleidoscopic folds, crumple creases, bending and compression combine them into one dense shape.
- **Always one piece:** a CPU copy of the distance field checks every form on a voxel grid and rejects variations that fall apart. The result is trimmed to a compact crystalline outline.
- **Holes:** optional box-shaped pores turn the form spongy without splitting it.
- **Damage:** jagged fracture planes, chipped corners and dents. Breaks expose raw material.
- **Materials:** base metal (Champagne, Graphite, Bone), lacquered planes (Navy, Ink, Light grey) under a clear coat, accent metal (Gold, Copper, Steel) and corroded steel.
- **Surface detail:** per-piece micro finishes (brushed, bead-blasted, hammered, turned), directional scratches, worn edges, smudges, grime and dust.
- **Rendering:** GGX microfacet shading with importance-sampled reflections, soft shadows, ambient occlusion and a studio light setup. The image refines at full resolution while the view is still.
- **Export:** PNG and JPEG at render resolution; STL, OBJ (with materials), PLY (with vertex colours) and GLB (with PBR materials).

## Usage

Open `index.html` in a current desktop browser with hardware acceleration on (Chrome, Edge, Firefox or Safari). You can open the file directly or serve it from any static host.

| Action | Mouse / touch | Keyboard |
|---|---|---|
| Orbit | Drag | Arrow keys (canvas focused) |
| Zoom | Scroll wheel or pinch | `+` and `-` |
| New form | **New form** button | `N` |
| Recall a form | Type a number into **Seed** | |

While nothing moves, the image keeps collecting light paths and gets cleaner. The status line in the bottom bar shows the progress.

## Settings

**Structure**

| Setting | Range | Default | Effect |
|---|---|---|---|
| Folds | 2–6 | 4 | Number of nested pieces |
| Crumple | off–4 creases | 2 | Folds the whole form along random planes |
| Compression | 0–60 % | 20 % | Squashes the form vertically |
| Holes | off–100 % | off | Size of the box-shaped pores |
| Hole spacing | 0.6–1.6× | 1× | Distance between pores |
| Symmetry | off–8-fold | off | Radial repetition |
| Asymmetry | 0–100 % | 50 % | Share of fold axes that offset instead of mirroring |
| Extrusion | 0.5–1.8× | 1× | Length of the extruded pieces |
| Irregularity | 0–100 % | 30 % | Gentle bending and twisting |
| Damage | 0–15 % | 15 % | Fractures, chips and dents |

**Surfaces**

| Setting | Range | Default |
|---|---|---|
| Lacquered planes | 0–100 % | 45 % |
| Accent pieces | 0–40 % | 8 % |
| Patina | 0–6 % | 6 % |
| Base metal | Champagne, Graphite, Bone | Graphite |
| Planes | Navy, Ink, Light grey | Ink |
| Accent | Gold, Copper, Steel | Copper |
| Wear and scratches | 0–100 % | 25 % |
| Surface relief | 0–150 % | 20 % |
| Reflection strength | 0–150 % | 100 % |

**Light and image**

| Setting | Range | Default |
|---|---|---|
| Light rotation | 0–360° | 0° |
| Light diffusion | 0–100 % | 40 % |
| Shadow fill | 0–100 % | 35 % |
| Exposure | 0.3–2.5 | 1.0 |
| Light bounces | 2–5 | 4 (3 on phones) |
| Resolution | Fast, Balanced, High | Balanced (Fast on phones) |

Resolution sets the render scale per side relative to your screen's pixels: Fast 75 %, Balanced 112.5 %, High 150 %. Balanced and High are supersampled. They look sharpest but take longer to refine.

## Export

The **Export** section sits at the bottom of the Settings panel.

- **Images:** PNG or JPEG of the current render at render resolution. Export once the status line shows a high percentage or "Done".
- **3D models:** choose a **Mesh detail** (Draft, Fine or Ultra: 128, 192 or 256 grid steps, roughly 140,000 to 570,000 triangles) and the **Longest side** in millimetres. The model is centred, with its base at zero.

| Format | Contents |
|---|---|
| STL | Binary, Z-up, millimetres. For 3D printing and CAD. |
| OBJ | Y-up, millimetres, one group per material. Downloads as a .zip together with its .mtl file. |
| PLY | Binary, vertex colours per material. |
| GLB | glTF 2.0 with metal/roughness materials, in metres. Opens in Blender, online viewers and AR tools. |

Meshes contain the full geometry: holes, damage, bending, compression and the compact outline. Surface textures, scratches and rust colouring exist only in the render.

The meshes are closed and consistently oriented. A few spots per model can have an edge shared by more than two triangles. Slicers such as PrusaSlicer, Cura and Bambu Studio repair this automatically on import.

## How it works

- **Geometry:** a seeded generator builds up to six levels. Each level folds space (mirror or offset per axis), rotates it and places one primitive that hangs off a point inside the previous one. Crumple planes, a smooth sine warp and polar symmetry act on the whole field. The distance stays conservative, so the raymarcher never overshoots.
- **Connectivity check:** the same field is ported to JavaScript and sampled with an octree into a voxel grid. A flood fill counts the parts. Variations with stray parts are rejected, and accepted forms are confirmed on a finer grid.
- **Compact outline:** the solid's centroid and the radius holding 70 % of its volume define a cube cut by an octahedron, rotated per seed, which trims the outer parts.
- **Shading:** materials use a metallic/roughness model with GGX, height-correlated Smith masking and multiple-scattering energy compensation. The first frame uses a prefiltered studio environment for a clean preview. Later frames importance-sample visible normals (Heitz 2018) and converge to exact glossy reflections.
- **Accumulation:** a small preview renders while you move. Once the view is still, full-resolution passes accumulate in a half-float target, split into bands to keep the page responsive. The display pass applies Catmull-Rom reconstruction, halo-free sharpening and Khronos PBR Neutral tone mapping.
- **Mesh export:** dual contouring with a QEF vertex per surface component and cell keeps sharp edges. Materials come from the same field.

## Credits

- Concept and design: Chris Spatschek
- [three.js](https://threejs.org) r128 (MIT), loaded from cdnjs
- [Archivo](https://fonts.google.com/specimen/Archivo) and [Figtree](https://fonts.google.com/specimen/Figtree) (SIL Open Font License), loaded from Google Fonts

## License

[MIT](LICENSE)
