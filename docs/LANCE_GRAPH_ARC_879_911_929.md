# lance-graph Weather/Persistence Arc: #879, #911–#929

Status: reviewed 2026-08-15

This is an integration-facing decision ledger, not a substitute for the PRs themselves. Its purpose is to prevent `weathernext-rs` from reviving a superseded contract or an attractive interpretation that the arc later falsified.

## Reading rule

Later corrections win. A PR may contain a valid measurement and an invalid interpretation at the same time. Preserve the measurement, follow the correction.

## Precursor: #879

**Sparse cycle loop-closure driver.** Established the key control-loop shape: seal sparse transitions, apply only sealed owners, keep untouched owners byte-identical, recover from durable cycle state. The important weather-facing lesson is that global version knowledge is not permission to fan out state changes to every owner/cell.

## #911–#913: durable cycle semantics

| PR | Integration reading |
|---|---|
| **#911** | First concrete Lance-backed `WalSink`; Lance manifest/version history becomes the durable record. Important proof, but parts of the cycle/version contract are **superseded by #912**. |
| **#912** | Canonical baseline for `weathernext-rs`: **no artifact-backed semantic change → no write → no new DatasetVersion**. Long-lived non-Clone owned writer, `&mut self` commit boundary, durable `(cycle,batch_hash)` idempotency/reconciliation, no rollback/delete fiction, bounded/projected reads. |
| **#913** | Tightens #912: `publication_version` vs `observed_head`, enforceable latecomer checkpoint fence, permanent malformed-artifact error, lexical store identity + RAII writer claim, O(1)-memory startup fold, schema type/nullability guard, append/reconcile fault injection. |

### Integration consequence

`weathernext-rs` consumes this persistence surface. It must not create a weather-specific WAL, version counter, cloneable writer pool, or “one UI tick = one dataset version” protocol.

## #914–#915: weather POC reframed

| PR | Integration reading |
|---|---|
| **#914** | Initial weather encoder bake-off plan. Useful origin, but explicitly superseded by #915. Introduced the crucial idea that a deliberately broken control must fail. |
| **#915** | Weather POC v2. Three phases: address fidelity → hardware actually doing work → forecast fidelity. WeatherBench2 ERA5 Zarr replaces GRIB2 for Phase A. **Versioning is consumed, not built.** One dataset, cycles/versions provide temporal history. S3 is hydration/source rather than a reason to replace the local mmap/page-cache serving layer. |

### Integration consequence

The first Rust milestone is not “port GraphCast”. It is a measured source → dense field → substrate → read-back path with a real falsifier.

## #916: dependency/toolchain provenance

Corrected stale documentation to the tree’s then-current Rust/Lance/LanceDB/DataFusion state and recorded that multiple DataFusion majors could coexist legitimately through dependency requirements.

### Integration consequence

Never copy dependency pins from prose without checking the owning manifests/lock. When this repository adds dependencies, pin intentionally and record which crate requires which major.

## #917–#922: normalized carrier and the evaluation frame corrects itself

| PR | Integration reading |
|---|---|
| **#917** | Normalized-substrate reference: shared normalization/palette/helix concepts and probe queue. Several helix interpretations were later corrected by #920/#921. |
| **#918** | OSM cascade measurement. Feature density is extract-specific, not zoom-only; useful LOD/bucketing levels depend on occupancy. |
| **#919** | Board record for #917; no new runtime contract. |
| **#920** | Major correction: encode→decode reconstruction was the wrong frame for a retained-original one-way address. Shared canonical floor/LUT survives; Fisher-z as the universal weather transform does not. Weather data exposed sparse/missing variables and a saturation tail at physical extremes. Also corrected the helix reading: one `Signed360` is a complete full-sphere direction; do not mint a redundant pair. |
| **#921** | Follow-up measurement: `Signed360` angular error is strongly latitude-dependent; sign partition buys exact hemisphere/sign behavior near the rim, not more precision at equal bit budget. |
| **#922** | Board record for #921; no new runtime contract. |

### Integration consequence

Storage encoding, GPU encoding and scientific evaluation may use different representations. Do not force one carrier to serve all three. For wind, keep authoritative vector components when available and evaluate latitude-sensitive direction encodings by latitude.

