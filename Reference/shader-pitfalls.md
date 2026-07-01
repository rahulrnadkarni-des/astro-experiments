# Shader Pitfalls Checklist

Every item here is a bug that was actually shipped and caught by a user
during iterative development of a black-hole shader, not a hypothetical.
Read this in full before writing shader code -- each one is individually
easy to avoid, but none of them look like bugs in isolation, which is why
they got shipped in the first place.

## 1. GLSL ES 1.00 (WebGL1) compatibility

WebGL1 fragment shaders compile against GLSL ES 1.00, which is a smaller
function set than desktop GLSL or WebGL2/GLSL ES 3.00. Using a function from
the wrong version **fails to compile silently from the user's perspective**
-- it doesn't throw an obvious "unknown function" error to them, it just
makes the whole shader fail to link, which a typical error handler reports
as a generic "WebGL not supported" message. This looks exactly like a
hardware/driver problem and is genuinely confusing to debug after the fact.
Check every builtin you use against this list before using it:

**NOT available in GLSL ES 1.00 (WebGL1) -- do not use:**
- `tanh`, `sinh`, `cosh`, `asinh`, `acosh`, `atanh` (hyperbolic functions --
  only from GLSL ES 3.00 / WebGL2 onward). If you need a saturating
  S-curve, build it from `exp()`, which IS available:
  ```glsl
  // tanh(x/k)*k without relying on tanh()
  float satTime(float x, float k){
    float e = exp(-2.0*x/k);
    return k*(1.0-e)/(1.0+e);
  }
  ```
- `round()`, `roundEven()`, `trunc()` -- use `floor(x+0.5)` for rounding.
- `isnan()`, `isinf()`, `floatBitsToInt()`, `intBitsToFloat()`,
  `packHalf2x16()` and friends -- bit-level float ops, not in ES 1.00.
- `transpose()`, `inverse()`, `determinant()`, `outerProduct()` -- matrix
  ops added later; invert/transpose small matrices by hand if needed.
- Dynamic loop bounds (`for(int i=0;i<someUniform;i++)`) are unreliable on
  many ES 1.00 implementations -- use a compile-time constant ceiling with
  an early `break` against a uniform instead:
  ```glsl
  const int HARD = 600;
  for(int i=0;i<HARD;i++){
    if(i>=uMaxSteps) break;
    ...
  }
  ```

**Available and safe to use:** `sin/cos/tan/asin/acos/atan`,
`exp/exp2/log/log2/pow/sqrt/inversesqrt`, `abs/sign/floor/ceil/fract/mod`,
`min/max/clamp/mix/step/smoothstep`, `length/distance/dot/cross/normalize`,
`reflect/refract`. `fwidth/dFdx/dFdy` are available **only** after
requesting and confirming the `OES_standard_derivatives` extension (see
item 3).

When in doubt, don't trust memory of "what GLSL has" from desktop OpenGL
experience -- it's a different, smaller surface. Check before using
anything unusual.

## 2. Procedural noise aliasing (the "looks noisy/grainy" bug)

A plain `fbm()` sampled once per pixel has no idea how fast its own input is
changing per screen pixel. Wherever the projection compresses many noise
cycles into one pixel -- strong lensing/magnification near a compact
object, or just ordinary perspective foreshortening at a grazing viewing
angle -- it aliases into moire grooves, static, or "wireframe"-looking
ripples instead of blurring smoothly. **Diagnosing this and saying "that's
aliasing" is not the same as fixing it** -- the fix has to actually ship.

Fix: band-limit each octave using the screen-space derivative of the noise
input (`fwidth`), fading octaves out once their footprint exceeds about one
noise cell:

```glsl
float fbmAA(vec2 p){
  float s=0.0, a=0.5;
#ifdef HAS_DERIV
  float fw=length(fwidth(p))+1e-4;
#endif
  for(int i=0;i<5;i++){
#ifdef HAS_DERIV
    float atten=clamp(2.2-fw,0.0,1.0); // threshold tuned to fade only
                                        // truly-unresolvable octaves, not
                                        // mid-frequencies -- too aggressive
                                        // a threshold flattens real texture
                                        // into a featureless blob
    s+=a*noise2(p)*atten;
    fw*=2.02;
#else
    s+=a*noise2(p);
#endif
    p=p*2.02+11.3; a*=0.5;
  }
  return s;
}
```

