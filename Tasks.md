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
- [x] Per-target random vs spatial results (Pierpaolo's elements and ratios)
- [x] Map of per-block accuracy
- [x] Final zonation maps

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
- [x] Table: R² per target, random CV vs 10 km + 2 km buffer, with the gap
- [x] Figure: grouped bars per target (elements and ratios), random vs spatial
- [x] Note which targets survive spatial CV and which collapse (W, Sb, Sr hold best; Ba and the ratios drop most)

**7. Per-block accuracy map**
- [x] MAE per block at the chosen size (R² is meaningless for small blocks)
- [x] Blocks as coloured squares on the map for one or two targets (Cu, Mo?)

**8. Zonation maps (in `E2.2. Zonation Maps (Report).ipynb`, E2 stays as sent to Pierpaolo)**
- [x] Data cleaning: `Data/Pierpaolo/Data.csv`, below-detection dropped as everywhere else
- [x] Copy E2 into E2.2 with own results folder (`Results/Zonation2/`)
- [x] Spatial CV with 10 km blocks + 2 km buffer, balanced random folds (as notebook 6)
- [x] GNNs kept
- [x] Maps saved to `Report/figures/`: HGB best, kriging, best method per target
- [x] Run E2.2 on Colab (GNNs need torch), sync `Results/Zonation2/` and figures back to local
- [x] Fill in "Reading the Results" in E2.2 from the new numbers

## Report

Message: ML predicts a missing element from the sample's own chemistry, but not chemistry where nobody sampled.

**Code first**
- [x] Save variogram figure (nb 6)
- [x] Spearman in per-target table (nb 6)
- [x] Per-element table for Pierpaolo's elements on Whole Rock (Part 1, nb 4 Table 7)
- [x] Ratios on Whole Rock: run or state as not done (stated in report)
- [x] Correlation matrix coloured by element group (nb 4 Figure 8)
- [x] Rerun E2.2 for Spearman (Colab)

**Fixes**
- [x] Isolation: "isolated" and "accompanied" swapped
- [x] GNN: now all 48 Whole Rock Cov1000 targets (update text + caption)
- [x] K-sweep: caption (all Cov1000), `Ksweep.png` → `ksweep.png`
- [x] Part 1 neighbours help "under random CV" only

**Writing**
- [ ] Abstract, Introduction, Contributions
- [ ] Methods: East Greenland, below-detection, Spearman, spatial CV, zonation
- [ ] Part 1: Whole Rock focus, Pierpaolo's elements, E3.1, E1
- [ ] Part 2: leakage, block/buffer, distance, feature sets, per-target, block map, zonation
- [ ] Geology: Goldschmidt families, evidence for and against, check with Pierpaolo
- [ ] Discussion, Future Work, Appendix
- [ ] Upload figures to Overleaf

## Polish

- [x] Run GNN on Cov1000 set for Whole Rock focus (rerun Figure 7 in nb 4)
