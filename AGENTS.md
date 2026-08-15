# Agent Guide

Read this before changing `weathernext-rs`.

## Required read order

1. `README.md`
2. `docs/INTEGRATION_PLAN.md`
3. `docs/LANCE_GRAPH_ARC_879_911_929.md`
4. `docs/LANCE_GRAPH_ALIGNMENT.md`
5. `docs/EVALUATION_PLAN.md`
6. `docs/RENDERING_AND_PERTURBATION.md`

Then inspect the **current** `main` of the owning repositories before copying an API, version pin, classid, lane layout or benchmark number:

- `AdaWorldAPI/lance-graph`
- `AdaWorldAPI/weathernext`
- `AdaWorldAPI/weatherbench2`
- relevant AdaWorldAPI `ndarray` / OGAR / helix crates when the boundary touches them.

The docs in this repository record decisions and provenance. They are not permission to duplicate an external ABI as local constants.

## Architectural invariants

- Dense atmospheric tensors remain dense.
- GraphCast's compute graph/mesh is not lance-graph's durable semantic graph.
- lance-graph owns durable versioning/persistence semantics; do not build another WAL here.
- Artifact-free/transient compute does not mint durable versions.
- ClassView/manifest owns durable field meaning and slot interpretation.
- GPU state is transient unless an explicit scenario publication creates a durable artifact.
- Preserve source `u/v` wind components when available; derived speed/direction carries provenance.
- Imagery providers are skins/providers, never weather identities.

## Evidence rules

- Every consequential metric needs a deliberately wrong control that it can reject.
- Every disable probe must prove it actually changed the target and killed the intended test(s). Zero killed tests means re-check the probe.
- Circular quantities use circular statistics.
- Report physical-unit bias/RMSE beside R²/correlation/rank metrics when value error matters.
- Verify pairwise/comparative **relations**, not only their individual operands.
- Compute counts, rates and ratios from committed machine-readable receipts. Do not tally console rows by eye.
- Large regenerable weather bytes stay out of git; commit fetch/probe code, manifests, hashes and compact receipts.
- A corrected interpretation supersedes prose, but valid historical measurements remain provenance.

## Dependency rules

- Do not copy version pins from an old PR description. Inspect current manifests/lock first.
- Add a dependency only to the smallest crate that needs it.
- Avoid optional path dependencies that still make a clean checkout require an unavailable sibling.
- Prefer parity adapters/fixtures over coupling two repositories merely to compare them.

## First implementation queue

Unless current upstream state has already completed an item, the intended first wave is:

1. define the minimal core field/provenance contract;
2. ingest one pinned WeatherBench2/ARCO-ERA5 slice into Rust/ndarray without changing masks/units;
3. generate a reference receipt from the upstream evaluation path;
4. connect to the **current** lance-graph weather ClassView/key/facet contract only after its classid/activation is resolved;
5. bake/read back one real timestep under the existing artifact-backed writer semantics;
6. add shuffled/corrupted controls and native-unit error receipts;
7. feed the same field buffer into a minimal wgpu scalar/wind renderer;
8. add GPU particle advection only after an analytic CPU/reference field can falsify it;
9. add ensemble rendering before synthetic perturbation;
10. add cloud/precipitation/world layers after the numerical bridge is measured.

Do not start by porting the entire WeatherNext model stack. Earn that rewrite with a profile showing which kernel and boundary benefit from Rust/ndarray/SIMD/wgpu execution.
