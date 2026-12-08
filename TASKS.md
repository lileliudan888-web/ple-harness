# Public dev tasks — 29-task checklist

Source: `ple/eval/dev_set.yaml` — dataset `google/physical-engineerings-last-exam`, revision `b3857a3fea39…`.
Each task is a Harbor task under `tasks/<id>/` in that dataset. Time limit is 360 min for every task unless noted.
Status legend: `not run` — never attempted; `run` — attempted, see result slot; `pass`/`fail` — graded outcome once scored.

| # | Task ID | Title | Domain | Grading | Deliverable entry | Final msg | Status | Score | Calls | Tokens | Runtime | Notes |
|---|---------|-------|--------|---------|-------------------|-----------|--------|-------|-------|--------|---------|-------|
| 1 | `data-hall-mep-routing` | Clash-free MEP routing through a data hall | Mechanical engineering | checks | `/app/files/dc_model__hall_seed000_d000__mep_routing/output/solution.py` | false | not run | — | — | — | — | |
| 2 | `fire-test-validation-memo` | Validation memo for a fire-resistance simulation against its test | Mechanical engineering | rubric | `/app/files/` | true | not run | — | — | — | — | |
| 3 | `data-hall-mep-routing-offset` | Clash-free MEP routing through a data hall on an offset structural grid | Mechanical engineering | checks | `/app/files/dc_model__hall_seed005_d100__mep_routing/output/solution.py` | false | not run | — | — | — | — | |
| 4 | `eor-review-corrections` | Issue an engineer-of-record review's corrections to two bid packages | Structural engineering | checks-judge | `/filesystem/dc_structural__eor_revision__blind/output/submission.zip; /filesystem/filesystem/dc_structural__eor_revision__blind/output/submission.zip` | false | not run | — | — | — | — | |
| 5 | `foundation-strategy` | Spread footings or aggregate piers for six data-campus building pads | Civil engineering | checks-judge | `/filesystem/dc_structural__foundation_strategy__blind/output/submission.zip; /filesystem/filesystem/dc_structural__foundation_strategy__blind/output/submission.zip` | false | not run | — | — | — | — | |
| 6 | `landscape-sheet-revision` | Street-tree revision worked into a landscape resubmittal | Civil engineering | rubric | `/app/files/` | true | not run | — | — | — | — | |
| 7 | `data-center-site-model` | Feasible data-center site design as an IFC model | Civil engineering | checks | `/app/files/frontier__DCBim__p6_002/submission/model.ifc` | false | not run | — | — | — | — | |
| 8 | `engineers-estimate-check` | Engineer's estimate checked before a bond conversation | Civil engineering | rubric | `/filesystem/; /app/output/; /app/tools/.apps_data/` | true | not run | — | — | — | — | |
| 9 | `footing-settlement-verification` | Settlement verification of a building block's spread footings on clay | Civil engineering | rubric | `/filesystem/; /app/output/; /app/tools/.apps_data/` | true | not run | — | — | — | — | |
| 10 | `solar-supplemental-review` | Supplemental interconnection review memo for a solar project | Electrical engineering | rubric | `/filesystem/; /app/output/; /app/tools/.apps_data/` | true | not run | — | — | — | — | |
| 11 | `solar-witness-test-package` | Witness-test scope and schedule for municipal solar arrays | Electrical engineering | rubric | `/filesystem/; /app/output/; /app/tools/.apps_data/` | true | not run | — | — | — | — | |
| 12 | `frame-extension-method` | Method package for a frame extension over an occupied floor | Civil engineering | checks | `/filesystem/field_eng__constructability_4d__blind/output/submission.zip; /filesystem/filesystem/field_eng__constructability_4d__blind/output/submission.zip` | false | not run | — | — | — | — | |
| 13 | `fire-solve-convergence` | Disposition of a non-converging fire-simulation solve | Mechanical engineering | rubric | `/filesystem/; /app/output/; /app/tools/.apps_data/` | true | not run | — | — | — | — | |
| 14 | `les-mesh-resolution` | Mesh-resolution basis for an LES fire case | Mechanical engineering | rubric | `/filesystem/; /app/output/; /app/tools/.apps_data/` | true | not run | — | — | — | — | |
| 15 | `mv-conveyance-study` | Conveyance study for a 13.8 kV site distribution | Electrical engineering | checks | `/filesystem/final_batch4__electrical_task12_conveyance_study__blind/output/submission.zip` | false | not run | — | — | — | — | |
| 16 | `data-hall-device-takeoff` | Device takeoff and priced bill of materials for a data hall | Electrical engineering | checks | `/filesystem/final_batch4__electrical_task17_ec_0205_d100__blind/output/submission.zip` | false | not run | — | — | — | — | |
| 17 | `division-26-specifications` | Division 26 project specifications for an Army facility | Electrical engineering | checks | `/filesystem/final_batch4__electrical_task8_electrical_specs__blind/output/submission.zip` | false | not run | — | — | — | — | |
| 18 | `heat-rejection-life-cycle-cost` | Life-cycle cost of a condenser-water heat rejection replacement | Mechanical engineering | checks | `/filesystem/final_batch4__mechanical_task3_ct_heat_lcc__blind/output/submission.zip` | false | not run | — | — | — | — | |
| 19 | `cooling-water-flush-plan` | Flushing and passivation of a data hall's process cooling water | Mechanical engineering | checks | `/filesystem/final_batch4__mechanical_task5_pcw_flush_mop__blind/output/submission.zip` | false | not run | — | — | — | — | |
| 20 | `wind-diaphragm-shear` | Roof diaphragm shears and shear-wall loads for wind | Structural engineering | checks | `/filesystem/final_batch4__structural_task5_wind_diaphragm_shear__blind/output/submission.zip` | false | not run | — | — | — | — | |
| 21 | `seismic-diaphragm-shear` | Seismic diaphragm shears and shear-wall loads | Structural engineering | checks | `/filesystem/final_batch4__structural_task6_seismic_diaphragm_shear__blind/output/submission.zip` | false | not run | — | — | — | — | |
| 22 | `roof-deck-design` | Roof deck design for gravity and lateral loads | Structural engineering | checks | `/filesystem/final_batch4__structural_task7_roof_deck_design__blind/output/submission.zip` | false | not run | — | — | — | — | |
| 23 | `fill-compaction-acceptance` | Acceptance of slab-on-grade fill compaction testing | Civil engineering | rubric | `/filesystem/; /app/output/; /app/tools/.apps_data/` | true | not run | — | — | — | — | |
| 24 | `shoring-design-verification` | Verification of a revised shoring design ahead of an excavation | Civil engineering | rubric | `/filesystem/; /app/output/; /app/tools/.apps_data/` | true | not run | — | — | — | — | |
| 25 | `emergency-spillway-check` | Emergency spillway check behind a plan-check comment | Civil engineering | rubric | `/filesystem/; /app/output/; /app/tools/.apps_data/` | true | not run | — | — | — | — | |
| 26 | `pre-application-capacity-response` | Response to a pre-application request for feeder capacity | Electrical engineering | rubric | `/filesystem/; /app/output/; /app/tools/.apps_data/` | true | not run | — | — | — | — | |
| 27 | `permission-to-operate-memo` | Permission-to-operate memo for an office complex's PV system | Electrical engineering | rubric | `/filesystem/; /app/output/; /app/tools/.apps_data/` | true | not run | — | — | — | — | |
| 28 | `backfeed-energization-reply` | Reply on a community solar site's backfeed energization date | Electrical engineering | rubric | `/filesystem/; /app/output/; /app/tools/.apps_data/` | true | not run | — | — | — | — | |
| 29 | `lv-cable-sizing` | Low-voltage wire schedule with voltage drop and duct-bank ampacity | Electrical engineering | checks-judge | `/filesystem/electrical__lv_cable_sizing__blind/output/submission.zip; /filesystem/filesystem/electrical__lv_cable_sizing__blind/output/submission.zip` | false | not run | — | — | — | — | |

