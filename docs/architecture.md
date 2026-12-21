# Technical overview

EMRIN separates native mesh construction from candidate assessment. Its objective is not merely to output quads, but to select usable geometry under explicit constraints.

## Processing architecture

```text
Source OBJ / Blender mesh
        |
        v
Input topology and geometry audit
        |
        v
Native construction (bounded attempts)
        |
        v
Local repair / projection / density refinement
        |
        v
Independent quality and topology measurements
        |
        v
Eligibility gates + multi-objective ranking
        |
        +----> Rejected or valid best-effort result, with reasons
        |
        v
Verified export / Blender import / cached review
```

## Implemented components

| Component | Function |
|---|---|
| Native adapters | Generate candidate meshes through a common construction interface, with bounded density adjustment. |
| Topology audit | Detects manifoldness defects, invalid incidences, winding conflicts, boundary and connected-component changes. |
| Intersection analysis | Uses spatial candidate discovery and exact predicates on exported decimal coordinates within a declared canonical triangle-fan model. |
| Shape and fidelity evaluation | Measures bidirectional sampled surface distance, boundaries, crease structure, quad warpage and edge aspect ratio. |
| Target-density controller | Uses bounded parameter feedback and ranks eligible candidates against the requested polygon count and quality. |
| Refinement | Includes projection, constrained relaxation, strip refinement and local connectivity repair. Some alternative methods remain experimental. |
| Blender integration | Runs the shared command-line workflow, imports selected results into separate collections, retains source objects and supports cached export. |

## Engineering research

The latest construction work adjusts the treatment of open incident face fans so selected sharp source curves can be preserved during construction. A folded-panel development example and two independent authored fold/channel cases met their measured requirements without retuning the holdout cases. Broader junction and annulus examples still expose limitations.

The density controller does not treat count tolerance as a validity waiver. Missing measurements remain unknown rather than qualifying a candidate; a legitimate but count-mismatched result is distinguishable from a rejected geometry result.

## Attribution and scope

The remeshing foundations are existing engines, not replacement solvers claimed as original inventions. EMRIN's distinct work lies in integration, quality verification, bounded selection and targeted geometry-processing research. The software is not yet qualified for redistribution, and no third-party engine source, runtime, or dependency packages are distributed in this showcase.
