---
name: celestial-shader
description: Build real-time WebGL raymarched visualizations of astrophysical objects -- black holes, quasars/AGN, pulsars, neutron stars, white dwarfs, accretion disks, nebulae and molecular clouds, planets/moons/asteroids, planetary atmospheres and rings, comets, supernova remnants, or any single self-contained astronomical/astrophysical object -- as one self-contained HTML file with a vanilla fragment shader (no Three.js). Use whenever the user asks to visualize, render, simulate, or "show me" any astronomical object, even without saying "shader" or "WebGL" -- e.g. "make a pulsar", "visualize a quasar", "show me a neutron star", "build a black hole simulator", "render a nebula", "make Jupiter". Front-loads the actual physics (which TRANSPORT model moves light to the camera, which EMISSION model gives it color, the governing equations of each, blackbody vs line vs non-thermal vs reflected color) before any code is written, and bakes in fixes for a recurring set of rendering bugs found across many iterations. Consult before writing shader code for this kind of visualization, even a "quick" one. NOT for star clusters, galaxies-as-star-fields, or cosmological large-scale structure -- those are particle/point-rendering problems, not single-object raymarching (see the scope-out in this file).
---

# Celestial Shader

Builds real-time, physically-grounded WebGL raymarched visualizations of
**single** astrophysical objects as one HTML file. This skill exists because
doing it well requires two things most attempts skip: actually deriving the
physics before writing shader code, and avoiding a specific, recurring set of
rendering bugs that don't look like bugs until someone points at the screen.

## The core idea: transport × emission, not a bestiary

The single biggest structural mistake -- one this skill made in its first
version -- is to treat **one specific object's rendering approach as the
universal skeleton**. The first scaffold hardcoded the geodesic light-bending
loop with "absorbed at the horizon / escaped past some radius" termination
directly into `main()`, as if every celestial object were a compact mass in
vacuum. It isn't. A nebula bends no light and has no surface; a planet is an
opaque ball with reflected sunlight; Saturn's rings are a scattering medium.
Feeding any of those through a geodesic loop produces nonsense.

Objects do not vary infinitely from a *shader-architecture* standpoint. They
factor into two nearly-independent choices:

**TRANSPORT model -- how a photon physically gets from the object to the
camera.** This determines the *structure of the marching loop*:

- **A. Geodesic bend.** Vacuum exterior of a compact mass. Rays curve; you
  integrate null geodesics. Black holes, neutron stars, quark stars, quasar
  central engines. (Birkhoff's theorem: the exterior is Schwarzschild
  regardless of composition -- see physics doc.)
- **B. Volumetric emission-absorption.** A participating medium the ray passes
  *through*, accumulating emitted light and being attenuated (Beer-Lambert).
  Nebulae, molecular clouds, comet comae, supernova remnants, a gas disk seen
  edge-on, an atmosphere viewed in transmission. The radiative-transfer
  integral `dI/ds = j - kappa*I`.
- **C. Surface hit + shading.** The ray strikes an opaque boundary and you
  shade that point with a reflectance/BRDF model. Rocky and icy planets,
  moons, asteroids, and the photospheres of ordinary stars and white dwarfs
  (limb-darkened emissive surfaces rather than reflective ones).
- **D. Scattering-dominated medium.** Like B, but *scattering* (redirecting
  incident light via a phase function) dominates over intrinsic emission.
  Planetary atmospheres (Rayleigh/Mie), planetary rings, dusty reflection
  nebulae. Needs a phase function and at least single-scattering toward a
  light source, not just emit-and-absorb.
- **E. Discrete-particle aggregate.** Thousands-to-billions of individually
  tiny sources: star clusters, galaxies rendered as star distributions,
  debris disks, asteroid belts as particles. **This is NOT a raymarching
  problem and this skill's scaffold is the wrong tool for it** -- see "What
  this skill is deliberately wrong for" below.

**EMISSION model -- where the object's color physically comes from.** This
determines the *color function*, independently of the transport loop:

- **1. Thermal continuum (blackbody).** Emits by temperature. Stars, white
  dwarfs, accretion-disk plasma, dust re-radiating in IR. Use the
  `blackbodyApprox` ramp + real Doppler/gravitational shifts. Color is set by
  a temperature parameter.
- **2. Line emission.** Discrete recombination and forbidden lines from
  ionized gas -- **not a Planck continuum**. HII regions / emission nebulae
  (Halpha, [O III], [S II]), planetary nebulae, SNR shocks. Color comes from
  ionization state and fixed line wavelengths, NOT from a blackbody ramp.
  Running nebular gas through `blackbodyApprox` is physically wrong.
- **3. Non-thermal.** Synchrotron and curvature radiation from relativistic
  particles in magnetic fields. Quasar/AGN jets, pulsar beams, SNR
  synchrotron. Reads as a hard blue-white-to-violet roughly independent of
  "temperature"; drive brightness from beaming/collimation, not a temperature
  gradient.
