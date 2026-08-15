# Rendering and Perturbation Plan

Status: architecture seed, 2026-08-15

## 1. Goal

Build a weather renderer that is visually rich because it is numerically connected to the forecast, not because it paints generic weather effects over a map.

The renderer should support a continuous zoom of meaning:

```text
global forecast / ensemble
        -> pressure systems / storm objects
        -> local wind / humidity / precipitation fields
        -> terrain / roads / water / catchments
        -> close-range particles / cloud volume / runoff
```

The same field/provenance contract should survive that zoom. Only representation and level of detail change.

## 2. Renderer architecture

Primary stack:

```text
Rust field views
   |
   +-> wgpu storage/uniform/texture resources
   |       |
   |       +-> compute passes
   |       |     advection
   |       |     ensemble reduction
   |       |     cloud-density derivation
   |       |     precipitation particles
   |       |     water/terrain experiments
   |       |
   |       +-> render passes
   |             scalar/vector fields
   |             particles/trails
   |             volumetric clouds
   |             terrain/vector overlays
   |             water
   |
   +-> native surface
   +-> wasm32 + WebGPU surface
```

WebGL is an optional degraded backend only if a concrete deployment target needs it. Do not shape the core compute model around WebGL limitations when WebGPU storage buffers and compute shaders are the intended substrate.

## 3. Data transfer rules

Hot-path prohibitions:

- no JSON per grid cell;
- no JavaScript object graph mirroring the weather tensor;
- no string variable lookup per sample in a shader loop;
- no CPU particle integration solely because the UI lives in a browser;
- no round-trip GPU -> JS -> GPU for derived transient fields.

Preferred path:

```text
lance/field read
  -> Rust/ndarray or Arrow-compatible buffer view
  -> compact field descriptor
  -> wgpu buffer/texture upload or mapped staging
  -> compute shader
```

A copy is acceptable when it buys a measured layout improvement. “Zero-copy” is not a religion; unexplained serialization is the enemy.

## 4. Wind

### 4.1 Preserve vector truth

Use source `(u,v)` components as the authoritative horizontal wind representation where available. Derive speed/direction for presentation or specialized encodings, with provenance.

### 4.2 Particle advection

First compute visualization:

1. sample horizontal wind field;
2. integrate particle positions on GPU;
3. account for latitude/longitude geometry rather than treating degrees as Cartesian meters;
4. age/reseed particles deterministically from a seed;
5. render trails into an accumulation target;
6. compare integrators and timestep sizes against a CPU/reference path.

Candidate integrators: Euler as control, midpoint/RK2 as likely baseline, RK4 only if error/performance measurements justify it.

### 4.3 Uncertainty

For ensembles, do not average away branches by default. Modes may include:

- individual member;
- ensemble mean;
- member spaghetti/track paths;
- vector variance;
- probability of threshold exceedance;
- consensus opacity/density;
- spatial disagreement texture.

## 5. Clouds

Weather fields should place the cloud. Procedural detail should only provide unresolved morphology.

### 5.1 Physical/derived envelope

Depending on source variables, derive a cloud-likelihood/density proxy from combinations of:

- temperature;
- pressure/vertical level;
- specific/relative humidity;
- vertical velocity;
- available cloud liquid/ice fields when present.

The exact derivation must be versioned and evaluated. Do not call a humidity threshold “cloud microphysics”.

### 5.2 GPU volume

Candidate representation:

- coarse 3D physical density grid;
- temporally stable procedural detail field;
- ray-marched volume with physically plausible lighting approximation;
- adaptive step count / empty-space skipping;
- LOD based on projected size and field occupancy.

A key falsifier: disabling procedural noise must retain the same large-scale cloud location, altitude, movement and forecast evolution.

## 6. Rain, snow and convective structure

Three simultaneous scales are useful.

### Far

Scalar precipitation field / probability / radar-style reflectivity surface.

### Mid

Volumetric precipitation curtains or shafts, with vertical structure when the source supports it.

### Near

GPU particles/streaks affected by wind and terminal-velocity approximations.

Particle density must be a rendering sampling choice, not silently interpreted as the meteorological precipitation rate.

## 7. Terrain, OSM and imagery

Keep three concerns separate.

### Terrain/DEM