## Result slots

Fill one line per task after a dev-set run (`eval/run.py`): score, model calls, tokens, runtime, and what failed (first divergence point). The Writeup's failure breakdown and score-vs-cost plot are built from this table.

- `data-hall-mep-routing`: score — / calls — / tokens — / runtime — / failure —
- `fire-test-validation-memo`: score — / calls — / tokens — / runtime — / failure —
- `data-hall-mep-routing-offset`: score — / calls — / tokens — / runtime — / failure —
- `eor-review-corrections`: score — / calls — / tokens — / runtime — / failure —
- `foundation-strategy`: score — / calls — / tokens — / runtime — / failure —
- `landscape-sheet-revision`: score — / calls — / tokens — / runtime — / failure —
- `data-center-site-model`: score — / calls — / tokens — / runtime — / failure —
- `engineers-estimate-check`: score — / calls — / tokens — / runtime — / failure —
- `footing-settlement-verification`: score — / calls — / tokens — / runtime — / failure —
- `solar-supplemental-review`: score — / calls — / tokens — / runtime — / failure —
- `solar-witness-test-package`: score — / calls — / tokens — / runtime — / failure —
- `frame-extension-method`: score — / calls — / tokens — / runtime — / failure —
- `fire-solve-convergence`: score — / calls — / tokens — / runtime — / failure —
- `les-mesh-resolution`: score — / calls — / tokens — / runtime — / failure —
- `mv-conveyance-study`: score — / calls — / tokens — / runtime — / failure —
- `data-hall-device-takeoff`: score — / calls — / tokens — / runtime — / failure —
- `division-26-specifications`: score — / calls — / tokens — / runtime — / failure —
- `heat-rejection-life-cycle-cost`: score — / calls — / tokens — / runtime — / failure —
- `cooling-water-flush-plan`: score — / calls — / tokens — / runtime — / failure —
- `wind-diaphragm-shear`: score — / calls — / tokens — / runtime — / failure —
- `seismic-diaphragm-shear`: score — / calls — / tokens — / runtime — / failure —
- `roof-deck-design`: score — / calls — / tokens — / runtime — / failure —
- `fill-compaction-acceptance`: score — / calls — / tokens — / runtime — / failure —
- `shoring-design-verification`: score — / calls — / tokens — / runtime — / failure —
- `emergency-spillway-check`: score — / calls — / tokens — / runtime — / failure —
- `pre-application-capacity-response`: score — / calls — / tokens — / runtime — / failure —
- `permission-to-operate-memo`: score — / calls — / tokens — / runtime — / failure —
- `backfeed-energization-reply`: score — / calls — / tokens — / runtime — / failure —
- `lv-cable-sizing`: score — / calls — / tokens — / runtime — / failure —
