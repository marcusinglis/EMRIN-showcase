# Benchmark results and methodology

Results are summarized from the development checkpoint recorded November 6, 2026. The controlled benchmark meshes were authored for the project. Authorized derived facial renders are included separately as experimental evidence; no facial source sculpt or geometry files are distributed.

## Open-surface results

The selected four cases used a target of 1,024 output polygons and a 5% count tolerance. Dome and ribbon: study 2204, recorded F64 source. Shell and annular sheet: study 2258, installed Blender 5.2.2 with F32-exported inputs.

| Case | Source triangles | Output faces | Quads | Count error | Surface RMS error (normalized) | Max quad warpage | Geometry / count screens |
|---|---:|---:|---:|---:|---:|---:|---|
| Bent twisted ribbon | 8,192 | 1,052 | 1,045 | +2.73% | 0.0000195 | 0.835° | Pass |
| Compound curved dome | 8,192 | 1,062 | 1,055 | +3.71% | 0.0000366 | 2.16° | Pass |
| Helical shell patch | 5,120 | 1,051 | 1,019 | +2.64% | 0.000301229 | 9.66° | Pass |
| Warped annular sheet | 4,096 | 1,055 | 1,041 | +3.03% | 0.000369792 | 6.47° | Pass |

These successful cases show controlled open-surface quality, not broad support for all surfaces. Cases selected from the Blender workflow had complete declared-model collision checks with zero findings; for the shell and annular sheet, the reported checks covered 13,033 and 13,287 candidate pairs, respectively.

## Construction improvement: sharp fold

An opt-in source-feature construction correction was evaluated on an authored folded panel. Compared with the recorded stock output, the normal feedback workflow selected a 1,034-face result (1,006 quads and 28 triangles).

| Metric | Stock | Corrected profile | Reduction |
|---|---:|---:|---:|
| Maximum quad warpage | 42.445° | 1.113338° | 97.38% |
| Sampled crease RMS error, normalized | 0.0262386 | 0.000040454 | 99.85% |
| Sampled surface RMS error, normalized | 0.000454047 | 0.00003744015 | 91.75% |

The stock result has 1,058 faces, so this is a case-specific workflow comparison rather than a fixed-connectivity experiment. The selected output is 0.98% above the target of 1,024 faces and had zero findings across the 12,551 complete declared-model collision candidate pairs. Two authored holdouts met the tested requirements without retuning. Exact source-edge interval ancestry and the original introduced-edge provenance screen remain unqualified.

## Mechanical control: flanged bushing

An authored flanged bushing with 768 source quads was reconstructed at an exact target of 1,000 quads. The output contained 1,000 vertices and zero triangles; recorded local exclusions and model contacts were both zero. Maximum quad warpage was approximately 0.00000148°. This specialist authored control tests controlled density, not polygon reduction or general hard-surface acceptance.

## Experimental facial retopology

This density study tested derived meshes at 10K, 20K and 40K target faces. The geometry pipeline rejected every one. The source sculpt and its render are not distributed.

| Requested faces | Output quads | Count error | Local exclusions | Max quad warpage | Sampled RMS (% of input diagonal) | Crossing triangle pairs | Result |
|---:|---:|---:|---:|---:|---:|---:|---|
| 10,000 | 9,916 | -0.84% | 6 | 161.883° | 0.045940% | 0 | Rejected |
| 20,000 | 19,704 | -1.48% | 12 | 175.083° | 0.026418% | 8 | Rejected |
| 40,000 | 39,492 | -1.27% | 8 | 176.960° | 0.016577% | 4 | Rejected |

All three contained zero triangles, had a single closed manifold component, and showed no detected indexed winding or degeneracy defects. Local concavity and folds remained, and the higher-density outputs contained cross-polygon intersections within the declared collision model. Finite sampled surface errors improved as density increased, but validity did not follow. These results do not establish animation-ready anatomical edge flow. The study's higher targets do not expand the supported production target range.

## Density and performance

In a matched torus density-refinement benchmark, the count error improved from 16.8% (832 faces) to 0.3% (997 faces) for the same 1,000-face target under retained quality requirements.

In a separate matched evaluation experiment, full geometry evaluations decreased from 22 to nine; measured elapsed time fell from 58.93 s to 37.68 s (36.1% reduction). The selected 997-face OBJ was byte-identical. These are individual controlled observations, not system-wide speed estimates.

## Regression testing

The latest preserved full regression run reported 2,758 collected tests, 2,749 passed, 9 skipped, 0 failures and 0 errors. The final pytest summary reads:

```text
2749 passed, 9 skipped in 276.64s (0:04:36)
```

The nine skips require installed-Blender opt-ins or fixture-regeneration settings. Selected installed-Blender cases were separately exercised and recorded. Repeated outputs on selected controlled experiments and cache replays reproduced identical OBJ hashes. No universal determinism rate or arbitrary-mesh success rate has been established.

## Limitations

- Finite samples approximate geometric deviation; they are not exact continuous Hausdorff bounds.
- Collision and topology results apply only to each stated coordinate and triangulation model and completed scan.
- Polygon count and quad fraction do not establish useful artist-directed edge flow or animation readiness.
- The latest complex real-world model evaluations did not establish professional acceptance. Some closed-surface and crease-junction benchmarks failed their original count or geometry screens.
- The test results were recorded in the private development environment. The public showcase does not include a runnable regression environment, private logs or the production source code.