Owns geometry, elevation, drainage gradients and horizon/occlusion.

### OSM/vector semantics

Owns roads, buildings, waterways, land-use and named/typed geographic objects useful for weather impact joins.

### Imagery

Owns appearance. Implement a provider/cache abstraction so ArcGIS, orthophotos, Sentinel/Landsat-derived imagery or other licensed sources can be swapped without changing weather semantics.

Never make an imagery tile URL part of a durable weather node identity.

## 8. Water

### 8.1 Ocean/lake surface

A forecast-driven visual surface can use wind speed/direction to parameterize a spectral/FFT wave model or a cheaper GPU approximation. Distinguish visually plausible response from a validated wave forecast.

### 8.2 Runoff/flooding

Longer-term experimental chain:

```text
precipitation
  + terrain/DEM
  + infiltration/land cover assumptions
  + catchment/river topology
  -> runoff source terms
  -> shallow-water or reduced hydraulic solver
  -> extent/depth/velocity field
```

OSM waterway topology can help semantic navigation, but physical flow follows terrain/solver state rather than OSM edge direction alone.

## 9. Perturbation hierarchy

### Level 0: source ensemble

Use actual ensemble members first. They are scientifically meaningful alternate forecast states and give the renderer a real uncertainty manifold without inventing noise.

### Level 1: derived ensemble summaries

Compute consensus, spread, quantiles and threshold probabilities. These are transient unless explicitly published.

### Level 2: controlled synthetic perturbation

Examples:

- perturb initial wind locally;
- alter a bounded humidity region;
- displace/scale a precipitation structure;
- vary a forcing parameter for an experimental downstream solver.

Synthetic perturbations must be visibly and structurally marked as synthetic. They must never be presented as another model ensemble member.

### Level 3: durable scenario

Only explicit publication crosses into lance-graph durability. Record parent version, recipe/version, parameters, seed, affected fields, source revisions and evaluation receipt.

## 10. Interaction model

Interesting interactions should manipulate numerical state or a declared derived representation, not only camera effects.

Examples:

- scrub forecast time by Lance/source version;
- scrub ensemble member;
- brush a perturbation region with an explicit physical variable and unit;
- click a storm object and reveal member tracks / predecessor history;
- inspect a vertical column through cloud/temperature/humidity/velocity;
- click a road/catchment/building and query weather fields intersecting it;
- compare source forecast vs analysis vs scenario using the same visual encoding.

## 11. LOD

LOD should be driven by workload and information density as well as camera distance.

Candidate dimensions:

- projected cell size;
- occupied weather structures;
- spatial variance/gradient;
- ensemble disagreement;
- OSM feature density;
- GPU time budget;
- memory pressure.

The OSM lance-graph work already showed that feature density is extract-specific and that one fixed zoom rule is too crude. The weather renderer should reuse that lesson.

## 12. First rendering milestones

### R0: scalar truth

One real ERA5/WB2 field, direct Rust -> wgpu transfer, pan/zoom globe or map, known values probeable under cursor.

### R1: wind

`u/v` upload + GPU particles + CPU reference comparison + latitude-aware advection.

### R2: time/version

Smooth interpolation between adjacent source/durable timesteps while preserving exact endpoints and provenance.

### R3: ensemble

Multiple members + GPU reduction + uncertainty visual channels.

### R4: precipitation

Scalar + particle/curtain representation with explicit conversion from rate/probability to render density.

### R5: cloud volume

Thermodynamic envelope + procedural detail + volume ray march. Noise-off falsifier required.

### R6: world

Terrain + OSM + imagery-provider abstraction.

### R7: perturbation

Transient scenario editing + side-by-side/reference difference rendering. No durable write yet.

### R8: publication

Explicit scenario publish through the lance-graph artifact-backed writer, then reload/render from the resulting version.

## 13. Performance receipts

Each renderer milestone should emit a compact receipt including at least:

- source dimensions / field IDs;
- GPU adapter/backend;
- buffer/texture bytes;
- upload time;
- compute time per pass;
- render time;
- particle/voxel count;
- frame-time percentiles;
- any CPU fallback;
- numerical error against its reference probe where applicable.

A beautiful frame without a receipt is a demo. A beautiful frame with provenance, falsifiers and timing can become an instrument.
