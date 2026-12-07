# Interactive engineering workspace strategy

## Approved product direction (PD-12–21)
Operational fidelity and independent physical implementation are primary learning goals. 3D is used where it helps identification, wiring, assembly, measurement and operation; 2D schematics, equations and plots remain available where clearer. Synchronized views share project state rather than requiring recreation. Rendering does not determine numerical behavior. Device geometry, interactions and engineering behavior are reusable independently of academic lessons. Use interactive behavior over photorealism.

## Capability model (not implementation architecture)
- Shared project model: stable device IDs, connections, pin mappings, parameters, physical placement, model references and firmware where applicable.
- 2D schematic, 3D bench and analytical/instrument views synchronize via that model.
- Simulation adapters supply electrical/firmware/physical state and measurements; renderer consumes state and sends validated interactions.
- Real-world transfer: BOM, wiring/pin mapping, compatible firmware where applicable, build instructions and test procedure; compare measured vs predicted behavior.

## Approved 3D technology direction (TD-07–14)
Favor Three.js/React Three Fiber and glTF/GLB; reuse open-source engineering assets; support parametric generation with AI assistance; separate geometry, interaction and behavior; maintain versioned registry with provenance; preserve future OpenUSD/SimReady interoperability; latest stable compatible releases, experimental components isolated to PoCs. This is an evaluation baseline, not final dependency lock or implementation commitment.

## Proposed device SDK
Static geometry, parametric geometry and interactive devices. Candidate metadata: manufacturer/model/revision, dimensions/units/axes, GLB and source CAD, electrical pins and mechanical mounts, controls/displays, model bindings and animation, educational concepts, limits, licenses and verification evidence. AI assists asset conversion, code generation and tests; humans validate correctness. Normalize → enrich → test/optimize → review → version/publish. Distinguish visual accuracy from physical model validity.

Initial collection candidates: breadboard/jumpers, low-voltage power, R/C/L, diode/LED/BJT/MOSFET, switch/potentiometer, DC motor, multimeter/oscilloscope, Arduino-class board. Not an approved component backlog.

## Proposed pilot and metrics
RC circuit for simple integration; transistor-based DC motor control as richer transfer candidate. One human-authored executable lesson, synchronized views, bounded physical build and measurement comparison, with authoring/review loop. Use safe low-voltage equipment and supervision appropriate to learners; no universal accuracy or safety guarantee. Metrics: time-to-working-device, independent completion, debugging time, model error under specified conditions, authoring time, component reuse and cost per completed lab. Define baselines and quantitative thresholds before pilot. No results yet.

See [technical feasibility](../investigations/unified-electronics-workspace-feasibility.md), [3D ecosystem](../investigations/open-source-3d-engineering-ecosystem.md) and [competition](../investigations/competitive-physical-transfer.md).