- **4. Reflected / scattered starlight.** The object shines by redirecting an
  external source's light: albedo times a scattering phase function. Planets,
  moons, rings, reflection nebulae. Color = source spectrum times the medium's
  wavelength-dependent scattering/albedo (e.g. Rayleigh `~lambda^-4` blue sky,
  icy-moon high albedo, rocky-body low albedo).

**Any object is a composition.** Pick the transport model(s) and emission
model(s) it needs, then compose:

| Object | Transport | Emission |
|---|---|---|
| Accreting black hole | A (+ B for the disk) | 1 (+ Doppler/redshift) |
| Isolated black hole | A only | (none of its own; lenses the background) |
| Quasar / AGN | A + B (disk) + collimated B (jet) | 1 (disk) + 3 (jet) |
| Pulsar / neutron star | A (surface at R) + beam | 1 (surface) + 3 (beam) |
| White dwarf | C (emissive surface) | 1 + limb darkening |
| Emission nebula (HII) | B + D (dust) | 2 (+ 4 for reflection component) |
| Planetary nebula | B (shell) | 2 + 3 (central-star-driven) |
| Molecular / dark cloud | B (absorption-dominated) | mostly extinction; 4 if reflection |
| Comet | C (nucleus) + B (coma/tail) | 4 (dust tail) + 2 (ion tail) |
| Rocky/icy planet | C (+ thin D atmosphere shell) | 4 (+ 1 if self-luminous/lava) |
| Gas giant | C (cloud-deck surface) + D (atmosphere) | 4 |
| Planetary rings | D (thin scattering slab) | 4 |
| Supernova remnant | B (+ A negligible) | 2 + 3 |
| Ordinary star | C (emissive photosphere) | 1 + limb darkening |

Some cells are genuinely hard or out of scope (full Kerr geodesics, true
multiple scattering) -- say so rather than faking them.

## Philosophy: physics first, polish second

The other big failure mode is writing a "visually plausible" shader first and
patching it toward correctness with screenshots. That produces years of
whack-a-mole. Do it in the other order:

1. **Classify the object on both axes above.** Which transport model(s)?
   Which emission model(s)? Write this down first -- it dictates the loop
   structure and the color function before you write either.
