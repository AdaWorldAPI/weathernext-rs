# weathernext-rs

Rust integration substrate for WeatherNext, WeatherBench2, lance-graph, ndarray, and GPU-native weather exploration.

This repository is intentionally **not** a line-for-line Rust port of the Python/JAX model repositories. Its first job is to provide a measured boundary between:

- **WeatherNext / GraphCast / GenCast** as forecast and ensemble sources,
- **WeatherBench2** as the reference evaluation/oracle surface,
- **ndarray / Arrow-compatible dense fields** for numerical weather state,
- **lance-graph** for durable cell identity, semantic/topological relations, and temporal versions,
- **wgpu + WebGPU/WASM** for interactive field, particle, volume, terrain, and perturbation rendering.

The central rule is simple:

> Dense atmospheric state stays dense. Graphs carry identity, topology, semantics, provenance, and durable temporal structure.

GraphCast's message-passing mesh and lance-graph therefore occupy different layers. We may adapt between them, but we do not duplicate a million-cell tensor into a second semantic graph merely because both systems use the word “graph”.

## Architecture at a glance

```text
WeatherNext / GraphCast / GenCast       WeatherBench2 / ERA5
              |                               |
              +------------ ingest -----------+
                              |
                       ndarray field plane
                  [time, level, lat, lon, var]
                              |
                +-------------+-------------+
                |                           |
        lance-graph projection        wgpu compute/render
        identity / versions /         particles / volumes /
        semantic weather objects      terrain / water / WASM
                |                           |
                +-------------+-------------+
                              |
                  interactive weather world
```

## What lance-graph owns

The weather integration follows the measured lance-graph weather arc rather than inventing a parallel persistence model:

- one ERA5 0.25° grid cell can be one canonical graph node;
- one materially persisted weather timestep can be one Lance dataset version;
- field labels and slot positions belong to a ClassView/manifest, not repeated payload strings;
- the existing owned-writer / artifact-backed commit semantics are consumed rather than reimplemented;
- transient GPU perturbations remain scratch state until the user deliberately publishes a scenario artifact;
- spatial key layout and quantisation remain evidence-driven. Morton, alternate directional encodings, or additional lanes must win measured gates before replacing shipped representations.

### Performance scale already demonstrated upstream

Do not read the durable-graph boundary as implying a serial or low-throughput graph engine. The existing lance-graph SoA path has an operator-measured **64k-thought parallel run at about 125 ms compute and about 233 ms write**, with the write itself parallelized. That is the measured fast-path scale, not a proposed target.

For the much denser spatial carrier, the current working estimate is **about 8 seconds for ~1 million HHTL/helix SoA elements**. Treat that number as an estimate until reproduced by the same benchmark discipline used for the 64k path. In particular, `weathernext-rs` must distinguish measured throughput from extrapolated full-grid cost rather than flattening both into one “graph is slow/fast” claim.

## What the GPU owns

The renderer is a first-class compute client, not a JSON animation layer. The intended path is Rust → wgpu → native/WebGPU, with WASM as a browser target.

Initial visual/compute targets:

1. wind vectors and million-particle advection;
2. ensemble spread and probabilistic storm envelopes;
3. precipitation curtains / particles;
4. humidity/temperature-derived cloud density and volumetric ray marching;
5. terrain + OSM semantic geometry + swappable imagery providers;
6. ocean/lake surface response to forecast wind;
7. later shallow-water / runoff experiments over terrain and catchments.

Noise may add unresolved cloud morphology, but forecast fields must own the large-scale cloud position, motion, altitude and density. The physics chooses the silhouette; procedural detail roughens its skin.

## Repository boundaries

`AdaWorldAPI/weathernext` remains the upstream model/reference implementation surface. `AdaWorldAPI/weatherbench2` remains the reference evaluation surface. `AdaWorldAPI/lance-graph` remains the durable graph/storage substrate. This repository owns Rust adapters, parity gates, runtime orchestration and rendering-facing contracts.

See:

- [`docs/INTEGRATION_PLAN.md`](docs/INTEGRATION_PLAN.md)
- [`docs/LANCE_GRAPH_ALIGNMENT.md`](docs/LANCE_GRAPH_ALIGNMENT.md)
- [`docs/RENDERING_AND_PERTURBATION.md`](docs/RENDERING_AND_PERTURBATION.md)
- [`docs/EVALUATION_PLAN.md`](docs/EVALUATION_PLAN.md)

## Initial non-goals

- rewriting every WeatherNext model kernel before the integration surface is measured;
- inventing another WAL or dataset-version protocol;
- storing every transient particle/voxel as a graph node;
- coupling the renderer to a single imagery vendor;
- accepting a metric that cannot distinguish a deliberately wrong control;
- replacing scientifically meaningful ensemble uncertainty with decorative random perturbation.

## Status

Architecture seed. No production API is frozen yet. The first implementation milestone is a reproducible WeatherBench2/ERA5 field slice that crosses the Rust dense-field boundary, projects into the existing lance-graph weather schema, round-trips through a versioned read, and feeds a wgpu visualisation without semantic re-encoding.

## License

Integration work in this repository should remain compatible with the Apache-2.0 licensing of the referenced WeatherNext and WeatherBench2 repositories. Preserve upstream attribution and file-level notices when code is adapted rather than independently implemented.
