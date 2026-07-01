# Phenomena Physics

Governing equations, the defining visual signature, and the color/emission
model for each object. Read the relevant section before writing any shader
code. If the object isn't listed, derive it the same way: find the real
governing equation in reduced form, identify what's conserved, find its
actual surface/emission temperature, and build the shader's math from that
rather than from a tunable approximation.

**Important: this file mixes two different kinds of statement, and they
carry different weight.** Equations attributed to a named theorem (e.g. the
Schwarzschild reduction below, via Birkhoff's theorem) are
composition-independent and safe to apply directly. Specific numbers --
compactness ranges, temperatures, radii -- are representative, illustrative
starting points, not pre-validated values for every variant of an object.
Re-check them against the specific entity actually being requested before
using them, especially for an exotic or unlisted sub-type; don't treat this
file as a lookup table to copy from unchecked (see
`shader-pitfalls.md` #10 for what that mistake looks like in practice).

## Universal: blackbody color from temperature

Most of these objects emit thermally at some characteristic temperature.
Don't pick colors by eye -- derive them from a temperature parameter. A full
Planck-integral-to-RGB conversion is expensive per-pixel; this ramp
**approximates** the real blackbody locus closely enough for visualization
-- it is not a literal Planck-law -> CIE XYZ -> RGB computation, and should
be named and documented as an approximation so nobody downstream assumes
otherwise:

```glsl
vec3 blackbodyApprox(float t){
  t=clamp(t,0.0,1.6);
  vec3 ember=vec3(0.95,0.30,0.07);  // ~3000K -- cool, red/orange
  vec3 amber=vec3(1.00,0.62,0.22);  // ~5000K
  vec3 white=vec3(1.00,0.95,0.82);  // ~6500-9000K -- sun-like, white
  vec3 blue =vec3(0.74,0.82,1.05);  // 15000K+ -- hot, blue-white
  vec3 c=mix(ember,amber,smoothstep(0.0,0.40,t));
  c=mix(c,white,smoothstep(0.38,0.85,t));
  c=mix(c,blue ,smoothstep(0.95,1.55,t));
  return c;
}
```

Real anchor points for calibrating `t`, in actual Kelvin: ~3000K reddish,
~5800K white (Sun), ~10000K blue-white, ~30000K+ saturates toward blue
(human-perceptible color barely changes further even though the object
keeps getting hotter and more UV-luminous -- don't try to render "more blue
than blue" for extremely hot objects like neutron star surfaces; instead
push *luminosity*/overexposure rather than further hue shift).

Two real, physical effects multiply on top of this base color, not separate
decorative tints:

- **Doppler beaming/shift** from bulk motion (orbital velocity in a disk,
  jet velocity, rotation): `delta = 1/(gamma*(1-beta*cos(theta)))` where
  `theta` is the angle between the velocity and the line of sight toward
  the camera, `gamma = 1/sqrt(1-beta^2)`. The effective temperature scales
  by `delta` (Doppler shifts the blackbody curve itself, not just
  intensity). For brightness: specific intensity `I_nu` (intensity per unit
  frequency, which is what a per-pixel emission color effectively
  represents) transforms as `delta^3`; bolometric (frequency-integrated)
  intensity transforms as `delta^4` because the frequency measure itself
  also picks up a factor of `delta`. **This skill uses `delta^3`
  throughout -- the specific-intensity convention** -- because that's what
  a per-pixel RGB color is closest to representing. Worth stating
  explicitly if asked, rather than presenting it as the only correct
  exponent. Either way, this is what makes one side of a disk or one jet of
  a quasar dramatically brighter than the other.
- **Gravitational redshift**, only relevant for compact objects with
  significant `r_s/r`: `sqrt(1 - r_s/r)`, multiplying both the apparent
  temperature and overall brightness down for emission from deep in a
  potential well. Negligible for anything with `r_s/r << 1` (ordinary
  stars, white dwarfs) -- don't bother computing it there, it'll be
  numerically present but visually meaningless and just wastes cycles.

**Procedural turbulence (fbm/fbmAA) used for disk/surface texture is a
visual stand-in for turbulent structure, not a simulation of it.** Real
accretion disk turbulence comes from the magnetorotational instability
(MRI), differential rotation, and shocks -- genuine magnetohydrodynamics.
fbm is a convenient, cheap way to get plausible-looking turbulent texture
in real time; it has no relationship to the actual MHD that produces real
disk structure. Fine to use, just don't describe it as physically simulated
turbulence.

**Exposure/tonemap scale is itself an object-specific parameter, not a
fixed constant to copy between builds.** A quasar's accretion disk, a white
dwarf's photosphere, a pulsar's beam, and a black hole's disk span an
enormous real luminosity range. Copying the exposure multiplier from a
previous build the way `shader-pitfalls.md` #10 warns against for physical
parameters applies here too -- tune it for what this specific object's
brightness distribution actually needs (see `shader-pitfalls.md` #11 on
tonemap discipline for how that interacts with hiding texture detail).

### The four emission models (blackbody is only one of them)

The blackbody ramp above is the RIGHT color model for *thermal* emitters, and
the WRONG one for everything else. Classify the object's emission before
picking a color function:

1. **Thermal continuum (blackbody).** Stars, white dwarfs, accretion plasma,
   dust re-radiating in IR. Use `blackbodyApprox(t)` with Doppler/redshift
   multipliers. Covered above.
2. **Line emission.** Ionized gas radiates in discrete recombination and
   collisionally-excited *forbidden* lines, not a Planck continuum. The color
   is gated by ionization state -- NOT a temperature ramp. Do not run nebular
   gas through `blackbodyApprox`.

   **Line color constants: push to maximum sRGB saturation for the wavelength.**
   The sRGB gamut cannot represent a pure 656nm photon exactly, but it can
   get close. Do not "soften" the values -- real narrow-band images of these
   lines are vivid and pure, not pastel. Non-zero values in channels that
   should be near-zero (e.g. 0.14 green in Hα) dilute the hue visibly:
   ```glsl
   const vec3 C_HA   = vec3(1.00, 0.04, 0.05);  // Hα  656.3 nm -- pure saturated red
   const vec3 C_OIII = vec3(0.04, 0.95, 0.58);  // [O III] 500.7 nm -- vivid teal
   const vec3 C_SII  = vec3(0.94, 0.03, 0.04);  // [S II]  671.6 nm -- deep red (≈Hα hue)
   ```

   **Do not include Hβ in additive combined-light rendering.** Hβ at 486nm
   sits spectrally between [O III] teal and Hα red. In narrow-band imaging it
   is a separate channel you choose to include or not. In additive GLSL it
   contributes cyan to both the red zone and the teal zone simultaneously,
   pushing both toward neutral grey. Unless you are mapping it to a dedicated
   fourth output channel, leave it out.

   **Zone separation produces vivid colors; zone overlap produces grey.**
   Each ionization zone in a real nebula is dominated by ONE line: [O III]
   near the ionizing star, Hα in the recombination shell, [S II] at the
   photodissociation front. If you build `emissionColor(u)` with broad
   overlapping `smoothstep` ranges so that all lines are nonzero at mid-u,
   the additive sum of teal + red + deep-red averages toward a muddy neutral.
   Keep each zone's transition narrow enough that at any given `u` one term
   dominates:
   ```glsl
   float iOIII = smoothstep(0.60, 0.88, u);                          // high-ion core
   float iHa   = smoothstep(0.24, 0.48, u) * (1.0 - smoothstep(0.58, 0.78, u)); // recomb shell
   float iSII  = smoothstep(0.04, 0.22, u) * (1.0 - smoothstep(0.19, 0.34, u)); // outer front
   ```
   This is also more physically accurate -- real Strömgren stratification
   produces distinct zones, not a continuous blend of all lines everywhere.

   Line *ratios* depend on electron temperature (~10^4 K for an HII region --
   a real figure, but it sets ratios, not a blackbody hue) and on the local
   ionization parameter (proximity to and hardness of the ionizing source).
   Emissivity of recombination lines scales as density^2 (two-body process --
   emission measure `~ integral n_e^2 dl`); extinction by dust scales as
   density^1 (linear column). Getting those two exponents right is what makes
   clumps glow and lanes go dark correctly.
3. **Non-thermal (synchrotron / curvature).** Relativistic electrons spiraling
   in magnetic fields. Quasar jets, pulsar beams, SNR synchrotron. Reads as a
   hard blue-white to violet, roughly independent of any temperature dial;
   drive brightness from relativistic beaming (`delta^3`) and collimation/
   density falloff along the structure, with color comparatively fixed. Do not
   send it through the blackbody ramp.
4. **Reflected / scattered starlight.** The object emits nothing of its own; it
   redirects an external source. Color = source spectrum x wavelength-dependent
   albedo/scattering. Rayleigh scattering `~ lambda^-4` (blue sky, blue
   reflection nebulae); Mie scattering (roughly grey, forward-peaked, haze and
   dust); surface albedo (icy moons high and neutral, rocky bodies low and
   often reddish). Needs a light-source direction and a phase function (see
   transport model D below), not just a color.

An object can mix these: a nebula is line emission (2) plus dust
scattering/extinction (4), with embedded thermal stars (1). Compose them; do
not force one model onto all of it.

---

## Universal: the four transport models

Transport = how a photon gets from the object to the camera. It sets the
**structure of the marching loop**, independently of the color function. The
old scaffold hardcoded model A into `main()`; that was the structural bug that
made non-compact objects impossible. Pick the transport first.

### A. Geodesic bend (compact-mass vacuum exterior)

Rays curve; integrate null geodesics. Governing equation and full treatment in
the Black holes section below (reused across neutron/quark stars via
Birkhoff's theorem). Loop: velocity-Verlet advance of `pos`/`dir` under a
central acceleration, terminate on capture (`r < r_horizon`) or escape
(`r > ESCAPE`). Only compact objects need this; a planet or nebula must NOT
use it (deflection is unmeasurable and it just wastes cycles and invites bugs).

### B. Volumetric emission-absorption (participating media)

The ray travels straight (no bending for diffuse gas -- compactness ~ 0) and
integrates the radiative-transfer equation through the medium:

```
dI/ds = j(x) - kappa(x) * I        (emission j, absorption kappa)
```

Discretized front-to-back with transmittance `T` (= 1 - alpha), Beer-Lambert:

```glsl
// per step, straight ray, inside the bounded medium:
float dens = densityAt(p);                 // >= 0
vec3  emit = emissionColor(p) * dens*dens; // e.g. line emission ~ n^2
float dtau = kappa(p) * dens * dt;         // optical depth increment ~ n^1
acc   += trans * emit * dt;                // accumulate emitted light
trans *= exp(-dtau);                       // attenuate what's behind
if (trans < 0.006) break;                  // fully extincted -- early out
```

This is inherently continuous -- there is NO binary crossing test (pitfalls #5).
Requirements specific to this model: ray-vs-bounding-volume to skip empty
space; **density must fall to zero inside the bound** or the bounding surface
shows up as an edge (pitfalls #13); per-pixel start jitter to break slice
banding (pitfalls #14). Nebulae, molecular clouds, comae, SNR, edge-on gas
disks. Composite over the background with the surviving `trans` so dust lanes
correctly darken stars behind them.

### C. Surface hit + shading (opaque bodies)

March (or analytically intersect) until the ray meets a surface, then shade
that point. For a sphere, intersect analytically -- don't march a hard SDF
sphere, it's wasteful and the discontinuity invites the step-branch artifact
(pitfalls #6). Two sub-cases:

- **Reflective surface (planets, moons, asteroids):** shade with albedo x a
  BRDF (Lambert is fine as a base; add a specular/Fresnel term for icy or wet
  surfaces) lit by a star direction. The **terminator** (day/night boundary,
  `max(dot(N, L), 0)` softened) is the defining feature -- a uniformly lit ball
  is not a planet. Add a thin atmosphere shell (model D) for worlds that have
  one: a limb glow and a slight color shift toward the limb.
- **Emissive surface (stars, white dwarfs):** the surface emits thermally;
  shade with `blackbodyApprox` x **limb darkening** `mix(0.4, 1.0, dot(N,V))`
  (optically-thick atmosphere is cooler toward the limb). No external light
  needed. This is the existing white-dwarf treatment, generalized.

Surface normal for a sphere is just `normalize(hitPoint - center)`; perturb it
with a heightfield/normal-map from `fbm3` for terrain relief, or use it to
sample a procedural albedo (bands for a gas giant, maria/highlands for a moon).

### D. Scattering-dominated medium (phase functions)

Like B, but the medium mostly *scatters* an external source rather than
emitting. Needs a **phase function** `P(cos theta)` (theta = angle between view
and light) and single-scattering toward the source:

```glsl
// Rayleigh phase (small particles, wavelength-dependent), normalized:
float rayleigh(float mu){ return 0.05968 * (1.0 + mu*mu); }
// Henyey-Greenstein (dust/haze, g in [-1,1], forward-peaked for g>0):
float hg(float mu, float g){
  float gg=g*g;
  return (1.0-gg)/(12.566*pow(1.0+gg-2.0*g*mu, 1.5)); // 4*pi normalized
}
```

Per step: in-scattered light = source_intensity x phase(mu) x scattering_coeff
x transmittance-to-source (a short secondary tap, or a cheap analytic
approximation -- full shadowing is a second march you usually can't afford).
Rayleigh's `lambda^-4` gives blue skies and blue reflection nebulae (scatter
the blue channel more); Mie/HG gives grey forward-peaked haze and dusty tails.
Planetary atmospheres, rings (thin slab, often HG with strong forward peak from
ice), reflection nebulae. **True multiple scattering is out of scope** -- single
scattering plus a small ambient term is the honest ceiling here (pitfalls #16).

### E. Discrete-particle aggregate -- OUT OF SCOPE for this raymarcher

Star clusters, galaxies as star fields, debris/asteroid belts as particles,
cosmological structure. These are point/instanced rendering problems, not
per-pixel field marching. A smooth volumetric *glow* (model B) can evoke a
galaxy but is a fog, not a star distribution -- build it only if the user
accepts that, and say which one it is. Do not pretend the raymarcher produces a
real star population. See SKILL.md "What this skill is deliberately wrong for."

---

## Black holes (Schwarzschild, non-rotating by default)

**Governing equation.** Null geodesics in Schwarzschild spacetime, reduced
in the orbital plane (`u=1/r`): `d^2u/dphi^2 + u = 3*M*u^2`. This is the
exact, standard reduction of the geodesic equation (not an approximation)
to a Cartesian central acceleration that reproduces the true GR orbital
shape (not a Newtonian/fake inverse-square approximation, which gives half
the correct deflection -- the historical error GR corrected):

```glsl
vec3 hv = cross(pos, dir);
float h2 = dot(hv, hv);           // conserved specific angular momentum^2
vec3 accel = -1.5 * h2 * pos / pow(dot(pos,pos), 2.5);
```

Precision on what this is and isn't: the equivalence between this Cartesian
form and the reduced geodesic equation is **exact at the level of the
continuous ODE** -- the photon's spatial trajectory shape matches for any
impact parameter, including multiple loops near the photon sphere. The
force is, by construction, always a scalar multiple of `pos` (`accel =
-1.5*h2*pos/r^5`), i.e. always exactly parallel to the position vector --
that's the literal definition of a central force, not an assumption riding
on a particular coordinate choice. For any central force,
`d/dt(pos x vel) = pos x accel = 0` identically, since the cross product of
parallel vectors vanishes -- so angular momentum (here, `h2`) is conserved
by the structure of the force law itself, not something hoped for or
fragile to how it's discretized.

What's genuinely NOT exact is the **discretized integrator**: velocity-
Verlet is only *convergent* as `dt -> 0`, not bit-exact at any finite step
-- ordinary truncation error, worse where the trajectory curves sharply
(near the photon sphere), which is exactly the curvature-adaptive stepping
below is for. In practice, with steps as fine as `0.012` (in `r_s` units)
near the critical region, this error is small relative to a real-time
render's resolution -- but it's there, and "exact reduction of the
geodesic equation" should be understood as exact for the continuous system,
not as a claim that the numerical output is error-free.

Separately: this also does NOT integrate the full 4-coordinate geodesic
ODE system in `(t,r,theta,phi)` directly; it's the reduced 2-variable
orbital-plane equation lifted into 3D Cartesian form. For a static
rendered image, the spatial shape is all that matters, so this distinction
doesn't cost any visual accuracy -- but say "the exact reduced form of the
geodesic equation, integrated numerically," not "directly integrating
Einstein's equations," if asked to be precise about it.

Integrate with velocity-Verlet, adaptive step (smaller near the hole) --
see `shader-pitfalls.md` #6 for keeping that step continuous, and tying it
to local curvature (`length(accel)`-based) rather than radius alone for
better accuracy near sharp bends at a given radius, not just near the hole
in general. One thing curvature-adaptive stepping does NOT do: it doesn't
inflate photon-ring brightness by "sampling more in high-curvature
regions." The ring glow term is computed from `minR` -- the single closest
approach reached anywhere along the ray, tracked once via
`minR=min(minR,r)`, evaluated once at the end -- not from a per-step
accumulated sum. Finer stepping there makes `minR` converge closer to the
trajectory's *true* continuous closest approach (a coarse sampler can only
land at discrete points, never exactly at the true periapsis, and so
systematically overestimates it); it doesn't add brightness contributions
the way a step-weighted accumulation would. Contrast this with the disk
emission below the photon sphere, which IS a per-step accumulation -- and
which is deliberately normalized (`wnorm = sqrt(kBand)*dt`, see
`shader-pitfalls.md` #5) specifically so its total brightness doesn't drift
with local step density. That normalization is the actual fix for the
failure mode "more samples silently means more brightness" -- check for it
whenever adding a new per-step accumulation, but it isn't a concern for a
once-per-ray minimum-tracking value like `minR`.

Units: set `r_s = 1` (event horizon), `M = 0.5`.

**Rotation.** Real astrophysical black holes almost all rotate to some
degree, and the fully realistic metric is Kerr, not Schwarzschild. Default
to Schwarzschild anyway unless the user explicitly asks for a rotating hole
or for "maximum realism" -- full Kerr geodesic integration is substantially
more complex (no simple planar reduction; the orbital plane itself
precesses via frame-dragging) and the performance/complexity cost isn't
justified by default. State this as the default scope choice if asked,
rather than presenting Schwarzschild as the only physically valid option.

**Key radii (units of r_s):** event horizon `r=1.0`; photon sphere
(unstable circular photon orbit) `r=1.5` -- this is where the photon ring
comes from; ISCO (innermost stable circular orbit for matter) `r=3.0` --
the accretion disk's inner edge belongs here, not closer, since no stable
matter orbit exists inside it.

**Defining visual signature, for an *accreting* Schwarzschild black hole
(get this right before anything else):** an isolated black hole in
genuinely empty space has none of this -- no photon ring, no halo, nothing
but gravitational lensing of whatever background happens to be there. The
signature below requires an actual emitting source (a disk, or at minimum
a populated background) to light up:
1. The shadow must be **genuinely, flatly black** -- any ray whose
   backward-traced path crosses `r < r_s` represents no valid photon path
   to the camera, full stop (see pitfalls doc item 8).
2. A bright **photon ring** at the shadow's edge from rays that graze
   `r~1.5` and barely escape. The *geometric* brightening there is a real,
   purely gravitational lensing effect (nearby geodesics diverge sharply
   near the photon sphere, concentrating whatever light they're carrying)
   and falls out of the integration naturally given any source to
   illuminate it -- it is not a placed decoration. What it does NOT capture
   on its own is the full substructure real EHT-style images show (distinct
   sub-rings from photons completing different numbers of orbits, Doppler
   asymmetry, the disk's actual emissivity profile) -- those depend on what
   you choose to emit, not on the geodesic integration alone. More
   fundamentally: nothing here solves a real radiative transfer equation
   (absorption/emission coefficients integrated against optical depth, the
   way scientific GRMHD imaging codes work). This is simplified
   front-to-back alpha compositing with hand-tuned glow terms layered on
   top -- a visually faithful proxy for the lensing geometry, not a solved
   radiative field. Worth stating plainly rather than letting "photon ring"
   sound more rigorous than it is.
3. The disk's far side **lensed up and over (and under) the shadow** --
   this is what makes it read as a black hole rather than a circle with a
   ring around it. Requires fine enough step size in the `1.5 < r < 4`
   region that a ray looping most of the way around the hole still
   registers crossing the disk plane on its way back out.

**Background-lensing accuracy is quality-tier dependent, not unconditional.**
Sampling `background(dir)` with the post-integration direction does apply
real lensing -- but only if `dir` has actually reached its asymptotic
value. At low quality tiers (fewer steps), a ray can exhaust `uMaxSteps`
before crossing the escape radius, meaning the background gets sampled
with a not-yet-fully-bent direction. This is a real, if usually small,
accuracy gap that scales with the quality slider -- not something to claim
is structurally guaranteed regardless of settings.

**Color/emission.** Disk temperature follows the Shakura-Sunyaev profile
with the Novikov-Thorne zero-torque inner-boundary correction -- without
this term the naive `T ~ r^-3/4` power law incorrectly diverges as `r`
approaches the ISCO instead of going to zero there. Be clear that "zero
torque at the ISCO" is a **specific thin-disk radiative model's
assumption, not a universal GR fact** -- it's the standard choice for a
radiatively efficient, geometrically thin disk, and it's what's being
adopted here, not a law of nature. Real disks (per modern GRMHD
simulations) can show magnetic stress connecting across the ISCO and
advective inner flow that this term doesn't capture; thick/ADAF-style
disks violate this assumption outright. Adopting it is a real upgrade in
physical detail over the naive power law, but it narrows validity to "thin,
radiatively-efficient disk," not "correct for any accretion state":

```
T(r) ~ r^-3/4 * (1 - sqrt(r_in/r))^(1/4)
```

```glsl
float tn = (rd - DISK_I)/(DISK_O - DISK_I);       // normalized radius
float zeroTorque = pow(max(1.0 - sqrt(DISK_I/rd), 0.0), 0.25);
float t = baseTemp * pow(rd/DISK_I, -0.75) * zeroTorque;
```

This peaks just outside the inner edge (around `r ~ (49/36)*r_in` for the
real profile) rather than at the inner edge itself, and genuinely goes to
zero at `r_in` rather than diverging -- worth the extra term, it's cheap.
Apply Doppler beaming from Keplerian orbital velocity (`beta = sqrt(M/r)`,
capped below 1) and gravitational redshift `sqrt(1-r_s/r)` as described in
the universal section above.

**Polarization (out of scope, flagged for future extension).** Real
black-hole-adjacent emission, especially synchrotron radiation, is
significantly polarized, and modern renders increasingly model Faraday
rotation and magnetic-field structure through polarized radiative
transfer. None of that is implemented here -- full Stokes-parameter
transport is a substantial undertaking beyond a real-time single-pass
shader. If extending this skill in that direction, that's the right next
physics to add; leave a `// Future: polarization transport (Stokes
parameters), Faraday rotation` comment in the shader rather than silently
omitting it.

---

## Quasars / AGN (active galactic nuclei)

A quasar is the same supermassive-black-hole engine as above, but at a
different scale and luminosity regime, with two additional features that
define its look:

**Governing physics.** Same Schwarzschild (or Kerr, if spin matters to the
user) light-bending math as black holes -- reuse it. What's different is
the disk's physical state (radiation-pressure-dominated, often near or
above the Eddington luminosity, so it's far brighter and hotter at a given
radius than a quiescent stellar-mass black hole's disk) and the presence of
**relativistic jets**: collimated outflows along the spin axis, moving at a
significant fraction of `c` (often `beta > 0.9`), emitting via synchrotron
radiation rather than thermal blackbody.

**Defining visual signature:** the blindingly bright accretion disk
(should dominate the frame's dynamic range -- this is the one object where
heavy overexposure of the disk core is *correct*, unlike a normal black
hole shader where overexposure was a bug hiding texture) plus narrow
**bipolar jets** perpendicular to the disk plane. If the jet axis isn't
exactly perpendicular to the line of sight, relativistic beaming makes the
jet pointed more toward the camera dramatically brighter than the receding
one (`delta^3` or higher power for jets, since synchrotron beaming is even
more extreme than disk Doppler beaming) -- a one-sided-looking jet pair is
correct, not a bug, when the line of sight isn't edge-on to the jet axis.

**Color/emission.** The disk uses the same blackbody+Doppler model as a
black hole's disk, just hotter (push the temperature parameter higher,
toward/past the blue end). The jets are **synchrotron, not thermal** --
don't run them through the blackbody ramp. Synchrotron emission from a
power-law electron energy distribution reads as a hard blue-white to
violet color, roughly independent of a "temperature" parameter; render jet
brightness from the relativistic beaming factor and density/collimation
falloff along the jet axis, with color comparatively fixed (blue-white core,
maybe softening to dimmer blue/purple at the jet's outer edge from
synchrotron self-absorption), rather than from a temperature gradient.

---

## Pulsars / neutron stars

**Governing physics.** A neutron star is compact (`r_s/R` roughly 0.3-0.5,
meaning GR light bending is real and significant -- you can see noticeably
more than half the surface due to lensing, a genuinely distinctive and
correct feature, not an exaggeration) but it has a **solid surface**, not
an event horizon -- there's no shadow, the surface itself is what you're
lensing the view of. Reuse the Schwarzschild light-bending integration from
the black hole section, but terminate rays at the star's actual physical
radius `R` (rendering the surface there) instead of at `r_s`.

A pulsar specifically has an intense magnetic field (dipole, typically
misaligned from the rotation axis by some angle) that channels charged
particles into two narrow beams of radiation along the magnetic poles. As
the star rotates (periods from milliseconds to several seconds), the beams
sweep through space like a lighthouse; an observer sees a pulse each time a
beam crosses their line of sight.

**Defining visual signature:** the **sweeping beam and its period** is the
entire point -- a static glowing sphere with two cones is not a pulsar, a
*rotating* one with beams that visibly sweep at a controllable spin rate
is. Expose spin period as a user-controllable uniform/slider. The beam
geometry: compute the magnetic pole direction as the spin axis rotated by
the (fixed) magnetic obliquity angle, then further rotated by `spinRate *
time` around the spin axis; render two oppositely-directed narrow cones
from that direction, intensity falling off sharply (e.g.
`pow(max(dot(viewDir,beamDir),0.0), highPower)`) away from the cone axis so
they read as narrow beams, not a diffuse glow.

**Color/emission.** Surface temperature is extremely high (~10^6 K),
meaning the blackbody color has essentially saturated to blue-white/UV --
push the temperature parameter to the top of the ramp and express
"hotter" mostly through overexposure/brightness rather than further hue
shift (see the universal section's note on saturating-temperature colors).
The beams themselves are curvature/synchrotron radiation, not thermal --
treat them like the quasar's jets: a comparatively fixed hard blue-white
color, modulated by beam-axis falloff and rotation phase, not by a
temperature gradient.

---

## White dwarfs / degenerate stars

**Governing physics.** Far less compact than the objects above --
`r_s/R` is on the order of `0.0001`. **GR light bending is negligible and
not worth implementing.** Don't reuse the geodesic integrator here; it adds
real complexity and performance cost for an effect that would be
imperceptible at this compactness. This is a deliberate scope note: the
temptation to copy the black hole integrator "to be safe" should be
resisted -- check the actual compactness ratio for the object before
deciding whether relativistic light bending matters at all.

**Defining visual signature:** a small, intensely hot sphere with
**limb darkening** -- real stellar atmospheres are optically thick, so the
line of sight toward the limb (edge) passes through cooler, higher
atmosphere than the line of sight toward the center, making the center
visibly brighter than the edge. A standard limb-darkening law:

```glsl
float mu = dot(normal, viewDir); // cosine of angle from surface normal to viewer
float limbDarkening = mix(0.4, 1.0, mu); // simple linear law; the full
  // Eddington/quadratic limb-darkening coefficients are available if more
  // accuracy is wanted, but a linear law reads correctly for visualization
```

No accretion disk or jets in the base case -- it's just a sphere. (If the
user specifically wants a cataclysmic variable / binary system with mass
transfer, that's a separate accretion-stream feature layered on top, not
part of the core white dwarf render.)

**Color/emission.** Surface temperature ranges roughly 8,000K (older,
cooler) to 40,000K+ (young, hot) -- map directly through the blackbody ramp,
generally landing in the white-to-blue-white range. No Doppler/redshift
terms needed (negligible orbital velocities and gravitational well at the
surface relative to the objects above) unless the user specifically wants
fast rotation (some white dwarfs do spin rapidly) -- if so, simple
rotational Doppler from surface velocity is enough, no relativistic
treatment required at these speeds.

---

## Nebulae / emission regions (transport B + emission 2, often + D/4)

**Governing physics.** Diffuse gas and dust spread over parsecs; compactness
`r_s/R ~ 0`, so **no light bending** -- transport is straight-ray volumetric
emission-absorption (model B), NOT geodesic. The defining structure comes from
where the gas is ionized:

- **Emission nebula / HII region.** Hot young O/B stars (T ~ 30,000-45,000 K,
  thermal, use `blackbodyApprox` at the blue end for the stars themselves)
  ionize surrounding hydrogen; recombination produces line emission (model 2).
  **Ionization stratification is the defining signature:** near the ionizing
  star the gas is highly ionized -> [O III] teal dominates; farther out, past
  where the ionizing flux is absorbed (the Stromgren radius), the recombination
  zone glows Halpha red; shielded fronts show [S II]. Denser clumps self-shield
  and skew redder. A uniform pink fog is not a nebula -- the teal-core-to-red-
  outskirts gradient is the whole point.
- **Dark / molecular cloud.** Cold dense dust, absorption-dominated: little
  emission, high extinction (model B with `j ~ 0`, large `kappa`). Renders as
  dark lanes/silhouettes against brighter gas or background stars (Horsehead,
  Bok globules). Emissivity ~ n^2, extinction ~ n^1 (see emission model 2).
- **Reflection nebula.** Dust scattering nearby starlight (model D + emission
  4), Rayleigh-ish so blue-biased (Pleiades). No line emission -- if you catch
  yourself reaching for Halpha red here, you've misclassified it.
- **Planetary nebula.** An expanding *shell* (often bipolar/ring geometry, not
  a filled blob) ionized by a hot central white dwarf; strong [O III] and
  Halpha, sometimes with non-thermal contribution. Model the shell as a thin
  volumetric spherical/toroidal density, not a solid ball.

**Parameter honesty.** Electron temperature ~10^4 K and O-star temperature
~30,000-45,000 K are real figures. Line *colors* are fixed atomic physics.
But **spatial scale, density normalization, opacity coefficient, and exposure
are visualization-scale choices with no physical anchor in a normalized render
volume** -- flag them as such (pitfalls #10). Do not present a made-up opacity
as a derived quantity.

**Worked reference:** `assets/example-nebula.html` implements all of this --
emission-absorption transport, the line palette, density^2 emission / density^1
extinction, ionization stratification from embedded stars, dust lanes, a
Natural vs Hubble-SHO palette toggle, and the bounding-volume fade that keeps
the march sphere invisible (pitfalls #13).

---

## Planets, moons, asteroids (transport C + emission 4, sometimes + D)

**Governing physics.** Opaque body; the ray hits a surface and you shade it.
Intersect the sphere analytically (`ro`, `rd` vs a sphere of radius R) rather
than marching an SDF -- exact, cheap, and no step-branch artifact. Surface
normal `N = normalize(hit - center)`.

**Defining signature: the terminator.** The day/night boundary from directional
starlight is what makes it read as a world rather than a flat disk. Base shading
`albedo * max(dot(N, L), 0.0)` with a softened terminator; add a faint
night-side (ambient/starlight/city-glow) so the dark limb isn't pure black.
Reflected color (model 4): rocky bodies low albedo, often reddish (oxidized) or
grey; icy moons high, neutral-to-blue albedo; gas giants banded (sample a
latitude-striped procedural albedo, `fbm3` for turbulent cloud detail, a Great-
Red-Spot-style vortex if wanted).

**Optional atmosphere (adds transport D).** A thin scattering shell just above
the surface: a limb glow brightest at the grazing angle, a day-side sky tint,
and a sunset-reddening near the terminator from the longer scattering path.
Rayleigh for a clear thin atmosphere (blue limb, red terminator), Mie/HG for
haze. See atmospheres/rings below.

**Self-luminous cases** (lava worlds, hot super-Earths) add emission model 1 on
the hot regions: `blackbodyApprox` on a temperature field, so cracks/lava glow
thermally over the reflected base.

**Parameter honesty.** Albedo, atmospheric thickness, band structure, rotation
rate are per-object -- use real values if depicting a specific body (Mars albedo
~0.17 reddish, Europa ~0.67 neutral-bright, Jupiter banded ~0.5), or flag as
generic if inventing one.

---

## Atmospheres, rings, reflection media (transport D + emission 4)

**Governing physics.** Scattering-dominated participating medium. Integrate
in-scattered starlight along the ray using a phase function (model D):
in-scatter per step = `sourceIntensity * phase(mu) * scatterCoeff * densAlong
* stepTransmittance`. Accumulate like model B but the source term is scattered
light, not intrinsic emission.

- **Planetary atmosphere.** Rayleigh (`~lambda^-4`, phase `0.75*(1+mu^2)`
  form) gives the blue day sky, blue limb, and red sunset near the terminator
  (blue scattered out along the long grazing path). Layer optional Mie/HG haze
  (grey, forward-peaked) for dust/cloud. Single-scattering toward the star is
  enough; skip the shadow march (pitfalls #16).
- **Rings.** A very thin, wide slab of icy particles. Model as a flat
  volumetric annulus with radial opacity structure (gaps like Cassini),
  Henyey-Greenstein with a strong forward peak (`g ~ 0.5-0.8`, ice is
  forward-scattering) so the ring brightens dramatically when backlit. Cast the
  planet's shadow across the ring (a real, prominent feature) and let the ring
  cast onto the planet if you want the full look. Rings are reflected light
  (model 4) -- no self-emission.
- **Reflection nebula.** Same machinery at nebular scale (see nebulae above).

**Scope limit.** Single scattering + a small ambient/multiscatter fudge is the
honest ceiling. True multiple scattering (deep clouds, thick atmospheres) needs
a different architecture; don't claim it (pitfalls #16, SKILL.md scope-out).

---

## Comets (transport C nucleus + B/D coma and tails)

**Governing physics.** A tiny dirty-ice nucleus (surface, model C) outgassing a
diffuse coma and two tails:
- **Dust tail** (model D + emission 4): reflected sunlight off dust, broad,
  curved, following the orbit, yellowish-white, forward-scattering (HG).
- **Ion / plasma tail** (model B + emission 2/3): ionized gas (notably CO+)
  driven straight anti-sunward by the solar wind, narrow, blue.

The two tails pointing in *different* directions (dust curved along the orbit,
ion straight anti-solar) is the defining signature -- a single tail is wrong.
The anti-solar direction sets both; make the star/Sun direction a uniform.

---

## Supernova remnants (transport B + emission 2 + 3)

Expanding shock-ionized shell: strong line emission (model 2, especially
Halpha and [S II] from radiative shocks; [O III] from faster shocks) plus
non-thermal synchrotron (model 3) from electrons accelerated at the shock
front. Filamentary shell/loop geometry (Veil/Cygnus Loop) or a more chaotic
young remnant (Cas A). Volumetric transport through a thin expanding shell, not
a filled sphere. Parameter honesty: shock velocity and age set the line ratios;
treat scale/opacity as visualization choices.
