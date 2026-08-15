# WeatherNext Rust Integration Plan

Status: architecture seed, 2026-08-15

## 1. Purpose

`weathernext-rs` is the Rust execution and interoperability layer between forecast/model outputs, dense numerical weather fields, lance-graph persistence, WeatherBench2-compatible evaluation, and GPU-native exploration.

The project starts as an **integration substrate**, not as a promise to rewrite all JAX kernels immediately. A Rust model implementation may later become worthwhile, but only after data, graph, evaluation and rendering contracts have stopped moving.

## 2. Source-of-truth boundaries

| Concern | Source of truth | `weathernext-rs` responsibility |
|---|---|---|
| Forecast/model semantics | `AdaWorldAPI/weathernext` | adapters, Rust-native contracts, optional later kernels |
| Reference evaluation | `AdaWorldAPI/weatherbench2` | parity fixtures, Rust evaluators, regression gates |
| Dense numerical arrays | ndarray / Arrow-compatible buffers | zero/low-copy field representation and transforms |
| Durable graph + temporal versions | `AdaWorldAPI/lance-graph` | projection/adapters only; do not fork persistence semantics |
| Geospatial semantics | OSM + terrain/imagery providers | adapters, tile/cache contracts, weather joins |
| GPU simulation/rendering | wgpu/WebGPU | compute kernels, renderer, WASM boundary |

## 3. Five-plane architecture

### 3.1 Forecast/source plane

Inputs may include:

- WeatherNext/GraphCast deterministic forecasts;
- GenCast or other ensemble members;
- WeatherBench2 / ARCO-ERA5 analysis fields;
- later radar, satellite, station and hydrology products.

The source plane must expose provenance with every field batch: model/source identity, analysis/forecast time, lead time, ensemble member, vertical coordinate, variable identity and source revision/checksum where available.

### 3.2 Dense field plane

Atmospheric state remains dense and array-native. The canonical logical shape is approximately:

```text
[time, member?, level?, latitude, longitude, variable]
```

Physical storage may be columnar, tiled, transposed or chunked for the workload. The API must not confuse logical dimension order with a required memory layout.

Required properties:

- explicit units and missing-value semantics;
- stable variable identifiers separate from presentation labels;
- views/slices without mandatory copies;
- Arrow-compatible export where practical;
- ndarray-native transforms;
- GPU upload paths that do not round-trip through JSON or object-per-cell structures.

### 3.3 Durable graph plane

lance-graph carries durable identity and relations. Examples:

- grid-cell identity and spatial address;
- timestep/version identity;
- forecast-vs-analysis provenance;
- ensemble membership;
- storm/front/cyclone semantic objects;
- storm tracks and predecessor/successor relations;
- OSM/terrain/catchment intersections;
- durable scenario publications.

It does **not** replace the dense field plane for every intermediate tensor, voxel or GPU particle.

### 3.4 Evaluation plane

WeatherBench2 is treated as an oracle and vocabulary for comparable evaluation. Rust implementations must be checked against reference outputs and against independent falsifiers.

Every important metric needs at least one anti-vacuity control. A score that gives the same headline to a deliberately rotated, shuffled or otherwise wrong referent is not accepted merely because the score looks good.

### 3.5 GPU/world plane

wgpu is the primary native/browser GPU abstraction. WebGPU/WASM is a deployment target rather than a separate rendering architecture.

The GPU receives numerical buffers plus compact manifests/metadata. It derives transient visual/simulation state such as particle positions, cloud density volumes, ensemble envelopes and water response.

## 4. GraphCast graph vs lance-graph graph

These graphs solve different problems.

**GraphCast mesh/topology** is part of a numerical message-passing model. It is optimized around inference computation and learned propagation.

**lance-graph** is a durable substrate for identity, semantic/topological relations, versioned history and projections.

Adapters may map between them when useful, for example:

```text
lat/lon field
   -> GraphCast grid/mesh encoder
   -> message passing
   -> decoded forecast field
   -> durable forecast provenance / selected semantic objects in lance-graph
```

Do not materialize a second semantic node graph simply to mirror every internal GraphCast mesh edge.

## 5. Proposed crate boundaries

Do not create all crates before a boundary earns implementation. The intended shape is:

```text
crates/
  weathernext-core/       # field IDs, dimensions, provenance, units, traits
  weathernext-io/         # Zarr/WeatherNext/WB2 source adapters
  weathernext-lance/      # lance-graph projection + versioned reads/writes
  weathernext-eval/       # parity metrics and falsifiers
  weathernext-wgpu/       # GPU buffers, compute kernels, render graph
  weathernext-wasm/       # browser/WebGPU boundary
  weathernext-world/      # OSM/terrain/imagery/hydrology adapters
xtask/                    # reproducible fixture/probe generation
```

The first commit that adds dependencies should pin them intentionally and record why each dependency sits in that crate.

