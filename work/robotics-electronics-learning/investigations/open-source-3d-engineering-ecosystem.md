# Open-source 3D engineering ecosystem

Status: shortlist from discussion, not newly checked or installed. Prefer latest stable compatible versions, pin exact release/commit, verify transitive and asset-level terms. No claims about latest release dates or commercial redistribution without verification.

| Candidate | Role / reported license lead |
|---|---|
| [Antmicro hardware-components](https://github.com/antmicro/hardware-components) | Blender/glTF/KiCad assets; Apache-2.0 lead |
| [jscad-electronics](https://github.com/tscircuit/jscad-electronics), [jscad-fiber](https://github.com/tscircuit/jscad-fiber) | Code-driven parametric geometry; verify package licenses |
| [tscircuit 3d-viewer](https://github.com/tscircuit/3d-viewer) | PCB visualization and cross-referencing; MIT lead |
| [KiCad 3D libraries](https://kicad.github.io/packages3d), [license](https://www.kicad.org/libraries/license/) | Component geometry, CC BY-SA terms/exception; verify redistribution obligations |
| [Three.js](https://threejs.org/), [React Three Fiber](https://github.com/pmndrs/react-three-fiber/releases) | Browser rendering and declarative interactions; stable compatible releases |
| [glTF](https://www.khronos.org/gltf/), [glTF Compressor](https://github.com/KhronosGroup/glTF-Compressor) | Portable GLB runtime assets, mesh/texture optimization |
| [occt-import-js](https://github.com/kovacsv/occt-import-js), [Blender](https://www.blender.org/) | STEP/CAD import and asset processing; review LGPL/GPL implications separately from outputs |
| [Rapier](https://rapier.rs/) | Mechanical interactions where needed |
| [SimReady Foundation](https://github.com/NVIDIA/simready-foundation) / [SimReady Central](https://huggingface.co/blog/nvidia/simready-central-assets-robotics-ai-factories) | Future robotics/automation assets; OpenUSD, per-asset rights |
| [gerber2blend](https://github.com/antmicro/gerber2blend) | PCB fabrication data to Blender/glTF |

Emerging references to inspect before reuse: [VLabs IIIT Sonepat](https://github.com/OSS-Initiatives-IIIT-Sonepat/vlabs-iiit-sonepat), [OpenBreadboard](https://github.com/ryyansafar/openbreadboard), [Ohmlet](https://github.com/JENW1N/ohmlet), [designElectronics](https://github.com/rORrEtboLt/designElectronics), [Chip Hippo](https://github.com/jfigge/chiphippo). Verify existence, license, current maintenance, tests, simulation fidelity and dependency compatibility. No production dependency selected solely from this list.

## Evaluation checklist
- Correct dimensions, scale, axes, terminal IDs, model revisions and pin mapping; geometry license and source provenance.
- Interaction semantics, behavior bindings and deterministic test cases; rendering separate from electrical simulation.
- Browser asset size, draw calls, loading time, frame rate, device compatibility, keyboard/accessibility alternatives.
- Author productivity: import vs procedural generation vs hand modeling; review/maintenance effort.
- Commercial distribution, attribution, copyleft boundaries, vendor restrictions and security of contributed assets.
- Keep future OpenUSD interchange possible without imposing advanced runtime on initial electronics lessons.
