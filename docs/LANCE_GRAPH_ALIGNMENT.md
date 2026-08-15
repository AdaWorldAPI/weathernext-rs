# lance-graph Alignment

Status: architecture seed, 2026-08-15

This document records the constraints `weathernext-rs` inherits from the lance-graph persistence/weather arc. It is intentionally conservative: where the arc measured and corrected itself, the latest measured correction wins over an older attractive design.

## 1. Persistence is consumed, not recreated

The #879 → #911 → #912/#913 sequence establishes the boundary.

- #879 established sparse cycle semantics: only owners with sealed transitions advance; idle owners remain byte-identical.
- #911 supplied the first concrete Lance-backed cycle sink and made the dataset manifest/version chain the durable record.
- #912 tightened that model: **no artifact-backed semantic change means no write and no new dataset version**; the writer is owned and long-lived rather than clone/fan-out driven; reconciliation handles lost acknowledgement without rollback/delete.
- #913 separated publication version from observed head, added a latecomer checkpoint fence, permanent invalid-artifact errors, store identity/writer claims and stricter schema validation.

`weathernext-rs` therefore must not introduce:

- a second WAL;
- a second dataset-version counter;
- write-on-every-render-frame semantics;
- cloneable independent Lance writers against one store;
- rollback/delete as normal commit recovery;
- a transient GPU simulation step that masquerades as a durable weather timestep.

## 2. Weather version semantics

The weather arc proposed and later concretized the useful mapping:

```text
one durable grid cell identity -> one canonical NodeRow
one materially baked weather timestep -> one Lance dataset version
```

This is a projection rule, not a claim that every source timestep must always be persisted. A renderer may stream or inspect source fields without publishing them. A published scenario may create a new durable artifact only when its provenance and payload are complete.

## 3. Current weather substrate shape

The post-#929 weather work moved the POC from Python-only probes toward the actual substrate.

Current measured/planned shape from the lance-graph weather arc:

- ERA5 0.25° global grid: 721 × 1440 = 1,038,240 cells;
- one canonical node row: 512 bytes;
- approximately 0.495 GiB per fully materialized global timestep at one row per cell;
- HEEL represents the coarse 16° tile;
- HIP addresses within the tile;
- TWIG remains dormant until a measured workload justifies it;
- field meaning/position is manifest/ClassView-owned rather than encoded as repeated strings in row payloads;
- the current L4 weather facet uses compact byte-level field encoding and reserved slots remain semantically absent rather than fake zero-valued fields.

Do not copy these numbers into API constants without importing/validating the actual lance-graph contract. This document records alignment, not a forked schema definition.

### 3.1 Throughput scale: measured fast path vs full-grid estimate

The substrate is not being treated as a serial semantic store. The existing SoA thought path has an operator-measured parallel benchmark at the 64k scale:

```text
64k SoA thoughts
  compute: ~125 ms
  write:   ~233 ms, parallelized
```

These figures are the measured fast-path anchor and should be used when discussing current lance-graph parallelism.

The denser HHTL/helix spatial path is a different scale and workload. The present working estimate is:

```text
~1,000,000 HHTL/helix SoA elements
  total: ~8 s
```

That ~8 s number is **not yet promoted to the same evidence grade** as the 64k benchmark. It is a planning estimate until reproduced under a pinned fixture/hardware/runtime and split into comparable compute/write phases.

Consequences for `weathernext-rs`:

1. do not describe 64k as a capacity ceiling; it is a demonstrated parallel operating point;
2. do not extrapolate 125/233 ms linearly to one million HHTL elements without measuring the changed locality/layout workload;
3. full-grid weather experiments should report compute and write separately, plus whether they overlap;
4. a renderer or inference path may keep dense tensor work outside durable publication even when the graph substrate itself has ample parallelism.

## 4. ClassView is the semantic ABI

A payload byte is not self-describing weather.

The ClassView/manifest owns at least:

- field identity;
- slot position;
- units/scale/floor version where applicable;
- projection meaning;
- reserved/absent semantics.

Consequences for `weathernext-rs`:

1. GPU upload descriptors may cache resolved field positions, but must carry the manifest/version that made the resolution valid.
2. A stale manifest must fail rather than reinterpret bytes under new labels.
3. Durable row payloads should not repeat variable names.
4. UI presentation labels are not storage identities.

## 5. Quantisation: keep the correction history alive

The weather arc repeatedly found that plausible encodings and metrics needed empirical correction.

### Shared floor

The measured grid-scale fidelity run reported a 256-level shared-floor Spearman range of roughly 0.999684–0.999909 across three seasonal fixtures, with shuffled controls collapsing near zero. That is strong evidence for the current carrier, but not permission to erase the mixed results on stricter cross-variable gates.