This requires the `OES_standard_derivatives` extension. Request it once at
context creation, and gate the `#extension` pragma (which must be the very
first line of the shader source, before even `precision`) on whether it was
actually granted, with a `#define HAS_DERIV` so the shader degrades
gracefully on GPUs without it instead of failing to compile:

```js
const derivExt = gl.getExtension("OES_standard_derivatives");
const FRAG_SRC = (derivExt
  ? "#extension GL_OES_standard_derivatives : enable\n#define HAS_DERIV\n"
  : "") + FRAG;
```

Tuning the attenuation threshold matters: too aggressive (e.g. fading
starting around `1.6`) kills mid-frequency detail along with the genuinely
aliased high frequencies, leaving flat featureless color where there should
be visible structure. Too lax does nothing. Tune by eye against a
moderately-zoomed view, not the most extreme magnification case.

## 3. Angle coordinates need a branch-cut-free construction

Never feed a raw `atan(z,x)` angle directly into a noise function. `atan2`
jumps from `+pi` to `-pi` discontinuously at one azimuth; noise functions
have no idea that's a wraparound, so they sample unrelated values on either
side of the cut -- a permanent, visible seam at one fixed angle.

Fix: rotate the **Cartesian** unit vector instead of computing an angle at
all:

```glsl
vec2 p = pos.xz / length(pos.xz);          // unit vector, continuous
float ct=cos(twist), st=sin(twist);
vec2 rp = vec2(ct*p.x-st*p.y, st*p.x+ct*p.y); // rotated -- still continuous
// sample noise from rp, never from atan(pos.z, pos.x)
```

## 4. Radial/angular drift terms can collapse into 1D and band

If a coordinate fed to noise is shifted by a term that scales with radius
**identically on both axes** (e.g. `noise(rp*freq + rd*0.85)` where `rd*0.85`
is a scalar broadcast to both vector components), the sample path collapses
onto a single diagonal line through the noise field instead of spreading
across 2D space. Marching fast enough along that line ticks through several
full periods of the noise lattice across a modest radial span, which reads
as **regular concentric bands** (a "Saturn's rings" look) rather than a
continuous turbulent gradient -- wrong for anything that's actually a fluid
(plasma, gas), since real turbulent fluids don't self-organize into
resonance-cleared discrete bands the way solid ring particles do.

Fix: keep any radial drift term **slow** and **asymmetric per axis** so it
can't degenerate onto one line:

```glsl
vec2 swirl = rp*freq + vec2(rd*0.07, -rd*0.045); // small, different rates
```

## 5. Point-sampling a continuous quantity with a binary test