## 6. Core contracts to establish first

Illustrative interfaces, not frozen Rust APIs:

```text
ForecastSource
  -> FieldBatch + Provenance

FieldView
  -> typed dimensions + units + contiguous/strided buffer access

GraphProjection
  -> project durable identities / selected fields / semantic objects

ReferenceEvaluator
  -> compare Rust result against WB2/reference receipt + falsifiers

GpuFieldBridge
  -> describe/upload dense buffers + manifest without JSON reconstruction

WorldProvider
  -> terrain/vector/imagery tiles independently swappable
```

## 7. Delivery phases

### Phase 0: contracts and receipts

- pin source repository revisions used by fixtures;
- document licensing/attribution rules;
- define variable/unit/provenance IDs;
- define reproducible small, medium and full-grid fixtures;
- record machine-readable receipts rather than relying on prose verdicts.

Exit: an independent run can identify exactly which bytes/source revision produced a fixture.

### Phase 1: Rust dense-field ingest

- read a WeatherBench2/ARCO-ERA5 slice;
- preserve NaN/mask semantics;
- derive variables such as wind speed only when absent and record derivation provenance;
- expose ndarray views;
- benchmark decode, transpose and slice costs.

Exit: reference field statistics and hashes agree with the source fixture.

### Phase 2: lance-graph projection

- consume the existing weather key/ClassView/facet contract;
- resolve the operator-gated classid before allowing durable writes;
- bake one real timestep;
- read it back at its exact dataset version;
- verify no semantic write occurs for an artifact-free cycle;
- verify field labels/positions come from the manifest/ClassView rather than payload strings.

Exit: one reproducible real timestep survives write/read/version round-trip with quantified representation error.

### Phase 3: WeatherBench2 parity

- implement a small set of high-value metrics in Rust;
- create Python/reference receipts from WeatherBench2;
- compare native-unit RMSE/bias/correlation/rank metrics;
- add shuffled/rotated/permuted controls;
- separate KILL clauses from primary thresholds and stay-silent twins.

Exit: the Rust evaluator can both reproduce the reference and reject a deliberately wrong control.

### Phase 4: first wgpu path

- upload field buffers directly from Rust-owned storage;
- render scalar field + wind glyphs;
- add compute-shader particle advection;
- native and WebGPU/WASM use the same field contract.

Exit: no JSON/object-per-cell reconstruction exists on the hot path.

### Phase 5: ensemble + storm rendering

- ensemble member selector and reductions;
- consensus/probability fields;
- storm envelopes and track alternatives;
- precipitation particles/curtains;
- optional extraction of durable storm objects into lance-graph.

Exit: uncertainty is visible as uncertainty, not hidden behind a deterministic skin.

### Phase 6: volumetric atmosphere

- derive cloud-likelihood/density from available thermodynamic fields;
- add procedural sub-grid morphology only after physical placement;
- volumetric ray marching and lighting;
- vertical precipitation/radar adapters when data is available.

Exit: switching off procedural detail still leaves physically located weather structures.

### Phase 7: world coupling

- terrain/DEM;
- OSM vectors and semantic joins;
- imagery provider trait rather than ArcGIS hard-coupling;
- wind-driven water surface;
- catchment/river graph adapters;
- experimental shallow-water/runoff compute.

Exit: weather can be interrogated against real geography without baking vendor-specific imagery into the graph model.

### Phase 8: perturbation/scenario laboratory

- start with real ensemble members as the perturbation manifold;
- allow derived local perturbations as transient GPU/CPU state;
- label synthetic perturbations distinctly from model ensemble members;
- publish a scenario into lance-graph only on explicit durable action;
- record parent forecast version + perturbation recipe + seed/hash.

Exit: every durable scenario is reproducible and distinguishable from source forecast data.

### Phase 9: selective Rust model kernels

Only after profiling identifies value:

- port preprocessing/normalization kernels;
- port mesh transforms/message-passing pieces where ndarray/SIMD/GPU execution wins;
- preserve parity against the source model;
- avoid a ceremonial rewrite that increases maintenance without improving latency, memory, portability or inspectability.

## 8. Data discipline

- Large regenerable weather arrays stay out of git.
- Commit fetch/probe code, manifests, hashes and compact measured-result receipts.
- Missing chunks/masked physical regions are data states, not automatically errors.
- No silent unit coercion.
- No derived field without provenance of operands and formula/version.
- No stale fixture may satisfy a gate without a manifest/source revision check.

## 9. Design decisions deliberately deferred

- final workspace/crate topology;
- a universal GPU tensor layout;
- Morton vs current spatial-key ordering outside measured workloads;
- exact cloud microphysics approximation;
- hydrology solver choice;
- direct model inference in Rust;
- persistent caching policy for imagery and OSM.

A deferred choice should become a measured comparison before it becomes architecture.