The same run found:

- the KILL-gated comparison against per-variable floors did not fire;
- some strict primary cross-unit thresholds still missed;
- zero-empty-bucket assumptions did not survive the wider real fixture.

`weathernext-rs` should preserve this multi-tier verdict rather than flattening it into “quantisation solved”.

### Directional fields

Signed/circular direction encodings need latitude-aware evaluation. Near-pole angular behavior cannot be inferred from equatorial results.

For vector wind, preserve components whenever the source provides them. `wind_speed` may be derived from components when absent, with derivation provenance. Do not replace `(u,v)` with an angle/magnitude representation merely because it renders conveniently.

## 6. Spatial key layout remains evidence-driven

The OSM/weather experiments found useful but competing locality properties. Morton/interleaved layouts can improve neighborhood locality while worsening some range-scan behavior. The current weather key should remain the default until an end-to-end workload shows a replacement wins.

Renderer implication:

- do not make GPU tile layout equal to durable key layout by decree;
- a GPU staging transform is acceptable if measured cheaper than corrupting the storage layout for one renderer;
- occupancy/density should help drive LOD, rather than assuming zoom level alone predicts work.

## 7. Weather object graph vs raw field rows

Two graph projections coexist cleanly:

### Cell substrate

Durable cell identity + selected compact field payloads for temporal/versioned traversal.

### Semantic weather objects

Extracted higher-level objects such as:

```text
StormCell
  -> occupies spatial ranges / cells
  -> predecessor / successor
  -> member of ensemble branch
  -> derived from forecast version
  -> intersects catchment / road / city
  -> carries confidence / consensus summaries
```

These objects should be extracted because they create useful traversal/reasoning structure, not because every connected pixel deserves a node.

## 8. GraphCast interop

GraphCast internal graph topology is a numerical model topology. Treat it as a source/model structure.

Potential adapters:

- map lance-graph spatial identities to GraphCast grid locations;
- materialize GraphCast mesh indices into temporary compute buffers;
- retain model/mesh revision as forecast provenance;
- store selected model-derived semantic objects or diagnostics durably.

Avoid:

- persisting every transient message-passing edge for every inference unless a concrete audit/debug requirement justifies it;
- confusing GraphCast mesh version with Lance dataset version;
- using graph traversal as a substitute for dense tensor kernels.

## 9. Perturbation publication contract

Interactive perturbations are initially ephemeral:

```text
base DatasetVersion
      + perturbation recipe
      + seed / member / controls
      -> CPU/GPU scratch fields
      -> render / evaluate
```

Only an explicit publish action should create a durable scenario artifact:

```text
ScenarioArtifact
  parent_version
  source_model_revision
  perturbation_kind
  parameters
  seed/hash
  affected field manifest
  evaluation receipt
  resulting artifact hash
```

The cycle writer then commits that artifact under normal lance-graph rules. A mouse drag, particle tick or cloud-noise frame must never advance the durable dataset merely because it changed pixels.

## 10. Evaluation lessons imported from #924 and #929

Every comparison must name both operands and verify the **relation**, not merely verify that each number exists.

Minimum discipline:

- pre-register the claim where practical;
- include a deliberately wrong but structurally similar control;
- include a stay-silent twin so a control is not allowed to break unrelated behavior;
- use circular statistics for circular quantities;
- report native-unit bias/RMSE alongside correlation or rank scores;
- distinguish KILL conditions from strict primary thresholds and exploratory findings;
- retain a correction trail when a previous interpretation was wrong.

The #929 lesson is especially relevant to visualization: a renderer-derived “storm direction” metric that cannot distinguish a 90°-rotated referent is decoration, not an instrument.

## 11. Integration gates before durable writes

The first `weathernext-rs` durable weather bake should refuse to run unless:

1. lance-graph weather classid is resolved and non-sentinel;
2. ClassView/manifest revision is known;
3. source field provenance is complete;
4. units and missing-value semantics are validated;
5. floor/quantiser version is known for encoded fields;
6. expected cell count / key uniqueness / ragged edge behavior pass;
7. artifact hash is computed before commit;
8. a read-back at the resulting version reproduces the expected decoded values within the declared representation error;
9. retry/lost-ack behavior does not duplicate the semantic landing.

## 12. Things this repository must not silently fork

If any of the following needs to change, change the owning project or create an explicit versioned adapter:

- canonical NodeRow layout;
- dataset version semantics;
- cycle writer ownership/idempotency rules;
- ClassView slot meaning;
- weather key codec;
- durable facet encoding.

`weathernext-rs` is allowed to be inventive above the ABI. Beneath it, surprise is a bug.
