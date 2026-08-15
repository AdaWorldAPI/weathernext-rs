# Evaluation Plan

Status: architecture seed, 2026-08-15

## 1. Principle

`weathernext-rs` should inherit WeatherBench2's role as a reference evaluation surface while adopting the falsifier discipline learned in the lance-graph weather arc.

A metric is not trusted because it returns a plausible number. It is trusted only after we show what kinds of wrong answers it rejects and what kinds of changes it is intentionally silent about.

## 2. Three kinds of parity

### 2.1 Byte/structural parity

Use where exactness is expected:

- dimension sizes/order metadata;
- source timestamps and lead times;
- variable IDs and units;
- masks/missingness;
- spatial key round-trips;
- ClassView manifest hashes;
- fixture/provenance receipts.

### 2.2 Numerical parity

Use where a transformation is lossy or floating-point dependent:

- decoded field values;
- derived wind speed/direction;
- interpolation;
- quantisation;
- reductions;
- model/preprocessing kernels if ported.

Always report errors in native physical units where meaningful, in addition to normalized/correlation scores.

### 2.3 Behavioral parity

Use for renderer/simulation algorithms:

- advection path error;
- conservation or boundedness properties;
- ensemble reduction behavior;
- cloud-envelope placement;
- precipitation sampling;
- scenario replay determinism.

A frame does not need pixel identity across GPUs to have behavioral parity.

## 3. Reference workflow

```text
reference source / WeatherBench2
        |
        +-> compact fixture manifest
        +-> reference numerical receipt
        +-> optional sampled arrays/hashes
                         |
                  Rust implementation
                         |
                independent comparison
                         |
              verdict + falsifier results
```

Large regenerable arrays stay outside git. Commit scripts, exact source revision/location metadata, compact manifests, hashes and measured-result receipts.

## 4. Every claim gets an adversary

Examples:

| Claim | Primary measurement | Deliberately wrong control |
|---|---|---|
| field decoder preserves rank | Spearman / native error | shuffled decoded values |
| wind direction follows flow | circular residual/resultant | +90° rotated reference |
| advection follows vector field | path/endpoint error | swapped or sign-flipped `u/v` |
| cloud envelope follows humidity/thermodynamics | overlap/centroid/vertical extent | spatially shifted physical field |
| spatial key preserves identity | exhaustive round-trip/collision test | corrupted HIP/HEEL byte |
| scenario replay is deterministic | artifact/hash equality | changed seed or recipe version |
| ClassView resolves field meaning | expected ID/slot/unit | stale/wrong manifest hash |

Controls need stay-silent twins where possible. Breaking a control should not accidentally make unrelated behavior fail and thereby create a useless test.

## 5. Metric classes

### Scalar continuous fields

At minimum consider:

- bias / mean error;
- MAE;
- RMSE;
- correlation where scientifically useful;
- rank correlation for monotonic encoding checks;
- percentile/tail error;
- threshold exceedance metrics where impact-focused.

Correlation never replaces bias/RMSE. A representation can preserve shape while being physically offset.

### Circular/directional fields

Do not use ordinary linear mean error across wraparound.

Use appropriate circular quantities such as:

- angular residual;
- mean resultant length;
- circular mean/dispersion;
- circular correlation where appropriate;
- latitude-stratified error for geographic direction encodings.

The lance-graph #929 result is the warning case: a one-bit sign statistic gave the same headline to a deliberately rotated control. The circular resultant exposed the distinction. Therefore a directional metric in this repository must demonstrate discrimination against a rotated control before it can gate a release.

### Vector fields

Prefer evaluation in native components plus derived magnitude/direction:

- `u` error;
- `v` error;
- vector norm error;
- angular error with a low-speed policy;
- divergence/vorticity-derived checks when relevant to the algorithm.

### Probabilistic/ensemble fields

Start with WeatherBench2-compatible probabilistic metrics where applicable, plus calibration/discrimination views. Potential classes include:

- CRPS or equivalent proper scoring rules;
- Brier score for thresholds;
- reliability/calibration curves;
- rank histograms;
- ensemble spread vs error;
- threshold probability calibration.

