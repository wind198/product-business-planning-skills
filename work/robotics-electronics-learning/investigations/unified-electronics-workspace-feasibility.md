# Technical feasibility — unified electronics learning workspace

Status: candidate evaluation, no PoC run. References from prior discussion, not freshly verified. Pin stable versions, inspect actual licenses and benchmark before selecting dependencies.

| Candidate | Role | Unresolved |
|---|---|---|
| [CircuitJS](https://circuitjs1.falstad.com/circuit/doc/js-interface.html) | Interactive circuit visualization and controls | GPL obligations, accuracy, API coverage |
| [ngspice](https://ngspice.sourceforge.io/shared.html), [EEcircuit WASM](https://github.com/eelab-dev/EEcircuit-engine) | Analog analysis, browser execution | WASM performance, convergence, model rights |
| [AVR8js](https://github.com/wokwi/avr8js), rp2040js | Browser firmware emulation | Target support, peripheral fidelity, compilation |
| [Renode](https://github.com/renode/renode) | Advanced embedded testing | Local/server cost and integration |
| [tscircuit](https://github.com/tscircuit/tscircuit), [Circuit JSON](https://github.com/tscircuit/circuit-json) | Candidate shared circuit representation, schematic/PCB/BOM | Breadboard semantics, versioning, model coverage, mixed-signal coupling |
| [KiCad libraries](https://kicad.github.io/), [Wokwi Elements](https://github.com/wokwi/wokwi-elements), vendor SPICE/CAD, SparkFun | Reusable symbols, footprints, physical assets and models | Asset-specific licensing, pin mapping and fidelity |
| [Velxio](https://velxio.iespacifico.es/) | Emerging browser SPICE/MCU reference | Maintenance, accuracy, license and integration |

## Boundaries
Reuse solvers, emulators and component formats where appropriate; invest in educational integration, assessment, authoring and real-device transfer. Browser-side execution may lower marginal compute costs but does not remove AI, compilation, storage, review, physical verification or support costs. A 3D mesh does not provide electrical behavior. Mixed-signal co-simulation and universal compatibility are not established.

## Proposed feasibility gates
1. Run one ideal RC circuit and compare waveform against analytical solution; record tolerances, latency and reproducibility.
2. Evaluate shared project format for stable device IDs, pin mapping, connectivity, parameters, physical placement and compatible model references. Do not select Circuit JSON without a round-trip test.
3. Validate synchronized 2D/3D/instrument views and physical artifact export; verify mismatched pinouts and invalid wiring are caught.
4. Evaluate one device-specific low-voltage model against physical measurements with controlled conditions, documented tolerances and safety limits.
5. Track runtime cost, browser performance, author effort, accuracy and maintenance; define thresholds before tests. No engine selection or results yet.

Suggested learner wedge: practical electronics prototyping, supported by minimal authoring. Compare against electronics fundamentals, embedded systems and educator tooling. No binding market-entry decision.