## #923–#925: evaluation becomes adversarial

| PR | Integration reading |
|---|---|
| **#923** | Added `DistanceLut::circular()` and a formal known-vs-to-test evaluation plan. Important principle: topology chooses distance semantics; a LUT does not decide whether a variable belongs in a circular domain. |
| **#924** | Independent audit result: source/known claims were mostly reliable, but **0/11 original evaluation specs were sound**. Every spec was rewritten with stronger anti-vacuity/falsifier structure. |
| **#925** | Board record for #924; preserves the distinction that an audited spec is still not a measured validation. |

### Integration consequence

`weathernext-rs` evaluation specs require independent wrong controls, can-fire/can-stay-silent behavior, fixture freshness/provenance, and geometry-aware math (`cos(lat)` where required). Pre-registration is useful only if the pre-registration itself is attackable.

## #926–#929: storm object compression and a metric fails its own control

| PR | Integration reading |
|---|---|
| **#926** | Storm-spine experiment: a surface low can be represented by center + compact ring-profile/dipole structure with strong measured variance capture; the 12-byte L4 carrier reproduced the f64 spine with small native-unit error. Crucially, R² alone hid encoder bias, so RMSE + mean bias in physical units became mandatory companions. The directional predictor/moderator side remained unsupported at the powered gate. |
| **#927** | Board/provenance record for #926 and the propagation lesson: corrections must be chased through every living copy. Some numerical interpretation in this PR was itself later corrected by #930, so do not treat its prose as final. |
| **#928** | Correction-discipline record: living documents should be corrected in place; append-only ledgers get new correction entries. Also caught a hand-rounded ratio before it froze into history. |
| **#929** | Critical instrumentation result. A 90°-rotated reference scored the same 0.684 headline under the sign-consistency statistic, proving that statistic could not distinguish the intended referent from a deliberately wrong one. Circular resultant analysis separated the cases and estimated the systematic angular offset. |

### Integration consequence

A renderer-derived storm direction, cloud-motion alignment, advection score or perturbation metric is not release-grade until a deliberately rotated/permuted control demonstrably loses. Circular quantities get circular statistics. Native-unit error stays beside correlation/variance scores.

## Post-range corrections that bind this ledger

### #930

Corrected #929’s prose where two individually true numbers had been composed into a false pairwise relation. The durable lesson is stronger than “verify every number”: **verify the relation itself and name both operands**.

### #947–#950

The later weather arc finally moved from Python/Zarr-only probes toward the actual substrate:

- one ERA5 0.25° cell = one canonical 512-byte node row;
- 721 × 1440 = 1,038,240 cells;
- one baked timestep can map to one Lance version;
- HEEL = coarse 16° tile, HIP = within-tile, TWIG dormant pending evidence;
- ClassView/manifest owns field labels and positions;
- the L4 weather lane is a compact 16-byte facet with a 4-byte classid plus six `u8:u8` pairs;
- the spatial-key Morton alternative won neighbour locality but lost range count, so no migration was licensed;
- real grid-scale shared-floor rank fidelity was very high and the shuffled control collapsed as required.

### #951 correction to #950

Do **not** repeat #950’s hand-tallied cross-unit primary count. #951 recomputed the artifact and corrected it to **9/19 primary PASS, 10/19 FAIL; control 19/19 PASS**. This is exactly why derived counts/rates in this project should be generated from the machine-readable receipt in the same command that prints them.

## Rules imported into `weathernext-rs`

1. Dense tensors remain dense; durable graph state is selective and semantic.
2. Persistence/versioning comes from lance-graph, not a weather fork.
3. Artifact-free work is ephemeral.
4. One source timestep is not automatically one durable version; publication is an explicit semantic action.
5. ClassView/manifest owns durable field interpretation.
6. GPU layout may differ from durable key layout if a measured staging transform wins.
7. Real ensemble members precede decorative random perturbation.
8. Every consequential metric gets a deliberately wrong control.
9. Circular quantities use circular statistics.
10. RMSE/bias in native units accompany rank/correlation/R² where physical error matters.
11. Fixture freshness, masks, units and source revision are part of the result.
12. Counts/rates are computed from receipts, not hand-tallied from console prose.
13. Corrections remain visible and supersede rather than erase the history that produced them.
