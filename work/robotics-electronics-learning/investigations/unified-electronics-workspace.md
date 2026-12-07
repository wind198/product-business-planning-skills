# Technical feasibility — unified electronics workspace

Prior discussion research; no packages installed, pinned versions selected or PoC run. Validate current maintenance, exact licenses and suitability before adoption.

| Candidate | Potential role | Key uncertainties |
|---|---|---|
| [CircuitJS](https://circuitjs1.falstad.com/circuit/doc/js-interface.html) | Interactive visualization and circuit controls | GPL distribution/integration, numerical fidelity |
| [ngspice](https://ngspice.sourceforge.io/shared.html), [EEcircuit](https://github.com/eelab-dev/EEcircuit-engine) | Quantitative analog analysis, browser WASM | Accuracy, performance, API, build compatibility and licensing |
| [AVR8js](https://github.com/wokwi/avr8js), [rp2040js](https://github.com/wokwi/rp2040js) | Browser MCU emulation | Supported targets and peripherals; co-simulation |
| [Renode](https://github.com/renode/renode) | Advanced embedded testing | Runtime placement, performance, integration |
| [tscircuit](https://github.com/tscircuit/tscircuit), [Circuit JSON](https://github.com/tscircuit/circuit-json) | Shared circuit representation, schematic/PCB/BOM interoperability | Breadboard topology, live editing, semantic IDs, mixed-signal behavior |
| [KiCad libraries](https://kicad.github.io/), [Wokwi Elements](https://github.com/wokwi/wokwi-elements) | Symbols, footprints, visual assets | Geometry is not a behavior model; redistribution rights |
| [Velxio](https://velxio.iespacifico.es/) | Emerging browser mixed simulation precedent | Verify actual implementation and accuracy |

## Proposed spike
Use stable component and pin identities, one topology model across schematic, 3D and measurements; separate layout coordinates from connectivity, rendering from numerical behavior, and model fidelity from appearance. Test round-trip edits, netlist mapping, simulation results, deterministic assessment and physical BOM/wiring export. Evaluate existing schemas before designing a new one. Do not assume circuit JSON supports all needed semantics or browser analog/digital co-simulation works automatically.

Measure client performance, numerical error against known references and real measurements, device coverage, author effort, runtime cost, dependency maturity and license obligations. Browser-first is conditional on feasibility; remote execution may be needed. AI inference, compilation, moderation and verification remain real costs.

Recommendation: practical electronics prototyping learner experience with minimal author tooling, not generic LMS or entire CAD suite. Initial learner segment and concrete MVP remain open.
