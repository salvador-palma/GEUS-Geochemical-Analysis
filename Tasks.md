# Tasks

## Part 1 — Whole Rock, random 5-fold CV

- [ ] Rewrite RQ1 sections for Whole Rock emphasis keeping Stream Sediment for robustness
- [ ] Rewrite RQ1 sections to emphasize Pierpaolo's elements and ratios both on tables and text
- [ (Experimental Done) ] Pierpaolo 80/20: train on Pierpaolo vs Pierpaolo + Whole Rock vs Whole Rock, test on same 20%
- [ ] E1 rock type as a short section (Optional)

## Part 2 — Pierpaolo, spatial block CV

- [x] Create Block size and buffering functions
- [x] Block-size S-sweep
- [x] Block and buffer choice (variogram range + buffer sweep)
- [x] Performance vs distance to nearest training sample on specific Block-size
- [x] Geophysics under spatial CV (promised in Part 1, Sec. 2.4)
- [ ] Per-target random vs spatial results (Pierpaolo's elements and ratios)
- [ ] Map of per-block accuracy
- [ ] Final zonation maps

## Part 2 — Notebook 6 steps

**0. Setup**
- [x] Load Pierpaolo `Data.csv` (8 elements + 7 ratios), `x_km`/`y_km`
- [x] Fix model to Part 1's best: HGB on Chemistry + KNN C

**1. Block size and buffer functions**
- [x] `SpatialFolds(df, blockKm)` (from E2)
- [x] `Buffer(train, test, bufferKm)`: drop training samples within `bufferKm` of any test sample
- [x] KNN features from the training fold only, excluding the test sample's own block (no leakage across the boundary)
- [x] Sanity plot: one fold's train/test map (`DisplayFold` from E2)

**2. Block-size S-sweep**
- [x] Sizes e.g. `[1, 2, 5, 10, 20, 50]` km, with random CV as reference
- [x] Loop size × fold × target and save to `Results/Pierpaolo/Spatial/S-Sweep_{s}.json`
- [x] Plot mean R² vs block size, random CV dashed (the leakage gap)

**3. Block and buffer choice**
- [x] Variogram per target, spherical fit, range from targets with ≥ `MIN_VALUES` values
- [x] Block size = sweep value closest to the median range (10 km)
- [x] Buffer sweep at 10 km, plot R² vs buffer with share of training removed
- [x] Choose buffer (2 km: larger buffers mostly measure data loss)

**4. Performance vs distance**
- [x] Per test sample, nearest training distance (`dist_km`, stored by `RunSweep`)
- [x] Bin distances, Pooled R² and MAE per bin, for random CV, blocks, blocks + buffer
- [x] Plot R² vs distance

**5. Feature sets under spatial CV (geophysics, and KNN C turning negative)**

- [x] Sample magnetic anomaly, heat flow, Moho depth at Pierpaolo's points (`SampleESRIGrid` from E2)
- [x] Let `RunSweep` take a feature list; add the set to `SweepName`
- [x] S-sweep for Chemistry, + KNN C (done), + Geophysics, at every block size + random CV
- [x] S-sweep plot: one line per feature set (where does KNN C cross below Chemistry?)
- [x] Buffer sweep and distance plot: add the same lines (KNN C should worsen with distance, geophysics hold)
- [x] Table: gain of each source over Chemistry, random vs 10 km + 2 km buffer, per target
- [x] Revisit the step 0 model choice: the best setup under spatial CV is Chemistry + Geophysics, use it for steps 6–7

**6. Per-target results**
- [ ] Table: R² per target, random CV vs 10 km + 2 km buffer, with the gap
- [ ] Figure: grouped bars per target (elements and ratios), random vs spatial
- [ ] Note which targets survive spatial CV and which collapse (rare W, Sb, ratios)

**7. Per-block accuracy map**
- [ ] MAE per block at the chosen size (R² is meaningless for small blocks)
- [ ] Blocks as coloured squares on the map for one or two targets (Cu, Mo?)

**8. Zonation maps**
- [ ] Decide data cleaning: E2 uses half detection limit for below-detection values, Pierpaolo `Data.csv` drops them; use one for all of Part 2
- [ ] Fit on all samples, predict on the grid (`BuildGrid` from E2), mask beyond `MAX_DISTANCE_KM`
- [ ] Map the 8 elements and 7 ratios (`DisplayMaps`), save to `Report/figures/`
- [ ] Optionally compare with kriging (E2: kriging wins at map distances)

## Report

- [ ] Geological explanations
- [ ] Update Future Work: RQ2 is on Pierpaolo's area, not Stream Sediment

## Polish

- [ ] Run GNN on Cov1000 set for Whole Rock focus
