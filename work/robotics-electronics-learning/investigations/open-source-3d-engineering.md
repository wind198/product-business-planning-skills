# Open-source engineering 3D — reuse candidates

Historical discussion references, not a fresh release or license audit. Pin current stable compatible versions after evaluation. Do not infer commercial rights from public repository visibility or project-level license alone.

| Candidate | Intended use | License / evaluation lead |
|---|---|---|
| [Antmicro hardware-components](https://github.com/antmicro/hardware-components) | Engineering board and component geometry | Apache-2.0 reported; verify assets |
| [jscad-electronics](https://github.com/tscircuit/jscad-electronics) | Parametric electronic component generation | MIT reported; check releases and transitive dependencies |
| [tscircuit 3d-viewer](https://github.com/tscircuit/3d-viewer), [jscad-fiber](https://github.com/tscircuit/jscad-fiber) | 3D visualization, programmatic geometry | Verify API, compatibility and license |
| [KiCad 3D assets](https://kicad.github.io/packages3d), [license](https://www.kicad.org/libraries/license/) | Physical geometry | CC BY-SA with exception; verify redistribution obligations |
| [Three.js](https://threejs.org/), [React Three Fiber](https://github.com/pmndrs/react-three-fiber/releases) | Browser runtime and interactions | Stable compatible versions; isolate experimental WebGPU |
| [glTF](https://www.khronos.org/gltf/), [compressor](https://github.com/KhronosGroup/glTF-Compressor) | GLB interchange and optimization | Preserve engineering metadata separately |
| [occt-import-js](https://github.com/kovacsv/occt-import-js), [Blender](https://www.blender.org/), [gerber2blend](https://github.com/antmicro/gerber2blend) | CAD conversion and asset authoring | Review LGPL/GPL and other applicable distribution terms |
| Meshoptimizer / KTX2, Rapier | Optimization, mechanical interactions where needed | Benchmark before inclusion |
| [SimReady Foundation](https://github.com/NVIDIA/simready-foundation), OpenUSD | Future robotics and automation interoperability | Per-asset terms and conversion feasibility |

Additional leads to inspect for actual code reuse, not confirmed dependencies: [VLabs](https://github.com/OSS-Initiatives-IIIT-Sonepat/vlabs-iiit-sonepat), [OpenBreadboard](https://github.com/ryyansafar/openbreadboard), [Ohmlet](https://github.com/JENW1N/ohmlet), [designElectronics](https://github.com/rORrEtboLt/designElectronics), [Chip Hippo](https://github.com/jfigge/chiphippo). Verify existence, maintenance, repository license, dependencies and capabilities before use.

## Asset pipeline
Import existing CAD or generate parametric geometry; normalize units, axes, dimensions and provenance; attach stable terminals, controls and simulation bindings; optimize geometry/textures; test pin placement, interaction, rendering budget and behavior; human review; publish versioned GLB with machine-readable engineering metadata. Preserve source CAD when permitted. AI assists conversion and coding; never invent verified dimensions, model behavior or license.

Asset classes: static geometry; configurable parametric geometry; interactive devices such as multimeters, scopes, switches, motors and development boards. Focus proprietary work on interactive semantics and educational integration. Candidate device set: breadboard, wires, low-voltage supply, R/C/L, diode/LED, transistor, switch, potentiometer, motor, multimeter, oscilloscope, optional MCU board. Not an approved launch backlog.

Model metadata: manufacturer/model/revision, physical dimensions, source and license, terminals and control IDs, simulation mapping, state-driven displays/animation, limitations, test conditions and evidence, academic references. Keep geometry, behavior and curriculum composable. Validate desktop and low-end device performance, accessibility and 2D fallback.
