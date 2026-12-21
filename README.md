# EMRIN

**Quality-constrained automated retopology for 3D production workflows.**

EMRIN is a research-stage Blender-integrated tool for reconstructing dense 3D meshes into lower-density, predominantly quadrilateral meshes. The project addresses a recurring problem in 3D modeling: reducing polygon complexity without losing the surface geometry and features that make a model recognizable.

Developed by Marcus Inglis, EMRIN combines mesh reconstruction methods with geometric validation, feature preservation, target-density feedback and candidate selection.

![Actual helical shell benchmark: original 5,120-triangle mesh and EMRIN's 1,051-face result](assets/shell-comparison.png)

## Selected results

| 2,749 | 99.34% | 8,192 → 1,052 |
|:---:|:---:|:---:|
| Passing regression tests | Quads in the curved-dome result | Faces in the twisted-ribbon benchmark |

The latest recorded regression run completed with zero failures and nine explicit skips. Benchmark numbers describe the specific inputs and settings tested, not guaranteed performance on arbitrary meshes.

## Geometry benchmarks

![Actual curved dome benchmark: 8,192 source triangles and 1,062 output polygons](assets/dome-comparison.png)

| Authored benchmark | Input triangles | Output faces | Quads | Surface RMS error¹ |
|---|---:|---:|---:|---:|
| Compound curved dome | 8,192 | 1,062 | 99.34% | 0.00366% |
| Bent twisted ribbon | 8,192 | 1,052 | 99.33% | 0.00195% |
| Helical shell patch | 5,120 | 1,051 | 96.96% | 0.03012% |
| Warped annular sheet | 4,096 | 1,055 | 98.67% | 0.03698% |

¹ Sampled root-mean-square surface distance, normalized to the corresponding source mesh's bounding-box diagonal. All four selected outputs passed the frozen geometry and polygon-count screens for their respective studies. These are authored controlled benchmarks, not broad artist or commercial acceptance tests.

Explore the [complete comparison gallery](docs/gallery.md), [benchmark methodology and results](docs/benchmarks.md), or the [actual OBJ samples](samples/README.md).

## Mechanical geometry

![Flanged bushing: original 768 quads and exact 1,000-quad output](assets/bushing-comparison.png)

The mechanical control reached its requested count exactly, with no findings in the recorded local geometry and contact checks. The [sharp-fold study](docs/gallery.md#sharp-fold-feature-preservation) also demonstrates improvements to crease alignment and polygon planarity.

## Experimental organic geometry

![Three facial retopology outputs at different densities; all rejected by geometry checks](assets/head-comparison.png)

The facial study generated 9,916, 19,704 and 39,492 quads with no triangles. Although all three outputs were closed, consistently indexed manifold components, each was rejected by the geometry tests. Higher mesh density alone does not establish validity or animation-ready edge flow. [Full results and limitations](docs/benchmarks.md#experimental-facial-retopology).

## How it works

1. **Inspect** the source mesh for topological and geometric problems.
2. **Generate** candidate meshes and adjust their density toward the requested polygon count.
3. **Validate** surface deviation, polygon quality, borders, features and the declared collision model.
4. **Refine and select** eligible candidates using the requested polygon count and measured quality constraints.
5. **Export** the selected mesh and its quality report without silently relaxing validity gates.

In Blender, the source object stays intact while the workflow evaluates candidate meshes. The selected result is imported separately for inspection, editing or export. The system combines established mesh construction methods with its own analysis, selection, repair and feature-preservation research. See the [technical overview](docs/architecture.md).

## Development status

The underlying software is a working internal Linux/Blender prototype. Representative open-surface workflows and the validation pipeline have been demonstrated. Reliable retopology of arbitrary complex assets, artist-directed edge flow, deformation quality, cross-platform packaging and commercial distribution remain under development.

This public repository is the **project showcase**, not a downloadable software release. It contains selected project-authored benchmark assets, authorized experimental renders and sanitized evaluation summaries; the development implementation and its history are maintained separately while distribution and dependency licensing are reviewed.