Do not promote an attractive uncertainty visualization without checking whether its opacity/density mapping is monotonic with the underlying probability or spread quantity.

## 6. Representation fidelity gates

Historical lance-graph weather work used a Spearman gate around 0.98 for address/encoding exploration, then measured much stronger grid-scale rank fidelity for the current shared-floor carrier. Treat the newer measured result as evidence, not a permanent universal threshold.

For each encoded field family:

1. report resolution ladder where relevant (for example 16/64/256 levels);
2. prove that increasing nominal resolution improves or at least does not perversely degrade the intended fidelity measure on the fixture before using it as a gate;
3. record saturation and empty-bucket behavior;
4. stratify error by physical regime/range when differencing or extremes could amplify quantisation;
5. include shuffled/permuted control;
6. distinguish strict primary threshold, KILL condition and stay-silent condition in the receipt.

## 7. Ingest parity gates

Before a field is accepted into the Rust dense plane:

- source revision/URL/store identity known;
- timestamp/member/level/variable dimensions match manifest;
- units match or explicit conversion is recorded;
- finite/NaN mask agrees with reference sample/hash;
- selected summary statistics agree;
- source-specific absent variables remain absent rather than silently synthesized;
- derived variables name their operands and formula version.

Example: if a store lacks a direct 10 m wind-speed variable, derive it from components only under an explicit derived-field ID rather than pretending the source contained it.

## 8. lance-graph round-trip gates

For one baked timestep:

1. exhaustive or sampled key identity check according to fixture size;
2. no collisions;
3. ClassView/manifest hash recorded;
4. row count matches intended materialization, including ragged/masked policy;
5. dataset version changes exactly when the durable artifact lands;
6. versioned read returns the same logical field identities;
7. decoded numerical error is within the encoding receipt;
8. retry/lost-ack test yields one semantic landing;
9. malformed artifact fails permanently rather than entering a retry loop.

## 9. GPU numerical gates

### Wind particles

Compare GPU integration against a deterministic CPU/reference implementation on analytic vector fields before trusting ERA5 pictures.

Fixtures should include:

- constant flow;
- solid-body rotation;
- shear;
- wraparound at longitude seam;
- high-latitude case;
- zero/near-zero wind.

### Interpolation

Verify exact endpoints and bounded behavior. Record whether interpolation is linear in value, vector components, pressure/log-pressure, or another coordinate. Do not interpolate circular presentation angles when vector-component interpolation is the physical representation.

### Clouds

Separate two tests:

- **physical envelope**: derived from meteorological inputs;
- **procedural morphology**: visual detail conditioned on the envelope.

Noise-off must preserve envelope centroid, extent and motion within declared tolerance.

### Water/runoff

Begin with analytic toy domains where expected behavior is known before coupling to real DEM/OSM data.

## 10. WeatherBench2 adapter strategy

The Python reference repository remains valuable even if production execution becomes Rust-native.

Initial strategy:

1. select a small set of WeatherBench2 metrics/fixtures;
2. generate compact reference receipts from a pinned source revision;
3. implement Rust equivalents;
4. compare receipts in CI;
5. expand only after each metric has a defined wrong-control test.

Do not make every Rust test shell out to Python. Python/reference generation should be reproducible, but committed compact receipts allow ordinary Rust CI to remain fast and deterministic.

## 11. Receipt schema

Exact serialization is deferred, but every measured result should be able to carry:

```text
claim_id
implementation_revision
reference_revision
fixture_id + fixture_hash
source_revision/store identity
field IDs / units
dimensions / sample policy
metric name + metric version
primary result
threshold/verdict tier
controls + results
stay-silent twins + results
native-unit error summary
seed(s)
hardware/backend when performance/GPU relevant
notes/correction predecessor
```

Receipts should be machine-readable. Markdown reports may summarize them but are not the source of truth.

## 12. Correction discipline

When an interpretation changes:

- preserve the old measured receipt if the measurement itself was valid;
- correct the relationship/interpretation explicitly;
- identify whether the defect was data, implementation, metric, control or prose;
- add the newly discovered failure mode as a future falsifier when practical.

The goal is not an immaculate history. The goal is a history whose mistakes become instruments.