2. **Derive or look up the actual governing equation** for the chosen
   transport. Not a tunable constant that "looks right" -- the real reduced
   equation for this regime. See `references/phenomena-physics.md`, which is
   now organized as: universal emission models, universal transport models,
   then per-object entries expressed as compositions of those.

   **Separate two kinds of claim and treat them differently:**
   - *Structural equations that are provably composition-independent.*
     Birkhoff's theorem (Schwarzschild exterior regardless of what the mass
     is), the radiative-transfer equation (holds for any emitting/absorbing
     medium). Reusing these across objects is *correct physics*, not a
     shortcut. Name the theorem when you rely on one.
   - *Object-specific parameter values* (compactness, temperature, density,
     albedo, ionization, rotation, field strength, opacity, spatial scale).
     These do NOT transfer between objects just because the transport
     equation does. **Validate each independently for the specific object,
     every time** -- do not port a value from a previous build, and do not
     substitute a generic bound for a real value without saying so. If a value
     is genuinely a visualization-scale choice with no physical anchor (common
     for spatial scale, opacity, and exposure), say *that* plainly rather than
     dressing it as derived.
   - **Watch for scale conflation** (see physics doc and pitfalls #10): don't
     let "extremely dense" or "very hot" become a single dial tuning two
     physically unrelated parameters.
3. **Identify the one or two visual signatures that actually define the
   object**, and get them right before secondary polish. An accreting black
   hole: black shadow + photon ring + lensed disk. A pulsar: the *sweeping*
   beam at the correct period. An emission nebula: **ionization
   stratification** (teal [O III] near hot stars grading to red Halpha
   outward) plus dark dust lanes -- a uniform colored fog is not a nebula. A
   planet: the terminator (day/night boundary) and, if it has one, the
   atmospheric limb/rim. Get the signature first.
4. **Get color from the right emission model**, per the classification --
   blackbody ramp for thermal, line palette for line emission, fixed
   blue-white for non-thermal, albedo×phase for reflected. Never hand-pick RGB
   for something that has a real emission physics.
5. **Only then** write the shader, starting from `assets/scaffold.html`. The
   scaffold now cleanly separates the object-independent pipeline (camera,
   controls, tonemap, dither, starfield) from a single swappable
   `traceAndShade(ro, rd)` where the transport+emission lives. Two worked
   transports are provided: the geodesic black hole (in the physics doc) and a
   full volumetric nebula (`assets/example-nebula.html`).
6. **Validate against the physics**, not just "does it look cool." Does the
   defining signature actually appear? Are colors derived, not picked? For
   volumetric objects: does density reach zero *inside* the march bound so the
   bounding volume isn't visible as an edge (pitfalls #13)?

## Workflow

1. **Classify (both axes) and read the relevant physics.** Read the universal
   emission and transport sections of `references/phenomena-physics.md`, then
   the specific object entry. If several objects are requested, read all
   relevant sections before writing any code.
2. **Validate every parameter for THIS object, separately.** For each numeric
   parameter (compactness/radius, temperature, density, albedo, ionization,
   opacity, rotation, field strength, spatial scale, exposure), write down its
   source: a named theorem, a real literature figure for this object, or an
   explicit visualization-scale estimate flagged as such. None may be copied
   unchecked from a previous build. Values in the physics doc are
   representative starting points, not pre-validated for every variant.
3. **Read `references/shader-pitfalls.md` in full before writing shader
   code.** Not optional even when the task feels routine. It now covers both
   the original compact-object bugs (#1-#12) and the volumetric/surface/
   scattering bugs (#13-#18), including the bounding-volume-clip bug and the
   don't-blackbody-line-emission bug this skill shipped and had to fix.
4. **Copy `assets/scaffold.html`.** It has the working camera, resize, quality
   tiers, HUD, dithering, vignette, ACES tonemap, anti-aliased noise helpers,
   and starfield already correct and object-independent. Fill in only
   `traceAndShade`.
5. **Fill in the transport loop and emission** for your classification. Keep
   any adaptive step size a *smooth* function of position (pitfalls #6). For
   volumetric transport use the continuous emission-absorption accumulation
   (pitfalls #5, #13-#14), never a binary crossing test.
6. **Self-check** against the checklist at the bottom of the pitfalls doc.

## Performance checklist

- **Compile-time loop ceiling** (`const int HARD = 600;`) with a **runtime
  uniform** (`uMaxSteps`) checked via early `break` -- GLSL ES 1.00 needs
  compile-time loop bounds.
- **Quality tier UI** (Low/Med/High) driving step count, so weak GPUs cope.
- **Adaptive step size, smooth in position.** For geodesic transport, tie it
  to local acceleration/curvature, not radius alone. For volumetric transport,
  a near-constant step across the bounded medium with per-pixel start jitter
  (pitfalls #14) is usually right; ray-vs-bounding-volume to skip empty space.
- **Early-exit every loop** on the condition that actually ends the ray:
  capture/absorption (geodesic), transmittance saturating `trans < ~0.006`
  (volumetric), surface hit (surface), or escape past the bound.
- Don't recompute per-step invariants; precompute outside the loop.
- Prefer a **single fullscreen-triangle pass**; fake bloom with a
  tight+wide double Gaussian rather than multi-pass framebuffers.
- Keep procedural noise to ~5 octaves; band-limit with `fbmAA`.

## What this skill is deliberately wrong for

Being honest about scope is part of the skill, not a gap in it. A real-time,
single-pass fragment-shader raymarcher is the wrong tool for:

- **Star clusters and galaxies rendered as star populations, and cosmological
  large-scale structure.** These are millions-to-billions of discrete point
  sources (transport model E). The right approach is instanced/point sprite
  rendering with a density distribution, not marching a continuous field per
  pixel. A galaxy rendered as a smooth volumetric glow can be *evocative*, but
  it is a fog approximation, not a star field -- say which one you're building.
  If the user wants an actual particle galaxy, this scaffold is not it.
- **Physically correct multiple scattering** (thick clouds, deep atmospheres,
  optically thick dusty media where photons scatter many times). Single-pass
  can do single-scattering plus a cheap ambient/multiscatter fudge; true
  multiple-scattering global illumination needs a different architecture.
- **Solved radiative transfer with real opacities** (GRMHD-style imaging).
  Everything here is simplified front-to-back compositing with derived-but-
  approximate emission, not integrated absorption/emission coefficients
  against tabulated opacities. Fine for visualization; don't claim more.
- **Scenes of multiple interacting bodies, orbital dynamics over time, or
  collisions.** This renders one object (optionally with its own disk/rings/
  atmosphere/coma). It is not an N-body integrator or a scene renderer.

When a request falls in one of these, say so and offer the honest nearest
thing (e.g. "I can give you a volumetric *glow* that reads as a galaxy but
isn't a real star distribution -- or a proper particle renderer, which is a
different build") rather than forcing it through the raymarcher.

## Reference files

- `references/phenomena-physics.md` -- universal emission models, universal
  transport models, then per-object physics (compact objects, nebulae/
  volumetric, planets/surfaces, atmospheres/rings/scattering) expressed as
  compositions. Read the relevant sections before writing code. For an object
  not listed, classify it on both axes and derive from the matching universal
  section rather than guessing.
- `references/shader-pitfalls.md` -- the bug checklist, #1-#12 (compact-object
  / general) and #13-#18 (volumetric / surface / scattering). Read in full
  before writing shader code, every time.
- `assets/scaffold.html` -- object-independent WebGL1 raymarcher core with a
  single swappable `traceAndShade`. Copy it, don't rewrite it.
- `assets/example-nebula.html` -- a complete worked volumetric example
  (emission-absorption transport + line emission + dust scattering/extinction
  + ionization stratification). Second reference transport alongside the
  geodesic one, so the scaffold isn't documented against a single regime.
