# astro-experiments

Real-time WebGL raymarched shaders of specific, real astronomical objects,
served as static pages via [Astro](https://astro.build).

Each page is a single self-contained `.html` file — inline shader, inline
UI, no build step of its own — dropped into `src/pages/` and served as-is
by Astro's static-passthrough handling for plain HTML files.

## Pages

| Route | Object |
|---|---|
| `/blackhole` | **M87\*** — the EHT-imaged supermassive black hole in Messier 87 |
| `/nebula` | **Orion Nebula (M42)** |
| `/pulsar` | **Crab Pulsar (PSR B0531+21)**, including its real pulsar-wind-nebula torus/jet/wisp structure |

Each one targets the real object specifically (real mass, distance,
compactness, spin, structure, etc.) rather than a generic idealized version
of its category — see the in-page HUD copy on each for the specific
figures and sources.

## Running locally

```bash
npm install
npm run dev
```

Then open `http://localhost:4321`.

## Reference/

`Reference/` holds the house conventions these shaders are built against:

- `phenomena-physics.md` — governing equations, emission models, and
  transport models per object category (black holes, pulsars, nebulae, etc).
- `shader-pitfalls.md` — recurring WebGL1/GLSL ES 1.00 raymarching bugs
  (noise aliasing, banding, unbounded time terms, tonemap discipline) and
  their fixes.
- `celestial-shader.md`, `scaffold.html` — the authoring guide and base
  template new object pages are built from.

Read the relevant sections before adding or modifying a shader page.