This is the most subtle and most important one. If a physical quantity is
continuous (surface brightness near a thin emitting plane, density along a
volumetric path), don't represent it with a **binary per-step test** plus a
single point sample at the exact event (e.g. "did `y` change sign this
step, if so sample exactly there"). Whether any given discrete marching
step happens to bracket the event depends on the step's exact phase
relative to the feature, which drifts smoothly across the screen as
neighboring rays bend slightly differently (lensing, refraction, whatever
the field does) -- and that phase-dependence aliases directly into a
**visible grid/mesh pattern**, because it's literally the marching step
grid becoming visible.

Smoothing the step size (making `dt` a continuous function of position
instead of a hard branch) removes *one* source of grid artifacts (a
discontinuity in the grid's own spacing) but does **not** fix this one,
since the underlying test is still binary regardless of how smoothly the
step size varies. Both bugs can be present independently and need separate
fixes -- don't assume fixing the step-size discontinuity also fixes the
point-sampling problem, they're different mechanisms that happen to produce
visually similar artifacts.

Fix: replace the binary event with a **continuous accumulation** at every
step, weighted by a profile (typically Gaussian) whose width is **capped to
never be narrower than the local step size**, so it's never undersampled
regardless of how coarse the step gets far from the object:

```glsl
// kBand capped so the profile's width can't be narrower than ~dt
float kBand = min(MAX_SHARPNESS, 1.0/((dt*0.9)*(dt*0.9)+1e-4));
float profile = exp(-distanceFromFeature*distanceFromFeature*kBand);

// wnorm integrates to a CONSTANT regardless of kBand (sqrt(pi)), so total
// brightness through a full pass stays consistent whether the local step
// is fine or coarse -- without this normalization, brightness would drift
// with step size instead of matching what a true point-sample would give.
float wnorm = sqrt(kBand)*dt;

accumulatedColor += (1.0-opacity)*emissionColor*profile*wnorm*CALIBRATION_CONST*dt;
opacity += (1.0-opacity)*clamp(emission*ALPHA_CONST*profile*wnorm,0.0,1.0);
```

Derive `CALIBRATION_CONST` by setting the *total integral* of the new
continuous version equal to whatever the old point-sample magnitude was, so
overall brightness doesn't silently drift when you make this change. Don't
add a separate "haze" pass to paper over a remaining point-sampling
problem elsewhere -- if the root cause is fixed, the haze becomes redundant
and just doubles the maintenance surface.

## 6. Discontinuous step-size branches cause their own grid artifacts

A hard `if(r < threshold) { fineStep } else { coarseStep }` branch causes
`dt` to jump abruptly at the threshold. If that threshold sits inside a
visually important region, the abrupt change in sampling cadence beats
against the screen pixel grid and shows up as a literal mesh, worst in any
region where neighboring rays cross the threshold repeatedly at different
phases (e.g. anywhere with strong bending/lensing).

Fix: blend continuously instead of branching:

```glsl
float fineStep   = clamp(0.04*r, 0.012, 0.2);
float coarseStep = clamp(0.10*r, 0.018, 1.0);
float blend = smoothstep(threshLow, threshHigh, r);
float dt = mix(fineStep, coarseStep, blend);
```

**Radius alone is a weaker proxy for required resolution than it looks.**
Two rays at the same radius can need very different step sizes depending on
whether they're grazing a sharp bend or traveling nearly straight -- radius
captures "how close to the object," not "how sharply is this particular ray
bending right now." A better proxy is the local field/acceleration
magnitude, which IS what's actually driving how fast the trajectory curves.
Fold it in multiplicatively (and make sure it stays smooth, same
discontinuity rule as above):

```glsl
float curveScale = 1.0/(1.0+18.0*length(acc)); // shrinks dt where bending is sharp
float dt = mix(fineStep*curveScale, coarseStep*curveScale, blend);
```

This is a refinement on top of the radius-based blend, not a replacement
for it -- keep both; the radius term still matters for objects with no
field at all (e.g. a non-compact white dwarf, where `acc` is uniformly
zero and `curveScale` is always 1, a harmless no-op).

## 7. Unbounded time accumulation in rotation/winding terms

If a rotation or shear rate is computed as `uTime * someRadialFunction`,
the **derivative of that rotation with respect to position also scales
with elapsed time**, without bound. A spiral/shear pattern built this way
keeps winding tighter the longer the page stays open, and eventually the
spatial frequency exceeds what any anti-aliasing can resolve -- no amount
of band-limiting (see item 2) can rescue a base rate that's itself
accelerating forever. This bug is easy to miss because it looks fine for
the first however-many seconds of testing and only shows up after the page
has been open a while, which is exactly when it's least convenient to debug.

Fix: saturate the time term so winding plateaus instead of growing forever
(behaves like raw `uTime` early on, caps out later):

```glsl
float tSat = satTime(uTime, 16.0); // plateaus after ~16s; use raw uTime
                                    // anywhere this saturation isn't needed
float twist = tSat * radialRate - staticOffset;
```

## 8. Light leaking into regions that should be fully dark

If a ray's path is traced backward from the camera and the path is later
found to terminate somewhere that means "no light could have reached the
camera this way" (absorbed, captured, occluded), **any color accumulated
along the way to that point must be discarded entirely**, not just the
final glow/highlight terms. It's easy to gate only the cosmetic additions
(rim light, glow) on the absorption condition while forgetting that the
main accumulated color variable was already written to earlier in the
loop, before the absorption was detected. The result is a region that's
supposed to be flatly dark/black showing a faint wash of whatever it picked
up before being absorbed.

```glsl
vec3 col;
if(absorbed){
  col = vec3(0.0); // discard everything accumulated, not just glow terms
} else {
  col = accumulatedColor;
  col += background(dir);
  col += glowTerms; // fine to add here, this branch is the valid-path one
}
```

## 10. Generalizing a parameter value across objects (not just equations)

This one isn't a rendering bug -- it's a research-discipline bug, and it's
just as real. Reusing a *governing equation* across objects can be entirely
correct (e.g. Birkhoff's theorem makes the Schwarzschild exterior solution
composition-independent -- a black hole, a neutron star, and a quark star of
the same mass/radius genuinely bend light identically outside their
surfaces). The mistake is reusing a *parameter value* the same way --
picking a compactness, temperature, or density for a new object because it
"felt like the same regime" as a previous build, or because a generic
physical bound (e.g. "as extreme as GR stability permits") was substituted
for an actual researched value without saying that's what happened.

A real example: building a quark-star variant, the compactness was set to
"as compact as Buchdahl's theorem allows" rather than to any actual
quark-matter equation-of-state figure -- a generic upper bound presented as
if it were a derived, object-specific number. Worse, that same "extremely
dense" framing then got used to imply a connection between two genuinely
unrelated energy scales (a ~10-100 MeV Cooper-pairing gap and the
hundreds-of-MeV-to-GeV bulk equation-of-state scale that actually sets
compactness) -- treating "extremely dense" as a single dial that tuned both,
when they're different physics at different scales for this object.

Before finalizing any parameter: ask whether its value is (a) forced by a
named, composition-independent theorem, (b) a real literature figure for
*this specific* object, or (c) an estimate -- and if (c), say so to the user
rather than presenting it with the same confidence as (a) or (b). Don't let
"it's basically the same kind of object as the last build" stand in for
checking.

## 11. Tonemap selection and exposure discipline

**Tonemap choice depends on object type -- there is no universal default.**
The scaffold uses ACES (`(x*(2.51x+0.03))/(x*(2.43x+0.59)+0.14)`), a
cinema filmic curve. It is the RIGHT choice for objects with large dynamic
range and a wide-spectrum source: black hole accretion disks, quasars, star
photospheres. It gracefully compresses highlights AND it intentionally
desaturates colours in the shoulder -- exactly what cinema colour science
wants. It is the WRONG choice for line-emission objects (nebulae, SNR,
planetary nebulae) where the saturated hue of each ionization zone IS the
content. ACES applied to a pure Halpha red does not produce a vivid red at
higher brightness; it produces coral trending toward white. That is not a
miscalibrated exposure -- it is ACES doing exactly what it is designed to do.

**Concrete rule: if the object's defining content is colour saturation (line
emission, Rayleigh scattering, coloured rings), use luminance Reinhard. If
the defining content is dynamic range (accretion disk, photosphere, jet
beaming), use ACES.**

Luminance Reinhard maps brightness (lum -> lum/(1+lum)) while leaving the
chrominance vector proportional -- a saturated red stays a saturated red as
it gets brighter rather than rolling off toward white:
```glsl
// Luminance Reinhard: right for line-emission and scattering objects
float lum = dot(col, vec3(0.2126, 0.7152, 0.0722));
float lumOut = lum / (1.0 + lum);
col = col * (lumOut / max(lum, 1e-5));
col = clamp(col, 0.0, 1.0);
col = pow(col, vec3(0.4545)); // gamma
```

**The exposure multiplier before the tonemap is still object-specific (see
#10 -- do not copy it across builds).** With ACES: keep the bulk of the
gas/surface structure in the curve's linear-to-shoulder region; don't let
broad textured surfaces sit in the saturated shoulder where detail clips to
flat white (a banding artifact invisible under clipping is not fixed, it is
hidden). With luminance Reinhard: per-channel clipping to white still
happens on overexposed star cores, which is correct -- check that things you
want to overexpose do, and things you want vivid don't.

## 13. Bounding volume becoming visible as an edge (volumetric transport)

For volumetric objects (nebulae, clouds, atmospheres) you bound the march to a
sphere/box to skip empty space -- a pure optimization that must stay invisible.
It becomes visible the moment the **density field is still non-zero at the
bounding surface**: the bound then slices through real gas and its silhouette
reads as a hard shell/edge. This actually shipped -- a nebula rendered inside a
crisp circle because the central density term `exp(-r^2 * 0.055)` was still
~0.06 at the cutoff radius.

Fix: guarantee density reaches ~0 *inside* the bound. Steepen the envelope so
its real support ends well short of the march radius, AND multiply by a soft
window as insurance:

```glsl
e *= smoothstep(BOUND_R, BOUND_R - margin, length(p)); // 0 exactly at BOUND_R
```

Two cautions: (a) the window is itself the bound's shape (spherical), so it
only stays invisible because it multiplies against already-near-zero density --
if you later raise emission or widen the cloud, it can reappear as a soft round
halo; it's insurance, not a structural guarantee. (b) A spherically-symmetric
envelope also just looks like a *ball*. Break the symmetry with a low-frequency
noise term on the envelope (`e *= 0.45 + 1.05*fbm3(p*0.34)`) so the outer
contour is ragged, or the object reads as a fog sphere regardless of the edge
fix.

## 14. Volumetric slice banding (missing per-pixel jitter)

Marching a volume at a fixed step from a fixed start makes every ray sample the
density field at the same set of distances, so the discrete sample planes show
up as concentric shells/bands ("onion rings"). Fix: offset each ray's start by
a per-pixel fraction of the step, using a static hash (NOT time-varying, or it
shimmers):

```glsl
float jit = h21(gl_FragCoord.xy);   // static per pixel
float t   = tNear + jit * dt;
```

The existing dither at the end of the pipeline handles final-color banding;
this is a *separate* fix for structural banding in the density integral, and
you need both.

## 15. Wrong emissivity/extinction exponents (volumetric)

Recombination-line emission is a two-body process: emissivity scales as
**density^2** (`~ n_e^2`). Dust extinction is a column effect: it scales as
**density^1** (`~ n`). Using the same exponent for both (a common shortcut)
makes clumps and lanes behave wrong -- either the bright clumps don't stand out
(emission too linear) or the dust lanes don't darken correctly. Keep them
distinct: `emit ~ dens*dens`, `dtau ~ dens*dt`. (This is emission-model
physics, echoed here because it's easy to get backwards in the loop.)

## 16. Claiming multiple scattering you didn't implement (scattering media)

Single-pass scattering (model D) can afford single-scattering toward the light
source plus maybe a constant ambient term. It CANNOT do true multiple
scattering (photons bouncing many times through a thick medium) -- that needs a
different architecture. A thick cloud or deep atmosphere rendered with
single-scattering will look too dark in its shadowed interior and too crisp at
the terminator. That's a known limitation, not a bug to tune away with more
haze. State it; don't dress single-scattering up as a full solution. Same
honesty rule as #10 but for transport instead of parameters.

## 17. Surface intersection: analytic, not a marched hard SDF (surface transport)

For an opaque sphere (planet, moon, star), intersect the ray with the sphere
analytically (`b = dot(ro,rd)`, `c = dot(ro,ro) - R*R`, `disc = b*b - c`) and
shade the hit. Do NOT raymarch a hard `sphere SDF` with a `if(d < eps)` hit
test -- that reintroduces the binary-crossing (#5) and step-branch (#6)
artifacts as a shimmering terminator and a faceted limb, for a shape that has a
closed-form intersection. Marching is for fields without a clean boundary
(volumes), not for hard surfaces. If you need surface *relief*, perturb the
analytic normal with a heightfield; still intersect the base sphere
analytically.

## 19. Additive line mixing averages toward neutral (line emission)

If multiple emission lines are nonzero at the same spatial location and you
sum them additively, the result is a weighted average of their hues. A
location that is 50% Halpha red + 50% [O III] teal produces pink-white, not
a vivid anything. This is not physically wrong per se -- in real broadband
imaging, overlapping emission zones do blend -- but in a real-time shader
where you control the ionization parameter continuously, broad overlapping
`smoothstep` ranges mean every point in the cloud emits all lines
simultaneously, and the result looks like grey fog with a slight colour cast.

The fix is non-overlapping zones: at any given ionization level `u`, one
line dominates and the others are near-zero. See emission model 2 in
`phenomena-physics.md` for the concrete `smoothstep` ranges. This is also
more physically accurate -- Stromgren stratification produces distinct zones,
not a continuous blend everywhere.

A secondary but distinct failure: **Hβ (486nm) does not belong in additive
combined-light rendering.** It sits spectrally between [O III] (teal) and Hα
(red/cyan boundary). Adding it to both zones simultaneously injects cyan into
the red zone and blue into the teal zone, pushing both toward neutral. Omit
it unless you are mapping it to its own dedicated output channel (as narrow-
band imaging does). This is not a simplification -- it is the correct choice
for an additive single-pass render.

## 20. Pre-ship checklist

Before showing output to the user, verify:

- [ ] No GLSL ES 1.00-incompatible builtins anywhere (grep for `tanh`,
      `sinh`, `cosh`, `round(`, etc. -- check matches aren't false positives
      from substrings like "background(" or "surround(").
- [ ] No binary point-sampling test standing in for a continuous quantity.
- [ ] No discontinuous branch in adaptive step size.
- [ ] No `uTime`-scaled rate that grows without bound.
- [ ] Regions that should be fully dark/absorbed are verified to discard
      *all* accumulated color, not just highlight terms.
- [ ] Noise feeding any rotation-sensitive coordinate uses a rotated
      Cartesian vector, never a raw `atan()` angle.
- [ ] Any radial drift term added to a noise coordinate is slow and
      asymmetric per axis, not a large scalar broadcast to both components.
- [ ] Colors traced back to a real temperature/emission model (see
      `phenomena-physics.md`), not picked because they "look nice."
- [ ] Every object-specific parameter (compactness, temperature, density,
      rotation, field/coupling strength, exposure/tonemap scale) is
      independently sourced for THIS entity -- a named theorem, a real
      literature figure, or an estimate explicitly flagged as such -- not
      ported from a different object's build or a generic bound presented
      as if it were specific (see #10).
- [ ] Brace/paren balance and basic syntax checked (extract the shader
      string and at minimum verify matching `{}`/`()` counts -- a normal
      JS syntax checker will NOT catch GLSL errors, since the shader is
      just a string literal as far as JS is concerned).
- [ ] Transport model matches the object: no geodesic loop on a non-compact
      object; no marched hard SDF where an analytic surface intersection
      belongs (#17); volumetric objects use continuous emission-absorption,
      not a crossing test.
- [ ] (Volumetric) Density reaches ~0 inside the march bound so the bounding
      volume is not visible as an edge (#13), and the envelope isn't a
      featureless sphere.
- [ ] (Volumetric) Per-pixel start jitter present to break slice banding
      (#14); emissivity ~ density^2 and extinction ~ density^1 (#15).
- [ ] (Emission) Line emitters use a line palette, non-thermal uses fixed
      blue-white, reflected uses albedo x phase -- NOT `blackbodyApprox`,
      which is for thermal emitters only.
- [ ] (Line emission) Ionization zone ranges are non-overlapping so one line
      dominates at each `u` value; Hβ is not additively mixed with the
      spatial zones it straddles (#19).
- [ ] (Line emission) Line color constants are at maximum sRGB saturation for
      their wavelength -- no softened/pastel values.
- [ ] Tonemap selected for object type: ACES for dynamic-range-dominant
      objects, luminance Reinhard for colour-saturation-dominant ones (#11).
- [ ] (Scattering) Any multiple-scattering limitation is stated, not faked
      with extra haze (#16).
