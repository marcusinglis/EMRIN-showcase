# Benchmark gallery

All images are actual matched-camera Blender renders of EMRIN benchmark meshes. Source and output wire views use the recorded polygon edges. The comparison plates use matched crops and consistent tonal adjustments for dark-background readability. Original renders are linked for inspection; no mesh geometry or wire edges are generated, replaced or selectively retouched.

## Compound curved dome

![Compound curved dome before and after](../assets/dome-comparison.png)

| Source surface | Retopologized surface |
|---|---|
| ![Original shaded dome](../assets/dome-shaded-before.png) | ![Retopologized shaded dome](../assets/dome-shaded-after.png) |

[Original wire render](../assets/dome-before.png) · [Output wire render](../assets/dome-after.png) · [Source OBJ](../samples/dome-source.obj) · [Output OBJ](../samples/dome-retopo.obj)

## Bent twisted ribbon

![Bent twisted ribbon before and after](../assets/ribbon-comparison.png)

[Original wire render](../assets/ribbon-before.png) · [Output wire render](../assets/ribbon-after.png)

## Helical shell patch

![Helical shell patch before and after](../assets/shell-comparison.png)

[Original wire render](../assets/shell-before.png) · [Output wire render](../assets/shell-after.png) · [Source OBJ](../samples/shell-source.obj) · [Output OBJ](../samples/shell-retopo.obj)

## Warped annular sheet

![Warped annular sheet before and after](../assets/annulus-comparison.png)

[Original wire render](../assets/annulus-before.png) · [Output wire render](../assets/annulus-after.png) · [Source OBJ](../samples/annulus-source.obj) · [Output OBJ](../samples/annulus-retopo.obj)

## Flanged bushing

![Original bushing and retopologized mechanical control](../assets/bushing-comparison.png)

An authored mechanical control with an exact target count and 100% quadrilateral output. This case increases density rather than reducing it.

[Original wire render](../assets/bushing-before.png) · [Output wire render](../assets/bushing-after.png)

## Sharp fold: feature preservation

![Source, rejected earlier output and corrected research profile for the sharp-fold case](../assets/fold-comparison.png)

The earlier candidate was rejected; the corrected research profile passed the recorded hard, numeric and polygon-count gates. Exact source-edge interval provenance remains unqualified.

[Original wire render](../assets/fold-before.png) · [Earlier rejected candidate](../assets/fold-baseline.png) · [Corrected candidate](../assets/fold-after.png)

## Facial retopology: experimental density study

![Three facial output meshes at 9,916, 19,704 and 39,492 quads; every output was rejected](../assets/head-comparison.png)

All three outputs had zero triangles, but all failed geometry checks. The study is a comparison of derived candidates at different densities, not a before-and-after comparison; the original sculpt and its render are not distributed. No animation-readiness claim is made.

[9,916-quad wire render](../assets/head-10000-wire.png) · [19,704-quad wire render](../assets/head-20000-wire.png) · [39,492-quad wire render](../assets/head-40000-wire.png) · [39,492-quad shaded render](../assets/head-40000-shaded.png) · [Validation details](benchmarks.md#experimental-facial-retopology)

The dome and ribbon use the original controlled F64 benchmark meshes; the shell and annular sheet use the actual Float32-exported inputs from installed Blender jobs. Visuals are rendered through Blender's surface representation and are not independent geometric validity proofs. See [methodology](benchmarks.md).
